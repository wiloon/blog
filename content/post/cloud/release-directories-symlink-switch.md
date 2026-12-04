---
title: "Release Directories and Symlink Switch: 部署时不停流水线"
author: "-"
date: 2026-12-04T18:26:27+08:00
lastmod: 2026-12-04T18:26:27+08:00
url: release-directories-symlink-switch
categories:
  - cloud
  - development
tags:
  - deployment
  - capistrano
  - ansible
  - baton
  - remix
  - AI-assisted
---

## 背景

baton 是我在家用服务器 SER8 上跑的 agent 流水线：从 GitHub issue 开始，写 spec、写代码、审查、修复、合并。它是一个常驻进程（supervisor），每个仓库的任务由它启动一个子进程（tick）去跑，一个任务从几分钟到两个小时不等。

baton 自己也在不停地发版。原来的部署方式是：

1. 打开维护模式，不再启动新任务；
2. 等所有正在跑的任务结束（排空，drain），最多等两个小时；
3. 把 SER8 上唯一的那份 git checkout（`~/baton`）切到新 tag，重启 supervisor；
4. 关掉维护模式。

必须排空，是因为子进程在运行过程中还会从这份 checkout 里读 prompt、settings 之类的文件。如果中途把 checkout 换掉，一个任务的前半段用旧代码、后半段读到新文件，结果不可预测。

问题是排空期间所有仓库都停着。2026-12-03 发 v0.1.107，整条流水线停了大约 12 分钟。之后我们又打算让同一个仓库同时跑多个任务，正在跑的任务会更多，发版也会更频繁，停的时间只会更长。所以我定了一条规则：部署不能让流水线停下来。

为此 baton 写了两份 ADR（架构决策记录）：

- ADR 0026：每个版本装在自己的目录里，用一个 `current` 链接指向当前版本；部署只切换链接、只重启 supervisor，正在跑的子进程用它启动时的版本跑完。
- ADR 0030：补充两条约束：同时最多两个版本在跑；不兼容的版本只能单向升级（后面会讲）。

这个方案对我是新东西，所以去查了一下它在业界是不是常见做法。结论是：这是一个用了将近二十年的标准做法，baton 没有发明什么。下面把方案和出处整理在一起。

## 方案：版本目录 + current 链接

目录结构大致是这样：

```text
~/baton/
  releases/
    v0.2.0/        # one directory per release, never changed after install
      baton/
      bin/
      .venv/
    v0.2.1/
  current -> releases/v0.2.1
  config.toml      # stable, outside every release
~/.local/state/baton/   # shared state, outside every release
```

部署一个新版本：

1. 把新版本装进 `releases/<tag>/`，包括它自己的虚拟环境；
2. 用新版本的代码校验配置；
3. 原子地把 `current` 切到新目录（创建临时链接再 `rename`，`rename` 在同一文件系统上是原子的）；
4. 只重启 supervisor。新启动的任务走 `current`，也就是新版本；已经在跑的子进程，它的代码、解释器、资源文件都在旧目录里，不受影响，跑完自然退出。

回滚就是把 `current` 切回上一个目录，同样不用排空。

要让这件事成立，有一个容易漏掉的前提：进程启动后不能再通过 `current` 找东西。如果某个子进程中途又按 `current/bin/xxx` 去读文件，链接一切换，它就读到了新版本。所以 baton 的实现（wiloon/baton#516）把启动时的路径解析成物理路径，之后一律用物理路径，比如 guard 脚本的路径、settings 文件的路径、Python 解释器的路径。

## 出处：这套做法从哪来

### Capistrano

Ruby 社区的部署工具 Capistrano 最早把这个目录结构固定下来。它的文档（[Structure](https://capistranorb.com/documentation/getting-started/structure)）描述的部署目录是：

- `releases/`：每次部署一个带时间戳的目录；
- `current`：指向最新一次成功部署的链接，部署最后一步才更新；任何一步失败，它仍然指向旧版本；
- `shared/`：跨版本保留的文件和目录（日志、上传文件、配置），以链接的方式挂进每个版本。

baton 的 `config.toml` 和 state 目录放在版本目录外面，就是 Capistrano 的 `shared`。Phusion Passenger 的部署指南里对回滚的描述也很直接：把 `current` 链接改回去，重启应用，就完成了（[Automating app updates](https://www.phusionpassenger.com/library/deploy/nginx/automating_app_updates/ruby/)）。

### Ansible deploy_helper

Ansible 的 `community.general.deploy_helper` 模块把同样的步骤做成了模块：建目录结构、管理指向当前版本的链接、清理旧版本。新版本准备好以后，用替换 `current` 链接的方式"完成"部署（[deploy_helper 文档](https://docs.ansible.com/ansible/latest/collections/community/general/deploy_helper_module.html)）。baton 的部署本来就是 Ansible playbook，用不用这个模块是实现细节，结构是一样的。

PHP 的 Deployer、Node 的 PM2（[Capistrano like deployments](https://pm2.keymetrics.io/docs/tutorials/capistrano-like-deployments/)）也是同一个结构。Nix 的 generations 和 Homebrew 的 Cellar 加 `opt` 链接，原理也相同：版本路径不可变，切换一个指针。

## 真正的约束：两个版本共用一份数据

切换链接本身很简单。这个方案的难点在于：切换以后有一段时间，新旧两个版本的进程同时在跑，读写同一个 state 目录（baton 以后还会是同一个 SQLite 数据库）。旧版本可能读到新版本写的数据，反过来也一样。

ADR 0026 第 3 条的规定是：

- 新增的字段都是可选的；不认识的字段忽略，并且原样保留；
- 数据格式要变，分两次发版：第一个版本两种格式都能读，第二个版本才开始写新格式；
- 数据库 schema 也按这个规则来。

这就是 Martin Fowler 写过的 [Parallel Change](https://martinfowler.com/bliki/ParallelChange.html)，也叫 expand / migrate / contract：

1. expand：先加新的（新字段、新格式），旧的保留；
2. migrate：所有使用方逐步换到新的；
3. contract：确认没有人再用旧的，再把旧的删掉。

Fowler 在文中说，数据库重构大多遵循这个模式，蓝绿部署、金丝雀发布也都用到它。代价也写得很清楚：过渡期间要同时支持两个版本；如果收尾那一步一直不做，结果比开始时更糟，需要纪律把它做完。Thoughtworks 技术雷达把它用于 API 的版本也收录为一项技术（[API expand-contract](https://www.thoughtworks.com/en-au/radar/techniques/api-expand-contract)）。

### ADR 0030 补的两条

ADR 0026 只保证"相邻两个版本互相兼容"。审 spec 时发现两个漏洞，ADR 0030 补上：

- **同时最多两个版本在跑**：A 的子进程还没结束时又部署了 C，就会有 A、B、C 三个版本同时在跑，而兼容性只在相邻版本之间保证。所以切到新版本前，要先等比当前版本更老的进程都结束。等的这段时间新任务照常在当前版本上启动，所以这不是排空。
- **不兼容的版本是单向门**：如果某个版本没法和上一个版本兼容（比如必须一次性改数据格式），这次部署照旧排空，先备份 state，并把这个版本记为回滚下限。之后不能自动回滚到下限以下，出了问题只能发更新的版本修。

## 和原来的排空相比

| | 原地 checkout + 排空 | 版本目录 + 链接切换 |
|---|---|---|
| 部署时流水线 | 停，最长两小时 | 不停 |
| 回滚 | 重新排空、切 checkout | 切回链接（相邻版本） |
| 数据兼容 | 不需要，同一时刻只有一个版本 | 需要，每次改格式都要分两次发 |
| 磁盘 | 一份代码 | 每个版本一份（定期清理旧版本） |
| 实现复杂度 | 低 | 中：路径要在启动时解析成物理路径，systemd unit 要改 |

排空本身也是常见做法，Sidekiq、Celery 的 warm shutdown、Jenkins 的 "Prepare for Shutdown" 都是先停止接新任务、等现有任务做完再退出。它的问题只有一个：停。

## 小结

- 版本目录 + `current` 链接 + 已开始的任务用旧版本跑完：Capistrano、Ansible deploy_helper、Deployer 等工具用了很多年，是单机长任务场景下的常见做法。
- 真正需要长期遵守的是数据兼容：每次改 state 格式都按 Parallel Change 分两次发版。
- 另外两条更重的路，durable execution 和每个任务一个容器，见 [Durable Execution and Agents on Kubernetes](./durable-execution-agents-on-kubernetes.md)。
