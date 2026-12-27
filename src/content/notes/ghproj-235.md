---
title: "Shaders：给网页添加 WebGPU 特效的开源组件库"
description: "给网页添加 WebGPU 特效的开源组件库 · shader-effects-inc/shaders · ⭐ 6.3k"
pubDate: "2026-10-11"
heroImage: "/images/notes/shader-effects-inc-shaders/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "设计"]
---

> 💡 给网页添加 WebGPU 特效的开源组件库

## 📦 项目信息

- 🔗 GitHub：[shader-effects-inc/shaders](https://github.com/shader-effects-inc/shaders)
- ⭐ 6.3k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`cli` `javascript` `mcp` `react` `shaders` `solid` `svelte` `vue`
- 🌐 官网：https://shaders.com

## 📝 仓库简介

The canvas where agents ship magic.

## 🎯 有什么用

一个面向网页的 WebGPU 特效组件库：用 AI agent 设计交互特效，再以普通组件代码的形式落地到项目里。适合前端开发者、设计工程师，想给英雄区、卡片、背景等加渐变、噪点、玻璃、金属、光效、模糊、光标跟随等效果的人。

## 🧩 能解决什么

- 提供 200+ 现成 WebGPU 组件（渐变、噪点、玻璃、金属、光效、扭曲、过渡、模糊、光标特效），可嵌套、混合、遮罩
- 用 MCP 让 Claude Code、Cursor、Codex 等 agent 在无限画布上按描述生成特效，也能手动调颜色、速度等参数
- 自动把设计好的 shader 生成为对应框架的组件文件并写进页面，附带动效和 props
- 支持 React、Vue、Svelte、Solid 及 Next.js、Nuxt、Astro、Framer，也能用原生 JS；组件支持 SSR，浏览器不支持 WebGPU 时画布保持透明、页面不受影响

## 🚀 怎么部署

- 直接装包：`npm install shaders`，从 `shaders/react`、`shaders/vue`、`shaders/svelte`、`shaders/solid` 或 `shaders/js` 引入组件
- 用 CLI 接入项目：`npx shaders connect` 关联代码库，`npx shaders install` 写入组件文件，`npx shaders update` 同步编辑器里的改动（自动识别框架并记录到 lock 文件）
- 要配合设计 App 使用：先在 macOS/Windows/Linux 下载 Shaders 桌面端并登录，再运行 `npx shaders mcp` 给本机 agent 添加 MCP 服务
- 只要引擎和组件、不用 App 也可以；详细步骤见 README 的 Quickstart 和 CLI 文档
