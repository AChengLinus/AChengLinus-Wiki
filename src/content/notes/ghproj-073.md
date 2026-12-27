---
title: "Superpowers：AI 开发技能框架"
description: "AI 开发技能框架 · obra/superpowers · ⭐ 344k"
pubDate: "2026-01-17"
heroImage: "/images/notes/obra-superpowers/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具"]
---

> 💡 AI 开发技能框架

## 📦 项目信息

- 🔗 GitHub：[obra/superpowers](https://github.com/obra/superpowers)
- ⭐ 344k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`ai` `brainstorming` `coding` `obra` `sdlc` `skills` `subagent-driven-development` `superpowers`

## 📝 仓库简介

An agentic skills framework & software development methodology that works.

## 🎯 有什么用

这是一套给编码 Agent 用的软件开发方法论，靠一组可组合的 skills 和初始指令，让 AI 在动手写代码之前先问清需求、出规格和计划。适合用 Claude Code、Codex、Cursor 等工具做开发的团队和个人。

## 🧩 能解决什么

- 解决 Agent 一上来就闷头写代码、需求没对齐的问题：先反问你的真实意图，再分块展示规格供确认。
- 输出可由别人执行的实现计划，强调真正的 red/green TDD、YAGNI 和 DRY。
- 通过 subagent-driven-development 让多个子 Agent 分头执行任务并互相检查，支持连续数小时按计划自主推进。
- skills 会自动触发，不需要用户额外做什么，接入后 Agent 就自带这套流程。

## 🚀 怎么部署

- Claude Code：用 `/plugin install superpowers@claude-plugins-official`，或先 `/plugin marketplace add obra/superpowers-marketplace`，再执行 `/plugin install superpowers@superpowers-marketplace`。
- Cursor 用 `/add-plugin superpowers`；Gemini CLI 用 `gemini extensions install https://github.com/obra/superpowers`。
- Codex CLI 用 `/plugins` 搜索并安装；Antigravity 用 `agy plugin install https://github.com/obra/superpowers`；Devin 用 `devin plugins install obra/superpowers`。
- 不同 harness 的安装方式不一样，需要分别安装；其余工具（Factory Droid、Copilot CLI、Kimi Code 等）请按 README 的 Getting Started 对应小节操作。
