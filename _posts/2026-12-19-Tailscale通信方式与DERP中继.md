---
layout: single
title: "Tailscale 入门：P2P、DERP 和 Peer Relay 通信原理与连接测试"
slug: "tailscale-connection-types-and-derp"
excerpt: "解释跨网络设备如何建立连接、是否需要额外服务器、DERP 的来源与安全性，以及如何用 Windows PowerShell 判断实际通信路径。"
categories: 技术 网络
tags: [Tailscale, WireGuard, NAT, DERP, Peer Relay, Windows]
hidden: false
---

在上一篇 [Tailscale Windows 客户端设置入门]({% post_url 2026-12-19-Tailscale客户端设置入门 %}) 中，我们介绍了设备互联、子网路由和出口节点。一个很自然的问题是：外出的笔记本与家中电脑不在同一个局域网，甚至都没有独立公网 IP，它们究竟如何通信？是否必须购买一台公网服务器？

答案是：**普通用户通常不需要购买服务器。Tailscale 优先建立直接连接，无法直连时自动利用可用的中继。**

## 1. 先区分访问目标与通信路径

设备互联、子网路由和出口节点决定的是访问什么；P2P、Peer Relay 和 DERP 决定的是两台 Tailscale 设备之间的数据如何传输。两者并不冲突。

~~~text
设备互联：笔记本 → 家中电脑
子网路由：笔记本 → 家中子网路由器 → 局域网打印机
出口节点：笔记本 → 家中出口节点 → 公网网站
~~~

上面每条路径的第一段均可能通过 P2P、Peer Relay 或 DERP 实现。出口节点并不等于 DERP 中继。

## 2. 三种通信方式与外部服务器需求

| 比较项目 | P2P 直连 | Peer Relay 对等中继 | DERP 中继 |
| --- | --- | --- | --- |
| 数据路径 | 两台设备直接通信 | 经另一台 tailnet 设备 | 经 DERP 服务器 |
| 是否额外需要中继设备 | 否 | 是，自己准备第三台设备 | 是，但官方默认已提供 |
| 是否必须购买云服务器 | 否 | 否，可复用符合条件的设备 | 否 |
| 是否需要自行配置中继 | 否 | 是 | 官方 DERP 不需要 |
| 主要传输方式 | UDP | UDP | 通常 TCP 443 |
| 端到端加密 | WireGuard | WireGuard | WireGuard |
| 性能 | 通常最好 | 取决于中继位置与网络 | 共享资源，可能较慢 |

表中“不需要额外服务器”不代表完全不依赖外部服务：采用官方托管方案时，Tailscale 仍利用协调服务管理身份、设备信息、公钥和网络策略，并可能借助 DERP 完成初始连接协商。直连建立后，业务数据不经中继。

## 3. P2P：不同网络也可能直接通信

家中电脑与外出笔记本即使都处于 NAT 路由器之后，也不一定需要第三方转发业务数据。NAT 会把内部设备发出的数据映射到外部地址和端口。

Tailscale 借助 STUN 等机制探测对外地址与端口，交换连接信息，并尝试让两端相互发送 UDP 数据，形成可双向使用的连接。这就是 NAT 穿透，常称为 UDP 打洞。

~~~text
        协调服务 / DERP / STUN
           协助连接协商
            /         \
外出笔记本 → NAT ← UDP → NAT ← 家中电脑
            建立直接加密通道
~~~

成功与否取决于双方的 NAT、IPv6 可达性、防火墙和 UDP 网络条件。两台设备处于不同网络本身不是直连失败的原因；运营商多层 NAT、严格 NAT 或 UDP 被封锁才可能带来困难。

通常不必手动做端口映射。需要优化时，先诊断两端网络；在自己控制的网络中再考虑有针对性地放行 UDP，不要直接关闭防火墙或暴露远程桌面、SMB 等业务端口。

## 4. DERP：Tailscale 官方中继是从哪里来的？

DERP 是 Designated Encrypted Relay for Packets 的缩写，是 Tailscale 用来辅助设备连接并中转加密数据的协议和服务。

Tailscale 公司运营分布在全球多个地区的 DERP 网络，底层基础设施可以来自不同云服务商或托管平台。官方公开了 [DERP Map](https://controlplane.tailscale.com/derpmap/default)，客户端通常自动获得可用服务器信息。个人免费计划也可以使用官方中继，无须单独租用服务器。

~~~text
外出笔记本 ── TCP 443 ── DERP ── TCP 443 ── 家中电脑
                 转发 WireGuard 加密数据
~~~

两端各自主动向外建立连接，这使得 DERP 在不少限制入站连接或 UDP 的环境中仍然可用。前提是设备在线、能够访问所需官方服务，并且访问策略允许通信。网络若阻止相应的 TCP 连接，也可能失败。

DERP 不只是兜底传输路径，也会协助初始连接协商。它的地理位置、共享带宽和网络状况会影响延迟与速度。

### DERP 是否安全？

WireGuard 加密在发送设备完成，解密在接收设备完成。DERP 没有两端的私钥，不能直接解密经过它的正常业务流量。

不过，数据保密与完全匿名是两回事。中继可观察到连接的公网地址、公钥、时间和流量规模等元数据，也存在服务中断、限流等可用性风险。端到端加密也不能代替终端安全、访问权限和密钥管理。

使用出口节点时，Tailscale 的隧道加密在出口节点结束；出口节点到公网网站的通信仍需依赖 HTTPS 等应用层保护。

## 5. Peer Relay：使用自己的设备中转

如果频繁使用 DERP 且性能不足，可以选一台自己管理的设备作为对等中继。它可以是网络条件较好的电脑、服务器或云主机，不一定要购买 VPS；关键是两端都能访问该中继的 UDP 端口。

~~~text
外出笔记本 → 自有 Peer Relay → 家中电脑
~~~

基本配置步骤：

1. 准备一台受支持的设备，安装 Tailscale 并加入同一个 tailnet；参与设备应满足官方版本要求（文档列出 1.86 或更高）。
2. 在准备作为中继的设备上执行下列命令（40000 为示例 UDP 端口）。
3. 检查系统防火墙、云安全组及必要的路由器端口转发，确保需要使用中继的客户端可以访问该 UDP 端口。
4. 由管理员按官方文档配置包含 `tailscale.com/cap/relay` 能力的 grant，限制允许使用中继的设备范围，同时保留端点间所需的访问策略。
5. 在两端进行通信测试，观察是否出现 peer-relay。

~~~powershell
tailscale set --relay-server-port=40000
~~~

配置访问策略时，不应直接覆盖现有规则。公共网络完全阻断 UDP 时，Peer Relay 也可能不可用。

官方提供了 [Peer Relay 的完整配置与 grant 示例](https://tailscale.com/docs/features/peer-relay)。对初学者而言，先测试官方 DERP，再决定是否部署自有中继即可。

## 6. Tailscale 如何自动选择路径？

连接初期可能先经 DERP 建立通信，然后尝试升级到更合适的路径。稳定传输时一般优先直连；不能直连时，尝试可达且获准使用的 Peer Relay；否则继续使用 DERP。网络改变后还可能重新评估并切换。

因此，一次 ping 经过 DERP，并不能说明之后始终使用 DERP。

## 7. Windows PowerShell：测试实际连接方式

以下示例中的设备名和 IP 地址需要替换为实际目标。

### 7.1 检查当前网络

~~~powershell
tailscale version
tailscale netcheck
~~~

重点观察：

| 字段 | 含义 |
| --- | --- |
| UDP | STUN 的 UDP 探测是否成功 |
| IPv4 / IPv6 | 探测到的外部网络地址及可用性 |
| MappingVariesByDestIP | NAT 映射是否随目标变化 |
| PortMapping | 自动端口映射的探测结果 |
| Nearest DERP | 客户端测得的较优中继区域 |
| DERP latency | 各中继区域探测延迟 |

有 DERP 延迟结果并不等于已成功通过 DERP 与另一台设备通信。

### 7.2 检查 DERP 服务器本身

~~~powershell
tailscale debug derp-map
tailscale debug derp nue
~~~

第一条查看客户端使用的中继地图，第二条测试指定区域（nue 是纽伦堡的区域代码，以当前地图为准）。debug 子命令属于高级诊断功能，可能随版本变化；如不支持，使用 `tailscale debug --help` 查看。

### 7.3 测试两台设备的实际通信

~~~powershell
tailscale status
tailscale ping --c=10 --until-direct=false home-pc
tailscale status
~~~

`--until-direct=false` 表示直连成功后也继续测试，不是强制 DERP。

下面的第一行是一次实际诊断中观察到的路径与延迟示例，其余两行用于说明输出格式：

~~~text
via DERP(nue) in 437ms
via 203.0.113.10:41641 in 25ms
via peer-relay(192.0.2.10:40000:vni:1) in 40ms
~~~

| 输出特征 | 解释 |
| --- | --- |
| via DERP(nue) / relay | 经 DERP 中转 |
| via IP:端口 / direct | 设备直接通信 |
| via peer-relay / peer-relay | 经自有对等中继 |

第一行表示本次探测走纽伦堡区域的 DERP，往返延迟约 437 ms。它证明该次探测成功，但不能单凭这一条判断后续连接路径、文件传输速度或具体选路原因。若延迟持续较高，可在两端分别运行 netcheck，检查可用区域和 NAT 条件。

### 7.4 验证真实应用是否可用

~~~powershell
tailscale ping --tsmp home-pc
Test-NetConnection home-pc -Port 3389
Test-NetConnection home-pc -Port 445
~~~

TSMP 检查 Tailscale 的加密通信层；后两条分别检查远程桌面和 SMB 的 TCP 端口。需要目标端已开启相应服务，并允许相应访问。若未启用 MagicDNS，请替换成目标 Tailscale IP。只有真实应用连接成功，才能确认完整业务路径可用。

## 8. 如何确认 DERP 区域和服务器信息？

~~~powershell
$map = Invoke-RestMethod "https://controlplane.tailscale.com/derpmap/default"

$map.Regions.PSObject.Properties.Value |
    Select-Object RegionID, RegionCode, RegionName |
    Format-Table -AutoSize

$map.Regions.PSObject.Properties.Value |
    Where-Object { $_.RegionCode -eq "nue" } |
    Select-Object -ExpandProperty Nodes |
    Format-Table Name, HostName, IPv4, IPv6 -AutoSize
~~~

这是官方默认地图，并不一定与自定义 tailnet 的实际地图相同。公开地图会更新，排障优先参考客户端的实际诊断结果。

## 9. 需要自建服务器吗？

| 使用场景 | 建议 |
| --- | --- |
| 普通远程桌面、偶尔文件访问 | 直接安装 Tailscale，优先利用自动直连和官方 DERP |
| 经常通过 DERP 且延迟高 | 先排查两端网络和 NAT，再考虑 Peer Relay |
| 希望自主控制中继 | 自建 Peer Relay，或按需部署开源 derper |
| 希望自主控制协调服务 | 研究 Headscale 与自建 DERP 的组合，并核对功能兼容性 |

自建 DERP 是自行部署 Tailscale 的 DERP 服务程序，和 Peer Relay 不是同一功能。仅自建中继并不意味着已经替换官方协调服务。Headscale 是独立开源的协调服务替代实现，并不保证与官方所有功能等价。

## 10. 总结

普通用户使用 Tailscale 不必购买公网服务器，也不必保证两端都有公网 IP。它会根据网络条件自动选择通信方式。DERP 的主要代价通常是额外的网络延迟、共享资源和外部基础设施依赖，而不是失去 WireGuard 的端到端加密。

先用 netcheck 和 ping 诊断，再决定是否需要额外设备或服务器，是比较合理的入门顺序。

## 参考资料

- [官方文档：Connection types](https://tailscale.com/docs/reference/connection-types)
- [官方文档：DERP servers](https://tailscale.com/docs/reference/derp-servers)
- [官方文档：Tailscale Peer Relays](https://tailscale.com/docs/features/peer-relay)
- [官方文档：Device connectivity](https://tailscale.com/docs/reference/device-connectivity)
- [官方文档：Tailscale ping message types](https://tailscale.com/docs/reference/ping-types)
- [官方文档：Firewall ports](https://tailscale.com/docs/reference/faq/firewall-ports)
- [官方安全说明](https://tailscale.com/security)
- [DERP 服务端源码及说明](https://github.com/tailscale/tailscale/tree/main/cmd/derper)
- [Headscale 项目](https://github.com/juanfont/headscale)
