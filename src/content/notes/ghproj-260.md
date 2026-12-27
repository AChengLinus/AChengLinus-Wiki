---
title: "AG-UI：Agent 与前端界面的通信协议"
description: "Agent 与前端界面的通信协议 · ag-ui-protocol/ag-ui · ⭐ 24k"
pubDate: "2026-11-21"
heroImage: "/images/notes/ag-ui-protocol-ag-ui/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "设计"]
---

> 💡 Agent 与前端界面的通信协议

## 📦 项目信息

- 🔗 GitHub：[ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)
- ⭐ 24k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`ag-ui-protocol` `agent-frontend` `agent-ui` `agentic-workflow` `ai-agents`
- 🌐 官网：https://ag-ui.com

## 📝 仓库简介

AG-UI: the Agent-User Interaction Protocol. Bring Agents into Frontend Applications.

## 🎯 有什么用

AG-UI 是一个开放、轻量、基于事件的协议，用来统一 AI Agent 与前端应用之间的连接方式。它适合需要让 Agent 流式输出、调用工具并与用户交互的开发者；不论是 Web、移动端、终端还是 Slack，都可以接入。

## 🧩 能解决什么

- 解决 Agent 不符合传统请求/响应模型的问题：token 流式输出、响应中途调用工具、更新共享状态、暂停等待人工以及派生子 Agent，都能通过统一协议表达。
- 把各家框架各不相同的自定义接线，替换成一条双向事件流；Agent 发出类型化事件，任何客户端都可以渲染。
- 同一个 Agent 可以同时驱动 Web 应用、移动端、终端和 Slack 等客户端，无需为每个端重复适配。
- 可与 MCP（负责工具）、A2A（负责 Agent）配合使用；1.0 版有冻结的规范与 JSON Schema，并提供 TypeScript、Python、.NET SDK。

## 🚀 怎么部署

- 用脚手架快速创建项目：执行 `npx create-ag-ui-app@latest`，可以选择 CopilotKit on Next.js 前端或终端客户端，再按提示接入目标 Agent 框架；模板会调用 OpenAI，需要先执行 `export OPENAI_API_KEY="sk-..."`，再执行 `npm run dev`。
- 直接用协议实现：Agent 是任意能接收 `RunAgentInput` 并流式返回事件的 HTTP 端点；Python 端执行 `pip install ag-ui-protocol fastapi uvicorn`，编写服务后执行 `uvicorn server:app --port 8000`。
- 客户端：执行 `npm install @ag-ui/client tsx`，用 `HttpAgent` 指向服务端 URL，再执行 `npx tsx client.ts` 运行。
- 更多细节见 README 的 Quick Start、官方 Docs 和 Spec。
