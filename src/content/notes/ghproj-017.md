---
title: "wan2.1：超过Sora的万象2.1"
description: "超过Sora的万象2.1 · Wan-Video/Wan2.1 · ⭐ 18k"
pubDate: "2025-03-02"
heroImage: "/images/notes/wan-video-wan2.1/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "音视频"]
---

> 💡 超过Sora的万象2.1

## 📦 项目信息

- 🔗 GitHub：[Wan-Video/Wan2.1](https://github.com/Wan-Video/Wan2.1)
- ⭐ 18k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`aigc` `videogeneration`
- 🌐 官网：https://wan.video

## 📝 仓库简介

Wan: Open and Advanced Large-Scale Video Generative Models

## 🎯 有什么用

Wan2.1 是开源的大规模视频生成模型项目，支持文本/图像/首尾帧到视频生成以及 VACE 视频创作与编辑。

## 🧩 能解决什么

- 支持文本生成视频（T2V），提供 1.3B 和 14B 模型及 480P/720P 分辨率。
- 支持图像生成视频、首尾帧到视频生成（FLF2V）和 VACE 视频创作/编辑。
- 提供 14B/1.3B 多 GPU 推理代码、Gradio demo 和 ComfyUI 集成。
- 可通过 Prompt Extension 扩展提示词以增强视频细节和质量。

## 🚀 怎么部署

- 克隆仓库并安装依赖：`git clone https://github.com/Wan-Video/Wan2.1.git`、`cd Wan2.1`、`pip install -r requirements.txt`，需确保 `torch >= 2.4.0`。
- 用 Hugging Face 下载模型：`pip install "huggingface_hub[cli]"`，然后 `huggingface-cli download Wan-AI/Wan2.1-T2V-14B --local-dir ./Wan2.1-T2V-14B`；也可用 ModelScope：`pip install modelscope`、`modelscope download Wan-AI/Wan2.1-T2V-14B --local_dir ./Wan2.1-T2V-14B`。
- 多 GPU 文生视频可先安装 `pip install "xfuser>=0.4.1"`，再运行：`torchrun --nproc_per_node=8 generate.py --task t2v-14B --size 1280*720 --ckpt_dir ./Wan2.1-T2V-14B --dit_fsdp --t5_fsdp --ulysses_size 8 --prompt "Two anthropomorphic cats in comfy boxing gear and bright gloves fight intensely on a spotlighted stage."`
