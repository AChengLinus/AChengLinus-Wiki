---
title: "Heretic：大模型自动解禁工具"
description: "大模型自动解禁工具 · p-e-w/heretic · ⭐ 50k"
pubDate: "2026-06-13"
heroImage: "/images/notes/p-e-w-heretic/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 大模型自动解禁工具

## 📦 项目信息

- 🔗 GitHub：[p-e-w/heretic](https://github.com/p-e-w/heretic)
- ⭐ 50k star ｜ ⚖️ AGPL-3.0
- 🏷️ 仓库标签：`abliteration` `anti-censorship` `anticensorship` `censorship` `censorship-resistance` `llm` `transformer`
- 🌐 官网：https://heretic-project.org

## 📝 仓库简介

Training-free language model modification: Remove censorship, suppress slop, reduce sycophancy, and more

## 🎯 有什么用

Heretic 是个免训练的大模型改造工具：不用重训，靠数学方法直接改模型行为，默认就是去掉审查/拒答。适合手上有显卡、想把本地跑的开源模型调成自己想要的样子的用户。注意：这个仓库现已归档（archived）。

## 🧩 能解决什么

- 去除模型的拒答和审查（默认动作）
- 减少废话（slop）、降低谄媚、减少幽默、调整情绪倾向、缩短回复长度，都有现成配置文件
- 支持大多数 dense 模型、部分多模态模型、多种 MoE 和混合架构，可用 bitsandbytes 4-bit 量化省显存
- 支持自定义 scorer 插件，自己定义要优化什么行为

## 🚀 怎么部署

- 准备 Python 3.10+ 环境，装好适配硬件的 PyTorch 2.6+
- 安装并运行：`pip install -U heretic-llm`，然后 `heretic Qwen/Qwen3-4B-Instruct-2507`（换成你要改的模型）
- 配置：默认做 censorship removal，想换行为就选 README 里的配置文件，或自己写 `config.toml` 放工作目录，也可用 `HERETIC_CONFIG_FILE` 指定路径（1.x 配置与 2.x 不兼容，需按迁移指南改）
- 跑完后可选保存模型、上传 Hugging Face、对话测试或跑基准；显存紧张可把 `quantization` 设为 `bnb_4bit`
