---
title: "Multica：把 AI Agent 变成真正的队友"
description: "把 AI Agent 变成真正的队友 · multica-ai/multica · ⭐ 62k"
pubDate: "2026-04-18"
heroImage: "/images/notes/multica-ai-multica/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具"]
---

> 💡 把 AI Agent 变成真正的队友

## 📦 项目信息

- 🔗 GitHub：[multica-ai/multica](https://github.com/multica-ai/multica)
- ⭐ 62k star
- 🌐 官网：https://multica.ai

## 📝 仓库简介

The team workspace for coding agents. Connect Antigravity, Claude Code, Codex, and more to one shared board. Self-hostable.

## 🎯 有什么用

Multica 是面向编码 Agent 的团队工作空间，把 Claude Code、Codex、Antigravity 等团队已在用的编码 Agent 接入同一块共享看板，支持分配 issue、后台定时检查与共同审阅 diff，可运行在自有机器或云端，源码可用、可自托管且无厂商锁定。

## 🧩 能解决什么

- 把多种编码 Agent 统一接入共享看板，按 issue 分配任务并跟踪执行
- 支持后台定时检查和团队共同审阅每次 diff
- 失败运行自动重试，或超时停止并说明原因
- 支持自托管、GitHub/GitLab/Gitea/Forgejo 等 Git 托管，以及工作区和角色权限划分

## 🚀 怎么部署

- 自托管全栈（需 Docker，镜像来自 GHCR）：运行 `curl -fsSL https://raw.githubusercontent.com/multica-ai/multica/main/scripts/install.sh | bash -s -- --with-server`，再运行 `multica setup self-host`
- Windows 在 PowerShell 中执行：`$env:MULTICA_MODE="with-server"`，然后 `irm https://raw.githubusercontent.com/multica-ai/multica/main/scripts/install.ps1 | iex`，再运行 `multica setup self-host`
- 云端方式：在 multica.ai 注册；或下载 Multica Desktop（macOS/Windows/Linux），登录后自动连接本机并检测编码工具
- 运行 Agent 的机器需至少安装并登录一个受支持的 Agent CLI（如 Claude Code、Codex、Cursor 等）；自托管 API 服务可设置 `DO_NOT_TRACK=1` 关闭每日匿名部署遥测
