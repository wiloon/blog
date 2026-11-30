---
title: "Multi-Vendor Agent Review: 写、审、修交给不同厂商"
author: "-"
date: 2026-12-01T07:18:09+08:00
lastmod: 2026-12-01T07:18:09+08:00
url: multi-vendor-agent-review
categories:
  - AI
tags:
  - agent
  - code-review
  - claude-code
  - baton
  - remix
  - AI-assisted
---

## 背景

baton 是我在家用服务器 SER8 上跑的 agent 流水线：从 GitHub issue 开始，写 spec、写代码、审查、修复，最后合并。干活的是几家厂商的 AI 订阅：Claude Code、Codex、Cursor，还有 Google 的 agy。之前的情况见 [Claude Code + Cursor: 两家 agent 在一台家用服务器上协作开发](./claude-cursor-cross-review-agents.md)。

2026-11 月底我在 Grafana 上看到各家的周配额用得很不均匀：Claude 剩得最多，Codex 和 Cursor 一天多就快用完了。查下来，选厂商的分数本身问题不大（后来改成了"剩余配额 ÷ 距重置时间"，见 wiloon/baton#408），不均匀主要来自审查和修复的规则：

- 写代码的厂商不能审自己的代码。Claude 写得最多，审查就全落到 Codex 和 Cursor 身上。
- 审出问题后，修复交给"在这个 PR 里写的行数最少"的那家。审查方一行没写，结果往往是它自己修自己审出的问题，写代码的 Claude 反而轮不到。

于是要回答一个问题：审出问题后，该谁来修？讨论时 agent 给我推荐了下面两份材料。它们补上了我对"人类团队怎么做"和"agent 之间怎么做"的认识，作为改调度规则的依据记在这里。

## Google 的代码评审实践

Google 公开了内部的代码评审指南（[eng-practices](https://google.github.io/eng-practices/review/)）。和这个问题相关的有两点：

- 审查者提意见，作者负责回应：要么改代码，要么回复说明，然后把评论标记为已解决。改代码的是作者，不是审查者。见 [How to handle reviewer comments](https://google.github.io/eng-practices/review/developer/handling-comments.html)。那一页还提到，在评审工具里写解释对以后读代码的人没用，能改清楚代码或加注释更好。
- 作者可以不采纳。按 [The Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html)：如果作者能用数据或可靠的工程原则说明几种做法同样成立，审查者应该接受作者的选择。纯粹的小问题用 `Nit:` 前缀标出，作者可以选择不改。

也就是说，评审意见不是命令。作者逐条处理，接受的改掉，不接受的说明理由，下一轮审查者再判断这些理由站不站得住。

## Claude Code 的官方建议

Anthropic 的 [Claude Code best practices](https://code.claude.com/docs/en/best-practices) 里和审查有关的几点：

- 审查 diff 这类事交给子 agent 或新的会话，不在写代码的同一个会话里做，主会话的上下文保持干净。
- 上下文窗口很快会被填满，越满表现越差。这也是审查要用新实例的原因之一。
- 出了问题，回到计划阶段重新规划，比半路纠偏好。

另有一篇社区报道（[aiweekly](https://aiweekly.co/node/1879)，属于个人经验，不是严格研究）提醒：几个 agent 的训练偏差相近时，互相审查可能给人虚假的信心。这一点对 baton 很重要：同一家厂商、相近的模型互审，盲区也相近；换不同厂商、不同模型来审和修，更有可能发现问题。

## 采用的规则

结合上面的材料，baton 改成按人类团队的惯例分工，核心是"相邻两步换一家"。以 A、B、C、D 四家厂商为例：

1. A 写代码，B、C、D 都可以审。
2. 假设 B 审。B 只写审查意见，不自己修。
3. 修复从 A、C、D 里按配额挑一家，写代码的 A 也可以。修的一方逐条处理：接受的改掉，不接受的写明理由。
4. 修完再审，审查者不能是刚修的那家。它要检查两件事：接受的是否真的修好了；拒绝的理由是否充分。理由不充分，就会出现新的审查意见。
5. spec、ADR 这类文档的修改和审查也一样：谁改的，就由另一家来审。

审查者不修自己审出的问题，是为了把"提意见"和"改代码"分开：修的一方可以拒绝，相当于给审查意见再加一道检查；接受了什么、拒绝了什么，都留在 PR 记录里。代价是多一次交接，修的一方要重新读代码和意见。不过写代码的 A 本来最熟这段代码，读审查意见的成本不高。

## 参考

- [Google eng-practices: Code Review Developer Guide](https://google.github.io/eng-practices/review/)
- [How to handle reviewer comments](https://google.github.io/eng-practices/review/developer/handling-comments.html)
- [The Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html)
- [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- [Claude Dual-Agent Review Flags Its Own Code Flaws (aiweekly)](https://aiweekly.co/node/1879)
