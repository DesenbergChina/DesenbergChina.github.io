---
layout: single
title: "Minecraft Fabric Mod 版本升级指南：Gradle 依赖同步与 VS Code 报错排查"
slug: "minecraft-fabric-mod-upgrade-gradle-vscode"
excerpt: "整理 Minecraft 新版本发布后 Fabric Mod 的标准升级流程，包括依赖版本选择、Gradle 构建、Java 项目重新导入、旧 API 报错排查和游戏测试。"
categories: 技术 Java Gradle
tags: [Minecraft, Fabric, Fabric API, Fabric Loom, Gradle, VS Code, Java, Mod, Datagen]
hidden: false
---

## 1. 前言

每次 Minecraft 发布新版本，Fabric Mod 通常都需要更新依赖并适配游戏 API。实际开发中，有时 Gradle 已经使用新版依赖，VS Code 却仍然显示旧版方法签名，甚至将正确的新版代码标记为错误。

这类问题不能仅靠删除缓存解决。应当区分三个层次：

- **Gradle 构建层**：实际使用的依赖、JDK 和编译结果是否正确。
- **VS Code 编辑器层**：Java 项目模型、classpath 和源码索引是否与 Gradle 一致。
- **游戏运行层**：Mod 是否能在目标 Minecraft 版本中正常加载和运行。

本文将版本升级和故障排查整理为可重复使用的标准流程，适用于 Windows 下使用 VS Code 和 Gradle Wrapper 开发的 Fabric Mod。

此前的实际故障记录：[VS Code 中 Fabric 依赖已升级但源码仍是旧版]({% post_url 2026-09-20-VS-Code中Fabric依赖已升级但源码仍是旧版 %})。

## 2. 查询目标版本的兼容依赖

首先访问 [Fabric Develop](https://fabricmc.net/develop/)，选择目标 Minecraft 版本，并参考 [Fabric 开发文档](https://docs.fabricmc.net/) 和 [Fabric 官方博客](https://fabricmc.net/blog/) 中对应版本的迁移说明。

| 项目 | 需要检查的内容 |
| --- | --- |
| Minecraft | 目标游戏版本 |
| Fabric Loader | 支持目标版本的加载器 |
| Fabric API | 与目标游戏版本兼容的 API |
| Fabric Loom | 支持目标 Minecraft 和构建方式的插件 |
| Gradle Wrapper | 与 Loom 及构建 JVM 兼容的 Gradle 版本 |
| Java JDK | 游戏、构建工具及编译目标的 Java 要求 |
| Mappings | 仅在目标版本及构建方式需要时配置 |
| 第三方 Mod 依赖 | 是否提供兼容版本 |

不要无条件将所有组件升级到最新版本。应当选择彼此兼容的版本组合。跨越重大版本时还要阅读迁移指南，例如 Minecraft 26.1 起取消代码混淆，旧版 Yarn mappings 和 Loom 配置不能机械照搬。

建议在独立 Git 分支中升级，保留升级前可正常构建的版本作为对照。

## 3. 更新项目配置

常见的配置文件如下，具体位置以仓库为准：

| 文件 | 检查内容 |
| --- | --- |
| `gradle.properties` | Minecraft、Loader、Fabric API、Loom 等版本 |
| `build.gradle` 或 `build.gradle.kts` | 插件、依赖、Java toolchain、源码集、数据生成任务 |
| `settings.gradle` 或 `settings.gradle.kts` | 插件仓库与项目结构 |
| `gradle/libs.versions.toml` | 若使用版本目录，检查其中的依赖版本 |
| `gradle/wrapper/gradle-wrapper.properties` | Gradle 发行版地址及版本 |
| `src/main/resources/fabric.mod.json` | Minecraft、Loader、Java 等运行时兼容范围 |
| `.vscode/settings.json` | Java 项目导入和构建配置同步 |

修改后保存文件。若新版官方模板改变了插件 ID、依赖声明或 mappings 配置，应按迁移指南适配，而不只是替换版本数字。

## 4. 验证 Gradle Wrapper 与 JDK

在 VS Code 中打开包含 Gradle Wrapper 的项目根目录，使用 PowerShell 执行：

```powershell
.\gradlew.bat --version
```

确认 Gradle 版本及 JVM 信息满足项目要求。注意 Java 语言服务器自身运行的 JDK、Gradle Daemon 使用的 JDK，以及项目 Java toolchain 不一定是同一个版本；应分别满足对应工具的要求。

如果 Wrapper 下载失败，例如访问 Gradle 发行版重定向后的 GitHub 下载地址超时，先检查网络和代理。此时 IDE 也可能无法正常导入 Gradle 项目，清理 Java 索引并不能修复网络问题。

必须以仓库配置的正式 Wrapper 和 Loom 组合为验收依据，不应将临时降级 Loom 或改用其他 Gradle 版本的成功结果视为正式配置已经验证。

## 5. 同步依赖并执行真实构建

一般不需要额外的依赖下载命令，正常构建本身就会触发所需依赖的解析和下载：

```powershell
.\gradlew.bat clean build
```

如果出现编译错误，根据目标版本的 API 修改源码，再次构建。若需要查看实际解析到的依赖：

```powershell
.\gradlew.bat dependencies
.\gradlew.bat dependencies --configuration compileClasspath
```

对于采用独立客户端源码集的项目，可以进一步检查：

```powershell
.\gradlew.bat dependencyInsight --dependency fabric-data-generation-api-v1 --configuration clientCompileClasspath
```

如果目标依赖位于主源码集，则将配置改为 `compileClasspath`；多模块项目还需选择正确的子项目。Fabric API 是聚合依赖，其内部模块可能使用独立的版本号，不应直接将内部模块版本与 Fabric API 总版本比较。

只有怀疑 Gradle 缓存中的依赖元数据过旧、SNAPSHOT 未更新或仓库中的依赖发生变化时，再执行：

```powershell
.\gradlew.bat clean build --refresh-dependencies
```

构建失败需要更多信息时：

```powershell
.\gradlew.bat build --stacktrace
```

| 操作 | 作用 |
| --- | --- |
| `clean` | 清理项目构建输出，不删除 Gradle 依赖缓存或 IDE 索引 |
| `build` | 执行项目配置的编译、检查及打包任务 |
| `--refresh-dependencies` | 重新检查远程依赖，不会自动修改版本配置或无条件重新下载所有文件 |
| `--stacktrace` | 输出异常堆栈，辅助定位失败原因 |
| `--stop` | 停止对应 Gradle 版本的 Daemon，适用于需要重新启动构建进程的情况 |

## 6. 让 VS Code 使用新版依赖

### 6.1 配置自动同步

确保安装并启用 Red Hat 的 [Language Support for Java](https://marketplace.visualstudio.com/items?itemName=redhat.java)，可搭配 [Extension Pack for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack) 使用。

在项目的 `.vscode/settings.json` 中合并以下设置，不要覆盖已有项目配置：

```json
{
    "java.configuration.updateBuildConfiguration": "automatic",
    "java.import.gradle.enabled": true,
    "java.import.gradle.wrapper.enabled": true,
    "java.import.gradle.offline.enabled": false
}
```

其中最重要的是自动更新构建配置。具体设置以安装的 Java 扩展版本为准。自动同步并非保证，修改 `gradle.properties`、切换 Git 分支或升级 Loom 后仍应确认 Java 项目已成功导入。

### 6.2 手动重新加载或导入 Java 项目

按 `Ctrl + Shift + P` 打开命令面板，优先尝试：

```text
Java: Reload Projects
```

等待项目导入完成后，检查原先报错的 Java 文件。

如果命令不可用，或者重新加载后仍然关联旧版 JAR，可执行：

```text
Java: Import Java Projects into Workspace
```

这个命令是此前实际排查 Fabric 26.3 依赖问题时验证过的解决方法。必要时还可尝试 `Developer: Reload Window`。

注意：`Gradle: Refresh Gradle Projects View` 主要用于刷新 Gradle 项目视图，不能单凭该操作认定 Java 语言服务器的 classpath 已经更新。

可以打开 VS Code 的输出面板，查看 Java 和 Gradle 相关日志，确认没有项目导入失败或 JDK 版本不兼容的提示。

### 6.3 最后才清理 Java 语言服务器缓存

如果正式 Gradle 构建已经成功，Java 项目也重新导入，但 VS Code 仍然显示旧 API 签名，再执行：

```text
Java: Clean Java Language Server Workspace
```

按提示重启并等待索引重建。这个操作不会修改 Mod 源码，也不等于删除 Gradle 依赖缓存。

不建议一开始删除整个 `%USERPROFILE%\.gradle\caches`，否则可能引发大量重新下载。

## 7. 更新 Minecraft 源码并适配新版 API

Fabric Loom 通常提供以下任务，用于生成供开发者阅读的 Minecraft 源码：

```powershell
.\gradlew.bat genSources
```

如果当前项目没有该任务，可通过 `.\gradlew.bat tasks --all` 检查可用任务，参考对应 Loom 版本的说明。注意，`genSources` 不是依赖升级命令，也不能代替 Java 项目重新导入。

在 VS Code 中使用以下功能核对新版接口：

| 快捷键 | 作用 |
| --- | --- |
| F12 | 转到定义 |
| Ctrl + 鼠标左键 | 查看定义 |
| Ctrl + Space | 触发代码补全 |
| Ctrl + Shift + Space | 查看参数提示 |
| Ctrl + Shift + M | 查看问题列表 |

例如，升级后若 `FabricRecipeProvider` 要求实现三参数方法：

```java
createRecipeProvider(
    HolderLookup.Provider registries,
    BootstrapContext<Recipe<?>> recipes,
    BootstrapContext<Advancement> advancements
)
```

而 VS Code 仍显示旧的两参数方法，应先核对真实编译 classpath 和 IDE 所关联的 JAR，不要为了消除编辑器红线而将已经适配新版 API 的源码改回旧签名。具体方法签名始终以目标版本依赖和编译结果为准。

## 8. 如何判断问题属于哪一层

| 现象 | 优先处理方向 |
| --- | --- |
| Wrapper 无法启动 | 网络、代理、Gradle 版本、JDK |
| Gradle 依赖解析失败 | 版本兼容性、Maven 仓库、网络 |
| Gradle 编译失败 | 实际依赖版本、源码与新版 API |
| Gradle 构建成功但 VS Code 大量报红 | Java 项目导入、classpath、JDK |
| Gradle 使用新版但 IDE 显示旧方法 | Java 项目模型、源码附件、索引 |
| 构建成功但游戏启动失败 | Loader、Mixin、运行时依赖 |
| 游戏启动成功但功能异常 | 注册、配方、事件、资源及业务逻辑 |

排查原则是：先解决构建问题，再解决 IDE 问题；如果构建成功但编辑器仍报错，则优先检查 IDE 的项目模型，而不是反复修改正确的源码。

## 9. 游戏运行与最终验收

如果项目配置了数据生成任务：

```powershell
.\gradlew.bat runDatagen
```

检查生成资源是否正确，必要时在生成后再次执行构建，以确保资源被打包。

启动客户端进行功能测试：

```powershell
.\gradlew.bat runClient
```

需要支持独立服务端的 Mod，还应测试：

```powershell
.\gradlew.bat runServer
```

以上任务是否可用取决于项目配置。应结合 Mod 功能检查物品、方块、配方、事件、Mixin 和资源加载，并检查最终 `build/libs` 中的发布产物是否正确。

## 10. 每次升级的速查清单

日常升级推荐按以下顺序：

- [ ] 查询目标 Minecraft 对应的 Fabric 依赖及迁移说明。
- [ ] 修改并保存项目版本、构建及运行兼容性配置。
- [ ] 执行 Wrapper 版本检查，核对 JDK。
- [ ] 执行真实配置构建，修复新版 API 不兼容问题。
- [ ] 按需生成 Minecraft 源码。
- [ ] 在 VS Code 重新加载 Java 项目，确认导入和索引完成。
- [ ] 确认编辑器不再出现由旧依赖导致的错误，核对跳转定义。
- [ ] 按需执行数据生成、客户端和服务端测试。
- [ ] 核对最终构建产物。

常用命令：

```powershell
.\gradlew.bat --version
.\gradlew.bat clean build
.\gradlew.bat genSources
```

随后在 VS Code 执行 `Java: Reload Projects`；必要时使用 `Java: Import Java Projects into Workspace`。只有 Gradle 依赖异常时才额外使用 `--refresh-dependencies`，只有 IDE 索引异常且普通重新导入无效时才清理 Java Language Server Workspace。

**最终判断标准：正式 Gradle 构建成功、VS Code 使用与 Gradle 一致的依赖、目标 Minecraft 中的 Mod 功能通过测试。**

## 参考资料

- [Fabric Develop](https://fabricmc.net/develop/)
- [Fabric 开发文档](https://docs.fabricmc.net/)
- [Fabric 官方博客](https://fabricmc.net/blog/)
- [Gradle Wrapper 文档](https://docs.gradle.org/current/userguide/gradle_wrapper.html)
- [Gradle 依赖缓存文档](https://docs.gradle.org/current/userguide/dependency_caching.html)
- [Gradle 依赖诊断文档](https://docs.gradle.org/current/userguide/viewing_debugging_dependencies.html)
- [VS Code Java 项目管理](https://code.visualstudio.com/docs/java/java-project)
- [Red Hat Java 扩展](https://github.com/redhat-developer/vscode-java)
