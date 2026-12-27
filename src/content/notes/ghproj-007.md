---
title: "unsloth：大模型微调工具"
description: "大模型微调工具 · unslothai/unsloth · ⭐ 85k"
pubDate: "2025-02-16"
heroImage: "/images/notes/unslothai-unsloth/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "设计", "音视频"]
---

> 💡 大模型微调工具

## 📦 项目信息

- 🔗 GitHub：[unslothai/unsloth](https://github.com/unslothai/unsloth)
- ⭐ 85k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agent` `ai` `chatgpt` `deepseek` `fine-tuning` `gemma` `image-generation` `llama`
- 🌐 官网：https://unsloth.ai

## 📝 仓库简介

Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.

## 🎯 有什么用

Unsloth 是一个本地运行和微调大模型的工具，现在主推桌面 App，能跑 LLM、扩散/多模态、音频等模型，也能做 LoRA/QLoRA、全量微调和 RL 训练。适合想在本地或自己的显卡上加载、微调、导出并部署模型的开发者和个人用户。

## 🧩 能解决什么

- 微调提速：官方称训练比常规方案快 2 倍、显存占用减少 70%，且不损失精度。
- 训练方式覆盖全：LoRA、QLoRA、全量微调、预训练、RL、GRPO、DPO、FP8 都支持，还能训练扩散、TTS、embedding 等模型。
- 本地跑模型：支持多 GPU、NVIDIA/AMD/Intel GPU、CPU 和 Vulkan 后端，Windows、Linux、WSL、macOS 都能用；提供 OpenAI 兼容 API、Claude Code/Codex/MCP 接入、浏览器与电脑操作、RAG 和局域网/远程访问。
- 导出部署：可导出为 GGUF、NVFP4、FP8 等格式，方便接到其他推理端。

## 🚀 怎么部署

- 直接下载桌面 App：README 的 Get started 表格给出 Windows（x64/ARM64）、macOS、Linux（deb、ARM64 deb、AppImage）安装包，也可从 unsloth.ai/download 或 GitHub Releases 获取。
- 命令行安装：macOS/Linux/WSL 用 `curl -fsSL https://unsloth.ai/install.sh | sh`，Windows 用 `irm https://unsloth.ai/install.ps1 | iex`（企业环境被拦截时可改用 winget）。
- 包管理器：macOS 用 `brew install --cask unsloth`，Windows 用 `winget install --id UnslothAI.Unsloth -e`。
- Docker：镜像 `unsloth/unsloth` 可在 Docker Hub 获取，具体步骤见官方 Docker 指南和文档 docs.unsloth.ai。
