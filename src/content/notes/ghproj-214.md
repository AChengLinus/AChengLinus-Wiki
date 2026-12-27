---
title: "maka：Apache 的本地优先 AI Agent 工作台"
description: "Apache 的本地优先 AI Agent 工作台 · apache/maka · ⭐ 6.1k"
pubDate: "2026-08-29"
heroImage: "/images/notes/apache-maka/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "设计"]
---

> 💡 Apache 的本地优先 AI Agent 工作台

## 📦 项目信息

- 🔗 GitHub：[apache/maka](https://github.com/apache/maka)
- ⭐ 6.1k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agent-runtime` `ai` `ai-agent` `apache` `cli` `desktop` `event-sourcing` `incubator`
- 🌐 官网：https://maka.apache.org

## 📝 仓库简介

Apache Maka (Incubating) is a high-performance agent workspace that keeps a complete record of everything it did.

## 🎯 有什么用

本地优先的 AI Agent 工作台：底层只有一个 Rust Runtime Host，上层通过原生界面覆盖 macOS、Windows、Linux、iOS、终端和自托管 Web，不需要 Electron。适合想在本地运行 agent、又不想被聊天框和重型客户端限制的个人开发者和团队。

## 🧩 能解决什么

- 避免终端一关就丢运行状态：模型执行、权限管理、OS 沙箱和 SQLite 状态都由后台 Host 持有；关窗只会断开前端，已经接受的运行仍会跑完，并且每一步操作和工具回执都会记入只追加的日志。
- 避开 Electron 的资源开销：桌面端采用 AppKit、Direct2D、GTK4 原生渲染；如果在终端里工作，也能运行同一套图形工作台。
- 汇总等待处理的审批和决策：Baka 的 Waiting-on-you 动作队列，加上 Proactive Discovery、持久 Goals 和定时 Automations，避免在多个窗口之间来回切换。
- 解除模型和工具的绑定：内置 70+ 模型提供商，可直接驱动本机已安装的 Claude Code、Codex、Antigravity，并支持原生 MCP 客户端、双向 ACP、浏览器 CDP 和 macOS 桌面自动化。
- 提供多人和多 agent 并行协作：共享 Room 支持 @提及、线程回复和未读游标，还能用 Git worktree 并行启动彼此隔离的 worker 和可复用的 Agent Roles。
- 保障安全并支持多机使用：可按命令启用 Seatbelt、bubblewrap、MXC 沙箱和出站网络白名单；iOS 伴侣端和自托管 Web 加 Fleet 控制台可管理多台电脑；还内置微信、飞书、钉钉、Slack、Discord、Telegram 六个 IM 通道。

## 🚀 怎么部署

- 官方下载页 https://maka.apache.org/en/downloads/ 提供 Apache Release 0.3.0 (incubating)，按 macOS、Windows、Linux 选择对应的原生包。
- 桌面端、终端、iOS 和自托管 Web 都共用同一个后台 Rust Runtime Host；装好后，各端可以连接这个 Host 并复用同一个会话。
- 自托管 Web 和 Fleet 多机管理需要你自己的服务器或 relay，具体步骤请查看仓库 README 的 Quick Start 和官网文档。
- 项目使用 Apache-2.0 许可，仍在 Apache 孵化中；安装命令和系统要求以 README 原文为准，不要自行假设。
