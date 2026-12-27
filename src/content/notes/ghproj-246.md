---
title: "DeepInfer：DeepSeek的大规模模型推理框架"
description: "DeepSeek的大规模模型推理框架 · deepseek-ai/DeepInfer · ⭐ 28k"
pubDate: "2026-10-31"
heroImage: "/images/notes/deepseek-ai-deepinfer/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 DeepSeek的大规模模型推理框架

## 📦 项目信息

- 🔗 GitHub：[deepseek-ai/DeepInfer](https://github.com/deepseek-ai/DeepInfer)
- ⭐ 28k star ｜ ⚖️ Apache-2.0

## 📝 仓库简介

DeepInfer: High-performance, large-scale inference framework for DeepSeek models

## 🎯 有什么用

DeepInfer 是 DeepSeek 开源的大规模模型推理框架，支撑其线上生产服务，本次开源提供离线推理能力，目前只支持 DeepSeek-V4.1-Flash。适合要用 NVIDIA SM100 GPU 或华为昇腾 950 NPU 做大模型推理的团队。

## 🧩 能解决什么

- 提供优化算子（FlashMLA、DeepGEMM、DeepEP、TileLang 等）以及模型和采样器运行时，支持 Attention DP 与均衡 CP、MoE EP 加 EPLB 等并行方式。
- 用 DSpark 和置信度调度的验证方式加速解码，用 SWA 有界重放减少 decoder prefill 计算量。
- 默认开启异步调度，使 CPU 的批次调度与设备执行重叠，降低调度开销。
- 支持 batch-invariant 推理、确定性采样和结构化输出（正则、JSON schema、EBNF 语法）。

## 🚀 怎么部署

- 环境要求：Linux、GCC >= 13.0、Python 3.12；NVIDIA 需 CUDA >= 13.2，昇腾需 CANN 9.3。
- 在空的 Python 3.12 环境中设置 `export DEEPINFER_ACCELERATOR=nvidia`（昇腾平台换成 `ascend`），然后运行 `./build.sh` 编译。
- 运行 `python examples/offline_inference.py` 进行离线推理；首次运行会从 Hugging Face 下载 `deepseek-ai/DeepSeek-V4.1-Flash-1017`，可以用 `DEEPINFER_MODEL_DIR` 指定本地模型，或用 `DEEPINFER_USE_MODELSCOPE=1` 从 ModelScope 下载。
- 完整的在线服务还需要额外的 KV cache 系统、VE/Prefill/Decode 分离以及数据并行副本的负载均衡，这些不在本次发布中，具体可参考 README 指向的 `doc/inference_deployment_qa.md`。
