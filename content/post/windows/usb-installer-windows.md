---
title: "Windows USB Installer on Windows: Media Creation Tool 与 Rufus"
author: "-"
date: 2019-02-02T16:27:38+00:00
lastmod: 2026-12-07T15:52:03+08:00
url: windows-usb-installer-windows
categories:
  - Desktop
tags:
  - windows
  - win11
  - usb
  - rufus
  - remix
  - AI-assisted
aliases:
  - /p13537/
  - /p16040/
  - /usb-win10/
---

## 概述

在 Windows 电脑上制作 Windows 安装 U 盘，有两个常用工具：微软官方的 Media Creation Tool 和开源的 Rufus。其他系统上的做法见 [Windows 安装 U 盘制作总览](./usb-installer.md)。

两种工具都会清空 U 盘，U 盘至少 8 GB。

## Media Creation Tool

微软官方工具，会自己下载 ISO 并写入 U 盘，不需要事先准备 ISO。

1. 打开 [Download Windows 11](https://www.microsoft.com/software-download/windows11)，在 Create Windows 11 Installation Media 下下载 Media Creation Tool。Windows 10 在 [Download Windows 10](https://www.microsoft.com/software-download/windows10) 页面。
1. 运行后选择语言和版本，介质类型选 USB flash drive，再选 U 盘。
1. 等待下载和写入完成。

## Rufus

[Rufus](https://rufus.ie/) 用已有的 ISO 制作 U 盘，速度快，也能去掉 Windows 11 的一些安装限制。

1. 插入 U 盘，打开 Rufus，在 Device 里选中它。
1. Boot selection 点 SELECT 选 ISO 文件。没有 ISO 的话，可以把按钮切换成 DOWNLOAD，直接从微软下载。
1. Partition scheme 选 GPT，Target system 为 UEFI (non CSM)。目标机器很老、只支持传统 BIOS 时才选 MBR。
1. File system 保持默认的 NTFS。`install.wim` 超过 4 GB，Rufus 会额外写一个 UEFI:NTFS 小分区用来 UEFI 启动。
1. 点 START，会弹出 Windows User Experience 对话框，按需勾选：
   - 去掉 4 GB 内存、Secure Boot 和 TPM 2.0 的要求（老机器装 Windows 11 时用）。
   - 去掉必须登录微软账户的要求，并可预先填一个本地账户名。
   - 关闭数据收集、关闭 BitLocker 自动设备加密等。
1. 等待写入完成。

## 注意事项

- 不要用 `dd` 类工具直接写 Windows ISO，写出来不能启动，原因见 [总览](./usb-installer.md#为什么不能直接复制或-dd)。
- 想在一个 U 盘里放多个 ISO，可以用 [Ventoy](../other/ventoy.md)。

## 维护记录

| 时间 | 修改内容 | 原因 |
| --- | --- | --- |
| 2026-12-07 | 从 `cs/usb-win10.md` 移到 `windows/usb-installer-windows.md`，url 改为 `windows-usb-installer-windows` 并保留旧 url 为 alias；重写为 Media Creation Tool 和 Rufus 的步骤；挂到 Windows 安装 U 盘总览下 | 原文只有 Win10 的两个链接，没有步骤；整理为 Windows 安装 U 盘系列的子文 |
