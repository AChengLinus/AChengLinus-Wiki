---
title: "voicebox：本地语音克隆工具"
description: "本地语音克隆工具 · jamiepine/voicebox · ⭐ 64k"
pubDate: "2026-02-28"
heroImage: "/images/notes/jamiepine-voicebox/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "音视频", "设计"]
---

> 💡 本地语音克隆工具

## 📦 项目信息

- 🔗 GitHub：[jamiepine/voicebox](https://github.com/jamiepine/voicebox)
- ⭐ 64k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`ai` `cuda` `mlx` `qwen3-tts` `qwen3-tts-ui` `voice-ai` `voice-clone` `whisper`
- 🌐 官网：https://voicebox.sh

## 📝 仓库简介

The open-source AI voice studio. Clone, dictate, create.

## 🎯 有什么用

本地优先的开源 AI 语音工作室，一个应用同时做语音输出和输入：既能克隆声音生成语音，也能全局热键听写、给 AI agent 配音，适合重视隐私、想在本机运行整套语音读写的用户。

## 🧩 能解决什么

- 只需几秒参考音频就能零样本克隆声音，或用 50+ 预置音色生成语音，覆盖 9 个 TTS 引擎、23 种语言
- 用全局热键在任意输入框口述听写，替代云端听写工具
- 给 MCP 兼容的 AI agent 分配自己喜欢的声音
- 全程本地运行，模型、声音数据和录音都不离开本机；还带音高、混响等后处理，并支持导出 M4B/MP3 有声书

## 🚀 怎么部署

- 从 GitHub Releases 下载对应平台的安装包（0.7 是最后一个带 Intel macOS 构建的版本）
- 安装和快速上手的具体步骤见官方文档 docs.voicebox.sh 与 voicebox.sh；README 摘录没有列出安装命令
- 本地 API 兼容 OpenAI 接口，可用 `POST /v1/audio/speech` 和 `GET /v1/models`，OpenAI TTS 客户端只需改 base URL
- 如果需要通过反向代理、局域网主机名或 Docker 端口映射访问，升级 0.7 前请先看 0.7.0 changelog 的 Security 一节
