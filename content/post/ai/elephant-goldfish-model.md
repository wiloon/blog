---
title: "Elephant-Goldfish Model (EGM): 大象起草，金鱼评审"
author: "-"
date: 2026-12-12T07:14:22+08:00
lastmod: 2026-12-12T07:14:22+08:00
ShowToc: true
TocOpen: true
url: elephant-goldfish-model
categories:
  - AI
tags:
  - egm
  - agent
  - skill
  - claude-code
  - design-review
  - remix
  - AI-assisted
---

## EGM 是什么

[Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model)（EGM）是 Google 开源的一个插件（Apache-2.0，注明不是 Google 官方支持的产品），可以装进 Claude Code、Codex、Antigravity（agy）等 coding agent。它是一种 Spec 驱动开发（SDD）的实现，思路来自 Dave Rensin 的文章 [Elephants, Goldfish, and the New Golden Age of Software Engineering](https://medium.com/@drensin/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874)。

它管的是写代码之前的那一段：把想法变成设计文档，再评审这份文档。它不写代码、不开 PR，也不替代代码评审和测试。

## 它要解决的问题

EGM 的架构文档列了对话式 AI 开发的几个失败模式，核心是第一条：

- **上下文污染**：同一个会话里，模型先听你讲需求，再写设计，再写代码，上下文里堆满了讨论过程中的猜测和偏见。让这个会话自己评审，它会替自己的错误假设找理由，而不是发现它们。
- **过早动手**：agent 习惯直接在附近的文件里写代码，跳过架构上该放在哪、是不是真需要（YAGNI）、有没有现成的可以复用。
- **聊天窗口里的长文**：几页的设计和评审意见直接贴在对话里，既难读，又占上下文。
- **文档漂移**：项目开始时写的设计文档，随着代码演进慢慢失真。

## 大象、金鱼和人

| 角色 | 有什么上下文 | 负责什么 |
| ---- | ------------ | -------- |
| 大象（Elephant） | 项目背景、需求、之前的决定、整段讨论 | 探索问题，起草设计 |
| 金鱼（Goldfish） | 只有文档本身和文档引用的源码，没有之前的对话 | 找出没写明的假设、不清楚的需求、实现风险 |
| 人 | 真正重要的目标和约束 | 做取舍，批准设计，决定做什么 |

名字取的是两种动物的记忆：大象什么都记得，金鱼据说只有几秒记忆。

### 为什么需要大象

设计离不开上下文。一个功能该怎么做，取决于项目历史、已有的约束、之前否决过的方案。没有这些，写出来的设计要么脱离实际，要么和已有决定冲突。所以起草的那个 agent 要尽量“记得多”：它和你来回讨论，读代码，积累背景。

### 为什么需要金鱼

问题在于，大象记得太多了。讨论里说过的东西，它会默认读者也知道，文档里就不写了。作者自己读文档，脑子里会自动补上这些缺口，所以看不出来。

而文档真正的读者，不管是半年后的自己、新同事，还是之后拿着 spec 去实现的 coding agent，都没有参与那段讨论。金鱼就是在模拟这种读者：它只拿到文档，读不懂的地方、要靠猜的地方，就是文档的缺口。

另一个原因是确认偏差。让写的人自己审，它倾向于认为自己是对的。换一个没参与讨论的评审者，才有可能挑出问题。

### 为什么还需要人

金鱼找出来的是问题，不是答案。评审会给出大量意见，有些对，有些只是风格偏好，有些和项目目标冲突。哪些采纳、怎么取舍，由人决定。EGM 也不打算替代人类评审，它的流程最后一步就是把设计发 PR 给人看。

## 它怎么实现“金鱼”

“开一个新会话来评审”这件事谁都能手工做，EGM 的价值在于把它做成了一套固定的机制：

- **真正隔离的子代理**：评审者都是新开的子代理，不带父会话的对话历史。在 Claude Code 里，评审者的定义还设置了 `omitClaudeMd: true`，连项目的 CLAUDE.md 都不读，工具只给 `Read`、`Grep`、`Glob`，只能读不能改。宿主做不到新上下文的子代理时，EGM 直接停止评审，不会退化成在同一个会话里自审。
- **一个评审者只看一个角度**：`agents/` 下是一组评审角色，各自有明确的立场：
  - Zoom Out：怀疑的架构师，看是否过度设计、有没有现成的可以复用
  - Comprehension：什么都不知道的读者，挑没定义的术语和读不懂的地方
  - Design Critic：挑剔的设计评审，看架构、扩展性、成本和没处理的风险
  - Implementation Readiness：务实的 tech lead，检查实现计划是否明确到不用实现者再做设计决定
  - Codebase Details：核对文档和实际代码是否一致
  - Structural、Style：结构和文字
  - Inventive Catalyst：用 TRIZ 找系统层面的矛盾
- **带版本的评审标准**：评审者按 `resources/document_standards/` 里的评审标准打分，而不是自由发挥。
- **分阶段、每阶段停下来**：`egm-review` 依次跑 Zoom Out → Comprehension → Critic → 中间 Zoom Out → Implementation Readiness 五个阶段。同一阶段内的评审者并行，阶段之间串行。每个阶段的结果写成一个报告文件（如 `zoom_out_report.md`），然后停下来让人决定：继续、先改文档，还是暂停。
- **结论落文件，不进聊天**：草稿、报告都写成文件，聊天里只给路径。
- **处理意见也有规矩**：`egm-resolve` 把每条意见归类为建议修改（PROPOSE FIX）、反驳（CONTEST）、上交给人（ESCALATE）、不采纳（DECLINE），修改后最多复审一次，避免无限循环。
- **防漂移**：`egm-drift-report` 拿仓库里的设计文档和当前代码对比，列出不一致的地方，由人决定改文档还是改代码。

## 技能一览

| skill | 用途 |
| ----- | ---- |
| `egm-brainstorm` | 和你讨论想法，再派多个金鱼从不同角度挑战，产出 `concepts_brief.md` |
| `egm-draft` | 把 brief 或笔记逐节写成设计文档，每节停下来等你确认 |
| `egm-review` | 五阶段金鱼评审 |
| `egm-review-loop` | 自己挑评审角色和标准，评审任意文档 |
| `egm-resolve` | 逐条处理评审意见 |
| `egm-drift-report` | 文档和代码的漂移报告 |
| `egm-bootstrap` | 给已有代码库补文档 |
| `egm-lite` | 小改动、bug 修复的快速版 |

不需要按顺序全用，哪一步是瓶颈就用哪个。官方也说明一次完整评审至少起 10 个评审子代理，耗时也耗 token。

## 安装（Claude Code）

```sh
claude plugin marketplace add google/elephant-goldfish-model
claude plugin install egm@egm
```

装完开新会话，命令带 `/egm:` 前缀，例如：

```text
/egm:egm-review docs/designs/webhooks.md
```

插件的评审角色和标准放在插件缓存目录里，不在项目内。评审者读这些文件需要权限，按官方文档在 `/permissions` 里只放行插件的 `agents/`、`docs/`、`resources/`、`skills/` 几个目录，不要整个关掉权限检查。

## 它的局限

金鱼隔离的是上下文，不是模型。评审子代理和起草的大象通常是同一个厂商、同一个模型，能去掉对话带来的偏见，去不掉模型本身的盲区：同一个模型容易在同一类问题上看走眼。我的流水线里，相邻步骤换不同厂商的模型来评审（见 [Claude + Cursor 交叉评审](./claude-cursor-cross-review-agents.md)），这一点 EGM 替代不了，两者是叠加关系。

另外，EGM 的评审每个阶段都等人确认，是为交互式会话设计的，不适合直接塞进无人值守的流水线。

## 和 Agent Teams、Matt Pocock skills 怎么配合

这三样东西不在同一个层面上：

- [Agent Teams](./claude-code-agent-teams-design-review.md) 是运行方式：多个会话分工、互相讨论。它不规定方法。
- [Matt Pocock 的 skills](./matt-pocock-skills.md) 覆盖从想法到上线的整条线，我用它定 ADR、GLOSSARY 这些产物的格式，以及后面的 TDD、代码评审。
- EGM 专注设计阶段的文档评审，独有的是金鱼这一块。

重叠的地方在前半段：`egm-brainstorm` 和 Matt 的 `grilling`、Agent Teams 的讨论都在“把想法想清楚”；`egm-draft` 产出 EGM 自己格式的设计文档，而我的产物是 ADR 加 GitHub issue。为了不出现两套设计文档，我的取舍是：产物格式听 Matt 的，评审用 EGM。

要注意的一点：Agent Teams 的队友适合当大象，不适合当金鱼。队友会读 CLAUDE.md、互相发消息、和 lead 讨论，讨论越充分越不像金鱼。

我打算试的流程，从想法到 issue：

1. Agent Team 讨论：几个立场不同的队友辩论，结论写进文件
2. lead 用 `grilling` 就关键取舍问我，由我拍板
3. 用 Matt 的 `domain-modeling` 写 GLOSSARY 和 ADR 草稿
4. 新开会话，用 `egm-review-loop` 评审 ADR，我逐条决定改不改
5. 拆成 GitHub issue
6. 再用 `egm-review-loop`（Implementation Readiness + Comprehension）评审 issue 正文：之后接手的 coding agent 只能看到 issue，它本身就是一条金鱼，这一步是提前模拟它冷启动读 issue
7. 交给流水线，开发阶段再由不同厂商的模型交叉评审

小改动跳过 1 和 4。这个流程是否值得，等跑过几个需求、看流水线那边 spec 评审要几轮才通过，再下结论。
