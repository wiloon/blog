---
title: "GitHub Merge Queue: 合并队列"
author: "-"
date: 2026-12-06T10:11:10+08:00
lastmod: 2026-12-06T10:11:10+08:00
url: github-merge-queue
categories:
  - development
tags:
  - github
  - git
  - merge-queue
  - remix
  - AI-assisted
---

## 概述

Merge queue（合并队列）是 GitHub 分支保护里的一个选项。打开后，PR 不再由人直接合并进 `main`，而是先进队列。GitHub 为队列里的每个 PR 建一个临时分支，内容是“最新的 `main` + 排在它前面的 PR + 它自己”，在这个组合上跑必需检查，通过了才真正合并。

它要保证的是：`main` 上的每一次合并，验证过的都是真正要合进去的那个组合。同时 PR 作者不用自己反复更新分支、重跑 CI。

## 它解决什么问题

PR 上的 CI 验证的是“PR 改动 + CI 运行那一刻的 `main`”。之后 `main` 又进了别的 PR，真正合进去的组合就没有被测过。两个 PR 没有文本冲突、各自 CI 都是绿的，合在一起却可能坏掉：

- PR A 把函数 `foo()` 改名为 `bar()`，并改掉了所有调用点
- PR B 新增了一处 `foo()` 调用

Git 能干净合并这两个 PR，但两个都合进去后，`main` 编译失败。

分支保护里的 “Require branches to be up to date before merging”（strict）能防住这种情况：PR 落后 `main` 就不让合并，必须先更新分支、重跑 CI。代价是合并变成人工串行：每合进一个 PR，其余所有 PR 都落后，都要更新、重跑。PR 多、CI 慢的仓库，可能一直合不进去。strict 的细节见 [GitHub Auto-merge and Strict](./github-auto-merge.md)。

Merge queue 保留 strict 的保证，但把“更新分支、重跑、合并”这一串交给 GitHub 排队完成。GitHub 文档的说法是，它提供与 strict 相同的好处，但不需要 PR 作者更新自己的分支。

## 工作方式

1. PR 先满足分支保护的要求（必需检查通过、review 到齐），由有写权限的人加入队列。
2. GitHub 为它建一个临时分支，名字以 `gh-readonly-queue/<base>/` 开头，形如 `gh-readonly-queue/main/pr-123-<sha>`。分支内容是目标分支、排在它前面的 PR、它自己三者合在一起。
3. 在临时分支上跑必需检查。检查通过，按队列设定的合并方式把改动合进 `main`。
4. 检查失败、超时，或者和 `main` 有冲突，这个 PR 被移出队列，排在它后面的 PR 的临时分支重建，不再包含它。

举例：队列里依次是 PR #1、PR #2。

| 临时分支 | 内容 |
| --- | --- |
| `main/pr-1` | `main` + #1 |
| `main/pr-2` | `main` + #1 + #2 |

两个分支的 CI 同时跑。都通过，`main` 先后合进 #1 和 #2。如果 `main/pr-1` 失败，#1 出队，`main/pr-2` 重建为 `main` + #2 再跑。

这里有两点和手动 strict 不同：

- 临时分支是队列自己的，PR 分支本身不变，不会多出 “Merge branch 'main' into …” 这样的提交。
- 后面的 PR 不用等前面的 CI 跑完，组合是“乐观”地预先拼好的，几个 PR 的 CI 并行跑。

## 不是 GitHub 发明的

这个做法在开源社区早就有了，常被叫作 “not rocket science rule”：`main` 上永远只放测过的组合。Rust 项目早年用的 bors 机器人就是这样做的：PR 批准后由机器人把它和最新的 `main` 合在一起测，通过才推进 `main`。GitLab 的 merge train、Mergify、Chromium 的 Commit Queue 是同一个思路。GitHub 的 merge queue 在 2023 年 7 月正式发布（GA），算是把这个做法做成了平台自带的功能。

## 能不能用

GitHub 文档写的可用范围是：

- 组织（organization）名下的公开仓库
- 使用 GitHub Enterprise Cloud 的组织名下的私有仓库

个人账号下的仓库不在列表里，分支保护里看不到这个选项。想用就得先把仓库转移到组织下面。另外，分支保护规则的分支名模式里带通配符 `*` 的，不能开 merge queue。

## 开启前要改 CI

队列会等必需检查在临时分支上报告结果。GitHub Actions 必须监听 `merge_group` 事件，否则检查永远不会在临时分支上跑，队列一直等到超时，合并失败：

```yaml
on:
  pull_request:
  # required: run the checks on the merge queue's temporary branch
  merge_group:
```

如果 workflow 里用 `github.event.pull_request.number` 之类的字段（比如 concurrency group），要注意 `merge_group` 事件里没有 `pull_request`，得给它一个别的值。

第三方 CI 则要对 `gh-readonly-queue/<base>/` 开头的分支 push 触发。这些分支的 SHA 和 PR 的 head 不同。

然后在分支保护（或 ruleset）里勾选 “Require merge queue”。

## 队列设置

| 设置 | 含义 |
| --- | --- |
| Merge method | 队列合并时用 merge、squash 还是 rebase |
| Build concurrency | 同时派发多少个 `merge_group` 构建，1 到 100，用来限制 CI 并发 |
| Merge limits | 一次合并最少、最多几个 PR（1 到 100），以及凑不够最少数量时等多久 |
| Only merge non-failing pull requests | 打开时，每个 PR 都必须自己通过检查；关闭时，只要一组里最后一个 PR 的组合通过，整组都能合 |
| Status check timeout | 等 CI 多久，超时就当作失败 |

有偶发失败（flaky）测试的仓库，文档建议关掉 “Only merge non-failing pull requests”，否则一次偶发失败就会把 PR 踢出队列。

## 和 auto-merge、`gh pr merge` 的关系

- 分支要求 merge queue 时，PR 页面的按钮变成 “Merge when ready”。检查还没过就点，GitHub 会启用 auto-merge，等要求满足后自动入队，即使仓库没打开 “Allow auto-merge”。
- `gh pr merge <number>`：检查已过就直接入队，没过就启用 auto-merge，不用指定合并方式（用的是队列设定的方式）。
- 出队只能在网页上点 “Remove from queue”，`gh` 不能把 PR 移出队列。
- 有 “Jump to the top of the queue” 选项，但插队会让所有正在跑的组合全部重建，用多了反而更慢。
- 管理员默认可以绕过分支保护直接合并，除非勾了 “Do not allow bypassing the above settings”。

## 和合并方式的关系

Merge queue 解决的是“在哪里验证”，合并方式（merge、squash、rebase）决定 `main` 的历史长什么样，两者互相独立，可以组合：

| 合并方式 | `main` 上留下什么 |
| --- | --- |
| merge | PR 分支上的所有提交，外加一个 merge commit |
| squash | 每个 PR 一个提交，线性历史 |
| rebase | PR 的每个提交逐个重放到 `main` 上，线性，但提交数不变 |

想要 `main` 既干净又始终是测过的组合，常见的配置是 merge queue + squash。merge 和 rebase 的区别见 [git merge, git rebase](./git/git-merge-rebase.md)。

## 什么时候值得用

| 情况 | 建议 |
| --- | --- |
| PR 少、CI 快 | strict 就够了，不必上队列 |
| PR 多、CI 慢，组织名下的仓库 | 用 merge queue |
| PR 多、CI 慢，个人仓库 | 用不了，只能关掉 strict，靠 `main` 上的 push CI 在合并后发现问题 |
| 大量 PR 由 agent 或机器人提交 | 很适合：人只管入队，排队、验证、合并都交给 GitHub |

## 我的情况

[baton](../projects/baton.md) 的 `main` 一天要合二十多个 PR，大部分是 agent 提的，CI 一次 6 到 8 分钟，正是 merge queue 适合的场景。但 baton 在个人账号下，用不了，现在关掉了 strict。计划以后把它转移到组织下面，再开 merge queue。

## 相关

- [GitHub Auto-merge and Strict](./github-auto-merge.md)
- [git merge, git rebase](./git/git-merge-rebase.md)
- GitHub 文档：[Managing a merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue)
- GitHub 文档：[Merging a pull request with a merge queue](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/merging-a-pull-request-with-a-merge-queue)
