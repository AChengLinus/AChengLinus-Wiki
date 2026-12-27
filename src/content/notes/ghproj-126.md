---
title: "MemPalace：AI记忆系统"
description: "AI记忆系统 · milla-jovovich/mempalace · ⭐ 61k"
pubDate: "2026-04-12"
badge: "知识库"
tags: ["知识库", "AI", "系统工具"]
---

> 💡 AI记忆系统

## 📦 项目信息

- 🔗 GitHub：[milla-jovovich/mempalace](https://github.com/milla-jovovich/mempalace)
- ⭐ 61k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`ai` `chromadb` `llm` `mcp` `memory` `python`
- 🌐 官网：http://mempalaceofficial.com/

## 📝 仓库简介

The best-benchmarked open-source AI memory system. And it's free.

## 🎯 有什么用

MemPalace 是一个本地优先的 AI 记忆系统：它把对话历史原样存成文本，再用语义搜索检索，不摘要、不改写。适合想让 Claude Code 这类编程助手跨会话记住上下文的个人或团队。

## 🧩 能解决什么

- 解决对话历史看完就忘的问题：把历史原封不动存下来，需要时按语义检索召回。
- 用翅膀/房间/抽屉的分层结构组织人物、项目和主题，使搜索可以限定范围，而不是在扁平的语料库里盲目搜索。
- 数据默认不出本机，除非你主动开启，适合对隐私敏感的本地使用。
- 检索后端可替换，默认 ChromaDB，接口在 backends/base.py，方便按需换成别的实现。

## 🚀 怎么部署

- 更省事的方式是用 Agent 引导安装：先运行 `npx skills add MemPalace/mempalace` 装好技能，再让编程助手按引导完成安装、MCP 配置和初始化。
- 直接安装 CLI（推荐用 uv 隔离环境）：运行 `uv tool install mempalace` 安装，再用 `mempalace init ~/projects/myapp` 初始化；也可以用 `pipx install mempalace`。
- 如果用 Docker，先运行 `docker pull ghcr.io/mempalace/mempalace:latest`，所有数据都挂在 `/data` 卷上，可以跑 MCP server 或命令行。
- 注意：原生 Termux 安装暂不支持（依赖没有 Android wheel），README 建议改用 Debian PRoot 容器；首次需要嵌入时会下载模型（约 80MB 起），需要联网。
