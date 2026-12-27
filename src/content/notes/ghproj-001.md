---
title: "oumi：端到端的基础模型平台"
description: "端到端的基础模型平台 · oumi-ai/oumi · ⭐ 9.5k"
pubDate: "2025-02-09"
heroImage: "/images/notes/oumi-ai-oumi/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 端到端的基础模型平台

## 📦 项目信息

- 🔗 GitHub：[oumi-ai/oumi](https://github.com/oumi-ai/oumi)
- ⭐ 9.5k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agentic-ai` `dpo` `fine-tuning` `gemma` `gpt-oss` `grpo` `inference` `llama`
- 🌐 官网：https://oumi.ai

## 📝 仓库简介

Easily fine-tune (SFT/RL), evaluate, and deploy Qwen, Gemma, or any open agentic LLM/VLM!

## 🎯 有什么用

Oumi 是一个端到端的基础模型平台，提供统一的 API，用于训练、评估、推理和部署模型。它支持从本地开发到云端的全流程，适合研究和生产场景。

## 🧩 能解决什么

- 零样板快速上手：提供现成的 recipes，内置训练循环和数据管线，几分钟即可开始训练、评估和推理。
- 覆盖完整工作流：统一处理训练、评估、推理、LLM-as-a-judge 及作业管理。
- 企业级可靠性与研究友好：经大规模训练验证，支持可复现实验和灵活的自定义组件。
- 云端扩展方便：用 `oumi launch` 在 AWS、Azure、GCP、Lambda 等平台远程运行作业。

## 🚀 怎么部署

- 用 pip 或 uv 安装 Python 包：运行 `uv pip install oumi`；如需 GPU 支持，运行 `uv pip install 'oumi[gpu]'`；也可运行 `uv pip install git+https://github.com/oumi-ai/oumi.git` 安装开发版。
- 用 Docker 部署：先运行 `docker pull ghcr.io/oumi-ai/oumi:latest` 拉取镜像，再运行 `docker run --gpus all -it ghcr.io/oumi-ai/oumi:latest oumi --help` 验证安装；训练时用 `-v $(pwd):/workspace` 挂载配置文件。
- 用一键脚本安装（实验性）：运行 `curl -LsSf https://oumi.ai/install.sh | bash`。
- 用 CLI 运行：运行 `oumi train -c <config>`、`oumi evaluate -c <config>` 或 `oumi infer -c <config> --interactive`；也可运行 `oumi launch up -c <config>` 在云端远程执行。
