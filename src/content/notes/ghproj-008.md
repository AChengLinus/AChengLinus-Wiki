---
title: "data-formulator：AI数据可视化工具"
description: "AI数据可视化工具 · microsoft/data-formulator · ⭐ 18k"
pubDate: "2025-02-16"
heroImage: "/images/notes/microsoft-data-formulator/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "数据"]
---

> 💡 AI数据可视化工具

## 📦 项目信息

- 🔗 GitHub：[microsoft/data-formulator](https://github.com/microsoft/data-formulator)
- ⭐ 18k star ｜ ⚖️ MIT
- 🌐 官网：https://data-formulator.ai/

## 📝 仓库简介

🪄 Data Formulator is an interactive AI-powered data analysis system makes it easy to connect, explore and visualize data.

## 🎯 有什么用

Data Formulator 是微软开源的 AI 数据可视化工具，能用自然语言提问的方式探索数据、生成和打磨图表。适合数据分析师、业务同学和需要快速做探索性分析的人，在线 demo 可直接试。

## 🧩 能解决什么

- 多数据源统一接入：文件、本地文件夹、数据库、Databricks 等，由数据连接器统一管理并记住数据间的关系
- 边问边看：加载数据、提问、看结果放在同一条流程里，不用在多个工具间来回切
- 分支式探索：用 Data Thread 分叉不同问题、对比不同分析路径，长对话也不丢上下文
- 图表与报告：基于 Flint 的 30+ 图表类型，带推荐、主题和样式微调，还能做成可编辑报告分享

## 🚀 怎么部署

- 在线试用：打开 https://data-formulator.ai
- 本地运行稳定版：`pip install data_formulator`，或免安装直接 `uvx data_formulator`
- 体验 0.8 beta：`pip install --pre data_formulator==0.8.0b1` 或 `uvx data_formulator@0.8.0b1`
- 模型通过 LiteLLM 接入，支持 OpenAI、Azure、Anthropic、Ollama 等，具体配置看 README 的 Get Started
