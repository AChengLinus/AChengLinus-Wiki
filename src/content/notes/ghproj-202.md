---
title: "diagram-design：给 AI Agent 使用的出版级图表设计 Skill"
description: "给 AI Agent 使用的出版级图表设计 Skill · cathrynlavery/diagram-design · ⭐ 84k"
pubDate: "2026-08-15"
heroImage: "/images/notes/cathrynlavery-diagram-design/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "设计"]
---

> 💡 给 AI Agent 使用的出版级图表设计 Skill

## 📦 项目信息

- 🔗 GitHub：[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)
- ⭐ 84k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agent-skills` `claude-code` `codex` `data-visualization` `diagrams` `drawio` `mermaid` `svg`
- 🌐 官网：https://diagramdesign.dev

## 📝 仓库简介

Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 54 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop.

## 🎯 有什么用

一个面向 AI Agent 的图表设计 Skill，让 Agent 用自然语言直接画出出版级图表，输出单个自包含的 HTML + SVG 文件，并匹配你品牌的配色和字体。适合要出汇报、文档、产品架构图的设计师和开发者。

## 🧩 能解决什么

- 用一句自然语言描述需求，Agent 就能自动选图表类型并生成架构图、流程图、象限图、时序图等 54 种图表
- 生成结果是单个自包含的 .html 文件，双击就能打开，不依赖 Mermaid 那类简陋的渲染
- 支持从 draw.io、Mermaid、Excalidraw、PlantUML 导入，也能导出为 PNG 或 SVG
- 可通过 onboarding 抓取你的网站配色与字体，让之后的每张图都跟品牌一致

## 🚀 怎么部署

- 通用安装（Cursor、Claude Code、Codex、Copilot、Gemini CLI 等 Agent Skills 宿主）：`npx skills add cathrynlavery/diagram-design`
- Claude Code 走插件市场：`/plugin marketplace add cathrynlavery/diagram-design`，再 `/plugin install diagram-design@diagram-design`
- Claude 桌面端可在 Plugins 里添加仓库市场，或直接上传 releases 中的 diagram-design.zip，全程无需终端
- 其余宿主的安装细节，以及 Claude 桌面端自建 ZIP 的脚本，见 README 的 Install 和 Quickstart 部分
