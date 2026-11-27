---
layout: single
title: "Windows 使用 PyInstaller 将 Python 程序打包为 EXE：从环境配置到一键构建"
slug: "windows-python-pyinstaller-exe-packaging"
excerpt: "介绍如何在 Windows 上使用 PyInstaller 打包 Python 命令行及 GUI 程序，配置虚拟环境、单文件输出、图标、资源文件、管理员权限和一键构建脚本，并排查常见运行问题。"
categories: 技术 Windows Python
tags: [Python, PyInstaller, Windows, EXE, Tkinter, PowerShell, 软件打包, 数字签名]
hidden: false
---

## 1. 为什么使用 PyInstaller

开发 Python 桌面工具时，如果希望其他 Windows 用户直接双击运行，而不需要提前安装 Python 和相关第三方库，可以使用 PyInstaller 将程序及运行所需的 Python 解释器和依赖打包为可执行程序。

PyInstaller 支持命令行程序以及 Tkinter、PyQt、PySide 等常见 GUI 框架。它不是跨平台编译器：要生成 Windows EXE，应在 Windows 环境下构建，并使用与目标架构相适配的 Python 解释器。

本文以一个 Tkinter 证书签名工具 certificate_signer_gui_v10.py 为例，介绍可复用于其他 Python 项目的打包流程。实际使用时，将文件名和项目路径替换成自己的即可。

## 2. 准备项目及独立打包环境

假设项目目录为：

~~~text
D:\APPz\CertificateSigner\
    certificate_signer_gui_v10.py
~~~

首先在 PowerShell 中进入项目目录并检查 Python：

~~~powershell
Set-Location D:\APPz\CertificateSigner
python --version
python -c "import struct; print(struct.calcsize('P') * 8)"
~~~

第二条检查命令用于输出 Python 解释器的位数。通常建议使用 64 位 Python 构建面向 64 位 Windows 的程序。

创建虚拟环境并安装 PyInstaller：

~~~powershell
python -m venv .venv

.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install pyinstaller

.\.venv\Scripts\python.exe -m PyInstaller --version
~~~

独立虚拟环境有助于隔离项目依赖，也能避免打包时使用错误的 Python 解释器。这里直接调用虚拟环境中的 python.exe，不需要执行 Activate.ps1，也不需要修改 PowerShell 执行策略。

如果项目依赖第三方库，并且已经提供 requirements.txt，应先安装运行依赖：

~~~powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
~~~

打包之前先确认源程序能够正常运行：

~~~powershell
.\.venv\Scripts\python.exe certificate_signer_gui_v10.py
~~~

Tkinter 通常随 Windows 官方 Python 安装程序提供，可以用下面的命令测试其是否可用：

~~~powershell
.\.venv\Scripts\python.exe -m tkinter
~~~

## 3. 使用 PyInstaller 打包

### 3.1 最简单的打包命令

~~~powershell
.\.venv\Scripts\python.exe -m PyInstaller certificate_signer_gui_v10.py
~~~

默认使用目录模式（onedir），可执行文件和支持文件一起位于 dist 下的应用目录中。

### 3.2 打包成单个 EXE

对于没有命令行交互需求的桌面 GUI 工具，推荐使用以下命令：

~~~powershell
.\.venv\Scripts\python.exe -m PyInstaller `
    --onefile `
    --windowed `
    --clean `
    --noupx `
    --name "CertificateSigner_v10" `
    certificate_signer_gui_v10.py
~~~

PowerShell 中反引号用于续行，其后不要保留空格。也可以将所有参数写在同一行。

### 3.3 参数说明

| 参数 | 作用 |
| --- | --- |
| --onefile / -F | 将支持文件与程序封装成单个可执行文件 |
| --onedir / -D | 生成一个包含 EXE 与支持文件的目录，默认模式 |
| --windowed / -w | Windows GUI 程序不显示控制台窗口 |
| --console / -c | 保留控制台，适合命令行程序和运行调试 |
| --name / -n | 指定应用名称及 spec 文件名称 |
| --clean | 清理 PyInstaller 构建缓存及临时文件 |
| --noupx | 不使用 UPX 压缩 |
| --noconfirm / -y | 无需交互确认即可替换构建输出目录 |
| --icon | 指定应用图标 |
| --uac-admin | 请求 Windows 管理员权限 |
| --distpath | 指定发布产物目录 |
| --workpath | 指定构建工作目录 |

### 3.4 单文件与目录模式如何选择

| 对比项 | onefile | onedir |
| --- | --- | --- |
| 分发形式 | 一个 EXE | 整个程序目录 |
| 启动速度 | 通常较慢，需要解包 | 通常较快 |
| 排查依赖问题 | 相对困难 | 较直观 |
| 适用场景 | 小型便携工具 | 大型程序、开发调试 |

单文件程序在运行时会将部分资源解包至临时目录。它不意味着所有运行过程都发生在 EXE 内部。

建议先使用 onedir + console 测试，确认功能正常后，再根据发布需求切换为 onefile + windowed。

## 4. 查看输出目录

打包完成后的典型项目结构如下：

~~~text
CertificateSigner/
├── .venv/
├── build/
├── dist/
│   └── CertificateSigner_v10.exe
├── certificate_signer_gui_v10.py
└── CertificateSigner_v10.spec
~~~

| 文件或目录 | 说明 |
| --- | --- |
| .venv | 本地 Python 虚拟环境 |
| build | 构建过程中生成的中间文件、日志 |
| dist | 最终发布产物 |
| .spec | PyInstaller 的构建配置，可用于后续重复构建 |

单文件模式下，通常只需分发 dist 中的 EXE，以及程序运行所需但没有封装进去的外部配置或数据文件。

目录模式下则应分发完整的 dist 应用子目录，不要只复制其中的 EXE。

## 5. 常用打包配置

### 5.1 自定义应用图标

准备 Windows ICO 文件，例如 icon.ico，执行：

~~~powershell
.\.venv\Scripts\python.exe -m PyInstaller `
    --onefile `
    --windowed `
    --clean `
    --noupx `
    --icon "icon.ico" `
    --name "CertificateSigner_v10" `
    certificate_signer_gui_v10.py
~~~

此参数设置 EXE 图标。GUI 窗口自身的图标如需单独设置，还应在 Tkinter 或其他 GUI 框架中配置。

### 5.2 管理员权限

如果应用确实需要修改计算机级证书库、系统设置等受保护资源，可以增加：

~~~powershell
--uac-admin
~~~

但不推荐对所有桌面工具默认启用该参数。普通文件操作及当前用户范围的证书操作通常不需要提升权限。确实需要时，可以右键应用选择“以管理员身份运行”。

如果使用另一个管理员账户完成 UAC 提升，当前用户证书库可能对应提升后的账户，需要特别注意。

### 5.3 打包资源文件

如果程序依赖图片、模板、静态配置等资源，可以使用 --add-data。例如，使用当前 PyInstaller 文档中的 SOURCE:DEST 语法：

~~~powershell
.\.venv\Scripts\python.exe -m PyInstaller `
    --onefile `
    --windowed `
    --add-data "assets:assets" `
    app.py
~~~

旧版本参数格式可能不同，以本机 PyInstaller --help 为准。

程序可以根据 __file__ 定位随程序分发的只读资源：

~~~python
from pathlib import Path

# PyInstaller 会在打包程序中设置 __file__，用于定位内置资源。
resource_dir = Path(__file__).resolve().parent / "assets"
icon_path = resource_dir / "icon.png"
~~~

不要把持久化数据库、用户配置等可写数据保存在单文件解包后的临时目录中。可将其保存到用户目录下的专用应用数据目录。

### 5.4 处理动态导入

PyInstaller 无法识别某些运行时动态导入的模块。如果打包后出现 ModuleNotFoundError，应先确认模块已经安装在构建环境，然后根据报错补充隐藏导入：

~~~powershell
.\.venv\Scripts\python.exe -m PyInstaller `
    --onefile `
    --hidden-import "实际缺失的模块名称" `
    app.py
~~~

对于需要收集整个包的数据、二进制文件及子模块的情况，可以按需使用 --collect-all。不要盲目将所有依赖全部加入，避免体积膨胀。

## 6. 创建一键打包脚本

在项目根目录创建 build.bat，将下列内容保存进去。后续升级版本时，只需要修改应用名称和源文件名。

~~~bat
@echo off
chcp 65001 >nul
setlocal
cd /d "%~dp0"

REM 配置应用名称与入口文件
set "APP_NAME=CertificateSigner_v10"
set "SOURCE_FILE=certificate_signer_gui_v10.py"
set "PYTHON=.venv\Scripts\python.exe"

REM 检查入口文件
if not exist "%SOURCE_FILE%" (
    echo Source file not found: %SOURCE_FILE%
    goto :fail
)

REM 首次运行时创建隔离环境
if not exist "%PYTHON%" (
    python -m venv .venv
    if errorlevel 1 goto :fail
)

REM 安装项目依赖（如果存在）
if exist requirements.txt (
    "%PYTHON%" -m pip install -r requirements.txt
    if errorlevel 1 goto :fail
)

REM 安装打包工具
"%PYTHON%" -m pip install pyinstaller
if errorlevel 1 goto :fail

REM 构建单文件 GUI 应用
"%PYTHON%" -m PyInstaller ^
    --onefile ^
    --windowed ^
    --clean ^
    --noupx ^
    --noconfirm ^
    --name "%APP_NAME%" ^
    "%SOURCE_FILE%"

if errorlevel 1 goto :fail

echo.
echo Build succeeded: dist\%APP_NAME%.exe
explorer "%~dp0dist"
pause
exit /b 0

:fail
echo.
echo Build failed. Check the output above.
pause
exit /b 1
~~~

双击 build.bat 即可执行完整构建流程。注意 --noconfirm 会允许覆盖旧的构建产物，发布版本应先单独归档。

如果需要稳定复现构建，建议在构建依赖文件中固定经过验证的 PyInstaller 版本，并记录 Python 版本和其他依赖版本。

## 7. 使用 spec 文件重复构建

PyInstaller 第一次运行时会自动创建 spec 文件。

当项目开始包含多个资源目录、复杂依赖或自定义 hook 时，可以将这些配置维护在 spec 文件中，再执行：

~~~powershell
.\.venv\Scripts\python.exe -m PyInstaller --clean CertificateSigner_v10.spec
~~~

使用 spec 文件构建时，多数打包参数已经由该文件定义，不应期望重新传入 --onefile、--windowed 等参数来覆盖它们。应直接维护 spec 中对应的配置。

## 8. 对打包完成的 EXE 进行数字签名

EXE 打包与数字签名是不同的工作。可以在构建完成后使用 Windows Authenticode 为发布产物添加签名。

例如，先在 Windows PowerShell 中选择一个有效的、包含私钥的代码签名证书：

~~~powershell
Get-ChildItem Cert:\CurrentUser\My -CodeSigningCert
~~~

使用实际证书指纹定位证书，然后签名：

~~~powershell
$cert = Get-Item "Cert:\CurrentUser\My\实际证书SHA1指纹"
$exe = Resolve-Path ".\dist\CertificateSigner_v10.exe"

Set-AuthenticodeSignature -FilePath $exe.Path `
    -Certificate $cert `
    -HashAlgorithm SHA256
~~~

如果本机不支持 -CodeSigningCert 动态参数，可以使用证书管理器 certmgr.msc 查看证书，核对代码签名 EKU、私钥和指纹，再通过 Get-Item 定位。

验证签名：

~~~powershell
Get-AuthenticodeSignature -FilePath $exe.Path |
    Format-List Status, StatusMessage, SignerCertificate
~~~

也可以通过 EXE 属性中的“数字签名”选项卡检查签名者。

对于证书签名工具本身，可以使用源代码启动的工具签署已经生成的 EXE，避免修改正在运行的自身文件。

注意：

- 每次重新构建 EXE 后都应重新签名。
- 自签名证书不代表 Microsoft SmartScreen 已认可该程序，也不能保证其他用户不再看到安全提示。
- 不要将私钥、PFX 文件或证书密码打包进 EXE。
- 打包前先检查资源目录和依赖是否包含不应公开的配置或密钥。

## 9. 常见问题

| 问题 | 解决方法 |
| --- | --- |
| 双击 EXE 后立即退出 | 先使用 --console 打包，从 PowerShell 启动并查看异常 |
| 提示 ModuleNotFoundError | 检查虚拟环境依赖及动态导入，必要时增加 --hidden-import |
| 找不到图片或配置文件 | 检查 --add-data、资源相对路径及运行时目录 |
| 生成文件体积较大 | EXE 包含 Python 解释器及依赖，这是正常现象；检查是否引入不必要的库 |
| 单文件启动较慢 | 改用 --onedir，减少启动解包开销 |
| 目标电脑运行失败 | 检查操作系统兼容性、CPU 架构及外部系统依赖 |
| EXE 被安全软件警告 | 检查构建环境及产物，使用可信来源、签名和误报申诉机制，不要直接关闭安全保护 |

PyInstaller 不会自动替代应用所调用的系统组件。例如，证书签名工具仍依赖目标 Windows 电脑的 PowerShell、证书库以及 rdpsign.exe 等底层能力。

建议在未安装 Python 的测试电脑或虚拟机上进行实际运行测试，包括文件选择、资源加载、权限申请及主要业务流程。不能仅以构建命令返回成功判断应用所有功能均正常。

## 10. 总结

常见 Python GUI 小工具可以使用下面的命令快速打包：

~~~powershell
python -m PyInstaller --onefile --windowed --clean --noupx --name MyApp app.py
~~~

基本发布流程为：创建隔离环境、安装依赖、验证源码运行、打包、在目标环境测试、按需进行数字签名、分发发布产物。

本文中的证书签名工具用于说明打包流程，并非已经完成该工具在所有 Windows 版本上的兼容性测试。

## 参考资料

- [PyInstaller 官方文档：Using PyInstaller](https://pyinstaller.org/en/stable/usage.html)
- [PyInstaller 官方文档：What PyInstaller Does and How It Does It](https://pyinstaller.org/en/stable/operating-mode.html)
- [PyInstaller 官方文档：Using Spec Files](https://pyinstaller.org/en/stable/spec-files.html)
- [PyInstaller 官方文档：Run-time Information](https://pyinstaller.org/en/stable/runtime-information.html)
- [Microsoft Learn：Set-AuthenticodeSignature](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-authenticodesignature)
