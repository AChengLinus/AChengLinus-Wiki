---
title: "Page Agent：阿里出品的网页智能体"
description: "阿里出品的网页智能体 · alibaba/page-agent · ⭐ 30k"
pubDate: "2026-03-28"
heroImage: "/images/notes/alibaba-page-agent/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "网络", "设计"]
---

> 💡 阿里出品的网页智能体

## 📦 项目信息

- 🔗 GitHub：[alibaba/page-agent](https://github.com/alibaba/page-agent)
- ⭐ 30k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agent` `ai` `ai-agents` `browser-automation` `javascript` `mcp` `typescript` `web`
- 🌐 官网：https://alibaba.github.io/page-agent/

## 📝 仓库简介

JavaScript in-page GUI agent. Control web interfaces with natural language.

## 🎯 有什么用

Page Agent 是阿里开源的网页内 AI 智能体，一行 JS 就能给任意网页装上自己的智能体，不用浏览器扩展也不需要 headless。适合想给产品加 AI Copilot 的开发者，以及做表单填充、无障碍访问、多页自动化的人。

## 🧩 能解决什么

- SaaS 产品里快速塞一个 AI Copilot，不用重写后端
- 把 ERP、CRM、后台系统里几十步的表单操作变成一句话
- 用自然语言操作网页，给语音命令、屏幕阅读器等无障碍场景用
- 配合 Chrome 扩展做跨标签页的多页任务，也能通过 MCP Server（Beta）让外部客户端控制浏览器

## 🚀 怎么部署

- 最快试用：在页面里引入一行 script，`https://cdn.jsdelivr.net/npm/page-agent@1.12.4/dist/iife/page-agent.demo.js`（国内可用 npmmirror 镜像），默认会建一个走官方测试 LLM 的 demo 实例，仅供技术评估
- NPM 安装：`npm install page-agent`，然后 `import { PageAgent } from 'page-agent'` 并 `new PageAgent({ model, baseURL, apiKey, language })`，最后 `await agent.execute('...')`
- 模型可自带，支持主流大模型和本地部署模型；不想自动初始化 demo 时在 script 链接后加 `?autoInit=false`
- 更多多页扩展、MCP Server 等用法见 README 的 Quick Start 和官方文档
