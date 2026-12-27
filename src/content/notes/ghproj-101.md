---
title: "Qwen3.5：qwen最新模型"
description: "qwen最新模型 · QwenLM/Qwen3.8 · ⭐ 4.6k"
pubDate: "2026-02-28"
heroImage: "/images/notes/qwenlm-qwen3.8/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 qwen最新模型

## 📦 项目信息

- 🔗 GitHub：[QwenLM/Qwen3.8](https://github.com/QwenLM/Qwen3.8)
- ⭐ 4.6k star ｜ ⚖️ Apache-2.0
- 🌐 官网：https://qwen.ai

## 📝 仓库简介

Qwen3.8 is the large language model series developed by Qwen team, Alibaba Group.

## 🎯 有什么用

Qwen3.8 是 Qwen 开源模型系列的最新模型，提供开放权重，并首次将 Qwen-Max 级模型开放发布。它在编码、专业工作等任务上带来显著提升。

## 🧩 能解决什么

- 提供 Qwen3.5、Qwen3.6、Qwen3.8 官方开放模型权重，可从 Hugging Face Hub 和 ModelScope 获取。
- Qwen3.8 首次开放 Qwen-Max 级模型，面向编码与专业工作等场景。
- 可通过 Qwen Studio 免费体验，或在 Qoder 中直接使用 Qwen3.8。
- 支持 llama.cpp、MLX 等本地推理方案，并可通过 Transformers Serve CLI 提供服务。

## 🚀 怎么部署

- 从 Hugging Face Hub 按模型 ID 自动下载，例如 `Qwen/Qwen3.8-27B`、`Qwen/Qwen3.6-35B-A3B`、`Qwen/Qwen3.5-397B-A17B`；也可手动执行 `huggingface download` 或 `git clone`。
- 无法访问 Hugging Face 时，可设置 `SGLANG_USE_MODELSCOPE=true` 或 `VLLM_USE_MODELSCOPE=true` 从 ModelScope 下载，也可使用 `modelscope download` 或 `git clone`。
- 使用 `llama.cpp` 时，在 Hugging Face Hub 查找以 `GGUF` 结尾的模型。
- Apple Silicon 可使用 `mlx-lm`（纯文本）或 `mlx-vlm`（视觉+文本）；也可按 Transformers Serve CLI 指南运行服务，接口位于 `http://localhost:8000/v1`。
