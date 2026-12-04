---
title: "Playwright e2e、Playwright MCP、Claude in Chrome：三种浏览器自动化各管什么"
author: "-"
date: 2026-12-04T03:38:42+08:00
lastmod: 2026-12-04T03:38:42+08:00
url: playwright-e2e-mcp-claude-in-chrome
categories:
  - ai
tags:
  - playwright
  - testing
  - e2e
  - ai-agent
  - claude-code
  - remix
  - AI-assisted
---

## 为什么记这个

ENX 用一条 Agent 流水线（baton）开发：ser8 上的 agent 领 GitHub Issue、写代码、跑测试，另一个 agent 审代码和截图，过了就合并。2026-12-04 我把规则改成「流水线管合并，我管发布」（见 [Ship / Show / Ask](../development/ship-show-ask.md)）：UI 改动不再等我看完才合并，我在发版前到 HomeLab 上集中检查。

这样发版前的检查就更重要了。讨论怎么让 AI 帮忙做这一步时，冒出来三个名字都带「浏览器」「Playwright」的东西，很容易混在一起，所以把它们的区别记下来。

## 三样东西

| | 是什么 | 谁决定每一步 | 解决什么问题 |
| --- | --- | --- | --- |
| **Playwright e2e**（`@playwright/test`） | 写成代码的测试脚本，带断言 | 代码：每次走一模一样的步骤 | 回归保护。稳定、可重复、不花 token，适合每次推送前和每晚全量跑 |
| **Playwright MCP**（`@playwright/mcp`） | 把 Playwright 的浏览器操作包成 MCP 工具，交给大模型 | 模型：看一眼页面，决定下一步 | 探索、调试、帮 agent 写测试。每次走法可能不同，还花 token，不适合当回归测试 |
| **Claude in Chrome** | Claude Code 连上浏览器扩展，操作我自己的 Chrome | 模型 | 在真实环境里探索：已登录的账号、已安装的扩展，我在旁边看着 |

底层都是「程序操作浏览器」，区别在于**驱动方是代码还是模型**。

- 第一种是传统的自动化测试，Playwright 本来就是干这个的。
- 第二种是 Playwright 社区结合 MCP 走出来的方向：让大模型能用 Playwright。
- 第三种是 Anthropic 从 AI 原生工具这边做出来的方向：让 Claude Code 直接用用户的浏览器。

后两者解决的问题有交叉，也各有长处，按场景搭配用。

## Playwright MCP 和 Claude in Chrome 对比

这是我根据文档和经验做的纸面对比，没有实际跑过。

| | Playwright MCP | Claude in Chrome |
| --- | --- | --- |
| 浏览器 | Playwright 新开的浏览器（或配置好的 profile） | 我自己的 Chrome |
| 登录 | 要自己登录；Clerk 之类的机器人检测可能拦它，可以用保存的登录态绕过 | 已经登录了 |
| 浏览器扩展 | 要配持久化 profile 加载未打包的扩展 | 已经装好了 |
| 怎么看页面 | 主要读无障碍树（带元素引用），按需截图。看流程、看文字又省又准 | 截图加读页面。更接近人眼，适合判断布局和视觉 |
| 可重复 | 高：操作能直接对应成 Playwright 代码 | 低：一次性的会话 |
| 以后能否无人值守 | 可以：headless，在服务器上对测试环境跑 | 不行：要用我的电脑和浏览器 |
| 安全 | 隔离的浏览器，只去指定的网站。官方 README 说它不是安全边界 | 用的是我真实的登录会话；页面上的文字可能诱导它（提示注入），要限制在自己的站点并盯着 |
| 准备成本 | 装 MCP server，配 profile 和扩展 | 几乎没有 |

## 我们定下的流程

行业里的探索式测试是**人主导、按主题、限时**的（session-based test management），工具是辅助。所以：

1. **探索：Claude in Chrome。** 发版前，我盯着，Claude 在我的 Chrome 里逛 HomeLab（用的是 Clerk 的 dev 实例），范围从上次发版以来的改动和待验证队列里挑。
2. **沉淀：普通的 Playwright e2e spec。** 每个值得防住的发现开一个子 issue，验收标准是一条 spec，由流水线的 agent 照常写。写好后 ser8 每次推送前（改动涉及的 spec）和每晚（全量）都会跑它。
3. **辅助：Playwright MCP。** agent 写 spec 时可以先用它在浏览器里走一遍流程、核对选择器，再落成代码。它是写测试的工具，不是测试本身。

被「固化」下来的永远是第 2 步的 spec，不是某次 AI 会话。

## 还在看的：Playwright 的 test agents

Playwright 1.56 自带了三个 agent：planner 探索应用、写 Markdown 测试计划；generator 把计划变成测试文件；healer 跑失败的测试并尝试修好。`npx playwright init-agents --loop=claude` 会生成给 Claude Code 用的 agent 定义和 MCP 配置。

它正好落在上面第 2、3 步之间。要注意的是 healer：如果它为了让测试变绿而放宽断言，就把 bug 藏起来了，它的改动必须有人（或审查 agent）看。我们开了一个调研 issue 去试。

## 相关

- [Ship / Show / Ask](../development/ship-show-ask.md)
- [Cypress vs Playwright](../web/cypress-vs-playwright.md)
- Playwright MCP：<https://github.com/microsoft/playwright-mcp>
- Claude Code 的 Chrome 集成：<https://code.claude.com/docs/en/chrome>
- Playwright 1.56 发布说明（test agents）：<https://github.com/microsoft/playwright/releases/tag/v1.56.0>
