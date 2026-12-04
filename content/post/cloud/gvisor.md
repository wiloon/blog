---
title: "gVisor: 用户态内核做容器沙箱"
author: "-"
date: 2026-12-05T00:41:55+08:00
lastmod: 2026-12-05T00:41:55+08:00
url: gvisor
categories:
  - cloud
tags:
  - gvisor
  - container
  - k8s
  - security
  - remix
  - AI-assisted
---

## 背景

我在考虑把 AI agent 的任务放进 K8s 的 pod 里跑（见 [Coding Agent Platforms Compared](./coding-agent-platforms-vs-baton.md)）。agent 会执行模型生成的命令，属于不完全可信的代码。查资料时，Kubernetes 的 Agent Sandbox 项目和 Kelos 都提到可以用 gVisor 或 Kata Containers 加强隔离，这里把 gVisor 是什么、怎么用、和其他隔离方式的区别记下来。

## 普通容器的隔离有多强

普通容器（runc）靠 Linux 内核的 namespace、cgroup、seccomp 等机制隔离，容器里的进程和宿主机共用同一个内核，系统调用直接由宿主机内核处理。内核暴露给容器的系统调用有三百多个，其中任何一个有漏洞，容器里的代码就可能逃到宿主机上。对自己写的服务这通常够用；对不可信的代码，共用内核是主要的风险。

## gVisor 的做法

[gVisor](https://gvisor.dev/) 是 Google 开源的容器沙箱（Apache-2.0，用 Go 写）。它在容器和宿主机内核之间加了一层自己实现的"应用内核"：

- **Sentry**：一个运行在用户态的内核，实现了 Linux 的大部分系统调用（进程、内存、文件、网络协议栈等）。容器里的程序发出的系统调用被拦下来交给 Sentry 处理，不直接到宿主机内核。
- **Gofer**：代表 Sentry 访问宿主机文件系统的独立进程，Sentry 自己不直接打开宿主机文件。
- Sentry 自己只用很少的一部分宿主机系统调用，并且被 seccomp 限制住。

这样容器里的代码面对的是 Sentry，而不是宿主机内核；要逃逸得先攻破 Sentry，再突破 Sentry 外面的那层限制。架构说明见[官方文档](https://gvisor.dev/docs/architecture_guide/)。

拦截系统调用的方式叫 platform（[说明](https://gvisor.dev/docs/architecture_guide/platforms/)）。2023 年年中起默认是 systrap（基于 seccomp），不需要硬件虚拟化，所以在虚拟机里的 K8s 节点上也能直接用。另一个选项是 KVM platform，它需要虚拟化支持，节点本身是虚拟机时就要开嵌套虚拟化。

Google 自己在 GKE Sandbox、Cloud Run 等产品里用它来跑用户的代码。

## 怎么用

gVisor 提供一个 OCI 运行时 `runsc`，和 `runc` 是同一个位置上的东西。

单机上，装好 `runsc` 并在 containerd 里注册后：

```bash
# run a container with gVisor instead of runc
nerdctl run --rm --runtime=runsc alpine dmesg
```

`dmesg` 打印出来的是 gVisor 自己的启动信息，不是宿主机内核的，可以用来确认沙箱生效。

在 K8s 里，节点的 containerd 配好 `runsc` 之后，建一个 RuntimeClass，pod 用 `runtimeClassName` 选它：

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
---
apiVersion: v1
kind: Pod
metadata:
  name: sandboxed
spec:
  runtimeClassName: gvisor   # this pod runs under gVisor; others keep runc
  containers:
    - name: app
      image: alpine
      command: ["sleep", "3600"]
```

同一个节点上，可以只让需要的 pod 走 gVisor，其他 pod 照常用 runc。安装步骤见[官方的 containerd 指南](https://gvisor.dev/docs/user_guide/containerd/quick_start/)。

## 代价

- **性能**：系统调用多绕了一层，系统调用密集和文件 I/O 密集的负载会变慢（比如装依赖、编译）；纯计算基本不受影响。
- **兼容性**：Sentry 没有实现全部的 Linux 系统调用和 `/proc`、`/sys` 内容，少数软件跑不起来或行为不同。上线前要用真实负载测一遍，兼容情况见[官方的兼容性说明](https://gvisor.dev/docs/user_guide/compatibility/)。
- **排查问题**：出问题时多了一层要看。

## 和其他隔离方式的比较

| 方式 | 隔离边界 | 代价 | 适合 |
|---|---|---|---|
| 普通容器（runc） | 共用宿主机内核 | 最小 | 可信的服务 |
| gVisor（runsc） | 用户态内核挡在中间 | 系统调用和 I/O 变慢，兼容性要测 | 不可信代码，机器不支持或不想用虚拟化 |
| Kata Containers | 每个 pod 一个轻量虚拟机，有自己的内核 | 需要 KVM（节点是虚拟机时要嵌套虚拟化），启动和内存开销大一些 | 要求虚拟机级隔离，兼容性要求高 |
| 整个节点放进虚拟机 | 节点和宿主机之间是虚拟机边界 | 给虚拟机固定分配内存和 CPU | 把一批 pod 和宿主机隔开 |

最后一种隔离的对象不同：虚拟机把"这个节点上所有 pod"和宿主机隔开，但同一个节点上的 pod 之间还是共用虚拟机的内核。gVisor 和 Kata 隔离的是单个 pod。两者可以叠加：节点放在虚拟机里保护宿主机，节点上不可信的 pod 再用 gVisor 互相隔开。

## 对我的场景

我打算把家用服务器 SER8 接进 HomeLab 的 K8s 集群跑 agent 的 pod。SER8 同时是工作站，上面还有流水线自己的状态和各家的登录凭据，所以首先要保护的是宿主机。在 SER8 上建一个虚拟机作为 K8s 节点，这一层隔离最直接，网络配置也能照搬集群里其他虚拟机节点的做法。同一个节点上不同任务的 pod 之间要不要再加 gVisor，可以等跑起来以后看：agent 的任务有大量装依赖和编译，正是 gVisor 开销明显的那类负载，需要先量一下。
