---
title: "BitNet：原生1bit模型"
description: "原生1bit模型 · microsoft/BitNet · ⭐ 43k"
pubDate: "2025-04-26"
heroImage: "/images/notes/microsoft-bitnet/cover.webp"
badge: "知识库"
tags: ["知识库", "数据", "AI"]
---

> 💡 原生1bit模型

## 📦 项目信息

- 🔗 GitHub：[microsoft/BitNet](https://github.com/microsoft/BitNet)
- ⭐ 43k star ｜ ⚖️ MIT

## 📝 仓库简介

Official inference framework for 1-bit LLMs.

## 🎯 有什么用

bitnet.cpp 是面向原生 1-bit 大语言模型（LLM）的推理工具，用于准备本地推理环境并加载 BitNet 模型。它提供从 Hugging Face 下载模型、构建项目到使用 `setup_env.py` 配置推理环境的流程。

## 🧩 能解决什么

- 为 1-bit LLM 提供本地推理环境准备能力。
- 支持通过 `setup_env.py` 指定本地模型目录并选择 `i2_s` 或 `tl1` 量化类型。
- 支持从 Hugging Face 下载 BitNet 系列模型后配置运行环境。
- 提供基于 CMake、Clang 和 conda 的源码构建流程。

## 🚀 怎么部署

- 准备 `python>=3.10`、`cmake>=3.22`、`clang>=18`，并推荐安装 conda。
- 克隆仓库：`git clone --recursive https://github.com/microsoft/BitNet.git`，然后 `cd BitNet`。
- 创建并激活环境：`conda create -n bitnet-cpp python=3.10`、`conda activate bitnet-cpp`，然后安装依赖 `pip install -r requirements.txt`。
- 下载模型并配置：`huggingface-cli download microsoft/BitNet-b1.58-2B-4T-gguf --local-dir models/BitNet-b1.58-2B-4T`，然后运行 `python setup_env.py -md models/BitNet-b1.58-2B-4T -q i2_s`。
