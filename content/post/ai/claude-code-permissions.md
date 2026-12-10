---
title: "Claude Code Permissions: 权限模式、auto mode、Hooks 与 settings 分层"
author: "-"
date: 2026-12-10T07:15:28+08:00
lastmod: 2026-12-10T07:15:28+08:00
ShowToc: true
TocOpen: true
UseHugoToc: true
url: claude-code-permissions
categories:
  - AI
tags:
  - claude-code
  - permissions
  - hooks
  - auto-mode
  - remix
  - AI-assisted
---

这篇是 [Claude Code 使用笔记](./claude-code.md) 拆出来的一部分。Claude Code 每次调用工具前怎么决定放行还是拒绝：权限模式、auto mode 的分类器、PreToolUse hook，以及交互和无人值守两套配置怎么分开。

## 权限模式（--permission-mode）

Claude Code 每次调用工具（跑命令、改文件、联网）前都要过一道权限检查。权限模式决定「没有规则明确说可以或不可以」的那些调用怎么处理。启动时用 `--permission-mode <mode>` 指定，交互会话里也可以按 Shift+Tab 切换。以 2.1.301 版本的 `claude --help` 为准，可选值有：

| 模式 | 没有匹配规则时 | 适合 |
| ---- | ---- | ---- |
| `manual` | 弹窗问人（即通常说的默认模式） | 日常交互 |
| `acceptEdits` | 自动允许改文件和 `mkdir`/`mv`/`cp` 等文件操作，其余照常问 | 信任它改代码，但命令还想过目 |
| `plan` | 只读，只能调研和出方案，不能改 | 先讨论方案再动手 |
| `auto` | 由一个安全分类器判断风险，低风险直接放行，高风险拒绝（详见下文「auto mode 详解」） | 有人在旁边、但不想频繁点确认 |
| `dontAsk` | **直接拒绝**，不弹窗 | 无人值守：只有 `permissions.allow` 里列出的操作能执行 |
| `bypassPermissions` | 全部放行（等同 `--dangerously-skip-permissions`） | 只在一次性沙箱/容器里用 |

几个要点：

- 规则的优先级是 **deny > ask > allow**。`deny` 里写了的，哪怕 `allow` 里也有，照样拒绝。
- `dontAsk` 和无人值守最搭：遇到白名单以外的操作，Claude 只是收到「被拒绝」，会换别的办法或停下汇报，**不会卡住等人点允许**。
- headless 模式（`-p`）下还有一个 `--permission-prompts none`：任何本来要弹窗的地方都直接拒绝。和 `dontAsk` 一起用是双保险。
- 规则写在 settings 的 `permissions` 里，Bash 规则按命令前缀匹配，复合命令（`a && b`）会拆开逐段检查：

```json
{
  "permissions": {
    "allow": ["Read", "Edit", "Bash(git *)", "Bash(go test *)", "Bash(pnpm *)"],
    "deny":  ["Bash(git tag *)", "Bash(gh release *)", "Bash(kubectl *)"]
  }
}
```

### auto mode 详解

auto mode 的思路是：**不再逐个问你，而是让另一个模型（安全分类器）在每个动作执行前审一遍**。它会拦下超出你请求范围的操作、针对陌生基础设施的操作，以及看起来是被 Claude 读到的恶意内容（prompt injection）驱动的操作。官方原话也提醒了：auto mode 减少了确认弹窗，但**不保证安全**。

官方文档：<https://code.claude.com/docs/en/permission-modes>、<https://code.claude.com/docs/en/auto-mode>

#### 一个动作是怎么被判定的

1. 先看 `permissions` 里的 allow / ask / deny 规则。deny 直接拒绝，ask 照样弹窗（即使在 auto mode 下）
2. 只读操作、工作目录里的文件编辑直接放行
3. 其余的交给分类器判断
4. 被拦下时，Claude 会收到拒绝原因（通常是一个策略名，比如 `[Destructive or Unwanted Actions]`），然后可以换别的办法

分类器看到的是：你的消息、Claude 的工具调用（文件读取、搜索这类只读查询除外）、`CLAUDE.md` 的内容。**工具返回的结果会被剥掉**，这样网页、文件里的恶意内容就没法直接「说服」分类器。它只信任工作目录和会话启动时已配置的 git remote。

#### 默认拦什么、放什么

| 默认拦下 | 默认放行 |
| ---- | ---- |
| 下载并执行代码，比如 `curl \| bash` | 工作目录里的本地文件操作 |
| 把敏感数据发往外部、把密钥推出仓库 | 安装项目里已声明的依赖 |
| 生产部署、数据库迁移 | 只读的 HTTP 请求 |
| force push、`git reset --hard`、`git clean -fd` 等丢弃改动的操作 | push 到当前仓库的分支（包括默认分支，但 `production`、`gh-pages` 这类像部署目标的分支除外） |
| `terraform destroy` 之类的销毁操作、删除已有文件 | |
| 合并未经批准的 PR、关掉 CI 检查 | |

#### 开启方式

- **交互模式**：新版本（v2.1.283 起）交互式终端和 VS Code 会话默认就从 auto mode 开始。按 Shift+Tab 切换：在 `auto` 下按一次切到 `default`，之后按 `default` → `acceptEdits` → `plan` 循环
- **命令行**：`claude --permission-mode auto`
- **设置默认值**：`permissions.defaultMode: "auto"` 只能写在 `~/.claude/settings.json`；写在项目的 `.claude/settings.json` 或 `settings.local.json` 里**不生效**（防止仓库替你打开 auto mode）
- **headless**：`claude -p` 默认是手动模式，要显式加 `--permission-mode auto`
- 需要较新的模型，旧模型不支持；Team / Enterprise 管理员可以在托管设置里用 `permissions.disableAutoMode` 关掉

#### 被拦下之后

- 界面会弹通知，`/permissions` 的 **Recently blocked** 里能看到。按 `r` 批准后 Claude 可以重试，但这**不会**新增一条权限规则，重试时还会重新过一次检查
- **连续被拦 3 次，或一个会话累计被拦 20 次**，auto mode 暂停，回到逐个弹窗确认；你批准一次后恢复。这两个阈值不能改
- headless 模式下没有弹窗可以退回：被拦的动作就不执行，Claude 继续干别的，不会中止整个运行
- 分类器模型不可用时，所有需要检查的动作都会被拒绝

#### 自定义

- 用 `permissions.allow` / `ask` / `deny` 规则做硬性约束，deny 在分类器之前生效
- 用 settings 里的 `autoMode` 块，以**自然语言**告诉分类器你的环境：`environment`（比如「`*.internal.example.com` 是我们自己的服务」）、`allow`、`soft_deny`、`hard_deny`。每个列表里要带上 `"$defaults"`，否则会覆盖掉内置规则。`autoMode` 同样只从用户级设置、托管设置或 `--settings` 读取，项目级设置里写了也不生效
- 工具：`claude auto-mode defaults` 看内置规则，`/auto-mode-setup` 帮你起草配置，`/permissions` 里有 **Auto mode** 标签页

#### 费用

走 API、Bedrock、Vertex、Foundry 或 Enterprise 计划时，分类器调用的 token 计入你的用量；每次检查也会多一次往返延迟。

#### auto mode 和其他模式怎么选

- 有人在旁边、想少点确认：`auto`
- 无人值守、白名单之外一律拒绝：`dontAsk` + `permissions.allow`，行为完全可预测
- 想让 `/goal` 自己跑完：`auto` + `/goal`（auto mode 去掉每次工具调用的确认，`/goal` 去掉每一轮的确认）
- `bypassPermissions` 只在隔离的容器、虚拟机里用

## Hooks：在工具调用前后插入自己的脚本

Hook 是 Claude Code 在特定事件发生时**由 harness 执行**的命令（不是让模型「记住」规则，而是确定性地每次都跑）。常用事件：

| 事件 | 时机 | 典型用途 |
| ---- | ---- | ---- |
| `PreToolUse` | 工具调用执行**之前** | 拦截危险命令、限制可写目录 |
| `PostToolUse` | 工具调用成功之后 | 改完文件自动跑 formatter/lint |
| `UserPromptSubmit` | 用户提交 prompt 时 | 注入上下文、过滤输入 |
| `Stop` | Claude 准备结束这一轮时 | 跑测试，不通过就让它继续（见 [Loop Engineering](./loop-engineering.md) 的 Stop Hook 一节） |
| `SessionStart` / `SessionEnd` | 会话开始/结束 | 加载环境、清理 |
| `Notification` | 需要人关注时 | 转发到手机通知 |

### PreToolUse 怎么工作

1. Claude 决定调用某个工具，比如 `Bash` 执行 `git tag v1.0.0`
2. harness 把这次调用以 JSON 形式从 stdin 传给 hook 脚本，主要字段有 `tool_name`、`tool_input`（Bash 是 `command`，Edit/Write 是 `file_path`）、`cwd`、`session_id`
3. 脚本自己判断，然后：
   - 什么都不输出、exit 0：不表态，交给正常的权限规则
   - 输出 `permissionDecision: "deny"`：拒绝，`permissionDecisionReason` 会作为错误信息返回给 Claude
   - 输出 `"allow"` / `"ask"`：直接放行 / 强制弹窗问人
   - 或者 exit 2：拒绝，stderr 内容反馈给 Claude

配置写在 settings 里，`matcher` 是匹配工具名的正则：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash|Edit|Write",
        "hooks": [{ "type": "command", "command": "$HOME/bin/guard.sh" }]
      }
    ]
  }
}
```

一个最小的 guard 脚本：

```bash
#!/bin/zsh
# Deny git tags; stay silent (no opinion) for everything else.
input=$(cat)
[[ $(jq -r '.tool_name' <<<"$input") == Bash ]] || exit 0
cmd=$(jq -r '.tool_input.command' <<<"$input")
if print -r -- "$cmd" | grep -qE '(^|[;&|])[[:space:]]*git[[:space:]]+tag\b'; then
  jq -n '{hookSpecificOutput: {hookEventName: "PreToolUse",
          permissionDecision: "deny",
          permissionDecisionReason: "no git tags: v* deploys production"}}'
fi
exit 0
```

实测在 `claude -p` 里，Claude 收到的是 `PreToolUse:Bash hook error: <你的 reason>`，它会说明被拒并停止重试。

### permissions 规则和 PreToolUse 的分工

- **permissions 规则**：声明式、按前缀匹配，适合「哪些命令能用」的白名单/黑名单。
- **PreToolUse hook**：可以写任意逻辑，适合规则表达不了的情况，比如「`git push` 可以，但不能推 tag、不能推 main、不能 force」，「只能写某个 worktree 里的文件」，「只在某个环境变量存在时才生效」。
- 两者都只看命令字符串，不是沙箱。`pnpm test` 跑的脚本、`node -e` 里的代码它们都看不到。真正的底线要放在系统外面：GitHub 分支保护、独立账号、容器或单独的机器。

## 没有 profile，用 settings 分层代替

Claude Code 没有「切换 profile」这样的命名概念，但 settings 本身是分层合并的，加上几个启动参数，就能做出「有人在时宽松、无人值守时收紧」的两套配置。

settings 的来源和优先级（高的覆盖低的，permissions 规则则合并起来一起生效）：

1. 企业托管策略（managed settings，个人一般没有）
2. 命令行参数，包括 `--settings <file>`
3. 项目本地 `.claude/settings.local.json`（不进 git，个人在这个项目里点过的「总是允许」都在这）
4. 项目共享 `.claude/settings.json`（进 git）
5. 用户级 `~/.claude/settings.json`

做法是：**交互用默认配置，无人值守的 agent 用一条固定的启动命令**：

```bash
# Unattended "profile": only user settings + an agent-specific file, nothing else.
ENX_AGENT=1 claude -p "$prompt" \
  --setting-sources user \
  --settings ~/.local/share/enx-agent/settings.json \
  --permission-mode dontAsk \
  --permission-prompts none
```

- `--setting-sources user` 只加载用户级配置，不读项目的 `settings.json` / `settings.local.json`。这一点很重要：你在交互时点过的「总是允许 `kubectl *`」都存在 `settings.local.json` 里，不排除掉的话无人值守的 agent 会继承这些权限。
- `--settings` 传入 agent 专用的白名单和 hook。
- hook 脚本里检查 `ENX_AGENT` 这类环境变量，可以让同一个脚本只在 agent 模式下生效。
- 把这条命令写成 shell 脚本或 alias，就相当于一个「agent profile」；交互时照常敲 `claude`，什么限制都不带。

无人值守 agent 的完整搭建过程见 [让 Claude Code 自主处理 GitHub Issue](./afk-agent-github-issues.md)。
