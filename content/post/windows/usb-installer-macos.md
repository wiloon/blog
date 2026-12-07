---
title: "Windows 11 USB Installer on macOS: 在 macOS 上制作 Windows 11 安装 U 盘"
author: "-"
date: 2026-12-07T15:52:03+08:00
lastmod: 2026-12-07T15:52:03+08:00
url: windows-usb-installer-macos
categories:
  - Desktop
tags:
  - windows
  - win11
  - macos
  - usb
  - wimlib
  - remix
  - AI-assisted
---

## 背景

手上有一个 Windows 11 ISO 和一个 U 盘，电脑只有一台 MacBook（Apple Silicon），要做一个给 PC 用的 Windows 11 安装 U 盘。其他系统上的做法见 [Windows 安装 U 盘制作总览](./usb-installer.md)。

macOS 上没有 Rufus，Ventoy 也没有 macOS 版本，balenaEtcher 不支持 Windows ISO。用系统自带的 `diskutil`、`hdiutil`、`rsync`，再加上 Homebrew 装的 `wimlib` 就能做。

这次用到的环境：

| 项目 | 值 |
| --- | --- |
| ISO | `Win11_25H2_English_x64_v2.iso`，8.5 GB |
| `install.wim` | 7.6 GB，11 个版本（Home、Pro 等），Build 26200 |
| U 盘 | Kingston DT microDuo 3C，31 GB |
| 电脑 | MacBook，Apple Silicon（arm64） |

## 思路

UEFI 启动需要 FAT32，FAT32 单个文件不能超过 4 GB，而 `install.wim` 有 7.6 GB。所以把 U 盘格式化成 FAT32，其他文件直接复制，`install.wim` 用 `wimlib-imagex split` 拆成几个小于 4 GB 的 `.swm` 文件。Windows 安装程序能直接识别拆分后的文件。

## 1. 安装 wimlib

```bash
brew install wimlib
```

## 2. 找到 U 盘

```bash
diskutil list external physical
```

输出里找到 U 盘的编号，比如 `/dev/disk5`。下一步会清空整个盘，所以要再确认一下型号和大小：

```bash
diskutil info disk5 | grep -E 'Device / Media Name|Disk Size|Protocol'
```

这次的输出是 `DT microDuo 3C`、`31.0 GB`、`USB`，确认是要用的那个 U 盘。

## 3. 格式化成 FAT32

```bash
# Erase the whole disk: MBR partition table + one FAT32 partition labeled WIN11
diskutil eraseDisk MS-DOS WIN11 MBR /dev/disk5
```

- `MS-DOS` 在 U 盘这个大小下就是 FAT32，可以用 `diskutil info disk5s1` 看到 `File System Personality: MS-DOS FAT32`。
- 卷名最多 11 个字符，用大写。
- 分区表用 MBR，UEFI 和老 BIOS 都能启动；只用 UEFI 的话 `GPT` 也可以。

## 4. 挂载 ISO

```bash
hdiutil mount ~/Downloads/Win11_25H2_English_x64_v2.iso
```

挂载点是 `/Volumes/CCCOMA_X64FRE_EN-US_DV9`，不同语言、版本的 ISO 卷名不一样，以实际输出为准。看一下安装镜像的大小：

```bash
ls -l /Volumes/CCCOMA_X64FRE_EN-US_DV9/sources/install.*
```

如果是 `install.esd` 且小于 4 GB，就不用拆分，第 5 步去掉 `--exclude` 全部复制即可，跳过第 6 步。

## 5. 复制除 install.wim 以外的文件

```bash
rsync -rh --exclude=sources/install.wim /Volumes/CCCOMA_X64FRE_EN-US_DV9/ /Volumes/WIN11/
```

这里用 `-r` 而不是 `-a`：FAT32 不支持 Unix 权限和属主，用 `-a` 会报一堆无关的错误。源路径末尾的 `/` 表示复制目录里的内容。

## 6. 拆分 install.wim

```bash
# Split into parts of at most 3800 MiB, written directly to the USB drive
wimlib-imagex split /Volumes/CCCOMA_X64FRE_EN-US_DV9/sources/install.wim /Volumes/WIN11/sources/install.swm 3800
```

这一步最慢。这次写入用了 10 分钟以上，主要受 U 盘写入速度限制。生成的文件：

| 文件 | 大小（字节） |
| --- | --- |
| `install.swm` | 3,462,495,968 |
| `install2.swm` | 3,968,621,895 |
| `install3.swm` | 82,849,076 |

`ls -lh` 会把 `install2.swm` 显示成 4.0G，看精确字节数才能确认它没有超过 FAT32 的上限 4,294,967,295。

## 7. 校验

```bash
# Check that the split parts are complete and readable
wimlib-imagex verify /Volumes/WIN11/sources/install.swm --ref='/Volumes/WIN11/sources/install*.swm'
```

最后一行输出 `was successfully verified` 就说明拆分后的文件完整。也可以看一下里面有哪些版本：

```bash
wimlib-imagex info /Volumes/WIN11/sources/install.swm
```

再确认 UEFI 引导文件在：

```bash
ls /Volumes/WIN11/efi/boot/
# bootx64.efi
```

## 8. 卸载和弹出

```bash
hdiutil unmount /Volumes/CCCOMA_X64FRE_EN-US_DV9
diskutil eject /dev/disk5
```

U 盘做好了，插到 PC 上开机按启动菜单键（常见是 F12，华硕多为 F8 或 Esc，惠普为 F9）选 U 盘启动。

## 注意事项

- Apple Silicon 的 Mac 不能用这个 U 盘装 Windows，只能给 x86 PC 用。
- 目标 PC 需要 UEFI、TPM 2.0 和 Secure Boot，这是 Windows 11 的安装要求。
- 不要用 `dd` 或 balenaEtcher 写 Windows ISO，原因见 [总览](./usb-installer.md#为什么不能直接复制或-dd)。
