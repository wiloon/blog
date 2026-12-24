---
title: "Alibaba Cloud ESA Pages 静态网站托管"
author: "-"
date: 2026-12-16T15:30:18+08:00
lastmod: 2026-12-16T15:30:18+08:00
url: aliyun-esa-pages
categories:
  - cloud
tags:
  - aliyun
  - esa
  - static-site
  - nextjs
  - remix
  - AI-assisted
---

[阿里云使用笔记](./aliyun.md)

阿里云 ESA 的全称是 Edge Security Acceleration（边缘安全加速）。它把网站访问接到边缘网络，在边缘节点上缓存静态内容、处理 HTTPS，并提供 WAF 等防护能力。已有源站的网站也可以单独接入 ESA，例如让 ESA 分发部署在 ECS 或 OSS 上的内容。 [ESA 产品介绍][esa]

Pages 是 ESA 内的部署服务，在控制台的「边缘计算和 AI → 函数和 Pages」中管理。Pages 可以从 Git 仓库获取代码、执行构建，再把生成的 HTML、CSS、JavaScript 和图片托管到边缘网络。纯静态网站可以直接由 Pages 提供这些文件，不需要单独开一台 ECS 或建一个 OSS Bucket。需要在请求时执行代码的项目还可以使用边缘函数。 [函数和 Pages 概览][pages]

## 从代码发布静态网站

发布链路是 GitHub 提交 → ESA 安装依赖并构建 → Pages 发布产物。访问链路是浏览器 → ESA 边缘节点 → 已发布的静态文件。一次发布之后，同一份产物可以服务多次访问。

1. 在「函数和 Pages」中创建 Pages 项目，授权 GitHub 仓库并选择生产分支。生产分支的新提交会触发构建和部署。非生产分支构建可按需开启。
2. 配置根目录、安装命令、构建命令、Node.js 版本和静态资源目录。若仓库已有 `esa.jsonc`，先核对其中是否覆盖了控制台的同名构建项。
3. 等待首次部署，打开 Pages 提供的访问地址。先验证首页、静态资源、子页面直达和不存在路径返回的状态码。 [导入 GitHub 仓库][github] · [构建配置][build]

### 用同一个 Next.js 仓库发布中文版

如果英文站和中文站共用一个仓库，可以给中文项目单独设置 `SITE_LOCALE=zh`，由构建选择中文内容、公司信息和站点配置。以使用 npm 和 Next.js 静态导出的项目为例，安装命令可以用 `npm ci`，构建命令选项目现有的静态构建脚本，产物目录填实际生成 HTML 的目录。Next.js 默认导出到 `out/`，已有自定义输出目录的项目以本地构建结果为准。如果英文站已有固定输出英文的包装脚本，中文项目应调用支持语言环境变量的构建入口。 [Next.js 静态导出][next-export] · [Pages 构建配置][build]

例如用 `trailingSlash: true` 导出时，`/work/example/` 对应 `work/example/index.html`。验证时直接打开这类地址并刷新，再访问一个不存在的地址，确认返回 HTTP 404。多页官网可以配置 `404Page`，由 Pages 返回导出的 `404.html`。SPA 才使用将未命中路径返回到首页并给出 HTTP 200 的策略。 [ESA HTML 路由][html] · [找不到资源时的处理][build]

## 自定义域名和中国内地节点

先用平台提供的访问地址验证产物。绑定正式域名时，账号下需要有已完成接入、处于可用状态的 ESA 站点，再把指定主机名绑定到 Pages 项目。绑定后检查 DNS、HTTPS 证书和预期的域名跳转。若更换权威 DNS，记得同步原有的邮箱等解析记录。 [Pages 域名配置][domain] · [接入 ESA 站点][site-access]

面向中国内地访客时，先决定要不要使用中国内地节点。选择包含中国内地的加速区域，域名须完成 ICP 备案。域名后缀及注册商和 ESA 节点区域是各自独立的设置。 [ESA 站点接入常见问题][region]

## 构建和访问分别算账

| 项目 | 免费档 | 主要限制 |
| --- | --- | --- |
| 计算 AI 订阅 | 0 元/月，每月 100 Credits。构建扣 0.6 Credits/分钟 | 免费版同时跑 1 个构建，单次最多 20 分钟。Credits 由构建、边缘函数和 KV 共享，用尽后相关服务停止且不会自动转为付费 |
| ESA 站点套餐 | 0 元/月，套餐内的访问流量和请求数量不计费 | 通常每个账号限购 1 个，峰值带宽和单请求速率有限制，无 SLA |

表中为 2026 年 12 月核对的公开规则。只构建静态站点、没有函数或 KV 用量时，每月 100 Credits 约可覆盖 166 分钟构建。一次构建若需 3 分钟，每月构建 20 次就是 36 Credits。访客读取已发布的静态文件不会触发构建，因此访问人数增加也不会直接耗掉这笔构建额度。 [计算 AI 订阅计费][billing] · [ESA 免费站点套餐][free]

更新不频繁的公司展示站，可以先用免费档验证构建时长和访问表现。正式上线时，是否继续用免费档还取决于能接受的访问稳定性。官方把免费站点套餐定位于测试及非核心场景。付费站点基础版标价 9.90 元/月，公开价格含每月 50 GB 流量，超出部分按 0.198 元/GB 计费。 [ESA 免费站点套餐][free] · [ESA 站点套餐价格][site-price]

[esa]: https://help.aliyun.com/zh/edge-security-acceleration/esa/product-overview/what-is-esa
[pages]: https://help.aliyun.com/zh/edge-security-acceleration/esa/user-guide/what-is-functions-and-pages
[github]: https://help.aliyun.com/zh/edge-security-acceleration/esa/user-guide/connect-pages-to-github
[build]: https://help.aliyun.com/zh/edge-security-acceleration/esa/user-guide/build-pages
[next-export]: https://nextjs.org/docs/app/guides/static-exports
[html]: https://help.aliyun.com/zh/edge-security-acceleration/esa/user-guide/html-processing
[domain]: https://help.aliyun.com/zh/edge-security-acceleration/esa/user-guide/trigger
[site-access]: https://help.aliyun.com/zh/edge-security-acceleration/esa/getting-started/add-your-website-to-esa
[region]: https://help.aliyun.com/zh/edge-security-acceleration/esa/support/site-access-related-issues
[billing]: https://help.aliyun.com/zh/edge-security-acceleration/esa/user-guide/functions-and-pages-billing
[free]: https://help.aliyun.com/zh/edge-security-acceleration/esa/product-overview/free-plan
[site-price]: https://help.aliyun.com/zh/edge-security-acceleration/esa/product-overview/basic-package-fee
