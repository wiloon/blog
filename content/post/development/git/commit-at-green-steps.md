---
title: "阶段性 commit: 测试转绿就提交"
author: "-"
date: 2026-12-01T09:05:05+08:00
lastmod: 2026-12-01T09:05:05+08:00
url: "git/commit-at-green-steps"
categories:
  - "Git"
tags:
  - git
  - tdd
  - agent
  - baton
  - remix
  - AI-assisted
---

## 背景

baton 是我在家用服务器 SER8 上跑的 agent 流水线：从 GitHub issue 开始，由几家厂商的 AI（Claude Code、Codex、Cursor、agy）写 spec、写代码、审查、修复。审查和修复的分工见 [Multi-Vendor Agent Review](/multi-vendor-agent-review)。

2026-11-30 一个 PR 的修复步骤交给了 Cursor。它改了 20 分钟，代码、测试、PR 描述都写好了，在跑全量测试时 `cursor-agent` 报 `Connection failed repeatedly` 退出。它一次 commit 都没做，所有改动都留在工作目录里，没有提交。流水线不敢替一个中途退出的 agent 提交没验证过的改动，只能把整个 PR 交给我处理。同一天这种中断出现了好几次。

当时的提示词只要求两件事：跑 CI 命令之前先 commit；干不完要交回时，先把做完的部分 commit。干活过程中没有任何提交，所以只要在最后检查之前断掉，做了多少都白做。

于是定了中断恢复的规则（wiloon/baton#435）：

1. 先用原来的会话恢复一次。
2. 不行就保留已有的 commit，把未提交的改动存成补丁备查，清理工作目录。
3. 换一家厂商重做一次；再中断就交给人。

这套规则能保住多少进度，取决于 agent 平时 commit 得够不够勤。所以要回答一个问题：什么时候该 commit？

## 找到的几篇文章

下面三篇是从业者的经验文章，不是什么标准，但结论一致：**代码处在能工作的状态（能编译、测试全绿）时，就 commit 一次**。

### Bill Wake: TDD, TCR, and Frequent Commits (2019)

[原文](https://xp123.com/tdd-tcr-commits/)

- 每次测试全部转绿就 commit：原话是 "we commit every time the tests all run green"。
- 一轮红-绿-重构产生两个 commit：红到绿一个，重构单独一个。
- TCR（Test && Commit || Revert）更进一步：测试过了就自动提交，没过就回滚，逼着人走小步。

### Mark Seemann: Use Git tactically (Stack Overflow 博客)

[原文](https://stackoverflow.blog/2022/04/06/use-git-tactically/)

- "Every time you reach a point where the code compiles and all tests pass: commit the changes to Git."
- 缩短两次 commit 之间的距离。文中引用了"离上一个 commit 永远不超过五分钟"的说法，同时说明这不是每五分钟机械地提交一次。
- 本地 commit 不必推送，它的作用是存档点：改坏了可以退回去。

### Joël Quenneville: Working Iteratively (thoughtbot, 2022)

[原文](https://thoughtbot.com/blog/working-iteratively)

- 功能改动、为它铺路的重构、事后清理，各自一个 commit："Separate feature work, refactors that enable the feature, and cleanup after the fact."
- 每个 commit 都应该能过 CI。探索时可以先提 WIP commit，合并前再整理。
- 混在一起的改动可以事后用 `git add --patch`、`git rebase --interactive` 拆开，不必事先规划好。

三篇的分歧在重构：Wake 和 Quenneville 都要求重构单独提交，Seemann 的微提交只要求每次转绿就提交，不按类型拆分。

## 采用的做法

baton 的开发、修复和 spec 修订提示词（所有厂商）加一条：

- 每完成一步工作并且测试通过，就在本地 commit 一次。比如完成一个验收项，或者处理完一条审查意见。
- 重构单独 commit，不和行为改动混在一起。
- 最后跑 CI 之前照旧 commit 一次。
- 什么时候算完成一步，由 agent 自己判断。runner 不替 agent commit：半途的改动没验证过，提交了反而把没验证的东西混进历史。

这样中断时，已经转绿的部分都在 commit 里，换一家重做时可以接着做，丢掉的只是最后一小步。

## 参考

- [Bill Wake: TDD, TCR, and Frequent Commits](https://xp123.com/tdd-tcr-commits/)
- [Mark Seemann: Use Git tactically](https://stackoverflow.blog/2022/04/06/use-git-tactically/)
- [Joël Quenneville: Working Iteratively](https://thoughtbot.com/blog/working-iteratively)
- [wiloon/baton#435: Recover an interrupted run](https://github.com/wiloon/baton/issues/435)
