---
title: "Skills：TypeScript 顶流的 Claude Code 技能包"
description: "TypeScript 顶流的 Claude Code 技能包 · mattpocock/skills · ⭐ 358k"
pubDate: "2026-05-02"
heroImage: "/images/notes/mattpocock-skills/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具"]
---

> 💡 TypeScript 顶流的 Claude Code 技能包

## 📦 项目信息

- 🔗 GitHub：[mattpocock/skills](https://github.com/mattpocock/skills)
- ⭐ 358k star ｜ ⚖️ MIT
- 🌐 官网：https://aihero.dev/skills

## 📝 仓库简介

Skills for Real Engineers. Straight from my .agents directory.

## 🎯 有什么用

这是 Matt Pocock 自用的一套 Claude Code 技能包，也可以配合 Codex、Copilot、Gemini CLI 等编码代理使用。它主打「真工程、不做 vibe coding」，适合每天用 AI 写真实项目的开发者。

## 🧩 能解决什么

- 先对齐再动手：`/grill-me`、`/grill-with-docs` 让代理先把你想要的东西问清楚，减少「做出来的不是我要的」这类返工
- 共享术语表：为项目建立领域术语文档，让代理少说废话、少猜黑话
- 可组合、体积小：官方刻意把它和被它替代的方案做得不一样，不去接管你的开发流程，也不抢走控制权
- 支持多种代理和任意模型：同一套技能可用于 Claude Code、Codex、Copilot、Gemini CLI 等

## 🚀 怎么部署

- Claude Code：`claude plugin install mattpocock-skills@claude-plugins-official`（自动更新）
- Codex：`codex plugin marketplace add mattpocock/skills`，再 `codex plugin add mattpocock-skills@mattpocock`
- 其他代理（cursor、opencode、windsurf、amp 等）：`npx skills@latest add mattpocock/skills -a <agent>`，更新用 `npx skills@latest update`；Gemini CLI 用 `gemini skills install` 装两个目录，需手动重跑更新
- 每个仓库跑一次 `/setup-matt-pocock-skills`，按提示选择 issue tracker、triage 标签和文档存放位置即可；每个代理只装一种方式，避免技能重复
