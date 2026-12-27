---
title: "ktransformers：大模型推理框架"
description: "大模型推理框架 · kvcache-ai/ktransformers · ⭐ 20k"
pubDate: "2025-02-16"
heroImage: "/images/notes/kvcache-ai-ktransformers/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 大模型推理框架

## 📦 项目信息

- 🔗 GitHub：[kvcache-ai/ktransformers](https://github.com/kvcache-ai/ktransformers)
- ⭐ 20k star ｜ ⚖️ Apache-2.0
- 🌐 官网：https://kvcache-ai.github.io/ktransformers/

## 📝 仓库简介

A Flexible Framework for Experiencing Heterogeneous LLM Inference/Fine-tune Optimizations

## 🎯 有什么用

KTransformers 是 kvcache-ai 的大模型推理框架，做 CPU-GPU 异构计算下的高效推理与微调，适合想在消费级显卡或普通 x86 服务器上跑超大模型的人。

## 🧩 能解决什么

- 能用 CPU 专家卸载等方式，在消费级 GPU 甚至单张昇腾 NPU 上跑超大 MoE 模型，已支持 DeepSeek-V4-Flash、Kimi K2、GLM-5、MiniMax-M3 等。
- 支持 LoRA 与全参数微调，可与 LLaMA-Factory 集成，覆盖 BF16/FP8/INT8、block-FP8、MXFP4、RAWINT4 等精度，也支持 RL-DPO。
- 支持长上下文和多模态输入（如 GLM-5.3-flash 的 1M token），并提供多并发和 GPU-CPU-磁盘三层 prefix cache 复用。
- 适配多种硬件后端，包括 AMX/AVX512/AVX2 的 x86 CPU、AMD ROCm、Intel Arc GPU 和 Ascend NPU。

## 🚀 怎么部署

- README 里没有统一的安装命令，推理入口见仓库的 `kt-kernel/README.md`，微调入口见 SFT 的 Quick Start / Cookbook 文档。
- 按目标模型查对应教程：`doc/en`（英文）或 `doc/zh`（中文）下都有各模型及硬件平台的 Tutorial。
- 硬件前置按需选择：x86 CPU（AMX 或 AVX512/AVX2）、NVIDIA/AMD/Intel Arc GPU 或 Ascend NPU。
- 也提供 KTransformers + AutoDL + LlamaFactory 的云端训推一体流程文档，可随用随租。
- 具体安装步骤以 README 和各教程里的 Quick Start 为准。
