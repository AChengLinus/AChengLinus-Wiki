---
title: "Gemma4：谷歌最新开源模型"
description: "谷歌最新开源模型"
pubDate: "2026-04-04"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 谷歌最新开源模型

## 📦 项目信息

- 🔗 GitHub：视频简介没给链接，GitHub 上没搜到对应仓库

## 🎯 有什么用

谷歌 Gemma 4 开源模型系列：有 E2B、E4B、26B MoE、31B Dense 四个规格，Apache 2.0 许可，主打复杂推理与智能体（Agent）工作流。

## 🧩 能解决什么

- 本地 / 私有化跑大模型：权重开放，可自行下载部署、微调。
- 端侧 AI：E2B / E4B 针对手机、物联网设备优化，推理时只激活约 20 亿 / 40 亿参数，省内存、省电。
- 推理、编码、Agent 和多模态任务：比上一代更强，上下文窗口更大。
- 按设备选型：小设备用 E2B / E4B，通用场景用 26B MoE 或 31B Dense（开源榜前列）。

## 🚀 怎么部署

- 从 Hugging Face 下载权重（huggingface.co/blog/gemma4 有链接和模型卡）。
- 官方开箱支持 NVIDIA、AMD GPU 和 Google Cloud TPU；Mac 用户等社区更新 MLX 版本。
- 用模型卡里的 transformers 推理代码加载即可。
