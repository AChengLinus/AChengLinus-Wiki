---
title: "Eigent：开源cowork"
description: "开源cowork · eigent-ai/eigent · ⭐ 16k"
pubDate: "2026-01-24"
heroImage: "/images/notes/eigent-ai-eigent/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 开源cowork

## 📦 项目信息

- 🔗 GitHub：[eigent-ai/eigent](https://github.com/eigent-ai/eigent)
- ⭐ 16k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agent-framework` `agent-skills` `agentic-ai` `agentic-workflow` `claude-cowork` `claude-cowork-alternative` `claude-cowork-free` `desktop-agent`
- 🌐 官网：https://www.eigent.ai

## 📝 仓库简介

Eigent: The Open Source and Free Alternative to Claude Cowork

## 🎯 有什么用

Eigent 是一个开源的 AI 工作区，既能用单个 agent 处理任务，也能切换到多 agent  Workforce 分工协作。适合想在本地掌控数据、又需要调研、编辑文件、调试代码等 AI 辅助的开发者和小团队。

## 🧩 能解决什么

- 用单 agent 完成研究某个主题、编辑文件、调试代码等聚焦任务
- 用多 agent 分工：一个 agent 收集资料，另一个分析数据，最后汇总成报告
- 自选模型：云端模型、自带 API Key（BYOK）或本地模型（vLLM、Ollama、LM Studio 等）
- 通过 MCP 集成、技能集成，以及内置浏览器和终端工具扩展能力；企业版还提供 SSO、访问控制、监控与评估

## 🚀 怎么部署

- 推荐本地部署：数据完全自托管、不依赖云账号，具体步骤见仓库 `server/README_EN.md`
- 快速预览（连接云端后端，需注册账号）：`git clone https://github.com/eigent-ai/eigent.git`，然后 `cd eigent`、`npm install`、`npm run dev`（需要 Node.js 18-22）
- 更新代码后同步依赖：项目根目录执行 `npm install`，`backend` 目录执行 `uv sync`
- 终端用法：装好桌面端后执行 `~/.eigent/bin/eigent install-path`，再用 `eigent run "List TODOs" --space .` 运行任务
