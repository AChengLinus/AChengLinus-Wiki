---
title: "Hermes Agent：会自己进化的AI智能体"
description: "会自己进化的AI智能体 · NousResearch/hermes-agent · ⭐ 276k"
pubDate: "2026-04-12"
heroImage: "/images/notes/nousresearch-hermes-agent/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具"]
---

> 💡 会自己进化的AI智能体

## 📦 项目信息

- 🔗 GitHub：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- ⭐ 276k star
- 🏷️ 仓库标签：`ai` `ai-agent` `ai-agents` `anthropic` `chatgpt` `claude` `claude-code` `codex`
- 🌐 官网：https://hermesagent.com

## 📝 仓库简介

The agent that grows with you.

## 🎯 有什么用

Nous Research 出品的开源 AI 智能体，能记住你的偏好、检索历史对话，并把复杂任务沉淀成可复用的技能。适合想在日常工作和终端里用上会自我进化的 AI 助手的人。

## 🧩 能解决什么

- 跨平台对话与记忆：Telegram、Discord、Slack、WhatsApp、Signal 和 CLI 共用同一个网关进程，支持语音转写和跨平台续聊
- 自我进化：自动整理记忆、在复杂任务后创建技能、在使用中持续改进技能，并用 FTS5 会话检索做跨会话回忆
- 定时自动化：内置 cron 调度器，可用自然语言安排日报、夜间备份、每周审计等无人值守任务
- 并行与扩展：可拆分隔离的子智能体并行干活，支持本地、Docker、SSH、Modal、Daytona、Vercel Sandbox 等多种运行后端

## 🚀 怎么部署

- 桌面端：macOS、Windows、Linux 从 hermesagent.com/desktop 下载 Hermes Desktop
- Linux/macOS/WSL2 命令行：`curl -fsSL https://hermesagent.com/install.sh | bash`
- Windows 原生 PowerShell：`iex (irm https://hermesagent.com/install.ps1)`
- Android/Termux 需用单独的 Termux 指南和 APT 仓库安装；模型可在安装后用 `hermes model` 切换，细节见 README 的 Quick Install 和官方文档
