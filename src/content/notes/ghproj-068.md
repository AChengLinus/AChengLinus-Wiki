---
title: "A2UI：agent生成UI"
description: "agent生成UI · a2ui-project/a2ui · ⭐ 21k"
pubDate: "2026-01-02"
heroImage: "/images/notes/a2ui-project-a2ui/cover.webp"
badge: "知识库"
tags: ["知识库", "设计", "AI"]
---

> 💡 agent生成UI

## 📦 项目信息

- 🔗 GitHub：[a2ui-project/a2ui](https://github.com/a2ui-project/a2ui)
- ⭐ 21k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`a2a` `a2ui` `agent` `angular` `flutter` `generative-ui` `jetpack-compose` `lit`
- 🌐 官网：https://a2ui.org/

## 📝 仓库简介

Open-source generative UI framework: agents stream layout data, and apps render it with native components in React, Angular, Lit, Flutter, SwiftUI and Jetpack Compose.

## 🎯 有什么用

A2UI 是一个开源的生成式 UI 框架，让 agent 用数据（而不是代码）实时生成原生界面，适合想让智能体在应用里直接“长”出交互界面的开发者。

## 🧩 能解决什么

- 让 agent 按用户当下需求动态拼出 UI 流程，而不是让人在多屏之间来回跳。
- 用严格 schema 表达 UI、禁用任意可执行代码，在 agent 跨信任边界或涉及敏感数据时守住安全边界。
- 同一套 agent 可以把 UI 流式分发给 Flutter、React、SwiftUI、Jetpack Compose 等多端，保持体验一致。
- 用宿主应用原生框架渲染而不是 WebView/HTML，保证性能与视觉还原度。

## 🚀 怎么部署

- README 只给了 Quickstart 链接，具体安装命令未在摘录中列出，建议从官网 quickstart 页面入手。
- 想在浏览器里先体验，可直接打开 A2UI Composer 在线试用。
- 接入时需要按端选组件：渲染端由 Core 库（如 npm 的 `@a2ui/web_core`、Dart 的 `a2ui_core`）+ 框架适配器（如 `@a2ui/react`、`a2ui_flutter`）+ 组件目录组成，agent 端用对应语言的 Agent SDK。
- 协议与支持列表见官方文档的 Protocol specification 与 Supported renderers / Supported agents 页面。
