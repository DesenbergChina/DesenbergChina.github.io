---
layout: single
title: "FlClash 报错 proxy [FlyBit] not found：配置应用失败与规则引用排查"
slug: "flclash-proxy-flybit-not-found"
excerpt: "记录 FlClash 应用代理配置时出现 proxy [FlyBit] not found 的原因分析，解释规则目标与代理组的关系，以及如何检查和修复失效的策略引用。"
categories: 技术 网络
tags: [FlClash, Mihomo, Clash Meta, 代理配置, YAML, 故障排查]
hidden: false
---

## 1. 问题现象

使用 FlClash 加载代理配置时，界面出现红色错误提示：

```text
config apply failed, falling back to the built-in default - every connection is refused:
the profile made: rules[0] [DOMAIN,api.github.com,FlyBit] error: proxy [FlyBit] not found

the profile made: rules[0] [DOMAIN,api.github.com,FlyBit] error: proxy [FlyBit] not found
```

这条提示包含两个需要区分的信息：

1. **配置应用失败**：FlClash 没有成功应用当前配置，并提示回退到内置默认配置。
2. **具体失败原因**：配置中的第一条规则引用了名为 `FlyBit` 的代理，但当前配置中找不到这个名称。

因此，排查时不应该一开始就把问题归结为 GitHub 无法访问、DNS 异常或节点连接超时。首先需要解决配置校验错误，确认原配置能够正常应用，再判断是否还存在网络连通性问题。

## 2. 错误信息逐项解释

### 2.1 `rules[0]`：第一条分流规则

`rules` 是 Mihomo 的分流规则列表。规则按顺序排列，`rules[0]` 表示当前配置中索引为 0 的第一条规则。

规则通常采用下面的结构：

```yaml
rules:
  - DOMAIN,example.com,Proxy
```

它由规则类型、匹配条件和目标策略组成。

### 2.2 `[DOMAIN,api.github.com,FlyBit]`：规则本身没有复杂语法

这条规则可以拆成三部分：

| 字段 | 当前值 | 含义 |
| --- | --- | --- |
| 规则类型 | `DOMAIN` | 按完整域名匹配 |
| 匹配域名 | `api.github.com` | 匹配该域名 |
| 目标策略 | `FlyBit` | 将匹配的流量交给名为 FlyBit 的代理或策略组 |

这里的 `FlyBit` 是规则要使用的出口名称，不是域名，也不是 FlClash 自动识别的特殊关键字。

### 2.3 `proxy [FlyBit] not found`：真正的错误原因

Mihomo 在应用配置时，需要解析规则所引用的代理名称。

规则写了：

```yaml
- DOMAIN,api.github.com,FlyBit
```

但当前生效配置中不存在可供该规则使用的 `FlyBit`，因此无法完成配置应用。

需要注意：**FlyBit 不一定是一个机场节点，也可能是用户自定义的代理策略组。** 节点和策略组都可以成为规则的目标，但名称必须与实际配置一致。

## 3. 为什么会出现代理名称不存在？

通常需要从以下几个方向检查。

### 3.1 策略组改名或被删除

例如，原来配置中存在：

```yaml
proxy-groups:
  - name: FlyBit
    type: select
    proxies:
      - 节点A
      - 节点B
      - DIRECT
```

后来更新配置时，策略组被改名为 `Proxy`，但规则仍然引用 `FlyBit`。

此时就会出现规则与策略组名称不一致的问题。

### 3.2 订阅更新后，原来的节点或策略组不再存在

如果规则引用的是订阅中提供的节点名称，订阅更新后节点可能被删除或重命名。

如果规则引用的是自定义策略组，则需要确认策略组定义仍然存在，并且组内引用的节点也有效。

### 3.3 只迁移了规则，没有迁移对应的策略组

例如，从其他 Clash 客户端迁移配置时，只复制了自定义分流规则，却没有复制创建 `FlyBit` 的策略组定义。

这种情况下，规则本身看起来没有问题，但缺少它依赖的配置对象。

### 3.4 覆写或扩展配置没有正确生效

如果使用了本地覆写、扩展配置或脚本动态生成规则和策略组，还需要检查最终生效的配置。

原始订阅文件与客户端最终加载的配置不一定完全相同。只检查订阅原文，可能找不到真正导致错误的规则或缺失的策略组。

## 4. 如何定位问题？

建议按照以下顺序检查，不要先删除规则或重置整个配置。

### 第一步：搜索 FlyBit

在当前使用的配置文件及相关覆写配置中搜索：

```text
FlyBit
```

重点查看：

- `rules`：是否存在引用 `FlyBit` 的规则。
- `proxy-groups`：是否存在 `name: FlyBit`。
- `proxies`：是否存在名为 `FlyBit` 的代理节点。
- 本地覆写或扩展脚本：是否负责创建、修改或删除这个名称。

如果规则存在，但节点和策略组都不存在，就能解释当前报错。

### 第二步：检查策略组定义

一个典型的选择型策略组如下：

```yaml
proxy-groups:
  - name: FlyBit
    type: select
    proxies:
      - 节点A
      - 节点B
      - DIRECT
```

其中：

- `name` 是策略组名称，必须与规则中的目标名称一致。
- `type: select` 表示由用户手动选择出口。
- `proxies` 列出该策略组可以选择的节点或其他策略组。
- `DIRECT` 表示直连选项。

示例中的 `节点A`、`节点B` 只是占位名称，实际使用时必须替换为当前配置中真实存在的节点。

### 第三步：检查规则引用是否一致

例如，实际存在的策略组名称是 `Proxy`，那么规则应该写成：

```yaml
rules:
  - DOMAIN,api.github.com,Proxy
```

而不是继续引用已经不存在的 `FlyBit`。

这里需要注意：不能只因为某个名称看起来相似，就随意替换。应该先确认目标策略组的实际用途和出口范围。

## 5. 三种修复方式

根据原本的分流设计，可以选择不同的修复方式。

### 方案 A：将规则改为现有策略组名称

**适用情况：** 原来的 `FlyBit` 已经改名，当前配置中存在功能相同的策略组。

例如，当前已有：

```yaml
proxy-groups:
  - name: Proxy
    type: select
    proxies:
      - 节点A
      - 节点B
      - DIRECT
```

那么可以将规则修改为：

```yaml
rules:
  - DOMAIN,api.github.com,Proxy
```

这是最简单的修复方式，也通常最适合处理策略组改名造成的问题。

### 方案 B：重新创建 FlyBit 策略组

**适用情况：** 原本就需要让 GitHub API 使用一个独立的代理策略。

可以在 `proxy-groups` 中重新定义：

```yaml
proxy-groups:
  - name: FlyBit
    type: select
    proxies:
      - 节点A
      - 节点B
      - DIRECT
```

这样原有规则就可以继续保留：

```yaml
rules:
  - DOMAIN,api.github.com,FlyBit
```

这种方式适合需要独立选择 GitHub API 出口的场景，但必须确保组内节点名称有效。

### 方案 C：删除不再需要的规则或使用直连

**适用情况：** 已经不需要对 `api.github.com` 单独分流。

如果希望它使用其他规则决定出口，可以删除这条过时的自定义规则。

如果明确希望该域名直连，也可以写成：

```yaml
rules:
  - DOMAIN,api.github.com,DIRECT
```

但这会改变原来的网络分流行为。不要为了消除报错，就把所有代理规则都改成 `DIRECT`。

## 6. 修复后如何验证？

修改完成后，建议按照以下顺序验证：

1. 保存配置，并在 FlClash 中重新应用当前配置。
2. 确认不再出现 `proxy [FlyBit] not found`。
3. 确认 FlClash 已成功加载原来的配置，而不是继续回退到内置默认配置。
4. 检查代理策略组是否正常显示，组内节点是否可以选择。
5. 访问 `https://api.github.com`，观察实际连接是否正常。
6. 如果配置已经成功应用，但仍然连接失败，再继续检查节点状态、代理组选择、DNS 和网络连通性。

这里有一个重要区别：

| 现象 | 优先排查方向 |
| --- | --- |
| `proxy [FlyBit] not found` | 规则目标名称不存在 |
| 配置应用失败并回退默认配置 | 配置校验或加载过程 |
| 配置加载成功，但节点连接超时 | 节点、网络和上游连接 |
| 域名解析失败 | DNS 配置及解析链路 |
| 代理组存在，但无法选择节点 | 策略组成员及节点定义 |

**配置校验错误和代理连接错误是两个不同阶段的问题。** 应先保证配置能够成功加载，再继续分析网络层问题。

## 7. 本次排查结论与尚未确认的部分

从本次 FlClash 截图，可以明确确认：

- 失败规则是 `rules[0]`。
- 规则匹配的域名是 `api.github.com`。
- 规则指定的目标名称是 `FlyBit`。
- 当前生效配置无法找到名为 `FlyBit` 的代理，因此配置应用失败。
- FlClash 提示回退到内置默认配置。

但由于本次没有提供完整的 YAML 配置，**还不能确定 FlyBit 究竟是因为订阅更新、策略组改名、配置迁移，还是本地覆写脚本没有正确生效而消失。** 也不能据此认定已经完成修复。

下一步应检查完整配置中的 `proxies`、`proxy-groups` 和 `rules`，同时检查相关覆写配置，确认到底是哪一处引用失效。

## 8. 参考资料

- [Mihomo 官方文档：Routing Rules](https://wiki.metacubex.one/en/config/rules/)
- [Mihomo 官方文档：Proxy Groups](https://wiki.metacubex.one/en/config/proxy-groups/)
- [Mihomo 官方文档：Quick Configuration](https://wiki.metacubex.one/en/example/conf/)
