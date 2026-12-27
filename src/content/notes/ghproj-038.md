---
title: "DeepCode：开源 Agentic Coding"
description: "开源 Agentic Coding · HKUDS/DeepCode · ⭐ 17k"
pubDate: "2025-11-15"
heroImage: "/images/notes/hkuds-deepcode/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具"]
---

> 💡 开源 Agentic Coding

## 📦 项目信息

- 🔗 GitHub：[HKUDS/DeepCode](https://github.com/HKUDS/DeepCode)
- ⭐ 17k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agentic-coding` `harness-engineering` `llm-agent`
- 🌐 官网：http://arxiv.org/abs/2512.07921

## 📝 仓库简介

"DeepCode: Open Agentic Coding (Agent Harness & Loop Engineering & Multi-Agent Orchestration)"

## 🎯 有什么用

DeepCode 是一个开源 Agentic Coding 工具，能编辑代码、运行测试并恢复中断任务。你可以为多轮变更设定 Goal，让它在完成后自动执行检查，并把失败反馈继续修复。

## 🧩 能解决什么

- 自动编辑代码、运行测试，并支持中断后恢复任务
- 用 Goal 管理多轮变更，完成后运行确认检查，并将失败反馈给 Agent 重试
- 原始指令在上下文压缩后仍保留，可设置时间或 token 预算
- 可选独立 reviewer 按需求逐项检查证据

## 🚀 怎么部署

- 按仓库文档 `docs/guide/getting-started.md`（英文）或 `docs/guide/zh.md`（中文）完成安装、模型配置和首个编码任务
- 安装后通过 DeepCode CLI 运行任务；可用 `deepcode mcp test --all` 检查全部 MCP 连接
- 新安装若使用 Claude，需确保包含已修复 API key 传递的版本（对应 #443），避免 `anthropic` 2 导致请求失败
