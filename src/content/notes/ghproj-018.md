---
title: "pandas-ai：AI数据分析库"
description: "AI数据分析库 · sinaptik-ai/pandas-ai · ⭐ 24k"
pubDate: "2025-03-02"
heroImage: "/images/notes/sinaptik-ai-pandas-ai/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "数据"]
---

> 💡 AI数据分析库

## 📦 项目信息

- 🔗 GitHub：[sinaptik-ai/pandas-ai](https://github.com/sinaptik-ai/pandas-ai)
- ⭐ 24k star
- 🏷️ 仓库标签：`ai` `csv` `data` `data-analysis` `data-science` `data-visualization` `database` `datalake`
- 🌐 官网：https://pandas-ai.com

## 📝 仓库简介

Chat with your database or your datalake (SQL, CSV, parquet). PandasAI makes data analysis conversational using LLMs and RAG.

## 🎯 有什么用

PandasAI 是一个 Python 库，让你用自然语言向数据提问，底层是 pandas 风格的 DataFrame。适合不熟悉代码的业务人员直接查数据，也适合技术人员省下写分析代码的时间。

## 🧩 能解决什么

- 用自然语言做数据查询和统计，比如问「各地区平均营收是多少」
- 处理相对复杂的问题，例如「销售额前 3 的国家总销售额是多少」
- 让 AI 直接生成图表，如按国家画 GDP 直方图并给每根柱子不同颜色
- 关联多个 DataFrame 提问，例如根据员工表和薪资表判断「谁薪水最高」

## 🚀 怎么部署

- 要求 Python `3.8+ <=3.11`，用 `pip install pandasai` 安装，再装 LLM 适配层 `pip install pandasai-litellm`
- 在代码里配置模型和 API Key（如 `LiteLLM(model="gpt-4.1-mini", api_key=...)`），通过 `pai.config.set({"llm": llm})` 注入后调用 `df.chat(...)`
- 需要隔离执行环境时可用 Docker 沙箱：`pip install "pandasai-docker"`，创建并启动 `DockerSandbox()`，提问时传 `sandbox=sandbox`，用完 `sandbox.stop()`
- 也可用 poetry 安装（`poetry add pandasai`）；更完整的步骤见 README 的 Getting started 或 docs.pandas-ai.com
