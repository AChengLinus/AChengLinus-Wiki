---
title: "dexter：深度金融研究智能体"
description: "深度金融研究智能体 · virattt/dexter · ⭐ 28k"
pubDate: "2026-02-15"
heroImage: "/images/notes/virattt-dexter/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 深度金融研究智能体

## 📦 项目信息

- 🔗 GitHub：[virattt/dexter](https://github.com/virattt/dexter)
- ⭐ 28k star

## 📝 仓库简介

An autonomous agent for deep financial research.

## 🎯 有什么用

Dexter 是一个自主金融研究智能体，能理解、拆解复杂的金融问题，并使用实时市场数据执行研究任务，同时检查自身结果直到任务完成。适合做股票和公司基本面研究的分析师、投资者，以及想学习 AI Agent 工作方式的人。

## 🧩 能解决什么

- 把复杂金融问题自动拆成结构化研究步骤，省去手工规划
- 调用实时财报数据（利润表、资产负债表、现金流量表）做基本面分析
- 执行后自行检查工作并迭代，提升研究结果的可信程度
- 内置循环检测和步数上限，防止 Agent 失控反复执行

## 🚀 怎么部署

- 安装 Bun（v1.0+）：`curl -fsSL https://bun.com/install | bash`，然后 `git clone https://github.com/virattt/dexter.git` 并 `cd dexter`
- 安装依赖：`bun install`；复制环境变量文件 `cp env.example .env`，并填入 OpenAI API key、Financial Datasets API key，Exa API key 为可选项
- 启动：用 `bun start` 进入交互模式，用 `bun dev` 以 watch 模式开发
- 可选：运行 `bun run src/evals/run.ts` 做评测；或运行 `bun run gateway:login` 接入 WhatsApp（更多细节见 README）
