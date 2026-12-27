---
title: "Odysseus：自托管AI工作空间"
description: "自托管AI工作空间 · pewdiepie-archdaemon/odysseus · ⭐ 97k"
pubDate: "2026-06-13"
heroImage: "/images/notes/pewdiepie-archdaemon-odysseus/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "系统工具"]
---

> 💡 自托管AI工作空间

## 📦 项目信息

- 🔗 GitHub：[pewdiepie-archdaemon/odysseus](https://github.com/pewdiepie-archdaemon/odysseus)
- ⭐ 97k star ｜ ⚖️ AGPL-3.0
- 🌐 官网：https://odysseus-dev.github.io/odysseus

## 📝 仓库简介

Self-hosted AI workspace. .

## 🎯 有什么用

Odysseus 是一个自托管 AI 工作空间，集聊天、智能体、研究、文档、邮件、笔记和日历于一体；适合想在自己的服务器或本地环境中统一使用 AI，并掌握数据隐私的个人或团队。

## 🧩 能解决什么

- 统一提供本地及 API 模型聊天，以及可调用工具、MCP、文件、shell、技能和记忆的智能体
- 支持多步网络深度研究，自动阅读来源并生成报告，还能做盲测式模型对比
- 内置写作编辑器，支持 AI 改写、Markdown/HTML/CSV 与代码高亮
- 整合 IMAP/SMTP 邮箱以及笔记、任务和日历（支持 CalDAV 同步），便于集中处理日常事务

## 🚀 怎么部署

- 用 Docker Compose 启动：`git clone https://github.com/odysseus-dev/odysseus.git && cd odysseus && cp .env.example .env`，在 `.env` 设置 `ODYSSEUS_ADMIN_PASSWORD` 后执行 `docker compose up -d --build`
- 容器健康后，打开 `http://localhost:7011`，首次启动前先设好管理员密码
- 默认拉取官方多架构镜像 `ghcr.io/odysseus-dev/odysseus`，拉取失败才本地构建，因此没有构建工具链的机器也能跑（如 Portainer 栈）
- 生产环境建议固定不可变标签，例如 `ODYSSEUS_IMAGE=ghcr.io/odysseus-dev/odysseus:1.0.2-7c8070f docker compose up -d`；原生安装、GPU/HTTPS 等见 README 的 setup guide
