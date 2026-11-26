---
layout: single
title: "Windows SSH 管理员账户公钥认证失败：WinSCP 仍要求密码的解决方法"
slug: "windows-openssh-administrator-public-key-authentication"
excerpt: "Windows OpenSSH 管理员账户的公钥默认不存放在用户目录下。本文介绍 administrators_authorized_keys 的正确位置、ACL 权限设置及 SSH、WinSCP 公钥认证排查方法。"
categories: 技术 Windows 网络
tags: [Windows, OpenSSH, SSH, SFTP, WinSCP, PowerShell, 公钥认证, 故障排查]
hidden: false
---

## 1. 问题现象

使用 SSH 或 WinSCP 远程连接另一台 Windows 电脑时，即使已经将客户端的 SSH 公钥安装到目标用户的 `.ssh/authorized_keys` 文件中，连接时仍然要求输入 Windows 账户密码，或者提示服务端拒绝公钥。

如果目标 Windows 账户属于 Administrators（管理员）组，首先应检查公钥文件的存放位置，而不是反复生成新的密钥。

本文以 Windows 自带的 OpenSSH Server 默认配置为例，假设 SSH 服务已安装并运行，且客户端可以通过密码连接服务器。文中的用户名和 IP 地址均为示例。

## 2. 原因：Windows 管理员账户的公钥存放位置不同

Windows OpenSSH 默认根据登录账户是否属于 Administrators 组选择公钥文件。

| 账户类型 | 服务端公钥文件 |
| --- | --- |
| 普通用户 | `C:\Users\用户名\.ssh\authorized_keys` |
| Administrators 组成员 | `C:\ProgramData\ssh\administrators_authorized_keys` |
| 内置 Administrator 账户 | `C:\ProgramData\ssh\administrators_authorized_keys` |

这里判断的是管理员组成员身份，而不是账户名称。即使用户名不是 Administrator，只要属于该组，在默认配置下也会使用管理员专用文件。

在目标 Windows 电脑上，可以通过 PowerShell 查看本地管理员组成员：

~~~powershell
Get-LocalGroupMember -SID 'S-1-5-32-544'
~~~

该命令列出直接成员；域组等嵌套成员关系需要进一步确认。使用 SID 可以避免中文和英文系统中的组名称差异。

## 3. 正确配置管理员账户的 SSH 公钥

### 3.1 在客户端获取公钥

在发起连接的 Windows 电脑上执行：

~~~powershell
Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub"
~~~

如果还没有密钥，可以生成一对 Ed25519 密钥：

~~~powershell
ssh-keygen -t ed25519
~~~

已有密钥时无需重新生成，也不要覆盖现有私钥。建议为新私钥设置保护口令。

生成的两个文件分别是：

- `id_ed25519`：私钥，留在客户端，不要发送给别人或上传到服务器。
- `id_ed25519.pub`：公钥，需要安装到服务器。

复制公钥文件中的完整一行内容。

### 3.2 在目标 Windows 电脑安装公钥

在目标电脑上，以管理员身份打开 PowerShell：

~~~powershell
$keyFile = "$env:ProgramData\ssh\administrators_authorized_keys"

if (-not (Test-Path -LiteralPath $keyFile)) {
    New-Item -ItemType File -Path $keyFile | Out-Null
}

notepad.exe $keyFile
~~~

将客户端公钥粘贴到文件中并保存，保留已有的合法公钥。

注意以下几点：

- 文件名称必须是 `administrators_authorized_keys`，没有 `.txt` 后缀。
- 每个公钥占用一行，不要将长公钥拆成多行。
- 建议保存为 UTF-8 无 BOM 或 ASCII 编码。
- 不要把私钥内容粘贴进去。

### 3.3 设置文件 ACL 权限（关键步骤）

Windows OpenSSH 会检查管理员公钥文件的访问控制列表（ACL）。即使文件路径正确，权限过宽也可能导致公钥认证失败。

继续在目标电脑的管理员 PowerShell 中执行：

~~~powershell
$keyFile = "$env:ProgramData\ssh\administrators_authorized_keys"

icacls.exe $keyFile /inheritance:r /grant:r "*S-1-5-32-544:F" /grant:r "*S-1-5-18:F"
~~~

上述命令关闭权限继承并为两个指定主体设置完全控制权限：

| SID | 安全主体 |
| --- | --- |
| S-1-5-32-544 | BUILTIN\Administrators |
| S-1-5-18 | NT AUTHORITY\SYSTEM |

使用数字 SID 可以避免本地化账户组名称导致的权限设置失败。

检查最终权限：

~~~powershell
icacls.exe $keyFile
(Get-Acl -LiteralPath $keyFile).Owner
~~~

按照微软官方要求，管理员公钥文件的权限条目应仅包含 SYSTEM 和 Administrators。上述命令不会自动清除所有其他已经存在的显式权限条目。如果检查发现其他主体，应先确认其用途，再通过文件属性的“安全 → 高级”移除不符合要求的条目，并确认文件所有者为受信任的管理员或 SYSTEM。

不要通过向 Everyone 授权或关闭 SSH 权限检查来解决认证失败。

## 4. 检查 OpenSSH Server 配置

打开目标电脑的服务端配置文件：

~~~powershell
notepad.exe "$env:ProgramData\ssh\sshd_config"
~~~

默认配置通常在文件末尾包含：

~~~text
Match Group administrators
    AuthorizedKeysFile __PROGRAMDATA__/ssh/administrators_authorized_keys
~~~

这段配置指定了管理员组成员使用的公钥文件。

同时确认公钥认证没有被禁用。需要显式设置时，可以在全局配置区（第一个 Match 块之前）添加：

~~~text
PubkeyAuthentication yes
~~~

如果已经存在对应的有效设置，不要重复添加相互冲突的配置。

仅修改公钥文件通常无需重启 SSH 服务；如果修改了 `sshd_config`，应先检查配置语法，再重启服务。对于 Windows 自带的 OpenSSH，可执行：

~~~powershell
& "$env:WINDIR\System32\OpenSSH\sshd.exe" -t
if ($LASTEXITCODE -eq 0) {
    Restart-Service sshd
}
~~~

如果采用其他方式安装 OpenSSH，应使用实际服务对应的 sshd.exe 路径。重启服务前保留本地或其他可用的管理入口，避免配置错误导致无法远程登录。

## 5. 验证公钥认证是否成功

回到客户端，使用明确指定的私钥进行测试。下面的 `adminuser` 和 `192.0.2.10` 都是示例，请替换为实际用户名和服务器地址：

~~~powershell
ssh -v -i "$env:USERPROFILE\.ssh\id_ed25519" -o IdentitiesOnly=yes -o PreferredAuthentications=publickey -o PasswordAuthentication=no -o KbdInteractiveAuthentication=no adminuser@192.0.2.10
~~~

这条命令用于单独测试公钥认证，避免失败后回退到密码登录。

成功时，调试输出通常包含类似信息：

~~~text
Authenticated to ... using "publickey".
~~~

如果需要输入私钥的 passphrase（保护口令），这与服务器的 Windows 账户密码不同，不代表公钥认证失败。

## 6. WinSCP 中如何配置

WinSCP 使用 SFTP 或 SCP 连接 Windows OpenSSH Server 时，服务端仍然使用前文所述的公钥认证规则。

在 WinSCP 的站点设置中：

1. 文件协议选择 SFTP（也可根据服务端配置使用 SCP）。
2. 输入服务器地址、SSH 端口和实际 Windows 用户名。
3. 打开“高级 → SSH → 验证”，在私钥文件中选择客户端的私钥，而不是 `.pub` 公钥。
4. 如果当前版本提示将 OpenSSH 格式私钥转换为 PuTTY 的 PPK 格式，按客户端提示转换并保存在本地。
5. 连接时核对服务器主机密钥指纹。

如果命令行 SSH 已经确认能够通过公钥认证，但 WinSCP 仍然要求账户密码，应重点检查 WinSCP 是否使用了正确的用户名、私钥和服务器端口。

## 7. 如果仍然要求密码，如何进一步排查？

| 现象 | 优先检查 |
| --- | --- |
| 普通用户可以登录，管理员无法使用公钥 | 管理员公钥文件路径和 Match Group 配置 |
| 服务端拒绝公钥 | 公钥是否匹配、ACL 是否符合要求 |
| 客户端没有尝试预期的密钥 | 客户端私钥路径和 IdentitiesOnly |
| 提示输入私钥保护口令 | 这是本地私钥保护，不是服务器账户密码 |
| 修改配置后 SSH 服务无法启动 | 运行 sshd -t 检查语法 |

还可以在目标电脑上查看 OpenSSH 事件日志：

~~~powershell
Get-WinEvent -LogName 'OpenSSH/Operational' -MaxEvents 30 |
    Select-Object TimeCreated, Id, LevelDisplayName, Message
~~~

如果日志通道存在，结合服务器事件和客户端 `ssh -vvv` 输出定位失败原因。公开日志前应删除真实主机地址、用户名和其他敏感信息。

## 8. 安全注意事项

默认的 `administrators_authorized_keys` 是管理员账户共享的公钥文件，而不是某一个管理员的独立文件。同一把已获授权的私钥可能用于登录其他允许 SSH 登录的管理员账户。

因此：

- 只将可信客户端的公钥加入该文件，并定期清理不再使用的密钥。
- 日常远程传输文件优先使用具有必要权限的普通账户。
- 如果需要为不同管理员账户隔离公钥，应单独设计 AuthorizedKeysFile 和 Match 规则，并验证文件 ACL 及实际登录权限。
- 不要在尚未验证密钥登录成功、没有备用管理入口时禁用密码认证。

## 总结

Windows OpenSSH 管理员账户的默认公钥位置是：

~~~text
C:\ProgramData\ssh\administrators_authorized_keys
~~~

解决此类问题的重点是：确认管理员组身份、将公钥放入正确文件、设置严格 ACL，并使用 SSH 调试输出验证认证结果。WinSCP 使用相同的服务端认证机制，因此也适用这一排查流程。

## 参考资料

- [Microsoft Learn：适用于 Windows 的 OpenSSH 服务器配置](https://learn.microsoft.com/zh-cn/windows-server/administration/openssh/openssh-server-configuration)
- [Microsoft Learn：Windows OpenSSH 基于密钥的身份验证](https://learn.microsoft.com/zh-cn/windows-server/administration/openssh/openssh_keymanagement)
- [Microsoft Learn：排查常见 SFTP 问题](https://learn.microsoft.com/zh-cn/troubleshoot/windows-server/system-management-components/troubleshoot-sftp-issues-using-openssh)
- [Microsoft Learn：icacls 命令](https://learn.microsoft.com/zh-cn/windows-server/administration/windows-commands/icacls)
