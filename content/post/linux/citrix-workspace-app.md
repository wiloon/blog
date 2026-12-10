---
title: "Citrix Workspace App for Linux"
author: "-"
date: 2012-11-25T08:15:17+00:00
lastmod: 2026-12-10T07:15:28+08:00
url: citrix
categories:
  - Linux
tags:
  - citrix
  - ubuntu
  - remix
  - AI-assisted
---
## 安装、卸载和升级

查看已安装的版本：

```bash
dpkg --list | grep -i icaclient
```

下载地址：<https://www.citrix.com/downloads/workspace-app/linux/workspace-app-for-linux-latest.html>

安装下载好的 deb 包：

```bash
# sudo apt install -f ./icaclient_<version>._amd64.deb
sudo apt install -f ./icaclient_25.05.0.44_amd64.deb
```

## Ubuntu 24.04

在 Ubuntu 24.04 上运行 Citrix Workspace app 需要 `libwebkit2gtk-4.0`，24.04 的源里没有，要临时加入 22.04（jammy）的源装上，装完再把源删掉。

x64：

```bash
# Add jammy repositories temporarily
sudo apt-add-repository deb http://us.archive.ubuntu.com/ubuntu jammy main
sudo apt-add-repository deb http://us.archive.ubuntu.com/ubuntu jammy-updates main
sudo apt-add-repository deb http://us.archive.ubuntu.com/ubuntu jammy-security main

sudo apt install libwebkit2gtk-4.0-dev

# Remove the jammy repository after installing
sudo apt-add-repository -r deb http://us.archive.ubuntu.com/ubuntu jammy main
```

arm64：

```bash
# Add jammy repositories temporarily
sudo apt-add-repository deb [arch=arm64] http://us.archive.ubuntu.com/ubuntu jammy main
sudo apt-add-repository deb [arch=arm64] http://us.archive.ubuntu.com/ubuntu jammy-updates main
sudo apt-add-repository deb [arch=arm64] http://us.archive.ubuntu.com/ubuntu jammy-security main

sudo apt install libwebkit2gtk-4.0-dev

# Remove the jammy repository after installing
sudo apt-add-repository -r deb [arch=arm64] http://us.archive.ubuntu.com/ubuntu jammy main
```

## 维护记录

| 时间 | 修改内容 | 原因 |
| ---- | -------- | ---- |
| 2026-12-10 | 文件从 `ai/claude-cli.md` 移到 `linux/citrix-workspace-app.md`；标题改为 Citrix Workspace App for Linux；分类改为 Linux；标签去掉 `reprint`；命令放进代码块 | 文件名和分类与内容不符（内容是 Citrix，不是 Claude CLI） |
