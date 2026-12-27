---
title: "ChatLab：聊天记录分析工具"
description: "聊天记录分析工具 · ChatLab/ChatLab · ⭐ 7.8k"
pubDate: "2026-02-08"
heroImage: "/images/notes/chatlab-chatlab/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "数据"]
---

> 💡 聊天记录分析工具

## 📦 项目信息

- 🔗 GitHub：[ChatLab/ChatLab](https://github.com/ChatLab/ChatLab)
- ⭐ 7.8k star ｜ ⚖️ AGPL-3.0
- 🏷️ 仓库标签：`ai-agent` `chat-analyzer` `chat-history` `data-analysis` `data-visualization` `harness`
- 🌐 官网：https://chatlab.fun

## 📝 仓库简介

Local-first chat history analyzer with AI. | 本地优先的 AI 聊天记录分析工具

## 🎯 有什么用

ChatLab 是一个开源的桌面端聊天记录分析工具，用来整理并理解自己的社交对话。它结合 SQL 引擎和 AI Agent，适合想从 WhatsApp、QQ、Telegram 等聊天记录里找出规律、做个人数据分析的人。

## 🧩 能解决什么

- 把 WhatsApp、LINE、QQ、Discord、Instagram、Telegram、iMessage、Google Chat 等不同来源的导出文件统一转换为同一种格式，便于分析
- 支持百万条消息级别的聊天记录导入和分析，采用流式解析和多进程处理
- 可以用 Agent + Function Calling（24+ 工具）搜索、总结和分析聊天记录
- 通过可视化查看趋势、时间规律、互动频率和排行榜等，聊天数据全程留在本机，无需强制上传到云端

## 🚀 怎么部署

- 桌面端：从官网或 GitHub Releases 下载对应系统的安装包，双击安装
- 命令行：需 Node.js ≥ 20，执行 `npm i chatlab-cli -g` 安装，再用 `clb web` 启动 API + Web UI
- 支持 `clb web --no-open`（不自动打开浏览器）、`clb web --headless`（仅 API，供脚本或 AI Agent 使用），以及 `--port`、`--host`、`--token` 参数
- 可执行 `clb web --daemon` 安装为后台常驻服务（macOS / Linux），用 `clb status`、`clb stop` 管理；详见 README 中的 Quick Start 文档
