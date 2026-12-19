# IMe

**面向 DeepSeek Harness 的本地记忆与执行插件。** 它让 DSH 任务可以记住做过的事、复用验证过的做法，并在授权和预算范围内执行桌面操作。

![Version](https://img.shields.io/badge/version-0.2.0-blue)
![Node.js](https://img.shields.io/badge/Node.js-%3E%3D24.9.0-339933?logo=nodedotjs&logoColor=white)
![DSH](https://img.shields.io/badge/DSH-0.2.1--rc.5-blue)
![Status](https://img.shields.io/badge/status-experimental-orange)
![License](https://img.shields.io/badge/license-Unlicense-blue)

适合已经在用 DeepSeek Harness、希望任务可追溯、可恢复、可审计的人。它不是独立聊天软件，也不能替代 DSH 本身。当前是开发预览，从源码安装；真实桌面效果需要在你的环境里再验收。

DeepSeek Harness（简称 DSH）是 DeepSeek 的开源 Agent 运行环境，可以跑桌面端，也可以用命令启动本地网页。IMe 是装进这个环境里的插件。还没安装时，先到 [DeepSeek Harness 官网](https://www.deepseek.com/harness) 或 [下载页](https://www.deepseek.com/download/) 安装。本仓库验证过的版本是 **0.2.1-rc.5**，其他版本需要你自己再确认。

数据默认保存在本机 `~/.dsh/ime-v1`。云端模型推理仍会把必要上下文发给你配置的模型服务。

[快速开始](#快速开始) · [它能做什么](#它能做什么) · [安装到 DSH](#安装到-dsh) · [配置](#配置) · [文档](#文档) · [支持与交流](#支持与交流)

## 它能做什么

| 你想解决的问题 | IMe 提供的能力 |
| --- | --- |
| 下次任务还记得上次的结论和限制 | 本地持久记忆，可按应用隔离、审核和检索 |
| 成功步骤不要每次重来 | 从成功轨迹提炼技能，验证后才能复用 |
| 长任务中断后接着做 | 任务状态、检查点和重启恢复 |
| 桌面操作不能失控 | 应用白名单、动作目录、一次性审批和结果断言 |
| 模型调用费用说不清 | 用量记录、预算预留和账单对账 |

不需要先理解内部架构。先跑演示，确认控制台能打开，再装进 DSH。

## 快速开始

### 环境要求

- Node.js **≥ 24.9.0**，以及 npm。先运行 `node -v`，版本不够时不要继续。
- 安装到宿主时需要 DeepSeek Harness **0.2.1-rc.5**；其他版本尚未验证。
- 只跑演示不需要 DSH，也不需要模型凭据。
- 如需控制真实桌面，需要已安装并授权的 Computer Use Provider，以及对应的动作映射。

### 获取源码并构建

```sh
git clone https://github.com/yan-istart/IMe.git
cd IMe
npm ci
npm run build
```

### 先跑演示

```sh
npm run demo
```

成功时终端会打印一段 JSON，里面有任务状态。这只验证模拟任务能跑完，还不会打开界面。

再启动模拟桌面的管理控制台：

```sh
npm run demo:dashboard
```

这个进程要保持运行。终端会打印类似下面的一行，把其中的路径记下来：

```text
Demo dashboard ready. Authentication link saved at /tmp/.../dashboard.url
```

另开一个终端，把上面的绝对路径传进去：

```sh
npm run dashboard -- /absolute/path/to/dashboard.url
```

浏览器应打开本机控制台。演示使用临时数据和模拟环境，不调用付费模型。回到第一个终端按 `Ctrl+C` 结束。能打开控制台，就说明本机构建成功。

### 安装到 DSH

构建完成后，把插件加到目标 Profile：

```sh
dsh plugin --profile desktop add /absolute/path/to/IMe
```

macOS 桌面版也可以用：

```sh
"/Applications/DeepSeek Harness.app/Contents/Resources/runtime/cli/bin/dsh" plugin --profile desktop add /absolute/path/to/IMe
```

安装后重启 DeepSeek Harness。移动源码目录后需要重新建立插件链接。项目当前以源码分发，npm 包为 `private`。

### 安装后去哪里看

- **侧边栏 → IMe 状态**：查看任务、记忆、技能、审批和预算。
- **设置 → IMe 设置**：配置应用白名单、任务预算、预算时区和模型报价。
- **对话回复末尾**：查看该轮费用与 Token 用量。
- 本地控制台：`npm run dashboard`，默认读取 `~/.dsh/ime-v1/dashboard.url`。控制台只监听 `127.0.0.1`。

桌面执行默认关闭。`allowApps` 为空时不会操作真实应用；启用前需要授权应用并配置动作映射。详见[配置](#配置)。

## 功能特性

| 能力 | 说明 |
| --- | --- |
| 持久记忆 | FTS5 与本地向量混合检索，支持应用隔离、有效期、候选审核和事实冲突处理。 |
| 技能学习 | 从成功轨迹提炼候选，支持有限参数、独立验证、版本发布、A/B 对比、退化回滚和依赖校验。 |
| 任务编排 | 持久化任务状态机、依赖 DAG、就绪队列和子任务，支持暂停、取消、检查点与重启恢复。 |
| 受控执行 | 复用已安装的桌面 Provider，通过应用白名单、动作目录、一次性审批和结果断言控制执行。 |
| 视觉处理 | 支持 PNG、宿主附件与灰度帧，提供 ROI、脱敏、变化检测、关键帧限频及按需模型检查。 |
| 上下文管理 | 按 L1–L4 分层组织任务状态、近期轨迹、记忆和技能，按配额召回并配合宿主原生压缩。 |
| 费用与预算 | 记录用量和报价快照，提供任务、会话、日、账户四级预算预留、结算与未知账单对账。 |
| 模型路由与复盘 | 按能力、隐私、预算和质量反馈选择受管请求的模型，提供有次数与费用上限的复盘。 |
| 管理与审计 | 提供 DSH 原生界面和本地控制台，支持 SQLite 账本、JSONL 审计、诊断导出及验收对账。 |
| 可选扩展 | 支持加密同步、同步资料待审和 OTLP 遥测导出，均需显式配置。 |

## 技术架构

```mermaid
flowchart TB
    User["用户任务 / 授权与预算"]

    subgraph Host["交互与宿主层"]
        direction LR
        Agent["DSH Agent Loop<br/>工具、模型服务、原生压缩"]
        UI["DSH 原生界面<br/>本地管理控制台"]
        Agent ~~~ UI
    end

    subgraph Runtime["IMe 插件运行时"]
        direction TB
        Control["任务与执行控制<br/>依赖 DAG、权限审批、预算预留、检查点"]
        subgraph Capabilities["核心能力"]
            direction LR
            Knowledge["记忆与技能<br/>混合检索、验证、发布、回滚"]
            Context["L1–L4 上下文<br/>状态、轨迹、记忆、技能"]
            Vision["视觉管线<br/>采样、ROI、脱敏、状态识别"]
            Router["受管模型调用<br/>能力路由、反馈、受限复盘"]
            Knowledge ~~~ Context ~~~ Vision ~~~ Router
        end
        Control --> Capabilities
    end

    subgraph Adapters["执行与模型适配"]
        direction LR
        Desktop["现有 Computer Use Provider<br/>单一激活槽位、动作互斥"]
        Models["宿主模型服务<br/>已配置的 HTTP 端点"]
        Desktop ~~~ Models
    end

    subgraph Storage["本地数据与可选扩展"]
        direction TB
        DB[("SQLite WAL<br/>任务、记忆、技能、费用、检查点")]
        Files["JSONL 审计 / 技能导出<br/>可选脱敏帧"]
        Extensions["显式启用<br/>加密同步 / OTLP 导出"]
        DB --> Files
        DB -.-> Extensions
    end

    User --> Host
    Host <--> Runtime
    Runtime -->|受控调用| Adapters
    Runtime -->|持久化与审计| Storage
```

典型流程是「观察 → 检索记忆与技能 → 预算及权限检查 → 执行 → 断言与检查点 → 经验沉淀」。技能候选经过验证和发布后才能复用；同步导入的知识重新进入待审区。

IMe 不注册第二个桌面 Provider。多个已安装驱动可配置映射，执行时使用宿主当前激活的槽位；桌面动作保持互斥。模型工具不能修改授权、提高预算、批准敏感动作或发布技能。

## 配置

在目标 Profile 的用户 patch 中合并以下配置，保留已有内容：

```yaml
- id: ime-core
  config:
    dataDir: ~/.dsh/ime-v1
    allowApps: []
    taskDefaultLimit: '1000000'
    budgetTimezone: Asia/Shanghai
    dashboard:
      enabled: true
      port: 0
```

`allowApps` 默认为空；启用桌面执行前，需要授权应用并配置 `desktopAdapter` 或 `desktopAdapters`。仅填写应用名称不足以建立桌面动作映射。

金额采用**币种百万分之一的整数字符串**：`'1000000'` 表示记录币种的 1 个单位，不同币种分别核算。账本金额依据 Provider 用量和配置报价计算，账户实扣需要单独对账。设置页保存的配置会写入数据目录下的 `settings.json`，并优先于同名插件配置。

受管模型执行、模型视觉与复盘、同步和遥测需另行启用。IMe 的审计与费用数据默认保存在本机；云端模型推理仍会向相应服务发送必要上下文。插件 bundle 默认关闭宿主的产品改进 Session Log 上传，用户已有 patch 可能覆盖该默认值。

完整字段、桌面动作映射、模型报价、同步与遥测示例见 [配置与操作说明](docs/configuration.md) 和 [配置 Schema](docs/config.schema.json)。

## 开发与验证

```sh
npm ci
npm run check
```

`check` 依次执行源码、测试与示例的类型检查、自动化测试和构建。其他常用命令：

| 命令 | 用途 |
| --- | --- |
| `npm run typecheck` | 执行 TypeScript 类型检查。 |
| `npm test` | 运行自动化测试。 |
| `npm run build` | 构建到 `dist/`。 |
| `npm run test:host` | 在临时 DSH Profile 中验证插件加载、工具、Agent Loop、模型入口与卸载。 |
| `npm run benchmark` | 运行模拟动作、模型请求、重启恢复及技能复用基准。 |
| `npm run acceptance -- status` | 查看运行实例的验收状态；其他子命令见配置文档。 |

宿主验证优先使用 `DSH_BIN` 指定的 CLI，否则尝试 macOS 桌面版内置 CLI 和 PATH 中的 `dsh`：

```sh
DSH_BIN=/absolute/path/to/dsh npm run test:host
```

宿主验证使用隔离的测试 Provider，不操作生产桌面、不调用付费模型，也不修改日常 Profile。基准与宿主检查会更新 `docs/` 下的对应报告。

### 项目结构

```text
IMe/
├── src/
│   ├── core/             # 任务、费用、记忆、技能、视觉与持久化
│   ├── adapters/         # DSH、桌面、模型与网络适配
│   ├── web/              # 本地控制台及界面桥接
│   └── index.ts          # 插件入口
├── tests/                # 自动化测试
├── examples/             # 模拟任务与控制台示例
├── scripts/              # 宿主验证、基准与验收工具
├── docs/                 # 配置、设计对照、兼容性及验证报告
├── client.js             # DSH 客户端界面
├── locale/               # 界面语言资源
└── cordis.patch.yml      # 插件 bundle 配置
```

## 文档

| 文档 | 内容 |
| --- | --- |
| [设计说明书](IMe_插件开发设计说明书_v1.0.md) | 目标、需求与设计方案。 |
| [设计逐项对照](docs/design-coverage.md) | F-01 至 F-11 的实现入口、验证结果与边界。 |
| [配置与操作](docs/configuration.md) | 安装后的配置、桌面映射和扩展操作。 |
| [学习与经验累积](docs/learning.md) | 记忆采集、技能候选、验证、发布与复用。 |
| [模型入口与预算](docs/model-gateway.md) | 模型接入、费用结算与预算保护范围。 |
| [宿主兼容性](docs/compatibility.md) | 已验证的 DSH 版本与可选服务能力。 |
| [验收报告](docs/acceptance.md) | 测试证据、基准与生产验收条件。 |
| [开发说明](docs/development.md) | 实现细节与开发记录。 |
| [插件整合](docs/plugin-integration.md) | 与宿主及其他插件的协作方式。 |
| [依赖与许可证](docs/dependencies.md) / [SBOM](docs/sbom.cdx.json) | 第三方来源、依赖版本与许可信息。 |

## 当前验证范围

已记录的验证包括 137 项自动化测试、14 项真实 DSH 宿主检查，以及 1000 个模拟动作、100 个模拟请求、20 次重启和 20 类模拟工作流的基准。具体条件和报告见 [设计逐项对照](docs/design-coverage.md) 与 [验收报告](docs/acceptance.md)。

- **桌面兼容性**：自动化验证使用隔离 Provider 和模拟环境，不能据此推断任意真实应用均可用；生产执行需要核实目标驱动、权限与动作映射。
- **预算保护**：当前报告 `hardLimit=false`。受管 HTTP 请求具有预算门禁，但不承诺所有 Provider 的内部重试、隐藏计费或其他插件调用都不可绕过。
- **模型与检索**：普通会话的模型选择由宿主掌握；默认本地向量使用字符与词 n-gram 哈希特征。可选的外部模型或向量能力需独立配置。
- **效果验收**：模拟基准不等于生产降本。60–120 分钟真实桌面长任务、账户实扣及实际成本变化仍需在目标环境验收。

## 卸载与数据管理

```sh
dsh plugin --profile desktop remove dsh-ime
```

卸载后重启宿主。用户数据默认保留在 `~/.dsh/ime-v1`；备份前先禁用插件、等待数据库关闭，再复制整个数据目录，包括可能存在的 WAL/SHM 文件。

异常退出后，只有在确认关联进程已停止时才可人工清理遗留锁。不确定动作需要核对，重启不会自动重放。恢复细节见 [配置与操作说明](docs/configuration.md#备份与恢复)。

## 参与贡献

欢迎通过 [Issues](https://github.com/yan-istart/IMe/issues) 报告问题或讨论功能，通过 [Pull Requests](https://github.com/yan-istart/IMe/pulls) 提交改进。

1. Fork 仓库并创建修改分支。
2. 实现修改；行为变化请补充相应测试，并同步相关文档。
3. 运行 `npm run check`；涉及宿主适配时，再运行 `npm run test:host`。
4. 提交 PR，说明问题、修改后的行为和验证结果。

问题报告请提供 Node.js 与 DSH 版本、复现步骤和脱敏诊断。不要提交 API Key、`dashboard.url`、本地数据库、截图中的私人信息或未脱敏审计记录。

## 支持与交流

如果这个项目帮到了你，欢迎自愿请我喝杯咖啡。打赏完全自愿，不影响功能使用和问题反馈。

<table>
  <tr>
    <th align="center">微信</th>
    <th align="center">支付宝</th>
  </tr>
  <tr>
    <td align="center"><img src="./docs/sponsor/wechat.png" alt="微信" width="180" /></td>
    <td align="center"><img src="./docs/sponsor/alipay.png" alt="支付宝" width="180" /></td>
  </tr>
</table>

- QQ：410561938
- 邮箱：410561938@qq.com
- 使用问题请优先提交 [Issues](https://github.com/yan-istart/IMe/issues)
- 更多说明见 [SUPPORT.md](./SUPPORT.md)

## 许可证

本项目以 [Unlicense](LICENSE) 发布到公有领域。你可以复制、修改、发布、使用和再分发，包括商业用途，无需保留版权声明。第三方依赖仍遵循各自的许可证，见 [依赖与来源记录](docs/dependencies.md)。
