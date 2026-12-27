---
title: "langextract：提取非结构化文本的库"
description: "提取非结构化文本的库 · google/langextract · ⭐ 40k"
pubDate: "2026-01-31"
heroImage: "/images/notes/google-langextract/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具"]
---

> 💡 提取非结构化文本的库

## 📦 项目信息

- 🔗 GitHub：[google/langextract](https://github.com/google/langextract)
- ⭐ 40k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`gemini` `gemini-ai` `gemini-api` `gemini-flash` `gemini-pro` `information-extration` `large-language-models` `llm`
- 🌐 官网：https://pypi.org/project/langextract/

## 📝 仓库简介

A Python library for extracting structured information from unstructured text using LLMs with precise source grounding and interactive visualization.

## 🎯 有什么用

LangExtract 是一个 Python 库，用 LLM 按用户自定义的指令，从非结构化文本中抽取结构化信息。适合需要从病历、报告等长文档中提取要点，并希望结果能追溯到原文位置的人使用。

## 🧩 能解决什么

- 把临床笔记、报告等非结构化文本按自定义规则抽取成结构化结果
- 每条抽取结果都映射回源文本的精确字符位置，便于高亮核对，防止编造
- 通过少样本示例制定输出 schema，让结果格式保持一致
- 长文档采用分块、并行和多轮处理提升召回率，并生成交互式 HTML 供人工审阅

## 🚀 怎么部署

- 通过 PyPI 安装，执行 `pip install langextract`
- 使用 Gemini 等云端模型需先配置 API key（见 README 的 API Key Setup 一节）
- 可接入 OpenAI 模型，也可通过内置 Ollama 接口运行本地开源模型
- 也可以用最小示例快速上手，仓库里有可直接运行的 Quick Start；另有在线 demo，无需安装即可试用
