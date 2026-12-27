---
title: "Pixelle-Video：AI 全自动短视频"
description: "AI 全自动短视频 · AIDC-AI/Pixelle-Video · ⭐ 31k"
pubDate: "2026-05-02"
heroImage: "/images/notes/aidc-ai-pixelle-video/cover.webp"
badge: "知识库"
tags: ["知识库", "音视频", "AI", "编程工具"]
---

> 💡 AI 全自动短视频

## 📦 项目信息

- 🔗 GitHub：[AIDC-AI/Pixelle-Video](https://github.com/AIDC-AI/Pixelle-Video)
- ⭐ 31k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`aigc` `comfyui` `image-generation` `tts` `video-generation`
- 🌐 官网：https://aidc-ai.github.io/Pixelle-Video/zh

## 📝 仓库简介

🚀 AI 全自动短视频引擎 | AI Fully Automated Short Video Engine

## 🎯 有什么用

Pixelle-Video 是一个 AI 全自动短视频引擎，用于自动生成短视频；它提供 Web 界面，通过大模型和图片/视频工作流完成内容生产。

## 🧩 能解决什么

- 全自动生成短视频，减少人工剪辑与制作环节
- 在 Web 界面中配置 LLM（如通义千问、GPT 等）以及 ComfyUI / RunningHub 工作流，用于生成图片、视频等素材
- 面向 Windows 用户提供整合包，已包含所有依赖，无需手动配置环境
- 首次使用只需填入 API 密钥即可开始

## 🚀 怎么部署

- Windows：直接下载 Releases 中的整合包，无需手动安装依赖，首次使用仅需配置 API 密钥
- 源码安装的前置依赖：安装 Python 包管理器 `uv` 和 `ffmpeg`；macOS 执行 `brew install ffmpeg`，Ubuntu 和 Debian 执行 `sudo apt update && sudo apt install ffmpeg`，Windows 需下载 ffmpeg 并将 `bin` 目录加入 PATH
- 下载项目：`git clone https://github.com/AIDC-AI/Pixelle-Video.git` 后执行 `cd Pixelle-Video`
- 启动：执行 `uv run streamlit run web/app.py`，浏览器会自动打开 `http://localhost:8501`，在「⚙️ 系统配置」中填写 LLM 的 API Key 及 ComfyUI / RunningHub 配置
