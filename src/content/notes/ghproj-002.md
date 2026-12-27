---
title: "Janus-Pro：deepseek的多模态模型"
description: "deepseek的多模态模型 · deepseek-ai/Janus · ⭐ 18k"
pubDate: "2025-02-09"
heroImage: "/images/notes/deepseek-ai-janus/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 deepseek的多模态模型

## 📦 项目信息

- 🔗 GitHub：[deepseek-ai/Janus](https://github.com/deepseek-ai/Janus)
- ⭐ 18k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`any-to-any` `foundation-models` `llm` `multimodal` `unified-model` `vision-language-pretraining`

## 📝 仓库简介

Janus-Series: Unified Multimodal Understanding and Generation Models

## 🎯 有什么用

DeepSeek 的 Janus 系列是统一多模态理解与生成模型，提供 Janus、JanusFlow、Janus-Pro 等版本，并开放模型下载与推理示例。

## 🧩 能解决什么

- 统一多模态理解与生成能力，减少理解与生成任务分离的复杂性
- JanusFlow 将自回归语言模型与 rectified flow 结合，探索更高效的多模态统一方法
- 在 README 所述基准中，Janus 可超越此前统一模型并匹配或超过任务专用模型
- 支持学术与商业研究使用，但需遵守模型许可证条款

## 🚀 怎么部署

- 在 `Python >= 3.8` 环境中安装依赖：`pip install -e .`
- 从 Hugging Face 下载对应模型，如 `deepseek-ai/Janus-Pro-7B` 或 `deepseek-ai/Janus-1.3B`
- 按 Quick Start 示例使用 `VLChatProcessor.from_pretrained(model_path)` 加载处理器并运行推理
- 本地 Gradio Demo：`pip install -e .[gradio]`，然后运行 `python demo/app_januspro.py`
