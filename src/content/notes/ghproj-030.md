---
title: "ai-hedge-fund：多智能体量化交易"
description: "多智能体量化交易 · virattt/ai-hedge-fund · ⭐ 65k"
pubDate: "2025-03-15"
heroImage: "/images/notes/virattt-ai-hedge-fund/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 多智能体量化交易

## 📦 项目信息

- 🔗 GitHub：[virattt/ai-hedge-fund](https://github.com/virattt/ai-hedge-fund)
- ⭐ 65k star ｜ ⚖️ MIT

## 📝 仓库简介

An AI Hedge Fund Team.

## 🎯 有什么用

这是一个 AI 驱动的对冲基金概念验证项目，用多个「投资者智能体」根据行情、基本面等数据做模拟交易决策；系统本身不执行真实交易，只适合学习、研究 AI 投资策略或做教学演示的人使用。

## 🧩 能解决什么

- 用多智能体模拟不同投资风格的决策，观察 AI 在选股和择时上的表现
- 通过模拟盘（paper trading）用真实市场交易日和虚拟资金运行基金，并记录 NAV 账本
- 对历史数据做回测，绘制策略收益曲线并与基准对比
- 可直接从现成策略列表新建基金，自定义策略、资金、调仓频率和标的

## 🚀 怎么部署

- 用 `pipx install aihf` 安装（也可用 `uv tool install aihf` 或 `pip install aihf`），然后运行 `aihf`
- 首次使用时应用会提示配置 API key，并保存到 `~/.hedge-fund/.env`：需要 Financial Datasets 的 key（或 Base 钱包私钥走 x402 付费），以及至少一个模型服务商（Anthropic、OpenAI、DeepSeek、Google、xAI、Kimi、TypeSafe）的 key
- 无参数启动 `aihf` 会进入交互式终端应用，可在「模拟盘」和「回测」两种模式之间切换
- 从源码开发：`git clone` 仓库后执行 `poetry install`，再用 `poetry run aihf` 运行
