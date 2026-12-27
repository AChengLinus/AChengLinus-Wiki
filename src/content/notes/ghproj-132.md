---
title: "QMD：Shopify 创始人做的本地搜索引擎"
description: "Shopify 创始人做的本地搜索引擎 · tobi/qmd · ⭐ 32k"
pubDate: "2026-04-18"
heroImage: "/images/notes/tobi-qmd/cover.webp"
badge: "知识库"
tags: ["知识库", "效率工具", "游戏3D", "编程工具"]
---

> 💡 Shopify 创始人做的本地搜索引擎

## 📦 项目信息

- 🔗 GitHub：[tobi/qmd](https://github.com/tobi/qmd)
- ⭐ 32k star ｜ ⚖️ MIT

## 📝 仓库简介

mini cli search engine for your docs, knowledge bases, meeting notes, whatever. Tracking current sota approaches while being all local

## 🎯 有什么用

QMD 是一个在本地运行的文档搜索引擎，能把 Markdown 笔记、会议记录、文档和知识库统一建索引，用关键词或自然语言搜索。适合开发者，以及需要用本地知识库配合 AI Agent 工作流的人。

## 🧩 能解决什么

- 把散落在 notes、meetings、docs 等目录的资料集中检索，不用手动翻文件夹
- 关键词、语义和混合检索三种模式，`qmd query` 还会做 LLM 重排序，提高结果质量
- 用树状的 context 给集合补充说明，让 LLM 更容易判断该选哪份文档
- 提供 `--json` / `--files` 输出和 MCP 服务器，便于接入 Claude Desktop、Claude Code 等 Agent 工具

## 🚀 怎么部署

- 用 npm 或 bun 全局安装：`npm install -g @tobilu/qmd`，或者 `npx @tobilu/qmd ...` 直接运行
- 添加集合并建索引：`qmd collection add ~/notes --name notes`，再运行 `qmd embed` 生成向量
- 在 Claude Desktop 或 Claude Code 里分别配置 MCP（`qmd mcp`），或安装插件 `claude plugin install qmd@qmd`
- 共享场景可用 HTTP 传输：`qmd mcp --http --daemon`，默认绑定 localhost:8181；更多细节见 README 的 Quick Start
