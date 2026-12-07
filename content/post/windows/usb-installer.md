---
title: "Windows USB Installer: 制作 Windows 安装 U 盘"
author: "-"
date: 2026-12-07T15:52:03+08:00
lastmod: 2026-12-07T15:52:03+08:00
url: windows-usb-installer
categories:
  - Desktop
tags:
  - windows
  - win11
  - usb
  - iso
  - remix
  - AI-assisted
---

## 概述

这篇是 Windows 安装 U 盘制作的总览，按「在什么系统上做 U 盘」分成几篇子文：

| 制作 U 盘用的系统 | 方法 | 文章 |
| --- | --- | --- |
| macOS | `diskutil` 格式化 FAT32 + `wimlib` 拆分 `install.wim` | [在 macOS 上制作 Windows 11 安装 U 盘](./usb-installer-macos.md) |
| Windows | 微软 Media Creation Tool，或 Rufus | [在 Windows 上制作 Windows 安装 U 盘](./usb-installer-windows.md) |
| Linux | 手动 FAT32 + `wimlib` 拆分，或 WoeUSB-ng | [在 Linux 上制作 Windows 安装 U 盘](./usb-installer-linux.md) |
| Windows / Linux，一个 U 盘放多个 ISO | Ventoy | [Ventoy 多合一启动盘](../other/ventoy.md) |

ISO 从微软官网下载：[Download Windows 11](https://www.microsoft.com/software-download/windows11)。

## 为什么不能直接复制或 dd

Windows 安装 U 盘有两个限制，所有方法都是围绕它们来做的：

1. UEFI 固件一般只认 FAT32 分区上的 `\EFI\BOOT\BOOTX64.EFI`，NTFS 需要额外的驱动（Rufus 的 UEFI:NTFS 就是做这个的）。
1. FAT32 单个文件最大 4 GB（准确说是 4 GiB - 1 字节）。现在的 Windows 11 ISO 里 `sources/install.wim` 通常超过这个大小，比如 25H2 英文版是 7.6 GB。

所以常见做法是二选一：

- U 盘用 FAT32，把 `install.wim` 拆成多个不超过 4 GB 的 `install.swm`、`install2.swm`……，Windows 安装程序能识别这种拆分文件。macOS 和 Linux 上的手动方法都是这样做的。
- U 盘用 NTFS，再加一个小的 FAT32 分区放 UEFI 引导程序。Rufus、WoeUSB-ng 选 NTFS 时是这样做的。

另外两个常见误区：

- 不要用 `dd` 直接把 Windows ISO 写进 U 盘。Linux 发行版的 ISO 大多是 hybrid ISO，可以 `dd`；Windows ISO 不是，写进去不能启动。
- balenaEtcher 只适合 Linux ISO，选 Windows ISO 时它自己也会提示不支持。

## 安装时的注意事项

- Windows 11 要求 UEFI、TPM 2.0 和 Secure Boot。老机器不满足时，可以用 Rufus 做 U 盘并勾选去掉这些检查。
- Apple Silicon（M 系列芯片）的 Mac 不能从这种 U 盘安装 Windows，做好的 U 盘要插到 x86 PC 上用。
- 官方 ISO 里通常包含 Home、Pro 等多个版本，安装时可以选。机器自带数字许可证的话，选对应的版本，联网后会自动激活。
