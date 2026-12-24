---
title: kitty
author: "-"
date: 2026-02-20T17:35:23+08:00
lastmod: 2026-12-12T07:50:15+08:00
url: kitty
categories:
  - Linux
tags:
  - kitty
  - tmux
  - terminal
  - macos
  - remix
  - AI-assisted
---
## kitty

kitty 是一个用 GPU 渲染的终端模拟器，支持 Linux、macOS 和 BSD。

<https://sw.kovidgoyal.net/kitty/>

### kitty 和 tmux

kitty 是终端模拟器，tmux 是终端复用器，两者可以一起用。kitty 自带标签页和分屏，本机分屏用它就够了；但关掉 kitty 窗口时里面的程序会一起结束，也没有 detach / attach，这两点需要 tmux。Claude Code agent teams 的分屏模式也只认 tmux 和 iTerm2。详细对比见 [tmux](../cs/tmux.md)。

## 安装

```bash
# macOS
brew install kitty

# Debian / Ubuntu
sudo apt update
sudo apt install kitty -y
```

## 配置文件

配置文件是 `~/.config/kitty/kitty.conf`。我的这份配置用 [chezmoi](./chezmoi.md) 管理，源文件是一个模板，公共部分之外按操作系统分成 Linux 和 macOS 两段。

写配置时要注意：注释必须独占一行。行尾的 `#` 不会被当作注释，而是被当成值的一部分，例如 `scrollback_lines 100 # note` 会让 kitty 解析失败。

### 重新加载配置

改完配置不用重启 kitty，下面任意一种方式都可以，对所有已打开的窗口和标签页立即生效：

| 方式 | 说明 |
| --- | --- |
| `ctrl+shift+f5` | kitty 默认快捷键 |
| `cmd+ctrl+,` | kitty 在 macOS 上的默认快捷键 |
| `cmd+shift+r` | 我的 macOS 配置里绑定的 `load_config_file` |
| `kill -SIGUSR1 $KITTY_PID` | 在 kitty 里的 shell 执行，适合脚本使用 |

快捷键映射重载后马上可用，少数选项（比如部分 macOS 窗口相关的设置）要重启才生效。

配置有没有被加载、有没有语法错误，可以用下面的命令检查：

```bash
kitty --debug-config
```

### 字体

安装 JetBrains Mono：

```bash
# macOS
brew install --cask font-jetbrains-mono

# Debian / Ubuntu
sudo apt install fonts-jetbrains-mono
```

在 `kitty.conf` 里配置：

```conf
font_family      JetBrains Mono
bold_font        JetBrains Mono Bold
italic_font      JetBrains Mono Italic
bold_italic_font JetBrains Mono Bold Italic
font_size        14.0
disable_ligatures never
```

`bold_font` 等三项也可以写 `auto`，让 kitty 自己找对应的字重。不想要连字效果时把 `disable_ligatures` 设为 `always`。

### 主题

克隆主题仓库：

```bash
git clone --depth 1 https://github.com/dexpota/kitty-themes.git ~/.config/kitty/kitty-themes
```

在 `kitty.conf` 里引用其中一个主题：

```conf
include ./kitty-themes/themes/Tokyo_Night.conf
```

换主题只需要改 `include` 这一行，然后重新加载配置。可用的主题用 `ls ~/.config/kitty/kitty-themes/themes/` 查看，常见的有 Dracula、Tokyo Night、Nord、Gruvbox、One Dark、Monokai Pro、Catppuccin。

### 滚动缓冲区大小

`scrollback_lines` 控制 kitty 保存多少行历史输出：

```conf
# Default is 10000
scrollback_lines 100000
```

- `0`：不保存历史输出
- `-1`：不限制行数，会一直占用内存
- 值越大占用的内存越多

## 窗口、标签页与布局

kitty 里有三层：操作系统窗口（OS window）里有多个标签页（tab），每个标签页里有一个或多个窗口（window）。一个标签页里的多个窗口就是分栏，它们怎么排列由这个标签页的布局（layout）决定。布局是每个标签页各自独立的。

下面的快捷键来自我的 macOS 配置，完整列表见 [macOS 配置](#macos-配置)。

### 新建分栏

在当前标签页里新建一个窗口，就是新建一个分栏：

| 按键 | 效果 |
| --- | --- |
| `cmd+d` | 新建窗口，放在当前窗口右边（左右切），沿用当前目录 |
| `cmd+shift+d` | 新建窗口，放在当前窗口下面（上下切），沿用当前目录 |
| `cmd+shift+enter` | 新建窗口，位置由当前布局决定，沿用当前目录 |
| `cmd+enter` | 同上，但从默认目录开始（kitty 默认快捷键） |
| `cmd+]` / `cmd+[` | 切换到下一个 / 上一个窗口 |
| `cmd+w` | 关闭当前窗口 |

`cmd+d` 和 `cmd+shift+d` 对应的是 `launch --location=vsplit` 和 `launch --location=hsplit`，“右边”和“下面”只在 `splits` 布局下成立。在其他布局下，这几个键效果一样，新窗口放在哪里由布局决定。想精确控制切分方向时，先切到 `splits` 布局再切分。

### 布局类型

| 布局 | 窗口排列 | 新窗口的位置 |
| --- | --- | --- |
| `tall` | 左边一个主窗口占满高度，其余窗口在右边上下堆叠 | 加到右侧那一列 |
| `fat` | 上面一个主窗口占满宽度，其余窗口在下面左右排开 | 加到下面那一行 |
| `grid` | 所有窗口平均排成网格 | 重新排成网格 |
| `horizontal` | 所有窗口从左到右排成一行 | 加到最右边 |
| `vertical` | 所有窗口从上到下排成一列 | 加到最下面 |
| `splits` | 按创建窗口时指定的方向逐次切分 | 由 `--location=vsplit` / `hsplit` 指定 |
| `stack` | 只显示当前窗口，其他窗口被盖住 | 盖住当前窗口 |

只有两个窗口时，`tall`、`horizontal`、`grid` 是左右分栏，`fat`、`vertical` 是上下分栏。

### 切换布局

切换只影响当前标签页：

| 按键 | 效果 |
| --- | --- |
| `ctrl+alt+t` | 切到 `tall`（左右分栏） |
| `ctrl+alt+f` | 切到 `fat`（上下分栏） |
| `ctrl+alt+s` | 切到 `splits` |
| `ctrl+alt+g` | 切到 `grid` |
| `ctrl+alt+z` | 放大当前窗口（`stack`），再按一次回到之前的布局 |
| `ctrl+alt+r` | 在 `splits` 布局下旋转切分方向（左右变上下，或反过来） |
| `ctrl+shift+l` | 切到下一个布局，按 `enabled_layouts` 的顺序轮换（kitty 默认快捷键） |

从左右分栏换成上下分栏，按一下 `ctrl+alt+f`，换回来按 `ctrl+alt+t`。`ctrl+alt+r` 只在 `splits` 布局下有效，其他布局下按了没有反应。

如果一个标签页里明明有多个窗口却只看到一个，是停在了 `stack` 布局，切到别的布局就能看到。

### 把两个标签页合并成分栏

已经开了两个标签页，想把它们放到同一个标签页里分栏显示，用 `detach_window`：它把当前窗口移到另一个标签页。这个操作没有默认快捷键，需要自己绑定。

| 按键 | 效果 |
| --- | --- |
| `cmd+shift+j` | 把当前窗口移到另一个标签页，弹出列表选择目标 |
| `cmd+ctrl+[` | 把当前窗口移到左边的标签页 |
| `cmd+ctrl+]` | 把当前窗口移到右边的标签页 |
| `cmd+ctrl+t` | 把当前窗口拆出去，成为一个独立的新标签页 |

操作步骤：

1. 切到想挪走的那个标签页
1. 按 `cmd+shift+j`，在列表里选目标标签页
1. 当前窗口移进目标标签页；原来的标签页如果只有这一个窗口，会自动消失
1. 用 `ctrl+alt+t` 或 `ctrl+alt+f` 调成左右或上下分栏

对应的配置：

```conf
# Move the current window into another tab, choosing the tab interactively
map cmd+shift+j detach_window ask
# Move the current window into the tab on the left / right
map cmd+ctrl+[ detach_window tab-left
map cmd+ctrl+] detach_window tab-right
# Move the current window out into a new tab of its own
map cmd+ctrl+t detach_window new-tab
```

我一开始想用 `ctrl+f3`、`ctrl+f4`、`ctrl+f5`，但它们在 macOS 上是系统的键盘导航快捷键，所以换成了 `cmd` 开头的组合键。

### 启用的布局

`enabled_layouts` 决定哪些布局可用，以及 `ctrl+shift+l` 轮换的顺序。列表里的第一个是新标签页的默认布局：

```conf
enabled_layouts tall,splits,stack,fat,grid
```

### 查看当前布局

可以让标签栏显示当前布局的名称：

```conf
tab_bar_edge top
tab_bar_style powerline
tab_title_template "{title} [{layout_name}]"
```

配置后标签页标题会显示成 `~ [tall]`、`~ [fat]` 这样。

开启了[远程控制](#远程控制remote-control)的话，也可以在命令行查询：

```bash
kitty @ ls | grep -o '"layout": "[^"]*"' | head -1 | cut -d'"' -f4
```

### 分栏快捷键不符合预期时的排查

按 `cmd+d` 或 `cmd+shift+d` 没有按预期的方向切分，或者快捷键没有反应时，按下面的顺序检查：

1. 当前布局不是 `splits`。`vsplit` / `hsplit` 只在 `splits` 布局下按指定方向切分，这是最常见的原因
1. 同一个按键绑定了两次。`kitty.conf` 里后面的绑定会覆盖前面的。我的配置里 `cmd+shift+,` 曾经先绑了 `move_tab_backward`、后面又绑了 `load_config_file`，结果“标签页左移”一直不起作用
1. 配置没有加载或有语法错误，用 `kitty --debug-config` 检查
1. 按键被 macOS 系统快捷键占用。在“系统设置 → 键盘 → 键盘快捷键”里检查，或者换一个按键，比如 `cmd+\`

开启了远程控制时，可以用命令行直接切分，用来区分是操作本身的问题还是按键的问题：

```bash
kitty @ launch --location=vsplit --cwd=current
kitty @ launch --location=hsplit --cwd=current
```

## 查看和搜索历史输出

kitty 没有滚动条，查看历史输出的方式：

- 鼠标滚轮上下滚动
- `ctrl+shift+h`（kitty 默认快捷键）把滚动缓冲区交给 pager 打开，默认是 `less`
- 在 pager 里按 `g` / `G` 跳到开头 / 结尾，`j` / `k` 上下移动，`/` 搜索，`n` / `N` 跳到下一个 / 上一个匹配，`q` 退出

我的 macOS 配置里相关的快捷键：

| 按键 | 效果 |
| --- | --- |
| `cmd+shift+/` | 用 pager 打开滚动缓冲区（`show_scrollback`） |
| `cmd+f` | 在浮层里用 `less` 打开滚动缓冲区，并跳到末尾 |
| `cmd+home` / `cmd+end` | 跳到滚动缓冲区的开头 / 结尾 |
| `cmd+up` / `cmd+down` | 跳到上一个 / 下一个 shell 提示符 |

也可以用 fzf 做模糊搜索，需要先安装 fzf（`brew install fzf` 或 `sudo apt install fzf`），绑定方式见 [Linux 配置](#linux-配置) 里的 `ctrl+shift+f`。

## 清空屏幕和滚动缓冲区

| 方式 | 清空屏幕 | 清空滚动缓冲区 |
| --- | --- | --- |
| `clear` 或 `ctrl+l` | ✅ | ❌ |
| `printf '\033[2J\033[3J\033[1;1H'` | ✅ | ✅ |
| `clear_terminal scrollback active` | ❌ | ✅ |
| `clear_terminal reset active` | ✅ | ✅ |

后两个是 kitty 的 action，需要绑定快捷键：

```conf
# macOS
map cmd+k clear_terminal scrollback active
map cmd+shift+k clear_terminal reset active

# Linux
map ctrl+shift+delete clear_terminal reset active
```

## SSH 连接远程主机

### xterm-kitty: unknown terminal type

Kitty 使用 `xterm-kitty` 作为 `$TERM` 环境变量的值。通过 SSH 连接远程主机时，该值会被传递过去，但远程主机的 terminfo 数据库中没有 `xterm-kitty` 的定义，导致 `git`、`vim` 等程序报错：

```text
'xterm-kitty': unknown terminal type.
```

### 解决方案：使用 kitty +kitten ssh

Kitty 内置了 `ssh` kitten，连接时会自动将 terminfo 传到远程主机。

在 `~/.zshrc`（或 `~/.bashrc`）中添加别名：

```bash
alias ssh='kitty +kitten ssh'
```

然后执行：

```bash
source ~/.zshrc
```

之后直接执行 `ssh openclaw` 即可，无需其他改动。

## 远程控制（Remote Control）

Kitty 支持通过命令行控制终端，可以用来新建窗口、切换布局、向窗口发送命令等。

### 启用远程控制

在 `~/.config/kitty/kitty.conf` 中添加：

```conf
# Unix socket: can be controlled from any terminal
allow_remote_control socket-only
listen_on unix:/tmp/kitty.sock
```

使用 Unix socket 方式时，Kitty 会在 socket 文件名后自动添加进程 ID：配置的是 `listen_on unix:/tmp/kitty.sock`，实际文件是 `/tmp/kitty.sock-387363`（387363 是进程 ID）。

### 常用命令

```bash
# Find the socket of the most recently started kitty
ls -t /tmp/kitty.sock-* | head -1

# Print "hello world" in the terminal
kitty @ --to unix:$(ls -t /tmp/kitty.sock-* | head -1) send-text "echo hello world\n"

# List all windows and tabs
kitty @ --to unix:$(ls -t /tmp/kitty.sock-* | head -1) ls

# Open a new window
kitty @ --to unix:$(ls -t /tmp/kitty.sock-* | head -1) launch

# Switch layout
kitty @ --to unix:$(ls -t /tmp/kitty.sock-* | head -1) goto-layout tall

# Move the current window into another tab
kitty @ --to unix:$(ls -t /tmp/kitty.sock-* | head -1) detach-window --target-tab index:0
```

## macOS 配置

### macOS 快捷键

除了上文分栏、布局、历史输出、清屏几节列出的快捷键，其余的是：

| 按键 | 效果 |
| --- | --- |
| `cmd+c` / `cmd+v` | 复制 / 粘贴 |
| `cmd+n` | 新建操作系统窗口 |
| `cmd+shift+n` | 新建操作系统窗口，沿用当前目录 |
| `cmd+t` | 新建标签页 |
| `cmd+shift+t` | 新建标签页，沿用当前目录 |
| `cmd+shift+w` | 关闭标签页 |
| `cmd+1` ~ `cmd+9` | 切换到第 1 ~ 9 个标签页 |
| `ctrl+tab` / `ctrl+shift+tab` | 切换到下一个 / 上一个标签页 |
| `cmd+shift+.` / `cmd+shift+,` | 把当前标签页右移 / 左移 |
| `cmd+shift+]` / `cmd+shift+[` | 把当前窗口在布局里后移 / 前移 |
| `cmd+equal` / `cmd+minus` / `cmd+0` | 放大 / 缩小 / 重置字体大小 |
| `cmd+,` | 编辑配置文件 |
| `cmd+shift+r` | 重新加载配置 |
| `cmd+shift+f11` | 切换全屏 |
| `cmd+ctrl+space` | 输入 Unicode 字符 |
| `cmd+shift+u` | 选择并打开屏幕上的 URL |
| `cmd+shift+p` | 选择屏幕上的路径并复制到剪贴板 |
| `cmd+option+s` | 切换 macOS 的安全键盘输入 |

### macOS 完整配置

```conf
# === Shared ===
cursor_shape block
cursor_blink_interval 0
scrollback_lines 100000
repaint_delay 10
input_delay 3
sync_to_monitor yes
remember_window_size yes
initial_window_width 1200
initial_window_height 800
disable_ligatures never

# === Theme ===
include ./themes/tokyo_night_night.conf

# === Layout / window ===
enabled_layouts tall,splits,stack,fat,grid
window_padding_width 4
background_opacity 0.95

# === Font ===
font_family      JetBrains Mono
bold_font        JetBrains Mono Bold
italic_font      JetBrains Mono Italic
bold_italic_font JetBrains Mono Bold Italic
font_size        14.0

# === Tab bar ===
tab_bar_edge top
tab_bar_style powerline
tab_title_template "{index}: {title}"

# === Keyboard shortcuts ===
map cmd+c copy_to_clipboard
map cmd+v paste_from_clipboard
map cmd+n new_os_window
map cmd+w close_window
map cmd+shift+n new_os_window_with_cwd
map cmd+] next_window
map cmd+[ previous_window
map cmd+shift+] move_window_forward
map cmd+shift+[ move_window_backward
map cmd+t new_tab
map cmd+shift+t new_tab_with_cwd
map shift+cmd+w close_tab
map cmd+1 goto_tab 1
map cmd+2 goto_tab 2
map cmd+3 goto_tab 3
map cmd+4 goto_tab 4
map cmd+5 goto_tab 5
map cmd+6 goto_tab 6
map cmd+7 goto_tab 7
map cmd+8 goto_tab 8
map cmd+9 goto_tab 9
map ctrl+tab next_tab
map ctrl+shift+tab previous_tab
map cmd+shift+. move_tab_forward
map cmd+shift+, move_tab_backward
map cmd+d launch --location=vsplit --cwd=current
map cmd+shift+d launch --location=hsplit --cwd=current
map cmd+shift+enter new_window_with_cwd
map cmd+shift+r load_config_file
map cmd+equal change_font_size all +1.0
map cmd+minus change_font_size all -1.0
map cmd+0 change_font_size all 0
map cmd+k clear_terminal scrollback active
map cmd+shift+k clear_terminal reset active
map cmd+up scroll_to_prompt -1
map cmd+down scroll_to_prompt 1
map cmd+home scroll_home
map cmd+end scroll_end
map cmd+f launch --type=overlay --stdin-source=@screen_scrollback /usr/bin/less +G -R
map cmd+ctrl+space kitten unicode_input
map cmd+, edit_config_file
map cmd+shift+/ show_scrollback
map cmd+shift+f11 toggle_fullscreen
map cmd+option+s toggle_macos_secure_keyboard_entry
map cmd+shift+u kitten hints --type url
map cmd+shift+p kitten hints --type path --program @

# === Merge tabs into splits ===
# Move the current window into another tab, choosing the tab interactively
map cmd+shift+j detach_window ask
# Move the current window into the tab on the left / right
map cmd+ctrl+[ detach_window tab-left
map cmd+ctrl+] detach_window tab-right
# Move the current window out into a new tab of its own
map cmd+ctrl+t detach_window new-tab
# Jump straight to a layout: tall = side by side, fat = stacked
map ctrl+alt+t goto_layout tall
map ctrl+alt+f goto_layout fat
map ctrl+alt+s goto_layout splits
map ctrl+alt+g goto_layout grid
# Zoom: show only the current window, press again to return to the previous layout
map ctrl+alt+z toggle_layout stack
# In the splits layout, turn a side-by-side split into a stacked one and back
map ctrl+alt+r layout_action rotate
```

## Linux 配置

一份 Linux 下的完整配置，快捷键以 `ctrl+shift` 为主：

```conf
# -------------------- Remote Control --------------------
allow_remote_control socket-only
listen_on unix:/tmp/kitty.sock

# -------------------- Layout --------------------
enabled_layouts fat,tall,grid,splits,stack

# -------------------- Font --------------------
font_family      Cascadia Code
bold_font        auto
italic_font      auto
bold_italic_font auto
font_size        12.0
disable_ligatures always

# -------------------- Cursor --------------------
cursor_shape block
cursor_blink_interval 0

# -------------------- Window --------------------
remember_window_size  yes
initial_window_width  1200
initial_window_height 800

# -------------------- Performance --------------------
repaint_delay 10
input_delay 3
sync_to_monitor yes

# -------------------- Tab Bar Style --------------------
tab_bar_edge top
tab_bar_style powerline
tab_powerline_style slanted
tab_bar_min_tabs 1
tab_title_template "{fmt.fg.red}{bell_symbol}{activity_symbol}{fmt.fg.tab}{title} [{layout_name}]"

# -------------------- Scrollback Buffer --------------------
scrollback_lines 30000

# -------------------- Theme --------------------
include ./kitty-themes/themes/Tokyo_Night.conf

# -------------------- Config Management --------------------
# Edit / reload / show the config
map ctrl+shift+f2 edit_config_file
map ctrl+shift+f5 load_config_file
map ctrl+shift+f6 debug_config

# -------------------- Window Split --------------------
# New window; side-by-side split; stacked split
map ctrl+shift+enter launch --cwd=current
map ctrl+shift+\ launch --location=vsplit --cwd=current
map ctrl+shift+- launch --location=hsplit --cwd=current

# -------------------- Window Management --------------------
map ctrl+shift+w close_window
map ctrl+shift+x close_window
map alt+w close_window
map ctrl+shift+] next_window
map ctrl+shift+[ previous_window
# Enter window resize mode
map ctrl+shift+r start_resizing_window

# -------------------- Window Move --------------------
map ctrl+shift+up move_window up
map ctrl+shift+down move_window down
map ctrl+shift+left move_window left
map ctrl+shift+right move_window right

# -------------------- Layout Switch --------------------
# Cycle through layouts, or jump straight to one
map ctrl+shift+l next_layout
map ctrl+shift+h goto_layout fat
map ctrl+shift+g goto_layout grid
map ctrl+shift+s goto_layout splits
map ctrl+shift+a goto_layout stack

# -------------------- Tab Management --------------------
map ctrl+shift+t new_tab
map ctrl+shift+q quit
map ctrl+shift+page_up previous_tab
map ctrl+shift+page_down next_tab

# -------------------- Search & History --------------------
# Open the scrollback in the pager
map ctrl+shift+/ show_scrollback
# Fuzzy search the scrollback with fzf
map ctrl+shift+f launch --type=overlay --stdin-source=@screen_scrollback fzf --no-sort --no-mouse --exact -i --tac
map ctrl+shift+home scroll_home
map ctrl+shift+end scroll_end
# ctrl+alt avoids the conflict with the tab switch keys
map ctrl+alt+page_up scroll_page_up
map ctrl+alt+page_down scroll_page_down

# -------------------- Clear Terminal --------------------
# Clear the screen and the scrollback buffer
map ctrl+shift+delete clear_terminal reset active
```

布局快捷键的记法：

- `tall` 没有单独的快捷键，用 `ctrl+shift+l` 轮换回来
- `h`：horizontal，`fat` 布局，上下分栏
- `g`：grid，网格布局
- `s`：splits，按方向切分
- `a`：stack，只显示一个窗口
- `f`：fuzzy / find，用 fzf 搜索历史输出

## macOS Terminal 和 kitty 对比

| 方面 | macOS Terminal | kitty |
| --- | --- | --- |
| 渲染 | CPU 渲染，大量文本输出时可能卡顿 | GPU 渲染（OpenGL），大量输出和滚动更流畅 |
| 分屏 | 支持标签页和分屏，没有平铺布局 | 标签页加多种平铺布局 |
| 图片显示 | 不支持 | 支持（`kitten icat`） |
| 配置 | 图形界面，可调的选项较少 | 文本配置文件，快捷键可以完全自定义 |
| 外观 | 预设主题有限 | 主题多，支持字体后备、半透明背景 |
| 扩展 | 无 | kitten、远程控制、会话管理 |
| 平台 | macOS 自带，和系统集成好 | Linux、macOS、BSD，需要另外安装，配置可以跨平台共用 |
| 资源占用 | 内存占用较低，不依赖 GPU | 需要 GPU，内存占用稍高 |
| 默认快捷键 | 遵循 macOS 习惯，如 `cmd+t`、`cmd+d` | 以 `ctrl+shift` 组合为主 |

只需要基础的终端功能时，macOS 自带的 Terminal 够用。需要处理大量输出、平铺分屏，或者想在多个平台上用同一份配置时，kitty 更合适。

## 维护记录

| 时间 | 修改内容 | 原因 |
| ---- | -------- | ---- |
| 2026-12-10 | 新增「kitty 和 tmux」小节并链接到 tmux 文章；补 `lastmod`；标签去掉 `reprint`，加 `kitty`、`tmux` | 说明 kitty 不能替代 tmux 的地方；按博客编辑规范补齐 front matter |
| 2026-12-12 | 新增合并标签页为分栏（`detach_window`）、切换布局、新建分栏、重新加载配置的说明；macOS 配置换成当前实际使用的版本；合并重复的安装、字体、主题、快捷键章节；修正 `splits` 布局的描述、行尾注释、不存在的 `kitty @` 命令等错误；Terminal 对比改为表格；标签加 `terminal`、`macos` | 记录新增的分栏快捷键和用法；原文重复内容多，部分配置和命令有误 |
