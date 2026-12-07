---
title: "ACP (Agent Client Protocol): 编辑器与 coding agent 之间的协议"
author: "-"
date: 2026-12-07T12:28:22+08:00
lastmod: 2026-12-07T12:28:22+08:00
url: acp
categories:
  - AI
tags:
  - acp
  - mcp
  - grok
  - json-rpc
  - remix
  - AI-assisted
---

## ACP 是什么

ACP（Agent Client Protocol）是编辑器（或其他客户端）和 coding agent 之间的通信协议。没有它的时候，每个编辑器要给每个 agent 单独写集成，每个 agent 也要适配各家编辑器的 API。ACP 把这层对接标准化，思路和 LSP（Language Server Protocol）统一语言服务器的接入一样。

和 [MCP](./mcp.md) 的分工：

| 协议 | 连接的两端 | 典型用途 |
| ---- | ---------- | -------- |
| MCP | agent ↔ 工具 / 数据源 | agent 调用外部工具、读取上下文 |
| ACP | 编辑器（客户端）↔ agent | 编辑器驱动 agent：开会话、发提示词、看进度、批准权限 |

ACP 在能复用的地方直接沿用 MCP 的 JSON 结构，agent 也可以在 ACP 会话里再去连 MCP 服务器。

## 传输方式

- 本地 agent 是客户端拉起的子进程，双方通过 stdio 跑 JSON-RPC 2.0。
- 远程 agent 走 HTTP 或 WebSocket，官方文档标注还在完善中。

所以对一个支持 ACP 的 CLI 来说，"进入 ACP 模式"通常就是一个子命令或参数，例如 `gemini --acp`、`grok agent stdio`。启动之后它不再显示界面，而是在 stdin/stdout 上收发 JSON-RPC 消息。

## 一次会话里的主要方法

按典型顺序：

| 方法 | 方向 | 作用 |
| ---- | ---- | ---- |
| `initialize` | 客户端 → agent | 协商协议版本（目前是整数 `1`），交换能力；返回 `agentCapabilities`、`authMethods` |
| `authenticate` | 客户端 → agent | 需要登录时，按 `authMethods` 里的 `methodId` 认证 |
| `session/new` / `session/load` | 客户端 → agent | 新建会话，或在 agent 支持 `loadSession` 时加载旧会话 |
| `session/prompt` | 客户端 → agent | 发送提示词；结束时返回 stop reason |
| `session/update` | agent → 客户端（通知） | 流式推送回复、工具调用、计划等进度 |
| `session/request_permission` | agent → 客户端 | 执行工具前请客户端批准 |
| `fs/read_text_file`、`fs/write_text_file` | agent → 客户端 | 通过编辑器读写文件（能看到未保存的缓冲区） |
| `terminal/create` 等 | agent → 客户端 | 在客户端的终端里跑命令 |
| `session/cancel` | 客户端 → agent（通知） | 取消当前回合 |

`fs/*` 和 `terminal/*` 只有在客户端初始化时声明了对应能力才会被调用。

## 扩展方法和 `_meta`

ACP 允许各家加私有方法，规则是：

- 自定义方法名以下划线开头，后面用反向域名风格的前缀，例如 `_com.example/workspace/buffers`。
- 对方不认识的自定义请求，应回 `{"code": -32601, "message": "Method not found"}`；不认识的自定义通知直接忽略。
- 私有数据放在 `_meta` 对象里，键名形如 `com.example/<name>`；自定义能力也在初始化时通过能力对象里的 `_meta` 声明。

## 例子：用 ACP 读 Grok Build 的额度

Cursor 改名 Grok Build 之后，命令行 agent 变成了 `grok`。我想在无界面的机器上读它的套餐额度，用来画 Grafana 面板，但 `grok usage` 在无界面下只提示去交互界面里用 `/usage`，`grok -p "/usage"` 会把 `/usage` 当成普通提示词发给模型。

`grok agent stdio` 跑的是 ACP。初始化结果的 `_meta` 里能看到 `x.ai/...` 开头的私有能力，从程序里还能找到一个名为 `x.ai/billing` 的扩展。按 ACP 的命名规则，扩展方法要带下划线前缀，于是调用 `_x.ai/billing`：

```python
import json, select, subprocess, tempfile, time

# Launch grok as an ACP agent: JSON-RPC 2.0 over stdio
p = subprocess.Popen(["grok", "agent", "stdio"], stdin=subprocess.PIPE,
                     stdout=subprocess.PIPE, text=True, cwd=tempfile.mkdtemp())

def call(i, method, params):
    p.stdin.write(json.dumps({"jsonrpc": "2.0", "id": i, "method": method, "params": params}) + "\n")
    p.stdin.flush()
    deadline = time.time() + 20
    while time.time() < deadline:
        if not select.select([p.stdout], [], [], 1)[0]:
            continue
        msg = json.loads(p.stdout.readline())
        if msg.get("id") == i:  # skip notifications
            return msg

call(1, "initialize", {"protocolVersion": 1, "clientCapabilities": {}})
print(call(2, "_x.ai/billing", {}))
p.terminate()
```

已登录时的返回（数值是示例）：

```json
{"jsonrpc": "2.0", "id": 2, "result": {
  "config": {
    "creditUsagePercent": 94.0,
    "currentPeriod": {"type": "USAGE_PERIOD_TYPE_WEEKLY",
                      "start": "2026-12-04T07:18:09.902+00:00",
                      "end": "2026-12-11T07:18:09.902+00:00"},
    "isUnifiedBillingUser": true
  },
  "subscription_tier": "SuperGrok"}}
```

未登录时（用一个空的 `GROK_HOME` 模拟）：

```json
{"jsonrpc": "2.0", "id": 2, "error": {"code": -32000, "message": "Authentication required"}}
```

不带下划线调用 `x.ai/billing`，得到的就是规范里说的 `-32601 Method not found`。

这个调用不开会话、不发提示词，不消耗额度，一次就能同时知道登录状态和本周已用百分比、周期结束时间。账号用的是 xAI 统一订阅时（见 [Switching Cursor Pro to The X Subscription](./x-subscription-from-cursor-pro.md)），这里的周期和以前 Cursor 用量接口报的是同一个。

要注意：`_x.ai/billing` 不在 Grok Build 的公开文档里，以后的版本可能改名或去掉。拿它做监控时，要把"方法不存在"和"超时"当成探测失败报出来，不要让读数悄悄停在旧值上。

## 哪些工具支持 ACP

官方站点列出的部分实现：

- 客户端：Zed、JetBrains IDE、Neovim、VS Code 及其分支、Emacs、Obsidian、Sublime Text、Qt Creator 等。
- Agent：Gemini CLI（`gemini --acp`）、Codex CLI（codex-acp 适配器）、Claude Agent SDK（claude-agent-acp 适配器）、OpenCode、GitHub Copilot CLI、Kiro CLI、Qwen Code、Junie 等；Grok Build 的 `grok agent stdio` 也是 ACP。

## 参考

- [Agent Client Protocol: Introduction](https://agentclientprotocol.com/overview/introduction)
- [Protocol overview](https://agentclientprotocol.com/protocol/overview)
- [Initialization](https://agentclientprotocol.com/protocol/initialization)
- [Extensibility](https://agentclientprotocol.com/protocol/extensibility)
- [Agents](https://agentclientprotocol.com/get-started/agents) / [Clients](https://agentclientprotocol.com/get-started/clients)
- [Grok Build CLI reference](https://docs.grok.com/build/cli/reference)
