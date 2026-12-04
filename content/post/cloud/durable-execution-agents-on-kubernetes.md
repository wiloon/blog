---
title: "Durable Execution and Agents on Kubernetes: 长任务不怕重启的另外两条路"
author: "-"
date: 2026-12-04T18:26:27+08:00
lastmod: 2026-12-04T18:26:27+08:00
url: durable-execution-agents-on-kubernetes
categories:
  - cloud
  - AI
tags:
  - temporal
  - durable-execution
  - k8s
  - agent
  - baton
  - remix
  - AI-assisted
---

## 背景

baton 是我在家用服务器 SER8 上跑的 agent 流水线，一个常驻的 supervisor 给每个仓库启动子进程去跑任务，一个任务最长两个小时。为了让 baton 发版时流水线不停，ADR 0026 选了"版本目录 + `current` 链接切换"：新任务用新版本，已经在跑的任务用旧版本跑完，两个版本共用一份数据，所以数据格式要向前兼容。这个方案和出处见 [Release Directories and Symlink Switch](./release-directories-symlink-switch.md)。

讨论这个方案时，我顺带问了一句：有没有更先进的做法能达到同样的效果？当时提到两类：

1. **Durable execution（持久化执行）**，代表是 Temporal；
2. **每个任务一个容器**，在 Kubernetes 上跑，比如 Kubernetes Job，以及最近专门为 AI agent 做的 Agent Sandbox。

这两类经常被放在一起说，其实是两件不同的事，可以单独用，也可以组合。我的 HomeLab 里有一套 K8s 集群，最近也常看到各大厂商在做"AI agent 跑在 K8s 上"，所以把这两条路和它们跟 baton 的关系整理在这里。

先把三种方案各自解决的问题对齐：

| | 版本目录 + 链接切换 | Durable execution | 每任务一个容器（K8s） |
|---|---|---|---|
| 版本隔离靠什么 | 文件系统路径 | 服务端记录每个流程属于哪个 worker 版本 | 镜像 tag，pod 启动时固定 |
| 进程中途挂了 | 任务失败，下一轮重来 | 从最后一个完成的步骤继续 | 任务失败，Job 可以重试整个任务 |
| 需要新增的基础设施 | 无 | Temporal 服务端（或云服务） | K8s 集群、镜像仓库 |
| 对现有代码的改动 | 小：路径解析、systemd unit | 大：执行模型改写成 workflow + activity | 中：打包成镜像，凭据、存储、网络都要重新设计 |

## 一、Durable execution：Temporal

### 它是什么

Durable execution 的意思是：程序的执行过程本身被持久化。以 Temporal 为例，一个业务流程写成 Workflow，Workflow 里每个会出错、有副作用的步骤（调 API、调模型、跑命令）写成 Activity。Temporal 服务端记下每一步的输入和结果（事件历史）。worker 进程随时可以挂掉、重启、换机器，新的 worker 重放事件历史，跳过已经完成的步骤，从断点继续。

这和 baton 现在的做法差别很大：baton 的任务进程一旦死了，这一轮就失败了，靠下一轮 tick 重新开始（baton 为 fix 任务做了"中断后续跑一次"，见 ADR 0025，但那是针对具体场景手写的）。

### 版本切换：Worker Versioning

Temporal 对"部署新版本时正在跑的流程怎么办"有专门的机制，叫 Worker Versioning（[文档](https://docs.temporal.io/production-deployment/worker-deployments/worker-versioning)）。每个流程可以选两种行为：

- **Pinned**：流程固定在它启动时的 worker 版本上跑完。这和 baton 的"子进程用启动时的版本跑完"是同一个语义。
- **Auto-Upgrade**：新版本上线后，流程自动换到新代码上继续。这要求新代码能正确重放旧的事件历史，否则会出错，所以写法上有约束。

旧版本在还有 Pinned 流程没结束时处于 draining 状态，全部结束后变成 drained，可以下线。Temporal 的博客给了一个选择建议：短流程（下次部署前就能跑完）用 Pinned；会跨好几次部署的中等流程用 Auto-Upgrade；以周、年计的长流程用 Pinned 加 Continue-as-New，在 Continue-as-New 的边界升级（[Announcing GA for Worker Versioning](https://temporal.io/blog/ga-worker-versioning-public-preview-upgrade-on-continue-as-new)）。Temporal 还写了一篇在 Kubernetes 上配合 Worker Versioning 做安全部署的文章（[Safe deployments on Kubernetes](https://temporal.io/blog/safe-deployments-with-temporal-worker-versioning-on-kubernetes)）。

可以看到，Temporal 也没有消灭"旧版本要留到旧任务跑完"这件事，只是把它交给了服务端管理，并且多了一个选项：让流程在中途换到新代码。

### 和 AI agent 的结合

Temporal 和 OpenAI 合作做了 OpenAI Agents SDK 的集成：agent 的循环、选工具、交接放在 Workflow 里，每次调模型作为 Activity 执行，agent 崩溃后可以续跑，不用从头再来、重复花 token。Python 版 2025 年 7 月公开预览，2026 年 3 月正式发布（[Temporal 文档](https://docs.temporal.io/develop/python/integrations/openai-agents)、[发布博客](https://temporal.io/blog/announcing-openai-agents-sdk-integration)）。2026 年 4 月又加了对 agent 沙箱的支持：沙箱的创建、运行命令、销毁都作为 Activity 执行（[Temporal and agentic sandboxes](https://temporal.io/blog/introducing-temporal-and-agentic-sandboxes-openai-agents-sdk)）。

### 对 baton 意味着什么

baton 不是用 Agents SDK 自己写的 agent，它调用的是现成的 CLI（Claude Code、Codex、Cursor、agy），一次 CLI 调用就是一个几十分钟的黑盒。放进 Temporal 的话，一次 CLI 调用只能是一个 Activity：CLI 中途死了，这个 Activity 还是要整个重来。Temporal 能续跑的是 CLI 调用之间的流程：spec → 开发 → 审查 → 修复 → 合并这一串，以及配额、重试、交接这些状态。

所以对 baton 来说，Temporal 的价值主要是"流程编排和状态持久化"，代价是：

- 多一个要运维的服务（Temporal 服务端加数据库），或者用 Temporal Cloud；
- baton 现在的 tick、状态文件、锁要改写成 Workflow 和 Activity，Workflow 代码还必须是确定性的；基本等于重写调度层。

## 二、每个任务一个容器：Kubernetes 上的 agent

### 最朴素的版本：Kubernetes Job

把一个 baton 任务做成一个 Kubernetes Job：Job 的 pod 用某个镜像 tag 启动，这个 pod 从头到尾都是这个版本。部署新版本只是让之后创建的 Job 用新镜像，旧 pod 不受影响。版本隔离由镜像天然保证，不需要"版本目录"和"物理路径"那一套。

但是两个版本共用数据的问题不会消失：新旧 pod 同时读写同一个数据库，Parallel Change 的纪律照样要守。

### 各家在做什么

我之前看到的"大厂都在做 AI agent 和 K8s 的结合"是真的，不过方向有好几个，容易混在一起：

**1. Agent Sandbox（Kubernetes SIG Apps 子项目）**

Google 在 2025 年 11 月发起，放在 `kubernetes-sigs/agent-sandbox`，Kubernetes 官方博客 2026 年 3 月做了介绍（[Running Agents on Kubernetes with Agent Sandbox](https://kubernetes.io/blog/2026/03/20/running-agents-on-kubernetes-with-agent-sandbox)、[Google Open Source 博客](https://opensource.googleblog.com/2025/11/unleashing-autonomous-ai-agents-why-kubernetes-needs-a-new-standard-for-agent-execution.html)）。它新增了一个 `Sandbox` 资源（API 组 `agents.x-k8s.io`）：一个有稳定身份和持久存储的单 pod，可以用 gVisor 或 Kata Containers 做更强的隔离，用来跑 LLM 生成的、不可信的代码。扩展里还有 `SandboxTemplate`、`SandboxClaim` 和预热池 `SandboxWarmPool`，减少启动等待（[项目文档](https://agent-sandbox.sigs.k8s.io/docs/getting_started/overview/)）。

这是和 baton 最接近的方向："每个 agent 任务一个隔离的 pod"。

**2. kagent（CNCF Sandbox 项目）**

Solo.io 发起，2025 年 5 月进入 CNCF Sandbox（[CNCF 项目页](https://www.cncf.io/projects/kagent/)、[GitHub](https://github.com/kagent-dev/kagent)）。它把 agent 定义成 K8s 自定义资源，可以用 GitOps 管理，支持多家模型、MCP 和 A2A 协议。它的定位是让 agent 帮平台工程师运维集群（排障、改配置），和 baton 这种"agent 写代码"的流水线不是一回事。Thoughtworks 技术雷达把它从"评估"移到了"试用"。

**3. 云端编码 agent 本身就是"每任务一个容器"**

- OpenAI Codex 的云端任务：每个任务在自己的沙箱里跑，Codex 创建一个容器，签出仓库的指定分支或提交（[Codex 云环境文档](https://developers.openai.com/codex/cloud/environments)）。
- Claude Code on the web：每个会话在隔离的沙箱里执行，git 凭据、签名密钥不进沙箱，git 操作经过一个代理（[Claude Code on the web](https://www.anthropic.com/news/claude-code-on-the-web)、[沙箱说明](https://www.anthropic.com/news/claude-code-sandboxing)）。

也就是说，厂商自己的云端产品就是按这个思路建的。

**4. 社区把 CLI agent 搬上 K8s 的尝试**

有人做了把 Claude Code、Copilot、Codex、Kiro 跑在 Kubernetes gVisor 沙箱里的原型，每家只放行自己需要的出站地址，用的是 kind、gVisor、NetworkPolicy 和 ValidatingAdmissionPolicy（[sandbox-poc](https://github.com/IamP5/sandbox-poc)）。这类文章和产品很多，不少是厂商宣传，性能、规模数字我没有核实。共同的做法是：每个 agent 一个 pod 或沙箱，出站默认拒绝，凭据只给最小范围。

### 对 baton 意味着什么

把 baton 的任务搬到 HomeLab 的 K8s 上，版本切换问题会顺带解决，隔离也比现在的 guard 脚本强（现在 agent 和 baton 跑在同一个用户下，靠 PreToolUse hook 拦危险命令）。但要先解决这几件事：

- **订阅登录**：baton 用的是各家的订阅账号，不是 API key。Claude 的 OAuth token、Codex 的登录状态、agy 只能存在系统 keyring 里的登录（SER8 上要用 `systemd-run --user` 才拿得到），这些都要搬进 pod，而且不能让 agent 读到。Claude Code on the web 用 git 代理隔离凭据，就是在解决同一个问题。
- **存储**：每个仓库的 clone、worktree、日志、state 现在都在 SER8 本地盘上，搬上 K8s 要用 PVC，SQLite 不适合多个 pod 同时写，ADR 0028 预留了换 PostgreSQL 的余地。
- **重量级的检查**：ENX 的 e2e 要跑 Playwright 和整套前后端，容器里要能起浏览器、要有足够内存；HomeLab 的 K8s 节点是固定内存的，要算一下容量。
- **出站网络**：SER8 现在走 WireGuard 到代理出口，pod 的出站要重新设计，最好是按 vendor 的白名单。
- **镜像**：每次发版要构建并推送镜像，HomeLab 已经有镜像构建和 ArgoCD，这部分有现成的路子。

## 小结

- 三种方案达到的效果相同：已开始的任务用旧版本跑完，新任务用新版本，两个版本的数据要兼容。区别在由谁来保证：文件系统路径、Temporal 服务端，还是镜像和 K8s。
- Durable execution 多给了一样东西：任务中途挂了能续跑。但 baton 的一次 CLI 调用是黑盒，这个好处只体现在调用之间的流程编排上，代价是重写调度层。
- 每任务一个容器是各家云端 agent 产品的做法，K8s 社区也在用 Agent Sandbox 把它标准化。对 baton 来说，最大的障碍是订阅登录和凭据隔离，其次是存储和 e2e 的资源。
- 哪些现成项目能直接拿来用、哪些只能参考，见 [Coding Agent Platforms Compared](./coding-agent-platforms-vs-baton.md)。
- 版本目录方案和这两条路不冲突：现在先用它解决部署停流水线的问题；以后要把任务搬上 K8s，ADR 0026 定下的数据兼容规则照样适用。
