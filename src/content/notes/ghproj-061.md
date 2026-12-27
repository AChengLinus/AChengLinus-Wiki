---
title: "VibeVoice：微软TTS框架"
description: "微软TTS框架 · microsoft/VibeVoice · ⭐ 58k"
pubDate: "2025-12-21"
heroImage: "/images/notes/microsoft-vibevoice/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "音视频"]
---

> 💡 微软TTS框架

## 📦 项目信息

- 🔗 GitHub：[microsoft/VibeVoice](https://github.com/microsoft/VibeVoice)
- ⭐ 58k star ｜ ⚖️ MIT
- 🌐 官网：https://microsoft.github.io/VibeVoice/

## 📝 仓库简介

Open-Source Frontier Voice AI.

## 🎯 有什么用

微软开源的语音 AI 模型家族，包含 TTS（文本转语音）和 ASR（语音识别），适合做长音频转写、流式语音识别和实时语音合成的研究者与开发者。需注意，2025 年 9 月发布的公告已把 VibeVoice-TTS 的代码从仓库移除。

## 🧩 能解决什么

- 对 60 分钟内的长音频做一次转写，输出包含说话人、时间戳和内容的「Who/When/What」结构化文本，并支持自定义上下文。
- 做多语言转录，ASR 原生支持 50 多种语言；ASR-Streaming 支持 10 种语言，并可用自定义热词。
- 做流式或实时场景：音频到达时就开始转写；Realtime-0.5B 支持流式文本输入和实时 TTS。
- 在无 GPU 的边缘设备上本地运行：ASR-BitNet 经量化压缩到约 1.58GB，在 3 个以上 CPU 线程上可实时推理。

## 🚀 怎么部署

- 最省事的是用 README 里的 Colab 和在线 Playground 直接体验，模型文件在 Hugging Face 上。
- ASR 支持 vLLM 推理，流式服务另有 vllm-asr-streaming 文档；具体命令请看 README 的 Quick Start 和 `docs/` 下对应文档。
- 需要自己改模型时，用 `finetuning-asr/README.md` 里的微调代码；ASR 也已并入 Transformers 和 Azure AI Foundry Labs。
- 仓库里的 TTS 代码已被移除，因此 TTS 部分只能参考文档和模型页，不能按旧教程直接安装运行。
