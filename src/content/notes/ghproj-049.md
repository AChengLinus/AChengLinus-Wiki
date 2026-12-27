---
title: "HunyuanVideo：腾讯的视频生成模型"
description: "腾讯的视频生成模型 · Tencent-Hunyuan/HunyuanVideo · ⭐ 13k"
pubDate: "2025-12-06"
heroImage: "/images/notes/tencent-hunyuan-hunyuanvideo/cover.webp"
badge: "知识库"
tags: ["知识库", "音视频", "AI", "编程工具"]
---

> 💡 腾讯的视频生成模型

## 📦 项目信息

- 🔗 GitHub：[Tencent-Hunyuan/HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo)
- ⭐ 13k star
- 🏷️ 仓库标签：`diffusion-models` `diffusion-transformer` `video-generation`
- 🌐 官网：https://aivideo.hunyuan.tencent.com

## 📝 仓库简介

HunyuanVideo: A Systematic Framework For Large Video Generation Model

## 🎯 有什么用

HunyuanVideo 是腾讯的视频生成模型，提供大规模视频生成框架，包含文本编码、提示词重写和 3D VAE 等组件。

## 🧩 能解决什么

- 提供大规模视频生成能力，覆盖文本编码、提示词重写与 3D VAE 等生成流程。
- 支持单 GPU 命令行推理和 Gradio 服务交互。
- 支持基于 xDiT 的多 GPU 并行推理。
- 提供 FP8 推理选项。

## 🚀 怎么部署

- 按 README 的 Linux 安装指南完成依赖安装。
- 按「Download Pretrained Models」说明下载预训练模型。
- 单 GPU 场景可使用命令行推理，或运行 `Gradio Server`。
- 多 GPU 场景可使用 `xDiT` 并行推理；仓库还提供 FP8 推理方式。
