---
layout: single
title: "Tailscale 虚拟组网入门：跨网络连接 Windows 远程桌面与 MagicDNS"
slug: "tailscale-windows-remote-desktop"
excerpt: "介绍 Tailscale 的 WireGuard 虚拟组网原理、免费版限制、Windows 安装与加入网络、MagicDNS 自定义名称、RDP 远程桌面连接，以及校园网 P2P 直连和 DERP 中继的排查方法。"
categories: 技术 Windows 网络
tags: [Tailscale, WireGuard, Windows, RDP, 远程桌面, MagicDNS, 虚拟组网, 校园网, PowerShell]
hidden: false
---

## 1. 为什么使用 Tailscale？

在家访问学校的电脑、远程管理实验室服务器，或者在不同局域网之间传输文件时，传统方案往往涉及公网 IP、动态域名（DDNS）、路由器端口映射以及 NAT 穿透。

Tailscale 提供了一种更简单的方案：将经过授权的设备加入同一个虚拟网络（Tailnet），通过稳定的虚拟 IP 或域名访问彼此。对于两台都安装了 Tailscale 的 Windows 电脑，通常不需要在路由器上开放远程桌面端口。

实际使用中，我已经成功通过 Tailscale 的 MagicDNS 域名连接另一台 Windows 电脑的原生远程桌面。本文整理组网、连接与排查过程。文中的 IP、设备名称及域名均为示例，请替换为自己的实际信息。

## 2. Tailscale 的基本原理

Tailscale 是基于 WireGuard 的加密虚拟组网工具，采用 Mesh VPN 架构。其协调服务负责设备身份认证、公钥及端点信息交换等工作；业务数据优先在设备之间直接传输，而不是统一经过一个中心 VPN 网关。

~~~text
电脑 A                                      电脑 B
本地网络 A                                  本地网络 B
Tailscale IP: 100.80.10.1                    Tailscale IP: 100.80.10.2
       |                                           |
       +---------- WireGuard 加密隧道 -------------+
                       RDP / SSH / SMB
~~~

Tailscale 为设备分配的 IPv4 地址通常位于 CGNAT 地址段 100.64.0.0/10。这不是公网可直接访问的地址，也不是原有局域网 IP。设备切换 Wi-Fi 或移动到另一处网络时，通常可以继续使用原来的 Tailscale 地址。

### 2.1 三种连接路径

| 连接类型 | 工作方式 | 典型特点 |
| --- | --- | --- |
| P2P Direct | 两端通过 UDP 直接建立加密连接，包括局域网直连和跨公网 NAT 穿透 | 通常延迟较低、吞吐量较高 |
| Peer Relay | 无法直连时，通过已配置的 Tailnet 内其他设备转发 | 性能取决于中继设备和网络 |
| DERP Relay | 无法直连且没有可用 Peer Relay 时，借助 DERP 服务转发加密数据 | 通常延迟更高，吞吐量可能受到限制 |

连接初期可能先使用 DERP 进行发现和通信，之后自动升级为直连。中继不需要解密业务数据。直连能否建立取决于实际网络环境，而非仅由两台设备是否加入同一个 Tailnet 决定。

### 2.2 适合哪些场景？

- Windows 原生远程桌面（RDP）。
- Linux SSH、VS Code Remote - SSH、SFTP / WinSCP。
- NAS、SMB 文件共享、私有 Web 服务。
- 使用子网路由访问未安装 Tailscale 的打印机、路由器等局域网设备。

Tailscale 默认不是将全部互联网流量转发到其他设备的传统全局代理。它也不是二层以太网桥接工具，普通局域网广播发现功能不会自动跨网段工作。

## 3. Tailscale 免费吗？

截至 2026 年 11 月 28 日，官方定价如下（美元，不考虑税费，具体以官网为准）。

| 套餐 | 价格 | 适用场景 |
| --- | --- | --- |
| Personal | 免费 | 个人、非商业用途 |
| Standard | 8 美元/用户/月 | 团队基础管理 |
| Premium | 18 美元/用户/月 | 更复杂的团队安全与管理 |
| Enterprise | 定制 | 企业级合规及规模化需求 |

Personal 版的重要限制：

| 项目 | 免费版 |
| --- | --- |
| 用户 | 最多 6 名 |
| 普通用户设备 | 不限数量 |
| Tagged Resources（以标签为身份的共享基础设施） | 包含 50 个额度 |
| ACL 用户组 | 最多 3 组 |
| Ephemeral Resources（短时工作负载） | 每月 1000 分钟 |
| P2P、MagicDNS、子网路由、出口节点、访问控制 | 支持 |
| 普通远程连接流量 | 定价页未列出固定的每月传输流量配额 |

用户数不是设备数：一个用户可以在多台个人设备上登录，不会因为每多一台普通设备就多占用一个用户名额。临时资源分钟数也不是普通 RDP 的使用时长限制。DERP 仍可能受到中继吞吐能力约束。

2026 年 4 月官方调整过定价，因此旧教程中常见的 3 名用户、100 台设备不再是当前 Personal 方案的规则。机构部署、商业使用应另外确认许可及套餐要求；符合条件的教育机构可以查询官方优惠。

套餐与限制可能变化，建议以 [官方定价页](https://tailscale.com/pricing) 为准。管理员可以通过 [Billing](https://login.tailscale.com/admin/billing) 检查自己的套餐。

## 4. Windows 安装及建立虚拟网络

### 4.1 下载客户端

从 [Tailscale 官方下载页面](https://tailscale.com/download/windows) 下载 Windows 安装包，在两台电脑上分别完成安装。当前客户端支持 Windows 10 及更新版本、Windows Server 2016 及更新版本，安装通常需要管理员权限。

### 4.2 方法一：创建自己的 Tailnet

1. 在第一台电脑的系统托盘打开 Tailscale，选择登录，使用受支持的身份提供商完成认证。
2. 在第二台电脑安装并登录同一个账户，选择相同 Tailnet。
3. 打开 [Machines 管理页面](https://login.tailscale.com/admin/machines)，检查两台电脑是否均已加入。
4. 如果管理员启用了设备审批，等待审批通过，并确认访问策略允许设备之间通信。

在任意一台电脑的 PowerShell 中执行：

~~~powershell
tailscale status
tailscale ip -4
~~~

前者列出当前节点及可见的对端，后者返回本机 Tailscale IPv4 地址。也可执行以下命令检查对端（替换为真实地址）：

~~~powershell
tailscale ping 100.80.10.2
~~~

### 4.3 方法二：加入朋友或团队的 Tailnet

如果已有一个受信任的 Tailnet，可由管理员在 Users 页面发送邀请，打开邀请链接后使用自己的账户接受邀请，再登录客户端并选择该网络。

如果仅需要访问对方的一台设备，也可以由设备所有者使用设备共享功能（Sharing），不必将对方加入整个网络。具体可访问范围由共享权限和访问策略决定。

管理员也可能提供用于自动注册的认证密钥，或者自建控制服务器（例如 Headscale）的登录命令。自建控制服务器不是加入官方 Tailnet 的必要条件。

对于管理员明确要求使用自建控制服务器的情形，可在本地 PowerShell 参考以下命令：

~~~powershell
# 示例域名，不是可用的实际控制服务器
tailscale up --login-server=https://control.example.com
~~~

如果原来已经登录其他控制服务器，客户端可能提示：

~~~text
can't change --login-server without --force-reauth
~~~

确认控制服务器可信、确实需要切换，并且具备本地操作能力后，再执行：

~~~powershell
tailscale up --login-server=https://control.example.com --force-reauth
~~~

切换控制服务器可能中断原 Tailnet 连接，需要重新认证；不要在唯一的远程连接中贸然执行。若客户端要求保留其他非默认选项，按实际提示配置。不要在公开文章、截图、代码仓库或聊天群中泄露认证密钥、一次性邀请地址及实际管理端点。

## 5. 使用 Windows 自带的远程桌面

### 5.1 配置被控端

Windows Home 可以作为 RDP 客户端，但不能作为微软原生 RDP 服务端。被控电脑应使用支持远程桌面主机功能的 Windows Pro、Enterprise、Education 或合适的 Windows Server 版本。

在被控电脑执行：

1. 打开 设置 → 系统 → 远程桌面。
2. 启用远程桌面，保持网络级别身份验证（NLA）。
3. 确认要登录的 Windows 账户具有远程登录权限，并设置有效的账户密码。Windows Hello PIN 通常不能替代普通 RDP 密码凭据。
4. 确认 Windows 防火墙允许来自授权设备的 RDP 流量，并确认 Tailnet 访问策略允许访问目标 TCP 3389 端口。

不建议为了方便而关闭 Windows 防火墙或 NLA。对于机构管理的电脑，须获得授权并遵守网络与安全政策。

### 5.2 获取被控端的地址

在被控电脑的 PowerShell 执行：

~~~powershell
tailscale ip -4
tailscale status
~~~

也可以从 Machines 页面复制设备的 Tailscale IP 或 MagicDNS 名称。以下示例假定目标 IP 是 100.80.10.2。

### 5.3 从控制端连接

在控制端按 Win + R，输入 mstsc 并回车。

在远程桌面连接窗口的“计算机”一栏填入目标 Tailscale IP 或完整 MagicDNS 名称，然后连接并使用被控电脑的 Windows 账户认证。

也可以直接执行：

~~~powershell
mstsc /v:100.80.10.2
~~~

或者：

~~~powershell
mstsc /v:office-pc.tail123abc.ts.net
~~~

本地 Windows 账户必要时可使用“目标计算机名 + 反斜杠 + 用户名”的形式明确身份，例如 OFFICE-PC\myuser。微软账户、域账户等应使用对应的登录格式。

Tailscale 登录身份决定网络访问权限，Windows 账户决定是否能登录远程桌面；两者不是同一种认证。

第一次连接如果出现远程计算机证书警告，应核实目标设备及证书身份，不要盲目忽略。RDP 文件发布者签名与服务器 TLS 证书也是不同的安全机制。

## 6. MagicDNS：为什么域名可以代替 IP？

MagicDNS 是 Tailscale 为 Tailnet 设备提供的内部名称解析功能。开启后，可自动将设备名称映射为对应的 Tailscale IP。

~~~text
office-pc.tail123abc.ts.net
|         |             |
设备名    Tailnet 名称   Tailscale 域名后缀
~~~

在管理员的 DNS 页面确认 MagicDNS 已开启，并确保连接端接受 Tailscale DNS 设置。使用 PowerShell 检查：

~~~powershell
Resolve-DnsName office-pc.tail123abc.ts.net
Test-NetConnection office-pc.tail123abc.ts.net -Port 3389
~~~

同一个 Tailnet 的客户端通常还可利用 DNS 搜索后缀直接使用短名称：

~~~powershell
mstsc /v:office-pc
~~~

如果短名称与现有局域网名称冲突，或设备通过其他 Tailnet 共享，优先使用完整域名。Windows 中测试 MagicDNS 或分流 DNS 建议使用 Resolve-DnsName，而不是仅依赖 nslookup。

### 6.1 自定义设备名称

打开 Machines 页面，找到目标设备，点击菜单中的 Edit machine name。取消从操作系统主机名自动生成的选项，再填写符合规则且不冲突的名称。

也可以在目标设备本地执行：

~~~powershell
tailscale set --hostname=office-pc
~~~

这项设置不会修改 Windows 本身的计算机名或登录用户名。名称改变后，原先使用的 MagicDNS 地址可能失效，应更新 RDP 文件和其他客户端配置。

### 6.2 自定义 Tailnet 域名

官方普通套餐可以在 [DNS 管理页面](https://login.tailscale.com/admin/dns) 通过 Rename tailnet 从随机生成的易记名称中选择，但不是自由输入任意官方子域名。需要对应的管理员权限；修改将影响整个 Tailnet，可能使已有链接及证书名称失效。企业定制域名能力另见定价页。

如果需要完全自定义的域名，可以使用本地 hosts 文件、自有域名的 DNS 记录，或者自建 DNS 配合 Split DNS。它们仍然需要正确的网络路由和访问权限；自定义名称并不会自动使服务公开可达。

## 7. 校园网内是否会自动 P2P 直连？

Tailscale 会尝试利用可用的底层网络路径。如果两台电脑的校园网地址能够相互进行 UDP 通信，通常可以直接利用校园网内部网络，无需将远程桌面数据转发到外部中继。

但连接到同一个学校的网络不等于设备之间一定可达。不同 VLAN、无线 AP 客户端隔离、跨子网防火墙、多级 NAT 和 UDP 限制都可能妨碍直连。

~~~text
校园网内直连：   A ===== 校园网内部 ===== B
跨公网直连：     A ===== NAT 穿透 ======= B
中继连接：       A ===== Relay ========== B
~~~

### 7.1 判断当前使用的网络路径

在控制端保持远程桌面连接，并执行：

~~~powershell
tailscale ping office-pc.tail123abc.ts.net
tailscale status
tailscale netcheck
~~~

重点观察 ping 的 via 字段和 status 中的 direct、relay 或 peer-relay 等连接类型。示例：

~~~text
pong from office-pc (100.80.10.2) via 172.16.2.8:41641 in 2ms
pong from office-pc (100.80.10.2) via DERP(hkg) in 80ms
~~~

第一行假设 172.16.2.8 是对端的校园网底层地址，说明连接使用了该私有地址端点；第二行说明使用 DERP 中继。这些是示意输出，端口、地址、延迟会随环境变化。

如果显示公网 IP 端点，说明正在直连该端点，但仅凭公网地址不能断言数据一定离开了校园网（可能存在 NAT 回流等情况）。如需进一步确认物理路径，应结合对端网卡 IP、路由表以及经授权的网络测量。

netcheck 提供本机 UDP、NAT 映射、中继区域延迟等信息，用于分析无法直连的原因，并不能单独证明对端已经直连。

### 7.2 优化建议

- 在校园网许可范围内确认两端的 UDP 连通性及本地防火墙规则。
- 使用有线网络或信号稳定的无线网络，尽量减少额外 NAT 层。
- 直连长期不可用时，可在具备授权的条件下考虑配置 Peer Relay。
- 不需要为 RDP 将公网 TCP 3389 端口转发到电脑。若此前仅为了此次远程桌面配置过端口映射，可在确认 Tailscale 可用后移除。

Tailscale 无法保证绕过校园网所有网络隔离策略，不应擅自修改学校网络基础设施或规避其使用规定。

## 8. 长期无人值守远程访问

在被控电脑的 Tailscale 托盘菜单中启用 Run unattended（无人值守模式），或者通过管理员 PowerShell 执行：

~~~powershell
tailscale set --unattended=true
~~~

该模式使 Windows 无用户登录时仍能运行 Tailscale。开启后，应在本地有人可以恢复操作的情况下重启测试。

另外需要注意：

- 根据实际需要配置电源管理，使被控电脑不会因自动睡眠而失联。无人值守模式不能让关机电脑自行开机。
- 设备节点密钥默认有效期为 180 天，到期需要重新认证，实际期限可能由管理员调整。对长期在线且可信的固定设备，管理员可以在 Machines 页面选择 Disable key expiry；关闭过期意味着需要更加重视设备安全及及时撤销失窃设备。
- 继续保留强密码、系统更新、NLA 和防火墙；通过 ACL 或 Grants 尽量只授权实际需要的源设备和目标服务。
- 在多人 Tailnet 中，能看到设备不等于应该开放所有端口。建议检查共享范围，不要照搬允许所有成员互访的规则。

## 9. 常见问题排查

| 现象 | 排查方法 |
| --- | --- |
| 找不到对端设备 | 检查 tailscale status、账户、Tailnet、设备审批及共享状态 |
| 域名无法解析但 IP 正常 | 检查 MagicDNS、DNS 接受选项、设备名称以及 Resolve-DnsName 的结果 |
| Tailscale ping 失败 | 检查设备是否在线、网络连接、密钥是否过期及访问权限 |
| Tailscale ping 成功但 RDP 无法连接 | 检查 TCP 3389、Windows 防火墙、RDP 服务及 Tailnet 策略 |
| 端口可连接但认证失败 | 检查 Windows 用户名、密码、NLA 和远程登录权限 |
| RDP 延迟高或画面卡顿 | 检查 direct / relay 连接类型、底层网络质量、带宽及远程桌面显示设置 |
| 重启或注销后失联 | 检查无人值守模式、Tailscale 服务启动状态和电源设置 |

可在控制端使用：

~~~powershell
tailscale status
tailscale ping office-pc.tail123abc.ts.net
Test-NetConnection office-pc.tail123abc.ts.net -Port 3389
~~~

如果最后一条命令返回 TcpTestSucceeded : True，说明 TCP 端口可达，但尚不能证明 Windows 凭据认证一定成功。Tailscale ping 成功也不等于 RDP 服务已开放。

在被控端本地还可检查 RDP 服务和监听状态：

~~~powershell
Get-Service TermService
Get-NetTCPConnection -LocalPort 3389 -State Listen
~~~

以上以 RDP 默认端口 3389 为例；如果目标修改了监听端口，应使用相应端口进行测试。

## 10. 扩展：访问打印机、NAS 和服务器

如果目标设备也安装了 Tailscale，可以直接用其虚拟地址访问对应服务。例如：

~~~powershell
ssh myuser@linux-server
~~~

这里使用普通 OpenSSH 通过 Tailnet 传输，目标需运行 SSH 服务，与 Tailscale SSH 特有的认证机制不是同一概念。

如果打印机等设备无法安装客户端，可以在其所在局域网选择一台长期在线、具有授权的 Tailscale 设备作为 Subnet Router，发布实际目标网段并由管理员批准路由，同时配置访问策略和相应的转发、防火墙规则。

Subnet Router 解决对未安装客户端的局域网设备的三层 IP 访问；不会保证 Windows 自动发现打印机，必要时应手动输入打印机 IP。Exit Node 则用于将选定客户端的互联网出口流量经指定设备转发，两台均已安装客户端的 Windows 电脑互相 RDP 并不需要这两项功能。

## 11. 总结

使用 Tailscale 进行个人远程桌面访问的基本流程为：

~~~text
安装两端客户端 → 加入同一 Tailnet 或获得共享授权
                        |
               启用被控端 Windows RDP
                        |
           使用 Tailscale IP 或 MagicDNS 名称
                        |
              Windows 账户认证 → 远程桌面
~~~

对于个人非商业用途，免费版通常已经足够。优先使用 MagicDNS、直接 P2P 连接及最小权限访问策略；在校园网等环境中，通过 tailscale ping 和 tailscale status 判断实际连接路径，而不要仅凭域名、虚拟 IP 或是否同一校园网判断。

## 参考资料

以下官方资料于 2026 年 11 月 28 日核对：

- [Tailscale：Pricing](https://tailscale.com/pricing)
- [Tailscale：Free pricing plans and discounts](https://tailscale.com/docs/account/manage-plans/free-plans-discounts)
- [Tailscale：Quickstart](https://tailscale.com/docs/how-to/quickstart)
- [Tailscale：Install on Windows](https://tailscale.com/docs/install/windows)
- [Tailscale：Inviting users vs sharing a device](https://tailscale.com/docs/reference/inviting-vs-sharing)
- [Tailscale：Custom coordination server](https://tailscale.com/docs/how-to/set-up-custom-coordination-server)
- [Tailscale：Access remote desktops using Windows RDP](https://tailscale.com/docs/solutions/access-remote-desktops-using-windows-rdp)
- [Tailscale：MagicDNS](https://tailscale.com/docs/features/magicdns)
- [Tailscale：Tailnet names and types](https://tailscale.com/docs/concepts/tailnet-name)
- [Tailscale：DNS in Tailscale](https://tailscale.com/docs/reference/dns-in-tailscale)
- [Tailscale：Connection types](https://tailscale.com/docs/reference/connection-types)
- [Tailscale：Device connectivity](https://tailscale.com/docs/reference/device-connectivity)
- [Tailscale：CLI reference](https://tailscale.com/docs/reference/tailscale-cli)
- [Tailscale：Run unattended](https://tailscale.com/docs/how-to/run-unattended)
- [Tailscale：Key expiry](https://tailscale.com/docs/features/access-control/key-expiry)
- [Microsoft Learn：Enable Remote Desktop on your PC](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/remotepc/remote-desktop-allow-access)
