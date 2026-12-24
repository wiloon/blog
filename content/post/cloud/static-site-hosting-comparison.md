---
title: "Static Site Hosting 选型：阿里云 ESA Pages、OSS、Cloudflare Pages 与 AWS S3"
author: "-"
date: 2026-12-16T12:29:47+08:00
lastmod: 2026-12-16T12:29:47+08:00
url: static-site-hosting-comparison
categories:
  - cloud
tags:
  - static-site
  - aliyun
  - cloudflare
  - aws
  - nextjs
  - original
  - AI-assisted
draft: true
---

Starlabrys 的美国公司官网已经部署在 Cloudflare Pages。大连公司官网沿用同一套 Next.js 代码，计划使用阿里云注册的 `starlabrys.cn`。两站共用组件，构建时用 `SITE_LOCALE` 选择内容、公司信息和正式域名。中文首页、案例和联系方式已经可以导出为 HTML、CSS、JavaScript 和图片，官网上线后无需常驻 Node.js。可选的项目顾问使用独立 API，可以在首版关闭。

两站可以沿用同一种静态构建方式，各自选托管服务。美国站继续用 Cloudflare Pages。中文站如果希望保留 Git 合并后自动发布的体验，优先验证阿里云 ESA Pages。若更看重用量计费和由自己的 CI 控制发布，可以选阿里云 OSS。

## 四种方案对比

| 方案 | 构建、发布与回滚 | 域名和 HTTPS | 中国大陆访问 | 成本主要看什么 |
| --- | --- | --- | --- | --- |
| [阿里云 ESA Pages][esa-git] | 连接 GitHub，按分支构建，生产分支自动发布。可在平台管理部署版本 | 域名接入 ESA 站点并配置边缘证书，支持绑定根域名 | 选含中国内地节点的服务区域，域名需完成 ICP 备案 | ESA 站点套餐与流量，加上函数和 Pages 的构建等额度 |
| [阿里云 OSS][oss-website] | 本地或 CI 构建后上传，预览和整站回滚由发布流程管理 | 直出 HTML 需绑定自定义域名并配置证书。可另接 CDN | 中国内地 Bucket 绑定自定义域名需 ICP 备案，可再接国内 CDN | 存储、请求和流出流量。加 CDN 后还要计入分发和回源相关费用 |
| [Cloudflare Pages][cf-git] | Git 推送触发构建，支持分支预览和生产部署回滚 | 支持自定义域名和 HTTPS。根域名接入 Cloudflare DNS，子域名可用外部 DNS 配置 CNAME | 普通 Pages 走全球网络。中国大陆节点属于单独的 China Network 产品，需另行确认 Pages 扩展能力 | 免费版有构建等限额。纯静态请求免费且不限量，使用 Functions 时另看相应计费 |
| [AWS S3][s3-website] | 本地或 CI 构建后上传，预览和整站回滚由发布流程管理 | S3 网站端点只支持 HTTP。生产环境可用 CloudFront 提供 HTTPS，配合 OAC 让 Bucket 保持私有 | 全球版和 AWS 中国区分开。使用 CloudFront China 需要按中国区流程办理域名 ICP 备案 | S3 存储和请求，加上实际使用的 CloudFront 套餐或用量 |

## 费用与免费额度

以下为 2026 年 12 月核对的公开价格。阿里云以人民币计价，Cloudflare 和 AWS 全球站以美元计价。示例费用只算托管相关项目，域名续费、第三方证书、独立 API 和外部 CI 费用另算。

### 阿里云 ESA Pages

ESA 的产品组成、GitHub 构建和域名接入步骤见 [ESA Pages 静态网站托管](./aliyun/esa-pages.md)。

正式域名接入时，分开看两份账。ESA **站点套餐**负责域名接入和访客流量，**计算 AI 订阅**负责 Pages 的构建，以及项目实际调用的边缘函数和 KV。两边都有免费档，可以先在测试环境验证。 [ESA 域名接入条件][esa-trigger] · [站点套餐费用][esa-site-price] · [函数和 Pages 计费][esa-billing]

| ESA 站点套餐 | 月费 | 完整月的流量与超额 |
| --- | ---: | --- |
| 免费版 | 0 元 | 流量和请求不计费，每账号可绑定一个免费站点，带宽和单请求速率受限，无 SLA |
| 基础版 | 9.90 元 | 含 50 GB，超出后 0.198 元/GB |
| 标准版 | 375 元 | 含 500 GB，超出后 0.75 元/GB |
| 高级版 | 3,600 元 | 含 3,000 GB，超出后 1.20 元/GB |
| 企业版 | 定制 | 按合同 |

付费站点套餐的流量按自然月发放，首月按剩余时间折算。计费量包含访客与 ESA 节点之间的请求和响应字节。正式官网可以从基础版估算，免费站点套餐适合预览和测试。 [站点免费套餐][esa-site-free] · [流量与超额规则][esa-site-price]

| 函数和 Pages 的计算 AI 订阅 | 月费 | 每月 Credits | 用尽后 |
| --- | ---: | ---: | --- |
| 免费版 | 0 元 | 100 | 阿里云文档标明相关服务停止，等额度刷新或升级，无自动超额扣费 |
| 高级版 | 39.90 元 | 200 | 超出部分按量付费 |
| 企业版 | 199 元 | 1,000 | 超出部分按量付费 |

每次构建按耗时扣 **0.6 Credits/分钟**。付费档超额价为 **0.12 元/分钟**。边缘函数和 KV 共用 Credits，其中边缘函数的超额价是 **5 元/百万次**，KV 按读写请求和存储量计费。只发布 HTML、CSS、JavaScript 和图片时，可以按构建用量估算计算费用。若唯一用量是构建，免费版的 100 Credits 约够 **166 分钟/月**，单次构建上限仍是 20 分钟。免费档的中断规则应纳入正式站预算。 [计算 AI 订阅、用量和停止规则][esa-billing]

举例，一个完整月内构建 20 次、每次 3 分钟，总计 60 分钟，扣 36 Credits。若访客流量为 10 GB，采用「站点基础版 + 计算免费版」预计 **9.90 元/月**，前提是控制台允许搭配且账户还有相应额度。采用「站点基础版 + 计算高级版」预计 **49.80 元/月**，此例没有超额费用。如果当月访客流量升到 60 GB，站点基础版另收 **1.98 元**，而构建额度仍单独计算。 [站点套餐费用][esa-site-price] · [函数和 Pages 计费][esa-billing]

### 阿里云 OSS

首次开通 OSS 的合资格实名用户可领取三个月试用包，含 **20 GB 标准本地冗余存储、2 GB 外网流出和 20 万次请求**。文档另列一些境外地域可叠加的每月免费存储或流量，杭州不在所列地域。试用用完或到期后，存储按容量和占用时间、请求按次数、外网流出按 GB 计费，也可以用相应资源包抵扣。若前面加 CDN，还要分别看 CDN 分发及 OSS 回源费用。 [OSS 新用户试用][oss-trial] · [OSS 计费][oss-billing] · [CDN 与 OSS 计费][oss-cdn]

以阿里云杭州计费示例的标准同城冗余存储价格估算，**1 GB 存一个月、10 万次 GET、10 GB 外网流出**分别约 0.15 元、0.10 元和 5 元，合计约 **5.25 元/月**。这里按无试用抵扣、OSS 直接服务访客估算，上传请求另计。这个用量下账单主要来自流量。 [OSS 计费示例][oss-example]

### Cloudflare Pages

免费版为 **0 美元/月**，每月最多 **500 次构建**，一次只跑一个构建任务，每次最多 20 分钟。纯静态资源请求在免费和付费计划中都不单独收费，文档也没有对这类请求设数量上限。免费版构建配额用完时，可以等额度重置或升级。Pro 和 Business 每月分别支持 5,000 和 20,000 次构建，公开月付价分别为 **25 和 250 美元/月**，年付折合每月 20 和 200 美元。使用 Pages Functions 时，函数请求按 Workers 的额度和计费规则处理。 [构建配额][cf-limits] · [静态请求与函数计费][cf-billing] · [Cloudflare 套餐][cf-price]

### AWS S3 + CloudFront

S3 全球站按地域和存储类型收取存储、读写请求及适用的传输费。以美国东部标准存储的 AWS 示例为参考，存储约 **0.023 美元/GB·月**，GET 约 **0.0004 美元/千次**，PUT 约 **0.005 美元/千次**。符合条件的新 AWS 账户注册可获得 100 美元 AWS Credits，完成指定活动后还可再获得至多 100 美元。免费账户最长可用六个月，或到 Credits 用完为止。年度预算应以用量单价为基准，新账户额度单独抵扣。 [S3 公开定价][s3-price] · [AWS S3 单价示例][s3-storage-example] · [AWS S3 PUT 示例][s3-put-example] · [AWS Free Tier][aws-free]

CloudFront 全球站另有两个计费选择。**按量计费**每月含 **1 TB 外网流出、1,000 万次 HTTP/HTTPS 请求和 200 万次 CloudFront Functions 调用**的免费额度，超出部分按流量目的地和使用项计价。**固定月费**另有每个分配 0 美元/月的 Free 档，含 **100 GB 流量和 100 万次请求**，Pro 公开价为 **15 美元/月**。两个模式的额度分别适用，S3 源站的存储和请求还需按所选模式及抵扣规则核算。AWS 中国区有独立的价格和账户体系，全球站新账户 Credits 不适用于中国区。 [CloudFront 按量计费][cf-aws-usage] · [CloudFront 固定月费][cf-aws-price] · [固定月费额度][cf-aws-flat] · [AWS 全球站新账户权益范围][aws-free-regions]

## 阿里云 ESA Pages

ESA Pages 和现有美国站的发布流程最接近。连接同一个 GitHub 仓库，为中文项目设置自己的构建命令和产物目录。生产分支更新后由平台构建和发布。先用预览地址检查中文产物，再给正式域名接入 ESA。选包含内地节点的区域前，要核对 `starlabrys.cn` 的备案状态。该域名是否已备案，以备案系统的记录为准。 [GitHub 构建配置][esa-git] · [域名绑定][esa-domain] · [ESA 站点接入][esa-region]

项目用 Next.js 的 `output: "export"` 和 `trailingSlash: true`。比如 `/work/ai-log-analysis/` 在产物里对应 `work/ai-log-analysis/index.html`。ESA 默认的 HTML 路由支持这种目录索引。当前检查的中文预览产物有 236 个文件，最大文件约 0.2 MiB，低于文档列出的 2,000 个文件和单文件 25 MB 上限。接入时还要验证平台的 Node.js 构建环境能跑通项目所用版本，并实际检查案例页直达、刷新和 404。 [ESA HTML 路由][esa-html] · [ESA 平台限制][esa-limits]

## 阿里云 OSS

OSS 接收构建后的公开文件。可以先用现有 CI 构建中文站，再将产物上传到单独的 Bucket。启用静态网站托管，将首页设为 `index.html`，开启子目录首页，将错误页设为 `404.html` 并返回 404。然后绑定自定义域名和 HTTPS 证书。若使用内地 Bucket，先完成域名备案。需要边缘分发时，可以在 OSS 前面接 CDN，再按流量和回源成本评估。 [OSS 静态网站托管][oss-website] · [OSS 自定义域名 HTTPS][oss-https] · [CDN 与 OSS 计费][oss-cdn]

发布流程可以保存每次构建产物，出问题时重新发布上一版，并按需刷新 CDN 缓存。更新时先上传新静态资源，再切换 HTML，保留上一版页面引用的资源直到旧缓存过期。这样，发布期间仍在使用旧页面的浏览器可以继续加载对应的文件。

## Cloudflare Pages

美国站已经使用 Git 集成，日常改动可以走预览再发布，生产出问题可以回滚到先前的成功生产部署。根域名绑定 Pages 需要将该域的权威 DNS 接入 Cloudflare。用 `www` 等子域名时，则可以在现有 DNS 服务商处添加 CNAME，域名注册也可以留在原服务商。 [Git 集成][cf-git] · [生产回滚][cf-rollback] · [自定义域名][cf-domain]

中文站也可以用同一套方式构建并绑定域名。若主要读者在中国大陆，选择它之前应从实际访问网络测首页、图片和案例页。全球 Pages 项目使用自定义域名也不会自动获得中国大陆节点。 [Cloudflare China Network FAQ][cf-china]

## AWS S3 和 CloudFront

S3 的网站端点可以提供公开的静态网页，但只支持 HTTP。公司官网使用自定义域名时，可以由 CloudFront 提供 HTTPS，以普通 S3 Bucket 为源站，用源站访问控制（OAC）授权 CloudFront 读取。文件仍由自己的 CI 上传。CloudFront 的默认根对象负责 `/`，对于 `/work/ai-log-analysis/` 这类路径，需要额外配置请求重写，将链接映射到子目录的 `index.html`。 [S3 网站端点][s3-website] · [CloudFront OAC][s3-oac] · [默认根对象][s3-root] · [CloudFront URL 重写示例][s3-rewrite]

如果团队已经用 AWS 管理域名、证书和发布流水线，这个组合容易纳入现有环境。对以大陆访客为主的大连官网，还要评估 AWS 中国区账号、CloudFront China 和备案的接入成本。 [AWS 中国区交付说明][aws-china]

## 这两个官网怎么选

- 美国站继续用 Cloudflare Pages，沿用已上线的 Git 发布和回滚流程。
- 中文站先用 ESA Pages 验证同仓库的构建和预览，确认正式域名备案、套餐与预览结果后再切换 DNS。
- 如果中文站最终选 OSS，仍发布同一份静态产物，在现有 CI 里补上上传和回滚即可。以后切换托管平台，也可以沿用同一套网页代码和 URL。

上线验收可以在预览和正式域名各跑一次。检查首页、带尾斜杠的案例 URL、404、HTTPS 和 `www` 跳转，再核对 canonical、sitemap、页脚主体与邮件链接。中国大陆访问体验以实际网络测试为准。本文核对了托管文档和本地构建产物，中文站尚未在这几种平台上做线上对跑。

[esa-git]: https://help.aliyun.com/zh/edge-security-acceleration/esa/user-guide/connect-pages-to-github
[esa-domain]: https://help.aliyun.com/zh/edge-security-acceleration/esa/user-guide/domain-binding
[esa-region]: https://help.aliyun.com/zh/edge-security-acceleration/esa/support/site-access-related-issues
[esa-billing]: https://help.aliyun.com/zh/edge-security-acceleration/esa/user-guide/functions-and-pages-billing
[esa-html]: https://help.aliyun.com/zh/edge-security-acceleration/esa/user-guide/html-processing
[esa-limits]: https://help.aliyun.com/zh/edge-security-acceleration/esa/user-guide/what-is-functions-and-pages
[oss-website]: https://help.aliyun.com/zh/oss/user-guide/hosting-static-websites
[oss-https]: https://help.aliyun.com/zh/oss/user-guide/access-oss-by-https-protocol
[oss-billing]: https://help.aliyun.com/zh/oss/billing-overview
[oss-cdn]: https://help.aliyun.com/zh/cdn/product-overview/billing-of-oss-content-acceleration
[cf-git]: https://developers.cloudflare.com/pages/configuration/git-integration/
[cf-rollback]: https://developers.cloudflare.com/pages/configuration/rollbacks/
[cf-domain]: https://developers.cloudflare.com/pages/configuration/custom-domains/
[cf-limits]: https://developers.cloudflare.com/pages/platform/limits/
[cf-billing]: https://developers.cloudflare.com/pages/functions/pricing/
[cf-china]: https://developers.cloudflare.com/china-network/faq/
[s3-website]: https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteEndpoints.html
[s3-oac]: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html
[s3-root]: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DefaultRootObject.html
[s3-rewrite]: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/example_cloudfront_functions_url_rewrite_single_page_apps_section.html
[s3-price]: https://aws.amazon.com/s3/pricing/
[cf-aws-price]: https://aws.amazon.com/cloudfront/pricing/
[aws-china]: https://aws.amazon.com/cn/developer/application-security-performance/articles/content-delivery-in-china/
[esa-trigger]: https://help.aliyun.com/zh/edge-security-acceleration/esa/user-guide/trigger
[esa-site-price]: https://help.aliyun.com/zh/edge-security-acceleration/esa/product-overview/basic-package-fee
[esa-site-free]: https://help.aliyun.com/zh/edge-security-acceleration/esa/product-overview/free-plan
[oss-trial]: https://help.aliyun.com/zh/oss/free-quota-for-new-users
[oss-example]: https://help.aliyun.com/zh/oss/billing-examples
[cf-price]: https://www.cloudflare.com/plans/
[s3-storage-example]: https://aws.amazon.com/blogs/storage/run-spark-31-faster-and-optimize-compute-costs-with-amazon-s3-express-one-zone-on-amazon-emr/
[s3-put-example]: https://aws.amazon.com/blogs/storage/monitor-data-transfer-costs-related-to-amazon-s3-replication/
[aws-free]: https://aws.amazon.com/free/
[cf-aws-usage]: https://aws.amazon.com/cloudfront/pricing/pay-as-you-go/
[cf-aws-flat]: https://docs.aws.amazon.com/PricingPlanManager/latest/UserGuide/plans.html
[aws-free-regions]: https://aws.amazon.com/about-aws/whats-new/2025/07/aws-free-tier-credits-month-free-plan/
