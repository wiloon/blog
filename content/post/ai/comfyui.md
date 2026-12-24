---
title: "ComfyUI 入门：用节点搭建文生图工作流"
author: "-"
description: "了解 ComfyUI 如何连接模型与处理步骤，从 Stable Diffusion 1.5 模板生成第一张图，并保存可复用的工作流。"
date: 2026-12-24T16:24:05+08:00
lastmod: 2026-12-24T16:24:05+08:00
url: comfyui
categories:
  - AI
tags:
  - comfyui
  - stable-diffusion
  - image-generation
  - remix
  - AI-assisted
---

## ComfyUI 是什么

ComfyUI 是一个开源的生成式 AI 界面和推理引擎。你在画布上用节点加载模型、输入提示词、生成图片和保存结果。节点之间的连线表示数据从哪里来、接下来交给谁处理。节点、连线和参数一起组成工作流（Workflow）。[ComfyUI 官方文档](https://docs.comfy.org/)

例如，想批量做一组商品图，可以先搭好生成和放大的流程，再换提示词或输入图。需要调整分辨率时，可以直接打开对应的节点改参数。ComfyUI 本身负责组织和执行这些步骤，实际能生成什么取决于工作流选用的模型。掌握基础文生图以后，还可以用其他工作流做图生图、局部重绘或视频生成。[工作流基础](https://docs.comfy.org/zh/basic-concepts/workflow)

## 一张图是怎么生成的

下面是 Stable Diffusion 1.5 基础工作流的数据流。这个示例的 checkpoint（模型权重文件）提供三部分：用于去噪的模型、用于读取提示词的 CLIP 文本编码器，以及用于把潜变量转成像素图的 VAE。潜变量是模型内部用来表示图像的一组数值。[官方文生图教程](https://docs.comfy.org/zh/tutorials/basic/text-to-image)

```mermaid
flowchart LR
    A["Load Checkpoint"] -->|CLIP| B["CLIP Text Encode<br/>正向和负向各一个"]
    A -->|MODEL| D["KSampler"]
    B -->|CONDITIONING| D
    C["Empty Latent Image"] -->|LATENT| D
    D -->|LATENT| E["VAE Decode"]
    A -->|VAE| E
    E -->|IMAGE| F["Save Image"]
```

| 节点 | 在工作流里的作用 |
| --- | --- |
| `Load Checkpoint` | 选择要使用的权重文件，并向下游提供模型、CLIP 和 VAE。 |
| `CLIP Text Encode` | 把提示词转成采样器能使用的条件。正向描述想要的画面，负向引导模型避开某些特征。 |
| `Empty Latent Image` | 指定要生成的宽、高和每批图片数量，提供采样所需的初始潜变量。 |
| `KSampler` | 根据随机种子产生噪声，再用模型和提示词条件逐步去噪。 |
| `VAE Decode` | 把采样后的潜变量解码成可查看的像素图。 |
| `Save Image` | 预览结果，并保存到当前环境的输出目录。 |

## 运行第一个工作流

本地入门可以从 Comfy Desktop 开始，官方提供 Windows、Apple Silicon Mac 和 Linux 的安装方式。想手动管理 Python 和 GPU 依赖，也可以按系统要求选择手动安装。若希望先体验工作流，可以用在云端 GPU 上运行的 Comfy Cloud。本地所需的显存和磁盘空间取决于模型及工作流，安装前可以先看模板标注的要求。[系统要求](https://docs.comfy.org/installation/system_requirements) · [Comfy Desktop](https://docs.comfy.org/installation/desktop/overview)

1. 在模板库搜索 `Stable Diffusion 1.5`，打开基础文生图模板。也可以使用官方文生图教程提供的示例工作流。[官方文生图教程](https://docs.comfy.org/zh/tutorials/basic/text-to-image)
1. 按模板提示下载 checkpoint。如果手动放置文件，把它放到当前安装的模型目录下的 `checkpoints/`，再在 `Load Checkpoint` 中选中它。手动安装的默认位置是 `ComfyUI/models/checkpoints/`。
1. 在正向提示词节点输入 `a blue ceramic mug on a wooden desk, soft morning light`。用 `512 × 512`、每批 1 张开始，其余参数先用模板默认值。
1. 点击 `Run`（部分版本显示 `Queue`）。执行完成后，在 `Save Image` 节点查看结果。
1. 在 `KSampler` 中把种子模式设为 `fixed`，先运行一次。然后只把提示词中的 `blue` 改成 `red`，再运行一次，对比同一个初始噪声下的结果。

### 先认识 KSampler 的几个参数

| 参数 | 调整后会影响什么 |
| --- | --- |
| `seed` | 决定初始噪声。想比较某一项修改的效果，可以固定种子。 |
| `steps` | 控制采样步数。增加步数通常会增加耗时，画质变化取决于模型与采样设置。 |
| `cfg` | 在这个 SD 1.5 工作流里控制提示词条件的引导强度。 |
| `sampler_name` 和 `scheduler` | 分别选择采样算法和采样中各步的噪声安排。 |
| `denoise` | 控制去噪强度。基础文生图通常用 `1.0`。做图生图时，降低这个值通常会保留更多原图特征。 |

## 保存与复用

把工作流导出为 JSON，就可以下次继续编辑，或交给别人打开。输出 PNG 如果保留了嵌入的工作流元数据，也可以直接拖回画布恢复节点和参数。分享给别人时，可以附上模型文件名、所用的自定义节点及版本，以及工作流需要的输入图。[保存和共享工作流](https://docs.comfy.org/zh/basic-concepts/workflow) · [工作流依赖](https://docs.comfy.org/basic-concepts/dependencies)

| 遇到的问题 | 可以先检查什么 |
| --- | --- |
| 找不到模型或运行时提示模型缺失 | 检查模型文件是否在对应子目录，再到加载节点确认选中的文件名。 |
| 导入后提示缺少节点 | 确认缺的是当前版本未包含的内置节点，还是需要单独安装的自定义节点。 |
| 运行时显存不足 | 先把批量设为 1，再尝试降低分辨率。如果单张小图仍然跑不动，可以试用更轻的模型。 |
| PNG 拖回画布后没有恢复工作流 | 检查图片是否经过重新编码或被移除了元数据。留一份 JSON 可以单独恢复工作流。 |
