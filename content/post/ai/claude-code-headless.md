---
title: "Claude Code Headless: 非交互模式与无人值守登录"
author: "-"
date: 2026-12-10T07:15:28+08:00
lastmod: 2026-12-10T07:15:28+08:00
ShowToc: true
TocOpen: true
UseHugoToc: true
url: claude-code-headless
categories:
  - AI
tags:
  - claude-code
  - headless
  - ci
  - remix
  - AI-assisted
---

给任意 `claude` 命令加上 `-p`（或 `--print`）参数，就能把它变成非交互模式：跑一次 agent loop，打印结果，然后退出，不进入交互式 UI。适合脚本、CI/CD、构建流程里调用。

```bash
claude -p "What does the auth module do?"
```

这篇是 [Claude Code 使用笔记](./claude-code.md) 拆出来的一部分。

## --bare：跳过本地配置，加快启动

默认情况下 `claude -p` 会加载和交互式会话一样多的上下文：项目里的 hooks、skills、plugins、MCP servers、auto memory、`CLAUDE.md` 全部自动发现并加载。加上 `--bare` 可以跳过这些自动发现，只用显式传入的参数，启动更快，而且在不同机器上结果一致（不会因为某个人 `~/.claude` 里配的 hook 而跑出不同结果）。CI 和脚本场景推荐总是加 `--bare`。

```bash
claude --bare -p "Summarize this file" --allowedTools "Read"
```

bare 模式下默认只有 Bash、文件读、文件写权限，也跳过 OAuth/keychain 认证，需要用 `ANTHROPIC_API_KEY` 或 `--settings` 里的 `apiKeyHelper`。想额外加载系统提示、settings、MCP、自定义 agent、plugin，用对应的 `--append-system-prompt`、`--settings`、`--mcp-config`、`--agents`、`--plugin-dir` 参数显式传入。

## 管道输入输出

非交互模式会读 stdin，可以像普通命令行工具一样管道进出：

```bash
cat build-error.txt | claude -p '简要说明这个构建错误的根因' > output.txt
```

用在 `package.json` 脚本里做项目专属 lint/review 也很自然：

```json
{
  "scripts": {
    "lint:claude": "git diff main | claude -p \"you are a typo linter. for each typo in this diff, report filename:line on one line and the issue on the next. return nothing else.\""
  }
}
```

## 结构化输出：--output-format

| 值 | 说明 |
| ---- | ---- |
| `text`（默认） | 纯文本 |
| `json` | 结构化 JSON，含 `result`、`session_id`、`total_cost_usd` 等元数据 |
| `stream-json` | 按行输出的 JSON 事件流，配合 `--verbose --include-partial-messages` 可实现逐 token 流式输出 |

```bash
claude -p "Summarize this project" --output-format json | jq -r '.result'
```

想让输出严格符合某个 JSON Schema，加 `--json-schema`，结果会放在 `structured_output` 字段：

```bash
claude -p "Extract the main function names from auth.py" \
  --output-format json \
  --json-schema '{"type":"object","properties":{"functions":{"type":"array","items":{"type":"string"}}},"required":["functions"]}'
```

## 自动放行工具：--allowedTools / --permission-mode

交互模式下工具调用会弹窗确认，headless 模式没有人盯着，需要提前放行，否则遇到未授权的工具调用会直接中止：

```bash
claude -p "Run the test suite and fix any failures" \
  --allowedTools "Bash,Read,Edit"
```

也可以用 `--permission-mode` 设置整个会话的基线：`acceptEdits` 允许写文件和 `mkdir`/`mv`/`cp` 等常见文件操作；`dontAsk` 则拒绝一切不在 `permissions.allow` 规则里的操作，适合锁死权限的 CI 场景。各个模式的区别见 [Claude Code 权限](./claude-code-permissions.md)。

`--allowedTools` 支持前缀匹配，常用来只放行特定 git 子命令：

```bash
claude -p "Look at my staged changes and create an appropriate commit" \
  --allowedTools "Bash(git diff *),Bash(git log *),Bash(git status *),Bash(git commit *)"
```

## 延续对话：--continue / --resume

```bash
claude -p "Review this codebase for performance issues"
claude -p "Now focus on the database queries" --continue

# 并行跑多个会话时，用 session id 精确恢复某一个
session_id=$(claude -p "Start a review" --output-format json | jq -r '.session_id')
claude -p "Continue that review" --resume "$session_id"
```

`--continue` 接续最近一次会话，`--resume <session_id>` 接续指定会话；session id 的查找范围是当前项目目录（含 git worktree），需要在同一目录下执行。

## Ralph 循环

用 bash 反复调用 `claude -p`，每轮都是全新的上下文，靠需求文件和进度文件保存跨轮状态。写法和设计要点见 [Loop Engineering](./loop-engineering.md) 的「Headless 模式与 Ralph 循环」一节。

## 典型用途

- CI/CD 流水线：跑测试、修 lint、生成 PR review
- 构建脚本里当项目专属 linter/reviewer 用
- 批量/并行跑多个独立任务，用 JSON 输出做后续解析

## 无人值守机器上的登录：claude setup-token

`claude auth login`（会话里的 `/login`）是交互式浏览器登录，凭证存在本机：macOS 存 Keychain，Linux 存 `~/.claude/.credentials.json`（权限 0600）。这种登录有到期日，用 Claude Code 不会延长它，到期后要再跑一次 `/login`。在服务器上跑 `claude -p` 时，到期前会看到这样的提示：

```text
Warning: this sign-in can end at any time from now until 2026-11-25. Renewing it does not move that date. Run claude auth login now, or use claude setup-token for unattended jobs.
```

`claude setup-token` 是官方给 CI、脚本、无人值守服务器准备的方式：

- 走和 `/login` 一样的浏览器授权，批准后在终端打印一个**有效期一年**的 OAuth token
- 它**不保存**这个 token，要自己复制下来，放进 `CLAUDE_CODE_OAUTH_TOKEN` 环境变量
- 需要 Pro、Max、Ultra、Team 或 Enterprise 订阅，用量算在订阅里，不走 API 计费
- 只能发模型请求：不能建立 Remote Control 会话，也拿不到 claude.ai 上配置的 connectors；本地配置的 MCP server 照常可用

```bash
# Run once on a machine with a browser; the token is printed, not saved
claude setup-token

# On the headless machine (keep the value in a secret store, not in shell history)
export CLAUDE_CODE_OAUTH_TOKEN="$(rbw get claude/setup-token)"
claude -p "Reply with OK"

# Check which login is in use and when it ends (v2.1.318+)
claude auth status --text
```

几个要注意的地方：

- **优先级**：`ANTHROPIC_AUTH_TOKEN`、`ANTHROPIC_API_KEY`、`apiKeyHelper` 都排在 `CLAUDE_CODE_OAUTH_TOKEN` 前面；`-p` 模式下只要设了 `ANTHROPIC_API_KEY` 就一定用它，改走 API 计费。用 setup-token 时确认这几个变量没设。`/login` 存下的订阅登录排在最后。
- **`--bare` 不读这个变量**：`--bare` 模式不读 OAuth 凭证和 Keychain，只能用 `ANTHROPIC_API_KEY` 或 `apiKeyHelper`。官方说 `--bare` 以后会变成 `-p` 的默认行为，到时候脚本要显式处理。
- **token 绑定个人订阅**：它属于运行 `setup-token` 的那个人的订阅。多人共享、组织级的 CI secret，官方建议用 API key 或 workload identity federation。
- **撤销**：文档没写怎么撤销或列出 setup-token；GitHub Actions 文档还提到删掉 secret 不会让里面的凭证失效。当密码一样保管，不要提交进 git。
- **GitHub Actions**：存成仓库 secret `CLAUDE_CODE_OAUTH_TOKEN`，在 `anthropics/claude-code-action@v1` 里写 `claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}`；`/install-github-app` 可以替你创建这个 secret。

Codex、Cursor、Antigravity 的无人值守登录方式对比见 [Coding Agent Headless Auth](./coding-agent-headless-auth.md)。

参考：[Authentication](https://code.claude.com/docs/en/authentication)、[GitHub Actions](https://code.claude.com/docs/en/github-actions)、[Headless](https://code.claude.com/docs/en/headless)
