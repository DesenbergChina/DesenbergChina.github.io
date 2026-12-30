---
layout: single
title: "Windows 文件共享提示没有权限：TCP 445 正常，切换虚拟局域网却能访问"
slug: "windows-smb-vpn-credential-troubleshooting"
excerpt: "记录一次 Tailscale 环境中的 SMB 共享访问故障：从防火墙、TCP 445、SMB 安全策略到 Windows 凭据管理器，最终定位不同目标 IP 保存了不同的登录账户。"
categories: 技术 Windows 网络
tags: [Windows, SMB, Tailscale, Windows Defender Firewall, 凭据管理器, PowerShell, 故障排查]
hidden: false
---

## 1. 故障现象

在 Windows 11 上配置文件夹共享，希望仅允许特定 IP 地址的设备访问。共享主机已经设置 Windows Defender 防火墙 IP 白名单，但通过 Tailscale 访问时，资源管理器仍然提示没有权限。

更奇怪的是：切换到另一套虚拟局域网后，访问同一台电脑上的同一个共享文件夹却可以成功。

本次排查最终发现，问题不在虚拟局域网，而在 **Windows 针对两个目标 IP 保存了不同的网络凭据**。

本文用 IP A、IP B 和账户 A、账户 B 代替实际地址及账户名称。

## 2. 文件共享的三层访问控制

Windows 的 SMB 文件共享需要同时满足以下条件：

| 层次 | 负责的内容 |
| --- | --- |
| 网络与防火墙 | 客户端能否连接共享主机的 TCP 445 端口 |
| SMB 身份认证 | 客户端使用什么账户登录，能否完成身份验证 |
| 资源授权 | 登录账户是否同时具备 SMB 共享权限及 NTFS 文件系统权限 |

防火墙允许特定 IP 访问，只代表该 IP 可以建立网络连接，不代表该设备自动获得共享文件夹的权限。

同样，关闭“密码保护的共享”也不代表任意用户都可以访问文件夹：共享权限、NTFS 权限及 SMB 安全策略仍然可能限制访问。

## 3. 排查网络与防火墙

以下将发起连接的电脑称为访问端，将存放共享文件夹的电脑称为共享端。

### 3.1 检查 TCP 445

在访问端执行（将示例 IP 替换为实际共享端的虚拟 IP）：

~~~powershell
Test-NetConnection 100.80.10.30 -Port 445
~~~

重点关注：

| 字段 | 说明 |
| --- | --- |
| RemoteAddress | 实际连接的目标 IP |
| InterfaceAlias | 选用的网络接口 |
| SourceAddress | 本机选择的源地址 |
| TcpTestSucceeded | TCP 连接是否建立成功 |

本次测试确认 TCP 445 能够连通。说明在此次测试的目标地址和网络路径上，TCP 连接没有被阻断，但这并不证明 SMB 已经完成认证和授权。

如果经过子网路由器及 SNAT，访问端显示的源地址未必就是共享端实际看到的源地址。

### 3.2 检查网络配置文件与防火墙白名单

在共享端执行：

~~~powershell
Get-NetConnectionProfile |
    Format-Table InterfaceAlias, NetworkCategory
~~~

本次确认 Tailscale 网卡为 Private（专用网络）：

~~~text
Tailscale              Private
~~~

以管理员身份查询系统内置 SMB 入站规则：

~~~powershell
Get-NetFirewallRule -Name "FPS-SMB-In-TCP*" |
    Format-Table Name, Enabled, Profile, Action

Get-NetFirewallRule -Name "FPS-SMB-In-TCP*" |
    Get-NetFirewallAddressFilter |
    Format-Table InstanceID, RemoteAddress
~~~

如果使用自建防火墙规则，则应改为查询实际规则名称。需要确认规则已启用、适用于当前网络配置文件，并放行客户端实际来源 IP；还需要检查其他可能影响 TCP 445 的规则。

图形界面可通过 Win + R 输入 wf.msc，进入“入站规则 → 对应 SMB-In 规则 → 属性 → 作用域”，检查远程 IP 地址。

本次防火墙白名单检查正常。

### 3.3 检查 SMB 服务

在共享端以管理员身份执行：

~~~powershell
Get-Service LanmanServer
Get-NetTCPConnection -LocalPort 445 -State Listen
~~~

本次 SMB 服务也正常运行。

到这里，网络连通性和 SMB 服务已得到验证，继续反复调整防火墙没有必要，应转向身份认证与权限排查。

## 4. SMB 安全策略：一个需要验证的假设

由于共享端曾关闭“密码保护的共享”，一度怀疑 Windows 禁止不安全的来宾登录。

在访问端执行：

~~~powershell
Get-SmbClientConfiguration |
    Select-Object EnableInsecureGuestLogons,
                  RequireSecuritySignature,
                  RequireEncryption
~~~

实际结果如下：

~~~text
EnableInsecureGuestLogons RequireSecuritySignature RequireEncryption
------------------------- ------------------------ -----------------
                    False                     True             False
~~~

| 配置 | 说明 |
| --- | --- |
| EnableInsecureGuestLogons = False | 不允许不安全的 SMB 来宾登录 |
| RequireSecuritySignature = True | 强制要求 SMB 签名 |
| RequireEncryption = False | 客户端不强制要求 SMB 加密 |

SMB 来宾登录不支持 SMB 签名及加密。因此，若连接确实尝试来宾登录，上述配置可能阻止它。但这些设置属于 SMB 客户端安全策略，不是仅针对某一个 Tailscale IP 的规则。

这一次切换虚拟网络之后，同一个共享文件夹可以访问，因此不能仅凭上述配置就认定来宾策略是根因。

必要时可以查看访问端的安全日志：

~~~powershell
Get-WinEvent -FilterHashtable @{
    LogName   = 'Microsoft-Windows-SMBClient/Security'
    StartTime = (Get-Date).AddMinutes(-5)
} -ErrorAction SilentlyContinue |
    Format-List TimeCreated, Id, Message
~~~

例如，事件 31017 表示拒绝不安全的来宾登录。本次没有将该事件作为已经观察到的证据。

## 5. 最终定位：不同 IP 保存了不同凭据

对比两套虚拟局域网后，确认实际情况如下：

| 项目 | 虚拟局域网 A（Tailscale） | 虚拟局域网 B |
| --- | --- | --- |
| 访问目标 | IP A | IP B |
| 实际共享主机 | 同一台电脑 | 同一台电脑 |
| 共享文件夹 | 同一个 | 同一个 |
| 保存的 Windows 凭据 | 账户 A | 账户 B |
| 账户拥有共享访问权限 | 否 | 是 |
| 访问结果 | 拒绝访问 | 正常访问 |

Windows 可以针对不同目标地址或主机名保存不同的网络凭据，并且可能复用已经建立的 SMB 会话。

~~~text
访问端
  ├─ 虚拟局域网 A → IP A → 使用账户 A → 无权限 → 拒绝访问
  └─ 虚拟局域网 B → IP B → 使用账户 B → 有权限 → 正常访问
                             ↓
                       同一台共享主机
~~~

**真正的差异是登录账户，而不是虚拟组网协议。** 没有弹出输入密码的窗口，也不意味着客户端没有进行身份认证；Windows 可能正在自动使用保存的凭据或当前登录身份。

### 5.1 查询保存的凭据

在访问端执行：

~~~powershell
cmdkey /list
~~~

检查目标 IP A 与 IP B 对应的凭据是否使用了不同账户。该命令不会显示保存的明文密码。

也可以通过 Win + R 打开凭据管理器：

~~~text
control /name Microsoft.CredentialManager
~~~

选择“Windows 凭据”，查找相应目标地址。

### 5.2 查询当前 SMB 会话

保持能够正常访问的共享连接，在访问端执行：

~~~powershell
net use

Get-SmbConnection |
    Format-List ServerName, ShareName, UserName,
                Credential, Dialect, Signed, Encrypted
~~~

其中 UserName 和 Credential 有助于确定已建立的连接使用了什么账户。net use 可以查看网络连接和映射；没有列出映射盘符不代表没有其他 SMB 会话。

在共享端还可以以管理员身份执行：

~~~powershell
Get-SmbSession |
    Format-Table ClientComputerName, ClientUserName,
                 Dialect, NumOpens -AutoSize
~~~

这是从服务端确认连接身份的一种方法。

## 6. 修复方法：修改错误的网络凭据

### 6.1 图形界面

在访问端：

1. 关闭正在访问目标 IP A 的文件及资源管理器窗口，避免中断正在进行的读写。
2. 打开“控制面板 → 用户账户 → 凭据管理器 → Windows 凭据”。
3. 找到目标 IP A 对应的凭据，编辑或删除原来账户 A 的记录。
4. 添加拥有访问权限的账户 B。对于共享端本地账户，可以使用“共享主机名\账户名”的格式。
5. 断开仍使用旧凭据的对应 SMB 连接，再重新访问共享文件夹。

修改凭据不会必然终止已有 SMB 会话，因此如果仍提示拒绝访问，需要进一步检查并断开旧会话。

### 6.2 PowerShell / CMD

下面使用示例地址、共享名和本地账户。执行前请替换为实际值。

~~~powershell
# 查看现有连接与凭据
net use
cmdkey /list

# 断开目标共享连接（若存在）
net use "\\100.80.10.30\Shared" /delete

# 删除该目标保存的错误凭据（按 cmdkey /list 中的目标核对）
cmdkey /delete:100.80.10.30

# 使用正确账户重新建立 SMB 连接
net use "\\100.80.10.30\Shared" * /user:DESKTOP-B\ShareUser
~~~

星号表示交互式输入密码，避免将明文密码写进命令历史。这里输入的是共享主机上的账户密码，而不是 Windows Hello PIN。

如果返回系统错误 1219，可能仍存在同一服务器上使用其他凭据的连接。先检查并关闭该服务器相关文件，断开其相关连接后再尝试。不要直接使用 net use * /delete 清理所有连接，除非确实希望断开其他网络驱动器。

需要长期自动登录时，可以在 Windows 凭据管理器保存正确凭据。

### 6.3 检查共享权限和 NTFS 权限

如果正确账户仍然没有访问权限，在共享端检查：

~~~powershell
Get-SmbShare | Format-Table Name, Path
Get-SmbShareAccess -Name "Shared"
icacls "D:\Shared"
~~~

共享权限与 NTFS 权限都会影响网络访问，实际权限受到两者共同限制。不要为了排查问题而直接将整个目录的完全控制权限授予 Everyone。

## 7. 推荐的排查顺序

| 步骤 | 命令或检查位置 | 目的 |
| --- | --- | --- |
| 1 | Test-NetConnection 目标IP -Port 445 | 判断网络连接是否成功 |
| 2 | cmdkey /list | 检查是否存在错误的目标凭据 |
| 3 | net use、Get-SmbConnection | 判断当前使用的 SMB 会话与账户 |
| 4 | Get-SmbShareAccess、icacls | 检查共享与 NTFS 权限 |
| 5 | Get-SmbClientConfiguration、SMBClient 日志 | 排查签名、来宾登录及协商问题 |

如果 TCP 445 不通，则应优先检查防火墙、网络配置文件、虚拟局域网访问控制及 SMB 服务。如果端口已经连通，且不同目标 IP 的访问结果不同，应优先比较实际登录身份。

## 8. 安全配置建议与总结

推荐保留密码保护共享和系统默认 SMB 安全策略，使用独立标准用户作为共享账户，按实际需求赋予读取或修改权限，并结合 Windows 防火墙限制来源 IP。客户端可以保存正确凭据，不必每次输入密码。

需要注意，防火墙 TCP 445 白名单通常限制的是整台主机的 SMB 服务，而不是单个共享文件夹；不同文件夹之间的授权仍应使用账户和权限管理。不要将 SMB 端口直接暴露到公网。

本次最终确认的是目标 IP 与保存账户之间的对应关系。没有必要为了这个问题关闭 SMB 签名或启用不安全的来宾登录；如果此前为测试修改过这些配置，应按原始设置恢复。

## 参考资料

- [Microsoft：Windows 中通过网络共享文件](https://support.microsoft.com/zh-cn/windows/experience/connectivity-networking/file-sharing-over-a-network-in-windows)
- [Microsoft：cmdkey 命令](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cmdkey)
- [Microsoft：Get-SmbConnection](https://learn.microsoft.com/en-us/powershell/module/smbshare/get-smbconnection)
- [Microsoft：Get-SmbShareAccess](https://learn.microsoft.com/en-us/powershell/module/smbshare/get-smbshareaccess)
- [Microsoft：SMB2 和 SMB3 中默认禁用来宾访问](https://learn.microsoft.com/zh-cn/troubleshoot/windows-server/networking/guest-access-in-smb2-is-disabled-by-default)
- [Microsoft：控制 SMB 签名行为](https://learn.microsoft.com/zh-cn/windows-server/storage/file-server/smb-signing)
- [相关文章：Windows 远程桌面能连接，但 SFTP 超时]({% post_url 2026-12-22-windows-rdp-sftp-firewall-troubleshooting %})
