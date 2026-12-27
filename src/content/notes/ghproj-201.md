---
title: "deepseek-harness：DeepSeek 开源的 Agent Harness"
description: "DeepSeek 开源的 Agent Harness · deepseek-ai/deepseek-harness · ⭐ 301k"
pubDate: "2026-08-15"
heroImage: "/images/notes/deepseek-ai-deepseek-harness/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 DeepSeek 开源的 Agent Harness

## 📦 项目信息

- 🔗 GitHub：[deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)
- ⭐ 301k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`ai-agents` `cordis` `dsh` `dsh-plugin`
- 🌐 官网：https://deepseek.com/harness

## 📝 仓库简介

DeepSeek Harness: Everything is a Plugin.

## 🎯 有什么用

DeepSeek 开源的 Agent Harness（命令行名 `dsh`），基于“一切皆插件”的架构，在 Cordis 之上实现，自带 Web UI。适合想在本机运行 Agent、并且需要进行二次开发和扩展的开发者。

## 🧩 能解决什么

- 在本地启动 Agent 的 Web 界面：执行一条命令即可启动服务，默认在 `http://127.0.0.1:3080` 用浏览器打开。
- 通过插件扩展功能：官方鼓励给插件仓库打上 `dsh-plugin` 标签，以便他人发现。
- 远程或静默运行：SSH 启动时只打印主机 URL；加上 `--no-open` 后，不会自动打开浏览器。
- 参与源码开发：`pnpm run dev:web` 会在改动源码后自动重建客户端 bundle。

## 🚀 怎么部署

- 用 npm 直接运行：安装 Node.js 后执行 `npx @deepseek-ai/dsh web`。
- 从源码运行：`git clone https://github.com/deepseek-ai/deepseek-harness.git`，然后依次执行 `pnpm install`、`pnpm run build`、`pnpm dsh web`。
- 开发调试：`pnpm run dev:web` 可构建、启动并热重建；`make help` 列出 Web 和桌面端对应的 Make 目标。
- 注意：项目处于 developer preview，会引入不兼容的破坏性变更；运行前先看 README 中的 SAFETY.md 和文档站点。
