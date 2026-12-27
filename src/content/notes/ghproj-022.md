---
title: "composio：AI Agent的工具集"
description: "AI Agent的工具集 · ComposioHQ/composio · ⭐ 32k"
pubDate: "2025-03-09"
heroImage: "/images/notes/composiohq-composio/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "安全", "系统工具"]
---

> 💡 AI Agent的工具集

## 📦 项目信息

- 🔗 GitHub：[ComposioHQ/composio](https://github.com/ComposioHQ/composio)
- ⭐ 32k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agentic-ai` `agents` `ai` `ai-agents` `ai-governance` `ai-tools` `aiagents` `developer-tools`
- 🌐 官网：https://docs.composio.dev

## 📝 仓库简介

The integration layer for AI agents, with 2,500+ toolkits, managed authentication, tool search, and sandboxed execution.

## 🎯 有什么用

Composio 是给 AI Agent 用的工具集，内置 2000+ 预认证工具包、按用户隔离的 session、鉴权、触发器和沙箱，让 Agent 把意图变成实际操作；适合想快速给 Agent 接上各类第三方应用的团队和开发者。

## 🧩 能解决什么

- 给 Agent 接入 2000+ 应用工具，不用自己逐个写集成
- 按用户隔离的会话管理，处理每个用户的鉴权和连接账号
- 默认只加载元工具，运行时再发现、鉴权、执行，避免把几百个工具定义塞进上下文
- 提供 OpenAI Agents、Claude Agent SDK、LangChain 等框架适配器，以及宿主 MCP 端点，方便接现成 Agent 或 MCP 客户端
- CLI 提供本地工具入口，给 Claude Code 这类编码 Agent 使用

## 🚀 怎么部署

- TypeScript：`npm install @composio/core @composio/openai-agents @openai/agents`，从 dashboard 获取 `COMPOSIO_API_KEY`
- Python：`pip install composio composio-openai-agents openai-agents`
- CLI：`curl -fsSL https://composio.dev/install | sh`，然后 `composio login`（shell 环境设置见 INSTALL.md）
- 具体用法参考 README 的 Quickstart 和 docs.composio.dev 文档
