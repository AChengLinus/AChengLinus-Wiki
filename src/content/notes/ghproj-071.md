---
title: "rendercv：简历生成器"
description: "简历生成器 · rendercv/rendercv · ⭐ 18k"
pubDate: "2026-01-02"
heroImage: "/images/notes/rendercv-rendercv/cover.webp"
badge: "知识库"
tags: ["知识库", "设计", "效率工具"]
---

> 💡 简历生成器

## 📦 项目信息

- 🔗 GitHub：[rendercv/rendercv](https://github.com/rendercv/rendercv)
- ⭐ 18k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`ats-friendly` `cv` `cv-builder` `cv-generator` `cv-template` `python` `resume` `resume-builder`
- 🌐 官网：https://rendercv.com

## 📝 仓库简介

Resume builder for academics and engineers.

## 🎯 有什么用

RenderCV 是一个简历生成器，你把简历写成 YAML 文件，运行一条命令就能得到排版精美的 PDF，主要面向学术界和工程技术人员。

## 🧩 能解决什么

- 用 YAML 描述简历内容，从而对简历进行版本管理，因为简历本身就是纯文本。
- 自动处理对齐、间距等排版细节，你只需专注内容。
- 提供 classic、moderncv、harvard 等多种主题和丰富的设计选项，可调整页面边距、配色和字体等。
- 内置严格的校验和 JSON Schema，字段填错时会指出具体位置，并支持用任意语言填写 locale 字段。

## 🚀 怎么部署

- 通过 PyPI 安装：`pip install rendercv`。
- 运行生成命令：`rendercv render John_Doe_CV.yaml`，得到的输出就是 PDF。
- 如需实时预览或交互式填写，可按 README 中 VS Code 配置的指引设置环境。
