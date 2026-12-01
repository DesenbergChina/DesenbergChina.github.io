---
layout: single
title: "HP 打印机扫描到 Windows 网络文件夹：SMB 共享与跨子网配置实录"
slug: "hp-scan-to-windows-network-folder-smb"
excerpt: "以 HP Color LaserJet Pro MFP M479dw 为例，记录通过 SMB 将扫描 PDF 保存到 Windows 共享文件夹的配置方法，以及解决没有写权限报错的实际过程。"
categories: 技术 Windows
tags: [HP, 打印机, 扫描仪, SMB, NTFS, Windows, PowerShell, 虚拟组网, 故障排查]
hidden: false
---

## 1. 需求与实际环境

2026 年 12 月 1 日，我完成了 HP Color LaserJet Pro MFP M479dw 的“扫描至网络文件夹”配置，实现直接在打印机上扫描文档，并将 PDF 保存至 Windows 电脑的共享文件夹，无需在电脑上手动启动扫描软件。

本次环境：

| 项目 | 配置 |
| --- | --- |
| 打印机 | HP Color LaserJet Pro MFP M479dw |
| 操作系统 | Windows 11 Pro 25H2，Build 26200 |
| 扫描目标目录 | `D:\scan` |
| SMB 共享名称 | `scan` |
| 身份验证 | Windows 本地普通账户 `temp` |
| 网络环境 | 虚拟组网，电脑和打印机位于不同路由器管理的子网 |
| 最终访问方式 | 使用电脑可达的 IP 地址构造 UNC 路径 |
| 最终结果 | 打印机成功连接并将扫描 PDF 保存至目标文件夹 |

本文中的主机名和 IP 地址使用示例值，不公开实际网络地址、个人主账户名称、密码或安全 PIN。

## 2. 工作原理与网络要求

“扫描至网络文件夹”使用 SMB（Server Message Block）文件共享协议。此时打印机是 SMB 客户端，接收扫描文件的 Windows 电脑是 SMB 服务端。

~~~text
HP 打印机（SMB 客户端）
    |
    | 虚拟组网 / 跨子网路由
    | TCP 445
    v
Windows 电脑（SMB 服务端）
    |
    | 本地账户身份验证 + SMB 共享权限 + NTFS 权限
    v
D:\scan
~~~

需要特别注意，电脑能够访问打印机的管理网页或发送打印任务，并不代表打印机能够主动连接电脑。跨子网扫描需要打印机到 Windows 电脑的可达路由、必要的返回路径、访问控制及防火墙规则。

在我的环境中，两个设备不在同一路由器管理的地址段，因此最终采用 IP 地址定位共享文件夹，而不是依赖 Windows 计算机名称解析。例如：

~~~text
\\192.0.2.10\scan
~~~

其中 `192.0.2.10` 是文档示例 IP，必须替换为打印机实际能够访问的 Windows 地址。若使用 Tailscale 等虚拟组网工具，不应直接假定非 Tailnet 设备能够访问 Tailscale IP；必须根据实际路由配置验证反向访问。本次没有记录具体路由或 NAT 配置，因此不将某一种组网方案写成已验证的必要条件。

## 3. 创建专用 Windows 本地账户

为了避免将个人 Windows 主账户密码保存到打印机中，我选择了本地普通账户 `temp`。这里的 temp 只是账户名称，并不是 Windows 的特殊临时账户。

在管理员 PowerShell 中检查账户：

~~~powershell
Get-LocalUser -Name temp
~~~

若不存在，可以创建（已有账户则跳过）：

~~~powershell
$password = Read-Host "设置扫描账户密码" -AsSecureString
New-LocalUser -Name "temp" -Password $password -Description "扫描文件接收账户"
~~~

账户应保持启用，设置独立密码，不加入 Administrators 管理员组。Windows Hello PIN 不能代替 SMB 账户密码。不推荐启用内置 Guest 或关闭密码保护共享来规避认证。

打印机使用该账户进行网络登录时，不需要在 Windows 桌面上持续登录 temp。

## 4. 建立 Windows 共享目录

最初我曾将扫描目录放在个人桌面下，随后改为独立目录 `D:\scan`，这样个人文件与网络共享文件可以分别管理。独立目录本身并不会自动隔离权限，仍需正确配置 NTFS ACL。

### 4.1 创建共享

创建 `D:\scan` 后，右键文件夹，选择“属性 → 共享 → 高级共享”，勾选“共享此文件夹”，共享名称填写 `scan`。

也可以在管理员 PowerShell 中建立共享（仅在同名共享不存在时执行）：

~~~powershell
New-Item -ItemType Directory -Path "D:\scan" -Force
New-SmbShare -Name "scan" -Path "D:\scan" -ChangeAccess "$env:COMPUTERNAME\temp"
~~~

使用高级共享时，在“权限”中为 temp 授予读取和更改权限；个人主账户及管理员按实际需要保留管理权限。

### 4.2 配置 NTFS 权限

SMB 共享权限与 NTFS 安全权限必须分别满足要求。文件夹属性中的“安全”选项卡决定账户可以对磁盘中的文件执行哪些操作。

| 权限层 | 推荐给 temp 的权限 |
| --- | --- |
| SMB 共享权限 | 更改（Change） |
| NTFS 安全权限 | 修改（Modify） |

在文件夹属性中选择“安全 → 编辑”，添加 temp 并允许“修改”。如果文件夹继承了不必要的普通用户组权限，可以在高级安全设置中按需调整继承；先确认个人账户、SYSTEM 和管理员的必要权限得到保留，不要直接拒绝 Everyone。

检查共享及 NTFS 权限：

~~~powershell
Get-SmbShare -Name scan | Format-List Name, Path, EncryptData
Get-SmbShareAccess -Name scan
icacls "D:\scan"
~~~

建议最终将 temp 的权限设置为修改，而不是完全控制：

~~~powershell
icacls "D:\scan" /grant:r "$($env:COMPUTERNAME)\temp:(OI)(CI)M"
~~~

其中 `/grant:r` 替换该账户的显式允许权限，`OI` 表示子文件继承，`CI` 表示子目录继承，`M` 表示修改。此命令不删除其他用户的权限，也不会取消已有拒绝条目。已有独立 ACL 的子文件需要另行检查。

## 5. 先在本机验证 SMB

在连接打印机之前，我先用 temp 账户测试 Windows 本机共享。

在 CMD 或 PowerShell 中打开一个以 temp 身份运行的 CMD 窗口（以计算机名 PC-NAME 为例）：

~~~cmd
runas /user:PC-NAME\temp cmd.exe
~~~

输入账户密码后，在新 CMD 中逐条执行（PC-NAME 应替换为实际计算机名）：

~~~cmd
whoami
net use \\localhost\scan * /user:PC-NAME\temp
dir \\localhost\scan
echo SMB TEST > \\localhost\scan\temp-test.txt
type \\localhost\scan\temp-test.txt
~~~

`net use` 中的星号表示交互式输入密码，避免将明文密码写入命令。

本次实际测试中，账户登录、SMB 连接和文件写入均成功。曾经误将 `dir` 和 `echo` 粘贴到同一行，出现“找不到网络名”，分开执行后正常。这并不是共享设置故障。

为了进一步验证文件操作权限，还可以测试重命名和删除（只针对刚创建的测试文件）：

~~~cmd
ren \\localhost\scan\temp-test.txt temp-test-renamed.txt
del \\localhost\scan\temp-test-renamed.txt
net use \\localhost\scan /delete
~~~

本机写入成功只能证明本机 SMB 连接和基本写入能力，并不能保证打印机跨子网访问成功，也不能证明具备删除、重命名等所有权限。

## 6. 配置 HP 打印机扫描至网络文件夹

浏览器打开打印机的 IP 地址，进入 HP Embedded Web Server（EWS）管理界面，找到“扫描至网络文件夹”的快速设置入口，创建或编辑扫描目标。

配置参考如下：

| 设置项 | 填写方式 |
| --- | --- |
| 网络路径 | `\\192.0.2.10\scan`，替换为 Windows 实际可达 IP |
| 登录身份验证选项 | 始终使用以下凭据 |
| 用户名 | `PC-NAME\temp`，替换为 Windows 实际计算机名 |
| 密码 | temp 的实际账户密码 |
| 安全 PIN | 可自行设置 4–8 位数字 |
| 原稿尺寸 | A4 |
| 内容方向 | 纵向，按需调整 |
| 深度 | 5（正常），按需调整 |
| 默认文件类型 | PDF |
| 色彩格式 | 彩色或按需选择 |
| 分辨率 | 普通文档建议 300 dpi，实际以设备可选项为准 |

注意：网络路径中的 IP 是接收扫描文件的 Windows 电脑地址，不是打印机自身的地址。用户名仍然使用 Windows 计算机名加本地用户名，不需要将账户前缀也改成 IP。

安全 PIN 是打印机控制面板上的快捷设置访问保护，与 Windows 账户密码不同。

可以使用 `%DEVICE_DATE_YYYYMMDD%` 作为文件名前缀，后面加 `_scan`，如设备支持则使用时间或序号避免重名。若文件名日期不正确，应检查打印机的系统时间。上述扫描参数是推荐值，并非本次最终所有参数的实测记录。

填写后点击“应用并测试”，通过后可在打印机控制面板选择对应的扫描快捷设置，将文档保存为 PDF。

## 7. 实际故障：没有写权限

本机已经使用 temp 成功写入共享文件，但是打印机测试仍然显示：

> 没有写权限。请检查共享文件夹的权限。有关详细信息，请与网络管理员或负责设置您网络的人员联系。

### 7.1 排查 SMB 协议设置

在 PowerShell 中查询：

~~~powershell
Get-SmbServerConfiguration |
    Format-List EnableSMB1Protocol,
                EnableSMB2Protocol,
                EnableSecuritySignature,
                RequireSecuritySignature,
                EncryptData,
                RejectUnencryptedAccess
~~~

本次故障排查时实际得到的主要配置：

~~~text
EnableSMB1Protocol       : False
EnableSMB2Protocol       : True
EnableSecuritySignature  : False
RequireSecuritySignature : False
EncryptData              : False
RejectUnencryptedAccess  : True
~~~

共享自身的 EncryptData 也为 False。共享权限当时允许 Everyone 和 Administrators 完全控制，因此并非缺少 SMB 共享层的写入授权。

以上是故障排查时记录的系统现状，不是建议关闭 SMB 签名或加密的配置教程。无需为了复现本次成功结果而主动降低 Windows 的 SMB 安全策略。

### 7.2 找到关键差异：读取、写入不等于修改

查询新目录的 NTFS 权限后，发现 temp 当时拥有以下权限（其余账户条目省略）：

~~~text
PC-NAME\temp:(CI)(RX)
PC-NAME\temp:(OI)(CI)(R,W)
~~~

这些权限允许基本的读取和写入，但没有完整的 Modify 权限，例如未明确授予删除权限。打印机验证目录或保存文件时可能涉及临时文件清理、重命名等操作；具体内部操作没有抓包确认，不能断言是哪一个 SMB 请求失败。

### 7.3 已验证的解决方法

将 temp 对扫描目录的 NTFS 权限由读取、写入等调整为“修改”：

~~~powershell
icacls "D:\scan" /grant:r "$($env:COMPUTERNAME)\temp:(OI)(CI)M"
~~~

随后再次在 HP 管理页面点击“应用并测试”。

**实际结果：测试成功，打印机可以连接 Windows 共享文件夹并将扫描 PDF 保存到电脑中。**

本次没有通过启用 SMB 1.0、开放 Guest 或关闭防火墙来解决故障。关键经验是：普通文件写入测试正常，不代表第三方 SMB 客户端的完整文件操作一定正常；优先检查权限范围而不是盲目降低协议安全要求。

## 8. 其他故障的分层排查

如果上述配置仍不能工作，可以按以下顺序检查。

| 现象 | 排查方向 |
| --- | --- |
| 找不到网络路径 | IP、跨子网路由、主机名解析、共享名称 |
| TCP 445 无法访问 | Windows SMB 服务、路由及入站防火墙 |
| 用户名或密码错误 | 本地账户状态、实际密码及网络登录策略 |
| Windows 可以写入但打印机提示没有写权限 | NTFS 修改权限、实际登录身份、SMB 兼容性 |
| SMB 会话查询拒绝访问 | 在管理员 PowerShell 中重新查询 |
| 扫描结果未出现 | 目标路径、实际扫描任务结果及文件命名 |

在 Windows 接收端查询网络及共享：

~~~powershell
Get-NetIPAddress -AddressFamily IPv4 |
    Format-Table InterfaceAlias, IPAddress
Get-Service LanmanServer
Get-NetTCPConnection -LocalPort 445 -State Listen
Get-SmbShare -Name scan
Get-SmbShareAccess -Name scan
icacls "D:\scan"
~~~

在与打印机具有相同路由条件的另一台 Windows 电脑上，可以测试（替换示例 IP）：

~~~powershell
Test-NetConnection 192.0.2.10 -Port 445
~~~

测试电脑如果使用了独立的虚拟组网客户端，其可达性可能与打印机不同，不能直接作为打印机连通的证据。

打印机再次测试时，在管理员 PowerShell 中查看服务端会话及最近日志：

~~~powershell
Get-SmbSession |
    Format-Table ClientComputerName, ClientUserName, Dialect, NumOpens

Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624,4625
    StartTime = (Get-Date).AddMinutes(-5)
} | Format-List TimeCreated, Id, Message
~~~

4624 表示登录成功，4625 表示登录失败，应结合登录类型 3、用户名和来源地址分析。日志是否存在取决于审核配置；短暂 SMB 会话也可能在查询前已经关闭。

## 9. 最终安全建议与总结

扫描账户只需要目标共享的必要访问权限。建议保留密码保护共享、禁用 Guest 和 SMB 1.0、使用独立普通账户，并限制防火墙及虚拟组网访问范围。不要将 TCP 445 直接映射到公网。

测试期间使用了 Everyone 完全控制的共享权限。长期使用时，建议先确保个人账户和 temp 的共享授权存在，再移除不必要的 Everyone 共享授权；这属于后续安全优化，并非本次已验证的修复动作。NTFS 层也应检查其他个人目录是否意外向普通用户组开放。

本次成功方案可以概括为：

- 独立的 Windows 共享目录 `D:\scan`，共享名 `scan`。
- 使用专用本地账户 temp 进行 SMB 身份验证。
- 由于虚拟组网跨越不同路由器管理的子网，使用可达的 Windows IP 地址而非主机名作为 UNC 路径。
- **将 temp 的 NTFS 权限调整为“修改（Modify）”，解决 HP 打印机的“没有写权限”错误。**
- 在打印机上完成应用并测试，实际扫描 PDF 成功保存。

本次配置已经通过实际扫描验证。对于具体的打印机固件内部文件操作和虚拟组网路由细节，未做进一步抓包或配置审计，因此不作未经验证的结论。
