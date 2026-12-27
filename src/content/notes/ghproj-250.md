---
title: "agent-desktop：让 AI 操作桌面软件的工具"
description: "让 AI 操作桌面软件的工具 · vercel-labs/agent-desktop · ⭐ 30k"
pubDate: "2026-11-07"
heroImage: "/images/notes/vercel-labs-agent-desktop/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "数据"]
---

> 💡 让 AI 操作桌面软件的工具

## 📦 项目信息

- 🔗 GitHub：[vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop)
- ⭐ 30k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`accessibility` `accessibility-api` `ai-agents` `automation` `cli` `computer-use` `computer-use-agent` `computer-use-agents`
- 🌐 官网：https://agent-browser.dev/desktop

## 📝 仓库简介

Computer use CLI for AI agents.

## 🎯 有什么用

agent-desktop 是一个让 AI Agent 操作桌面软件的 CLI 和 C 库。它读取 macOS、Windows 和 Linux 的系统无障碍树，让 Agent 通过元素引用（ref）点击或输入，无需截图，也无需像素匹配。它适合想给自己的 Agent 加上电脑操作能力的开发者。

## 🧩 能解决什么

- 让 Agent 不靠截图和像素匹配来操作桌面应用，而是读取无障碍树，按 ref 执行点击或输入
- 提供“快照 → 操作 → 再快照验证”的循环；当 UI 变化时，返回 STALE_REF 或 AMBIGUOUS_TARGET，提示重新获取快照
- 能处理多个窗口时的歧义：列出候选 window-id，并可用 `--window-id` 指定；也支持用 skeleton 模式对 Slack 这类密集应用进行分区钻取
- 默认在没有图形界面（headless）的环境中工作：通过无障碍 API 操作，不移动指针、不抢焦点；加 `--headed` 时才使用物理输入，并提供能力指南供 AI Agent 读取

## 🚀 怎么部署

- 全局安装：`npm install -g agent-desktop`，然后用 `agent-desktop status` 查看平台、权限和支持的界面，用 `agent-desktop permissions --guide` 引导 macOS 授予辅助功能权限
- 也可以用 Bun、Yarn、pnpm 安装同一个包；它自带 x64 和 ARM64 的原生二进制文件及平台辅助程序
- macOS 和 Linux 上可用 `brew install agent-desktop`；如果不想用 JS 启动器，可以从 GitHub Releases 下载对应的原生压缩包直接运行
- 快速验证：`agent-desktop snapshot --app Finder -i`，再执行 `agent-desktop click @s8f3k2p9:e8`；更多安装细节见 README 中的 Installation 和 Quick Start
