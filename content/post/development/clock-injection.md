---
title: "Clock Injection: 把时钟注入进来"
author: "-"
date: 2026-12-09T11:17:02+08:00
lastmod: 2026-12-09T11:17:02+08:00
url: clock-injection
categories:
  - development
tags:
  - testing
  - python
  - design
  - remix
  - AI-assisted
---
## 为什么写这篇

2026-12-08 baton 的一个 PR 跑 CI，179 个测试同时失败，重跑一次就全过了。原因是这次运行正好跨过了 UTC 零点：代码按"完成时的日期"写日志文件 `runner-2026-12-08.log` 之类，测试自己又算了一次"今天"去找这个文件，两次取时间之间日期变了，就找不到。

讨论修法时提到业界的常见做法是"把时钟注入进来"（clock injection）。这个概念我之前没有系统了解过，这篇记下来：它是什么、baton 现在是怎么做的、两者差在哪、注入时钟有什么好处和代价。

## 什么是时钟注入

一句话：代码不自己去问操作系统"现在几点"，而是由外部把一个"时钟"交给它，代码只问这个时钟。

生产环境交进来的是真实时钟，读的就是系统时间；测试里交进来的是一个可以手动拨动的假时钟，想让它停在 23:59:59 就停在 23:59:59，想让它前进一秒就前进一秒。

它是依赖注入（dependency injection）的一个特例。数据库、HTTP 客户端大家习惯了注入，时间其实也是一种外部依赖，而且是最容易被忽视的一种：它不需要连接、不需要配置，`datetime.now()` 随手就能调，所以常常散落在代码各处。

## baton 现在的做法

baton 是一个 Python 写的任务流水线，另有几个 shell 脚本。现状是：

- `baton/` 下大约 80 处直接读时间：`datetime.now()`、`date.today()`、`time.time()`、`strftime`，分布在十几个模块里。
- `bin/verify.sh` 用 `date +%F` 决定日志文件名。
- 测试想知道"代码会写哪个文件"时，自己再调一次 `date.today()` 或类似的函数拼出文件名。
- 少数模块已经有了雏形，比如 handoff 模块里有一个模块级变量 `clock = time.time`，测试可以替换它；但这只是局部做法，没有统一。

这种写法在 99.9% 的时间里没问题，问题出在边界上：

1. **跨零点**：代码和测试各取一次时间，中间跨过了日期边界，两边算出的日期不一样。这就是那 179 个失败。
2. **时区**：shell 里的 `date` 用的是本机时区，CI 机器是 UTC，笔记本可能是 UTC-8，同一时刻在两台机器上是两个日期。
3. **测不了的场景**："一小时后 token 过期""超过 15 分钟就退避""每天第三次失败才报警"，这些逻辑要么真的等那么久，要么测试里用 `sleep`，要么干脆不测。
4. **结果不稳定**：测试结果依赖它运行的时刻，同一份代码今天过、明天不过，读者慢慢学会"红了就重跑"，真正的失败也被当成偶发。

## 业界通常的做法

核心是两条：

1. 代码通过一个时钟接口（或一个可替换的函数）读时间，整个程序共用一个来源。
2. 测试控制这个时钟，不依赖真实时间。

很多语言的标准库或主流库直接提供了这个接口：

| 语言 | 时钟接口 | 测试时 |
| ---- | -------- | ------ |
| Java | `java.time.Clock`（Java 8 起），`LocalDate.now(clock)` | `Clock.fixed(...)`、`Clock.offset(...)` |
| .NET | `TimeProvider`（.NET 8 起） | `FakeTimeProvider`，可 `Advance(...)` |
| Go | 标准库没有统一接口，常见做法是自己定义 `Clock` interface 或用社区库 | 注入假实现 |
| Python | 标准库没有接口，常见做法是传入一个 `now` 函数或时钟对象 | 传入假函数；或用 `freezegun`、`time-machine` 在测试里冻结时间 |

Python 的 `freezegun` / `time-machine` 属于"不改代码、在测试里把全局时间冻住"的做法，上手最快，但它是靠替换全局函数实现的，对 shell 脚本、子进程无效，也不能阻止代码里继续散落 `datetime.now()`。显式注入要改代码，但边界清楚。

一个最小的 Python 例子：

```python
# clock.py: the one place the program reads the time
from datetime import datetime, timezone

def now():
    return datetime.now(timezone.utc)


# runner_log.py: code asks the clock, never the OS directly
from . import clock

def log_path(root):
    return root / f"runner-{clock.now():%Y-%m-%d}.log"


# test: pin the clock, then read back the same date the code used
def test_log_path_uses_the_clock(monkeypatch, tmp_path):
    fixed = datetime(2026, 12, 8, 23, 59, 59, tzinfo=timezone.utc)
    monkeypatch.setattr(clock, "now", lambda: fixed)
    assert log_path(tmp_path).name == "runner-2026-12-08.log"
```

shell 脚本也可以按同样的思路处理：由调用方通过环境变量传入日期，脚本只在没有传入时才自己调 `date`。

## 差异对照

| | baton 现状 | 注入时钟 |
| - | ---------- | -------- |
| 时间从哪来 | 各模块各自调系统时间 | 一个时钟来源 |
| 测试怎么知道日期 | 测试自己再算一次 | 测试设定时钟，代码和测试用同一个值 |
| 跨零点、时区 | 偶发失败 | 可以专门写测试覆盖（把时钟拨到 23:59:59） |
| 过期、退避、超时逻辑 | 靠 `sleep` 或不测 | 把时钟往前拨，毫秒级测试 |
| 本地和 CI 结果 | 可能不一致 | 一致 |

## 注入时钟的好处

1. **测试结果确定**：同一份代码、同一个测试，任何时刻、任何机器跑出来都一样。红就是真的有问题，不需要"重跑看看"。
2. **边界情况可测**：零点、月末、闰年、夏令时切换、token 过期前一秒，这些平时碰不到的时刻可以直接构造。
3. **测试变快**：等待一小时的逻辑不用真的等，把时钟往前拨一小时即可。
4. **时间来源集中**：时区、精度（秒还是毫秒）、用 UTC 还是本地时间，在一个地方决定，不会出现一个模块用本地时间、另一个用 UTC。
5. **依赖显式**：看函数签名或模块导入就知道它依赖时间，读代码时少一个隐藏的外部输入。

## 代价和注意点

- **要改代码**：现有的直接调用要逐个迁移。baton 计划的做法是先加一个检查：新代码不许再直接调 `datetime.now()`，已有的 80 处放进白名单，以后改到哪个模块就顺手迁哪个，白名单逐步缩小，不一次性大改。
- **不要过度**：只记录日志时间戳、不影响行为的地方，可以不注入；值得注入的是"时间会影响结果"的地方：文件名、过期判断、重试间隔、排序。
- **单调时钟和墙上时钟是两回事**：测量耗时、计算超时应该用单调时钟（Python 的 `time.monotonic()`），它不受系统改时间影响；"今天是几号"用墙上时钟。两者都可以注入，但不要混用。
- **子进程和脚本**：注入只对同一进程内的代码有效。shell 脚本、外部命令要通过参数或环境变量把时间传进去。

## 跟进

baton 里相关的 issue：

- wiloon/baton#776：跨 UTC 零点时按日期命名的日志测试失败，引入统一的时钟接口。
- wiloon/baton#777：8 个测试在 macOS 上必然失败，显式标出平台依赖。
- wiloon/baton#779：用检查强制"只通过时钟接口读时间、平台依赖必须声明"，让本地和 CI 结果一致。
