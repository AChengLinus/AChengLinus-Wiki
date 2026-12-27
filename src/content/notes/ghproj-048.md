---
title: "Flux2：最新AI绘图模型"
description: "最新AI绘图模型 · black-forest-labs/flux2 · ⭐ 3.0k"
pubDate: "2025-12-06"
heroImage: "/images/notes/black-forest-labs-flux2/cover.webp"
badge: "知识库"
tags: ["知识库", "设计", "AI"]
---

> 💡 最新AI绘图模型

## 📦 项目信息

- 🔗 GitHub：[black-forest-labs/flux2](https://github.com/black-forest-labs/flux2)
- ⭐ 3.0k star ｜ ⚖️ Apache-2.0

## 📝 仓库简介

Official inference repo for FLUX.2 models.

## 🎯 有什么用

Black Forest Labs 开源的最新 AI 绘图模型家族 FLUX.2，仓库里是最小化的推理代码，支持文生图和多参考图编辑，适合做实时生图应用、消费级显卡本地部署，以及微调训练的人。

## 🧩 能解决什么

- 实时或交互式生图应用：klein 系列号称消费级 GPU 上亚秒级出图
- 文生图、单参考图/多参考图图像编辑，一个模型搞定
- 消费级显卡（RTX 3090/4070 及以上）本地跑：klein 4B 约 8GB 显存
- 微调、LoRA 训练：用 klein Base 系列或 32B 的 FLUX.2 [dev]

## 🚀 怎么部署

- 仓库只提供最小推理脚本，具体安装和运行命令以 README 及 docs 为准
- 选用 klein 系列可在消费级显卡直接运行，4B 版约需 8GB 显存
- FLUX.2 [dev] 32B 需要大显存（H100 级别），也可参考仓库的 Hugging Face 量化方案在 RTX 4090 上运行
- 许可证注意：klein 4B 为 Apache 2.0，9B 和 dev 为非商用许可
