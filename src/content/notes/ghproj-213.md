---
title: "codex：OpenAI 的开放智能体框架"
description: "OpenAI 的开放智能体框架 · openai/codex · ⭐ 140k"
pubDate: "2026-08-29"
heroImage: "/images/notes/openai-codex/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具"]
---

> 💡 OpenAI 的开放智能体框架

## 📦 项目信息

- 🔗 GitHub：[openai/codex](https://github.com/openai/codex)
- ⭐ 140k star ｜ ⚖️ Apache-2.0

## 📝 仓库简介

Coding agent that runs in your terminal.

## 🎯 有什么用

Codex CLI 是 OpenAI 推出的本地运行的编程智能体，能在你电脑上帮你读写代码、执行任务。适合开发者在终端里直接用 AI 辅助编程，也适合想接入 IDE 或桌面端的用户。

## 🧩 能解决什么

- 在本地终端里用自然语言驱动编程智能体，处理改代码、查问题等日常开发任务
- 通过 ChatGPT 账号登录直接使用，Plus、Pro、Business、Edu、Enterprise 套餐均可，也可改用 API key
- 覆盖多种使用形态：IDE 插件（VS Code、Cursor、Windsurf）、桌面端 `codex app`，以及云端版本 Codex Web
- 提供 npm、Homebrew、独立安装脚本和 GitHub Release 二进制等多种安装渠道，跨 macOS、Linux、Windows

## 🚀 怎么部署

- macOS/Linux 一键安装：`curl -fsSL https://chatgpt.com/codex/install.sh | sh`
- Windows 安装：`powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"`
- 包管理器安装：`npm install -g @openai/codex` 或 `brew install --cask codex`
- 安装后运行 `codex`，选择 Sign in with ChatGPT 登录开始使用；其他方式见 README 的 Quickstart
