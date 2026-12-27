---
title: "Hindsight：AI Agent 的长期记忆系统"
description: "AI Agent 的长期记忆系统 · vectorize-io/hindsight · ⭐ 77k"
pubDate: "2026-09-26"
heroImage: "/images/notes/vectorize-io-hindsight/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "系统工具"]
---

> 💡 AI Agent 的长期记忆系统

## 📦 项目信息

- 🔗 GitHub：[vectorize-io/hindsight](https://github.com/vectorize-io/hindsight)
- ⭐ 77k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agentic-ai` `agents` `ai-memory` `memory`
- 🌐 官网：https://hindsight.ai/oss

## 📝 仓库简介

Hindsight: Agent Memory That Learns.

## 🎯 有什么用

Hindsight 是一个开源（MIT）的 AI Agent 长期记忆系统，目标是让 Agent 不只是“回忆对话历史”，而是能随着时间积累经验、真正学会点东西。适合需要长期记忆能力的 Agent 开发者和生产环境使用。

## 🧩 能解决什么

- 让 Agent 跨会话保留和积累记忆，持续改进，而不是每次从零开始
- 减少 RAG 和知识图谱等方案在长期记忆上的短板；项目方称在 LongMemEval 上取得 SOTA
- 提供 retain / recall / reflect 三种核心操作，并提供 observations、mental models & pages、decision models、memory banks 等抽象，便于组织不同类型的记忆
- 接入方式多：两行代码封装 LLM 即可接入，并提供多种平台集成、MCP server 和文档类 coding agent 支持

## 🚀 怎么部署

- 用 Docker 一条命令启动（需先设置 OPENAI_API_KEY）：`docker run -it --pull always --name hindsight --restart unless-stopped -p 8888:8888 -p 9999:9999 -e HINDSIGHT_API_LLM_API_KEY=$OPENAI_API_KEY -v hindsight-data:/home/hindsight/.pg0 images.hindsight.ai/hindsight:latest`；API 在 8888，UI 在 9999
- 使用外部 PostgreSQL：`cd docker/docker-compose && docker compose up`；README 还提到支持 Oracle AI Database
- 支持 Python 嵌入式模式，无需额外启动 server（README Quick Start 中有说明）
- 可通过 `HINDSIGHT_API_LLM_PROVIDER` 在 25+ 个 LLM 供应商之间切换，包括本地 ollama / lmstudio / llamacpp，也包括任意 OpenAI 兼容端点
