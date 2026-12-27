---
title: "OmniParser：视觉AI工具"
description: "视觉AI工具 · microsoft/OmniParser · ⭐ 26k"
pubDate: "2025-02-23"
heroImage: "/images/notes/microsoft-omniparser/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "设计"]
---

> 💡 视觉AI工具

## 📦 项目信息

- 🔗 GitHub：[microsoft/OmniParser](https://github.com/microsoft/OmniParser)
- ⭐ 26k star ｜ ⚖️ CC-BY-4.0

## 📝 仓库简介

A simple screen parsing tool towards pure vision based GUI agent

## 🎯 有什么用

OmniParser 是微软开源的屏幕解析工具，能把界面截图拆成结构化的元素列表（图标定位加功能描述），让 GPT-4V 等只靠视觉的模型能更准确地在界面具体区域执行操作。适合做 GUI Agent、自动化测试和界面理解的研究者与开发者。

## 🧩 能解决什么

- 把截图变成模型看得懂的结构化界面元素，提升动作定位的准确度
- 支持纯视觉的 GUI Agent 操作 Windows 等桌面界面，不依赖 DOM 或控件树
- 配合 OmniTool 控制 Windows 11 虚拟机，可接入 OpenAI、DeepSeek、Qwen、Anthropic Computer Use 等模型
- 支持本地记录操作轨迹，用来积累自己领域的 Agent 训练数据

## 🚀 怎么部署

- 克隆仓库后建环境：`conda create -n "omni" python==3.12`、`conda activate omni`、`pip install -r requirements.txt`
- 从 Hugging Face 下载权重到 `weights` 目录：YOLOv9-E 检测器需按 README 用 `--revision refs/pr/37` 拉取；caption 模型下载 `icon_caption` 下的文件，再将其重命名为 `icon_caption_florence`
- 跑示例看 `demo.ipynb`，或用 `python gradio_demo.py` 启动 Gradio 演示
- 详细步骤以 README 的 Install 章节为准
