---
title: "PageIndex：新型 RAG"
description: "新型 RAG · VectifyAI/PageIndex · ⭐ 41k"
pubDate: "2026-01-31"
heroImage: "/images/notes/vectifyai-pageindex/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "数据"]
---

> 💡 新型 RAG

## 📦 项目信息

- 🔗 GitHub：[VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex)
- ⭐ 41k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agentic-ai` `agents` `ai` `ai-agents` `context-engineering` `information-retrieval` `llm` `rag`
- 🌐 官网：https://pageindex.ai

## 📝 仓库简介

📑 PageIndex: Document Index for Vectorless, Reasoning-based RAG

## 🎯 有什么用

PageIndex 是一个不做向量检索、靠推理做 RAG 的检索引擎：它把文档建成树状索引，让大模型沿树推理找答案，适合处理金融报告、法律文件、技术手册等长而复杂的专业文档。

## 🧩 能解决什么

- 解决向量检索“相似不等于相关”的问题，按相关性而不是语义相似度找内容。
- 长文档问答只需定位到相关页面，无需把全文塞给模型；README 称可省约 97% token 成本。
- 检索结果可追溯到明确引用，可解释、可核查，不再是“凭感觉”的召回。
- 检索时能用完整上下文（对话历史、领域知识等），不只靠问题的向量。

## 🚀 怎么部署

- 安装：`pip install -U pageindex`。
- 设置 API Key：`os.environ["OPENAI_API_KEY"] = "your-openai-key"`，再用 `PageIndexClient(index=..., chat=...)` 指定建索引和对话模型。
- 提交文档并向其提问：`client.submit_document("report.pdf")` 拿到 doc_id，再 `client.chat(...)`。
- 支持本地和云端（PageIndex Cloud）两种模式；更细的步骤见 README 的 Quickstart 和官方文档。
