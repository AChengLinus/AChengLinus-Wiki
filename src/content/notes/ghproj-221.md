---
title: "lark-cli：飞书官方 CLI 与 Agent Skills"
description: "飞书官方 CLI 与 Agent Skills · larksuite/cli · ⭐ 18k"
pubDate: "2026-09-19"
heroImage: "/images/notes/larksuite-cli/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "设计"]
---

> 💡 飞书官方 CLI 与 Agent Skills

## 📦 项目信息

- 🔗 GitHub：[larksuite/cli](https://github.com/larksuite/cli)
- ⭐ 18k star ｜ ⚖️ MIT

## 📝 仓库简介

The official Lark/飞书 CLI tool, maintained by the larksuite team — built for humans and AI Agents. Covers core business domains including Messenger, Docs, Base, Sheets, Calendar, Mail, Tasks, Meetings, and more, with 200+ commands and 20+ AI Agent Skills.

## 🎯 有什么用

飞书/Lark 官方开源的命令行工具，面向开发者和 AI Agent，覆盖消息、文档、多维表格、表格、日历、邮件、任务、会议等 18 个业务域，提供 200+ 命令和 26 个 Agent Skills。

## 🧩 能解决什么

- 在终端里直接操作飞书：发消息、建群、读写文档和表格、查日程、收发邮件、管理任务等
- 让 AI Agent 零配置调用飞书，内置结构化 Skills，命令参数精简、输出结构化，方便 Agent 稳定执行
- 需要完整 API 覆盖时按“快捷命令 → API 命令 → 原始 API”三层粒度灵活选择
- 企业或 ISV 可将它嵌入自有 Agent 或平台，通过 `extension/` 包装入口实现集中凭证、统一审计和受限命令面

## 🚀 怎么部署

- 环境要求：Node.js（npm/npx）
- 通过 `npm install` 安装（包名 `@larksuite/cli`），首次使用按 Quick Start 走创建应用、交互登录等步骤
- 企业集成场景参考官方文档《Embed lark-cli in your Agent》及仓库 `extension/` 目录，无需改 CLI 源码
- 详细安装与登录步骤以 README 的 Installation & Quick Start、Authentication 章节为准
