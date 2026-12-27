---
title: "CodeGraph：给编程Agent装上知识引擎"
description: "给编程Agent装上知识引擎 · colbymchenry/codegraph · ⭐ 81k"
pubDate: "2026-05-23"
heroImage: "/images/notes/colbymchenry-codegraph/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "游戏3D"]
---

> 💡 给编程Agent装上知识引擎

## 📦 项目信息

- 🔗 GitHub：[colbymchenry/codegraph](https://github.com/colbymchenry/codegraph)
- ⭐ 81k star ｜ ⚖️ MIT
- 🌐 官网：https://colbymchenry.github.io/codegraph/

## 📝 仓库简介

Pre-indexed code knowledge graph, auto syncs on code changes, for Claude Code, Codex, Gemini, Cursor, OpenCode, AntiGravity, Kiro, CoPilot, and Hermes Agent — fewer tokens, fewer tool calls, 100% local

## 🎯 有什么用

CodeGraph 是给编程 Agent 用的语义代码图谱工具，把代码库索引成图结构，为 Agent 提供精准上下文。适合用 Claude Code、Cursor、Codex、Copilot 等 AI 编程工具的开发者和团队。

## 🧩 能解决什么

- 让 AI 编程 Agent 不再靠盲猜，能为整个代码库建立语义索引，精准查找跨文件引用和调用关系
- 支持多种语言和框架路由识别，还兼容 iOS、React Native、Expo 混合工程
- 100% 本地运行，代码不用上传云端；内核用 Rust 编写，仓库称其为“最快的完整代码图谱”
- 一次安装即可接入 Claude Code、Cursor、Codex、Gemini、GitHub Copilot、Windsurf 等十多种 Agent

## 🚀 怎么部署

- macOS 和 Linux 用 `curl -fsSL https://raw.githubusercontent.com/colbymchenry/codegraph/main/install.sh | sh` 安装，Windows 用 PowerShell 执行 `irm https://raw.githubusercontent.com/colbymchenry/codegraph/main/install.ps1 | iex`，无需预装 Node.js
- 已经安装 Node.js 时，可改用 `npm i -g @colbymchenry/codegraph` 安装
- 安装后打开新终端运行接入命令绑定 Agent，具体命令和步骤见 README 的 Get Started 和 Quick Start 章节
- 后续升级运行 `codegraph upgrade`；升级后如需重建索引，运行 `codegraph index`
