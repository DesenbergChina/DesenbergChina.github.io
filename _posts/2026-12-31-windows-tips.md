---
layout: single
title: "Windows小技巧"
slug: "windows-tips"
excerpt: "持续整理 Windows 日常使用中的实用操作与效率技巧。"
categories: 技术 Windows
tags: [Windows, Windows Terminal, 使用技巧, 效率工具]
hidden: false
toc: true
---

本文用于记录 Windows 日常使用中简单而实用的小技巧，后续持续更新。

## 1. 为 Windows Terminal 创建桌面快捷方式

Windows 终端通常以应用程序的形式安装，可以通过系统应用程序文件夹创建桌面快捷方式，无须查找实际安装路径。

1. 按下 `Win + R`，打开「运行」窗口。
2. 输入以下命令并回车：

   ```text
   shell:AppsFolder
   ```

3. 在应用程序列表中找到 **终端（Windows Terminal）**。
4. 右键单击该应用，选择「创建快捷方式」。
5. 系统提示无法在当前位置创建快捷方式，是否将快捷方式放在桌面上，选择「是」。

完成后，即可通过桌面快捷方式启动 Windows Terminal。这种方式通常可以保留应用原本的图标，也不需要手动指定可执行文件路径。
