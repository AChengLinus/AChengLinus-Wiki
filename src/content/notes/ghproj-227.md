---
title: "Univer：可扩展的开源 Office SDK"
description: "可扩展的开源 Office SDK · dream-num/univer · ⭐ 33k"
pubDate: "2026-09-26"
heroImage: "/images/notes/dream-num-univer/cover.webp"
badge: "知识库"
tags: ["知识库", "编程工具", "AI", "设计"]
---

> 💡 可扩展的开源 Office SDK

## 📦 项目信息

- 🔗 GitHub：[dream-num/univer](https://github.com/dream-num/univer)
- ⭐ 33k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`board` `collaboration` `doc` `docx` `excel` `offce365` `office` `pdf`
- 🌐 官网：https://univer.ai

## 📝 仓库简介

Build your own AI office with Univer Office SDK. Bring editing, calculation, collaboration, and file processing into your product for people and AI agents. Built on an extensible open-source core.

## 🎯 有什么用

Univer 是一个可扩展的开源 Office SDK，可用于构建自己的 AI 办公应用：先用开源的 Sheets 和 Docs 起步，再把它们接入你的应用或 Agent。

## 🧩 能解决什么

- 在浏览器应用中嵌入可编辑的电子表格或文档，并通过 Facade API 把业务数据连接到工作簿、工作表和区域。
- 无需编辑器，即可在 Node.js 中复用内容插件、模型、命令和计算能力，用于编辑、快照和自动化任务。
- 开发自定义功能或编辑器，复用引擎、UI 组件、插件边界和依赖管理。
- 通过插件与预设组合功能，并支持跨功能编辑，以及统一编排撤销和重做。

## 🚀 怎么部署

- 在浏览器应用中（使用 Vite 等打包工具）安装核心预设：`pnpm add @univerjs/presets @univerjs/preset-sheets-core`。
- 初始化 Univer 前先创建容器：`<div id="app" style="height: 100vh"></div>`。
- 引入 `UniverSheetsCorePreset`、英文语言包和 `createUniver` 等，并引入 `@univerjs/preset-sheets-core/lib/index.css`，然后完成初始化。
- 注意：所有协同使用的 `@univerjs/*` 包必须保持同一版本；商业包必须使用与之匹配的发布线。
