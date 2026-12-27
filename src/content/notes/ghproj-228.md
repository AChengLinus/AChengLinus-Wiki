---
title: "AX：Google 开源的 Agent 工作负载编排器"
description: "Google 开源的 Agent 工作负载编排器 · google/ax · ⭐ 15k"
pubDate: "2026-09-26"
heroImage: "/images/notes/google-ax/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 Google 开源的 Agent 工作负载编排器

## 📦 项目信息

- 🔗 GitHub：[google/ax](https://github.com/google/ax)
- ⭐ 15k star ｜ ⚖️ Apache-2.0
- 🌐 官网：https://agentexecutor.io

## 📝 仓库简介

Agent Executor (AX) is Google's open agentic orchestration runtime

## 🎯 有什么用

AX 是 Google 开源的声明式 Agent 工作负载编排器。它运行在 Agent Substrate 之上，为 Agent 提供沙箱执行环境，目标是让每个集群运行数百万个自主 Agent 任务；适合需要大规模、隔离地运行 AI Agent 的团队，用过 Kubernetes 的人用起来会感到比较熟悉。

## 🧩 能解决什么

- 用 `Task` 在带 CPU/内存限制的隔离沙箱里运行不可信的 Agent 代码
- 用 `Workspace` 预先接入 Git 仓库、MCP 服务器和技能包，让每个 Agent 启动时所需配置已经准备好
- 用 `Gateway` 限定 Agent 可以访问哪些主机，并注入凭证而不让 Agent 自己看到
- 支持挂起和恢复空闲 Agent（保留 `/workspace`），也可以随时用 `ax ssh` 进入沙箱查看 Agent 在做什么

## 🚀 怎么部署

- 安装：`curl -fsSL https://github.com/google/ax/releases/latest/download/install.sh | sh`
- 本地启动：`ax local start`；或在已有集群上执行 `ax install`，再 apply workerpool
- 运行任务：`ax create -f task.yaml`、`ax resume task <name>`、`ax get tasks`（v0.4.0 用 `ax apply` 替代 `ax create`）
- 其它细节见 README 的 Quick start 和 `docs/quickstart.md`；也可以使用 AX Studio 图形界面在本地启动任务
