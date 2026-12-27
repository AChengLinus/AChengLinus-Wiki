---
title: "next-ai-draw-io：AI画架构图"
description: "AI画架构图 · DayuanJiang/next-ai-draw-io · ⭐ 38k"
pubDate: "2025-12-14"
heroImage: "/images/notes/dayuanjiang-next-ai-draw-io/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "系统工具"]
---

> 💡 AI画架构图

## 📦 项目信息

- 🔗 GitHub：[DayuanJiang/next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io)
- ⭐ 38k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`ai` `architecture-diagram` `claude-code` `deepseek-harness` `diagram-generator` `diagrams` `draw-io` `drawio`
- 🌐 官网：https://next-ai-drawio.jiang.jp/

## 📝 仓库简介

Draw and edit draw.io diagrams by chatting with an AI. Web app, desktop app, and an MCP server for Claude Code, Cursor, Codex and VS Code.

## 🎯 有什么用

Next AI Draw.io 是一个通过聊天来绘制和编辑 draw.io 图表的工具：用一句话描述架构，AI 就会在真实的 draw.io 画布上把图画出来并持续修改。支持 AWS、Azure、GCP、Kubernetes 等图标库，兼容 24 家模型提供商（含 Ollama 本地模型）。

## 🧩 能解决什么

- 用自然语言描述架构即可自动生成 draw.io 图表，省去手动拖拽连线
- 支持对话式修改：可选中图形让 AI 修改，AI 会读取画布上你的手动改动；AI 的修改会被高亮标出，按 Ctrl+Z 即可撤销
- 通过 MCP 让 Claude Desktop、Cursor、VS Code、Claude Code 等 AI 客户端直接用 draw.io 画图
- 支持多页管理、导出 `.drawio`/`.png`/`.svg`/`.drawio.svg`，桌面端可离线预览

## 🚀 怎么部署

- 本地运行：依次执行 `git clone https://github.com/DayuanJiang/next-ai-draw-io`、`cd next-ai-draw-io`、`npm install`、`cp env.example .env.local`（填入 provider 和 API key）、`npm run dev`，然后打开 http://localhost:6002
- 一键部署：在 Tencent EdgeOne Pages 上使用仓库的 Deploy 按钮部署
- 桌面端：从 Releases 页面下载 Windows / macOS / Linux 安装包
- MCP 接入：在客户端配置中设置 `npx @next-ai-drawio/mcp-server@latest`，或在 Claude Code 中执行 `claude mcp add --scope user drawio -- npx @next-ai-drawio/mcp-server@latest`
