---
title: "markitdown：Markdown换行工具"
description: "Markdown换行工具 · microsoft/markitdown · ⭐ 205k"
pubDate: "2025-02-23"
heroImage: "/images/notes/microsoft-markitdown/cover.webp"
badge: "知识库"
tags: ["知识库", "效率工具", "AI"]
---

> 💡 Markdown换行工具

## 📦 项目信息

- 🔗 GitHub：[microsoft/markitdown](https://github.com/microsoft/markitdown)
- ⭐ 205k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`autogen` `autogen-extension` `langchain` `markdown` `microsoft-office` `openai` `pdf`

## 📝 仓库简介

Python tool for converting files and office documents to Markdown.

## 🎯 有什么用

MarkItDown 是一个轻量 Python 工具，能把 PDF、Office 文档、图片、音频、HTML 等多种格式转成 Markdown，方便喂给大模型做文本分析。适合在 LLM 数据处理和知识库搭建流程里使用，不追求人工阅读的高保真排版。

## 🧩 能解决什么

- 把 PDF、Word、PPT、Excel 等文档统一转成 Markdown，尽量保留标题、列表、表格、链接等结构
- 为 LLM 文本分析管线准备输入，Markdown 对主流大模型友好且 token 效率高
- 通过 `markitdown-ocr` 插件对文档内嵌图片做 OCR，补齐扫描件和图片里的文字
- 支持 ZIP 遍历内容、YouTube URL、EPub 等来源，还可借助 Azure Content Understanding 提升转换质量

## 🚀 怎么部署

- 需要 Python 3.10 到 3.14，建议先建虚拟环境，例如 `python -m venv .venv && source .venv/bin/activate`
- 安装：`pip install 'markitdown[all]'`，也可按格式挑依赖，如 `pip install 'markitdown[pdf, docx, pptx]'`
- 命令行运行：`markitdown path-to-file.pdf > document.md`，或用 `-o document.md` 指定输出文件
- 作为库用时调用 `MarkItDown().convert(...)`；插件默认关闭，需加 `--use-plugins` 或 `enable_plugins=True` 开启
