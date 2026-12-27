---
title: "TrendRadar：多平台热点聚合与 AI 分析"
description: "多平台热点聚合与 AI 分析 · sansan0/TrendRadar · ⭐ 65k"
pubDate: "2025-11-15"
heroImage: "/images/notes/sansan0-trendradar/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "数据", "系统工具"]
---

> 💡 多平台热点聚合与 AI 分析

## 📦 项目信息

- 🔗 GitHub：[sansan0/TrendRadar](https://github.com/sansan0/TrendRadar)
- ⭐ 65k star ｜ ⚖️ GPL-3.0
- 🏷️ 仓库标签：`ai` `bark` `data-analysis` `deepseek` `dingding` `docker` `email` `feishu`
- 🌐 官网：https://trendradar.sandev.cc/

## 📝 仓库简介

⭐AI-driven public opinion & trend monitor with multi-platform aggregation, RSS, web search, MCP & smart alerts.🎯 告别信息过载，你的 AI 舆情监控助手与热点筛选工具！聚合多平台热点 + RSS 订阅 + 定时联网搜索，支持关键词与 AI 智能筛选。AI 翻译 + AI 分析简报直推手机，支持接入 MCP 架构，赋能 AI 自然语言对话分析、实时检索、情感洞察与趋势预测。支持 Docker，数据本地/云端自持。集成微信/飞书/钉钉/Telegram/邮件/ntfy/Bark/Slack 等渠道智能推送。

## 🎯 有什么用

TrendRadar 是一个多平台热点聚合与 AI 分析的热点助手，最快 30 秒即可部署，帮你告别无效刷屏，只看真正关心的新闻资讯。

## 🧩 能解决什么

- 聚合多个平台热榜、RSS 订阅与联网搜索主题追踪，统一查看关注的资讯
- 支持关键词筛选规则和 AI 智能分析、质量筛选，过滤噪音
- 支持多种通知推送（含通用 Webhook），按需推送
- 提供 MCP 客户端接入，方便在 AI 工具中调用

## 🚀 怎么部署

- GitHub Actions：一键 fork 即可免费运行
- Docker 部署：使用 `wantcat/trendradar` 与 `wantcat/trendradar-mcp` 镜像；Compose 中通过 `MCP_PORT` 设置宿主机端口（容器内监听 3333）
- 本地运行：按 `#local-deploy` 进行 Python 本地部署
- 网页部署：可选用 GitHub Pages 或 Cloudflare Pages；MCP HTTP 服务用 `start-http.bat` / `start-http.sh` 启动（默认监听 `127.0.0.1`，可设 `MCP_HTTP_TOKEN` 启用 Bearer 认证）
