---
title: "VoxCPM2：新一代 TTS 模型"
description: "新一代 TTS 模型 · OpenBMB/VoxCPM · ⭐ 45k"
pubDate: "2026-04-18"
heroImage: "/images/notes/openbmb-voxcpm/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "音视频", "设计"]
---

> 💡 新一代 TTS 模型

## 📦 项目信息

- 🔗 GitHub：[OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM)
- ⭐ 45k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`audio` `deeplearning` `minicpm` `multilingual` `python` `pytorch` `speech` `speech-synthesis`
- 🌐 官网：https://voxcpm.com

## 📝 仓库简介

VoxCPM2: Tokenizer-Free TTS for Multilingual Speech Generation, Creative Voice Design, and True-to-Life Cloning

## 🎯 有什么用

VoxCPM2 是 OpenBMB 开源的 2B 参数文本转语音（TTS）模型，采用无分词器（tokenizer-free）的扩散自回归架构，直接生成连续语音表示。它适合需要多语言语音合成、创意音色设计、可控声音克隆，以及 48kHz 高清音频输出的开发者和内容创作者。

## 🧩 能解决什么

- 多语言语音合成：支持 30 种语言直接合成，无需输入语言标签，还支持四川话、粤语、吴语等 9 种中文方言
- 音色设计：仅凭自然语言描述（性别、年龄、语气、情绪、语速等）就能创建全新音色，不需要参考音频
- 可控克隆与高还原克隆：给出参考音频后，即可克隆声音并可选地调节情绪、语速等风格；同时提供参考音频及其文本，就能逐项还原音色、韵律与情感细节
- 音质与实时性：接受 16kHz 参考音频，直接输出 48kHz 音频，内置超分，无需外接上采样器；在 4090 上 RTF 低至约 0.3，配合 Nano-vLLM 或 vLLM-Omni 可加速至约 0.13，并支持流式输出
- 商用与二次开发：代码和权重均为 Apache-2.0 协议，可免费商用；VoxCPM1.5 提供 SFT 与 LoRA 微调方案

## 🚀 怎么部署

- 推理方式：项目提供 Python API、CLI 命令行和 Web Demo 三种入口，具体安装与运行命令请参考 README 的 Quick Start 章节（安装、Python API、CLI 用法、Web Demo 小节）
- 生产与端侧部署：README 给出了 Nano-vLLM 生产部署和 llama.cpp-omni 端侧推理两个方案；其中 Nano-vLLM 提供 PagedAttention 与 OpenAI 兼容 API
- 权重获取：模型权重发布在 Hugging Face（openbmb/VoxCPM2）和 ModelScope（OpenBMB/VoxCPM2），可在线体验 Hugging Face Spaces 上的 Demo
- 本次摘录在安装命令之前被截断，具体依赖与命令请以仓库 README 或官方文档（voxcpm.readthedocs.io）为准
