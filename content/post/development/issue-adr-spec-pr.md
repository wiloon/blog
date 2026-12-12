---
title: "Issue, ADR, Spec, PR: 从想法到代码"
author: "-"
date: 2026-11-29T18:23:50+08:00
lastmod: 2026-12-13T06:55:29+08:00
url: issue-adr-spec-pr
categories:
  - development
tags:
  - github
  - adr
  - workflow
  - remix
  - AI-assisted
---
## 为什么写这篇

做项目时我一直在用 GitHub issue、PR 和 ADR，但没系统想过它们各自管什么、怎么配合。几个具体问题：开 PR 一定要挂 issue 吗？写 ADR 要不要配一个 issue？ADR 写完还能不能改？这篇把讨论后的结论整理下来。

一句话版本：issue 记"要不要做、为什么做"，ADR 记"选了什么、为什么"，spec 记"具体怎么做"，PR 是"改了什么代码"。大模块再加一份模块文档，记"现在是什么样"。

## 从想法到代码的一条链

| 阶段 | 产物 | 放在哪 | 会不会改 |
| --- | --- | --- | --- |
| 冒出一个想法 | issue（待分拣） | issue tracker | 讨论中随时补充 |
| 讨论出难回退的决定 | decision issue | issue tracker | ADR 合并时自动关闭 |
| 把决定写下来 | ADR | 仓库 `docs/adr/` | accepted 后不改决定，变了就写新 ADR |
| 定下具体方案 | spec | 一个 issue | 实施前可以改 |
| 拆成任务 | 子 issue | issue tracker | 做完关闭 |
| 改代码 | PR | 仓库 | 合并即定稿 |

这是完整的路径，大部分事情只走其中一段，见后文「不是每件事都走完整条链」。

## Issue：先记下来，再讨论

脑子里冒出一个问题或想法，还没讨论、也不知道可不可行，先开一个 issue 记下来。人很容易忘事，错过那个场景可能就再也想不起来了。issue 就是这个外存。

issue 里适合放的东西：

- bug 报告：现象、复现步骤、环境
- 功能想法，以及值不值得做、范围多大的讨论
- 讨论出来的结论和背景，方便以后查"当初为什么这样"
- 任务管理：标签、指派人、里程碑

想法多了，issue 列表会和真正要做的任务混在一起。常见做法是用标签标状态：新建的 issue 先是 `needs-triage`（待分拣），看过之后再变成 `ready-for-agent`、`ready-for-human`、`needs-info` 或 `wontfix`。开源项目还常用 GitHub Discussions 放不成熟的想法，确定要做才转成 issue；个人项目用标签就够了。

决定不做的 issue，关闭时写一句为什么。以后同样的想法再冒出来，能查到上次为什么没做。

## ADR：只记决定和原因

ADR（Architecture Decision Record，架构决策记录）出自 Michael Nygard 2011 年的文章 [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)。

### 什么时候写

不是每个决定都值得写。我用的是 Matt Pocock 的 `domain-modeling` skill 里的标准，三条同时成立才写：

1. 难回退：以后改主意的代价很大
2. 没上下文会让人意外：以后看代码的人会问"为什么要这么做"
3. 有真实的取舍：确实有别的选项，因为具体原因选了这个

典型的例子：用 monorepo、选哪个数据库、两个模块之间用事件通信而不是同步调用、某个看起来很怪但是故意的做法（比如不用 ORM 手写 SQL）、代码里看不出来的约束（合规要求、合作方的响应时间要求）。

### 写多长

比我原先以为的短得多。Matt 的模板只有一个标题加 1～3 句话：背景、决定、原因。"放弃了哪些方案"和"后果"是可选的，只在不显然时写，比如考虑过 GraphQL、因为某个不明显的原因选了 REST，就值得记一笔，不然半年后又有人提 GraphQL。

模块怎么拆、接口长什么样、分几步做、怎么验收，这些不写进 ADR，写进 spec。

### 写完能不能改

决定还在讨论、ADR 还是 `proposed` 时，随便改。讨论通常就在这个 ADR 的 PR 里进行。

ADR 状态变成 `accepted` 后，惯例是不改它的决定本身。决定变了就写一份新的 ADR，旧的留在原处、编号不变，状态改成 `superseded by ADR-NNNN`。这是 Nygard 原文就定下的规矩：ADR 记的是"当时为什么这么定"，被后来的想法反复改写，就没人知道当初怎么想的了。按编号读下去，能看到决策怎么演变。

错别字、失效链接、状态字段这些可以照常改。

只改其中一条决定时也是这样：新 ADR 写明 `Supersedes ADR-0034 Decision 3` 和原因，旧 ADR 的状态改成 `amended by ADR-NNNN`；整份被取代才用 `superseded by`。两种情况旧文件都不删。

### 为什么不直接改、靠 Git 追溯

Nygard 2011 年提出 ADR 时 Git 早已普及，所以「新建一份」不是因为当年没有版本管理，也不是仪式感。理由有三条：

- ADR 是给人读的决策日志。决定变了，变的原因本身就是一条值得记的决策。直接覆盖原文，读者只看到结论，要还原过程得去翻 `git log -p`，几乎没人这么做，AI agent 更不会。
- 引用要稳定。代码注释、issue、别的 ADR 写着「见 ADR-0034 决策 3」，原文被悄悄改了，这些引用的意思也跟着变，引用的人却不知道。
- 状态行一眼可见。看到 `superseded by ADR-0090`，读者马上知道这份过时了、该去看哪一份。

这件事实践者之间有争论：也有团队把 ADR 当活文档直接改、靠 Git 追溯，好处是读者只读一份就够。我没找到严谨的对比研究。主流做法（Nygard 原文、MADR 模板、adr-tools，ThoughtWorks 技术雷达把 ADR 列为 Adopt）是 accepted 之后不改决定。如果某个领域的规则散在好几份 ADR 里，要按顺序拼起来才读得懂，就另写一份只讲现状的文档，链回各份 ADR 说明原因，见下文「模块文档：只讲现状」。

### 不写修订记录

ADR 里不放「修订记录」这一节，哪个状态都不放：

- `proposed` 阶段直接改原文。改了什么、为什么改，写在 PR 描述和 commit message 里，Git 历史里都查得到。正文只写当前的决定。
- `accepted` 之后，新的 ADR 本身就是变更记录，旧 ADR 只改头部的状态行。

我之前项目里很多 ADR 末尾都有一节「修订记录」，每次修订往后追加一条。除了让正文变长，它还有一个实际的坏处：几个 PR 同时修订同一份 ADR 时，都往文件末尾同一处追加，第一个合并后，其余的全部冲突。我用 AI agent 流水线并行评审同一份 ADR 拆出的几个 issue 时就碰到了。现在的规则是新写的 ADR 不加修订记录，已经有的老 ADR 保持原样。

### 和 issue 的关系

- ADR 正文要自己讲清背景，可以引用引发它的 issue 编号，但不能写成"背景见 #123"：issue 可能被关、被迁走，ADR 要能单独读懂
- 每个新决定先开一个简短的 decision issue，ADR 的 PR 合并时把它关掉，见下一节
- ADR 合并后，在引发它的 issue 里留一条评论指向它，从 issue 也能找到最终结论
- 为落实这个决定开的任务 issue，链回这份 ADR

### decision issue：用 issue 依赖等 ADR 合并

落实一个新决定的任务，要等 ADR 合并后才能开始，否则 agent 会按还没定下来的方案去做。我原来的做法是：ADR 合并之后，再给任务 issue 打 `ready-for-agent`。结果每合一份 ADR，都得回来手动打一次标签。

GitHub 的 issue 依赖（Relationships 里的 "blocked by"）本来能表达"这个任务等那件事"，我的 agent 流水线也会跳过还有打开的阻塞项的 issue。问题是阻塞项只能是 issue，不能是 PR。我试过把 ADR 的 PR 设成任务 issue 的阻塞项，GitHub 直接拒绝：`422 Target issue may only be an issue`。

所以现在给每个新决定配一个 decision issue：

1. 先开一个简短的 decision issue，写清要定什么、建议怎么定，打 `decision` 标签。它不是任务，永远不打 `ready-for-agent`
2. ADR 的 PR 描述里写 `Closes #<decision issue>`
3. 任务 issue 设成 blocked by 这个 decision issue，可以马上打 `ready-for-agent`
4. ADR 的 PR 合并，GitHub 自动关闭 decision issue，阻塞解除，流水线下一轮就开始做任务

如果 ADR 的 PR 没合并就关了，decision issue 还开着，任务就一直等着，不会按被否掉的方案开工。

这和上一版"不为 ADR 开空 issue"的规则相反，但两者针对的不是一回事。没有信息量、只写一句"写 ADR-0012"的 issue 确实没用。decision issue 写了要定的问题和建议，更重要的是它是依赖关系里的一个节点。大项目也是这样做的：Kubernetes 的每个 KEP 在 `kubernetes/enhancements` 里都有一个 tracking issue，KEP 的编号就是这个 issue 的编号；Rust 的 RFC 合并时，第一步就是开一个 tracking issue。多开、多关一个 issue 的活，可以交给 agent 去做。

## Spec：具体怎么做

ADR 只说选了什么，具体方案写在 spec 里。业界的同类东西叫设计文档（design doc）或 RFC，比如 Rust 的 RFC、Python 的 PEP、Kubernetes 的 KEP，都比 ADR 长得多。

在 Matt 的 skills 里，spec 是一个 GitHub issue，不是仓库里的文件。`to-spec` 把讨论整理成 spec 发到 issue tracker，结构是：

- 问题陈述、解决方案（从用户角度）
- 用户故事
- 实现决策：要改哪些模块、接口、schema、API 约定
- 测试决策
- 不做什么（Out of Scope）

spec 要遵守已有的 ADR。之后 `to-tickets` 把 spec 拆成可以独立验证的小任务，发成子 issue，标明谁阻塞谁。

## 模块文档：只讲现状

ADR 不改决定，spec 在 issue 里做完就关。两者都对，但合在一起有个缺口：一个大模块"现在到底怎么工作"，没有地方能直接读到。ENX 有 141 份 ADR，积分、内测、英英释义这几块的规则各散在十几份 ADR 里，其中几份被取代或修订过，再加上关掉的 issue 和代码。每个新 agent、每次评审都得重新拼一遍。

反过来的失败我也有：`docs/` 下几份早期的 `*_DESIGN.md`，写完就没再更新，现在不知道还准不准。

ENX 里有一份文档一直好用：文章识别（article detection）的"当前行为"文档。它开头写明只描述代码今天做什么，不写为什么、不写历史；原因去看对应的 ADR；以代码为准；改了规则的 PR 要在同一个 PR 里更新它。于是把它推广成规则（ENX ADR-142）：每个大模块在 `docs/modules/` 下一份模块文档。

各类文档的分工：

| 文档 | 回答 | 什么时候改 |
| --- | --- | --- |
| GLOSSARY | 术语是什么：一行定义，加上拥有它的 ADR | 保持最新 |
| ADR | 为什么这样决定 | 不改，新 ADR 取代 |
| 模块文档 | 模块今天做什么、代码在哪、哪些测试钉住它 | 和改变行为的代码同一个 PR |
| issue / spec | 接下来改什么 | 做完关闭 |
| 代码和测试 | 实际行为 | 最终依据 |

几条规则：

- **模块文档不做决定**。里面每条规则都链接拥有它的 ADR，没有 ADR 的写明"约定，无 ADR"
- **冲突时**：文档和代码不一致，以代码为准，文档算 bug。文档和 ADR 不一致，说明行为变了却没记录决定：代码跟文档一致就补一份新 ADR，代码跟 ADR 一致就改文档
- **什么算一个模块**：一个用户看得见的能力，有自己的入口和代码区域，并且涉及五份左右以上的 ADR 或跨不止一个子项目。点击查词、整句翻译、积分与 AI 访问、内测计划都是模块
- **横切维度单独成文的条件**：英英释义不是一个独立功能，它是"解释语言"，贯穿查词、整句复述、单词卡和复习卡。这种横切维度只有在一条术语装不下时才单独写一份，由它拥有横切规则，各能力模块的文档只链接它、不重复。一个事实只有一份文档拥有，和"一个共享概念只有一份 ADR 拥有"是同一条原则
- **谁维护**：实现的 agent 在改变行为的同一个 PR 里更新，流水线的代码评审检查这一点，定期跑一次文档和代码的漂移检查兜底

考虑过 OpenSpec 那种活 spec：每次改动带一份 spec 增量，合并回模块 spec。它会在 ADR 之外再造一个"做决定"的地方，所以没选。

先在 ENX 试行，规则稳定后再推广到其他项目。

## PR：具体的代码改动

PR 围绕一份具体的 diff：

- 代码审查：逐行评论、要求修改、批准
- CI：测试、lint 有没有通过
- 合并的入口：分支保护规则卡在这里

PR 描述里写 `Closes #123`（或 `Fixes #123`），合并后 issue 自动关闭，两边也会互相链接。一个 issue 可以对应多个 PR，一个 PR 也可以关掉几个 issue。

### PR 一定要挂 issue 吗

不用。开源社区的惯例大致是：

- 小而明显的改动直接开 PR：错字、文档、依赖升级（Renovate、Dependabot 都是直接开 PR）、显而易见的小 bug。PR 描述就能说清为什么改
- 大改动先开 issue：新功能、改接口或架构、有争议的方向。先让维护者认可方向，免得写完被一句"我们不打算做这个"拒掉。很多项目的 CONTRIBUTING.md 都要求非小改动先开 issue

关键不在有没有 issue，而在"为什么改"有没有写下来。没有 issue 时就写在 PR 描述和 commit message 里，合并后 `git blame` 能一路追到这个 PR。

## 不是每件事都走完整条链

- 想法 → 关闭：讨论后不做，写明原因
- 想法 → PR：大部分 bug 和小功能，不需要 ADR，也不需要 spec
- PR 里顺手写 ADR：做着做着发现有个难回退的决定要定下来，ADR 跟着这个 PR 一起提交
- 想法 → ADR → spec → 子 issue → PR：真正的大改动才走完整条链

## 我原先理解错的地方

原先我以为 ADR 会不断补充细节，最后变成指导开发的完整方案。实际上那是 spec 的角色。ADR 应该短，只记决定；spec 放在 issue 里，记具体怎么做。回头看，我自己项目里的一些 ADR 写得偏长，详细列了哪些锁保留、由哪个函数持有，这些更该放在 spec 和代码注释里。之后的新 ADR 按短的写，旧的不改。

另一个误区是在 ADR 末尾维护一节修订记录，见上文「不写修订记录」。

还有一个是"不为 ADR 开 issue"。为了少开空 issue 定下这条规则，结果每合并一份 ADR 都要人回来打标签。现在每个决定配一个 decision issue，见上文「decision issue：用 issue 依赖等 ADR 合并」。

## 参考

- Michael Nygard, [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)（2011）
- [Matt Pocock skills](https://github.com/mattpocock/skills)：`domain-modeling`（ADR 格式与何时写）、`to-spec`、`to-tickets`、`triage`
- GitHub Docs: [Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
- GitHub Docs: [Creating issue dependencies](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-issue-dependencies)
- Rust Forge: [RFC merge procedure](https://forge.rust-lang.org/lang/rfc-merge-procedure.html)
- [kubernetes/enhancements](https://github.com/kubernetes/enhancements)：KEP tracking issues

## 维护记录

| 时间 | 修改内容 | 原因 |
| ---- | -------- | ---- |
| 2026-12-13 | 新增「模块文档：只讲现状」；开头一句话版本补上模块文档 | ENX 定下模块文档规则（ADR-142） |
| 2026-12-06 | 新增「decision issue：用 issue 依赖等 ADR 合并」；「和 issue 的关系」去掉"不为 ADR 开空 issue"，改为配 decision issue；流程表加一行；「我原先理解错的地方」补一条 | 任务等 ADR 合并时不用再手动打标签 |
| 2026-12-01 | 「写完能不能改」补充部分修改用 `amended by`；新增「为什么不直接改、靠 Git 追溯」「不写修订记录」两节；「我原先理解错的地方」补一条 | 补充 ADR 不写修订记录的结论 |
