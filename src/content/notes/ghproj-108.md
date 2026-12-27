---
title: "deer-flow：多智能体框架"
description: "多智能体框架 · bytedance/deer-flow · ⭐ 87k"
pubDate: "2026-03-07"
heroImage: "/images/notes/bytedance-deer-flow/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 多智能体框架

## 📦 项目信息

- 🔗 GitHub：[bytedance/deer-flow](https://github.com/bytedance/deer-flow)
- ⭐ 87k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agent` `agentic` `agentic-framework` `agentic-workflow` `ai` `ai-agents` `deep-research` `harness`
- 🌐 官网：https://deerflow.tech

## 📝 仓库简介

An open-source long-horizon SuperAgent harness that researches, codes, and creates. With the help of sandboxes, memories, tools, skill, subagents and message gateway, it handles different levels of tasks that could take minutes to hours.

## 🎯 有什么用

DeerFlow 是字节跳动开源的多智能体运行框架（super agent harness），基于 LangGraph 和 LangChain，通过编排子智能体、记忆和沙箱来完成复杂任务；适合想搭建多步任务型智能体的开发者。2.0 是从零重写的版本，与 v1 没有代码共享，原 Deep Research 框架留在 1.x 分支维护。

## 🧩 能解决什么

- 进行深度研究，并处理单智能体难以完成的多步骤任务
- 把数据和内容流程自动化：数据流水线、生成幻灯片、制作仪表盘、内容工作流
- 为智能体提供开箱即用的文件系统、记忆、技能和沙箱，并支持规划和派生子智能体
- 既可以直接使用，也可以按需扩展或改造

## 🚀 怎么部署

- 克隆仓库后运行 `make setup`，交互式向导会生成 config.yaml 和 .env，大约需要 2 分钟
- Docker 方式（推荐）：先运行 `make docker-init`（拉取沙箱镜像），再运行 `make docker-start`
- 本地开发：运行 `make check` 检查 Node.js 22+、pnpm、uv、nginx，然后运行 `make install` 和 `make dev`
- 启动后访问 http://localhost:2026；配置好模型凭据后，运行 `make doctor` 确认密钥不是占位值
