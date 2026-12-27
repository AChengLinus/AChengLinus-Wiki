---
title: "OpenUI：AI 的生成式 UI框架"
description: "AI 的生成式 UI框架 · thesysdev/openui · ⭐ 27k"
pubDate: "2026-12-12"
heroImage: "/images/notes/thesysdev-openui/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "设计"]
---

> 💡 AI 的生成式 UI框架

## 📦 项目信息

- 🔗 GitHub：[thesysdev/openui](https://github.com/thesysdev/openui)
- ⭐ 27k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`ag-ui` `agent` `agents` `ai` `generative-ui` `javascript` `langchain` `llm`
- 🌐 官网：https://www.openui.com

## 📝 仓库简介

The Open Standard for Generative UI.

## 🎯 有什么用

OpenUI 是一个面向 AI 的生成式 UI 框架与开放标准，让模型生成的 UI 结构化、可流式输出，并可渲染为 Web、移动端及聊天平台中的交互界面。

## 🧩 能解决什么

- 将模型输出转为结构化、可流式渲染的 UI，而不是纯文本或 Markdown
- 基于允许的组件集生成提示词，用于构建助手、Copilot 和交互式产品流程
- 支持 React、Vue、Svelte、Angular 以及 SwiftUI、Jetpack Compose 等多端运行时
- 将输出编译为 Slack、Microsoft Teams、Discord、Telegram、WhatsApp 的原生交互卡片或消息

## 🚀 怎么部署

- 使用 CLI 快速创建端到端应用：`npx @openuidev/cli@latest create --name genui-chat-app`
- React 应用安装渲染与预置组件：`npm install @openuidev/react-lang @openuidev/react-ui`；后端或 Edge 提示词生成安装 `@openuidev/lang-core`
- LangChain/LangGraph 集成：`npm install @openuidev/langchain @langchain/langgraph`；聊天平台机器人安装 `npm install @openuidev/channels`
- Python 服务安装：`pip install openui-server`；SwiftUI 和 Jetpack Compose 分别通过 Swift Package Manager 与 Gradle 接入
