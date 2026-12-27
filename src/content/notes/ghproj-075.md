---
title: "MiroThinker：开源的深度研究agent"
description: "开源的深度研究agent · MiroMindAI/MiroThinker · ⭐ 8.5k"
pubDate: "2026-01-17"
heroImage: "/images/notes/miromindai-mirothinker/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 开源的深度研究agent

## 📦 项目信息

- 🔗 GitHub：[MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker)
- ⭐ 8.5k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agent` `agent-framework` `browsecomp` `deep-research` `futurex` `gaia` `hle` `research-agent`
- 🌐 官网：https://miromind.ai/

## 📝 仓库简介

MiroThinker is a deep research agent optimized for complex research and prediction tasks. Our latest models, MiroThinker-1.7, achieves 74.0 and 75.3 on the BrowseComp and BrowseComp Zh, respectively.

## 🎯 有什么用

MiroThinker 是 MiroMindAI 开源的深度研究 agent，专注研究和预测类任务，能自主完成长链条、多步骤的检索与推理（BrowseComp 88.2）。适合需要深度检索分析、金融预测或做 benchmark 评测的研究者和开发者。

## 🧩 能解决什么

- 深度研究与多步信息检索：在 BrowseComp、BrowseComp-ZH、HLE、GAIA 等基准上做长链条搜索与推理
- 长上下文任务：支持 256K 上下文窗口、单任务最多数百次工具调用（v1.0 最高 600 次，1.7 为 300 次）
- 预测类场景：v1.5 系列针对金融预测做了优化，30B/235B 多档参数可选
- 报告产出：在线版支持生成、预览和分享研究性深度报告，可上传 .pdf、.doc、.ppt、.xls、.jpg 等文件
- 评测与复现：README 提供基准评测和 trace 采集章节，可用于对比和复现实验结果

## 🚀 怎么部署

- 模型权重从 HuggingFace 的 miromind-ai 集合下载（如 MiroThinker-1.7、MiroThinker-v1.5），再按 README 的 Quick Start 安装运行
- 可直接在在线版试用：https://dr.miromind.ai/
- 本地交互体验可使用仓库自带的 Gradio Demo：`apps/gradio-demo`
- README 提到提供了精简的部署选项，可降低资源占用并加快启动；具体命令和依赖以 README 的 Quick Start 为准
