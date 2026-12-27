---
title: "Cognee：AI的个性化动态记忆"
description: "AI的个性化动态记忆 · topoteretes/cognee · ⭐ 34k"
pubDate: "2025-12-06"
heroImage: "/images/notes/topoteretes-cognee/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "数据"]
---

> 💡 AI的个性化动态记忆

## 📦 项目信息

- 🔗 GitHub：[topoteretes/cognee](https://github.com/topoteretes/cognee)
- ⭐ 34k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agent-memory` `agent-skills` `ai` `ai-agents` `ai-memory` `cognitive-architecture` `cognitive-memory` `context-engineering`
- 🌐 官网：https://www.cognee.ai

## 📝 仓库简介

Cognee: AI Memory for Agents.

## 🎯 有什么用

Cognee 是一个免费开源的 AI 记忆平台，把文档、代码和对话转换成可自托管的持久知识图谱，让 AI 智能体跨会话保留记忆并可检索复用。适合需要为 AI 智能体或团队搭建长期记忆与知识库的开发者。

## 🧩 能解决什么

- 让 AI 智能体跨运行保留项目上下文、历史决策和修复经验，不用每次从头开始。
- 把文档、对话、工单、代码等汇总成共享知识图谱，帮助团队和智能体理顺决策与实现之间的关联。
- 用自定义数据模型和本体（ontology）来组织记忆，让智能体更贴合你的业务领域和实体关系。
- 提供 remember、recall、forget、improve 等操作，支持把会话中的经验提炼成长期可检索的知识。

## 🚀 怎么部署

- 运行环境要求 Python 3.10–3.14，用 `uv pip install cognee` 安装（也可用 pip 等 Python 包管理器）。
- 在运行目录创建 `.env` 并写入 `LLM_API_KEY`（默认 OpenAI），也支持 Anthropic、Gemini、Azure OpenAI、AWS Bedrock、Ollama、OpenRouter 等；不提供 key 也能在 CPU 上用小型本地模型免费运行。
- 在 Python 中调用 API 启动流程，例如 `await cognee.remember("...")` 写入知识图谱，再使用 recall 等操作检索。
- 其他环境变量配置见 README 和项目内的 `.env.template`，完整步骤参考 README 的 Quickstart 和官方文档。
