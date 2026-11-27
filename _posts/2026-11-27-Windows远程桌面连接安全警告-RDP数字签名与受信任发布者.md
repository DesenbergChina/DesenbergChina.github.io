---
layout: single
title: "Windows 远程桌面连接安全警告：通过 RDP 数字签名与受信任发布者解决"
slug: "windows-rdp-file-signing-trusted-publisher"
excerpt: "针对 Windows 2026 年远程桌面安全更新，介绍如何创建自签名代码签名证书、签署 RDP 文件、配置信任及 SHA-256 发布者指纹，在保留其他安全警告的情况下避免自己的 RDP 文件反复弹窗。"
categories: 技术 Windows 网络
tags: [Windows, RDP, 远程桌面, PowerShell, 数字签名, 证书, 组策略, 安全]
hidden: false
---

## 1. 问题现象

使用 Windows 自带的远程桌面连接（Remote Desktop Connection，`mstsc.exe`）时，可以将常用服务器的地址、账户和连接参数保存为 `.rdp` 文件，以后直接双击连接。

从 2026 年 4 月安全更新开始，Windows 对打开 RDP 文件增加了新的安全确认机制。即使文件是自己保存的，也可能在每次打开时出现安全警告。

这是因为 RDP 文件不仅包含服务器地址，还可能要求重定向本地剪贴板、磁盘、打印机等资源。恶意文件可以借此诱导用户连接不可信的远程计算机。

对于自己长期使用的固定连接，我更倾向于**只信任自己签名的 RDP 文件，而不是全局关闭安全警告**。

本文以 Windows 11 或具有相应组策略的 Windows 版本为例。所有操作均在发起远程连接的客户端进行；如果签名与连接分别在不同电脑上进行，需要把公钥证书和信任配置部署到连接客户端。

## 2. 先区分两类安全警告

| 警告类型 | 验证对象 | 对应解决方法 |
| --- | --- | --- |
| RDP 文件发布者安全警告 | 本地打开的 RDP 配置文件及其签名者 | RDP 数字签名、证书信任、受信任 RDP 发布者策略 |
| 无法验证远程计算机身份 | 实际连接的远程服务器证书 | 在服务器端配置合适的 RDP/TLS 证书，并校验名称和证书链 |

本文解决的是第一类。给 RDP 文件签名并不会替远程服务器安装 TLS 证书，也不能解决网络、NLA 或账号认证失败。

## 3. 解决思路

~~~text
创建专用代码签名证书（包含私钥）
              |
              v
信任该证书的公钥
              |
              v
使用 rdpsign.exe 签署自己的 RDP 文件
              |
              v
将证书 SHA-256 指纹登记为受信任 RDP 发布者
              |
              v
重新打开已签名的 RDP 文件
~~~

这里有三个容易混淆的概念：

- 数字签名：证明签名所覆盖的文件内容未被篡改，并标识签名者。
- 证书链信任：客户端能够验证签名证书。
- RDP 发布者信任：远程桌面客户端根据专门的组策略识别允许跳过文件警告的发布者。

签名成功并不代表最后一项已经完成。

## 4. 创建专用代码签名证书

在客户端打开 Windows PowerShell（建议使用系统自带的 Windows PowerShell 5.1）。

~~~powershell
$cert = New-SelfSignedCertificate `
    -Type CodeSigningCert `
    -Subject "CN=My Personal RDP Publisher" `
    -FriendlyName "My Personal RDP Signing" `
    -CertStoreLocation "Cert:\CurrentUser\My" `
    -KeyAlgorithm RSA `
    -KeyLength 3072 `
    -HashAlgorithm SHA256 `
    -KeyUsage DigitalSignature `
    -KeyExportPolicy NonExportable `
    -NotAfter (Get-Date).AddYears(1)

$cert | Format-List Subject, FriendlyName, Thumbprint, NotBefore, NotAfter, HasPrivateKey
~~~

主要参数：

| 参数 | 作用 |
| --- | --- |
| Type | 创建包含 Code Signing EKU 的代码签名证书 |
| Subject / FriendlyName | 证书主体及 Windows 证书管理器中的友好名称 |
| CertStoreLocation | 当前用户的个人证书库 |
| KeyAlgorithm / KeyLength | RSA 密钥算法及长度 |
| HashAlgorithm | 证书自身签名使用的哈希算法 |
| KeyUsage | 允许数字签名 |
| KeyExportPolicy | 私钥是否允许导出，本文默认不可导出 |
| NotAfter | 证书有效期 |

如果需要迁移签名能力或加密备份私钥，可以在创建时将 `NonExportable` 改为 `Exportable`，之后使用带密码的 PFX 备份。仅用于建立信任的其他客户端只需要 CER 公钥文件，不需要 PFX。

已有合适的代码签名证书时，不必重复创建。可通过 `certmgr.msc` 在“个人 → 证书”中查看。

如果重新打开了 PowerShell，原来的 `$cert` 变量不会保留。此时应使用实际证书的 SHA-1 Thumbprint 重新取得该证书，例如：

~~~powershell
$cert = Get-Item "Cert:\CurrentUser\My\实际的SHA1证书指纹"
~~~

## 5. 导出公钥并建立 Windows 信任

### 5.1 导出 CER

在刚才的 PowerShell 会话继续执行：

~~~powershell
$cerPath = Join-Path $env:TEMP "My-RDP-Publisher.cer"
Export-Certificate -Cert $cert -FilePath $cerPath
~~~

CER 文件包含公钥证书，不包含用于签名的私钥。

### 5.2 将公钥加入当前用户的证书信任库

以下步骤仅适用于自己创建、确认来源且控制私钥的专用自签名证书。

~~~powershell
Import-Certificate `
    -FilePath $cerPath `
    -CertStoreLocation "Cert:\CurrentUser\Root"

Import-Certificate `
    -FilePath $cerPath `
    -CertStoreLocation "Cert:\CurrentUser\TrustedPublisher"
~~~

系统可能要求确认安装受信任根证书。确认主体、指纹与自己创建的证书一致后再继续。

也可以通过图形界面操作：运行 `certmgr.msc`，分别进入“受信任的根证书颁发机构 → 证书”和“受信任的发布者 → 证书”，使用导入向导选择上述 CER 文件。

**不要将来源不明的证书加入 Root。** Root 是信任锚，可能影响其他应用的证书验证；不要用此方法信任任意网络下载的证书。对于已有可信 CA 签发的证书，应按其正常证书链建立信任，而不是将普通叶证书随意加入 Root。

## 6. 使用 rdpsign 签署 RDP 文件

### 6.1 保存连接配置并备份

打开 `mstsc.exe`，点击“显示选项”，配置好连接地址、显示、资源重定向等设置，然后另存为 RDP 文件。

以下以桌面上的 `MyServer.rdp` 为示例，请替换为自己的实际路径：

~~~powershell
$rdp = Join-Path ([Environment]::GetFolderPath("Desktop")) "MyServer.rdp"
Copy-Item -LiteralPath $rdp -Destination "$rdp.unsigned.bak"
~~~

### 6.2 获取两种证书指纹

Windows PowerShell 5.1 中的 `$cert.Thumbprint` 通常是 SHA-1 指纹。为兼容不同版本的签名工具和组策略，分别计算两种指纹：

~~~powershell
$sha1 = ($cert.Thumbprint -replace '\s', '').ToUpperInvariant()

$hasher = [System.Security.Cryptography.SHA256]::Create()
try {
    $sha256 = [BitConverter]::ToString(
        $hasher.ComputeHash($cert.RawData)
    ).Replace('-', '')
} finally {
    $hasher.Dispose()
}

"SHA-1:   $sha1"
"SHA-256: $sha256"
"组策略:  sha256:$sha256"
~~~

这里计算的是证书 DER 编码的 SHA-256 哈希，不是 RDP 文件的哈希，也不是 CER 文件的文本内容哈希。

### 6.3 测试签名并正式签名

根据微软文档，新版 `rdpsign.exe` 使用 `/sha256` 参数。先使用 `/l` 测试，不修改原文件：

~~~powershell
rdpsign.exe /sha256 $sha256 /v /l "$rdp"
~~~

需要注意的是，在我此前的 Windows 环境中，向 `/sha256` 传入真正的 SHA-256 指纹曾返回证书未找到错误（`0x80092004`），而传入 Windows 证书库的传统 SHA-1 Thumbprint 可以成功定位并签署证书。若遇到同样的兼容问题，可尝试：

~~~powershell
rdpsign.exe /sha256 $sha1 /v /l "$rdp"
~~~

这是特定环境的兼容性经验，并非所有 Windows 版本都具有这种行为。可先运行 `rdpsign.exe /?` 检查本机工具支持的参数。

只有测试成功后才移除 `/l`，使用**刚才测试通过的指纹**正式签名：

~~~powershell
# 若 SHA-256 指纹测试成功：
rdpsign.exe /sha256 $sha256 /v "$rdp"

# 若本机仅使用传统 Thumbprint 定位证书时测试成功，则改用：
# rdpsign.exe /sha256 $sha1 /v "$rdp"
~~~

正式签名会覆盖输入 RDP 文件。成功后通常会看到签名成功的提示。

注意：上述签名工具的证书定位参数与下一节的组策略 SHA-256 指纹是两件事。不要因为本机工具使用 SHA-1 Thumbprint 定位证书，就把组策略也配置为 SHA-1。

## 7. 配置受信任 RDP 发布者组策略

即使 RDP 文件签名成功，Windows 也可能继续要求确认。这是因为签名者尚未被配置成受信任的 RDP 发布者。

按 `Win + R`，运行：

~~~text
gpedit.msc
~~~

依次进入：

~~~text
计算机配置
  → 管理模板
    → Windows 组件
      → 远程桌面服务
        → 远程桌面连接客户端
~~~

找到“指定代表受信任的 .rdp 发布者的证书指纹”（中文名称可能随系统翻译变化），英文策略名称是：

~~~text
Specify thumbprints of certificates representing trusted .rdp publishers
~~~

将策略设置为“已启用”。

2026 年 7 月安全更新后的新版策略支持 SHA-2 指纹。在我此前使用的新版策略界面中，SHA-256 指纹格式为 `sha256:` 加连续的十六进制字符。

可以用 PowerShell 直接将正确格式复制到剪贴板：

~~~powershell
Set-Clipboard -Value "sha256:$sha256"
~~~

将剪贴板内容粘贴到策略的证书指纹输入框。如果配置多个发布者，应保留已有合法条目，并按本机帮助说明使用英文逗号分隔。

对于支持 SHA-2 的新版策略，建议勾选“不允许 SHA-1 指纹”（如果有这一选项）。旧版策略可能只支持 SHA-1，应优先更新系统，具体格式以本机策略的帮助文字为准。

本文只修改这一条发布者信任策略；不关闭未知发布者的警告，也不修改允许打开 RDP 文件的其他策略。计算机范围的策略通常需要管理员权限；Windows Home 可能不提供本地组策略编辑器，本文不建议使用未经验证的注册表替代方案。企业管理的设备应遵守组织策略。

保存后，可在管理员 PowerShell 中运行：

~~~powershell
gpupdate /force
~~~

关闭已有的远程桌面连接窗口，再重新双击已签名的 RDP 文件。

需要特别注意：微软说明受信任 RDP 文件请求的本地资源重定向可能自动启用。因此，在签名前应仔细检查剪贴板、磁盘、打印机等重定向选项，只保留实际需要的资源。受信任的是整个发布者，而非仅这一份文件；应为个人 RDP 签名使用独立证书，并妥善保护私钥。

## 8. 常见问题排查

| 现象 | 排查方向 |
| --- | --- |
| 签名提示找不到证书 | 检查证书库位置、证书指纹及本机 rdpsign 参数兼容性 |
| 证书存在但无法签名 | 检查私钥、Code Signing EKU、有效期及私钥访问权限 |
| 签名成功但仍显示文件发布者警告 | 检查证书链信任、RDP 发布者策略、SHA-256 前缀和指纹是否匹配 |
| 修改连接参数后重新出现警告 | 从原始文件重新保存设置并再次签名 |
| 仍提示无法验证远程计算机身份 | 检查服务器端 RDP/TLS 证书，而不是重新签署本地 RDP 文件 |
| 策略无效 | 确认系统版本及更新、策略作用范围，以及是否被组织策略覆盖 |

RDP 文件中的 `signscope:s:` 和 `signature:s:` 字段可用来初步判断是否存在签名结构，但仅看到字段并不能证明签名有效，最终应由 Windows 远程桌面客户端验证。

## 9. 取消信任与证书维护

如果不再使用该证书，或者怀疑私钥泄露：

1. 从受信任 RDP 发布者策略中移除该证书指纹，保留其他合法发布者条目。
2. 使用 `certmgr.msc` 从当前用户的 Trusted Publishers 和 Root 中删除对应的公钥证书，核对指纹，避免删除其他证书。
3. 更新组策略；如有需要，创建新证书并重新签署自己的 RDP 文件。
4. 如果不再需要旧私钥，再考虑删除个人证书库中的对应证书。

如果在多台客户端上部署过信任，需要分别移除相应配置。

## 10. 总结

针对 Windows 远程桌面文件的安全警告，推荐使用专用代码签名证书、Windows 证书信任和受信任 RDP 发布者策略相结合的方法。

这样可以为自己维护的 RDP 文件建立明确的信任，而不是为了减少一次点击就关闭未知文件的安全保护。

## 参考资料

- [Microsoft Learn：Understanding security warnings when opening Remote Desktop (RDP) files](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/remotepc/understanding-security-warnings)
- [Microsoft Learn：RDP file security settings in Group Policy](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/remotepc/manage-rdp-file-security-settings-with-group-policy)
- [Microsoft Learn：rdpsign](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/rdpsign)
- [Microsoft Learn：New-SelfSignedCertificate](https://learn.microsoft.com/en-us/powershell/module/pki/new-selfsignedcertificate)
- [Microsoft Learn：Import-Certificate](https://learn.microsoft.com/en-us/powershell/module/pki/import-certificate)
