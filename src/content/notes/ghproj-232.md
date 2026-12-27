---
title: "Octop：开源版 WorkBuddy"
description: "开源版 WorkBuddy · TencentCloud/Octop · ⭐ 14k"
pubDate: "2026-10-05"
heroImage: "/images/notes/tencentcloud-octop/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "系统工具"]
---

> 💡 开源版 WorkBuddy

## 📦 项目信息

- 🔗 GitHub：[TencentCloud/Octop](https://github.com/TencentCloud/Octop)
- ⭐ 14k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agent` `agent-memory` `agentic-ai` `docker` `harness` `knowledge-base` `local-first` `long-term-memory`
- 🌐 官网：https://octop.cloud

## 📝 仓库简介

A smarter, self-hosted AI assistant — multi-user, multi-agent.

## 🎯 有什么用

Octop 是腾讯云开源的「开源版 WorkBuddy」，一个可自托管、多用户、多智能体的 AI 助手平台，适合家庭和小团队，让每个人都能在后台切换不同的专家智能体来处理任务。

## 🧩 能解决什么

- 个人助理场景：让专门的智能体帮你写周报、整理笔记、管理日程，记忆会随工作区保存。
- 家庭/团队共享：一个管理员账号即可多人使用，按成员分配不同的智能体和专家，还能按场景切换专家库里的角色。
- 多端接入：可在 Web 控制台、CLI，以及飞书、钉钉、QQ、微信、Telegram、Discord、企业微信等 IM 里对话，也可以通过 HTTP/SSE/WebSocket 接入。
- 隐私和可控：全量自托管，数据都放在本机 `~/.octop/` 下，并带有 JWT 多用户隔离、工具审批、shell 命令护栏和 PII 脱敏。
- 能力扩展：知识库 RAG、Connectors（OAuth + MCP）、插件、ACP 对接 IDE，以及终端 AI+、浏览器 AI+、远程桌面等。

## 🚀 怎么部署

- 环境要求：Python 3.12+，项目以 MIT 协议开源，当前版本 1.0.3，并发布到 PyPI（`octop` 包）。
- 启动方式：单进程运行 `octop run`，会同时起 Web 控制台、CLI、IM 频道和定时任务；控制面数据库默认是 SQLite，也可以选 PostgreSQL，数据默认落在 `~/.octop/`。
- 客户端：除 Web 控制台外，还提供 Windows / macOS / Linux 桌面客户端和 FnOS 包。
- 具体安装步骤和参数细节 README 摘录里没有展开，请以仓库 README 的 Quick Start 章节为准。
