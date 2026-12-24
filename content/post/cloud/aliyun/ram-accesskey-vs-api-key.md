---
title: "Aliyun RAM: AccessKey vs API Key 两种凭证的区别"
author: "-"
date: 2026-12-02T13:19:05+08:00
lastmod: 2026-12-16T15:30:18+08:00
url: aliyun-ram-accesskey-vs-api-key
categories:
  - cloud
tags:
  - aliyun
  - ram
  - security
  - remix
  - AI-assisted
---

[阿里云使用笔记](./aliyun.md)

阿里云 RAM 用户的「凭证管理」页上有两种可以给程序用的凭证：AccessKey 和 API Key。两者都是长期凭证，都能让程序代表这个 RAM 用户调用云服务的 API，区别在于能用在多大的范围、能活多久。

## 一句话区别

- AccessKey：这个 RAM 用户的「通用钥匙」，能调用它被授权的所有云服务。
- API Key（OpenAPI 里叫 ServiceCredential，服务凭证）：创建时绑定**一个**云服务的「专用钥匙」，只能调用这一个服务的 API，并且可以设置过期时间。

## 对比

| 对比项 | AccessKey | API Key |
| --- | --- | --- |
| 服务范围 | 不限，RAM 用户被授权的服务都能调用 | 创建时绑定单一云服务，之后不能改 |
| 实际权限 | 等于 RAM 用户的全部权限 | RAM 用户的权限 ∩ 该云服务的范围 |
| 谁能创建 | 主账号和 RAM 用户 | 只有 RAM 用户，主账号不能创建 |
| 数量上限 | 每个身份 2 个 | 每个 RAM 用户在每个云服务下 2 个，不能提额 |
| 有效期 | 长期有效，没有内置过期 | 1–36600 天或永不过期，过期后永久失效，只能删了重建 |
| 典型用途 | 通用 OpenAPI / SDK 调用、跨服务编排、CI/CD、OpenTofu | AI 模型调用、接入第三方平台或开发工具、需要按服务隔离 |

两者有一点相同：Secret 都只在创建时显示一次，关掉弹窗就再也看不到，丢了只能删掉重建。

## 各自解决什么问题

### AccessKey：让程序以 RAM 用户的身份调用任意 API

AccessKey 是一对 ID + Secret。程序用 Secret 对每个请求做签名，把 ID 和签名发给阿里云，Secret 本身不在网络上传输。阿里云按这个 RAM 用户挂的权限策略判断能不能做。

它解决的是「程序需要一个身份」的问题，而且这个身份要通用：同一套凭证可以管 ECS、OSS、VPC、RAM……所以 OpenTofu、aliyun CLI、ossutil、各语言 SDK 默认都用它。

代价是范围大：AccessKey 泄露，等于这个 RAM 用户能做的事都能被别人做。所以要配合两件事：

- 给 RAM 用户只授予需要的权限（最小权限），而不是靠凭证本身来限制；
- 定期轮换。阿里云建议 90 天左右换一次，并且可以设置「闲置多久自动禁用」（默认 730 天，可改为 365、180、90 天）。

### API Key：把泄露的影响限定在一个服务里

API Key 解决的是另一种场景：凭证要交给一个只用某一个服务的地方，比如一个 AI 应用、一个第三方平台、一个开发工具插件。这些地方保存凭证的方式未必可控，泄露的概率更高。

如果给它一个 AccessKey，泄露后对方能调用 RAM 用户被授权的所有服务；给一个 API Key，泄露后对方最多只能调用那一个服务，而且到期自动失效。即使这个 RAM 用户本身有多个服务的权限，API Key 也只在绑定的服务里生效。

使用时注意：

- 能选哪些云服务，以创建时「云服务」下拉框里列出的为准（也可以用 `ListServiceCredentialServices` 查），不是所有服务都支持；
- 调用方式（放在哪个请求头里等）由各云服务自己的文档规定，RAM 文档里没有统一说明；
- 服务范围创建后不能改，换服务就新建一个、删掉旧的；
- 删除前要先禁用；
- 默认需要在 RAM 安全设置里打开「允许 RAM 用户自主管理 API Key」，或者由管理员用策略授权。阿里云建议生产环境关掉全局开关，改用自定义策略。

另外，阿里云百炼（大模型服务）控制台里也有叫「API Key」的东西，那是百炼自己的密钥体系，和 RAM 用户详情页里的 API Key 不是同一个功能，不要混淆。

## 怎么选

1. 先确认目标服务是否在 API Key 支持的列表里。不在，就只能用 AccessKey。
2. 要用到多个服务，或者给 OpenTofu、CI/CD、自动化脚本用：用 AccessKey，靠给 RAM 用户授最小权限来控制范围，并定期轮换。
3. 只用一个服务，尤其是要交给第三方平台或 AI 工具：优先用 API Key，并设置有效期。
4. 不管哪种，都不要给主账号创建凭证，给每个用途建一个专用的 RAM 用户。

## 一个例子

我给 ENX 的词典文件建了一个 OSS bucket，ser8 负责上传，服务器负责下载，于是建了两个 RAM 用户：

| RAM 用户 | 权限策略 | 凭证 |
| --- | --- | --- |
| `enx-dictionaries-writer` | 只能对 `bucket/wiktionary/*` 上传和读取 | AccessKey |
| `enx-dictionaries-reader` | 只能对 `bucket/wiktionary/*` 读取 | AccessKey |

这里用 AccessKey，因为 ossutil 这类工具走的是签名方式。范围控制放在 RAM 用户的策略上：每个用户只有一个前缀、一个方向的权限，即使 AccessKey 泄露，也只影响这一个目录。用户和策略由 OpenTofu 管理，AccessKey 在控制台生成后直接存进密码管理器，不经过 OpenTofu，这样 Secret 不会留在 state 文件里。

OSS 的基本用法见 [Aliyun OSS 与 ossutil](./oss.md)，AWS 那边的对应概念见 [AWS IAM](../aws/iam.md)。

## 参考

- [服务凭证管理（API Key）- 阿里云 RAM 文档](https://help.aliyun.com/zh/ram/user-guide/service-credential-management-api-key/)
- [创建 API Key - 阿里云 RAM 文档](https://help.aliyun.com/zh/ram/user-guide/create-api-key)
- [访问密钥（AccessKey）常见问题 - 阿里云 RAM 文档](https://help.aliyun.com/zh/ram/support/faq-about-accesskey-pairs)

## 维护记录

| 时间 | 修改内容 | 原因 |
| ---- | -------- | ---- |
| 2026-12-16 | 补充阿里云总览链接并更新 OSS 文章链接 | 串联阿里云笔记 |
