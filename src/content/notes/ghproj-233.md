---
title: "OpenStock：开源免费的股票看板"
description: "开源免费的股票看板 · Open-Dev-Society/OpenStock · ⭐ 23k"
pubDate: "2026-10-05"
heroImage: "/images/notes/open-dev-society-openstock/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "设计", "效率工具"]
---

> 💡 开源免费的股票看板

## 📦 项目信息

- 🔗 GitHub：[Open-Dev-Society/OpenStock](https://github.com/Open-Dev-Society/OpenStock)
- ⭐ 23k star ｜ ⚖️ AGPL-3.0
- 🏷️ 仓库标签：`coderabbit` `inngest` `nextjs` `shadcn-ui` `stock-market` `tailwindcss`
- 🌐 官网：https://openstock.opendevsociety.org

## 📝 仓库简介

OpenStock is an open-source alternative to expensive market platforms. Track real-time prices, set personalized alerts, and explore detailed company insights — built openly, for everyone, forever free.

## 🎯 有什么用

OpenStock 是一个开源免费的股票看板，可追踪股价、查看整体市场并深入了解公司数据。它既能直接使用线上版，也能自行部署并保留全部功能。

## 🧩 能解决什么

- 替代付费行情平台，免费追踪价格与市场全貌
- 提供公司洞察、市场数据与新闻/情绪等集成信息
- 支持完全自托管，数据存在自己的 MongoDB 中
- 提供 Docker 一键部署和预构建镜像，便于快速上线

## 🚀 怎么部署

- 本地运行需 Node.js 22 LTS、MongoDB 和免费 Finnhub key：`git clone https://github.com/Open-Dev-Society/OpenStock.git`、`npm ci`、`cp .env.example .env` 并填入 `MONGODB_URI`、`BETTER_AUTH_SECRET`、`FINNHUB_API_KEY`，然后执行 `node scripts/check-env.mjs`、`npm run test:db`、`npm run dev`（http://localhost:3000）
- 生产模式下运行 `npm run build && npm start`；本地启动 Inngest 开发服务器可执行 `npx inngest-cli@latest dev`
- Docker Compose：在 `.env` 中设置 `MONGO_ROOT_PASSWORD` 与 `MONGODB_URI`（如 `mongodb://root:change-me@mongodb:27017/openstock?authSource=admin`），然后运行 `docker compose up -d --build`，访问 http://localhost:3000
- 预构建镜像：将 docker-compose.yml 中 `openstock` 的 `build:` 替换为 `image: ghcr.io/open-dev-society/openstock:latest`，再执行 `docker compose pull && docker compose up -d`
