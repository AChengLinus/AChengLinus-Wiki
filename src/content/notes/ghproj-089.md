---
title: "nanobot：超轻量的clawdbot"
description: "超轻量的clawdbot · HKUDS/nanobot · ⭐ 51k"
pubDate: "2026-02-08"
heroImage: "/images/notes/hkuds-nanobot/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "设计"]
---

> 💡 超轻量的clawdbot

## 📦 项目信息

- 🔗 GitHub：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)
- ⭐ 51k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agent-framework` `ai-agent` `ai-agents` `chatbot` `chatops` `discord-bot` `llm-agents` `llms`
- 🌐 官网：https://nanobot.wiki

## 📝 仓库简介

Your lightweight open-source personal agent.

## 🎯 有什么用

nanobot 是一个自托管的 AI 工作台，用一个轻量 Python 网关加上精心制作的 WebUI，让你在浏览器、终端或常用聊天软件里直接调用各家 AI 模型干活。适合想要本地掌控、不想装重型桌面运行时的个人开发者和小团队。

## 🧩 能解决什么

- 在同一个界面里并行开最多四个话题窗格，边聊边排队追问，用 `@` 跨会话拉取上下文
- 模型来源灵活：OpenRouter、Anthropic、OpenAI、Gemini、DeepSeek、Codex/Copilot OAuth，以及本地 Ollama、vLLM、LM Studio
- WebUI 和终端 TUI 共用同一个网关与历史记录，从浏览器切到命令行不丢上下文
- 想直接下指令也能用单条命令跑：`nanobot agent -m "Hello!"`

## 🚀 怎么部署

- 环境要求：Python 3.11+，并准备好云服务商、OAuth 订阅或本地模型服务之一
- macOS/Linux 一行安装：`curl -fsSL https://raw.githubusercontent.com/HKUDS/nanobot/main/scripts/install.sh | sh`；Windows 用 `irm https://raw.githubusercontent.com/HKUDS/nanobot/main/scripts/install.ps1 | iex`
- 也可用 `uv tool install nanobot-ai` 或 `python -m pip install nanobot-ai` 安装，再运行 `nanobot webui` 启动界面
- 远程服务器可 `nanobot webui --no-open` 后用 SSH 端口转发访问；具体见 README 的 Quick Start 与 docs/quick-start.md
