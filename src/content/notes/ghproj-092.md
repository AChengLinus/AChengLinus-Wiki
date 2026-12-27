---
title: "Vision-Agents：视觉agent框架"
description: "视觉agent框架 · codebanesr/Vision-Agents · ⭐ 8"
pubDate: "2026-02-08"
heroImage: "/images/notes/codebanesr-vision-agents/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "网络"]
---

> 💡 视觉agent框架

## 📦 项目信息

- 🔗 GitHub：[codebanesr/Vision-Agents](https://github.com/codebanesr/Vision-Agents)
- ⭐ 8 star

## 📝 仓库简介

Techniques for computer and browser automation.

## 🎯 有什么用

一个基于 NestJS 的视觉/电脑操作 agent 框架，整合虚拟显示、浏览器自动化与 Claude AI 决策能力，用于实现 AI 驱动的电脑控制与网页交互。

## 🧩 能解决什么

- 通过 Xvfb 虚拟显示、Mutter 窗口管理、Tint2 面板以及 X11VNC/noVNC，实现无头环境下的虚拟显示与远程浏览器访问
- 基于 Playwright 的 Chromium 自动化，并结合 Claude AI 做智能决策
- 提供反检测机制、视频录制和交互式人工输入收集能力
- 支持跨平台兼容与实时交互处理

## 🚀 怎么部署

- 项目基于 NestJS（Node.js）构建，需先准备 Node.js 运行环境，并按 NestJS 服务端应用方式运行（README 片段未给出具体启动命令）
- Computer Use 模块需部署 Xvfb、Mutter、Tint2、X11VNC 与 noVNC，以提供虚拟显示与远程访问
- Browser 模块需准备 Playwright 及其 Chromium 浏览器环境
- 各模块的详细部署与使用说明见 `computer_use/DOCUMENTATION.md` 和 `src/browser/DOCUMENTATION.md`
