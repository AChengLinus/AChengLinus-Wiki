---
title: "SkyReels-V2：无限长度影片生成模型"
description: "无限长度影片生成模型 · SkyworkAI/SkyReels-V2 · ⭐ 7.9k"
pubDate: "2025-04-26"
heroImage: "/images/notes/skyworkai-skyreels-v2/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 无限长度影片生成模型

## 📦 项目信息

- 🔗 GitHub：[SkyworkAI/SkyReels-V2](https://github.com/SkyworkAI/SkyReels-V2)
- ⭐ 7.9k star
- 🌐 官网：https://platform.skyreels.ai

## 📝 仓库简介

SkyReels-V2: Infinite-length Film Generative model

## 🎯 有什么用

SkyReels-V2 是 SkyworkAI 开源的一套无限长度影片生成模型，仓库提供模型权重和推理代码，适合做 AI 视频生成的研究者和开发者使用。它采用自回归 Diffusion-Forcing 架构，主打长视频、文生视频和图生视频。

## 🧩 能解决什么

- 无限长度的自回归视频生成，30 秒演示视频已给出
- 文生视频（T2V）与图生视频（I2V）合成，覆盖 540P/720P、1.3B/14B 等规格
- 视频续写（video extension）和首尾帧控制（start/end frame control）
- 配套 SkyCaptioner-V1 视频字幕模型和 Prompt Enhancer，辅助写提示词

## 🚀 怎么部署

- 克隆仓库并安装依赖：`git clone https://github.com/SkyworkAI/SkyReels-V2 && cd SkyReels-V2 && pip install -r requirements.txt`，测试环境为 Python 3.10.12
- 从 Hugging Face 或 ModelScope 下载对应模型权重，如 SkyReels-V2-DF-14B-720P、SkyReels-V2-I2V-14B-720P 等
- 仓库提供单 GPU 和多 GPU 的推理代码，具体运行命令见 README 的 Quickstart 章节
- 注意 5B 系列、相机控制（Camera Director）模型以及步数和引导蒸馏模型的权重目前尚未发布
