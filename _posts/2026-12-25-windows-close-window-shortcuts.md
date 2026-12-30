---
layout: single
title: "Windows 关闭窗口快捷键汇总：鼠标中键、Alt + F4 与强制结束任务"
slug: "windows-close-window-shortcuts"
excerpt: "整理 Windows 10/11 中关闭窗口、标签页、文档、虚拟桌面以及结束无响应程序的常用操作，区分正常关闭、退出程序和最小化，并补充 Chrome、Edge、Firefox、文件资源管理器和 VS Code 的快捷键。"
categories: 技术 Windows
tags: [Windows 11, 快捷键, 窗口管理, 任务管理器, 效率工具]
hidden: false
toc: true
---

在 Windows 中，关闭一个浏览器标签页、关闭整个窗口、退出软件和强制结束进程是不同的操作。选对快捷键，既能减少鼠标操作，又能避免误关闭其他文档或丢失未保存的数据。

本文以 Windows 11 为主，同时说明 Windows 10 的常见行为。快捷键以默认设置为准；个别应用、自定义键位、键盘布局及系统版本可能有所不同。

## 1. 常用快捷键速查

| 快捷键 | 作用 | 适用场景 |
| --- | --- | --- |
| 鼠标中键点击任务栏窗口缩略图 | 关闭对应窗口，无需先切换到该窗口 | Windows 10/11 标准任务栏预览 |
| 鼠标中键点击浏览器标签 | 关闭对应标签页 | Chrome、Edge、Firefox 等 |
| `Alt + F4` | 请求关闭当前活动窗口 | 大多数桌面应用 |
| `Ctrl + W` | 关闭当前标签页、文档或窗口 | 浏览器、文件资源管理器、支持该快捷键的编辑器 |
| `Ctrl + F4` | 关闭当前文档或标签页 | 支持多文档或多标签的应用 |
| `Ctrl + Shift + W` | 关闭当前窗口 | Chrome、Edge、Firefox 等支持此快捷键的应用 |
| `Alt + Space` → `C` | 打开系统菜单后执行关闭访问键 | 菜单中关闭项的访问键为 C 时 |
| 双击标题栏左上角系统图标 | 正常关闭对应窗口 | 显示并支持系统图标的窗口 |
| `Shift + 右键` 任务栏图标，再选择关闭 | 打开应用或窗口组的窗口菜单 | 标准任务栏 |
| `Alt + -` → 选择关闭 | 打开 MDI 文档子窗口菜单，再关闭文档 | 传统多文档界面（MDI），非普通顶层窗口 |
| `Esc` | 取消或退出当前菜单、弹窗等 | 支持取消操作的界面 |
| `Alt + Tab` | 切换至目标窗口 | 找到需要关闭的窗口，再按 Alt + F4 |
| `Ctrl + Alt + Tab`，再选中窗口按 `Delete` | 在任务切换器内关闭选中的窗口 | 部分 Windows 10/11 版本 |
| `Win + Tab` | 打开任务视图 | 管理多个窗口及虚拟桌面 |
| `Win + Ctrl + F4` | 关闭当前虚拟桌面 | 多桌面工作环境 |
| `Ctrl + Shift + Esc` | 打开任务管理器 | 程序无响应时进一步结束任务 |
| `Ctrl + Shift + T` | 重新打开最近关闭的标签页 | 支持该功能的浏览器和编辑器 |

注意：表中的 `+` 表示组合按键；“再”表示先完成前一个操作，再进行下一步。任务管理器、任务视图的快捷键只是打开相应界面，并不直接结束程序。

## 2. 正常关闭窗口

### 2.1 鼠标中键：不必瞄准关闭按钮

如果已经在使用鼠标，中键（通常是向下按一下滚轮，而非滚动）是非常值得掌握的原生窗口管理操作。无需安装额外软件，也不必先激活目标窗口。

**关闭任务栏中的窗口：**

1. 将鼠标悬停在任务栏上正在运行的应用图标上，等待窗口缩略图出现。
2. 将鼠标移动到需要关闭的窗口缩略图上。
3. 按下鼠标中键，即可请求关闭对应窗口。

对于打开多个资源管理器窗口、浏览器窗口或文档窗口的应用，这个方法尤其方便：可以直接选择其中一个窗口关闭，而不必先切换进去。若出现保存确认，请正常处理；它不是强制结束进程。

**注意点击位置：**

| 中键点击位置 | 通常的效果 |
| --- | --- |
| 任务栏弹出的窗口缩略图 | 关闭该窗口 |
| 任务栏应用图标本身 | 尝试打开一个新的应用实例或窗口 |
| 浏览器标签栏中的某个标签 | 关闭该标签，包括非活动标签 |
| 浏览器网页中的超链接 | 在新标签页打开链接 |

在 Windows 10 和 Windows 11 的常见原生任务栏中均有资料记录这一操作，但自定义任务栏、应用实现和系统版本可能影响其行为。若没有显示预览或中键无效，可改用缩略图右上角的关闭按钮。不要把中键全局重映射为关闭窗口，否则可能影响浏览器打开链接等常用操作。

微软出版社的 Windows 10 指南还介绍了任务视图（Win + Tab）中直接中键点击窗口预览来关闭窗口的方式；其他版本可先尝试，若不支持则使用预览上的关闭按钮。

### 2.2 Alt + F4：优先记住的关闭快捷键

先让目标窗口处于活动状态，然后同时按下 `Alt + F4`。它通常相当于单击窗口右上角的关闭按钮。

例如，浏览器有五个标签页时，按下该快捷键通常会关闭整个当前浏览器窗口，而不是只关闭正在看的网页；如果应用中有未保存的文档，软件可能弹出保存确认。

需要注意：

- 有多个独立窗口时，通常只关闭当前活动窗口，而不是同一软件的所有窗口。
- 一些应用会拦截关闭操作，或关闭界面后仍在系统托盘中运行。
- 当桌面本身处于活动状态时，Alt + F4 可能打开关闭 Windows 的对话框；不希望关机时按 Esc 取消。
- 笔记本电脑如果默认将 F4 作为硬件功能键，可能需要同时按 Fn，即 Alt + Fn + F4。具体取决于键盘和 Fn Lock 设置。

Alt + F4 属于正常关闭请求，并不是强制终止进程。

### 2.3 Alt + Space：从窗口菜单关闭

适合希望先确认操作对象，或者不方便使用 F4 的情况。

1. 激活需要关闭的窗口。
2. 按 `Alt + Space` 打开窗口系统菜单。
3. 使用方向键选择“关闭”，按 Enter。

如果菜单中的“关闭”标注了访问键 C，也可以在打开菜单后按 `C`，形成 `Alt + Space` → `C` 的两步操作。

Alt + Space → C 的三个按键不需要同时按下。在支持相应访问键的应用中，它比伸手按 F4 更方便；但不能据此认为它一定比 Alt + F4 支持更多窗口，因为两者都可能被应用自定义处理。

#### 微软官方依据：系统快捷键与菜单访问键

微软的 [Windows 快捷键总表](https://support.microsoft.com/zh-cn/accessibility/windows/keyboard-shortcuts-in-windows) 明确列出 Alt + Space 用于打开活动窗口菜单。Win32 开发文档 [About Menus](https://learn.microsoft.com/en-us/windows/win32/menurc/about-menus#menu-access-keys) 则说明，打开菜单后可以按访问键执行对应菜单项，并以 `&Close\tAlt+F4` 为例区分 C（访问键）与 Alt + F4（快捷键）。这是原生菜单机制，并不是一个独立的三键系统快捷键；示例不代表所有本地化、自定义窗口都使用 C。

标准窗口菜单常见访问键如下（以英文标准菜单及采用相同访问键的本地化菜单为例）：

| Alt + Space 后按键 | 对应操作 |
| --- | --- |
| R | 还原（Restore） |
| M | 移动（Move） |
| S | 调整大小（Size） |
| N | 最小化（Minimize） |
| X | 最大化（Maximize） |
| C | 关闭（Close） |
| Esc | 取消菜单，不关闭窗口 |

若不确定访问键，直接观察菜单标注，或用方向键选中关闭后按 Enter。菜单项也可能因窗口状态不可用。

微软 [WM_SYSCOMMAND](https://learn.microsoft.com/en-us/windows/win32/menurc/wm-syscommand) 文档说明，窗口菜单与标题栏按钮均可触发系统命令；关闭对应 SC_CLOSE。应用可自行处理命令，因此 Alt + Space → C 并不是比 Alt + F4 更强的强制关闭指令。

访问键受系统语言、应用实现等因素影响；例如 PowerToys Run 等工具可能占用 Alt + Space。无法打开标准窗口菜单时，改用 Alt + F4。

### 2.4 Esc：关闭弹窗，不一定关闭窗口

Esc 常用于取消操作、退出菜单或关闭部分对话框。它不是通用的应用退出键。有的应用使用 Esc 退出全屏或取消当前编辑状态，有的则不处理该按键。

对于保存提示等对话框，Esc 可能取消本次关闭，让原来的窗口继续保持打开状态。

**微信等应用中的特殊小窗口：** 据用户提供的知乎文章中的实际使用记录，部分微信内部小窗口在 Ctrl + W、Alt + F4、Alt + Space → C 无效时，Esc 反而可以关闭；图片查看窗口可能需要 Alt + F4，而小程序窗口不一定响应上述按键。这是特定版本的应用行为，不是 Windows 的统一规则，也不能保证新版微信行为相同。遇到类似弹窗时，可以先试 Esc，再尝试其他正常关闭方式。

### 2.5 双击窗口左上角图标：微软明确说明的原生操作

对于带标准系统图标的窗口，双击标题栏左上角的小图标（不是双击标题栏空白区域），即可请求关闭窗口。微软 [标题栏自定义文档](https://learn.microsoft.com/windows/apps/develop/title-bar) 明确说明系统图标的双击操作用于关闭窗口。单击通常打开系统菜单；双击标题栏空白处通常是最大化或还原，两者不要混淆。部分现代应用隐藏或自定义了系统图标，不能保证支持。

## 3. 关闭标签页和文档

### 3.1 Ctrl + W 与 Ctrl + F4

许多支持多标签或多文档的应用提供单独关闭当前内容的命令。这时不必关闭整个软件。

- Ctrl + W 常用于关闭当前标签页或文档；其含义由应用决定。
- Ctrl + F4 常用于关闭当前文档或标签页；同样需要应用支持。
- 如果关闭的是最后一个标签页，某些应用会同时关闭外层窗口。

微软将 Ctrl + F4 列为部分多文档应用中的关闭文档快捷键，而不是适用于所有软件的系统级退出指令。

### 3.2 常见软件对照表

| 软件 | 关闭标签页或文档 | 关闭当前窗口 | 误关闭后的处理 |
| --- | --- | --- | --- |
| Google Chrome | Ctrl + W / Ctrl + F4 | Ctrl + Shift + W / Alt + F4 | Ctrl + Shift + T |
| Microsoft Edge | Ctrl + W / Ctrl + F4 | Ctrl + Shift + W / Alt + F4 | Ctrl + Shift + T |
| Mozilla Firefox | Ctrl + W / Ctrl + F4（固定标签页等存在例外） | Ctrl + Shift + W / Alt + F4 | Ctrl + Shift + T |
| Windows 11 文件资源管理器（支持标签页的版本） | Ctrl + W（最后一个标签页关闭时同时关闭窗口） | Alt + F4 | 按当前版本支持的方式重新打开目录 |
| Windows 10 文件资源管理器 | 无原生标签页；Ctrl + W 关闭当前窗口 | Alt + F4 | Win + E 后重新定位目录 |
| Microsoft Word 桌面版 | Ctrl + F4 | Alt + F4 | 从最近文档或恢复功能查找 |
| VS Code（Windows） | Ctrl + F4（Close Editor） | Alt + F4 | Ctrl + Shift + T |
| Windows Terminal | Ctrl + Shift + W（先关闭窗格，最后一个窗格关闭时关闭标签页） | Alt + F4 | 不保证恢复终端会话 |

VS Code 可以通过 `Ctrl + K`、`Ctrl + S` 打开快捷键设置（两个组合键依次按下），搜索 Close Editor 或 Close Window，核对当前绑定。自定义键位和扩展可能覆盖默认设置。关闭编辑器不等于删除磁盘中的文件。

对于浏览器，如果只想关闭一个网页，优先使用 Ctrl + W；想关闭当前窗口中的所有网页，则使用 Ctrl + Shift + W。浏览器的重新打开标签页功能不保证恢复网页中的所有未提交表单、临时状态或隐私浏览记录。

### 3.3 Windows Terminal 与传统多文档窗口的特殊快捷键

微软 [Windows Terminal 窗格说明](https://learn.microsoft.com/zh-cn/windows/terminal/panes) 明确指出 Ctrl + Shift + W 默认关闭当前窗格；关闭最后一个窗格时会关闭标签页，关闭最后一个标签页时会关闭窗口。Alt + F4 才是默认关闭整个终端窗口的操作。关闭正在运行任务的终端可能导致任务终止，先检查是否有重要命令在运行。

微软 Win32 [About Keyboard Accelerators](https://learn.microsoft.com/en-us/windows/win32/menurc/about-keyboard-accelerators) 还列出 Alt + 连字符（-）：打开传统多文档界面（MDI）的文档子窗口系统菜单。若菜单提供关闭，可用方向键或相应访问键执行。这不同于 Alt + Space 打开主窗口菜单，在现代标签页软件中不保证适用。

## 4. 快速关闭多个窗口

### 4.1 Alt + Tab 后使用 Alt + F4

这是兼容性较好的办法。

1. 按住 Alt，通过 Tab 选中目标窗口。
2. 松开 Alt，使该窗口成为活动窗口。
3. 按 Alt + F4 正常关闭。
4. 对其他目标重复操作。

还可使用微软官方列出的以下快捷键定位窗口，再使用 Alt + F4 正常关闭：

| 定位方式 | 作用 |
| --- | --- |
| Alt + Shift + Tab | 反向切换窗口 |
| Alt + Esc | 按窗口打开顺序切换 |
| Win + T | 在任务栏应用之间移动焦点，选中后可按 Enter 激活 |
| Win + 数字（1–9） | 按任务栏位置打开或切换至应用；未运行时会启动应用 |
| Win + Ctrl + 数字（1–9） | 切换到对应任务栏应用最近活动的窗口 |
| Ctrl + 点击任务栏分组图标 | 在该组窗口中循环切换 |

这些操作本身不关闭窗口。激活窗口后确认对象，再按 Alt + F4。不建议不看屏幕就连续按 Alt + F4，否则可能关闭原本需要保留的窗口，或打开关机对话框。

### 4.2 在 Alt + Tab 切换界面直接关闭窗口

在部分 Windows 10/11 版本的标准任务切换器中，可以不先进入目标窗口就请求关闭它：

1. 按住 Alt，再按 Tab 呼出窗口切换界面。
2. 保持 Alt 按下，通过 Tab 或方向键选中目标。
3. 按 Delete，尝试关闭所选窗口。

也可以使用 `Ctrl + Alt + Tab` 让切换界面保持显示，然后用方向键选中目标并按 Delete，适合逐个处理多个窗口。

这是社区记录的窗口管理技巧，并非微软官方快捷键总表中保证适用于所有版本的操作。如果 Delete 无效，或者关闭确认框改变了当前焦点，改用上一节的方法。系统将 Edge 标签页也显示在 Alt + Tab 中时，需要特别留意选中的究竟是窗口还是标签页。

### 4.3 Win + Tab：在任务视图中关闭窗口

按 `Win + Tab` 打开任务视图。将鼠标移动到目标窗口的缩略图上，单击其关闭按钮即可。微软官方[Windows 多任务指南](https://support.microsoft.com/en-us/windows/experience/how-to-multitask-in-windows) 也明确记录了这一操作。关闭其他窗口时重复此操作。

在支持中键关闭的任务视图版本中，也可以直接中键点击窗口预览，无需精准点击右上角的关闭按钮。

这是快捷键与鼠标结合的方法，而不是直接关闭窗口的组合键。它适合窗口数量较多、需要先看清各窗口内容的情况。

### 4.4 从任务栏关闭同一软件的多个窗口

如果一个软件打开了多个窗口，可以右键单击其任务栏图标；当菜单提供“关闭所有窗口”时，选择该选项即可尝试正常关闭这一组窗口。也可以在任务栏缩略图上逐个点击关闭按钮。

#### 官方任务栏窗口菜单：Shift + 鼠标右键

微软 Windows 快捷键总表还列出 Shift + 右键单击任务栏应用图标，用于打开应用窗口菜单；对分组任务栏按钮执行相同操作，可打开窗口组菜单。按住 Shift 并右键单击运行中的应用图标，再选择菜单中的关闭或关闭所有窗口（仅当该项出现时）。也可以使用菜单的访问键；以实际菜单为准。这与常规右键弹出的跳转列表有所不同。

Windows 没有一个适用于任意应用、同时保证正常保存所有数据的通用“关闭全部应用”快捷键。

## 5. 关闭虚拟桌面与最小化窗口

以下操作容易和关闭应用混淆：

| 快捷键 | 实际效果 |
| --- | --- |
| `Win + D` | 显示桌面，再按一次通常恢复之前的窗口显示状态 |
| `Win + M` | 最小化所有可最小化的窗口 |
| `Win + Shift + M` | 恢复通过该方式最小化的窗口 |
| `Win + Down` | 根据窗口当前状态还原或最小化活动窗口 |
| `Win + Home` | 最小化或还原活动窗口以外的窗口 |
| `Win + Ctrl + F4` | 关闭当前虚拟桌面，而不是结束其上运行的应用 |
| `Win + L` | 锁定电脑，不关闭正在运行的软件 |

例如，只想迅速清空屏幕以查看桌面，使用 Win + D 即可，不需要关闭任何文档。关闭虚拟桌面时，仍打开的窗口通常会被移至其他桌面。

### 5.1 系统辅助工具的专用关闭键

- Win + Esc：关闭 Windows 放大镜（Magnifier）；若存在锁定的放大镜屏幕，当前版本可能先解除锁定。
- Win + Ctrl + Enter：启动或停止讲述人（Narrator），在讲述人已运行时可用于退出。

这两个是微软明确记录的特定系统工具操作，不是普通窗口的通用关闭键。

### 5.2 远程桌面中的系统菜单

在 Windows 远程桌面（RDP）中，快捷键可能被本地系统接收。微软 [Remote Desktop Services Shortcut Keys](https://learn.microsoft.com/en-us/windows/win32/termserv/terminal-services-shortcut-keys) 列出 Alt + Delete 对应远程窗口的系统菜单；可打开菜单后选择关闭。是否需要该替代键取决于远程桌面客户端的键盘重定向设置；嵌套远程会话不保证支持。该操作针对远端应用窗口，不等于注销远程用户或关闭远程电脑。

## 6. 程序无响应时如何强制关闭

### 6.1 Ctrl + Shift + Esc：打开任务管理器

当正常关闭失效、应用长时间无响应时：

1. 按 Ctrl + Shift + Esc 打开任务管理器。
2. 在“进程”页面找到目标应用，确认名称及对应窗口。
3. 选中后点击“结束任务”，或使用右键菜单中的同名操作。

如果任务管理器不能直接呼出，可以尝试 Ctrl + Alt + Delete，进入安全选项界面，再选择任务管理器。

强制结束任务可能让应用来不及保存数据、完成写盘或释放资源。不要将其作为日常关闭方式，更不要随意结束不认识的系统进程。

### 6.2 Windows 11：任务栏直接结束任务

支持此功能的 Windows 11 版本可以在任务栏右键菜单中增加“结束任务”。

打开设置，进入“系统”→“高级”（一些版本称为“开发者选项”或“开发人员选项”），找到任务栏相关的“结束任务”开关并启用。也可以在设置中搜索“结束任务”。

启用后，右键单击正在运行的应用的任务栏图标，选择“结束任务”。它与菜单中的普通“关闭窗口”不同，应只在软件无响应等必要情况下使用。

这是系统版本相关的功能，并非 Windows 10 的通用内置操作。

### 6.3 命令行补充：taskkill

如果正在使用 CMD 或 PowerShell，也可以通过 Windows 自带的 tasklist、taskkill 管理进程。以下命令不是快捷键，但适合已经确认目标进程的排障场景。

先查看进程：

```powershell
tasklist
```

假设已经确认目标应用的 PID 为 12345（示例数字，需要换成实际值），可以尝试：

```powershell
taskkill /PID 12345
```

普通请求无效时，再考虑：

```powershell
taskkill /F /PID 12345
```

常用参数：

| 参数 | 作用 |
| --- | --- |
| `/PID` | 按进程 ID 指定目标 |
| `/IM` | 按可执行文件名匹配目标，可能影响多个同名进程 |
| `/F` | 强制结束目标 |
| `/T` | 同时结束指定进程启动的子进程 |

不带 /F 的 taskkill 也不应被视为保证保存数据的应用内退出操作。执行前核对 PID 和进程名称，不要对未知进程或通配匹配随意使用 /F、/T；受保护的进程还可能需要相应权限。

## 7. 关闭窗口不等于退出软件

有些软件关闭主窗口后会继续提供后台服务，例如同步、下载、代理或托盘通知等。判断软件是否真正退出时，可以检查任务栏通知区域及任务管理器。

如果希望正常彻底退出应用，优先使用软件自身的“退出”或“Exit”菜单；对于 Chrome，官方还提供先按 Alt + F 打开菜单、再按 X 的退出操作（具体依菜单及语言环境而定）。这和关闭单个浏览器窗口是不同层次的操作。

日常使用时，推荐按以下顺序选择：

1. 使用鼠标时：中键点击任务栏窗口缩略图或浏览器标签页。
2. 关闭临时弹窗：先尝试 Esc。
3. 关闭当前网页或文档：Ctrl + W 或应用支持的 Ctrl + F4。
4. 关闭整个活动窗口：Alt + F4，或 Alt + Space → C。
5. 快速处理多个窗口：任务栏缩略图、Alt + Tab 或任务视图。
6. 只是暂时隐藏窗口：Win + D 或 Win + M。
7. 应用无响应：任务管理器或 Windows 11 的任务栏结束任务功能。

记住最常用的几个组合键，比背下所有快捷键更实用。**我个人推荐使用熟练使用三个快捷键，可以应对几乎所有窗口：**


## 优先使用

1. 鼠标中间，对应缩略图
2. Ctrl + W，对应应用里面的各个分页窗口
3. Alt + Space → C，对应整个应用窗口

## 参考资料

以下资料以官方快捷键说明为主，社区资料用于补充任务切换器和任务栏操作。资料核对日期：2026 年 12 月 25 日；本文未逐一实机验证所有 Windows 版本与应用组合。

- [Microsoft Support：Windows 中的键盘快捷方式](https://support.microsoft.com/zh-cn/accessibility/windows/keyboard-shortcuts-in-windows)
- [Microsoft Learn：About Menus（系统菜单与访问键）](https://learn.microsoft.com/en-us/windows/win32/menurc/about-menus)
- [Microsoft Learn：About Keyboard Accelerators（系统内置快捷键）](https://learn.microsoft.com/en-us/windows/win32/menurc/about-keyboard-accelerators)
- [Microsoft Learn：WM_SYSCOMMAND（窗口系统命令）](https://learn.microsoft.com/en-us/windows/win32/menurc/wm-syscommand)
- [Microsoft Learn：GetSystemMenu（系统菜单允许自定义）](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getsystemmenu)
- [Microsoft Learn：Title bar customization（双击系统图标关闭窗口）](https://learn.microsoft.com/windows/apps/develop/title-bar)
- [Microsoft Support：How to Multitask in Windows](https://support.microsoft.com/en-us/windows/experience/how-to-multitask-in-windows)
- [Microsoft Learn：Windows 终端窗格](https://learn.microsoft.com/zh-cn/windows/terminal/panes)
- [Microsoft Learn：Windows Terminal Actions](https://learn.microsoft.com/en-us/windows/terminal/customize-settings/actions)
- [Microsoft Learn：Remote Desktop Services Shortcut Keys](https://learn.microsoft.com/en-us/windows/win32/termserv/terminal-services-shortcut-keys)
- [Microsoft Support：Keyboard shortcuts for Magnifier](https://support.microsoft.com/en-us/accessibility/windows/magnifier/keyboard-shortcuts-for-magnifier)
- [Microsoft Support：Make Windows easier to see](https://support.microsoft.com/en-au/accessibility/windows/make-windows-easier-to-see)
- [Microsoft Support：Windows 键盘提示和技巧](https://support.microsoft.com/zh-cn/windows/hardware/input-devices/windows-keyboard-tips-and-tricks)
- [Google Chrome Help：Chrome 键盘快捷键](https://support.google.com/chrome/answer/157179?hl=en)
- [Microsoft Support：Microsoft Edge 中的键盘快捷方式](https://support.microsoft.com/zh-cn/edge/keyboard-shortcuts-in-microsoft-edge)
- [Mozilla Support：Firefox 键盘快捷键](https://support.mozilla.org/en-US/kb/keyboard-shortcuts-perform-firefox-tasks-quickly)
- [Microsoft Support：Word 键盘快捷方式](https://support.microsoft.com/en-us/accessibility/word/keyboard-shortcuts-in-word)
- [VS Code：默认键盘快捷键参考](https://code.visualstudio.com/docs/reference/default-keybindings)
- [Microsoft Learn：taskkill](https://learn.microsoft.com/zh-cn/windows-server/administration/windows-commands/taskkill)
- [ElevenForum：Close Window in Windows 11](https://www.elevenforum.com/t/close-window-in-windows-11.39530/)
- [Super User：Close window while in Alt+Tab](https://superuser.com/questions/602334/close-window-while-in-alt-tab)
- [Pureinfotech：How to enable Taskbar End Task option on Windows 11](https://pureinfotech.com/enable-taskbar-end-task-close-apps-windows-11/)

- [Microsoft Press Store：Using Windows 10（任务视图及中键关闭窗口预览）](https://www.microsoftpressstore.com/articles/article.aspx?p=2952384&seqNum=5)
- [HTMD Blog：Windows 11 Mouse Middle Button Magic With App Icons In Taskbar](https://www.anoopcnair.com/windows-11-mouse-middle-button-magic-taskbar/)
- [Microsoft Q&A：任务栏图标及缩略图的中键行为讨论](https://learn.microsoft.com/en-gb/answers/questions/4154650/how-do-i-make-middle-click-on-an-application-displ)
- [Mozilla Support：Firefox 鼠标快捷操作](https://support.mozilla.org/en-US/kb/mouse-shortcuts-perform-common-tasks)
- [知乎：关闭窗口快捷键相关文章](https://zhuanlan.zhihu.com/p/353564447)（依据用户提供的原文补充 Esc、微信窗口和 Alt + Space → C 的使用经验。）
- [知乎：Windows10用鼠标中键关闭窗口](https://zhuanlan.zhihu.com/p/540062786)（原文链接由用户提供，页面未能直接读取；中键的具体操作已通过上述其他资料交叉核对。）
