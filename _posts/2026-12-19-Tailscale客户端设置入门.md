---
layout: single
title: "Tailscale 入门：Windows 客户端六项设置详解与推荐配置"
slug: "tailscale-windows-settings-guide"
excerpt: "从 DNS、入站连接、子网路由到无人值守和出口节点，理解每个开关的作用，并按实际使用场景选择配置。"
categories: 技术 网络
tags: [Tailscale, Windows, VPN, DNS, 子网路由]
hidden: false
---

刚开始使用 Tailscale 时，很容易把它当成传统的全局 VPN，或者认为设置中的开关全部打开才好。实际上，这些选项解决的是不同的问题。本篇以 Windows 客户端 Settings 页面为例，介绍六项常见设置。

## 1. 先理解 Tailscale 的工作方式

Tailscale 基于 WireGuard 构建加密的设备互联网络（tailnet）。加入同一 tailnet 且具有访问权限的设备，可以通过 Tailscale 地址（常见 IPv4 地址为 100.x.y.z，实际范围为 100.64.0.0/10）互相通信。

例如，家里的电脑与出差携带的笔记本都安装 Tailscale 后，笔记本可以访问家中电脑提供的远程桌面或文件共享服务。通常不必在家用路由器上做公网端口映射。

需要区分三种流量：

- **设备互联**：访问另一台安装 Tailscale 的设备。
- **子网路由（Subnet router）**：通过一台 Tailscale 设备访问其所在局域网中的其他设备，例如没有安装 Tailscale 的打印机。
- **出口节点（Exit node）**：通过指定设备访问公网，例如让笔记本使用家中宽带的公网出口。

普通设备互联不等于全局代理。没有选择出口节点时，普通公网流量通常仍走原来的网络，但 DNS 设置和已接受的子网路由仍可能影响部分连接。

### 1.1 是否需要额外的外部服务器？

一般情况下，普通用户不必额外购买或租用云服务器。需要区分作为访问目标或网关的设备，以及两台设备通信时可能使用的中继服务器。

| 使用方式 | 需要准备的设备 | 是否必须额外购买外部服务器 |
| --- | --- | --- |
| 设备互联 | 两台安装 Tailscale 的设备 | 否 |
| 子网路由 | 访问端及远端已配置的子网路由器 | 否，可使用远端已有电脑 |
| 出口节点 | 访问端及可正常访问互联网的出口设备 | 否，可使用家中已有电脑 |

以上三种功能中，访问端与目标 Tailscale 设备之间的实际连接均可能采用以下通信路径：

| 通信方式 | 实际数据是否经过额外中继 | 中继由谁提供 | 用户是否需要额外部署服务器 |
| --- | --- | --- | --- |
| P2P 直连 | 否 | 无 | 否 |
| DERP 中继 | 是 | 默认由 Tailscale 官方提供 | 否 |
| Peer Relay 对等中继 | 是 | 用户自己指定的另一台 tailnet 设备 | 需要配置第三台设备，但不一定购买云服务器 |

官方托管模式仍依赖 Tailscale 的协调服务来管理设备身份、密钥信息及网络策略，初始连接也可能借助 DERP。直连时，业务数据不需要经过额外的中继服务器。

如果直连失败，客户端会尝试可用的 Peer Relay，否则使用 DERP。因此，没有公网 IP 也不意味着必须购买服务器。三种路径均使用 WireGuard 加密。

详细通信原理、服务器来源、部署要求和诊断命令，请参阅 [Tailscale 入门：P2P、DERP 和 Peer Relay 通信原理与连接测试]({% post_url 2026-12-19-Tailscale通信方式与DERP中继 %})。

## 2. 六项设置速查

| 英文设置 | 中文含义 | 普通个人电脑建议 |
| --- | --- | --- |
| Tailscale DNS | 使用 tailnet 的 DNS 配置 | 开，出现解析冲突时排查 |
| Allow incoming connections | 允许其他设备主动连接本机 | 需要被访问时开 |
| Use subnet routers | 使用其他设备提供的子网路由 | 无需求时关 |
| Run unattended | 无人值守运行 | 普通笔记本关，常驻主机开 |
| Run as exit node | 将本机设为出口节点 | 无需求时关 |
| Allow local network access | 使用出口节点时允许访问本地局域网 | 按需开启 |

以上是按需启用的建议，不是软件出厂默认值。官方文档说明，Windows 客户端默认接受子网路由；如果没有访问远端物理局域网的需求，可以主动关闭。

## 3. Tailscale DNS

DNS 的作用是把设备名称或域名转换成 IP 地址。开启该选项后，本机会遵循 tailnet 的 DNS 配置，例如 MagicDNS、全局 DNS 和分域 DNS。

举例：家中电脑叫 home-pc。启用 MagicDNS 并接受相应配置后，可以使用设备名称访问它，而不必记住 Tailscale IP。具体名称以管理后台显示为准。

**什么时候开启？** 希望用设备名称连接、需要组织内部域名解析时开启。只用 IP 地址互联，或者发现与本地 DNS、其他 VPN 的解析配置冲突时，可以临时关闭对照测试。

关闭此项不等于断开 Tailscale；设备之间仍可通过允许访问的 IP 通信。但使用出口节点时还有专门的 DNS 行为，不能仅凭此开关判断所有 DNS 请求的实际路径。

## 4. Allow incoming connections

这个开关决定本机是否接受其他 tailnet 设备主动发起的连接。

例如，笔记本需要远程桌面连接家中电脑，家中电脑应开启此项。如果笔记本只负责访问其他设备，不希望其他设备主动访问自己，可以关闭。关闭后仍能主动发起连接并接收相应的响应，但不会接受其他设备主动发起的 Tailscale 连接，包括普通 ping。

开启并不意味着任何互联网用户都能访问本机，也不会自动启动远程桌面或文件共享服务。实际连接还需要符合 tailnet 访问策略、Windows 防火墙以及应用服务本身的配置。

**建议：** 对需要远程访问的电脑开启；仅作为访问端使用的设备可关闭。

## 5. Use subnet routers

子网路由用于访问没有安装 Tailscale 的远端局域网设备。

假设家中有一台安装 Tailscale 的电脑，以及地址为 192.168.10.50 的打印机。外出的笔记本若想访问这台打印机，可以由家中电脑提供通往 192.168.10.0/24 的子网路由。

    外出笔记本 → Tailscale 加密连接 → 家中子网路由器 → 家中打印机

**外部服务器需求：** 家中已有电脑可以充当子网路由器，无须额外租用服务器。笔记本到该电脑的一段可直连，也可自动经官方 DERP 或已配置的 Peer Relay 中转；打印机本身不需要安装 Tailscale。

开启 Use subnet routers 的是访问端，意思是接受已发布的子网路由，并不是把本机设置为子网路由器。提供路由的设备需要另外配置路由发布、转发能力，并在管理后台批准相应路由及设置访问权限。

**建议：** 只连接已安装 Tailscale 的设备时可以关闭；需要访问远端 NAS、打印机、路由器等局域网设备时开启。尽量发布实际需要的网段或主机路由，避免与本地地址段重叠。

## 6. Run unattended

Windows 注销用户后，仍然希望 Tailscale 保持在线，就需要无人值守运行模式。启用后，客户端可在用户注销或系统重启后继续以配置好的身份运行。

适合长期在线的家庭服务器、远程桌面主机、子网路由器和出口节点。普通笔记本如果只在登录期间使用，则不一定需要开启。

注意：无人值守不能让已经关机或处于不支持网络连接的睡眠状态的电脑保持在线，也不能代替远程桌面服务配置。常驻主机还应检查电源管理和设备密钥有效期。

## 7. Run as exit node

开启这个选项意味着本机愿意为其他 tailnet 设备提供公网访问出口。

    外出笔记本 → Tailscale 加密连接 → 家中出口节点 → 公网网站

例如，在外面使用公共 Wi-Fi 时，可以选择家中的电脑作为出口节点，让普通公网流量通过家中网络访问互联网。网站通常看到的是家中网络的公网出口 IP。

**外部服务器需求：** 家中电脑本身即可作为出口节点，不必另购公网服务器。这里的 Tailscale 加密连接可能是直连，也可能经官方 DERP 或自有 Peer Relay。中继负责传输到家中电脑，而公网网站的访问出口仍然是家中电脑，两者职责不同。

配置分为三个步骤：出口设备开启 Run as exit node；管理员在后台批准；访问端在 Use exit node 菜单中主动选择对应设备，并满足访问策略。

这里最容易混淆的是：**Run as exit node 是提供出口，Use exit node 是使用出口。** 前者打开不会自动让自己的浏览流量通过其他电脑，也不会强制所有设备使用本机。

**建议：** 普通个人电脑关闭，只有明确希望提供公网出口的常驻设备才开启。注意出口设备的带宽、电源和网络稳定性；出口节点到目标网站的连接仍应依赖 HTTPS 等应用层加密。

## 8. Allow local network access

这个选项主要在本机已经选择其他设备作为出口节点时有意义。默认情况下，使用出口节点的客户端不能直接访问自己的本地局域网。开启此项会为本地局域网流量提供例外，而普通公网流量继续走出口节点。

例如，笔记本在办公室使用家中出口节点上网，同时需要访问办公室的打印机：

    笔记本 → 办公室打印机（直接访问本地局域网）
    笔记本 → 家中出口节点 → 公网网站

这里的“本地”指笔记本当前连接的局域网，不是出口节点所在的远端局域网。需要访问远端局域网时，应考虑子网路由。

**建议：** 不使用出口节点时保持关闭即可；使用出口节点且需要访问可信本地局域网时开启。在不可信公共 Wi-Fi 环境下，没有必要就不要开启。

## 9. 按使用场景选择配置

| 设置 | 普通笔记本，仅主动访问 | 家中远程桌面主机 | 外出访问远端打印机 | 家中专用出口节点 |
| --- | --- | --- | --- | --- |
| Tailscale DNS | 开 | 开 | 开 | 开 |
| Allow incoming connections | 可关 | 开 | 可关 | 按本机服务需求 |
| Use subnet routers | 关 | 按需 | 开 | 按需 |
| Run unattended | 关 | 开 | 关 | 开 |
| Run as exit node | 关 | 关 | 关 | 开 |
| Allow local network access | 关 | 关 | 关 | 关 |

如果笔记本另外选择了出口节点，并且需要访问当前局域网中的设备，再按需开启 Allow local network access。

对于刚入门、只想让自己的电脑和手机互联的用户，通常不需要配置子网路由或出口节点。先确认设备之间能正常通信，再逐步增加功能。

## 10. 与其他 VPN、DNS 或 WebDAV 同时使用时如何排查

Tailscale 即使没有选择出口节点，也可能因为 DNS 或子网路由影响某些域名和地址的连接。与 Clash 等代理工具同时使用时，尤其值得检查 DNS 与路由是否重叠。

可以在 PowerShell 中使用以下只读命令检查：

~~~powershell
tailscale status
tailscale ping home-pc
Get-DnsClientServerAddress
Get-NetRoute -AddressFamily IPv4
Resolve-DnsName example.com
Test-NetConnection example.com -Port 443
~~~

将 home-pc 和 example.com 替换为实际设备名和服务域名。排查时先记录原始配置，再一次只改变一个变量：确认没有选择出口节点、临时关闭 Tailscale DNS、临时关闭子网路由，或者断开 Tailscale 进行对照。完成后恢复需要的设置。

如果 WebDAV 返回 HTTP 500，说明某个 HTTP 服务或中间网关返回了服务器错误；不能仅凭这个状态码认定是 Tailscale 引起的。还应检查 WebDAV 服务端日志、反向代理、存储空间和具体请求。网络路径变化可能是间接因素，但需要对照测试证明。

## 11. 总结

记住三个区别即可：接受子网路由不是发布子网路由；提供出口节点不是使用出口节点；允许本地网络访问不是允许远端设备访问本机。根据实际用途启用功能，比全部打开更容易维护和排查问题。

## 参考资料

- [Tailscale 官方文档：Connection types](https://tailscale.com/docs/reference/connection-types)
- [Tailscale 官方文档：DERP servers](https://tailscale.com/docs/reference/derp-servers)
- [Tailscale 官方文档：Manage client preferences](https://tailscale.com/docs/features/client/manage-preferences?tab=windows)
- [Tailscale 官方文档：Run unattended](https://tailscale.com/docs/how-to/run-unattended)
- [Tailscale 官方文档：Exit nodes](https://tailscale.com/docs/features/exit-nodes?tab=windows)
- [Tailscale 官方文档：Use an exit node](https://tailscale.com/docs/features/exit-nodes/use?tab=windows)
