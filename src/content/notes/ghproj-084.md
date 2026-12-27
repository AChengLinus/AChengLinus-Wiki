---
title: "openclaw：个人AI助理"
description: "个人AI助理 · openclaw/openclaw · ⭐ 397k"
pubDate: "2026-01-31"
heroImage: "/images/notes/openclaw-openclaw/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 个人AI助理

## 📦 项目信息

- 🔗 GitHub：[openclaw/openclaw](https://github.com/openclaw/openclaw)
- ⭐ 397k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`ai` `assistant` `crustacean` `molty` `openclaw` `own-your-data` `personal`
- 🌐 官网：https://openclaw.ai

## 📝 仓库简介

The AI that really does things. Any OS. Any Platform. The lobster way. 🦞 - GitHub - openclaw/openclaw: The AI that really does things. Any OS. Any Platform. The lobster way. 🦞

## 🎯 有什么用

OpenClaw 是一个开源的个人 AI 助理，运行在你自己的电脑上，能接入 Discord、Slack、Telegram、WhatsApp 等 20 多个聊天渠道，也有 macOS、iOS、Android、Windows、Linux 原生应用，适合想自己掌控数据和凭据的个人用户。

## 🧩 能解决什么

- 在既有聊天软件里直接用 AI 助理，不用另开一个 App
- 状态、记忆和凭据都存在本地，模型和代理框架（如 Claude、Codex、本地模型）可按插件替换
- 一个 Gateway 既能跑单人的“claw”，也能配置成多人共享的“multiplayer claw”
- 在消息渠道安全地接待陌生发送者，可按需开启沙箱来运行工具

## 🚀 怎么部署

- macOS、Linux、WSL2 一键安装：`curl -fsSL https://openclaw.ai/install.sh | bash`
- Windows PowerShell 安装：`iwr -useb https://openclaw.ai/install.ps1 | iex`（会自动准备好受支持的 Node.js 运行时）
- 已安装 Node.js 的话，用 npm 安装：`npm install -g openclaw@latest --allow-scripts=openclaw`（需要 Node.js 24.16.0+ 或 26.1.0+）
- 装好后运行 `openclaw onboard --install-daemon` 完成引导，再用 `openclaw gateway status` 和 `openclaw dashboard` 检查服务并打开控制面板；Docker、Nix 等其他方式见 README 的安装指南
