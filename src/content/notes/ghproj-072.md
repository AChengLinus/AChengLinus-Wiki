---
title: "opencode：开源的 AI 编程代理"
description: "开源的 AI 编程代理 · anomalyco/opencode · ⭐ 237k"
pubDate: "2026-01-17"
heroImage: "/images/notes/anomalyco-opencode/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "网络"]
---

> 💡 开源的 AI 编程代理

## 📦 项目信息

- 🔗 GitHub：[anomalyco/opencode](https://github.com/anomalyco/opencode)
- ⭐ 237k star ｜ ⚖️ MIT
- 🌐 官网：https://opencode.ai

## 📝 仓库简介

The open source coding agent.

## 🎯 有什么用

OpenCode 是开源的 AI 编程代理，可在终端以命令行方式使用，也可通过桌面应用使用，适合想借助 AI 完成代码开发、分析和探索的开发者。

## 🧩 能解决什么

- 日常开发任务：默认使用 build 代理，可对文件进行编辑，读写的权限较完整
- 分析陌生代码库、规划改动：切换到 plan 代理，它默认禁止修改文件，并在执行 bash 命令前先请求许可
- 复杂搜索、多步骤任务：内置 general 子代理，可在消息中用 `@general` 调用
- 想要图形界面：提供 macOS、Windows、Linux 的桌面应用（Beta）

## 🚀 怎么部署

- 终端安装脚本：`curl -fsSL https://opencode.ai/v2/install | bash`，默认装到 `$HOME/.opencode/bin`
- 包管理器安装：`npm i -g @opencode/cli@latest`（或 bun/pnpm/yarn）；macOS/Linux 可用 `brew install anomalyco/tap/opencode-v2`；Arch 用 `sudo pacman -S opencode`；也支持 `mise use -g opencode`、`nix run github:anomalyco/opencode`
- 桌面版（Beta）：从 opencode.ai/download 下载对应安装包，macOS 也可用 `brew install --cask opencode-desktop`
- 注意：安装前需先移除 0.1.x 之前的旧版本
