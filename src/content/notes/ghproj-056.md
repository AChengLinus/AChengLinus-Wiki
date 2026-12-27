---
title: "agents.md：AI编码的指导"
description: "AI编码的指导 · agentsmd/agents.md · ⭐ 26k"
pubDate: "2025-12-14"
heroImage: "/images/notes/agentsmd-agents.md/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "设计"]
---

> 💡 AI编码的指导

## 📦 项目信息

- 🔗 GitHub：[agentsmd/agents.md](https://github.com/agentsmd/agents.md)
- ⭐ 26k star ｜ ⚖️ MIT
- 🌐 官网：https://agents.md

## 📝 仓库简介

AGENTS.md — a simple, open format for guiding coding agents

## 🎯 有什么用

AGENTS.md 是一种简单、开放的格式，为 AI 编码智能体提供一份专门的上下文和指令文件。它相当于写给智能体的 README，适合任何希望 AI 更准确理解项目的开发团队。

## 🧩 能解决什么

- 为 AI 编码智能体提供固定、可预测的指令入口，避免四处翻找上下文
- 集中约定开发环境的操作提示，比如怎样跳转到某个包、如何新建包
- 明确测试、lint 与类型检查的执行方式，保证提交前全部通过
- 规范 PR 标题格式和提交前必跑的命令，减少协作摩擦

## 🚀 怎么部署

- 在项目根目录放一个 AGENTS.md 文件，按 README 里的最小示例填写环境、测试、PR 等段落
- 想预览官网或示例：先执行 `pnpm install` 装依赖
- 再执行 `pnpm run dev` 启动开发服务器，浏览器打开 http://localhost:3000
