---
title: "Modern Web Guidance：给编程 Agent 的前端指南"
description: "给编程 Agent 的前端指南 · GoogleChrome/modern-web-guidance-src · ⭐ 13k"
pubDate: "2026-11-21"
heroImage: "/images/notes/googlechrome-modern-web-guidance-src/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "设计"]
---

> 💡 给编程 Agent 的前端指南

## 📦 项目信息

- 🔗 GitHub：[GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src)
- ⭐ 13k star ｜ ⚖️ Apache-2.0
- 🌐 官网：https://goo.gle/modern-web-guidance

## 📝 仓库简介

Keep your coding agent up to date with the latest web best practices

## 🎯 有什么用

这是一套给编程 Agent 用的前端技能包，把现代 Web 平台的用法、最佳实践和浏览器兼容数据直接装进 Agent 的上下文里。适合用 AI 写前端、又希望代码少走老路的开发者。

## 🧩 能解决什么

- 让 Agent 别一上来就写老式 JavaScript，转而用原生、高性能的浏览器 API
- 提供针对性、专家整理的实现指南，补上模型"知道 API 但不会写"的短板
- 引导选择平台级 API，自带性能优化和无障碍能力，并给出轻量降级方案而非重型 polyfill
- 用 `legacy-scan` 扫描现有代码库，找出可以现代化的旧写法

## 🚀 怎么部署

- 需要 Node.js 22 或更高版本
- 运行 `npx modern-web-guidance@latest install`，按交互式向导安装
- 不安装也可以先用：`npx modern-web-guidance@latest search "animate a dialog modal backdrop"` 搜索指南，用 `retrieve` 按 ID 取内容，用 `legacy-scan .` 扫描代码库
- 其他安装方式见 README 的 Quick Start 和 Alternative Installation Methods 部分
