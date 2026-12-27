---
title: "pdf-inspector：Firecrawl 开源的快速 PDF 分类与抽取工具"
description: "Firecrawl 开源的快速 PDF 分类与抽取工具 · firecrawl/pdf-inspector · ⭐ 20k"
pubDate: "2026-08-08"
heroImage: "/images/notes/firecrawl-pdf-inspector/cover.webp"
badge: "知识库"
tags: ["知识库", "效率工具"]
---

> 💡 Firecrawl 开源的快速 PDF 分类与抽取工具

## 📦 项目信息

- 🔗 GitHub：[firecrawl/pdf-inspector](https://github.com/firecrawl/pdf-inspector)
- ⭐ 20k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`markdown` `nodejs` `ocr-routing` `pdf` `pdf-classification` `pdf-extraction` `pdf-parser` `python`
- 🌐 官网：https://firecrawl.github.io/pdf-inspector/

## 📝 仓库简介

Fast Rust library for PDF inspection, classification, and text extraction. Intelligently detects scanned vs text-based PDFs to enable smart routing decisions.

## 🎯 有什么用

pdf-inspector 是 Firecrawl 开源的 Rust 版 PDF 分类与文本抽取工具，默认无需 OCR 就能把文本型 PDF 转成结构化 Markdown，并可选启用 OCR；适合要本地快速处理报告、论文、发票、财报、合同类 PDF 的开发者。

## 🧩 能解决什么

- 先判断 PDF 是文本型、扫描件、图片型还是混合型（约 10-50ms，返回置信度与逐页 OCR 路由），避免对不需要 OCR 的 PDF 付费调用 OCR 服务。
- 做位置感知的文本抽取：带字体、X/Y 坐标、多栏阅读顺序、RTL 支持和旋转文本处理。
- 生成干净的 Markdown：识别 H1-H4 标题、列表、代码块、表格、粗体斜体与链接，表格支持矩形检测与启发式双模式。
- 处理常见解析难题：Type0/Identity-H 的 CID 字体、ToUnicode CMap、编码损坏标记，以及可在 Rust、CLI、Python、Node 或浏览器 WebAssembly 中本地运行。

## 🚀 怎么部署

- Python：先执行 `pip install pdf-inspector`，再调用 `pdf_inspector.process_pdf("document.pdf")`；需要 OCR 时改用 `process_pdf_with_ocr`。
- Node.js：先执行 `npm install @firecrawl/pdf-inspector`，再使用 `processPdf` 或 `processPdfWithOcr`。
- 浏览器：先执行 `npm install @firecrawl/pdf-inspector-wasm`，然后在浏览器或 Web Worker 中通过 WASM 本地运行。
- Rust 与 CLI：仓库提供 crate 与命令行用法，具体命令以 README 的 Quick Start 和 docs/python.md、napi/README.md、wasm/README.md 的说明为准。
