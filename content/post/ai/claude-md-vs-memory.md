---
title: "CLAUDE.md vs Memory: 规则和事实分开放"
author: "-"
date: 2026-12-04T16:05:02+08:00
lastmod: 2026-12-04T16:05:02+08:00
url: claude-md-vs-memory
categories:
  - AI
tags:
  - claude-code
  - remix
  - AI-assisted
---

## 背景

Claude Code 有两套会跨会话保留的东西：一套是 `CLAUDE.md`，一套是 auto memory（下文简称 Memory）。之前我没细想过两者的区别。直到有一次，Claude 又建议我做一件之前已经调查过、确认做不到的事：给 fine-grained PAT 加 Checks 权限。

查下来，原因是当时的结论只记在了另一个仓库的 Memory 里。换一个仓库开会话，这条记录就不会加载。顺着往下查，又发现好几个仓库的 Memory 里还留着旧的 GitHub token 用法，和全局 `CLAUDE.md` 的说法互相矛盾。

这篇记一下两者的区别，以及我现在的分工。

## 几个位置一览

| | 全局 CLAUDE.md | 项目 CLAUDE.md / AGENTS.md | CLAUDE.local.md | Memory（auto memory） |
| --- | --- | --- | --- | --- |
| 位置 | `~/.claude/CLAUDE.md` | 仓库里的 `./CLAUDE.md`、`./.claude/CLAUDE.md` 或 `AGENTS.md` | 仓库里的 `./CLAUDE.local.md`（加进 `.gitignore`） | `~/.claude/projects/<project>/memory/` |
| 谁写 | 我 | 我和团队 | 我 | Claude 在工作中自己写，我可以随时改或删 |
| 内容 | 指令和规则 | 指令和规则 | 指令和规则 | 学到的事实和规律 |
| 加载 | 启动时整份加载 | 启动时加载工作目录及上级目录里的；子目录里的在 Claude 读写该目录下文件时才加载 | 启动时整份加载 | 启动时只加载索引 `MEMORY.md` 的前 200 行或前 25KB，具体条目需要时才读 |
| 范围 | 本机所有项目 | 跟着仓库走 | 只有这个项目 | 按 git 仓库划分 |
| 谁能看到 | 只有我 | 提交到 git，协作者和其他 AI 工具（Cursor、Codex 等）都能看到 | 只有我 | 只在本机，不跨机器同步 |

Memory 的 `<project>` 按 git 仓库算：同一个仓库的子目录和 worktree 共用一份 Memory。不在 git 仓库里时，按项目根目录算。

## 官方对两者的定位

官方文档把 `CLAUDE.md` 叫「Instructions and rules」，由用户写；把 auto memory 叫「Learnings and patterns」，由 Claude 写。

有三点容易误解：

- 两者对 Claude 来说都只是上下文，不是强制配置。原文是 "Claude treats CLAUDE.md files and auto memory as context. They aren't enforced configuration."
- 官方没有规定 `CLAUDE.md` 和 Memory 谁的优先级高。两处说法冲突时，Claude 可能随便选一个。所以要做的是消除冲突，不能指望「以 CLAUDE.md 为准」。
- 必须强制执行的规则，比如禁止某个操作，要用 PreToolUse hook，不能只写在 `CLAUDE.md` 里。

## 我踩的坑

Memory 按仓库划分，这本身没问题。问题出在跨仓库通用的规则被记进了某一个仓库的 Memory：

1. 在 A 仓库里得出一个通用结论，比如「fine-grained PAT 拿不到 Checks 权限，查 CI 用别的办法」，Claude 把它记进了 A 仓库的 Memory。
2. 在 B 仓库开会话时，这条记录不会加载，Claude 就又提出了那个错误建议。
3. 同类的规则在好几个仓库里各记一份。后来规则变了，比如 token 不再放在环境变量里，全局 `CLAUDE.md` 改了，各仓库的 Memory 却没改，于是出现了互相矛盾的说法。

GitHub token 正是这类跨项目的事情：我有一个个人账号和几个组织，每个都有自己的 fine-grained PAT，能访问的仓库和权限都不一样，而同一个会话里经常要操作好几个 owner 的仓库。

## 现在的分工

| 内容 | 放哪里 | 例子 |
| --- | --- | --- |
| 跨项目的规则 | 全局 `~/.claude/CLAUDE.md` | 每个 GitHub token 的作用范围和权限、按仓库 owner 选 token、怎么查 CI 状态 |
| 只和某个仓库有关、对协作者也有用的规则 | 仓库里的 `AGENTS.md`（或 `CLAUDE.md`） | 构建命令、合并方式、预览环境的地址规则 |
| 只和某个仓库有关、只对我有用的规则 | `CLAUDE.local.md` | 本机的路径、个人习惯 |
| 会变化的事实、进度、做过的决定和原因 | Memory | 仓库改过名、某个 issue 做到哪一步、某次为什么这样选 |

还有两条习惯：

- **同一条规则只保留一份。**全局 `CLAUDE.md` 里写明某一节是这件事的唯一来源，项目 Memory 里不再重复记录。需要时，Memory 里写一句「见全局 CLAUDE.md」就够了。
- **Memory 里的条目可以升级成规则。**某条记录被证明长期有效、而且跨项目通用时，就把它挪进 `CLAUDE.md`，再删掉各仓库 Memory 里的那份。这次就是这样处理的：把 GitHub token 和 CI 状态的规则并入全局 `CLAUDE.md`，删掉了四个仓库 Memory 里的过时记录。

## 查看和管理 Memory

- 会话里运行 `/memory`，可以浏览和打开 Memory 文件，也可以开关 auto memory（对应 `~/.claude/settings.json` 里的 `autoMemoryEnabled`）。
- Memory 就是普通的 Markdown 文件，可以直接编辑或删除。
- 不想用的话，可以设置环境变量 `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`。

## 参考

- 官方文档：<https://code.claude.com/docs/en/memory>
- [Claude Code 使用笔记](./claude-code.md)
- [项目里的 AI 文档怎么放](./ai-docs-layout.md)
