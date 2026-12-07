---
author: "-"
date: "2021-02-11T17:41:09+08:00"
title: ventoy, 安装盘, 多合一启动盘制作工具, 多个系统 Win/PE/Linux 镜像装在1个U盘里
url: ventoy
categories:
  - Linux
tags:
  - ventoy
  - iso
  - remix
  - AI-assisted
lastmod: 2026-12-07T15:52:03+08:00
---

## ventoy, 安装盘, 多合一启动盘制作工具, 多个系统 Win/PE/Linux 镜像装在 1 个 U 盘里

ventoy 是一款国人开发的新一代多 ISO 启动引导程序，这款工具最大的优点就是无需格式化优盘，用户只需要将所需的 ISO 镜像文件拷贝至优盘中即可在Ventoy 界面中选择自己想要的 ISO 镜像文件。

## Ventoy 五大优势

- 广泛兼容：支持包括 Windows 10、Windows 8.1、Windows 7、WinPE 系统以及 Ubuntu 等多种 Linux 发行版。
- 无需格盘：该工具可以直接安装到U盘上且不需要将其他镜像刻录U盘，用户需要做的仅仅是将ISO复制到U盘中。
- 启动兼容：无差别支持Legacy BIOS 和UEFI模式，无论你的电脑主板使用什么模式Ventoy都可以自动检测识别。
- 大型文件：该工具也支持将超过4GB的镜像文件复制到U盘，这点很重要因为Windows 10 镜像文件已超过4GB。
- 其他优势：可并存多个操作系统镜像无需每次使用重新格盘刻录、启动过程中支持写保护、版本升级不丢失数据。

### 安装命令

```bash
yay -S ventoy-bin

# Or download the Linux release tarball from ventoy.net and run:
sudo ./Ventoy2Disk.sh -i /dev/sdX

# Then copy ISO files to the first partition of /dev/sdX
```

[https://www.ventoy.net/](https://www.ventoy.net/)

Ventoy 安装程序只有 Windows 和 Linux 版本，没有 macOS 版本。在 Mac 上制作 Windows 安装 U 盘见 [在 macOS 上制作 Windows 11 安装 U 盘](../windows/usb-installer-macos.md)，其他方法见 [Windows 安装 U 盘制作总览](../windows/usb-installer.md)。

## WinPE ISO

[https://www.ventoy.net/en/distro_iso/winpe.html](https://www.ventoy.net/en/distro_iso/winpe.html)

## 维护记录

| 时间 | 修改内容 | 原因 |
| --- | --- | --- |
| 2026-12-07 | 说明 Ventoy 没有 macOS 版本，链接到 Windows 安装 U 盘总览；代码块注释改为英文，去掉过时的版本号 | 整理 Windows 安装 U 盘系列文章 |
