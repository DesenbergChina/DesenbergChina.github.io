---
layout: single
title: "Obsidian Sync Engine 加密同步报错：模块更新后完整重启的必要性"
slug: "obsidian-sync-engine-encryption-restart-fix"
excerpt: "记录 Sync Engine 更新 WebDAV 和 Encryption 模块后出现 SubtleCrypto.importKey BufferSource 类型错误，以及完整重启 Obsidian 后恢复同步的实际经验。"
categories: 技术 Obsidian
tags: [Obsidian, Sync Engine, WebDAV, Encryption, Web Crypto API, Windows, 故障排查]
hidden: false
---

## 1. 问题背景

2026 年 12 月 1 日，我在 Windows 上使用 Obsidian 1.15.0，通过 Sync Engine 的 WebDAV 模块同步笔记库，并启用了 Encryption 加密模块。

此前遇到过 `TypeError: Invalid URL`，通过更新 WebDAV 模块解决。相关排查过程见上一篇文章：[Obsidian Sync Engine 同步报错 Invalid URL：更新 WebDAV 模块解决]({% post_url 2026-12-01-Obsidian-Sync-Engine-WebDAV-Invalid-URL解决方法 %})。

随后，Sync Engine 又提示同步期间有 12 个操作失败。即使 WebDAV 和 Encryption 模块都已经更新，部分 Markdown 笔记和 WebP 图片仍然出现相同的加密接口错误。

## 2. 错误信息

同步失败列表中反复出现以下提示：

```text
Failed to execute 'importKey' on 'SubtleCrypto':
Key data must be a BufferSource for non-JWK formats
```

这次错误与此前的 `Invalid URL` 不同。它涉及 Web Crypto API 的密钥导入接口，而不是直接指向服务器 URL 解析失败。

- `SubtleCrypto`：Web Crypto API 提供的密码学运算接口。
- `importKey()`：将密钥材料导入为可用于密码学运算的 `CryptoKey` 对象。
- `BufferSource`：可作为二进制输入的数据类型，例如 `ArrayBuffer` 或 `Uint8Array`。
- `JWK`：JSON Web Key，一种使用 JSON 表示密钥的格式。

对于非 JWK 格式的密钥导入，该接口要求输入符合 BufferSource 类型。此次报错说明实际传入的数据不符合接口要求。它并不直接表示加密密码错误，也不足以认定笔记文件损坏。

由于不同类型的文件均出现同一个错误，优先排查它们共用的加密处理流程，比逐个修改文件更合理。

## 3. 实际解决方法：完整重启 Obsidian

本次故障最终通过**完全退出 Obsidian，再重新启动程序**解决。

在 WebDAV 和 Encryption 模块均已更新的情况下，重新启动 Obsidian 后，同步恢复正常。不需要为了处理此次报错而关闭加密、修改加密密码或者重新配置服务器。

推荐采用以下更新流程：

1. 更新前备份本地 Vault（包括必要的插件配置），确保已有远程加密数据也有可用的恢复方案。
2. 暂停自动同步，避免更新期间触发同步任务。
3. 在 Sync Engine 的模块管理界面检查并更新 WebDAV、Encryption 等已安装模块；同时检查主插件是否有可用更新。
4. 等待当前同步任务结束，保存笔记，然后完整退出 Obsidian。
5. 重新打开 Obsidian，确认插件和模块正常加载。
6. 执行一次手动同步，检查 Logs 和失败操作列表。
7. 抽查笔记及附件内容，确认同步结果正常，再恢复自动同步。

其中，第 4 至第 5 步是本次故障处理的关键。如果只是关闭设置窗口、切换笔记或重新进入插件页面，并不能保证整个应用运行环境已经重新初始化。

### Windows 下如何确认 Obsidian 已经退出

正常退出程序后，可以通过任务管理器检查是否还有 Obsidian 进程，也可以在 PowerShell 中运行：

```powershell
Get-Process -Name Obsidian -ErrorAction SilentlyContinue |
    Select-Object Id, ProcessName
```

若没有输出，说明没有找到名为 Obsidian 的运行进程。若仍有进程，应先检查是否还有其他 Obsidian 窗口，正常保存并退出，不建议在同步或写入过程中强制结束进程。

## 4. 为什么更新后重启更可靠？

模块更新完成与运行中的模块完全切换到新版本，是两个不同的过程。

对于采用模块化架构的插件，更新过程中可能涉及：

- 磁盘中的模块文件已经替换，但运行时仍持有旧模块实例或函数引用；
- 加密上下文、派生密钥或其他运行时状态仍然保留；
- 不同模块之间的依赖关系尚未重新初始化。

完整退出并重新启动应用，通常能够重新建立运行时环境，减少新旧模块状态混用的可能性。

不过，以上属于对现象的合理技术解释，而不是已经定位的源码缺陷。本次没有记录更新前后的具体模块版本，也没有取得足以确定根因的完整调用栈，因此无法确认究竟是模块引用、密钥缓存还是其他初始化逻辑导致了错误。

能够确认的事实是：**模块更新后仍有同步失败，完整重启 Obsidian 后问题消失。**

## 5. 如果完整重启后仍然报错

建议按风险从低到高进行排查：

| 排查项目 | 建议操作 |
| --- | --- |
| 模块版本 | 检查 Sync Engine 主插件与已安装模块是否兼容 |
| 加密配置 | 核实原有配置，暂时不要修改密码或关闭加密 |
| 详细日志 | 使用 `Ctrl + Shift + I` 打开开发者工具，查看 Console 中的完整错误堆栈 |
| 环境兼容性 | 在独立的测试 Vault 和远程测试目录中尝试复现 |
| 插件缺陷 | 向项目维护者提交脱敏后的错误堆栈、版本信息和复现步骤 |

对于已经启用 Encryption 的笔记库，不应仅为了消除报错而清空同步记录、删除配置、修改加密密码、关闭加密或强制覆盖远程文件。这类操作可能影响已有加密数据的访问，应在理解迁移规则并准备好备份后再考虑。

## 6. 经验总结

今后更新 Obsidian Sync Engine 及其 WebDAV、Encryption 等模块时，我会将完整重启 Obsidian 纳入常规更新流程：

```text
备份并暂停自动同步
        ↓
检查并更新插件及模块
        ↓
完整退出 Obsidian
        ↓
重新启动 Obsidian
        ↓
手动同步并检查日志
        ↓
确认数据正常后恢复自动同步
```

重启不一定能够解决所有加密同步错误，但它是模块更新后值得优先尝试、且无需改变原有加密配置的排查步骤。

参考项目：[Sync Engine GitHub 仓库](https://github.com/hesprs/sync-engine)；参考接口：[MDN — SubtleCrypto.importKey()](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/importKey)。
