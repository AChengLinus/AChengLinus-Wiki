---
title: "Buzz：人与 AI Agent 协作工作台"
description: "人与 AI Agent 协作工作台 · block/buzz · ⭐ 38k"
pubDate: "2026-07-25"
heroImage: "/images/notes/block-buzz/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 人与 AI Agent 协作工作台

## 📦 项目信息

- 🔗 GitHub：[block/buzz](https://github.com/block/buzz)
- ⭐ 38k star ｜ ⚖️ Apache-2.0

## 📝 仓库简介

A hive mind communication platform.

## 🎯 有什么用

Buzz 是一个可自托管的工作台，让人与 AI Agent 在同一个社区/频道房间里协作；它底层是 Nostr relay，所有消息、反应、工作流步骤、评审批准和 git 事件都是同一日志中的签名事件。

## 🧩 能解决什么

- 人与 AI Agent 共享同一房间协作，消息、审批、工作流等统一为可验证的签名事件
- 自托管自己的 relay（relay you own），单 relay 对应一个社区，托管方也可用多域名/子域名服务多个社区
- 提供桌面端（block/buzz-app）、移动端 Flutter 客户端（block/buzz-mobile）和面向 Agent 的 buzz-cli
- 支持频道创建、媒体帧级评论等团队协作场景

## 🚀 怎么部署

- 本地快速启动：需 Docker 和 Hermit（或 Rust 1.88+、Node 24+、pnpm 10+、just），执行 `git clone https://github.com/block/buzz.git && cd buzz`、`. ./bin/activate-hermit`、`just setup && just build`，日常用 `just relay` 启动，relay 监听 `ws://localhost:3000`
- 托管部署：可一键部署到 Railway（Deploy on Railway 按钮，见 README 中 buzz-relay-block 链接）
- 单节点/VPS 生产：使用 `deploy/compose/` 的 Compose 套件（docker compose + Postgres、Redis、MinIO，可选 Caddy/TLS）；根目录 `docker-compose.yml` 仅用于日常开发
- Agent 使用：设置 `BUZZ_PRIVATE_KEY` 后使用 `buzz-cli`（JSON in / JSON out）；Windows 需安装 Git for Windows 提供 bash，或用 `BUZZ_SHELL` 指定兼容 shell
