---
title: "OpenHuman：桌面AI超级助理"
description: "桌面AI超级助理 · tinyhumansai/openhuman · ⭐ 43k"
pubDate: "2026-05-23"
heroImage: "/images/notes/tinyhumansai-openhuman/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "系统工具"]
---

> 💡 桌面AI超级助理

## 📦 项目信息

- 🔗 GitHub：[tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman)
- ⭐ 43k star ｜ ⚖️ GPL-3.0
- 🏷️ 仓库标签：`agent-orchestration` `ai-agents` `ai-assistant` `desktop` `llm` `local-first` `mcp` `personal-ai`
- 🌐 官网：https://tinyhumans.ai/openhuman

## 📝 仓库简介

The fastest, cheapest, most efficient open-source agent harness. Run more than 500 agents on a $10 VPS.

## 🎯 有什么用

OpenHuman 是一个开源桌面 AI 超级助理，定位为“最快的智能体运行框架”，主打低资源占用：一台 10 美元服务器可运行 500 多个智能体。它面向两类人：普通用户用桌面应用，开发者用 Rust 库集成。

## 🧩 能解决什么

- 智能体运行成本高、资源占用大：官方测试称，其 token 用量约为常见工具的 1/2.6，内存和 CPU 占用约为 1/8；并可在低配 VPS 上运行大量智能体
- 编码任务速度慢：官方基准测试称，编码任务约 20 秒完成，冷启动约 0.1 秒
- 为开发者提供可嵌入的 Rust 库，便于快速接入自己的项目
- 适合希望用现成桌面客户端直接使用 AI 助手的用户

## 🚀 怎么部署

- 推荐方式：从官网 tinyhumans.ai/openhuman 或 GitHub 最新 release 下载桌面安装包（macOS `.dmg`、Windows `.msi`/`.exe`、Linux `.deb`/`.AppImage`）
- macOS/Linux 命令行安装（会校验 checksum）：`curl -fsSL https://raw.githubusercontent.com/tinyhumansai/openhuman/main/scripts/install.sh | bash`，可加 `--dry-run` 预览
- Windows PowerShell 安装：`irm https://raw.githubusercontent.com/tinyhumansai/openhuman/main/scripts/install.ps1 | iex`
- 开发者集成 Rust 库时，可参考 README 中的 Rust quickstart 链接
