---
title: "claude-hud：claude code插件"
description: "claude code插件 · jarrodwatts/claude-hud · ⭐ 29k"
pubDate: "2026-03-21"
heroImage: "/images/notes/jarrodwatts-claude-hud/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "效率工具"]
---

> 💡 claude code插件

## 📦 项目信息

- 🔗 GitHub：[jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud)
- ⭐ 29k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`anthropic` `claude` `claude-code` `cli` `plugin` `statusline` `typescript`

## 📝 仓库简介

A Claude Code plugin that shows what's happening - context usage, active tools, running agents, and todo progress

## 🎯 有什么用

Claude HUD 是 Claude Code 的状态栏插件，在输入框下方常驻显示上下文用量、速率限制、正在调用的工具、运行中的 agent 和 todo 进度。适合希望在使用 Claude Code 时持续查看会话状态的开发者。

## 🧩 能解决什么

- 随时查看上下文占用进度，以及订阅的速率限制和重置时间
- 查看当前正在运行的工具、agent 及其耗时
- 查看 todo 进度和当前项目、git 分支、模型等信息
- 可以通过 /hud 让 Claude 调整显示选项、回放渲染结果，或生成脱敏的问题报告

## 🚀 怎么部署

- 在 Claude Code 中执行 `/plugin marketplace add jarrodwatts/claude-hud`、`/plugin install claude-hud`、`/reload-plugins`，再运行 `/hud` 完成配置
- 或者在终端执行 `claude plugin marketplace add jarrodwatts/claude-hud` 和 `claude plugin install claude-hud@claude-hud`，然后进入会话运行 `/reload-plugins` 和 `/hud`
- 环境要求：Claude Code v2.1.260 及以上、Node.js 22.18 及以上；如果 Node 版本较旧，`/hud` 会协助查找或安装
- 第三方插件默认不会自动更新，需要按 README 在 `/plugin` 的 Marketplaces 中为 claude-hud 开启自动更新，或手动执行更新命令
