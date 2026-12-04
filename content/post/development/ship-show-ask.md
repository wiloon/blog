---
title: "Ship / Show / Ask: 合并不等审查的分支策略"
author: "-"
date: 2026-12-04T14:22:19+08:00
lastmod: 2026-12-04T14:22:19+08:00
url: ship-show-ask
categories:
  - development
tags:
  - workflow
  - code-review
  - continuous-integration
  - ai-agent
  - remix
  - AI-assisted
---

## 原文

- 标题：Ship / Show / Ask — A modern branching strategy
- 作者：Rouan Wilsenach，发表在 martinfowler.com，2021-09-08
- 链接：<https://martinfowler.com/articles/ship-show-ask.html>

## 为什么记这个

我在 ENX 项目里用一条 AI agent 流水线（baton）做开发：我写 ADR 和 GitHub Issue（Issue 正文就是 Spec），ser8 上的 agent 领任务、写代码、跑测试，另一个 agent 做代码审查和截图审查，审查过了才合并。

2026-12-03 这一天有两个 PR 停在 `ready-for-human`，等我处理：

- 一个 PR 审查了三轮，最后剩下的问题是「测试靠数一行 debug 日志判断 React root 卸载，而不是直接监视 `unmount()`」。这是测试写法的问题，不需要我做决定。
- 另一个 PR 的代码审查已经通过，卡在截图审查：这一轮没有截图，原因是 runner 上跑 Playwright 的权限被拒。这是环境问题。

我自己在本地跑了 e2e、拍了截图，确认没问题后直接合并。但对应的 Issue 因为还有「真实账号登录、OAuth、邮箱验证码」这些需要人去点的检查，仍然开着，还挂着 `ready-for-agent`，流水线随时可能再领一次。

问题很清楚：UI 相关的子任务一多，流水线每做完一个就停下来等人确认，人一离线流水线就停转。我想要的是流水线按 ADR 和 Spec 把任务做完、测完、合并，我第二天去 HomeLab 集中看，有问题再开 Issue。讨论时 Claude 提到了 Ship / Show / Ask，这个思路对我来说是新的，记在这里。

## 三种合并方式

文章把每一个改动分成三类，由作者自己决定属于哪一类：

| 类型 | 做法 | 原文 |
| ---- | ---- | ---- |
| Ship | 直接改主干，不要代码审查 | "This feels the most like Continuous Integration." |
| Show | 开 PR，但不等任何人，检查通过就合并；审查意见在合并之后再看 | "You make your change on a branch, you open a Pull Request, then you merge it without waiting for anyone." |
| Ask | 开 PR，等反馈再合并 | "we make our changes on a branch, we open a Pull Request, and we wait for feedback before merging." |

各自适合的场景（原文 "Works great when" 列表的意思）：

- Ship：按已有模式加功能、普通的 bug 修复、文档更新、根据反馈改代码。
- Show：想要别人对代码提意见、想展示一种新做法、做了重构、修了一个有意思的 bug。Show 合并前仍然要等自动检查（测试、覆盖率、预览环境等）跑完。
- Ask：不确定方案行不行、想讨论新方案、需要别人帮忙改进、或者今天下班了明天再合。

## 文章的规则

原文 "The rules" 一节一共四条：

1. 代码审查（"Approval"）不是 PR 合并的前提条件。
2. 每个人合并自己的 PR，所以由作者决定这次是 Show 还是 Ask。
3. 用持续集成、持续交付的各种手段让主干一直可以发布，文中举的例子是 Feature Toggle。
4. 分支不能活太久，要经常 rebase 到主干上。

文章还有几个观点：

- PR 流行以后，团队又回到了低频集成，这正是持续集成当初要解决的问题；审查多了，大家就开始随手点 "Approve" 或者回一句 "Looks good to me"。
- 「所有改动都要审批」「每个 PR 要两个人审」这类规则，反映的是对团队缺乏信任，审批是 "a band-aid"，治不了信任问题。
- 反馈不只来自 PR：动手前先聊、结对编程、平时的反馈文化都算。
- 每个团队都处在 "Always Ship" 和 "Always Ask" 之间的某个位置，多一些 Ship 还是多一些 Ask，取决于团队互相的信任程度和做的事情是不是新的。受严格监管的行业可能每个改动都要审批，这种情况文章不讨论。
- 代价也写了：如果总是直接进主干，"problematic changes are only noticed weeks after they're made"，有问题的改动可能几周后才被发现。改动越大、分支越长，这个问题越严重。

## 放到 AI 流水线上

原文讲的是人类团队，「信任」指的是对同事的信任。换到 agent 流水线上，信任来自自动检查是否可靠：单元测试、集成测试、e2e、类型检查、代码审查 agent、截图审查 agent。

我把它理解成两道闸门要分开：

- 合并闸门：能不能进 `main`。全部由流水线自动判断，相当于 Show——检查通过就合并，截图和审查结论留给人事后看。
- 发布闸门：能不能上生产。由人来卡。ENX 里合并 `main` 会自动部署到 HomeLab，推 `v*` tag 才上生产；没在 HomeLab 看过的功能，要么藏在开关后面（例如控制界面语言的 `UI_LANGUAGES`），要么不推 tag。

这和原文第 3 条一致：主干保持可发布，靠的是开关和自动检查，不是合并前的人工审批。

结合这次的问题，决定这样改：

1. 交回规则：流水线每次要停下来交给人之前，先交给一个 advisor（顾问角色的模型）。它看完这个任务从领取到停下的全部记录，再决定下一步：再修一轮、换一家模型重跑、按它推荐的选项继续，或者直接合并并把剩下的问题开成后续 Issue。比如审查轮数用完后只剩测试质量、缺截图或 UI 外观问题，就属于可以合并的情况。
2. 只完成一部分的 Issue 不再挂着：需要人用真实账号去验证的检查（OAuth 登录、邮箱验证码、扩展登录）拆出来，放进一个「待验证」队列，原 Issue 关闭，流水线不会再去领它。
3. 每天一份汇总：前一天合并了什么、每个改动亮色和暗色的截图、HomeLab 链接。我第二天集中看，有问题开新 Issue。
4. 能自动化的验证尽量自动化，比如用测试账号在流水线上跑登录相关的 e2e，但要控制调用频率。
5. 可撤回的选择先做，不可撤回的等人：advisor 遇到要选方案的地方，如果选错了以后能改回来，就按它推荐的做，并把问题、选项和它的选择记进「待验证」队列，我事后复核。不可撤回的（安全、计费、删除或迁移用户数据、生产和发版、改已接受的 ADR、新增花费）只停这一个任务，等我决定（相当于 Ask）。哪些算不可撤回先由规则判定（改动的路径、标签、审查意见的类别），advisor 只能把范围收得更紧，不能放宽。
6. 给「待验证」队列加两条约束：队列里的条目超过上限时，流水线暂停领新任务；发版前先列出所有还没关闭的条目，清空再打 tag。
7. 记录 advisor 的决定被我推翻的比例，用它来决定 advisor 的权限是放宽还是收紧。

原文提醒的风险在这里同样存在：合并以后才发现的问题要多走一轮才能修，批次越大越难定位是哪个改动引起的。所以 Issue 要拆小，自动检查要真的可靠，高风险的改动仍然走 Ask。可撤回的选择也不是没有代价：选错以后，后面的任务会建在它上面，拖得越久改回来越贵，所以每天的汇总要真的看，发现选错先 revert 再重做。这些规则也不一次全部打开，而是分批上线，每放一批观察几天。

## 相关

- [Issue, ADR, Spec, PR: 从想法到代码](./issue-adr-spec-pr.md)
