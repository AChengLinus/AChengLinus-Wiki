---
title: "Memori：AI 记忆系统"
description: "AI 记忆系统 · MemoriLabs/Memori · ⭐ 19k"
pubDate: "2025-11-29"
heroImage: "/images/notes/memorilabs-memori/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "系统工具", "设计"]
---

> 💡 AI 记忆系统

## 📦 项目信息

- 🔗 GitHub：[MemoriLabs/Memori](https://github.com/MemoriLabs/Memori)
- ⭐ 19k star
- 🏷️ 仓库标签：`agent` `agent-memory` `agenticai` `ai` `ai-memory` `claude-code` `enterprise` `hermes`
- 🌐 官网：https://memorilabs.ai

## 📝 仓库简介

Memori is agent-native memory infrastructure. A LLM-agnostic layer that turns agent execution and conversation into structured, persistent state for production systems. Built for enterprise, Memori works with the data infrastructure you already run, no rip-and-replace, and deploys across managed cloud, single-tenant cloud, VPC, and on-premises.

## 🎯 有什么用

Memori 是一个给 AI 智能体用的记忆系统，能记住智能体做了什么（比如工具调用、决策、结果），而不只是聊了什么。它号称不挑 LLM、数据存储和框架，也能接进你现有的架构；适合需要让智能体跨会话保留上下文的开发者。

## 🧩 能解决什么

- 解决智能体每次会话结束后忘掉上下文的问题：Memori 会自动保存并召回对话与执行记录
- 用结构化记忆代替把整段长上下文塞进 prompt，从而降低 token 开销：LoCoMo 基准中平均每次查询只用 721 tokens，约为全上下文的 2.8%
- 想用自己的数据库时，可以通过 BYODB 接入自有数据存储
- 想给 OpenClaw 网关加上持久记忆时，可以用官方插件让智能体跨会话记住工具调用和结果，不必改智能体代码或提示词

## 🚀 怎么部署

- TypeScript 端：`npm install @memorilabs/memori`；Python 端：`pip install memori`
- 到 app.memorilabs.ai 注册并获取 Memori API key，设置好 `MEMORI_API_KEY` 和 LLM 的 key（如 `OPENAI_API_KEY`），然后用 `new Memori().llm.register(client)` 并把 LLM 客户端注册给 Memori；再用 `mem.attribution(entity_id=..., process_id=...)` 指定归属的用户和进程
- OpenClaw 插件：先执行 `openclaw plugins install @memorilabs/openclaw-memori` 和 `openclaw plugins enable openclaw-memori`，再执行 `openclaw memori init` 并传入 API key、entity id 和 project 参数
- 如果想用自己的数据库，请参考 README 里的 BYODB 文档；完整步骤以 `memorilabs.ai/docs/memori-cloud/` 的 Quick Start 为准
