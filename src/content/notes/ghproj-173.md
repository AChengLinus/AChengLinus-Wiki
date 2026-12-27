---
title: "DESIGN.md：给 AI 编程 Agent 用的设计系统记忆格式"
description: "给 AI 编程 Agent 用的设计系统记忆格式 · google-labs-code/design.md · ⭐ 30k"
pubDate: "2026-07-04"
heroImage: "/images/notes/google-labs-code-design.md/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "设计", "编程工具"]
---

> 💡 给 AI 编程 Agent 用的设计系统记忆格式

## 📦 项目信息

- 🔗 GitHub：[google-labs-code/design.md](https://github.com/google-labs-code/design.md)
- ⭐ 30k star ｜ ⚖️ Apache-2.0
- 🌐 官网：https://stitch.withgoogle.com/docs/design-md/specification

## 📝 仓库简介

A format specification for describing a visual identity to coding agents. DESIGN.md gives agents a persistent, structured understanding of a design system.

## 🎯 有什么用

DESIGN.md 是一套给 AI 编程 Agent 使用的设计系统描述格式：它在 YAML 设计 tokens 中加入 Markdown 的设计理由，使 Agent 能持续、结构化地理解并还原产品的视觉风格。它适合需要让编程 Agent 按既定设计规范生成界面的设计系统和前端团队，也适合构建 AI 编程工具的人。

## 🧩 能解决什么

- 解决编程 Agent 生成界面时风格不统一的问题：tokens 固定精确取值（颜色、字体、圆角、间距），文字说明用途与原因。
- 让设计规范成为 Agent 可长期读取的记忆文件，支持文件顶部前置的 YAML 或各章节内嵌入的 YAML 代码块。
- 提供 lint 校验，检查 token 引用失效、WCAG 对比度、结构问题，并输出 Agent 可处理的 JSON 结果。
- 比较两版设计系统的新旧 token 与文案回归，判断改动是否引入回归问题。

## 🚀 怎么部署

- 在项目中新建 `DESIGN.md`，按规范写入 YAML tokens 和各 `##` 设计理由章节。
- 用 `npx @google/design.md lint DESIGN.md` 校验格式并提出结构建议。
- 用 `npx @google/design.md diff DESIGN.md DESIGN-v2.md` 比较两个版本的差异。
- 完整规范和字段定义见仓库 `docs/spec.md`，其余安装细节以 README 的 Getting Started 为准。
