---
title: "Claude Code Agent Teams 实践：用多角色团队评审需求"
author: "-"
date: 2026-12-11T12:02:46+08:00
lastmod: 2026-12-11T12:02:46+08:00
ShowToc: true
TocOpen: true
UseHugoToc: true
url: claude-code-agent-teams-design-review
categories:
  - AI
tags:
  - claude-code
  - agent-teams
  - tmux
  - adr
  - remix
  - AI-assisted
---
## 背景

2026-12 我第一次用 Claude Code 的 agent teams，评审 ENX 的一个需求。效果超出预期，以后评估需求都打算用这个方式。这篇记录怎么用的、踩了什么坑，以及定下来的工作流程。

agent teams 本身的说明（开启方式、和 subagent 的区别、显示方式、限制）见 [Claude Code Agent Teams](./claude-code-agent-teams.md)。

我的分工是：

- **设计阶段在 MacBook 上**：需求评估、写 ADR、评审 spec，用 agent teams。人在终端前，可以看着几个 agent 讨论、随时纠偏
- **开发阶段交给 SER8**：issue 打上 `ready-for-agent` 后，由 SER8 上的流水线无人值守地写代码、评审、合并

这个分工正好对上 agent teams 的限制：它只能在交互式会话里用，`claude -p` 下不会启动 teammate。

## 环境：kitty + tmux

agent teams 有两种显示方式。我选了分屏：每个 teammate 一个 tmux 窗格，所有人的输出同时可见，点进哪个窗格就跟谁说话。

- tmux 跑在 kitty 里。kitty 是终端，tmux 是终端复用器，两者不冲突，区别见 [tmux](../cs/tmux.md)
- `~/.tmux.conf` 里打开 `set -g mouse on`，否则点窗格不会切换过去
- 开关只对一次会话生效，不写进 `settings.json`，因为开着时 Claude 给 subagent 起了名字就会自动组队：

```bash
tmux new -s enx
cd ~/workspace/projects/enx
CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1 claude --teammate-mode auto
```

第一次用 tmux 时，`Ctrl+b` 加 `%` 怎么按都不分屏。tmux 本身是好的，直接输入 `tmux split-window -h` 能分屏。原因是输入法：中文拼音模式下，`Ctrl+b` 后面的 `%` 被输入法拿去处理了，tmux 收不到。切到英文就好了。tmux 的快捷键都是"前缀键加一个字符"，所以操作 tmux 时要用英文，给 Claude 写中文需求时再切回中文。

## 第一次评审：四个角色

评审的是 ENX 的一个需求：试用积分加大，试用结束后每天给少量免费 AI 次数。它还在设计阶段，issue 里列了一串待定事项，而且各方立场天然冲突：增长想多给，成本想少给，架构要在"每日计数器"和"每天往积分池里发一笔"之间选。

四个 teammate：

| 名字 | 视角 |
| --- | --- |
| growth | 增长和产品：多大的额度能形成习惯，什么时候引导付费 |
| economics | 成本和防滥用：每次 AI 调用的成本、月成本的几种场景、多账号滥用 |
| architect | 架构：数据模型、和已有 ADR 的冲突、被拒时的错误码在三个子项目里的完整路径 |
| ux | 体验：额度用完时各个界面显示什么、文案、引导付费的那一刻 |

lead 不单独设角色，负责协调和汇总。

给 lead 的提示词有这几部分，后来证明每一部分都有用：

1. **目标**：读哪个 issue，最后要产出什么（ADR 需要的决策清单）
2. **每个角色的视角**，以及各自要先读的 ADR、配置和代码
3. **规则**：全部只读，不改文件、不在 GitHub 上评论；没有生产数据时写明假设，不编数字；论断要给出文件路径或 ADR 编号
4. **两个阶段**：先各自独立写结论，再至少一轮互相发消息，专门挑别人结论里的问题
5. **输出格式**：每个待定事项的推荐方案和理由、仍有的分歧、需要我拍板的问题

第 4 点最关键。一个人按顺序分析，容易被最先想到的方案带偏；让几个人试图推翻对方，最后留下来的结论更可靠。这也是 agent teams 比 subagent 多出来的能力：subagent 只把结果交回主会话，彼此之间不讨论。

## 讨论过程中

- **有疑问或补充**：涉及整体或几个角色之间的分歧，跟 lead 说，让它转给相关的 teammate 再讨论一轮；只针对某一个角色的问题，直接点进它的窗格问
- **结论定下来之前，不关 teammate，也不退出 lead**：agent teams 没有 `/resume`，会话一断，团队和讨论的上下文就没了。teammate 做完一轮后处于空闲状态，不占 token，发消息就会接着工作
- **关于 agent teams 本身的问题，另开一个会话问**：lead 也是一个普通的 Claude Code 会话，能回答，但它的上下文里装满了这次讨论，再塞进不相关的问题会干扰它，还可能触发自动压缩

## 结论怎么落地

团队的讨论只存在于这次会话里。提示词里要求了只读，所以 GitHub 上什么都没有。要落地得按仓库的流程走：

1. 我先在 lead 里写下自己的决定，让它把评审整理成 issue 的一条评论（推荐方案、分歧、我的决定），给我看过草稿再发
2. 新决策开一个 decision issue
3. 写 ADR，ADR 的 PR 关掉 decision issue
4. 拆实现 issue，用 *blocked by* 指向 decision issue，交给 SER8 的流水线

第 1 步要在关掉团队之前做完：lead 手里有完整的讨论过程，换个会话就只剩汇总了。

## 工作流程：先设计提示词，再启动团队

这次之后定下来的流程：

1. **另开一个普通会话**，说清楚背景、要做什么、想达到什么目标，以及要用 agent teams
2. **由 Claude 按需求类型建议角色，写出提示词初稿**：每个角色的视角和要读的资料、只读规则、互相挑问题的轮次、输出格式
3. **一起改提示词**，改到满意为止
4. **开 tmux，用这份提示词启动团队**

这样做的原因是 token。设计提示词只是一个普通会话；而团队一启动，就是四五个会话同时在跑（几个 teammate 加一个 lead），每个都要自己读一遍 AGENTS.md、ADR 和代码，它们之间来回发消息、lead 汇总也都要花 token。提示词没写清楚，比如漏了背景、没说输出格式、角色视角重叠，浪费的是四五倍的量，而且要等它们跑完一轮才发现。前面多花一个会话把提示词改好，比事后补救便宜。

## 不同类型的需求，用不同的角色

| 需求类型 | 角色 |
| --- | --- |
| 偏业务（定价、积分、增长） | 增长和产品、成本和防滥用、架构、体验 |
| 偏体验的功能（新页面、交互） | UX、视觉和 UI、前端实现、第一次用的新用户 |
| 偏技术的决策（日志、架构、数据模型） | 架构、运维和可观测性、安全和隐私、反对者（论证现状或另一方案更好） |
| 查 bug，原因不明 | 每个 teammate 负责一个假设，互相试图推翻 |
| spec 打 `ready-for-agent` 之前 | 实现者（找歧义）、测试者（验收标准能不能在 SER8 上检查）、拆分评审（每个 issue 是否只做一件事） |

官方建议 3 到 5 个角色，视角不要重叠。

## 把常用角色固化成 agent 定义

反复用到的角色可以写成项目里 `.claude/agents/*.md` 的 agent 定义。之后启动时只要一句：

```text
Spawn a teammate named architect using the architect-reviewer agent type.
```

提示词能短很多，几次评审之间也更一致。这次的四个角色我固化成了 `growth-reviewer`、`economics-reviewer`、`architect-reviewer`、`ux-reviewer`。写定义时有两个和 agent teams 相关的细节：

- **不要用 `tools` 字段限制工具**：分屏模式下的 teammate 只得到 `tools` 里列出的工具，Claude Code 只给 in-process 的 teammate 额外加上 `SendMessage`。写了 `tools`，分屏的 teammate 就没法跟其他人发消息。只读改用 `disallowedTools: Edit, Write, NotebookEdit`
- **每个定义都要能单独使用**：分屏模式下，定义的正文会替换掉 teammate 的默认系统提示词，而且 `disallowedTools` 对分屏的 teammate 不生效。所以只读规则、两阶段流程、输出格式要在每个文件的正文里都写一遍

定义里只写不随需求变化的部分：视角、要读的资料、规则、输出格式。具体评审哪个 issue、要产出什么、队友是谁，仍然写在每次的提示词里。

## 小结

- agent teams 适合设计阶段：几个视角同时看一个需求，并且互相挑问题。写代码仍然交给无人值守的流水线
- 提示词写清楚比什么都重要，所以先用一个便宜的会话把它设计好
- 讨论结果不会自动保存，关掉团队之前要落到 issue 上
