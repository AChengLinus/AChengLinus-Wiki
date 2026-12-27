---
title: "Elephant-Goldfish Model：大象和金鱼评审插件"
description: "大象和金鱼评审插件 · google/elephant-goldfish-model · ⭐ 28k"
pubDate: "2026-11-21"
heroImage: "/images/notes/google-elephant-goldfish-model/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "设计"]
---

> 💡 大象和金鱼评审插件

## 📦 项目信息

- 🔗 GitHub：[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)
- ⭐ 28k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agent-skills` `ai-agents` `antigravity` `claude-code` `claude-code-plugin` `claude-skills` `codex` `codex-plugin`
- 🌐 官网：https://egm.dev

## 📝 仓库简介

Open-source plugin for designing and reviewing software with agents

## 🎯 有什么用

EGM 是给 AI 助手用的开源评审插件：大象负责掌握项目上下文并起草规格，金鱼则以不带先前对话的“新眼睛”审稿，最终由你拍板架构取舍。适合要写设计文档、README 或 PR 计划的开发者与团队。

## 🧩 能解决什么

- 以不带先前对话的评审者检查草案，暴露未言明的假设和盲点
- 把设计文档、README、PR 计划与真实代码对照，检查文档是否贴合代码
- 检查文档与当前源码的偏差，生成带日期的 DRIFT_REPORT.md，由你决定改文档还是改代码
- 内置初稿与设计评审工作流面向软件规格，也可用 `/egm-review-loop` 为其他文档指定评审者和标准

## 🚀 怎么部署

- ChatGPT（网页或桌面版）与 Codex 桌面版：打开 EGM 插件页面点击 Install
- Antigravity CLI：`agy plugin install https://github.com/google/elephant-goldfish-model`
- Claude Code：`claude plugin marketplace add google/elephant-goldfish-model` 后执行 `claude plugin install egm@egm`
- Codex CLI：`codex plugin marketplace add google/elephant-goldfish-model` 后执行 `codex plugin add egm@egm`；安装后开新会话，其他宿主和限制见 README 的 install guide
