---
title: "MOSS-Transcribe-Diarize：长音频多说话人转写与分离模型"
description: "长音频多说话人转写与分离模型 · OpenMOSS/MOSS-Transcribe-Diarize · ⭐ 2.4k"
pubDate: "2026-07-18"
heroImage: "/images/notes/openmoss-moss-transcribe-diarize/cover.webp"
badge: "知识库"
tags: ["知识库", "音视频", "AI"]
---

> 💡 长音频多说话人转写与分离模型

## 📦 项目信息

- 🔗 GitHub：[OpenMOSS/MOSS-Transcribe-Diarize](https://github.com/OpenMOSS/MOSS-Transcribe-Diarize)
- ⭐ 2.4k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`audio` `automatic-speech-recognition` `multilingual` `speaker-diarization` `speech-recognition` `subtitles` `transcription`
- 🌐 官网：https://huggingface.co/OpenMOSS-Team/MOSS-Transcribe-Diarize

## 📝 仓库简介

A 0.9B model for long-form transcription in 50+ languages with speaker diarization, timestamps, and acoustic event awareness

## 🎯 有什么用

MOSS-Transcribe-Diarize 0.9B 是面向长音频的多说话人转写与分离模型，支持 50+ 语言，可输出带说话人标签与时间戳的分段转写文本。

## 🧩 能解决什么

- 对长音频（会议、访谈、播客等）进行整段转写，并自动区分不同说话人、给出时间轴
- 支持 50+ 语言的语音识别，可用于多语言字幕生成
- 提供 OpenAI 兼容的转写接口，可直接返回带说话人分段的 verbose_json 结果
- 支持自定义提示词与热词（Custom Prompt and Hotwords），提升特定场景识别效果

## 🚀 怎么部署

- 准备 Python 3.12 环境并安装：`git clone https://github.com/OpenMOSS/MOSS-Transcribe-Diarize.git`、`uv venv --python 3.12 .venv`、`source .venv/bin/activate`、`uv pip install -e ".[torch-runtime]" --torch-backend=auto`；CUDA 环境可选装 `uv pip install flash-attn` 以加速
- 用 Python 直接推理：加载 `OpenMOSS-Team/MOSS-Transcribe-Diarize`（`trust_remote_code=True`），配合 `build_transcription_messages` 与 `generate_transcription` 生成文本，并用 `parse_transcript` 解析说话人分段
- 用 SGLang Omni 起服务（CUDA 13 环境）：`sgl-omni serve --model-path OpenMOSS-Team/MOSS-Transcribe-Diarize --port 8000 --max-running-requests 16 --cuda-graph-max-bs 16 --mem-fraction-static 0.80`，再向 `/v1/audio/transcriptions` 发 POST 请求，如需分段用 `response_format=verbose_json`
- 下载权重：`hf download OpenMOSS-Team/MOSS-Transcribe-Diarize`；CUDA 12 环境可改用 vLLM 部署，另提供 Subtitle Web App
