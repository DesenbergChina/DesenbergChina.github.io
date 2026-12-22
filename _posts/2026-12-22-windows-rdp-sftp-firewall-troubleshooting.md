---
layout: single
title: "Windows 远程桌面能连接，但 SFTP 超时：OpenSSH 与防火墙排查记录"
slug: "windows-rdp-sftp-firewall-tailscale"
excerpt: "记录一次 Windows 局域网连接故障：RDP 正常而 SFTP 超时，如何检查 OpenSSH 监听、Windows 防火墙网络配置文件、来源 IP 和 Tailscale 虚拟网卡。"
categories: 技术 Windows 网络
tags: [Windows, OpenSSH, SSH, SFTP, RDP, Windows Defender Firewall, Tailscale, PowerShell]
hidden: false
---

## 1. 故障现象与排查背景

这次遇到的问题是：两台 Windows 电脑位于局域网中，使用远端电脑的局域网 IP 可以正常连接远程桌面（RDP），但使用同一个 IP 连接 SFTP 时一直超时。

乍看之下，这似乎很矛盾：既然远程桌面可以连接，为什么文件传输却不行？

关键在于：**RDP 和 SFTP 使用不同的服务、协议端口及防火墙规则。一个端口可以访问，不代表同一台电脑上的其他端口也可以访问。**

本次排查确认的环境信息如下：

| 项目 | 本地电脑 | 远端电脑 |
| --- | --- | --- |
| 网络位置 | 局域网 | 局域网 |
| Windows 网络配置文件 | Private（专用网络） | Public（公用网络） |
| 连接方式 | 发起连接 | 接收连接 |
| RDP | 可以连接 | 远程桌面服务正常 |
| SFTP | 连接超时 | OpenSSH Server 服务显示 Running |

在远端电脑上检查到的 OpenSSH 防火墙规则为：

~~~text
DisplayName : OpenSSH SSH Server (sshd)
Enabled     : True
Direction   : Inbound
Action      : Allow
Profile     : Private
~~~

而远端电脑执行 Get-NetConnectionProfile 后，实际网络类型为：

~~~text
NetworkCategory : Public
~~~

这就发现了一个明确的配置不匹配：**SSH 入站允许规则只适用于 Private 网络，而远端电脑当前使用的是 Public 网络。**

这很可能解释了 SFTP 超时现象，但需要注意：发现规则不匹配不等于已经证明它是唯一故障原因。添加正确的防火墙规则后，还需要重新测试 TCP 22 端口，才能确认连接是否恢复。

## 2. 为什么 RDP 可以连接，SFTP 却超时？

### 2.1 两种服务使用不同的端口

| 项目 | 远程桌面（RDP） | SFTP |
| --- | --- | --- |
| 底层服务 | Remote Desktop Services | OpenSSH Server（sshd） |
| 常见 TCP 端口 | 3389 | 22 |
| 主要用途 | 远程操作桌面 | 通过 SSH 安全传输文件 |
| 防火墙规则 | 独立规则 | 独立规则 |

SFTP 是 SSH 提供的文件传输子系统，通常通过 TCP 22 端口建立连接。RDP 则使用自己的远程桌面服务和防火墙规则。

因此，RDP 成功只能说明远端电脑的远程桌面连接路径可用，不能证明 SSH 的 TCP 22 端口也已放行。

可以把两种连接理解为：

~~~text
本地电脑                         远端电脑
   |                                |
   |------ TCP 3389 --------------->| RDP 服务
   |          连接成功               |
   |                                |
   |------ TCP 22 ----------------->| SSH / SFTP 服务
   |          连接超时               |
~~~

### 2.2 服务正在运行，不代表端口一定可以访问

在远端电脑上执行：

~~~powershell
Get-Service sshd
~~~

如果返回 Running，只能说明 OpenSSH 服务处于运行状态。还需要确认它是否正在监听预期端口：

~~~powershell
Get-NetTCPConnection -LocalPort 22 -State Listen |
    Format-Table LocalAddress, LocalPort, State
~~~

如果没有监听记录，就需要继续检查 SSH 服务配置和监听端口。

## 3. 先检查远端电脑，而不是只看本地电脑

Windows Defender 防火墙的入站规则是在接收连接的电脑上执行匹配的。

因此，当本地电脑连接远端电脑时，应重点检查**远端电脑的网络配置文件和入站规则**。

本地电脑是 Private，并不能让远端电脑的 Private 防火墙规则生效。

### 3.1 查看远端电脑的网络配置文件

在远端电脑 PowerShell 中执行：

~~~powershell
Get-NetConnectionProfile |
    Format-Table Name, InterfaceAlias, NetworkCategory
~~~

重点关注：

| NetworkCategory | 含义 |
| --- | --- |
| Private | 专用网络，适合可信的家庭或办公网络 |
| Public | 公用网络，适合机场、咖啡馆等不可信网络 |
| DomainAuthenticated | 域身份验证网络 |

注意，如果电脑有多个网络接口，应结合 InterfaceAlias 判断实际承载局域网连接的是哪一块网卡，不能只看一条不相关的网络配置记录。

### 3.2 查看 OpenSSH 防火墙规则

Windows 安装 OpenSSH Server 后，通常会创建名为 OpenSSH-Server-In-TCP 的入站规则。可以执行：

~~~powershell
Get-NetFirewallRule -Name "OpenSSH-Server-In-TCP" |
    Format-List DisplayName, Enabled, Direction, Action, Profile
~~~

如果系统中的规则名称不同，可以先搜索：

~~~powershell
Get-NetFirewallRule |
    Where-Object { $_.DisplayName -like "*OpenSSH*" } |
    Format-Table Name, DisplayName, Enabled, Direction, Action, Profile
~~~

重点检查：

- Enabled：规则是否启用。
- Direction：是否为 Inbound（入站）。
- Action：是否为 Allow（允许）。
- Profile：规则适用于哪一种网络配置文件。

本次发现的关键问题就是：规则的 Profile 为 Private，但远端电脑的实际网络配置文件为 Public。

Microsoft 文档说明，防火墙规则只有在本机当前活动的网络配置文件与规则指定的 Profile 相匹配时才会生效。Private 规则不会因为连接发起方是 Private 网络就自动适用于远端电脑的 Public 网络。

## 4. 先验证 SSH 本机监听，再测试远端端口

建议按照以下顺序进行，避免一开始就修改防火墙。

### 4.1 在远端电脑检查 SSH 服务和监听

~~~powershell
# 检查服务状态
Get-Service sshd

# 检查 TCP 22 是否处于监听状态
Get-NetTCPConnection -LocalPort 22 -State Listen |
    Format-Table LocalAddress, LocalPort, State

# 测试远端电脑自身能否连接本机 SSH
Test-NetConnection 127.0.0.1 -Port 22
~~~

如果本机回环地址测试失败，优先检查 SSH 监听配置和服务状态，不要先把问题归因于局域网防火墙。

### 4.2 在本地电脑测试远端 TCP 22

~~~powershell
$target = "192.168.1.100"  # 替换为远端电脑的实际局域网 IP

Test-NetConnection $target -Port 22
~~~

重点关注：

~~~text
TcpTestSucceeded : True
~~~

| 结果 | 排查方向 |
| --- | --- |
| True | TCP 端口可达，继续检查 SSH 握手、认证和 SFTP 子系统 |
| False | 检查远端监听、Windows 防火墙、路由及访问控制 |

如果 TCP 22 可以连接，但 SFTP 客户端仍失败，可以使用 Windows 自带的 SSH 命令查看详细过程：

~~~powershell
ssh -vvv -o ConnectTimeout=10 用户名@远端IP
~~~

也可以直接测试 SFTP：

~~~powershell
sftp -vvv -o ConnectTimeout=10 用户名@远端IP
~~~

如果连接还没有进入 SSH 握手阶段就超时，通常应继续排查网络路径和防火墙；如果已经建立 TCP 连接，再根据 SSH 握手、认证或 subsystem 的具体错误继续定位。

## 5. 不改变 Public 网络类型，单独放行 SSH

发现网络配置文件不匹配后，有两种处理思路：

1. 如果远端电脑所在网络确实可信，可以将网络配置文件改为 Private。
2. 如果希望继续保留 Public，则单独创建一条适用于 Public 的 SSH 入站规则。

第二种方式可以保持当前网络安全分类不变，本文采用这种方式说明。

### 5.1 允许远端电脑所在的本地子网

如果确认远端电脑所在的局域网可信，可以在远端电脑的管理员 PowerShell 中执行：

~~~powershell
New-NetFirewallRule `
    -Name "OpenSSH-Public-LAN" `
    -DisplayName "OpenSSH - Public LAN Only" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 22 `
    -RemoteAddress LocalSubnet `
    -Profile Public `
    -Action Allow
~~~

这里几个关键参数的含义是：

| 参数 | 作用 |
| --- | --- |
| Direction Inbound | 只处理入站连接 |
| Protocol TCP | 只允许 TCP 协议 |
| LocalPort 22 | 只开放 SSH 默认端口 |
| RemoteAddress LocalSubnet | 只允许来源属于远端电脑本地子网的地址 |
| Profile Public | 仅在远端电脑处于 Public 网络时应用 |
| Action Allow | 允许匹配的连接 |

**LocalSubnet 不是固定的 192.168.0.0/16。** 它是 Windows 防火墙支持的动态地址关键字，表示与本机相连的本地子网。实际范围取决于本机网络接口及其子网配置。

例如，假设远端电脑的局域网地址是 192.168.1.100，子网掩码为 255.255.255.0，那么它所在的子网通常是 192.168.1.0/24。

此时，同一子网中的其他设备可能匹配 LocalSubnet。

需要注意：如果远端电脑连接的是酒店、校园、机场或其他共享的不可信网络，LocalSubnet 可能包含同一共享网络中的其他设备，不宜直接向整个子网开放 SSH。

### 5.2 只允许指定的本地电脑访问

如果只需要一台固定电脑连接，建议把来源地址限制为具体 IP。

例如，假设本地电脑在远端看来使用的地址是 192.168.1.50：

~~~powershell
New-NetFirewallRule `
    -Name "OpenSSH-Public-OneClient" `
    -DisplayName "OpenSSH - Allow One LAN Client" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 22 `
    -RemoteAddress "192.168.1.50/32" `
    -Profile Public `
    -Action Allow
~~~

其中 /32 表示只匹配一个 IPv4 地址。

如果本地电脑的 IP 地址由 DHCP 动态分配，建议在路由器中为它保留固定地址，否则地址变化后需要更新防火墙规则。

### 5.3 如何撤销新增规则？

如果规则不再需要，可以单独删除：

~~~powershell
Remove-NetFirewallRule -Name "OpenSSH-Public-LAN"
~~~

或者：

~~~powershell
Remove-NetFirewallRule -Name "OpenSSH-Public-OneClient"
~~~

这不会删除原有 OpenSSH 防火墙规则，也不会修改网络配置文件。

## 6. 如果还需要通过 Tailscale 连接 SFTP

除了局域网 IP，这次排查还涉及 Tailscale 虚拟网卡和虚拟 IP 的访问控制。

这里需要区分两种情况：**直接连接远端电脑的 Tailscale IP**，以及**通过 Tailscale 子网路由访问远端电脑的局域网 IP**。这两种方式在远端电脑看来，来源地址和入站网卡可能不同。

### 6.1 Tailscale 默认 IPv4 地址范围

Tailscale 默认从 RFC 6598 定义的 CGNAT 共享地址空间中为设备分配 IPv4 地址：

| 项目 | 数值 |
| --- | --- |
| CIDR | 100.64.0.0/10 |
| 起始地址 | 100.64.0.0 |
| 结束地址 | 100.127.255.255 |
| 子网掩码 | 255.192.0.0 |
| 地址总数 | 4,194,304 |

这个范围是 Tailscale 默认使用的地址池，但它并不是 Tailscale 独占的地址段，也不意味着其中所有地址都已分配给设备。

如果只允许自己的某一台 Tailscale 设备访问，不必开放整个 /10。可以先在本地电脑执行：

~~~powershell
tailscale ip -4
~~~

假设得到本地电脑的 Tailscale IP 为 100.85.10.20，那么只允许该设备时可以使用：

~~~powershell
-RemoteAddress "100.85.10.20/32"
~~~

如果确实需要允许整个 Tailnet 中的设备访问，才考虑使用 100.64.0.0/10，并结合 Tailscale 网卡限制。

Tailscale 的 IPv6 地址则使用 fd7a:115c:a1e0::/48 前缀。如果只允许一台设备，优先使用它实际的 Tailscale IPv6 地址，并以 /128 限定单个地址。

### 6.2 通过 InterfaceAlias 指定 Tailscale 网卡

Windows 防火墙还可以限制连接必须通过某一块具体的网络接口进入。

先在远端电脑执行：

~~~powershell
Get-NetAdapter |
    Format-Table Name, InterfaceDescription, Status
~~~

找到 Tailscale 对应的网卡名称。注意，实际名称应以本机输出为准，不要直接假定一定叫 Tailscale。

假设网卡名称确实为 Tailscale，本地电脑的 Tailscale IPv4 地址为 100.85.10.20，可以在远端电脑创建规则：

~~~powershell
$TailscaleInterface = "Tailscale"  # 替换为远端电脑实际的网卡 Name
$ClientTailscaleIP = "100.85.10.20" # 替换为本地电脑的 Tailscale IP

New-NetFirewallRule `
    -Name "OpenSSH-Tailscale" `
    -DisplayName "OpenSSH - Tailscale Only" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 22 `
    -InterfaceAlias $TailscaleInterface `
    -RemoteAddress "$ClientTailscaleIP/32" `
    -Profile Any `
    -Action Allow
~~~

这里有两个独立的限制：

- InterfaceAlias：限制连接必须从指定的 Tailscale 网卡进入。
- RemoteAddress：限制连接来源必须是指定的 Tailscale IP。

Profile Any 表示不限制 Public、Private 或 DomainAuthenticated 网络配置文件，但它不会取消网卡和来源地址限制。

如果希望允许整个 Tailnet，可以把 RemoteAddress 改为 100.64.0.0/10；如果使用 IPv6，也可以按实际需求增加对应的 IPv6 地址或网段。

### 6.3 InterfaceAlias 和 InterfaceType 有什么区别？

这两个属性很容易混淆：

| 属性 | 含义 | 示例 |
| --- | --- | --- |
| InterfaceType | 网卡类别 | Any、Wired、Wireless、RemoteAccess |
| InterfaceAlias | 具体网卡别名 | Tailscale、以太网、Wi-Fi |

Windows 防火墙图形界面中的“接口类型”设置，是对网卡类别进行限制，不等同于指定某一块名为 Tailscale 的具体网卡。

PowerShell 可以通过 InterfaceAlias 实现更精细的限制。

检查规则是否绑定了指定网卡：

~~~powershell
Get-NetFirewallRule -Name "OpenSSH-Tailscale" -PolicyStore ActiveStore |
    Get-NetFirewallInterfaceFilter |
    Format-List *
~~~

检查接口类型：

~~~powershell
Get-NetFirewallRule -Name "OpenSSH-Tailscale" |
    Get-NetFirewallInterfaceTypeFilter |
    Format-List *
~~~

如果输出显示 InterfaceAlias 为 Tailscale，就说明规则中包含了具体网卡别名限制。GUI 中看不到这个属性，并不代表规则没有生效。

### 6.4 特别注意：通过子网路由访问时，来源 IP 可能改变

如果本地电脑直接连接远端电脑的 Tailscale IP，通常是通过 Tailscale 虚拟网卡进入远端电脑，远端看到的来源地址是本地设备的 Tailscale IP。

但如果本地电脑通过 Tailscale 子网路由访问远端电脑的局域网 IP，情况可能不同。

Tailscale 子网路由默认启用 SNAT（源网络地址转换）。这意味着远端局域网设备看到的来源地址可能是子网路由器的局域网 IP，而不是原始客户端的 Tailscale IP。

因此：

- 连接远端 Tailscale IP：可以考虑绑定 Tailscale 网卡，并限制来源为本地 Tailscale IP。
- 连接远端局域网 IP，且流量经过子网路由：应先确认远端实际看到的来源 IP 和入站网卡，再设置防火墙规则。
- 不要因为客户端使用了 Tailscale，就直接认定远端电脑收到的连接一定来自 Tailscale 网卡。

这也是为什么不能把所有 Tailscale 访问场景都简单地用一条 InterfaceAlias 规则解决。

## 7. 最终验证与排查顺序

新增规则后，建议从本地电脑重新测试：

~~~powershell
$target = "远端电脑IP"

Test-NetConnection $target -Port 22
~~~

如果返回：

~~~text
TcpTestSucceeded : True
~~~

说明 TCP 22 端口已经可以建立连接。随后再使用 SFTP 客户端或命令行验证 SSH 认证和文件传输。

如果仍然失败，建议按以下顺序排查：

1. 远端电脑的 sshd 服务是否运行。
2. 远端电脑是否监听 TCP 22。
3. 远端电脑当前的网络配置文件是否与防火墙规则 Profile 匹配。
4. 防火墙规则是否启用，来源地址、目标端口和接口别名是否匹配。
5. 本地电脑到远端电脑的路由是否正确。
6. 如果使用 Tailscale，检查 Tailnet ACL / Grants、实际连接路径和子网路由 SNAT。
7. 如果 TCP 连接成功但 SFTP 仍失败，再检查 SSH 认证和 SFTP subsystem。

查看防火墙规则的有效配置时，可以使用 ActiveStore：

~~~powershell
$rule = Get-NetFirewallRule -Name "OpenSSH-Tailscale" -PolicyStore ActiveStore

$rule | Format-List Name, DisplayName, Enabled, Direction, Action, Profile

$rule | Get-NetFirewallAddressFilter
$rule | Get-NetFirewallPortFilter
$rule | Get-NetFirewallInterfaceFilter
$rule | Get-NetFirewallInterfaceTypeFilter
~~~

ActiveStore 用于查看当前生效的防火墙策略，比只查看某条规则的创建参数更适合核对最终配置。

## 8. 本次排查的结论

这次故障最重要的发现，不是 OpenSSH 服务没有启动，而是**远端电脑的网络配置文件与 SSH 入站防火墙规则的 Profile 不匹配**：

- 远端 OpenSSH 服务显示 Running。
- SSH 入站规则已启用，方向为 Inbound，动作是 Allow。
- 规则 Profile 为 Private。
- 远端电脑实际网络类型为 Public。
- 本地电脑是 Private，但这不会改变远端电脑的防火墙配置文件。

因此，排查 Windows 入站连接时，应该始终以接收连接的电脑为中心，检查它的网络配置文件、监听端口、入站规则和实际来源地址。

对于固定的两台电脑，优先限制到具体来源 IP；如果通过 Tailscale 连接，可以进一步绑定 Tailscale 网卡。不要为了让一个端口能够连接，就直接关闭防火墙或把 SSH 暴露给所有来源。

**最后还要强调：本次记录确认了防火墙规则与网络配置文件不匹配，但当前排查记录没有包含新增规则后的最终成功测试结果。因此，不能把这一问题写成已经完成最终验证的修复案例。**

## 参考资料

- [Microsoft Learn：New-NetFirewallRule](https://learn.microsoft.com/zh-cn/powershell/module/netsecurity/new-netfirewallrule)
- [Microsoft Learn：Get-NetConnectionProfile](https://learn.microsoft.com/zh-cn/powershell/module/netconnection/get-netconnectionprofile)
- [Microsoft Learn：Get-NetFirewallInterfaceFilter](https://learn.microsoft.com/zh-cn/powershell/module/netsecurity/get-netfirewallinterfacefilter)
- [Microsoft Learn：Windows OpenSSH 安装与首次使用](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse)
- [Tailscale：Tailscale IP addresses](https://tailscale.com/docs/concepts/tailscale-ip-addresses)
- [Tailscale：IPv6 support](https://tailscale.com/docs/concepts/ipv6)
- [Tailscale：Subnet routers](https://tailscale.com/docs/features/subnet-routers)
- [RFC 6598：IANA-Reserved IPv4 Prefix for Shared Address Space](https://www.rfc-editor.org/rfc/rfc6598)

关于 Tailscale 的组网、远程桌面与通信路径，还可以参阅：

- [Tailscale 虚拟组网入门：跨网络连接 Windows 远程桌面与 MagicDNS]({% post_url 2026-11-28-Tailscale虚拟组网与Windows远程桌面 %})
- [Tailscale 通信方式与 DERP 中继]({% post_url 2026-12-19-Tailscale通信方式与DERP中继 %})
- [路由跟踪入门：路由跟踪的必要条件是什么？]({% post_url 2026-12-19-ICMP与路由跟踪原理 %})
