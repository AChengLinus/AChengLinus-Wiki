---
title: "MAGI-2 Preview：超高性价比的新视频生成模型"
description: "超高性价比的新视频生成模型 · SandAI-org/MAGI-2-preview · ⭐ 1.0k"
pubDate: "2026-11-28"
heroImage: "/images/notes/sandai-org-magi-2-preview/cover.webp"
badge: "知识库"
tags: ["知识库", "音视频", "AI", "编程工具"]
---

> 💡 超高性价比的新视频生成模型

## 📦 项目信息

- 🔗 GitHub：[SandAI-org/MAGI-2-preview](https://github.com/SandAI-org/MAGI-2-preview)
- ⭐ 1.0k star ｜ ⚖️ Apache-2.0
- 🌐 官网：https://sand.ai/

## 📝 仓库简介

MAGI-2-preview: Scaling Video Generation Models Efficiently

## 🎯 有什么用

MAGI-2 Preview 是 Sand.ai 开源的统一音视频生成模型推理代码：既能根据文本提示生成视频（T2V），也能在文本提示之外再加一张静态图片来生成视频（I2V），并可同时生成声音。它适合研究视频生成模型，或希望本地部署、自己生成 10 秒带声音视频的开发者。

## 🧩 能解决什么

- 根据文字描述直接生成带声音的视频片段（T2V）
- 在文字提示之外再加一张参考图来生成视频（I2V）
- 一次生成固定 10 秒的视频，音轨由 ffmpeg 自动混流进输出文件
- 先低分辨率去噪，再由 refiner 提升到 1080p，适合在意成片分辨率的场景

## 🚀 怎么部署

- 硬件要求：8 张 NVIDIA Hopper GPU、Python 3.12 和较新的 CUDA 工具包；如果要把音频混流进视频，还需要把 `ffmpeg` 放在 `PATH` 中
- 推荐使用 Docker：运行 `docker pull sandai/magi-2-preview:latest`，再运行 `docker run --gpus all -it -v /path/to/ckpt:/workspace/ckpt sandai/magi-2-preview:latest`
- 从源码安装：运行 `pip install -r requirements.txt`，还需要安装 MagiAttention 和 MagiCompiler；这两个依赖的版本由 Dockerfile 中的构建参数固定，详见 README
- 权重在 Hugging Face 的 `sand-ai/MAGI-2-preview` 上；具体生成命令和参数请以 README 的说明为准
