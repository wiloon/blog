---
title: tmux
author: "-"
date: 2016-12-02T07:15:23+00:00
lastmod: 2026-12-11T12:02:46+08:00
url: tmux
categories:
  - Linux
tags:
  - tmux
  - kitty
  - claude-code
  - remix
  - AI-assisted
aliases:
  - /p9444/
---
## tmux
### ~/.tmux.conf

    set -g mouse on
    set-window-option -g mode-keys vi #可以设置为vi或emacs
    set-window-option -g utf8 on #开启窗口的UTF-8支持

Tmux 是一个终端复用器 (terminal multiplexer) 

窗格快捷键
下面是一些窗格操作的快捷键。

    Ctrl+b %: 划分左右两个窗格。
    Ctrl+b ": 划分上下两个窗格。
    Ctrl+b : 光标切换到其他窗格。是指向要切换到的窗格的方向键,比如切换到下方窗格,就按方向键↓。
    Ctrl+b ;: 光标切换到上一个窗格。
    Ctrl+b o: 光标切换到下一个窗格。
    Ctrl+b {: 当前窗格与上一个窗格交换位置。
    Ctrl+b }: 当前窗格与下一个窗格交换位置。
    Ctrl+b Ctrl+o: 所有窗格向前移动一个位置,第一个窗格变成最后一个窗格。
    Ctrl+b Alt+o: 所有窗格向后移动一个位置,最后一个窗格变成第一个窗格。
    Ctrl+b x: 关闭当前窗格。
    Ctrl+b !: 将当前窗格拆分为一个独立窗口。
    Ctrl+b z: 当前窗格全屏显示,再使用一次会变回原来大小。
    Ctrl+b Ctrl+: 按箭头方向调整窗格大小。
    Ctrl+b q: 显示窗格编号。

https://www.ruanyifeng.com/blog/2019/10/tmux.html

```bash
sudo pacman -S tmux
```

$    重命名当前Session

c    创建新窗口 (Window) 

%    水平分割窗口 (形成两个Pane) 

"    垂直分割窗口

d    退出当前Session

tmux ls    查看当前的tmux服务中有哪些Session

### Tmux 启用鼠标滚动
在Ubuntu上使用Tmux是一件非常舒服的事,但有时使用鼠标滚轮时,和平时使用终端的习惯不怎么一致,因此可以设置启用鼠标滚轮。
具体方式: 
按完前缀ctrl+B后,再按冒号: 进入命令行模式,
输入以下命令: 

```bash
set -g mouse on
```

https://blog.csdn.net/ddydavie/article/details/79031564

### tmux
tmux的复制粘贴
tmux有面板的概念,这导致普通终端下的ctrl+shift+C的模式复制出来的文本会串行。如果面板只有一列当然没有问题,但当面板有多列时,复制就会出问题。于是tmux提出了类似vim的复制模式。因此,tmux下有两套复制方法。
按下shift的同时,使用ctrl+shift+c、ctrl+shift+v可以用以前的方式进行复制粘贴。这种方式的好处就是可以复制到操作系统的粘贴板中。
下面重点介绍tmux在vim模式下的复制粘贴。

~/.tmux.conf

```bash
set-window-option -g mode-keys vi #可以设置为vi或emacs
set-window-option -g utf8 on #开启窗口的UTF-8支持
```

tmux复制模式下可用的命令: 

```text
Function                 vi             emacs
Back to indentation      ^              M-m
Clear selection          Escape         C-g
Copy selection           Enter          M-w
Cursor down              j              Down
Cursor left              h              Left
Cursor right             l              Right
Cursor to bottom line    L
Cursor to middle line    M              M-r
Cursor to top line       H              M-R
Cursor up                k              Up
Delete entire line       d              C-u
Delete to end of line    D              C-k
End of line              $              C-e
Goto line                :              g
Half page down           C-d            M-Down
Half page up             C-u            M-Up
Next page                C-f            Page down
Next word                w              M-f
Paste buffer             p              C-y
Previous page            C-b            Page up
Previous word            b              M-b
Quit mode                q              Escape
Scroll down              C-Down or J    C-Down
Scroll up                C-Up or K      C-Up
Search again             n              n
Search backward          ?              C-r
Search forward           /              C-s
Start of line            0              C-a
Start selection          Space          C-Space
Transpose chars                         C-t
```

复制模式步骤: 
1. C-b [ 进入复制模式
2. 参考上表移动鼠标到要复制的区域,移动鼠标时可用vim的搜索功能"/","?"
3. 安空格键开始选择复制区域
4. 选择完成后安enter键退出
5. C-b ] 粘贴

接入会话
tmux attach命令用于重新接入某个已存在的会话。

```bash
# 使用会话编号
$ tmux attach -t 0

# 使用会话名称
$ tmux attach -t <session-name>
```

3.4 杀死会话
tmux kill-session命令用于杀死某个会话。

```bash
# 使用会话编号
$ tmux kill-session -t 0

# 使用会话名称
$ tmux kill-session -t <session-name>
```

3.5 切换会话
tmux switch命令用于切换会话。

```bash
# 使用会话编号
$ tmux switch -t 0

# 使用会话名称
$ tmux switch -t <session-name>
```

## tmux 和 kitty 的区别

tmux 和 kitty 不是同一类工具，但功能有重叠，所以常被放在一起比较：

- kitty 是终端模拟器（terminal emulator）：一个 GUI 程序，负责把字符画到屏幕上、处理键盘输入、渲染字体和颜色
- tmux 是终端复用器（terminal multiplexer）：一个跑在终端里的程序，在一个终端里管理多个 session、window 和 pane

tmux 需要一个终端来显示它，可以跑在 kitty、iTerm2、macOS 自带终端里，也可以跑在 SSH 连上的远程机器上。两者可以一起用：在 kitty 里开 tmux。

重叠的部分是标签页和分屏。kitty 自己有 tab、window（分屏）和多种 layout，在本机只想分屏的话，用 kitty 就够了，不需要 tmux。

kitty 替代不了 tmux 的地方：

| | tmux | kitty |
| --- | --- | --- |
| 类型 | 终端复用器，跑在任何终端里 | 终端模拟器，本机 GUI 程序 |
| 关掉窗口后 | session 还在后台跑，`tmux attach` 接回来 | 窗口里的 shell 和程序一起结束 |
| SSH 断线 | 远程的 tmux session 不受影响，重连后 attach | 远程进程随连接断开 |
| 远程机器上分屏 | 在远程机器上运行，分屏在远程 | 分屏在本机，每个 pane 各自 SSH |
| 被其他程序控制 | `tmux split-window`、`send-keys` 等命令 | 远程控制（`kitten @`），要先在配置里打开 |
| 渲染、字体、图片 | 不管，交给外层终端 | GPU 渲染、ligature、图片协议 |

一句话：kitty 管"怎么显示"，tmux 管"会话怎么活下去、怎么切分"。需要断线不丢进程或者在服务器上长期跑任务时，还是要 tmux。

kitty 的用法见 [kitty](../linux/kitty.md)。

## Claude Code agent teams 的分屏模式

Claude Code 的 agent teams 有两种显示方式：默认的 in-process 在当前终端里用方向键切换 teammate，任何终端都能用；分屏模式给每个 teammate 一个 pane，所有人的输出同时可见。

分屏模式只支持 tmux 和 iTerm2。Claude Code 用 tmux 命令创建 pane、在 pane 里启动 teammate，它不会去控制 kitty 的窗口。所以在 kitty 里想要分屏，要先在 kitty 里开 tmux：

```bash
# macOS
brew install tmux

# start tmux inside kitty, then run claude in it
tmux new -s claude
claude
```

再在 `~/.claude/settings.json` 里设置：

```json
{
  "teammateMode": "auto"
}
```

`auto` 的意思是在 tmux 或 iTerm2 里运行时分屏，在其他终端里还是 in-process。这只是分屏需要 tmux；不装 tmux 也能用 agent teams。完整说明见 [Claude Code Agent Teams](../ai/claude-code-agent-teams.md)。

## 中文输入法下快捷键没反应

`Ctrl+b` 加 `%` 不分屏，但直接输入 `tmux split-window -h` 能分屏，说明 tmux 本身没问题，是按键没到 tmux。在 macOS 上最常见的原因是中文输入法：拼音模式下，前缀键后面的 `%`、`"` 或字母会被输入法拿去处理（变成全角字符或进入候选框），tmux 收不到。

切到英文（系统的 ABC，或输入法自己的英文模式）再按就好了。tmux 的快捷键都是"前缀键加一个字符"，所以在 tmux 里操作快捷键时都要用英文。

另外，tmux 的快捷键是 `Ctrl`，不是 `Command`：`Command` 组合键会被 kitty 自己拦下，到不了 tmux。

## 维护记录

| 时间 | 修改内容 | 原因 |
| ---- | -------- | ---- |
| 2026-10-09 | 修复本地 Hugo 构建的 Raw HTML 警告：代码/配置放入代码块，正文中的尖括号占位符改为行内代码；categories 改为 Linux | 正文中的 HTML/XML 片段被当作原始 HTML 丢弃；文件名/URL/标题按规范调整 |
| 2026-12-10 | 新增「tmux 和 kitty 的区别」「Claude Code agent teams 的分屏模式」两节 | 体验 agent teams 时需要弄清分屏为什么要 tmux、kitty 能否替代 |
| 2026-12-11 | 新增「中文输入法下快捷键没反应」 | 第一次在 kitty 里用 tmux 时遇到，原因是拼音输入法吞掉了前缀键后面的字符 |
