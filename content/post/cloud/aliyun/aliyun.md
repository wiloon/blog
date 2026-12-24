---
title: "Alibaba Cloud 阿里云使用笔记"
author: "-"
date: 2026-12-16T15:30:18+08:00
lastmod: 2026-12-16T15:30:18+08:00
url: aliyun
categories:
  - cloud
tags:
  - aliyun
  - remix
  - AI-assisted
---

这篇是阿里云服务笔记的入口。按要解决的问题找对应文章。

## 网站托管与分发

- [ESA Pages 静态网站托管](./esa-pages.md)介绍 ESA 的边缘加速与安全能力，以及如何从 GitHub 构建网站、接入自定义域名和估算费用。
- [OSS 对象存储与 ossutil](./oss.md)记录如何用命令行访问对象存储。适合已经有构建产物、需要上传文件的场景。

## 账号与权限

- [RAM 的 AccessKey 和 API Key](./ram-accesskey-vs-api-key.md)说明两种凭证的权限范围、有效期，以及程序访问 OSS 时怎么选。

## 计算、容器与 DNS

- [在云主机上安装 Arch Linux](../../linux/archlinux-aliyun.md)记录了在阿里云 ECS 上安装系统的过程。
- [阿里云 Docker 镜像加速旧笔记](./docker-mirror.md)记录了 Docker 客户端的镜像加速配置。
- [ddns-go 与 aliyun-ddns-cli](../../network/ddns-go-and-aliyun-ddns-cli.md)记录了动态更新 DNS 记录的工具。
