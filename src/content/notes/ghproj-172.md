---
title: "DeepSpec：DeepSeek 的推理加速框架"
description: "DeepSeek 的推理加速框架 · deepseek-ai/DeepSpec · ⭐ 7.4k"
pubDate: "2026-07-04"
heroImage: "/images/notes/deepseek-ai-deepspec/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "网络"]
---

> 💡 DeepSeek 的推理加速框架

## 📦 项目信息

- 🔗 GitHub：[deepseek-ai/DeepSpec](https://github.com/deepseek-ai/DeepSpec)
- ⭐ 7.4k star ｜ ⚖️ MIT

## 📝 仓库简介

DeepSpec: a full-stack codebase for training and evaluating speculative decoding algorithms

## 🎯 有什么用

DeepSpec 是 DeepSeek 开源的推理加速框架，提供从数据准备、草稿模型训练到评测的完整代码，用于实现投机解码（speculative decoding）。它面向想要加速大模型推理、并愿意训练或微调草稿模型的开发者与研究者。

## 🧩 能解决什么

- 提供一套完整流程：下载数据、重新生成目标模型答案、准备 target cache，并训练草稿模型。
- 加速推理：通过草稿模型配合投机解码，提高目标模型的生成速度，并在 gsm8k、math500、aime25、humaneval、mbpp、livecodebench、mt-bench 等基准上评测接受率。
- 支持 DSpark、DFlash、Eagle3 三种草稿模型算法，并提供 Qwen3-4B/8B/14B、gemma-4-12B-it 的预训练权重可直接使用。
- 适合需要复现论文结果，或针对不同目标模型进行自定义微调的场景（例如目标模型采用 thinking 模式时）。

## 🚀 怎么部署

- 运行 `python -m pip install -r requirements.txt` 安装 Python 依赖；数据准备阶段还需要一个能提供目标模型推理服务的引擎，详见 `scripts/data/README.md`。
- 按 `scripts/data/README.md` 的步骤依次完成数据下载与切分、答案重生成、构建 target cache（默认使用 Qwen3-4B 时缓存约 38 TB，需要提前规划存储空间）。
- 训练：运行 `bash scripts/train/train.sh`，通过 `config_path` 选择 `config/` 下的配置（例如 `config/dspark/dspark_qwen3_4b.py`），并可用 `--opts` 覆盖单个配置项；权重默认输出到 `~/checkpoints/<project_name>/<exp_name>/step_*`。
- 评测：运行 `bash scripts/eval/eval.sh`，设置 `target_name_or_path` 和 `draft_name_or_path`；默认脚本假设单节点 8 卡，卡数更少时请调整 `CUDA_VISIBLE_DEVICES`。
