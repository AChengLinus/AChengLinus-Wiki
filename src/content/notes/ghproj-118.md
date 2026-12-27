---
title: "OpenMAIC：清华多智能体互动课堂"
description: "清华多智能体互动课堂 · THU-MAIC/OpenMAIC · ⭐ 49k"
pubDate: "2026-03-28"
heroImage: "/images/notes/thu-maic-openmaic/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具"]
---

> 💡 清华多智能体互动课堂

## 📦 项目信息

- 🔗 GitHub：[THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC)
- ⭐ 49k star ｜ ⚖️ MIT

## 📝 仓库简介

Open Multi-Agent Interactive Classroom — Get an immersive, multi-agent learning experience in just one click

## 🎯 有什么用

OpenMAIC 是清华 THU-MAIC 的多智能体互动课堂项目，可一键获得沉浸式多智能体学习体验，并支持图片生成、讲解、视频片段、联网搜索与网页抓取等能力。

## 🧩 能解决什么

- 提供一键式、沉浸式的多智能体互动学习体验
- 支持生成插图、讲解、视频片段、联网搜索和网页抓取
- 支持接入 OpenAI、Kimi、MiniMax、Grok、豆包、智谱、Ollama、Lemonade、FunASR 及任意 OpenAI 兼容 API
- 支持通过 OpenMAIC Skill 与 OpenClaw、Codex、DeepSeek、WorkBuddy 等集成，从飞书、Slack、Telegram、多种消息应用或 IDE 生成课堂

## 🚀 怎么部署

- 准备 Node.js >= 24 和 pnpm >= 10；在 macOS、Linux（glibc）和 Windows x64 上通常无需单独安装数据库
- 克隆并安装：`git clone https://github.com/THU-MAIC/OpenMAIC.git`、`cd OpenMAIC`、`pnpm install`
- 复制配置：`cp .env.example .env.local` 和 `cp openmaic.example.yml openmaic.yml`；在 `.env.local` 中配置 `OPENAI_API_KEY`，或改用其他已有密钥的 provider
- 在 Alpine Linux 和 Windows on ARM 上，需使用自有数据库或通过 Docker 部署
