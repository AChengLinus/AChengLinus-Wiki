---
title: "Switchyard：大模型路由工具"
description: "大模型路由工具 · NVIDIA-NeMo/Switchyard · ⭐ 3.9k"
pubDate: "2026-08-22"
heroImage: "/images/notes/nvidia-nemo-switchyard/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "数据"]
---

> 💡 大模型路由工具

## 📦 项目信息

- 🔗 GitHub：[NVIDIA-NeMo/Switchyard](https://github.com/NVIDIA-NeMo/Switchyard)
- ⭐ 3.9k star ｜ ⚖️ Apache-2.0

## 📝 仓库简介

Switchyard lets LLM applications route traffic across models and providers while preserving native OpenAI and Anthropic API compatibility - enabling flexible model selection, benchmarking, and cost/performance optimization.

## 🎯 有什么用

NVIDIA NeMo Switchyard 是一个开源的大模型路由库，会为 AI Agent 的每一次请求挑选合适的模型，把高效模型和更强模型组合起来，兼顾任务成功率、成本和延迟。适合想让 Agent 在多个模型之间自动切换的开发者与团队。

## 🧩 能解决什么

- 按请求内容或最近工具调用情况自动选择模型，避免全部用最贵的模型
- 在多个模型间平衡任务成功率、费用和响应延迟
- 支持通过现有网关接入（Agent Router、LiteLLM、NeMo Relay、OpenRouter）或把 Rust 核心 libsy 嵌入自己的 Agent/网关
- 提供 Rust、Python、TypeScript、Go 多语言绑定，便于接入不同技术栈

## 🚀 怎么部署

- 最简单的是借现有网关：OpenRouter 托管版把请求里的 `model` 设为 `nvidia/switchyard`；自托管的 Agent Router（Envoy 上的 OpenAI 兼容 API）、LiteLLM 示例插件和 NeMo Relay 原生插件均按各自 README 配置
- 嵌入方式：安装 Python 包 `pip install nemo-switchyard==0.5.0`，或直接使用 Rust 核心 libsy，按 `docs/getting_started.md` 的 Quickstart 运行
- 语言绑定：TypeScript 见 `bindings/typescript/README.md`，Go 见 `bindings/go/README.md`
- 注意版本限制：LiteLLM 示例为实验性且锁定 1.108.33，不支持 classifier/escalation 算法所需的中间模型调用；NeMo Relay 需 `>=1.0.0, <2.0.0`，且 0.8.x/0.9.0 开启插件后可能丢失上游错误状态与细节，启用前先看 README 的兼容性说明
