---
title: "GitHub Auto-merge and Strict: PR 自动合并与要求分支最新"
author: "-"
date: 2026-12-06T08:06:32+08:00
lastmod: 2026-12-06T08:06:32+08:00
url: github-auto-merge
categories:
  - development
tags:
  - github
  - git
  - auto-merge
  - remix
  - AI-assisted
---

## 概述

Auto-merge 是 GitHub PR 上的一个开关：先把 PR 标记为“条件满足后自动合并”，等分支保护要求的检查全部通过、需要的 review 也到齐，GitHub 自己执行合并，不用人守着 CI 再回来点按钮。

它不绕过任何规则。能不能合并仍然由分支保护（branch protection）或 ruleset 决定，auto-merge 只是把“等待”这一步交给 GitHub。

## 背景：我为什么给 baton 开 auto-merge

[baton](../projects/baton.md) 的 `main` 分支保护要求两项检查（`test`、`gitleaks`）通过，并且勾了 “Require branches to be up to date before merging”。2026-12 初的情况：

- 一次 CI 要 6 到 8 分钟
- `main` 一天合并二十多个 PR，大部分是 agent 提的，而且成批出现，密的时候十几分钟一个

我手动合并一个 PR 的过程是：更新分支 → 等 CI → 过一阵回来点合并 → 发现这期间 `main` 又进了新提交，分支又落后 → 再更新、再等。几轮下来一直合不进去。

开 auto-merge 解决的是“过一阵回来”这一段：CI 一绿就合并，落后的窗口从“我回来之前”缩短到“CI 跑完之前”。但它解决不了全部：CI 跑的那几分钟里 `main` 又进了提交，PR 还是会落后，auto-merge 只会继续等，不会自己更新分支（见下文“容易踩的坑”）。

彻底的解法是 merge queue，但它只对组织（organization）名下的仓库开放，baton 在个人账号下，用不了。剩下两个办法：关掉 strict，或者用 workflow 在 `main` 有新提交时自动更新开了 auto-merge 的 PR。

我选了关掉 strict（2026-12-06）。baton 的 PR 大多改动范围小、互相独立，“各自通过、合在一起才坏”的情况少；`main` 上每次 push 还会再跑一遍 CI，真出了问题合并后就能看到。为了少见的组合问题，让每个 PR 排队重跑 CI，代价太高。现在 baton 的组合是：必需检查 `test`、`gitleaks` + 关掉 strict + auto-merge。

## 两层开关

1. 仓库级：Settings → General → Pull Requests → **Allow auto-merge**。默认关闭，需要仓库管理员权限打开。
2. PR 级：仓库允许之后，每个 PR 单独启用。启用时选好合并方式（merge / squash / rebase），只能选仓库允许的方式。

用 API 打开仓库级开关：

```bash
# needs admin on the repo (fine-grained PAT: Administration read/write)
gh api -X PATCH repos/<owner>/<repo> -F allow_auto_merge=true --jq '{allow_auto_merge}'
```

给单个 PR 启用、取消：

```bash
# enable: merge with squash once all requirements are met
gh pr merge <number> --auto --squash

# disable
gh pr merge <number> --disable-auto
```

PR 页面上对应的是合并按钮旁边的 “Enable auto-merge”。

## 前提：分支要有保护要求

Auto-merge 等的是分支保护里的要求，常见的是：

- Require status checks to pass：列出必须通过的检查（比如 `test`、`gitleaks`）
- Require a pull request before merging，以及需要的 approve 数量

目标分支没有任何要求时，没有东西可等，auto-merge 也就没有意义。所以打开 auto-merge 之前，先确认必需检查配好了，否则“自动合并”等于“立刻合并”。查看当前保护规则：

```bash
gh api repos/<owner>/<repo>/branches/main/protection \
  --jq '{checks: .required_status_checks.contexts, strict: .required_status_checks.strict, reviews: .required_pull_request_reviews.required_approving_review_count}'
```

## Strict：要求分支是最新的

Strict 是分支保护 “Require status checks to pass before merging” 下面的一个子选项，界面上叫 “Require branches to be up to date before merging”，REST API 里是 `required_status_checks.strict`。Ruleset 里有同名选项（`strict_required_status_checks_policy`）。打开后，PR 的分支必须包含目标分支的最新提交才能合并；落后了，就要先更新分支，在新的组合上重跑必需检查。

它要解决的问题是：PR 上的 CI 结果，验证的是“PR 改动 + CI 运行那一刻的 `main`”。之后 `main` 又进了别的 PR，真正合进去的组合就没有被测过。两个 PR 可能没有文本冲突，各自 CI 也是绿的，合在一起却坏了，例如：

- PR A 把函数 `foo()` 改名为 `bar()`，并改掉了所有调用点
- PR B 新增了一处 `foo()` 调用

两个 PR 改的不是同一行，Git 能干净合并，各自的 CI 都通过；两个都合进去后，`main` 编译失败。Strict 强制 B 在合并前先拿到 A 的改动再跑一遍 CI，这个问题会在 B 的 PR 上暴露，`main` 始终是测过的组合。

代价是合并变成串行：每合进一个 PR，其余所有 PR 都落后，都要更新、重跑 CI。CI 越慢、并发 PR 越多，重跑越多，忙的时候可能一直合不进去（我在 baton 上遇到的就是这个）。Merge queue 就是为了保留这个保证、又不用人手动串行而做的。

是否打开 strict，取决于“`main` 偶尔坏一次”和“每个 PR 多跑几轮 CI”哪个更贵：

| 情况 | 建议 |
| --- | --- |
| PR 少，CI 快 | 打开，代价很小 |
| PR 多、CI 慢，组织仓库 | 用 merge queue |
| PR 多、CI 慢，个人仓库 | 关掉，靠 `main` 上的 push CI 在合并后发现问题 |
| `main` 一合并就自动发布到生产 | 打开或用 merge queue，坏的 `main` 代价高 |

## 容易踩的坑

**打开 strict 时会卡住。** `main` 一旦有新提交，PR 就落后了，auto-merge 会一直等。GitHub 不会替你更新 PR 分支，需要手动或用脚本更新：

```bash
gh pr update-branch <number>            # merge main into the PR branch
gh pr update-branch <number> --rebase   # or rebase onto main
```

更新后 CI 重新跑，通过后 auto-merge 继续生效。`main` 变动频繁时可能一直追不上，有三种处理方式：

- merge queue：GitHub 替你排队、合并、验证。只有组织名下的仓库能用。
- 关掉 strict：PR 自己的 CI 过了就合并，哪怕落后几个提交（有冲突时仍然合不了）。上面那种组合问题，靠 `main` 上的 push CI 在合并后发现。代价是 `main` 偶尔会红。
- 保留 strict，加一个在 `main` push 时触发的 workflow，对开了 auto-merge 且落后的 PR 执行 `update-branch`。不用人管，但会多跑几轮 CI。

**没有写权限的人推了新提交，auto-merge 会被取消。** 比如外部贡献者在已启用 auto-merge 的 PR 上又推了代码，需要有写权限的人重新启用。改 PR 的目标分支也会取消。

**合并记在启用者名下。** 最终的合并操作算作启用 auto-merge 的那个人做的。

## 与 merge queue 的区别

| | Auto-merge | Merge queue |
| --- | --- | --- |
| 解决的问题 | 不用等 CI 跑完再手动点合并 | 多个 PR 同时合并时，保证每个都在最新 `main` 上验证过 |
| 分支落后时 | 需要更新 PR 分支后重跑 CI | 队列自动把 PR 和前面的改动合在一起再跑检查 |
| 适合 | PR 不多的仓库、机器人提的 PR | PR 多、`main` 变动频繁的仓库 |
| 可用范围 | 所有仓库 | 组织名下的仓库（个人账号的仓库不能用） |

分支要求 merge queue 时，`gh pr merge` 不需要指定合并方式：检查还没过就启用 auto-merge，已经过了就进队列。

## 常见用法

- 自己的 PR：提完马上 `gh pr merge --auto --squash`，CI 绿了自动进 `main`。
- 依赖更新：Renovate 的 `platformAutomerge`（默认开启）用的就是 GitHub 原生 auto-merge，不用 Renovate 自己轮询再合并。
- AI agent 提的 PR：agent 推完代码后启用 auto-merge，人只设置分支保护要求，不再逐个点合并。

## 相关

- [GitHub CODEOWNERS：自动分配 PR Reviewer](./github-codeowners.md)：配合 “Require review from Code Owners”，auto-merge 会等 owner approve 后再合并
- GitHub 文档：[Automatically merging a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/automatically-merging-a-pull-request)
