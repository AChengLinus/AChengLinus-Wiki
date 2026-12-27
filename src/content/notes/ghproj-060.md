---
title: "WeKnora：文档理解检索框架"
description: "文档理解检索框架 · Tencent/WeKnora · ⭐ 40k"
pubDate: "2025-12-21"
heroImage: "/images/notes/tencent-weknora/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "效率工具"]
---

> 💡 文档理解检索框架

## 📦 项目信息

- 🔗 GitHub：[Tencent/WeKnora](https://github.com/Tencent/WeKnora)
- ⭐ 40k star
- 🏷️ 仓库标签：`agent` `agentic` `ai` `chatbot` `dsh-plugin` `embeddings` `evaluation` `generative-ai`
- 🌐 官网：https://weknora.weixin.qq.com

## 📝 仓库简介

Open-source LLM knowledge platform: turn raw documents into a queryable RAG, an autonomous reasoning agent, and a self-maintaining Wiki.

## 🎯 有什么用

WeKnora 是腾讯开源的文档理解与知识管理框架，面向问答、任务与 Wiki 场景，帮助组织把知识用起来。它支持接入多种模型、向量库和存储后端，并可在本地或私有云部署以保留数据在自己环境中。

## 🧩 能解决什么

- 提供知识库问答与文档理解检索，可管理知识库并对接微信公众号、小程序等场景
- 支持多步推理的 Agent 任务，配备技能沙箱（Docker/E2B/Cube）、本地浏览器操作、MCP 工具与跨会话长期记忆
- 将文档组织为 Wiki，支持知识图谱与回滚
- 支持模型、向量数据库、存储后端替换，并提供 Langfuse 追踪 Agent 步骤与 token 用量

## 🚀 怎么部署

- 使用 Docker Compose 自托管：`git clone https://github.com/Tencent/WeKnora.git`、`cd WeKnora`、`cp .env.example .env`（按需编辑）、`docker compose pull`、`docker compose up -d`
- 启动后访问 Web UI `http://localhost`，后端 API 为 `http://localhost:8080`，Langfuse 追踪为 `http://localhost:3000`，并按引导完成初始化
- 使用本地 Ollama 模型时先运行 `ollama serve > /dev/null 2>&1 &`，再按文档配置 Ollama 嵌入模型名与 `OLLAMA_BASE_URL`
- 也可用 Kubernetes 自托管部署，或使用微信对话开放平台、腾讯云等在线方式
