---
title: "Claude Code Agent Teams: 多个 Claude Code 会话组队"
author: "-"
date: 2026-12-10T06:58:23+08:00
lastmod: 2026-12-11T12:02:46+08:00
ShowToc: true
TocOpen: true
UseHugoToc: true
url: claude-code-agent-teams
categories:
  - AI
tags:
  - claude-code
  - agent-teams
  - tmux
  - remix
  - AI-assisted
---
## Agent teams 是什么

Agent teams 是 Claude Code 的一个实验功能：一个会话当 lead（组长），再启动几个 teammate（组员）。每个 teammate 是一个独立的 Claude Code 实例，有自己的上下文窗口。它们之间可以直接发消息，还共用一个任务列表，可以自己认领任务。你也可以绕过 lead，直接跟某个 teammate 说话。

本文内容基于 2026-12 的官方文档 <https://code.claude.com/docs/en/agent-teams>，当时的 Claude Code 版本是 2.1.340。它还是实验功能，细节变化快，用之前以官方文档为准。

Claude Code 的总体笔记在 [Claude Code 使用笔记](./claude-code.md)，subagent 的定义方式见 [Claude Code Subagents](./claude-code-subagents.md)。我用 agent teams 评审需求的实际过程和定下来的工作流程，见 [Claude Code Agent Teams 实践：用多角色团队评审需求](./claude-code-agent-teams-design-review.md)。

## 和 subagent 的区别

两者都能把工作并行出去，区别在于结果怎么回来、成员之间能不能交流：

| | Subagent | Agent team |
| --- | --- | --- |
| 上下文 | 独立上下文，结果交回调用方 | 独立上下文，完全独立运行 |
| 通信 | 只把结果交回主会话 | teammate 之间直接发消息 |
| 协调 | 主会话安排所有工作 | 通过消息和共享任务列表自己协调 |
| 适合 | 只关心结果的聚焦任务 | 需要讨论、互相质疑的工作 |
| token | 较少，结果被压缩后带回 | 较多，每个 teammate 都是一个完整实例 |

简单说：subagent 是"派人去查，回来汇报"；agent team 是"几个人一起开会，互相挑刺"。

## 开启

默认关闭。打开方式是设置环境变量 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`，有两种写法。

只在这一次会话里试：

```bash
CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1 claude
```

长期打开，写进 `~/.claude/settings.json`：

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

打开后要注意两点。

第一，开关打开并不等于每个会话都在组队。会话照常是一个普通的交互式会话，只有 lead 启动 teammate 时才组成团队。

第二，会出现"没让它组队它也组队"的情况。Claude 调用 Agent 工具委派子任务时，有时会自己给 subagent 起一个名字，方便之后给它发消息。开关打开时，带名字的 subagent 会作为 teammate 启动，而且不会先问你。这个名字是 Claude 自己决定的，用户没法逐次控制。如果平时不想要这种行为，就别在 `settings.json` 里长期打开，想体验时用上面那种只对一次会话生效的写法；或者在 `settings.json` 里把值改成 `"0"`，保存后立即生效，不用开新会话。

## 只能在交互式会话里用

官方文档写明：在 `claude -p` 的非交互模式里（包括 Agent SDK），Claude 不会启动 teammate，带名字的 subagent 也只按普通 subagent 跑。

所以 agent teams 只适合人坐在终端前的场景。我在 SER8 上跑的无人值守流水线用不上它，原因见 [AFK agent](./afk-agent-github-issues.md) 里"Claude Code 的 agent teams 用不上"一节。

## 启动一个团队

用自然语言告诉 lead 要几个 teammate、各自负责什么：

```text
Spawn three teammates to review PR #142 from different angles:
one on correctness, one on test coverage, one playing devil's advocate.
Use Sonnet for each teammate.
```

也可以复用已经定义好的 subagent。注意分屏模式下，定义里的 `tools` 字段会让 teammate 拿不到 `SendMessage`，细节见实践那篇：

```text
Spawn a teammate using the security-reviewer agent type to audit the auth module.
```

几点经验（来自官方文档）：

- teammate 会加载 CLAUDE.md、AGENTS.md、MCP 和 skills，但看不到 lead 的对话历史。spawn 时要把任务背景写完整
- 在 spawn 指令里给每个 teammate 起好名字，之后好点名
- 先从 3 到 5 个 teammate 开始，三个专注的往往比五个分散的效果好
- lead 有时会自己动手干活，不等 teammate。看到这种情况就告诉它 `Wait for your teammates to complete their tasks before proceeding`

## 操作 teammate

默认的 in-process 模式下，teammate 显示在输入框下方的 agent 面板里：

| 按键 | 作用 |
| --- | --- |
| `↑` / `↓` | 选中一个 teammate |
| `Enter` | 打开它的对话记录，输入的文字发给它 |
| `Esc` | 取消选中；在对话记录里按会打断它当前这一轮 |
| `x` | 停掉选中的 teammate |
| `Ctrl+T` | 显示或隐藏共享任务列表 |
| `Shift+Tab` | 在 teammate 的视图里切换它的权限模式 |

查看某个 teammate 时，普通文字和 skill 发给这个 teammate，内置命令（如 `/compact`、`/clear`）仍然作用于 lead，并且会先让你确认。

结束时点名让它退出：

```text
Ask the reviewer teammate to shut down.
```

lead 会话正常退出时，`~/.claude/teams/<team-name>/` 下的团队配置会被删掉；任务列表在 `~/.claude/tasks/<team-name>/`，按 `cleanupPeriodDays` 清理。

## 显示方式：in-process 和分屏

有两种显示方式：

- **in-process**（默认）：所有 teammate 都在当前终端里跑，用 agent 面板切换着看。任何终端都能用，包括 kitty
- **分屏**：每个 teammate 一个 pane，所有人的输出同时可见，点进哪个 pane 就跟哪个 teammate 说话。只支持 tmux，或者装了 `it2` CLI 并打开 Python API 的 iTerm2

所以 tmux 不是必需的。它只解决一个问题：同时看到所有 teammate 的输出。in-process 模式下同一时间只能看一个 teammate 的对话记录，要靠方向键切换；teammate 多、想盯着它们讨论时，分屏更直观。

kitty 自己也能分屏，但 Claude Code 不会去控制 kitty 的窗口，分屏模式只认 tmux 和 iTerm2。在 kitty 里想要分屏，就在 kitty 里先开 tmux，再在 tmux 里运行 `claude`。tmux 和 kitty 的区别见 [tmux](../cs/tmux.md)。

分屏的配置是 `settings.json` 里的 `teammateMode`：

```json
{
  "teammateMode": "auto"
}
```

| 值 | 行为 |
| --- | --- |
| 不设置 | in-process |
| `"auto"` | 在 tmux 或 iTerm2 里运行时分屏，其他终端里 in-process |
| `"tmux"` | 始终用 tmux。lead 不在 tmux 里时，pane 开在一个单独的 tmux session 里，用提示里 `View teammates` 那行命令到另一个终端 attach 上去看 |
| `"iterm2"` | 用 iTerm2 自己的 pane，要求 lead 在 iTerm2 里且装好 `it2` |

也可以只对一次会话生效：`claude --teammate-mode auto`（实验性参数，`claude --help` 里看不到）。

lead 不在 tmux 里时，teammate 的 pane 在一个单独 tmux server 上的 `claude-swarm` session 里。lead 退出后如果还有残留，按 lead 的进程号清理：

```bash
# list tmux sockets; look for claude-swarm-<lead-pid>
ls "${TMUX_TMPDIR:-/tmp}/tmux-$(id -u)/"

# kill the leftover session
tmux -L claude-swarm-<lead-pid> kill-session -t claude-swarm
```

## 权限

- teammate 启动时继承 lead 当时的权限模式，不能在 spawn 时单独指定。lead 开着 `--dangerously-skip-permissions`，teammate 也一样
- lead 是 `dontAsk` 模式时，teammate 以 Manual 模式启动，权限请求会冒泡到 lead 等人批准
- `--allowedTools` 不会传给分屏模式下的 teammate，要预先放行就写在 `--settings` 的 `permissions.allow` 里

## 适合什么任务

官方文档列出的典型场景：

- **研究和评审**：几个 teammate 同时看问题的不同方面，然后互相质疑对方的结论
- **新模块或新功能**：每个 teammate 负责互不重叠的一块
- **用对立假设排查 bug**：每个 teammate 验证一个假设，并试图推翻别人的假设。一个人顺序排查容易被第一个想到的假设带偏
- **跨层改动**：前端、后端、测试各由一个 teammate 负责

结合我的工作方式：

- **评审 PR**：一个看正确性，一个看测试覆盖，一个专门唱反调。官方也建议第一次用 agent teams 先做这类不写代码的任务
- **评审 ADR 或 spec**：设计阶段同样适合。比如让一个 teammate 站在实现者角度找歧义，一个找漏掉的边界情况，一个专门反对这个方案，最后由 lead 汇总。这种"互相挑刺"正是 agent teams 比 subagent 多出来的能力
- **不适合**：顺序执行的任务、多人要改同一个文件、依赖很多的任务。这些用单个会话或 subagent 更合适

## 和 SER8 上的多厂商评审比较

SER8 上的 baton 流水线也是一个 agent 一个独立实例，所以"每个实例都有自己的上下文、都要单独花 token"这一点是一样的。不同之处：

| | SER8 多厂商评审 | Claude Code agent teams |
| --- | --- | --- |
| 运行方式 | 无人值守，按 issue 和 PR 触发 | 交互式，人在终端前 |
| 模型 | 不同厂商（Codex、Cursor 等） | 都是 Claude，可以选不同的 Claude 模型 |
| 额度 | 分摊在不同厂商的订阅上 | 全部算在同一个 Claude 订阅上，而且是同时消耗 |
| 实例之间 | 互相看不到，靠 PR 评论串起来 | 直接发消息、讨论，lead 协调和汇总也要花 token |
| 盲点 | 不同厂商的模型盲点不同 | 同一家模型，盲点更可能相同 |

所以 token 的花法类似，但 agent teams 的消耗集中在 Claude 一个额度上，再加上成员之间来回讨论的开销。跨厂商评审的理由见 [多厂商 agent 评审](./multi-vendor-agent-review.md)。

## 为什么默认不打开

官方文档把它标成 experimental，默认关闭，并列了已知限制：

- `/resume` 和 `/rewind` 恢复不了 in-process 的 teammate，恢复会话后 lead 可能给已经不存在的 teammate 发消息
- 任务状态可能滞后，teammate 做完了却没标完成，挡住依赖它的任务
- 退出比较慢，teammate 要做完当前这一步才会停
- 一个会话只能有一个团队，不能嵌套，lead 不能换人
- in-process 的 teammate 不能在后台跑 subagent
- 分屏只支持 tmux 和 iTerm2

另外两个因素也让它不适合默认打开：token 消耗随 teammate 数量线性增长；以及上面说的，Claude 给 subagent 起名字就会自动组队，不提示用户。

Anthropic 没有公开说明内部有多少人在用，也没有给出转正的时间表。有第三方文章提到发布时的定位是 research preview。

## 维护记录

| 时间 | 修改内容 | 原因 |
| ---- | -------- | ---- |
| 2026-12-11 | 开头链接到实践文章；复用 subagent 定义处提醒 `tools` 字段的影响 | 新写了 agent teams 评审需求的实践记录 |
