---
title: "Vibe-Trading：个人 AI 交易 Agent"
description: "个人 AI 交易 Agent · HKUDS/Vibe-Trading · ⭐ 44k"
pubDate: "2026-07-18"
heroImage: "/images/notes/hkuds-vibe-trading/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 个人 AI 交易 Agent

## 📦 项目信息

- 🔗 GitHub：[HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)
- ⭐ 44k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`ai-agent` `algorithmic-trading` `backtesting` `fintech` `llm` `mcp` `multi-agent` `python`
- 🌐 官网：https://vibetrading.wiki/

## 📝 仓库简介

"Vibe-Trading: Your Personal Trading Agent".

## 🎯 有什么用

Vibe-Trading 是一个个人 AI 交易 Agent 项目：安装后，你就能为 Agent 加入一整套交易能力，涵盖回测、策略研究和公司基本面研究，适合个人量化研究者、做策略实验的交易者，以及想给自己的 AI Agent 接入交易能力的人。

## 🧩 能解决什么

- 运行历史回测，复现公开策略并检验新因子；回测支持按相对估算价值的折价来确定仓位大小
- 研究公司基本面：对比同行、跟踪业绩指引、年报修订、核查引用来源，并随财务数据变化调整估值判断
- 比较不同策略版本：跨回测、样本外测试和模拟盘（paper trading）对比效果
- 通过 FastAPI 后端、React 前端和 API、MCP 接口，把交易能力接入自己的 Agent 或系统

## 🚀 怎么部署

- 安装：用 `pip install vibe-trading-ai` 安装，环境要求 Python 3.11+，pip 包名为 `vibe-trading-ai`
- 运行方式：README 提供 Quick Start 一节，具体启动命令与配置以该节说明为准
- 技术栈：后端使用 FastAPI，前端使用 React 19；README 提供 API、MCP 服务相关说明，可据此对外提供接口
- 其他文档见官网 vibetrading.wiki 上的 Docs 页面
