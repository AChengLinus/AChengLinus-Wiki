---
title: "Auto Ontology：为数据构建语义化推理层"
description: "为数据构建语义化推理层 · NVIDIA/auto-ontology · ⭐ 21k"
pubDate: "2026-11-21"
heroImage: "/images/notes/nvidia-auto-ontology/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "数据", "设计"]
---

> 💡 为数据构建语义化推理层

## 📦 项目信息

- 🔗 GitHub：[NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology)
- ⭐ 21k star ｜ ⚖️ Apache-2.0

## 📝 仓库简介

Auto Ontology is a Python framework for building semantic, graph-based reasoning layers over data. It enables deterministic query generation, better context retrieval, and more explainable AI for LLM and agent workflows.

## 🎯 有什么用

Auto Ontology 是 NVIDIA 的开源库，用于从现有数据起草本体（ontology），为智能体分析提供业务概念含义、数据位置、连接关系、计算方式和来源等语义上下文，从而提升问答与查询的可靠性。

## 🧩 能解决什么

- 为智能体提供共享、受治理的本体上下文，明确业务概念及其背后的数据。
- 降低数据分析问答出错风险：每个答案展示生成的 SQL，可查看行、下载 CSV 或以图表阅读。
- 在 Chat 中对照实际数据校验本体，并判断问题能否由现有数据回答。
- 支持通过 Web UI、REST API 和 MCP 客户端（如 Cursor、Claude）接入使用。

## 🚀 怎么部署

- 安装、连接数据源、编译和就绪验证可参考 `nvidia-ontology-setup` skill。
- 使用浏览器访问 Web UI，在用户菜单 → **API Tokens** 生成 API token。
- 通过 REST API 调用：`curl -N http://localhost:3000/api/chat/completions -H "x-api-key: $AUTO_ONTOLOGY_API_TOKEN" -H "Content-Type: application/json" -d '{"question": "How many orders shipped last week?"}'`。
- 也可在脚本中用 Python `requests.post` 向同一地址发送 `question`；响应为 SSE，`result` 事件携带答案，`data: [DONE]` 结束。
