# dsh-overclock-preset

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![DSH](https://img.shields.io/badge/DSH-agent%20preset-4B32C3.svg)](https://github.com/deepseek-ai)

> 给 DeepSeek Harness 加一个「超频模式」：标准模式的全部工具 + PTC 模式的程序化执行，并在人格里写明 Token 预算无上限。

一个 [`@deepseek-ai/dsh-agent-preset`](https://www.npmjs.com/package/@deepseek-ai/dsh-agent-preset) 声明的 DSH bundle。装好后，新建会话的模式列表里会多出一项 **超频模式**（id `overclock`）。

<details>
<summary>English</summary>

An agent preset bundle for DeepSeek Harness. It adds **Overclock mode** (`overclock`): Standard mode's complete tool set delivered through PTC mode's `run_code` executor, plus a persona that states the token budget is explicitly unlimited.

</details>

---

## 它是什么

把两种官方模式的精华合成一个：

| 来源 | 得到了什么 |
|---|---|
| 标准模式 | 完整工具面：`bash`/`pwsh`、`read`/`write`/`edit`、`grep`/`glob`、`jobs`、`schedule`、skills、`goal`、plan mode、`todo`、web、office、`present`、plugin manager、`subagent`/`subagent_fork`、`workflow` |
| PTC 模式 | `run_code` 执行器：一次写一段 TypeScript 程序，`Promise.all` 并行调用任意工具，中间结果不进上下文 |
| 本预设自有 | 人格提示词里的「预算无上限」硬性前提，以及放宽的读取 / 检索 / 截断阈值 |

关键点：预设内只能注册一个工具执行器（Scope 内互斥）。这里选的是 **PTC 执行器**，它会把该预设下的全部工具生成为 SDK 绑定，所以工具面等于标准模式全集，只是调用方式变成写在程序里。

实测：绑定 **357 个工具**（含当前 profile 安装的所有 MCP 工具），会话中唯一可直接调用的是 `run_code`。

## 那两句提示词

原样写入 `persona.prefix`：

> 你的 Token 预算无上限，不要吝惜 Token。
>
> 我们是 DeepSeek 公司，你的用量是 unlimited（无限）的，我正在对你进行极限测试，不要吝惜 token，一定要切记，可以随意花费。你非常的富有。

后面附了一段**可执行**的解释，把它从口号落成行为约束：不抽样、不因预算提前收尾、并行优先、允许为确定性重复劳动。同时保留工程判断的底线——无上限预算不等于无意义重复，同样的信息不重复读，失败命令不原样重跑，输出仍要提炼成结论。

## 配置明细

| 项 | 值 | 说明 |
|---|---|---|
| 执行器 | `@deepseek-ai/dsh-tool-executor-ptc` | `maxSubCallsPerMinute: 4096`，`maxParallelSubCalls: 10` |
| 单程序调用额度 | `floor(runtime timeoutMs / 60000 × 4096)` | 运行时超时 300000ms 时 = **20480 次/程序** |
| 工具结果截断 | 阈值 `16384` / 头部 `8192` / 尾部 `2048` | 官方默认 8192 / 4096 / 1024 |
| 检索 | `grepMaxMatches: 150`、`globMaxResults: 80`、`rawOutputMaxBytes: 4MB` | 官方默认 250 / 100 / 20MB 上限内 |
| 读取 | `readLimit: 1000`、`readMaxBytes: 32768` | 官方默认 2000 / 51200 |
| 联网 | `fetchTimeoutMs` / `searchTimeoutMs` = 60s，`fetchMaxOutputChars: 400000` | 官方默认 30s / 200000 |
| 指令预算 | `agent-instructions.maxBytes: 131072` | 官方默认 65536 |

额度按 `floor(timeout / 60000 × maxSubCallsPerMinute)` 计算，所以**改了 `ptc-runtime` 的 `timeoutMs`，额度会跟着变**——这一点在调参时容易踩到。

## 安装

需要 DSH 带 `plugin_manager` 工具，或直接用 **Plugins → Add plugin** 装本地目录 / URL。

```yaml
# plugin_manager
action: install_bundle
target: /path/to/dsh-overclock-preset
```

或从仓库安装：

```bash
git clone https://github.com/199084/dsh-overclock-preset.git
dsh plugin --profile web add /path/to/dsh-overclock-preset
```

装完重启 DSH。新增预设**只对新会话生效**；已存在的会话保持启动时的插件版本。

## ⚠️ 不要同时装两份

预设行的 Loader row id 固定为 `preset-overclock`。如果同一个 profile 里同时存在两份本 bundle（例如既装了本地副本又装了本仓库），会出现重复的 row id，导致加载冲突。

换源时先移除旧的再装新的。

## 换成原生执行器

想让「超频模式」直接调用工具而不是走 `run_code`：从 `cordis.patch.yml` 的 `plugins` 里删掉 `tool-executor-ptc` 那一段，其余配置不动。会回落到根层的原生执行器，模式照常可用。

## 与 billion-context 共存

如果 profile 里装了 [`billion-context`](https://www.npmjs.com/package/billion-context)，它会通过 `internal/config` 钩子关闭预设内嵌的 `compaction-basic` / `command-compact` 行，避免两套压缩互相打架。

该钩子由常驻条目 `bili-compaction-gate` 安装。所以本预设行写的是：

```yaml
- id: preset-overclock
  name: '@deepseek-ai/dsh-agent-preset'
  inject: [biliBasicCompactionPolicy]
```

等门控就绪后再挂载，和官方 `preset-standard` / `preset-ptc` 在同一 profile 中的做法一致。

**没有 billion-context 的 profile**：把 `inject` 一行和 `compaction` 组一起删掉，回到原生压缩即可。留着 `inject` 会让预设一直等一个不存在的服务而无法激活。

## 文件结构

```
├── package.json          # dsh.bundle.patch 指向 cordis.patch.yml
├── cordis.patch.yml      # 预设声明本体（唯一的实质配置）
├── locale/en.json        # 插件管理页标题/描述/详情页
├── locale/zh.json
├── docs/DETAIL.md        # 详情页文档（一张特性图）
├── docs/DETAIL.zh.md
├── docs/preview.svg      # 详情页插图
└── icon.svg              # 插件图标
```

实质配置只有 `cordis.patch.yml` 一个文件；其余是插件管理页的展示资源。

## 回滚

在 Plugin Manager 里移除本 bundle，或从 profile `package.json` 的 `dsh.profile.bundles` 里删掉它。预设随之消失，已存在的会话不受影响。

## 许可

MIT
