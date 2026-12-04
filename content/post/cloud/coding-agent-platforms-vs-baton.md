---
title: "Coding Agent Platforms Compared: 有没有能替代 baton 的现成方案"
author: "-"
date: 2026-12-04T18:39:25+08:00
lastmod: 2026-12-04T18:39:25+08:00
url: coding-agent-platforms-vs-baton
categories:
  - AI
  - cloud
tags:
  - agent
  - k8s
  - kelos
  - temporal
  - baton
  - remix
  - AI-assisted
---

## 背景

baton 是我自己写的 agent 流水线，跑在家用服务器 SER8 上。它从 GitHub issue 开始，依次跑写 spec、审 spec、写代码、审查、修复、合并，干活的是几家的订阅 CLI：Claude Code、Codex、Cursor、Google 的 agy。除了"调用 CLI"，baton 大部分代码其实是规则：

- 选哪家来干活：按各家剩余配额和重置时间打分；
- 谁审谁：写代码的厂商不能审自己的代码，审查者不修自己提的问题（见 [Multi-Vendor Agent Review](../ai/multi-vendor-agent-review.md)）；
- 什么时候交给我：审查轮数到上限、改到了需要 owner 审的路径、恢复失败等，打上 `ready-for-human` 标签并通知；
- 安全：agent 只能在自己的 worktree 里写，一个 PreToolUse hook（guard）拦掉 push、打 tag、读密钥这类操作；
- 中断恢复：CLI 跑到一半断了怎么办。

最近两件事让我想看看外面有没有现成的东西：

1. **部署不停流水线**。baton 选了"版本目录 + 链接切换"，查下来是很成熟的做法；同时也看到了 durable execution 和"每个任务一个容器"两条更重的路。见 [Release Directories and Symlink Switch](./release-directories-symlink-switch.md) 和 [Durable Execution and Agents on Kubernetes](./durable-execution-agents-on-kubernetes.md)。
2. **中断恢复做不下去**。baton 的 ADR 0015 规定：CLI 中断后先续跑同一个会话一次；不行就丢弃未提交的改动、换一个厂商重做一次；再不行交给我。fix 这一步的"换厂商重做"做了两次都没收敛：PR #479 审了好几轮，每轮都能找到新的崩溃窗口（进程在某两步之间死掉会出错），最后关掉了；#503 的 spec 也审到了轮数上限。最后 ADR 0025 把 fix 简化成"续跑一次，不行就交给我"。

我的 HomeLab 里有 K8s，所以这次想认真看看：有没有能直接替代 baton 的方案；如果没有，有哪些开源项目值得参考，用来改造 baton。

排除掉的：kagent（CNCF Sandbox 项目）是让 agent 帮你运维 K8s 集群的，和"agent 写代码的流水线"不是一类，不比。

## 候选

### 1. Kelos

[kelos-dev/kelos](https://github.com/kelos-dev/kelos)，Apache-2.0。自我介绍是"Kubernetes 原生的、编排自主 AI 编码 agent 的框架"。我看的时候有 363 个 star，提交两千多次，版本到 v0.66.0，算是活跃的早期项目。

它是这次查到的和 baton 最像的项目（项目情况和设计取舍见下文"Kelos 细看"）：

- **支持的 agent**：Claude Code、OpenAI Codex、Google Gemini、OpenCode、Cursor，也可以用自定义镜像。
- **资源模型**：一组 CRD。`Task` 是一次 agent 运行，以 Job 的形式跑，每个任务一个 pod，工作区由内置的 `git-clone` init 容器现拉；`TaskPipeline` 是有序的多个阶段，可以分叉（matrix），前一阶段失败后面不跑；`TaskSpawner` 负责从外部来源生成任务；`Session` 是可以重连的长会话，以 StatefulSet 运行；还有 `Workspace`、`AgentConfig`、`WorkerPool`。
- **触发**：轮询 GitHub issue（按标签、状态，还可以要求评论里出现 `/kelos run`）、GitHub PR、GitHub webhook、Jira、Linear、通用 webhook（文档注明目前没有认证）、cron；也可以直接用 kubectl 或 GitHub Actions 建 Task。
- **订阅登录**：这一点很关键。它的凭据表里，Claude Code 支持 `CLAUDE_CODE_OAUTH_TOKEN`，Codex 支持 `CODEX_AUTH_JSON`（整个 `~/.codex/auth.json`），还能定时刷新 Codex 的 OAuth token；Gemini、OpenCode、Cursor 也有 OAuth 选项。也就是说，用订阅账号而不是 API key，在 K8s 上是有人做通了的。
- **结果**：Task 的状态里有 PR 链接、费用、输入输出 token；可以把状态评论和 GitHub Check Run 写回 GitHub。
- **PR**：Kelos 自己不开 PR，是 prompt 里让 agent 去开；有一个审 PR 的 TaskSpawner 示例，能把 review 评论喂给 agent。

核心 API 里没有的：跨厂商审查、按配额选厂商、中断任务的自动续跑、审查轮数上限和自动交接。

### 2. Agent Sandbox

[kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox)，Kubernetes SIG Apps 的子项目，Google 在 2025 年 11 月发起（[K8s 博客](https://kubernetes.io/blog/2026/03/20/running-agents-on-kubernetes-with-agent-sandbox)）。

它不是流水线，是运行时的积木：

- `Sandbox`：一个有稳定身份、持久存储的单 pod，可以跑在 gVisor 或 Kata 上；
- `SandboxTemplate`、`SandboxClaim`、`SandboxWarmPool`：模板、按需申请、预热池，解决启动慢的问题。

文档里有一个用例是跑 Anthropic Managed Agents 的执行端：调度器从 Anthropic 的工作队列取任务，申请一个预热好的 pod，一个会话一个 pod，默认拒绝出站、不挂载 ServiceAccount token、用 gVisor，pod 里只有这个环境的一把 key（[用例文档](https://agent-sandbox.sigs.k8s.io/docs/use-cases/anthropic-managed-agents/)）。注意这里跑的是 Anthropic 的 Managed Agents，不是 Claude Code CLI。Pulumi 写过一篇用它给每个开发者开一个跑 Claude Code 的沙箱的文章，强调裸的 `Sandbox` 没有 NetworkPolicy，出站要自己限（[Pulumi 博客](https://www.pulumi.com/blog/kubernetes-agent-sandbox)）。

### 3. 厂商的云端 agent：Codex cloud、Claude Code on the web

- Codex 的云端任务：每个任务一个容器，签出指定分支或提交，容器状态缓存最多 12 小时，方便后续追问（[Codex 云环境](https://developers.openai.com/codex/cloud/environments)）。
- Claude Code on the web：每个会话一个隔离沙箱；git 凭据和签名密钥不进沙箱，git 操作经过一个代理（[Claude Code on the web](https://www.anthropic.com/news/claude-code-on-the-web)）。

都是托管产品，只能用自家模型，不能自己部署整套。开源的部分：Codex 的 CLI 本身（[openai/codex](https://github.com/openai/codex)，Apache-2.0，Rust 写的），以及云端任务用的基础镜像的参考实现 [openai/codex-universal](https://github.com/openai/codex-universal)：一个预装多种语言运行时的 Docker 镜像，用环境变量选版本；README 说明它和线上环境不完全一样。云端调度任务的那部分没有开源。

### 4. GitHub Actions 里的 agent

- [anthropics/claude-code-action](https://code.claude.com/docs/en/github-actions)：在 issue 或 PR 评论里 `@claude`，它就分析、改代码、推提交；也可以配成给 issue 打标签就开分支、实现、开 PR。
- [openai/codex-action](https://developers.openai.com/codex/github-action)：更底层，在 CI 里跑 Codex CLI，issue 到 PR 的流程要自己写 workflow。

跑在 GitHub 的 runner 上，每次运行天然是新环境。一个 action 对应一家厂商。

### 5. OpenHands resolver

[OpenHands](https://github.com/OpenHands/OpenHands) 是开源的编码 agent。按它较早版本的文档，它的 resolver 可以由 GitHub Action 触发：给 issue 打 `fix-me` 标签，它就尝试解决并开 PR，也有托管的云版本。文档站点后来改版，原页面已经打不开，现状以仓库为准。和 baton 的区别是：干活的是 OpenHands 自己的 agent 循环，不是各家的订阅 CLI。

### 6. Temporal + OpenAI Agents SDK

这是做 agent 的框架，不是现成的流水线：agent 的循环放进 Temporal Workflow，每次调模型、每个沙箱操作是一个 Activity，进程挂了从断点续跑，2026 年 3 月正式发布（[Temporal 文档](https://docs.temporal.io/develop/python/integrations/openai-agents)）。前提是 agent 用 Agents SDK 自己写，baton 调用的是现成的 CLI，接不上。

## 对比

| | 能接各家订阅 CLI | 从 GitHub issue 触发 | 多阶段流水线 | 每任务隔离 | 跨厂商审查 / 配额选择 | 中断续跑 | 自己部署 |
|---|---|---|---|---|---|---|---|
| baton（现在） | 是（4 家） | 是 | 是 | 否（同一用户 + guard） | 是 | 部分（续跑一次） | 是，单机 |
| Kelos | 是（含 OAuth） | 是 | 是（TaskPipeline，靠人发命令推进） | 是，pod | 靠配置固定角色 | Session 持久卷 | 是，K8s |
| Agent Sandbox | 运行时，不管 | 否 | 否 | 是，pod + gVisor | 否 | 否（但有持久存储） | 是，K8s |
| Codex cloud / Claude Code web | 只自家 | 部分 | 否 | 是 | 否 | 否 | 否 |
| claude-code-action / codex-action | 一个 action 一家 | 是 | 靠 workflow 拼 | 是，runner | 否 | 否 | runner 可自托管 |
| OpenHands resolver | 否，自己的 agent | 是 | 否 | 是，容器 | 否 | 否 | 是 |
| Temporal + Agents SDK | 否，要自己写 agent | 自己写 | 自己写 | 自己接沙箱 | 自己写 | 是 | 是 |

## Kelos 细看：它为什么没有 baton 的那些规则

Kelos 支持的厂商和 baton 差不多，按理说也会遇到配额、交叉审查、交接这些问题。翻了它的仓库、自开发配置和 issue（2026-12-04）：

**项目情况**

- 2026 年 2 月建立，Apache-2.0，不属于 CNCF，没有 GOVERNANCE 或 MAINTAINERS 文件。
- 2119 次提交里 2051 次来自同一个人（gjkim42，约 97%），第二名 47 次，一共 13 个贡献者。
- 大约每一两周发一个版本，当时最新是 v0.66.0（2026-11-30）。

也就是说，它和 baton 一样，基本是一个人在写，只是做得更早、更通用，有少量外部贡献者。

**它怎么用自己开发自己**

[self-development](https://github.com/kelos-dev/kelos/blob/main/self-development/README.md) 目录里有十几个 spawner。关键是触发方式：写代码由维护者在 issue 里评论 `/kelos pick-up` 触发，审查由 PR 评论 `/kelos review` 触发，计划、压缩提交也一样靠命令。每个角色固定一家：写代码和回应 PR 用 Codex，审查、计划、分诊用 Claude Opus，几个日常巡检用 Claude Sonnet。还有一些 cron 任务模拟新用户、提改进建议，但它们只维护一个"待处理 issue 槽位"，不会自己往下推进。

所以 Kelos 的流水线是"人发命令，agent 执行一步"，每一步之间是人在推进。baton 是从 issue 一路自动跑到合并。baton 那些规则，几乎都是"中间没有人"带来的：

| 问题 | baton 的做法 | Kelos 的做法 |
|---|---|---|
| 配额 | 按各家剩余配额和重置时间打分选厂商 | 每个角色固定一家；成本预算（#355）还是提议。有一个机器人开的 issue（#1327）说 CI 的 e2e 把 Codex 配额用光了，维护者只回了一句"帮不了"就关了，那是 CI 配额的事，不代表项目拒绝做调度 |
| 交叉审查 | 规则保证写和审不是同一家 | 靠配置：审查固定 Claude，写代码固定 Codex |
| 交接 | 审查到上限、改到敏感路径等自动打 `ready-for-human` 并通知 | 每一步本来就由人触发；有 `needs-input`、`actor/human` 之类的标签和 Slack 通知 |
| 中断续跑 | 续跑同一个会话一次 | `Session` 用持久卷保存工作区，pod 换了还能接着用；失败任务自动重试还是提议（#369、#1570） |
| GitHub 速率限制 | 有退避 | 还没处理（#685，开着） |
| agent 拿不到推送权限 | guard hook 拦 | v0.65.0 起可以不把 GitHub token 给 agent 容器（`agentGitHubToken: None`），只用来 clone |

它不是没遇到这些问题，而是用"人在每一步之间"把它们消掉了。代价是要人一直在场发命令，这恰好是 baton 想去掉的。这些缺口在 Kelos 那边大多是开着的提议（任务串联 #283、agent 自己建任务 #829、预算 #355），不是明确不做，它以后可能往调度层长。

## 结论一：没有能直接替代 baton 的

能接各家订阅 CLI、从 issue 触发、跑多阶段流水线的，只有 Kelos。但 baton 最核心的那部分（配额打分、跨厂商审查和修复的分工、审查上限后交给我、owner 审查路径、guard）Kelos 都没有，这些本来就是我自己的规则，不太可能在通用框架里出现。

所以现实的选择是两种：

1. **baton 保留规则层，执行层换成 Kelos**：baton 决定"做什么、谁来做"，生成 Kelos 的 Task；Kelos 负责起 pod、拉代码、注入凭据、收结果。
2. **baton 自己在 K8s 上起 pod**：参考 Kelos 和 Agent Sandbox 的设计，baton 直接创建 Job 或 Sandbox。

第一种省事，但执行层依赖一个基本由一个人维护、接口每周都在变的项目；第二种多写代码，但只依赖 K8s 本身。这需要一个原型来比较，我开了一个探索性的 issue：wiloon/baton#538。

## 结论二：可以借鉴的地方

### 每次运行一个新的工作区，能简化中断恢复

回头看 PR #479 为什么收不住：baton 的 worktree 是长期存在、在多次运行之间共用的。CLI 中断后，worktree 里留着半截改动，有时还有进行到一半的 rebase 或 merge。"丢弃未提交的改动、换一家重做"要在同一个目录上做备份、重置、恢复分支，每一步之间进程都可能死，每个死法都要处理。

Kelos、Codex cloud、GitHub Actions 的共同做法是：每次运行一个新 pod，从远端拉一份干净的代码，跑完就扔。在这个模型下：

- "丢弃未提交的改动"不需要做，pod 删掉就没了；要留底可以在 pod 退出前把 diff 存成文件；
- "换一家重做"就是从最后一次推送的提交起一个新 pod；
- 难的只剩"续跑同一个会话"，因为会话状态在 CLI 自己的目录里。Kelos 的 `Session` 用 StatefulSet 加持久卷解决长会话，可以参考。

这个好处来自"工作区用完就扔"，不是 K8s 本身：在单机上每次运行新 clone 一个目录或起一个容器，也能得到同样的效果，K8s 是在这之上再加隔离、调度和镜像化部署。

代价是每次都要拉代码、装依赖，ENX 这种要跑前后端和 Playwright 的仓库会慢；Agent Sandbox 的预热池、Codex 缓存容器状态，都是为了解决这个问题。

### 我们手写的恢复记录，就是 durable execution 的核心

baton 的 ADR 0022 为了解决崩溃窗口，规定了三条：副作用之前先记意图，之后记结果；重放时按真实状态（工作区干不干净、HEAD 在哪）判断，所以执行两遍也安全；统计按键存，重放不会重复计数。

这正是 Temporal 这类 durable execution 引擎的核心：事件历史记录每一步，重放时跳过已完成的步骤。不过 Temporal 也有边界：Activity 默认是"至少执行一次"，Temporal 能保证结果只被记录一次，但 Activity 本身可能执行多次，甚至部分执行多次；外部系统里的副作用要靠 Activity 自己做到幂等，比如用 workflow ID 加 activity ID 做幂等键（[Temporal: idempotency](https://temporal.io/blog/idempotency-and-durable-execution)）。对 baton 来说，`git reset`、厂商 CLI 在工作区里的改动正是这种外部副作用。

所以引入 Temporal 能省掉我们自己维护的那部分记录和重放逻辑，但"副作用要幂等"这件事省不掉。而上一节"每次一个新工作区"恰好让副作用变简单了：pod 用完就扔，几乎没有需要撤销的东西。两者结合（Temporal 编排步骤，每个 Activity 起一个新 pod）是 Temporal 和 Agents SDK 沙箱集成的思路，但对 baton 来说一次引入两套新东西太重，先做 pod 化更实际。

### 凭据不进 agent 能读到的地方

- Claude Code on the web：git 凭据不进沙箱，经过代理。
- Agent Sandbox 的用例：pod 里只有一把按环境区分的 key，不挂 ServiceAccount token，默认拒绝出站。
- Kelos：OAuth token 放在 K8s Secret 里，Codex 的 token 定时刷新。

baton 现在是 agent 和凭据在同一个用户下，靠 guard 拦"读密钥"。搬到 pod 以后可以做得更彻底：GitHub token 只给 baton 的控制面，agent 的 pod 只拿到模型的登录凭据，推代码走代理或由控制面完成。

## baton 怎么和 Kelos 配合

### 没人发命令时，谁来驱动 Kelos

继续翻了 Kelos 的配置和 issue：

- 不需要人发命令的：cron 任务（每天更新镜像、自查配置、模拟新用户）；分诊 agent（任何人开 issue 都会触发，自动打类型、优先级标签，判断交给 agent 还是人）。
- 必须人发命令的：真正写代码（只认维护者本人在 issue 下评论 `/kelos pick-up`）、回应 PR。
- agent 驱动 agent：只做到机器人评论 `/kelos review` 能触发审查；写代码这一步特意排除机器人评论，防止自己触发自己。让 agent 自己创建任务的 MCP 接口（#829）、多步任务自动串联（#283）都还是提议。#283 里写着，目前多步工作流"需要外部编排"。
- 作者组织下的其他仓库（kanon 管理各家 agent 配置、agora 是人和 agent 的消息协调、aloop 是单 agent 消费收件箱的框架、open-actions 是 K8s 上的 Actions 替代品）都不是 Kelos 之上的调度层。

所以无人值守的流水线，Kelos 上面必须再有一层调度，这一层正是 baton。已经有人这样用：一位自称来自 Cosmos 公司的用户在 #1566 里说，他们用自己的调度器把审 PR 的 agent 派到 Kelos 上跑（我没有另外核实）。

### 接口：只走 K8s API

Kelos 是装在集群里的 controller（Helm chart，依赖 cert-manager）。它的集成文档给外部系统的路子是：创建 Task，等它完成，读 `status.results`（分支、提交、PR、费用、token），再决定下一步；可以用 `kubectl apply`、`kelos run` 或任意 K8s 客户端，没有单独的 REST API。

对 baton 来说：

- SER8 上的 baton 用一个只能管自己 namespace 的 ServiceAccount 连集群 API；
- baton 里加一个可配置的执行后端：`local`（现在在 SER8 上直接跑 CLI，默认）或 `kelos`，可以按仓库、按步骤选；
- 接口保持很薄，只碰 Task 的创建和状态，万一 Kelos 停止维护，换成自己建 Job 的代价很小；
- 调用它而不是复制它的代码，两个项目各自发展；用的过程中发现它的问题，就去提 issue 或 PR。

这和 Airflow 的 Executor、GitLab Runner 的 executor 是同一种设计：调度和规则留在自己的系统里，执行交给可替换的后端。

### 规则层能不能交给 AI agent

想过一个问题：能不能不要 baton，用 Claude Code 加几个 skill 来当规则层？我的判断是不合适：

- 配额、安全 guard、owner 审查路径、合并门槛，这些判断要每次都一样、出了问题能查原因，适合写成代码；
- 让一个 agent 会话一直值守调度，它自己也在消耗它要分配的配额；
- baton 现在已经是"规则写成代码，模糊的地方问模型"（交接时让 advisor 判断怎么处理）。Kelos 也一样：触发规则写在 YAML 里，只有分诊这种模糊判断交给 agent。

### 协议

baton、Kelos、Agent Sandbox 都是 Apache-2.0，Temporal 是 MIT，都是宽松协议，互相兼容。区别是 MIT 很短，只要求保留版权和许可声明；Apache-2.0 另外明确授予专利许可（谁拿专利起诉就失去许可），要求注明改动过的文件，并保留 NOTICE。baton 通过 K8s API 调用 Kelos，两个程序各自运行，不涉及代码合并；只有复制代码时才需要保留声明并写进 NOTICE。

### 计划

在 wiloon/baton#538 下拆成了几个子 issue：在 HomeLab 集群装 Kelos 并给 SER8 建最小权限的 ServiceAccount；订阅登录和出站；手工建一个 Kelos Task 跑通一次；设计可配置的执行后端；量 enx 每次重新 clone、装依赖的开销。等 agent 运行都搬进 pod，再考虑把 baton 自己也搬进集群（baton#549，低优先级）。

## 小结

- 没有能直接替代 baton 的现成方案。最接近的是 Kelos，它解决了"在 K8s 上用订阅登录跑各家 CLI"，但没有 baton 的规则层。
- 最值得借鉴的是"每次运行一个新工作区"：它能让中断后的丢弃和换厂商重做变得简单，正好对着 PR #479 卡住的地方。
- Durable execution 和 baton 已经手写的恢复记录是同一个思路；引入它省的是记录和重放的代码，副作用幂等还得自己做。
- 下一步是在 HomeLab 的 K8s 上做原型：用 Kelos 和直接用 Job 各跑一个 Claude Code 任务，看凭据、工作区、出站和资源能不能走通。
