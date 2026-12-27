---
title: "AirLLM：低显存运行大模型的推理工具"
description: "低显存运行大模型的推理工具 · lyogavin/airllm · ⭐ 45k"
pubDate: "2026-08-08"
heroImage: "/images/notes/lyogavin-airllm/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 低显存运行大模型的推理工具

## 📦 项目信息

- 🔗 GitHub：[lyogavin/airllm](https://github.com/lyogavin/airllm)
- ⭐ 45k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`chinese-llm` `chinese-nlp` `finetune` `generative-ai` `instruct-gpt` `instruction-set` `llama` `llm`

## 📝 仓库简介

AirLLM 2.8T LLM inference with single 4GB GPU.

## 🎯 有什么用

AirLLM 是一个在低显存下推理大语言模型的工具，无需量化、蒸馏或剪枝就能把 70B 级模型放进单张 4GB 显卡，适合显存有限、又想跑大模型的个人开发者和小团队。

## 🧩 能解决什么

- 显存不足时，用 4GB 单卡推理 70B 级大模型，README 称 DeepSeek-V3（671B）约 12GB、Qwen3-235B 约 3GB、Kimi K3（2.8T）约 3.72GB。
- 支持不少主流模型，如 Qwen、Llama 3.x/4、DeepSeek V2/V3、Phi-4、Gemma、ChatGLM、Mistral、Baichuan、InternLM 等，并通过统一的 `AutoModel` 自动识别模型类型。
- 支持 FP8 与 8bit/4bit 量化，提供压缩模式，README 称可带来约 3 倍推理提速，并支持预取以重叠加载与计算。
- 也能在低显存下训练超大模型：README 称 Qwen3.8-Flash-Next（125B）可在 6GB 内训练，Qwen3.8-27B 在约 2GB、seq 512 下训练；此外还支持 macOS 运行和 CPU 推理。

## 🚀 怎么部署

- 先安装 Python 包：`pip install airllm`。
- 按 README 的 Quickstart 初始化模型类（早期示例为 `AirLLMLlama2`）后即可推理；新版本可用 `AutoModel` 自动识别模型类型。
- 部分新模型有额外依赖和版本要求，例如 Kimi K3 需要 `pip install compressed-tensors flash-attn`、CUDA 12 版 torch 和 transformers 4.56.x，Qwen3.8-Flash-Next 需要含 `qwen4_exp` 的 transformers。
- 更多配置、压缩、macOS、流式输出和训练用法见 README 对应章节。
