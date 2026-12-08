---
title: "GitHub App vs Machine User: 给自动化一个单独的身份"
author: "-"
date: 2026-12-08T10:22:24+08:00
lastmod: 2026-12-08T10:22:24+08:00
url: github-app-vs-machine-user
categories:
  - development
tags:
  - github
  - github-app
  - security
  - remix
  - AI-assisted
---

## 问题

我的 AI agent 流水线在 GitHub 上开 PR、发评论、建 issue，用的都是我自己的账号。这样做起来最省事，但有几个后果：

- 审计时分不清哪些操作是我做的，哪些是流水线做的；
- 凡是按"是不是 owner 账号"来判断授权的逻辑，流水线天然都能通过；
- GitHub 平台层的强制审核用不起来：PR 作者不能 approve 自己的 PR，流水线以我的名义开的 PR，我没法 approve（见 [GitHub CODEOWNERS](./github-codeowners.md)）。

云服务有 IAM，可以给程序建子账号、只授必要权限。GitHub 的个人账号没有子账号的概念，给自动化单独身份有两种做法：GitHub App 和机器账号（machine user）。

## GitHub App

GitHub App 是挂在账号或组织下的一个应用，有自己的身份，在 GitHub 上显示为 `<app-name>[bot]`。

- **安装范围**：装到哪些仓库由安装者选，可以只装需要的几个仓库。
- **权限**：建 App 时逐项勾选，比如 Issues 读写、Pull requests 读写、Contents 读写、Actions 只读。没勾的权限一律没有。
- **凭证**：App 有一把私钥。程序用私钥签一个 JWT，换取某个安装（installation）的访问令牌，令牌一小时后过期，需要时再换。长期保存的只有私钥。
- **操作归属**：用安装令牌开的 PR、发的评论、打的标签，作者都是 `<app-name>[bot]`，和人的操作分得清楚。
- **费用**：免费，API 速率限制随安装的仓库数增加。
- **和规则配合**：ruleset 的 bypass list 可以单独放行某个 App；反过来，不放行它，它就和普通协作者一样受规则约束。

不方便的地方：要自己写换令牌的代码（或者用现成的库、`gh` 的扩展），第一次配置比 PAT 麻烦一些。

## 机器账号

另注册一个普通 GitHub 账号专门给程序用，给它生成 PAT（最好是 fine-grained PAT，只授所需仓库和权限），把它加为仓库协作者。

- GitHub 的服务条款允许一个人在自己的免费账号之外再持有一个机器账号，但这个账号只能用来跑程序。
- 它是一个完整的用户：能登录网页、能被邀请进组织，在组织里占一个席位。
- 凭证是长期有效的 PAT，泄露的影响面比一小时过期的 App 令牌大，需要自己定期轮换。
- 好处是简单：程序里把 token 换一下就能用，`gh` 也直接认。

## 怎么选

| | GitHub App | 机器账号 |
| --- | --- | --- |
| 身份 | `<app>[bot]` | 普通用户 |
| 权限粒度 | 每项权限单独勾选，按仓库安装 | fine-grained PAT 也能细到仓库和权限 |
| 凭证 | 私钥 + 一小时过期的令牌 | 长期 PAT |
| 占组织席位 | 不占 | 占 |
| 接入成本 | 要实现换令牌 | 换个 token 即可 |

长期跑在服务器上的自动化，一般选 GitHub App：权限按需、令牌短期、不占席位，也是 GitHub 自己推荐的做法。机器账号适合临时或者工具只认用户 token 的场景。

## 分开之后

身份分开以后，可以分两类处理：

- 人在本地和 AI 助手一起做的事（起草 issue、回评论），是人确认过的，继续用人的账号；
- 流水线无人值守做的事，用 App 的身份。

这样授权逻辑可以只认人的账号，比如"只有 owner 打的 `ready-for-agent` 才算数"；平台层也可以用 CODEOWNERS 加 ruleset 要求人来 approve 机器人开的 PR。
