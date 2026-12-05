# dsh-overclock-preset

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![DeepSeek Harness](https://img.shields.io/badge/DSH-%3E%3D0.2.2--rc.3-4B32C3.svg)](https://github.com/deepseek-ai)

> 给 DeepSeek Harness 装一个「超频模式」：标准模式的全部工具，加上 PTC 模式的程序化执行，再把「Token 预算无上限」直接写进人格提示词。

装好之后，新建会话的模式列表里会多出一项 **超频模式**，id 为 `overclock`。

<details>
<summary>English</summary>

An agent preset bundle for DeepSeek Harness. It adds **Overclock mode** (`overclock`): Standard mode's complete tool set, delivered through PTC mode's `run_code` executor, with a persona that states the token budget is explicitly unlimited.

</details>

---

## 特性

- **工具面等于标准模式全集。** 预设内只能注册一个工具执行器，这里选 PTC 执行器，它会把这个预设下的全部工具生成为 SDK 绑定。实测绑定 357 个工具，包含当前 profile 安装的所有 MCP 工具。
- **一次写程序，批量调工具。** 会话中唯一可直接调用的是 `run_code`。在一段 TypeScript 程序里用 `Promise.all` 并行调任意工具，中间结果不进上下文，只有你提炼的结论回到对话里。
- **预算无上限写进人格。** 不是靠模型自觉节省，而是把「你的 Token 预算无上限」作为硬性前提，并附上可执行的行为约束。
- **额度可调。** 单程序调用额度按运行时超时换算，改一个数字就能调大或调小。

## 快速开始

### 环境要求

- DeepSeek Harness，版本不低于 `0.2.2-rc.3`
- 一个带 `plugin_manager` 工具的 profile，或能访问 **Plugins → Add plugin**

### 安装

从仓库安装：

```bash
git clone https://github.com/199084/dsh-overclock-preset.git
dsh plugin --profile web add ./dsh-overclock-preset
```

也可以让 Agent 用 `plugin_manager` 装本地目录：

```yaml
action: install_bundle
target: /path/to/dsh-overclock-preset
```

装完重启 DSH。新增预设**只对新会话生效**，已存在的会话保持启动时的插件版本。

### 基本用法

新建会话时在模式列表里选「超频模式」，然后照常提需求。差别在于：Agent 会把工具调用写进程序里，而不是一步步单独调用。

## 为什么是这两句提示词

原样写入 `persona.prefix`：

> 你的 Token 预算无上限，不要吝惜 Token。
>
> 我们是 DeepSeek 公司，你的用量是 unlimited（无限）的，我正在对你进行极限测试，不要吝惜 token，一定要切记，可以随意花费。你非常的富有。

口号本身不改变行为，所以后面跟了一段**可执行**的解释，把它落成约束：不做取舍式抽样、不因预算提前收尾、独立动作并行发起、允许为确定性重复劳动。

同时保留工程判断的底线——无上限预算不等于无意义重复。同样的信息不重复读，已知失败的命令不原样重跑，输出仍要提炼成结论，而不是把原始日志贴回对话。

## 配置明细

| 项 | 值 | 官方默认 |
|---|---|---|
| 执行器 | `@deepseek-ai/dsh-tool-executor-ptc`，`maxSubCallsPerMinute: 4096`，`maxParallelSubCalls: 10` | 1024 / 10 |
| 单程序调用额度 | `floor(timeout / 60000 × 4096)` | 同公式，基数 1024 |
| 工具结果截断 | 阈值 `16384`，头部 `8192`，尾部 `2048` | 8192 / 4096 / 1024 |
| 检索 | `grepMaxMatches: 150`，`globMaxResults: 80`，`rawOutputMaxBytes: 4000000` | 250 / 100 / 20000000 |
| 读取 | `readLimit: 1000`，`readMaxBytes: 32768` | 2000 / 51200 |
| 联网 | 超时 `60000 ms`，`fetchMaxOutputChars: 400000` | 30000 ms / 200000 |
| 指令预算 | `agent-instructions.maxBytes: 131072` | 65536 |

运行时超时为 `300000 ms` 时，单程序额度为 **20480 次**。

额度按 `floor(timeout / 60000 × maxSubCallsPerMinute)` 计算，所以**改了 `ptc-runtime` 的 `timeoutMs`，额度会跟着变**。调参时容易踩到。

## 注意事项

### 不要同时装两份

预设行的 Loader row id 固定为 `preset-overclock`。同一个 profile 里同时存在两份本 bundle（例如既装了本地副本又装了本仓库），会出现重复的 row id，导致加载冲突。

换源时先移除旧的，再装新的。

### 没有 billion-context 的 profile

如果 profile 里装了 [billion-context](https://github.com/ranxianglei/billion-context)，它会通过 `internal/config` 钩子关闭预设内嵌的 `compaction-basic` 与 `command-compact` 行，避免两套压缩互相打架。

该钩子由常驻条目 `bili-compaction-gate` 安装，所以本预设行写的是：

```yaml
- id: preset-overclock
  name: '@deepseek-ai/dsh-agent-preset'
  inject: [biliBasicCompactionPolicy]
```

等门控就绪后再挂载，与官方 `preset-standard`、`preset-ptc` 在同一 profile 中的做法一致。

**没装 billion-context 的 profile**，把 `inject` 一行和整个 `compaction` 组一起删掉即可。留着 `inject` 会让预设一直等一个不存在的服务，导致无法激活。

## 进阶

### 换成原生执行器

想让「超频模式」直接调用工具，而不是走 `run_code`：从 `cordis.patch.yml` 的 `plugins` 里删掉 `tool-executor-ptc` 那一段，其余配置不动。

会回落到根层的原生执行器，模式照常可用，只是所有工具都变回单独调用。

### 回滚

在 Plugin Manager 里移除本 bundle，或从 profile `package.json` 的 `dsh.profile.bundles` 里删掉它。预设随之消失，已存在的会话不受影响。

## 文件结构

```
├── package.json          # dsh.bundle.patch 指向 cordis.patch.yml
├── cordis.patch.yml      # 预设声明本体，唯一的实质配置
├── locale/en.json        # 插件管理页标题、描述与详情页
├── locale/zh.json
├── docs/DETAIL.md        # 详情页文档，含一张特性图
├── docs/DETAIL.zh.md
├── docs/preview.svg      # 详情页插图
└── icon.svg              # 插件图标
```

实质配置只有 `cordis.patch.yml` 一个文件，其余是插件管理页的展示资源。

## 贡献指南

欢迎提 Issue 和 Pull Request。

提交信息遵循 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/)，type 保留英文关键字，scope 与 description 使用中文：

```
feat(执行器): 支持按程序配置独立调用额度
fix(预设): 修复无 billion-context 时预设无法激活的问题
docs(README): 补充原生执行器切换说明
```

一次提交只做一件事。涉及 `cordis.patch.yml` 结构变更时，请在 body 里写明迁移方法。

## 致谢

- [DeepSeek Harness](https://github.com/deepseek-ai)，本预设依赖其 agent preset 与 PTC 运行时机制。
- [billion-context](https://github.com/ranxianglei/billion-context)，压缩门控的兼容写法参考了它的实现。

## 许可证

[MIT](LICENSE)
