---
title: "Pascal Editor：浏览器里的 3D 建筑编辑器"
description: "浏览器里的 3D 建筑编辑器 · pascalorg/editor · ⭐ 27k"
pubDate: "2026-04-04"
heroImage: "/images/notes/pascalorg-editor/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "数据", "游戏3D"]
---

> 💡 浏览器里的 3D 建筑编辑器

## 📦 项目信息

- 🔗 GitHub：[pascalorg/editor](https://github.com/pascalorg/editor)
- ⭐ 27k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`3d` `3d-scanning` `aec` `agent-skills` `ai-agents` `bim` `building-design` `cad`
- 🌐 官网：https://editor.pascal.app

## 📝 仓库简介

Open-source 3D architecture software for AECO, scan-to-BIM. Agent-friendly, browser-first, MCP, CLI.

## 🎯 有什么用

Pascal Editor 是一个开源、MIT 许可、local-first 的浏览器 3D 建筑编辑器，面向建筑、工程、施工与运维（AECO）场景，用 React Three Fiber 和 WebGPU 构建，可创建和编辑建筑物模型，也能接入 AI Agent 协同操作同一场景。

## 🧩 能解决什么

- 在浏览器里建模场地、楼层、墙体、楼板、屋顶、门窗洞口、房间和家具等建筑元素
- 导入 3D 扫描作为参考图层，在扫描数据上叠加可编辑构件，支持 scan-to-BIM 工作流
- 让 Claude Code、Cursor、Codex 等 MCP 客户端读取、编辑、校验和保存场景，做自动化建模与校验
- 既可本地运行，也可把 viewer 或完整编辑器嵌入自己的 React 应用

## 🚀 怎么部署

- 本地运行编辑器：`npx @pascal-app/cli editor`
- 自托管：用单个容器配合 SQLite 存储（详见 README 的 Self-host it）
- 作为包嵌入：使用 npm 上的 `@pascal-app/core`、`@pascal-app/viewer`、`@pascal-app/cli` 在 React 项目中集成
- 接入 AI Agent：安装 CLI（`npm install --global @pascal-app/cli`）后，用 `pascal mcp setup claude` 或 `pascal mcp setup codex` 注册本地 MCP 服务，或使用托管端点 `https://editor.pascal.app/api/mcp`（需账号授权）；同本地 CLI 服务一次只保留一个活跃客户端
