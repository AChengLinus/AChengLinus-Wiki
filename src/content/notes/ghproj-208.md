---
title: "omlx：为 Mac 优化的 LLM 推理工具"
description: "为 Mac 优化的 LLM 推理工具 · jundot/omlx · ⭐ 26k"
pubDate: "2026-08-22"
heroImage: "/images/notes/jundot-omlx/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "系统工具", "设计"]
---

> 💡 为 Mac 优化的 LLM 推理工具

## 📦 项目信息

- 🔗 GitHub：[jundot/omlx](https://github.com/jundot/omlx)
- ⭐ 26k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`apple-silicon` `inference-server` `llm` `macos` `mlx` `openai-api`
- 🌐 官网：https://omlx.ai

## 📝 仓库简介

LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar

## 🎯 有什么用

oMLX 是一款针对 Apple Silicon Mac 优化的本地 LLM 推理工具，通过菜单栏直接管理模型服务。它适合想在本地运行模型、并为 Claude Code 等工具接入本地推理的个人开发者。

## 🧩 能解决什么

- 常用模型常驻内存，较大模型按需自动换入，上下文上限可设置，全部在菜单栏中管理
- KV 缓存跨内存热层和 SSD 冷层持久化；对话中途上下文变化后，历史缓存仍可复用，适合真实编码工作流
- 自动发现模型目录中的 LLM、VLM、embedding 和 rerank 模型，提供 OpenAI 兼容接口 `http://localhost:8000/v1` 和内置聊天界面
- 原生自定义内核加速 GLM-5.2、MiniMax M3、Qwen3.5 等模型族；以 GLM-5.2 为例，启用内核后融合 DSA 预填充约快 30 倍（M3 Ultra 上 845 对约 29 tok/s）

## 🚀 怎么部署

- macOS App：从 Releases 下载 `.dmg`，拖入 Applications 即可，App 支持应用内自动更新
- Homebrew：`brew tap jundot/omlx https://github.com/jundot/omlx` 后执行 `brew install jundot/omlx/omlx --with-custom-kernel`（需要完整 Xcode），再用 `omlx start` 作为后台服务启动
- 源码安装：`git clone` 后执行 `make install`；无完整 Xcode 时用 `make install-no-kernels`，或直接使用官方 DMG
- 环境要求 macOS 15.0+、Python 3.11–3.13、Apple Silicon；前台运行：`omlx serve --model-dir ~/models`
