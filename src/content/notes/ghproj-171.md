---
title: "OpenCut：开源剪辑工具"
description: "开源剪辑工具 · OpenCut-app/OpenCut · ⭐ 101k"
pubDate: "2026-06-27"
heroImage: "/images/notes/opencut-app-opencut/cover.webp"
badge: "知识库"
tags: ["知识库", "编程工具", "音视频"]
---

> 💡 开源剪辑工具

## 📦 项目信息

- 🔗 GitHub：[OpenCut-app/OpenCut](https://github.com/OpenCut-app/OpenCut)
- ⭐ 101k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`editor` `oss` `videoeditor`
- 🌐 官网：https://opencut.app

## 📝 仓库简介

The open-source CapCut alternative.

## 🎯 有什么用

OpenCut 是一个免费、开源的视频剪辑工具，目标是让网页、桌面和移动端使用同一套代码实现视频编辑，适合想找开源剪辑方案的创作者和开发者。需要注意的是，当前仓库正在重写中，现在能直接使用的是经典版 opencut-classic。

## 🧩 能解决什么

- 跨平台视频剪辑：用同一套代码同时覆盖 Web、桌面和移动端（重写版基于 Rust 内核）
- 插件生态：插件优先的架构，计划提供 Editor API 和一等公民的第三方插件
- 面向 AI 与自动化：规划中包括 MCP server（供 AI agent 调用）和无界面模式（headless），用于自动化与批量渲染
- 编辑器内直接编写脚本：规划中的脚本标签页，可在剪辑界面里扩展能力

## 🚀 怎么部署

- 目前可直接使用经典版 opencut-app/opencut-classic，官网 opencut.app 运行的也是它；重写版在 new.opencut.app
- 先安装 proto：Linux/macOS/WSL 用 `bash <(curl -fsSL https://moonrepo.dev/install/proto.sh)`，Windows 用 `irm https://moonrepo.dev/install/proto.ps1 | iex`
- 在仓库根目录执行 `proto use` 安装 .prototools 里固定的工具
- 启动开发环境：`moon run web:dev`（localhost:5173）、`moon run api:dev`（localhost:8787）、`moon run desktop:dev`（详见 apps/desktop/README.md）
