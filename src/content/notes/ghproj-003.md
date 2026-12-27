---
title: "Qwen2.5-VL：Qwen2.5的视觉模型"
description: "Qwen2.5的视觉模型 · QwenLM/Qwen2.5-VL · ⭐ 20k"
pubDate: "2025-02-09"
heroImage: "/images/notes/qwenlm-qwen2.5-vl/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 Qwen2.5的视觉模型

## 📦 项目信息

- 🔗 GitHub：[QwenLM/Qwen2.5-VL](https://github.com/QwenLM/Qwen2.5-VL)
- ⭐ 20k star ｜ ⚖️ Apache-2.0

## 📝 仓库简介

Qwen3-VL is the multimodal large language model series developed by Qwen team, Alibaba Group.

## 🎯 有什么用

阿里通义千问系列的视觉语言模型仓库，覆盖看图理解、视频分析、OCR、GUI 操作等任务，适合需要多模态能力的开发者做应用或微调。仓库简介写的是 Qwen2.5 的视觉模型，但 README 摘录内容已更新为 Qwen3-VL，引用的链接和新闻也多是 Qwen3-VL 的。

## 🧩 能解决什么

- 做视觉 Agent：识别屏幕元素、理解功能、调用工具，操作 PC/手机界面
- 从图片或视频生成 Draw.io、HTML/CSS/JS 代码
- 判断物体位置、视角、遮挡关系，做 2D/3D 空间定位，服务于具身智能
- 长文档和长视频理解：原生 256K 上下文、可扩展到 1M，能处理书籍和小时级视频
- 多模态推理与 STEM/数学题因果分析
- OCR 支持 32 种语言，对低光、模糊、倾斜、生僻字和长文档结构更稳
- 图片识别覆盖名人、动漫、商品、地标、动植物等

## 🚀 怎么部署

- 模型权重从 Hugging Face 或 ModelScope 的 Qwen3-VL 合集下载，有 Dense/MoE、Instruct/Thinking 多个版本，也有 FP8 版本
- 在线体验入口：Qwen Chat 和 Hugging Face 上的 Qwen3-VL-Demo
- 微调代码在仓库的 `qwen-vl-finetune` 目录（README 提到支持 Qwen2-VL 和 Qwen2.5-VL 微调）
- 也可通过阿里云百炼的 Qwen-VL API 调用；本地安装和运行命令请参考 README 的 Quick Start，摘录里没有完整写出
