---
layout: single
title: "Obsidian Sync Engine 同步报错 Invalid URL：更新 WebDAV 模块解决"
slug: "obsidian-sync-engine-webdav-invalid-url"
excerpt: "记录 Obsidian Sync Engine 手动同步时出现 Invalid URL 的故障、URL 与网络连通性的排查方法，以及通过更新 WebDAV 模块恢复同步的实际经验。"
categories: 技术 Obsidian
tags: [Obsidian, Sync Engine, WebDAV, Windows, PowerShell, 故障排查]
hidden: false
---

## 1. 问题现象

2026 年 12 月 1 日，在 Windows 上使用 Obsidian 的 Sync Engine 插件通过 WebDAV 同步笔记时，手动触发同步后立即失败。服务器 IP 地址已经确认无误，但同步日志仍然提示 `Invalid URL`。

当时使用的 Obsidian 版本为 1.15.0。日志关键内容如下（省略本地用户目录及非必要调用栈）：

```text
Trigger: manual
Started at: 2026-12-01 12:54:39
Ended at: 2026-12-01 12:54:39
Duration: 6 ms
Outcome: failed

INFO  - Sync triggered by manual started.
ERROR - Sync ended with error: Invalid URL

TypeError: Invalid URL
    at new URL (node:internal/url:895:25)
    at new ClientRequest (node:electron/js2c/browser_init:2:136920)
    at Object.request (node:electron/js2c/browser_init:2:63221)
```

## 2. 实际解决方法：更新 WebDAV 模块

本次故障最终通过更新 **Sync Engine 的 WebDAV 模块**解决，而不是修改服务器 IP 地址。

操作思路如下：

1. 打开 Obsidian 的设置，进入 Sync Engine 插件配置。
2. 找到当前使用的 WebDAV 同步模块，在插件提供的模块管理或更新入口检查更新。
3. 更新 WebDAV 模块；如更新界面要求重新加载插件，则按提示操作。
4. 确认原有的服务器地址、远程目录和身份验证配置仍然正确。
5. 再次手动触发同步，查看 Logs，确认同步恢复正常。

本次实际验证结果：更新 WebDAV 模块后，同步恢复正常。

不同版本的 Sync Engine 可能具有不同的模块管理界面，具体入口以实际安装版本为准。更新前建议备份本地笔记及插件配置，避免在排查过程中误删同步目录或覆盖笔记。

这里没有记录更新前后的具体 WebDAV 模块版本，因此不能确定是哪个版本引入或修复了该问题，也不能仅凭更新成功就断言具体的代码缺陷。可以确认的是，更新 WebDAV 模块是本次故障的有效解决办法。

## 3. 为什么 IP 地址正确仍然会报 Invalid URL？

IP 地址正确并不代表完整的 URL 正确。WebDAV 基于 HTTP 或 HTTPS，客户端需要构造包含协议、主机、端口（如有）和路径的请求地址。

从调用栈中的 `new URL` 和 `new ClientRequest` 可以看出，这次错误发生在请求地址解析或构造阶段。同步仅耗时 6 ms，也与请求尚未进入正常网络连接阶段的判断相符。

可能的原因包括地址配置不符合要求、路径拼接或编码错误，以及同步模块自身的兼容性问题。本次更新后恢复同步，但未进一步定位到具体实现。

例如，假设 WebDAV 服务运行在 IP 为 `192.0.2.10`、端口为 `8080` 的服务器上：

| 地址示例 | 说明 |
| --- | --- |
| `192.0.2.10` | 缺少 HTTP/HTTPS 协议 |
| `192.0.2.10:8080` | 不是完整的 HTTP/HTTPS URL |
| `http://192.0.2.10:8080` | URL 格式正确 |
| `http://192.0.2.10:8080/dav/` | URL 格式正确，路径仍需与服务端匹配 |
| `https://192.0.2.10:8080/dav/` | URL 格式正确，但服务端必须支持 HTTPS |

上述 IP 为文档示例地址，实际使用时应替换为自己的服务器地址。使用 Tailscale 等虚拟组网工具时，同样需要提供完整的 HTTP/HTTPS URL。对于涉及账号密码的连接，优先使用受信任的 HTTPS 服务。

## 4. 如果更新后仍无法同步

如果遇到同样的报错，可以先检查 Server URL 是否包含正确的协议、英文冒号、端口及 WebDAV 路径，再检查 WebDAV 模块与 Sync Engine 是否有可用更新。

还可以使用 Windows PowerShell 分层测试 URL、TCP 端口和 WebDAV 服务：

```powershell
# 替换为实际 WebDAV 服务地址
$url = "http://192.0.2.10:8080/dav/"

# 检查 URL 格式及协议
[Uri]::IsWellFormedUriString($url, [UriKind]::Absolute)
$uri = [Uri]$url
$uri | Format-List Scheme, Host, Port, AbsolutePath

# 检查 TCP 连接
Test-NetConnection -ComputerName $uri.Host -Port $uri.Port

# 测试 WebDAV 目录查询（不携带密码）
curl.exe -i -X PROPFIND -H "Depth: 0" --connect-timeout 10 --max-time 20 "$url"
```

常见结果及排查方向：

| 错误或响应 | 排查方向 |
| --- | --- |
| `Invalid URL` | URL 格式、请求构造、插件或模块版本 |
| `ERR_CONNECTION_REFUSED` | 服务是否启动、端口是否监听 |
| `ERR_CONNECTION_TIMED_OUT` | 网络、路由、防火墙及连通性 |
| HTTP 401 | 服务可响应，但需要认证或认证失败 |
| HTTP 403 | 访问权限或服务端策略 |
| HTTP 404 | 请求路径或目标资源不存在 |
| HTTP 405 | 请求方法不被目标资源支持 |
| HTTP 207 Multi-Status | WebDAV 请求获得多状态响应，仍应检查响应内容中的各项状态 |

PowerShell 的 URL 检查并不能保证 Sync Engine 内部最终构造的 URL 正确；TCP 连接成功也不等于同步功能正常。这些测试用于缩小排查范围，而不是替代插件自身的同步日志。

## 5. 总结

本次故障的关键经验是：当 Obsidian Sync Engine 使用 WebDAV 同步时出现 `TypeError: Invalid URL`，即使已经确认 IP 地址正确，也应该优先检查完整 URL 和 WebDAV 模块版本。

**本次已验证的解决方法是更新 Sync Engine 的 WebDAV 模块，然后重新触发同步。** 不必仅凭该报错就修改防火墙、路由器或虚拟组网配置。

参考项目：[Sync Engine GitHub 仓库](https://github.com/hesprs/sync-engine)。
