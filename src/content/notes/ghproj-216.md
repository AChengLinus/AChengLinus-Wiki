---
title: "archify：生成可信的架构图的 Skill"
description: "生成可信的架构图的 Skill · tt-a1i/archify · ⭐ 114k"
pubDate: "2026-09-06"
heroImage: "/images/notes/tt-a1i-archify/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "数据"]
---

> 💡 生成可信的架构图的 Skill

## 📦 项目信息

- 🔗 GitHub：[tt-a1i/archify](https://github.com/tt-a1i/archify)
- ⭐ 114k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agent-skills` `ai-agents` `architecture-diagram` `claude-code` `claude-skills` `code-analysis` `codex` `coding-agents`
- 🌐 官网：https://archify.si

## 📝 仓库简介

Turn any idea, plan, or codebase into an interactive diagram or one-page answer: 10 diagram types, Architecture Diagnosis, Story video and PR walkthroughs. An Agent Skill for Claude Code, Codex, Cursor and more.

## 🎯 有什么用

Archify 是一个给 AI 编程助手用的 Skill，能把一句话想法、文档或代码库变成经过校验的独立 HTML 架构图，并支持离线用 `Shift+E` 直接编辑。适合用 Claude Code、Codex、Cursor 等工具的开发者、架构师和需要画图讲清系统的人。

## 🧩 能解决什么

- 把代码库或架构调整成图：支持 10 种图表类型，内置 8 套预设（含 4 套手绘风格），可直接画仓库架构、流程、时序、时间线等。
- 生成后还能改：输出可交互、可编辑的独立 HTML，离线按 `Shift+E` 就能移动元素，并用 `localStorage` 保存草稿、导出 `.patch.json`。
- 已有 Mermaid 图想美化：浏览器里的 Mermaid Editor 可粘贴 `flowchart`、`sequenceDiagram`、`stateDiagram-v2`，转成干净的 SVG 和 `.excalidraw`。
- 让架构图跟上代码：提供 archify-action 做 CI 架构漂移检查，还支持导出 `.excalidraw`，以及仅通过 CLI 导出的 `.pptx`。

## 🚀 怎么部署

- 作为 Skill 安装到 Claude Code、Codex、Cursor、OpenCode 或 GitHub Copilot；具体安装方式见 README 的 Installation options 章节和 skills.sh 上的安装入口。
- 安装后，直接把想法、文档或仓库描述交给助手，由 Archify 生成独立的 HTML 图表。
- 想先试用可以不安装：在浏览器打开 `archify.si/mermaid-editor`，粘贴 Mermaid 代码即可转换。
- 导出 `.pptx` 目前只能走 CLI；命令和参数请以 README 的导出说明为准。
