---
title: Claude Code 使用笔记
author: "-"
date: 2026-04-20T12:54:03+08:00
lastmod: 2026-12-11T12:02:46+08:00
ShowToc: true
TocOpen: true
UseHugoToc: true
url: claude-code
categories:
  - AI
tags:
  - claude-code
  - remix
  - AI-assisted
---
## 相关文章

这篇是 Claude Code 的总笔记，只留安装、指令文件、多目录、transcript 和踩坑记录。其他主题单独成文：

- 功能
  - [Claude Code Subagents](./claude-code-subagents.md)：子代理的定义、作用范围和调用方式
  - [Claude Code Agent Teams](./claude-code-agent-teams.md)：多个 Claude Code 会话组队，lead 加 teammate
    - [Agent Teams 实践：用多角色团队评审需求](./claude-code-agent-teams-design-review.md)：角色设计、先设计提示词再启动团队的流程
  - [Claude Code Code Mode](./claude-code-code-mode.md)：用一段 JavaScript 完成多次工具调用
  - [CLAUDE.md vs Memory](./claude-md-vs-memory.md)：规则和事实分开放
  - [Playwright e2e、Playwright MCP、Claude in Chrome](./playwright-e2e-mcp-claude-in-chrome.md)：三种浏览器自动化的分工
- 权限与自动化
  - [Claude Code Permissions](./claude-code-permissions.md)：权限模式、auto mode、Hooks、settings 分层
  - [Claude Code Headless](./claude-code-headless.md)：`claude -p` 非交互模式、`claude setup-token` 登录
  - [Loop Engineering](./loop-engineering.md)：`/goal`、`/loop`、Ralph 循环、Stop Hook
- 账号与登录
  - [cc-switch](./cc-switch.md)：多账号切换（已不再使用）
  - [Coding Agent Headless Auth](./coding-agent-headless-auth.md)：几家 coding agent 的无人值守登录对比
- 无人值守与多 agent 协作
  - [AFK Agent](./afk-agent-github-issues.md)：让 Claude Code 自主处理 GitHub Issue
  - [Multi-Vendor Agent Review](./multi-vendor-agent-review.md)：写、审、修交给不同厂商
  - [Graph Engineering：纯 Claude Code 实现](./graph-engineering-claude-code.md)

## 安装 Claude Code

```bash
# macOS 用 brew 安装（推荐）
brew install --cask claude-code

# 或安装最新版
brew install --cask claude-code@latest

# 用 npm 安装
npm install -g @anthropic-ai/claude-code
```

以前用 cc-switch 切换多个账号，现在已不再使用，相关内容移到了 [cc-switch：Claude Code 多账号切换](./cc-switch.md)。

## claude command

```bash
claude whoami
claude chat --prompt "你当前是哪个模型？请给出模型名称。"

export ANTHROPIC_BASE_URL=http://127.0.0.1:4141 && \
export ANTHROPIC_AUTH_TOKEN=sk-ant-api03-bridging-locally-format-check-passed-xxxxxxxxxxxx && \
claude
```

## CLAUDE.md 与 AGENTS.md

不同 AI 编程工具各自识别不同的项目指令文件：

| 工具 | 识别的指令文件 |
| --- | --- |
| VS Code Copilot | `AGENTS.md`、`.github/copilot-instructions.md` |
| Claude Code CLI | `CLAUDE.md`、`.claude/CLAUDE.md`、`CLAUDE.local.md`；v2.1.277 起也直接读 `AGENTS.md` |
| OpenAI Codex CLI | `AGENTS.md` |

官方文档：<https://code.claude.com/docs/en/memory>

`CLAUDE.md` 和 auto memory 分别该放什么，见 [CLAUDE.md vs Memory](./claude-md-vs-memory.md)。

### Claude Code 什么时候读 AGENTS.md

从 v2.1.277 起，Claude Code 可以**直接加载 `AGENTS.md`**，不再需要 `CLAUDE.md`、软链接或 import。但默认是**二选一**，不是合并：

| 仓库里有什么（工作目录及其上级目录） | 默认加载 |
| ---- | ---- |
| 只有 `AGENTS.md` | 所有 `AGENTS.md` 和 `.claude/AGENTS.md` |
| `AGENTS.md` + `CLAUDE.md`（或 `.claude/CLAUDE.md`、`CLAUDE.local.md`） | **只读 `CLAUDE.md`**，`AGENTS.md` 被忽略 |

几个细节：

- 会话启动时加载工作目录及所有上级目录里的 `AGENTS.md`；子目录里的 `AGENTS.md` 在 Claude 用 Read 工具打开那个目录下的文件时才加载（前提是该子目录没有自己的 `CLAUDE.md`）
- `AGENTS.md` 里同样支持 `@path` import，规则和 `CLAUDE.md` 一样（相对路径从当前文件算起，最多嵌套 4 层）
- `AGENTS.local.md`、`AGENTS.override.md` 和 `.agents/` 目录下的文件**不会**加载
- 坑：一个项目本来靠 `AGENTS.md` 工作，你又加了个 `CLAUDE.local.md` 放个人配置，`AGENTS.md` 就不读了
- 早期版本有些例外：v2.1.281 之前，部分会话（比如走 Amazon Bedrock、关闭遥测）只读 `CLAUDE.md`；v2.1.280 之前，`/memory`、`/context` 里看不到直接加载的 `AGENTS.md`

### 用 /config 调整加载策略

`/config` 里的 **Project instructions** 有四个取值：

| 值 | 行为 |
| ---- | ---- |
| `claude-md-or-agents-md`（默认） | 有 `CLAUDE.md` 就只读 `CLAUDE.md`，没有就读 `AGENTS.md` |
| `claude-md-and-agents-md` | 两个都读，每个目录先 `CLAUDE.md` 后 `AGENTS.md` |
| `claude-md` | 只读 `CLAUDE.md`（旧行为） |
| `managed-only` | 只读托管策略的指令文件 |

这个设置也可以写进 `~/.claude/settings.json`（`pluginConfigs` → `cc-plugin-agents-md@builtin` → `options.instructionFiles`），但只有用户级设置、`--settings` 文件或托管设置里的这一项会生效，写在项目级 settings 里会被忽略。

### 同时使用多个工具的方案

现在多数情况下**只放一个 `AGENTS.md` 就够了**，Claude Code、Copilot、Codex 都能读到。

需要给 Claude 加专属内容时，用 `CLAUDE.md` + import（以 `AGENTS.md` 为主文件）：

```markdown
@AGENTS.md

<!-- Claude Code-only additions go below -->
```

一旦有了 `CLAUDE.md`，默认就不再直接读 `AGENTS.md`，所以第一行的 `@AGENTS.md` 不能省。这种写法也不会导致 `AGENTS.md` 被读两遍。设成 `claude-md`，或者会话本身读不了 `AGENTS.md` 时，也用这个写法。

**软链接**（`ln -s AGENTS.md CLAUDE.md`）也能用，但 Claude Code 的 Edit/Write 工具拒绝透过软链接写文件，让 Claude 改规则时会碰壁；Windows 上更推荐 import。

旧版本只放 `AGENTS.md`、规则被静默忽略的经历，见文末「踩坑记录」。

## 常见错误

### model_max_prompt_tokens_exceeded

```text
API Error: 400 {"error":{"code":"model_max_prompt_tokens_exceeded","message":"prompt token count of 133252 exceeds the limit of 128000"}}
```

**原因：** 当前对话的上下文（prompt）超过了模型的最大 token 限制。

Claude 原生 API 的上下文窗口为 **200k tokens**（claude-3-5-sonnet 等主流模型）。如果报错显示 128k 限制，通常是因为使用了**中转代理**（通过 `ANTHROPIC_BASE_URL` 设置的第三方或本地 API），代理服务自身限制了 prompt 大小为 128k。

Claude Code 有**自动压缩**机制：当上下文接近限制时会自动触发 `/compact`，把对话历史总结压缩。但以下情况仍会绕过自动压缩直接报错：

- **单次操作本身就超限**：比如一次性读取多个大文件，单个请求的 prompt 已经超过 128k，还没来得及压缩
- **CLAUDE.md 本身过大**：每次请求都会带上指令文件，如果文件很长会持续占用大量 token
- **自动压缩触发太晚**：压缩是在接近上限时触发，但如果下一步操作读取的内容很大，仍可能超出

**解决方法：**

- 手动执行 `/compact` 压缩当前对话历史
- 开启新对话（`/clear`），彻底清空上下文
- 减少一次性加载的文件数量，分批处理
- 精简 CLAUDE.md / AGENTS.md 的内容，删除冗余说明

## 用 --add-dir / /add-dir 实现类似 multi-root workspace

Claude Code 默认只能访问启动时所在的目录。额外授权其他目录后，效果类似 VS Code 的 multi-root workspace（同时打开多个项目目录）。有两种时机：

| 方式 | 时机 | 说明 |
| ---- | ---- | ---- |
| `claude --add-dir ...` | 启动前 | 可一次指定多个目录 |
| `/add-dir ...` | 会话已启动 | 每次加一个；不写路径则弹出交互选择 |

两者主要授予文件读写权限；附加目录里的大部分 `.claude/` 配置通常不会被自动发现。默认只对当前会话生效，下次启动需重新添加，或在 settings 里配置 `permissions.additionalDirectories` 做持久化。

### 启动时用 --add-dir

```bash
claude --add-dir ../other-project --add-dir ../shared-lib
```

可以叠加多个 `--add-dir`，每个都会被加入可访问目录白名单。

### 已启动会话里用 /add-dir

直接指定路径：

```text
/add-dir ~/workspace/w10n-config
```

不写路径时只输入 `/add-dir`，会弹出交互式目录选择。多个目录就多次执行，每次加一个。

若只是想额外访问某个目录、不想把会话工作目录迁过去，用 `/add-dir`；若要把当前会话迁到另一个目录，用 `/cd`（需较新版本）。

### zshrc 里定义 alias，一条命令进入多目录项目

在 `~/.zshrc` 里写一个函数（不能用普通 alias，因为需要拼接多个路径参数）：

```bash
# 进入主项目目录，并把关联目录加入 Claude Code 的可访问范围
ccx() {
  cd ~/workspace/blog && claude --add-dir ~/workspace/w10n-config --add-dir ~/workspace/other-project
}
```

`source ~/.zshrc` 之后，直接执行：

```bash
ccx
```

即可一条命令进入项目目录并启动带多目录访问权限的 Claude Code 会话。

## Transcript：会话记录

transcript 指的是**一次会话的完整记录**：你的消息、Claude 的回复、每次工具调用及其结果。它有两种形态。

### 界面里的 transcript 视图（Ctrl+O）

平时的聊天界面会把工具调用折叠成一行摘要，按 `Ctrl+O` 打开 transcript 视图，能看到每次工具调用的详细输入输出，每条回复还带时间戳和所用模型。`/goal` 每轮评估的结论和理由（见 [Loop Engineering](./loop-engineering.md)），也是在这里展开看的。

视图里常用的键：

| 键 | 作用 |
| ---- | ---- |
| `q` / `Esc` / `Ctrl+C` | 退出 transcript 视图 |
| `{` / `}` | 跳到上一条/下一条用户消息（全屏渲染时） |
| `[` | 把整段对话写到终端原生 scrollback，之后可以用 `Cmd+F` 搜索（全屏渲染时） |
| `v` | 把对话写到临时文件，用 `$VISUAL` / `$EDITOR` 打开（全屏渲染时） |
| `Ctrl+E` | 显示全部内容（经典渲染时） |
| `?` | 快捷键帮助（全屏渲染时） |

### 磁盘上的 transcript 文件

所有经过工具的内容都会写进磁盘上的 transcript：

```text
~/.claude/projects/<project>/<session-id>.jsonl           # main session: messages, tool calls, tool results
~/.claude/projects/<project>/<session-id>/subagents/      # subagent transcripts
~/.claude/projects/<project>/<session-id>/tool-results/   # oversized tool outputs
```

- 格式是 JSONL，一行一条记录。`--resume`、`--continue` 和回退（rewind）都依赖这些文件，删掉 `~/.claude/projects/` 就没法恢复以前的会话了
- **明文存储、不加密**，命令输出里出现过的密钥也会留在里面
- 默认保留 30 天，用 settings 里的 `cleanupPeriodDays` 调整（最小 1，设 0 会报错）
- 不想落盘：headless 模式加 `--no-session-persistence`，或者设环境变量 `CLAUDE_CODE_SKIP_PROMPT_HISTORY`
- hook 的输入里有 `transcript_path` 字段指向这个文件。但它是异步写入的，hook 触发时可能还没写进本轮最新的消息；Stop hook 想拿 Claude 的最后一条回复，用输入里的 `last_assistant_message` 更可靠

## 踩坑记录

### 项目里只有 AGENTS.md，规则被静默忽略（v2.1.277 之前）

> 这是旧版本的问题，v2.1.277 起只有 `AGENTS.md` 的项目也能正常加载规则，下面保留作为历史记录。

本博客仓库最初根目录只有 `AGENTS.md`（写了文件名、URL、categories、`lastmod`、标签等一整套强制规则），没有 `CLAUDE.md`。结果是：Claude Code 在编辑文章时完全没有加载这些规则，`lastmod` 没更新、标签也没按规则加，而且**不会报错或提示**——因为当时的 Claude Code 不认识 `AGENTS.md` 这个文件名，不是规则被违反，而是规则从没被读到过。

当时的修复：在根目录新建 `CLAUDE.md`，内容只写一行 `@AGENTS.md`。这个文件现在仍然保留着，在新版本里也没有副作用。

现在排查「规则没生效」，先用 `/memory` 或 `/context` 看实际加载了哪些指令文件，再检查是不是同时存在 `CLAUDE.md` / `CLAUDE.local.md` 把 `AGENTS.md` 挡掉了。

## 维护记录

| 时间 | 修改内容 | 原因 |
| ---- | -------- | ---- |
| 2026-07-13 | 标题改为「Claude Code 使用笔记」；补 AGENTS.md 踩坑与 `/add-dir` 会话内加目录说明 | 原标题过简；补规则未加载问题，以及已启动会话如何加目录 |
| 2026-07-21 | 新增「/loop 与 /schedule」章节 | 原文档缺少定时/循环任务相关内容 |
| 2026-07-25 | 新增「Headless 模式（非交互式）」章节 | 原文档缺少 `-p`/`--print` 非交互模式、CI/CD 自动化相关内容 |
| 2026-07-30 | 新增「Subagents 子代理」章节 | 原文档缺少子代理定义格式、存放位置、`/agents` 管理、调用方式相关内容 |
| 2026-10-17 | 新增「权限模式」「Hooks：PreToolUse」「没有 profile，用 settings 分层代替」三节 | 搭建无人值守 agent 时需要 `dontAsk`、PreToolUse hook 和两套权限配置 |
| 2026-11-21 | 扩充 `/goal` 小节；cc-switch 内容移到单独文档；重写「CLAUDE.md 与 AGENTS.md」 | 补充官方文档里的用法、评估机制和错误处理；已不再使用 cc-switch；Claude Code v2.1.277 起原生加载 AGENTS.md |
| 2026-11-21 | 新增「auto mode 详解」「Transcript：会话记录」；「踩坑记录」移到文末 | 补充 auto mode 的判定机制和 transcript 的含义；踩坑记录集中放在最后 |
| 2026-11-22 | 开启文章目录（`ShowToc`）；站内链接改为相对 `.md`；代码块注释改为英文 | 文章较长，需要从开头跳转到各章节；遵守博客内链与代码块规范 |
| 2026-11-25 | 「Headless 模式」下新增「无人值守机器上的登录：claude setup-token」 | 服务器上的交互式登录会到期，需要长期 token 的用法 |
| 2026-11-29 | 新增「Code Mode：用一段 JavaScript 完成多次工具调用」章节 | Claude Code 推出实验功能 Code Mode，它只能在交互式会话里用，并改变了 hook 和 auto mode 的行为 |
| 2026-12-04 | 「CLAUDE.md 与 AGENTS.md」一节加上指向《CLAUDE.md vs Memory》的链接 | CLAUDE.md 和 auto memory 的分工另写成单独文章 |
| 2026-12-10 | 拆分：Loop 一节并入《Loop Engineering》；Headless、权限（含 auto mode、Hooks、settings 分层）、Code Mode、Subagents 各自成文；开头新增「相关文章」列出所有子文章 | 全文 900 多行，混了多个独立主题；新写了 agent teams 文章，需要一个从总笔记出发的入口 |
| 2026-12-11 | 「相关文章」在 Agent Teams 下加上实践文章 | 新写了 agent teams 评审需求的实践记录 |
