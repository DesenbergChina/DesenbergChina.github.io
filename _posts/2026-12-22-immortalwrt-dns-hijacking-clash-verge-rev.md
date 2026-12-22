---
layout: single
title: "ImmortalWrt DNS 劫持导致 Clash Verge Rev 域名解析异常：一次排障记录"
slug: "immortalwrt-dns-hijacking-clash-verge-rev"
excerpt: "记录一次 Windows 通过 Clash Verge Rev 访问北航网站失败的排障过程：从 A/AAAA 解析差异、IPv6 不可达，到确认 ImmortalWrt 路由器 DNS 劫持改变了 DNS 请求路径。"
categories: 技术 网络
tags: [ImmortalWrt, Clash Verge Rev, Mihomo, DNS, DNS 劫持, DNS 重定向, IPv4, IPv6, Windows]
hidden: false
---

这次故障最初看起来像是 Clash Verge Rev 的 IPv6 连接问题：访问北航网站时，Clash 尝试连接一个公网 IPv6 地址，但 Windows 报告目标网络不可达。关闭 Clash 后，浏览器又能正常访问网站；切换到手机热点，DNS 解析也恢复正常。

继续排查后发现，真正需要关注的并不只是 Clash，而是局域网路由器 **ImmortalWrt 上的 DNS 劫持（DNS 重定向）**。路由器拦截了客户端发往外部 DNS 服务器的传统 DNS 请求，使实际解析路径与电脑上配置的 DNS 服务器不一致。IPv6 默认路由缺失又让问题表现得更加复杂。

本文记录故障现象、关键测试、定位过程和最终经验，重点说明为什么指定了公共 DNS，查询结果却仍可能受到路由器 DNS 劫持的影响。

## 1. 故障环境

本次排查涉及以下设备和软件：

| 项目 | 环境 |
| --- | --- |
| 客户端 | Windows 11 |
| 代理客户端 | Clash Verge Rev 2.6.0 |
| 代理内核 | Mihomo |
| 路由器 | 1012-ImmortalWrt |
| 网络接口 | WLAN |
| 目标网站 | bhkj.buaa.edu.cn |
| 目标网站解析链 | bhkj.buaa.edu.cn → websdp.buaa.edu.cn |

排查期间，Clash Verge Rev 的设置大致如下：

- 系统代理：开启；
- 虚拟网卡（TUN）模式：关闭；
- DNS 覆写：关闭；
- IPv6：在排查过程中曾关闭进行对照测试；
- 局域网连接：关闭。

需要注意，Clash 的系统代理、TUN、DNS 覆写和 IPv6 是不同的设置。关闭其中一个，不代表其他网络处理机制也随之关闭。

## 2. 最初的故障现象

### 2.1 Clash 尝试连接 IPv6，但网络不可达

最初的日志反复出现：

~~~text
[TCP] dial 国内网站
bhkj.buaa.edu.cn:443
error: dial tcp [2001:da8:203:15::2]:443:
connectex: A socket operation was attempted
to an unreachable network.
~~~

其中，2001:da8:203:15::2 是 DNS 返回的 IPv6 地址。Windows 尝试连接该地址时，报告目标网络不可达。

检查 Windows IPv6 路由表：

~~~powershell
Get-NetRoute -AddressFamily IPv6 |
    Sort-Object RouteMetric |
    Format-Table DestinationPrefix, NextHop, InterfaceAlias, RouteMetric -AutoSize
~~~

当时的输出包含链路本地地址、ULA 私有 IPv6 网段以及 Tailscale 的 IPv6 网段，但没有发现公网 IPv6 默认路由 ::/0。

这意味着当时的 Windows 网络环境没有显示出可用于访问公网 IPv6 地址的默认路由。因此，Clash 尝试连接北航返回的 IPv6 地址时失败，是有路由层原因的。

### 2.2 关闭 Clash 的 IPv6 后，错误变成 DNS 解析失败

关闭 Clash 设置中的 IPv6 后，日志不再显示前面的 IPv6 连接错误，而是出现：

~~~text
[TCP] dial 国内网站
127.0.0.1:2918 --> bhkj.buaa.edu.cn:443
error: dns resolve failed: couldn't find ip
~~~

这说明故障已经暴露在 DNS 解析阶段：Mihomo 没有获得可用于建立连接的 IP 地址。

关闭 IPv6 只是改变了失败表现，并没有解决 DNS 问题。

### 2.3 Windows 查询 A 记录没有得到预期结果

使用 PowerShell 查询：

~~~powershell
Resolve-DnsName bhkj.buaa.edu.cn -Type A
Resolve-DnsName bhkj.buaa.edu.cn -Type AAAA
~~~

A 记录查询没有返回预期的 IPv4 地址；AAAA 查询则显示：

~~~text
bhkj.buaa.edu.cn
    CNAME websdp.buaa.edu.cn

websdp.buaa.edu.cn
    AAAA 2001:da8:203:15::2
~~~

此外，两台电脑指定同一个 DNS 服务器 114.114.114.114 查询 websdp.buaa.edu.cn 时，曾得到不同结果：

- 一台电脑返回了私有 IPv4 地址 10.254.15.1；
- 另一台电脑没有得到 A 记录。

这说明仅凭查询命令中显示的 DNS 服务器地址，还不足以证明两台电脑实际经过了相同的 DNS 处理路径。

## 3. 先排除服务器和 IPv4 网络连通性问题

在继续修改 Clash 之前，需要确认一个关键问题：已知的 IPv4 地址到底能不能访问？

### 3.1 测试目标 IPv4 的 TCP 端口

执行：

~~~powershell
Test-NetConnection 10.254.15.1 -Port 443
~~~

关键输出：

~~~text
ComputerName     : 10.254.15.1
RemoteAddress    : 10.254.15.1
RemotePort       : 443
InterfaceAlias   : WLAN
SourceAddress    : 172.16.2.9
TcpTestSucceeded : True
~~~

这证明当前 WLAN 网络可以与 10.254.15.1:443 建立 TCP 连接。

### 3.2 使用 curl 固定本次请求的解析结果

接着执行：

~~~powershell
curl.exe --noproxy "*" --resolve "bhkj.buaa.edu.cn:443:10.254.15.1" -I -v --connect-timeout 10 https://bhkj.buaa.edu.cn/
~~~

关键输出：

~~~text
* Hostname bhkj.buaa.edu.cn was found in DNS cache
* IPv4: 10.254.15.1
* Trying 10.254.15.1:443...
* Established connection to bhkj.buaa.edu.cn
< HTTP/1.1 200 OK
~~~

这条命令有两个重要作用：

1. --resolve 只为本次 curl 请求指定域名对应的 IP，不需要修改 Windows hosts 文件或 Clash 配置。
2. URL 仍然使用原始域名，因此 HTTPS 请求仍使用正确的主机名和 TLS SNI，而不是直接把 IP 当成网站域名。

--noproxy "*" 则确保这次测试绕过系统代理，直接验证当前网络到目标 IPv4 的连通性。

测试获得 HTTP 200，说明：

- 10.254.15.1:443 在当前网络中可以访问；
- HTTPS/TLS 握手能够完成；
- 北航网站能够对该请求返回正常 HTTP 响应。

因此，不能把问题简单归因于北航服务器宕机或当前 WLAN 无法访问这个 IPv4 地址。

## 4. 为什么 Edge 显示的远程地址有时是 127.0.0.1？

排查过程中，Edge 开发者工具的 Network 面板出现过两种结果。

### 4.1 关闭 Clash 系统代理

浏览器直接访问网站时，开发者工具显示：

~~~text
状态代码：200 OK
远程地址：10.254.15.1:443
~~~

这表示浏览器直接连接到了北航网站的私有 IPv4 地址。

### 4.2 开启 Clash 系统代理

开启系统代理后，浏览器开发者工具中看到的远程地址变成了：

~~~text
127.0.0.1
~~~

这并不表示北航网站运行在本机。

这是因为 Edge 遵循 Windows 系统代理设置，先连接本机 Clash 监听端口，再由 Mihomo 根据 DNS 解析、规则匹配和出站策略建立后续连接。

因此：

- Edge 中的 127.0.0.1：通常是本机代理入口；
- Clash 日志中的 127.0.0.1:随机端口 → 域名:443：表示本地应用向代理发起请求；
- 真正的远端连接地址：应结合 Clash 的 Connections 页面、内核连接信息或 Mihomo 进程的网络连接判断。

不能把浏览器显示的 127.0.0.1 当成网站服务器的真实地址。

## 5. 最终定位：ImmortalWrt 的 DNS 劫持

在排查 Clash 配置的过程中，进一步检查了 1012-ImmortalWrt 路由器，最终发现问题与路由器的 DNS 劫持（DNS 重定向）功能有关。

### 5.1 DNS 劫持如何改变查询路径？

正常情况下，客户端指定公共 DNS 服务器后，DNS 请求会发往指定服务器：

~~~text
Windows
   |
   | UDP/TCP 53
   v
114.114.114.114
   |
   v
DNS 查询结果
~~~

如果路由器启用了 DNS 重定向，经过路由器的 DNS 请求可能被防火墙规则拦截，并重定向到路由器本地的 DNS 服务，例如 dnsmasq：

~~~text
Windows
   |
   | 请求 114.114.114.114:53
   v
ImmortalWrt 防火墙 DNS 重定向
   |
   | 实际交给本机 DNS 服务
   v
dnsmasq / 路由器 DNS 转发服务
   |
   v
路由器配置的上游 DNS
   |
   v
返回解析结果
~~~

因此，即使执行：

~~~powershell
nslookup -type=A websdp.buaa.edu.cn 114.114.114.114
~~~

命令输出仍可能显示：

~~~text
Server:  114.114.114.114
Address: 114.114.114.114
~~~

这只能说明客户端请求指定的 DNS 服务器是 114.114.114.114，并不能证明数据包最终真的到达了这台服务器。

如果路由器在网络层重定向了请求，实际处理 DNS 的可能是路由器自己的 DNS 服务。

这也是本次排查中一个容易误判的地方：**命令行显示了指定 DNS 服务器，不等于网络路径没有 DNS 劫持。**

### 5.2 为什么路由器要提供 DNS 劫持？

DNS 劫持（在家庭路由器场景中通常指 DNS Redirect）不一定是恶意行为，它本来就是一种网络管理功能。

常见用途包括：

- 强制局域网设备统一使用路由器 DNS；
- 防止客户端手动指定其他 DNS 绕过家庭网络策略；
- 统一接入广告过滤、家长控制或本地域名解析；
- 将 DNS 请求交给 OpenClash、AdGuard Home 等组件处理；
- 统一管理局域网内的 DNS 转发策略。

问题不在于这个功能一定错误，而在于它改变了客户端原本预期的 DNS 请求路径。

当 Windows、Clash、路由器 dnsmasq 或其他 DNS 服务同时参与解析时，如果各自的上游和规则没有协调好，就可能出现不同设备或不同应用获得不同解析结果的情况。

## 6. DNS 劫持为什么会影响 Clash？

Clash Verge Rev 2.6.0 使用 Mihomo 内核，并且本次运行时配置启用了 Mihomo DNS：

~~~yaml
dns:
  enable: true
  default-nameserver:
    - 119.29.29.29
    - 223.5.5.5
    - 223.6.6.6
    - 114.114.114.114
    - 8.8.8.8

  nameserver:
    - 119.29.29.29
    - 223.5.5.5
    - tls://223.5.5.5
    - tls://223.6.6.6
    - tls://dot.pub
    - tls://1.12.12.12
    - tls://120.53.53.53

  use-hosts: true
~~~

其中：

- default-nameserver：用于解析 DNS 上游服务器自身的域名等；
- nameserver：普通域名查询使用的 DNS 上游；
- use-hosts：允许使用 hosts 映射；
- nameserver-policy：为特定域名指定专门的 DNS 解析策略。

普通 DNS 通常使用 UDP/TCP 53 端口。DNS over TLS（DoT）通常使用 TCP 853 端口，DNS over HTTPS（DoH）则使用 HTTPS 443 端口。

因此，如果路由器只重定向 UDP/TCP 53，传统 DNS 请求可能被接管，而标准 DoT/DoH 请求通常不会被同一条 53 端口规则直接重定向。不过，具体仍取决于路由器是否配置了其他针对 853 或 443 的规则。

### 6.1 为什么添加 system 规则没有解决问题？

排查过程中，曾尝试为北航域名添加：

~~~yaml
dns:
  nameserver-policy:
    "+.buaa.edu.cn":
      - system
~~~

这条规则的含义是：让匹配的北航域名使用操作系统配置的 DNS 服务器。

但它并不等于绕过路由器 DNS 劫持。

如果 Windows 发出的系统 DNS 请求仍然经过 ImmortalWrt 的 DNS 重定向，那么请求仍可能被路由器接管。把 Mihomo 的查询上游切换为 system，并不能自动绕过网络层的 DNS 重定向。

所以，这条规则没有从根本上解决问题，反而增加了一条与原始 DNS 处理方式不同的解析路径。

### 6.2 恢复原始 DNS 配置后为什么又能访问？

后来恢复了 Clash 原来的 DNS 配置，移除了针对 +.buaa.edu.cn 的 system 特殊策略。原始配置中保留了原有的 DNS 上游列表，以及其他特定域名的自定义解析规则。

在定位并处理路由器 DNS 劫持问题后，Clash 使用原有 DNS 配置能够正常访问北航网站。

这说明没有必要为了单独修复北航域名，强行覆盖整个域名解析策略。

需要说明的是，本次没有通过抓包记录每一条 DNS 请求的最终目的地址，也没有逐一确认当时每台上游 DNS 的响应内容。因此，能够确认的是路由器 DNS 劫持与故障直接相关；至于每一次异常响应具体由哪个上游、缓存或策略产生，尚不能完全还原。

## 7. IPv6 不可达是另一个放大故障的因素

这次故障还涉及一个独立问题：Windows 当时没有显示可用的公网 IPv6 默认路由。

DNS 曾返回：

~~~text
2001:da8:203:15::2
~~~

但 Windows 的 IPv6 路由表没有发现：

~~~text
::/0
~~~

因此，连接该 IPv6 地址时出现：

~~~text
A socket operation was attempted to an unreachable network.
~~~

当 Clash 的 IPv6 开关关闭后，原来的 IPv6 连接错误消失，但由于 DNS 仍然没有得到可用的 IPv4，日志变成：

~~~text
dns resolve failed: couldn't find ip
~~~

这两个错误发生在不同阶段：

| 错误 | 失败阶段 | 本次排查中的原因 |
| --- | --- | --- |
| IPv6 网络不可达 | TCP 连接 | 当前网络缺少可用的公网 IPv6 路由 |
| DNS resolve failed | DNS 解析 | 路由器 DNS 劫持干扰了预期的解析路径 |

因此，关闭 Clash 的 IPv6 开关可以避免它尝试不可达的 IPv6 地址，但不能代替修复 DNS 劫持。

也不建议为了这次问题直接禁用 Windows 网卡的 IPv6，因为这可能影响其他局域网服务、Tailscale 和其他 IPv6 网络功能。

## 8. 最终处理与建议配置

本次最终定位到 ImmortalWrt 的 DNS 劫持设置。处理路由器 DNS 劫持问题后，恢复 Clash 原有 DNS 配置，北航网站在 Clash 开启时也能够正常访问。

建议保留以下原则：

### 8.1 明确 DNS 管理边界

如果 Windows 上的 Clash 需要自行管理 DNS，就要避免路由器无条件重定向客户端发往外部 DNS 的请求，或者明确设计例外规则。

如果希望路由器统一管理所有设备的 DNS，则应确保 dnsmasq 的上游、域名分流和代理组件配置一致，不要让多个 DNS 劫持机制相互冲突。

### 8.2 不要重复添加未经验证的域名覆写

本次已经证明，原有 Mihomo DNS 配置可以正常工作。没有必要继续添加：

~~~yaml
nameserver-policy:
  "+.buaa.edu.cn":
    - system
~~~

也不需要为了临时恢复访问，就把某个内网 IPv4 地址永久写入所有网络环境的 hosts。

10.254.15.1 是本次网络环境中经过验证可访问的私有地址，不应把它当成北航网站在所有网络环境下都适用的固定公网地址。

### 8.3 如果需要保留路由器 DNS 劫持

如果家庭网络中的其他设备依赖 DNS 劫持实现广告过滤或统一 DNS 管理，不一定要全局关闭。

可以考虑：

- 为运行 Clash 的电脑设置单独的 DNS 策略；
- 在路由器 DNS 重定向规则中排除特定客户端；
- 让路由器 DNS 服务正确处理需要内网解析的域名；
- 避免同时启用多个相互冲突的 DNS 重定向组件。

具体采用哪一种方式，应根据路由器的实际防火墙规则、dnsmasq 配置和 OpenClash/AdGuard Home 部署情况决定。

## 9. 下次遇到类似问题，如何快速排查？

建议按以下顺序进行，不要一开始就重置网络或修改大量配置。

### 第一步：比较不同网络环境

在原有网络和手机热点下分别查询同一个域名：

~~~powershell
Resolve-DnsName bhkj.buaa.edu.cn -Type A
Resolve-DnsName bhkj.buaa.edu.cn -Type AAAA
~~~

如果切换到手机热点后恢复，优先检查原网络的 DNS 转发、路由器和上游 DNS。

### 第二步：确认指定的 DNS 是否真的返回了预期结果

~~~powershell
nslookup -type=A websdp.buaa.edu.cn 114.114.114.114
~~~

但要记住：指定 DNS 服务器并不能排除路由器在网络层重定向请求。

必要时可以比较 UDP DNS、TCP DNS 和 DoH 查询结果，并通过路由器抓包或防火墙规则确认请求的实际去向。

### 第三步：区分 DNS 问题和 TCP 连通性问题

已知目标 IP 时，可以直接测试：

~~~powershell
Test-NetConnection 10.254.15.1 -Port 443
~~~

如果 TCP 成功，再使用 curl 固定本次请求的解析结果：

~~~powershell
curl.exe --noproxy "*" --resolve "bhkj.buaa.edu.cn:443:10.254.15.1" -I -v --connect-timeout 10 https://bhkj.buaa.edu.cn/
~~~

如果固定 IP 后可以获得 HTTP 响应，而正常域名解析失败，就应优先检查 DNS，而不是先检查服务器端口或 TLS。

### 第四步：检查 Clash 的 DNS 处理路径

检查 Mihomo 运行时配置中的：

- dns.enable
- default-nameserver
- nameserver
- nameserver-policy
- direct-nameserver
- direct-nameserver-follow-policy
- use-hosts

不要只看订阅原始配置或全局扩展配置，要确认最终运行时配置。

### 第五步：检查 ImmortalWrt 的 DNS 重定向

在路由器管理界面中检查：

**网络 → DHCP/DNS → 常规设置 → DNS 重定向（DNS 劫持）**

如果使用了 OpenClash、AdGuard Home 或其他 DNS 服务，还需要检查它们自己的 DNS 劫持和转发规则，确认是否存在多层 DNS 接管。

## 10. 本次排障总结

这次故障并不是单纯的 Clash 连接问题，而是多个网络机制叠加造成的：

1. ImmortalWrt 的 DNS 劫持改变了客户端指定 DNS 请求的实际处理路径；
2. Mihomo 的 DNS 解析因此没有获得预期的北航 IPv4 结果；
3. 北航域名同时存在 IPv6 解析结果，而 Windows 当时没有可用的公网 IPv6 默认路由；
4. Clash 开启系统代理后，浏览器请求先进入本机代理，导致 Edge 开发者工具显示的远程地址容易被误认为网站服务器地址；
5. 通过 TCP 测试和 curl 的 --resolve 参数，最终证明私有 IPv4 地址在当前网络中可达，HTTPS 服务也正常；
6. 最终定位到路由器 DNS 劫持问题，处理后恢复 Clash 原始 DNS 配置，网站访问恢复正常。

这次排障最重要的经验是：

**DNS 服务器地址、DNS 请求的实际目的地、DNS 最终返回的记录，是三个不同的概念。**

在存在路由器 DNS 劫持、透明代理或多层 DNS 转发的网络中，仅凭客户端配置或 nslookup 显示的服务器地址，无法确认 DNS 请求真正由谁处理。

遇到类似问题时，应分别验证 DNS 解析、IP 路由、TCP 连接和 HTTPS 响应，再决定修改哪一层配置。这样既能避免误改 Windows 网络，也能减少对 Clash、Tailscale 和路由器其他服务的影响。

## 参考资料

- [Mihomo DNS 配置文档](https://wiki.metacubex.one/config/dns/)
- [OpenWrt DHCP 与 DNS 配置文档](https://openwrt.org/docs/guide-user/base-system/dhcp)
- [Microsoft Learn：Resolve-DnsName](https://learn.microsoft.com/powershell/module/dnsclient/resolve-dnsname)
- [curl 手册：--resolve](https://curl.se/docs/manpage.html#--resolve)
- [ImmortalWrt 项目](https://github.com/immortalwrt/immortalwrt)
