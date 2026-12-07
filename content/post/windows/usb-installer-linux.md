---
title: "Windows USB Installer on Linux: wimlib 与 WoeUSB-ng"
author: "-"
date: "2020-09-07 16:14:43"
lastmod: 2026-12-07T15:52:03+08:00
url: windows-usb-installer-linux
categories:
  - Desktop
tags:
  - windows
  - win11
  - linux
  - usb
  - wimlib
  - woeusb
  - remix
  - AI-assisted
aliases:
  - /post/windows/windows-install/
---

## 概述

在 Linux 上制作 Windows 安装 U 盘，可以手动做（FAT32 + `wimlib` 拆分 `install.wim`），也可以用 WoeUSB-ng。其他系统上的做法见 [Windows 安装 U 盘制作总览](./usb-installer.md)。

手动方法和 [macOS 上的做法](./usb-installer-macos.md) 思路相同，只是换成 Linux 的命令。

## 手动制作：FAT32 + wimlib

安装 wimlib：Arch 上是 `wimlib` 包，Debian / Ubuntu 上是 `wimtools` 包。

```bash
# Find the USB device, e.g. /dev/sdX — everything on it will be erased
lsblk

# New GPT partition table with one FAT32 partition
sudo wipefs -a /dev/sdX
sudo parted /dev/sdX --script mklabel gpt mkpart WIN11 fat32 1MiB 100%
sudo mkfs.vfat -F 32 -n WIN11 /dev/sdX1

# Mount the ISO read-only and the USB partition
sudo mkdir -p /mnt/iso /mnt/usb
sudo mount -o loop,ro Win11.iso /mnt/iso
sudo mount /dev/sdX1 /mnt/usb

# Copy everything except install.wim, then split install.wim into <4GB parts
sudo rsync -rh --exclude=sources/install.wim /mnt/iso/ /mnt/usb/
sudo wimlib-imagex split /mnt/iso/sources/install.wim /mnt/usb/sources/install.swm 3800

# Flush writes and unmount
sync
sudo umount /mnt/usb /mnt/iso
```

如果 ISO 里是小于 4 GB 的 `install.esd`，就不需要拆分，去掉 `--exclude` 全部复制即可。

## WoeUSB-ng

WoeUSB-ng 是 WoeUSB 的后续项目（原来的 WoeUSB 已停止维护），有命令行和图形界面：

```bash
# CLI: write the ISO to the whole device, using NTFS for files over 4GB
sudo woeusb --device Win11.iso /dev/sdX --target-filesystem NTFS

# GUI
woeusbgui
```

项目地址：[WoeUSB-ng](https://github.com/WoeUSB/WoeUSB-ng)。

## 注意事项

- 不要用 `dd` 直接写 Windows ISO，写出来不能启动，原因见 [总览](./usb-installer.md#为什么不能直接复制或-dd)。
- 想在一个 U 盘里放多个 ISO，可以用 [Ventoy](../other/ventoy.md)。

## 维护记录

| 时间 | 修改内容 | 原因 |
| --- | --- | --- |
| 2026-12-07 | 文件从 `windows-install.md` 改名为 `usb-installer-linux.md`，标题和 url 更新，保留旧路径为 alias；补充 FAT32 + wimlib 手动步骤和 WoeUSB-ng 用法；WSL 链接已在 [WSL](../linux/wsl.md) 中，删除；Hyper-V 命令移到 [windows basic](./windows-basic.md)；挂到 Windows 安装 U 盘总览下 | 原文只有一句 WoeUSB 介绍，且混入了 WSL、Hyper-V 等无关内容 |
