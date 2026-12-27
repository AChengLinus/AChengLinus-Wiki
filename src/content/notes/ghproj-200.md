---
title: "TencentDB-Agent-Memory：腾讯云开源的团队级 Agent 记忆系统"
description: "腾讯云开源的团队级 Agent 记忆系统 · TencentCloud/TencentDB-Agent-Memory · ⭐ 32k"
pubDate: "2026-08-08"
heroImage: "/images/notes/tencentcloud-tencentdb-agent-memory/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "效率工具", "系统工具"]
---

> 💡 腾讯云开源的团队级 Agent 记忆系统

## 📦 项目信息

- 🔗 GitHub：[TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory)
- ⭐ 32k star
- 🏷️ 仓库标签：`agent` `ai-agent` `embedding` `llm` `local-first` `long-term-memory` `memory` `openclaw-plugin`
- 🌐 官网：https://tencentdb-agent-memory.com/

## 📝 仓库简介

TencentDB Agent Memory is a team-level memory hub for AI Agents — turning conversations, docs, and code into four reusable memory assets (Chat Memory, Skill, LLM-Wiki, Code-Graph) that are governed, shared, and equipped across agents and frameworks.

## 🎯 有什么用

腾讯云开源的团队级 Agent 记忆系统，让多个 Agent 共用同一套记忆服务。适合需要让多个 Agent 使用同一套记忆服务的 Claude Code、OpenCode 等 Agent 框架用户。

## 🧩 能解决什么

- 让不同 Agent 共用同一套记忆服务，不必每个客户端都免去插件接入
- 只需把 Agent 的 base URL 指向 Proxy 并配置 User Key，即可零代码接入
- 支持统一保存会话里绑定的 Team、Agent、Task 组合，作为新会话默认
- 提供从旧版本（v1.x / v0.x）迁移现有数据的工具

## 🚀 怎么部署

- 安装：执行 `git clone https://github.com/TencentCloud/TencentDB-Agent-Memory.git`，进入 `deploy/global-images` 目录并复制 `cp .env.example .env`
- 在 `.env` 里填好两组 LLM 参数（memory 组和 proxy 组）
- 运行 `./start-all.sh` 一条命令启动 memory-core、memory-hub、proxy 三个服务
- 启动后打开面板 `http://localhost:8125`，详细步骤见 INSTALL.md
