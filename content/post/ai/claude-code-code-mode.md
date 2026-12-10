---
title: "Claude Code Code Mode: 用一段 JavaScript 完成多次工具调用"
author: "-"
date: 2026-12-10T07:15:28+08:00
lastmod: 2026-12-10T07:15:28+08:00
url: claude-code-code-mode
categories:
  - AI
tags:
  - claude-code
  - code-mode
  - remix
  - AI-assisted
---

这篇是 [Claude Code 使用笔记](./claude-code.md) 拆出来的一部分。

Code Mode 是 2026 年 11 月加入的实验功能，默认关闭，以后的版本里可能改动或去掉。官方文档：[Run tool calls from code with Code Mode](https://code.claude.com/docs/en/code-mode)。

平时 Claude 一次请求一个工具调用（`Bash`、`Read`、`Edit`），读完结果再决定下一步。开了 Code Mode 后，Claude 写一段 JavaScript，由 Claude Code 在会话里执行：一段代码里可以并行跑多条命令，把上一步的结果传给下一步，最后只把需要的部分返回给 Claude。中间结果不进上下文，这是它省 token 的来源。官方文档里的例子：

```javascript
const files = await $`rg -l "function retryPolicy" src`.text();
const target = files.trim().split("\n")[0];
await edit(target, "maxAttempts: 3", "maxAttempts: 5");
// The last expression is what Claude gets back
({ edited: target, tests: $`npm test -- retryPolicy`.nothrow() });
```

对话里看到的仍是各个工具调用（比如 edit 的 diff），看不到代码本身。按 `Ctrl+O` 打开 transcript 视图，展开 Code 行才能看到 JavaScript。

## 适合什么任务

官方建议在需要很多相关工具调用的任务上试：

- 同一种改动要改很多文件
- 搜索结果要先过滤，再给 Claude 读
- 几条互不依赖、可以同时跑的命令

官方文档没有给出省多少 token 的数字。网上流传的 80%～98% 都是第三方自测，跟任务关系很大；工具调用少、每一步都要看完整输出的任务基本省不了。

## 开启

条件：

- Claude Code v2.1.323 或更高，native build
- 模型是 Opus 5.5、Sonnet 5.5、Haiku 5.5 或 Fable 5.2；用 `--model` 时写全名（如 `claude-opus-5-5`），别用 `sonnet` 这种别名
- 在终端里跑交互式 `claude`
- 直连 Anthropic API 时不能配 `apiKeyHelper`；走网关或代理暂不支持（`HTTPS_PROXY` 可以保留）

```bash
# Try it in one session
CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1 claude
```

想每次都开，就把这个变量写进 `~/.claude/settings.json` 的 `env`。写在项目的 settings 里不生效，所以克隆来的仓库没法替你打开它。第一次会让你确认，开启成功后会话顶部显示：

```text
Code Mode (experimental) is on · this session can be resumed only with Code Mode on
```

关闭：删掉变量，或者设成 `0`。任何一处设了 `0`，其他地方设 `1` 也不生效；组织可以在 managed settings 里设 `0` 全员禁用，但不能强制开启。

## 限制

- 只支持终端里的交互式会话：`claude -p`（headless）、Agent SDK、VS Code 面板、桌面 App、云端会话都用不了。所以用 `claude -p` 搭的无人值守流水线目前用不上它
- 开了之后 Claude in Chrome、Remote Control、computer use 都不能用
- Code Mode 会话只能在 Code Mode 下恢复：`claude --continue` / `--resume` 时变量必须还是 `1`
- 不在后台跑的代码最多执行 10 分钟；后台代码最长 2 小时，前提是会话一开始就用 auto 或 `bypassPermissions` 模式启动
- subagent 定义了 `tools` 列表的，要加上 `REPL` 才会用 Code Mode

## 对权限和 hook 的影响

执行代码的工具叫 `REPL`，代码里的每次调用仍按原来的工具名（`Bash`、`Edit`、MCP 工具名）走 `deny`/`ask` 规则和 `PreToolUse` hook。变化在这几处：

- auto mode 的分类器审的是整段代码，不再逐个审工具调用。它看不到运行时才算出来的值（比如从搜索结果里取出的路径），必须管住的调用要靠规则或 hook
- hook 收到的命令可能被改写：在 `app` 目录里的 `git push` 会以 `cd 'app' && git push` 的形式到达。只匹配命令开头（如 `^git push`）的 hook 会漏掉它；[Claude Code 权限](./claude-code-permissions.md) 里那个 guard 脚本的正则也匹配 `;`、`&`、`|` 之后的命令，所以还能拦住
- hook 失败的处理不同：超时会被拒绝，但其他原因的失败（比如脚本找不到）默认会继续走权限检查，也就是可能照样执行。必须失败即拒绝的 hook，配置里加 `"onFailure": "block"`
- 想在执行前看一遍代码，加 `ask` 规则 `"REPL"`；想检查或脱敏代码的输出，用 matcher 为 `REPL` 的 `PostToolUse` hook
