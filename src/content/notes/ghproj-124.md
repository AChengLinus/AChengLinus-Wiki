---
title: "oh-my-codex (OMX)：给 Codex 加上超能力的增强层"
description: "给 Codex 加上超能力的增强层 · Yeachan-Heo/oh-my-codex · ⭐ 34k"
pubDate: "2026-04-12"
heroImage: "/images/notes/yeachan-heo-oh-my-codex/cover.webp"
badge: "知识库"
tags: ["知识库", "编程工具", "AI"]
---

> 💡 给 Codex 加上超能力的增强层

## 📦 项目信息

- 🔗 GitHub：[Yeachan-Heo/oh-my-codex](https://github.com/Yeachan-Heo/oh-my-codex)
- ⭐ 34k star ｜ ⚖️ MIT
- 🌐 官网：https://oh-my-codex.dev

## 📝 仓库简介

OmX - Oh My codeX: Your codex is not alone. Add hooks, agent teams, HUDs, and so much more.

## 🎯 有什么用

OMX 是 OpenAI Codex CLI 的工作流增强层，在保留 Codex 执行引擎的同时，补上更好的提示词、工作流和运行时辅助。适合已经在用 Codex CLI、想让会话默认更强、流程更统一的开发者。

## 🧩 能解决什么

- 让 Codex 会话默认起点更强，不用每次手动组织提示
- 用 `$plan`、`$ultragoal`、`$team`、`$code-review`、`$ultraqa` 按需调用标准工作流，彼此独立、不强制串成固定链条
- 把项目指引、计划、日志和状态统一收在 `.omx/` 目录里，便于追踪
- 提供中文之外的多语言文档、Agent、Skills 与 OpenClaw 等集成入口

## 🚀 怎么部署

- 推荐在 macOS 或 Linux 上使用 Codex CLI 安装并运行（README 明确说明原生 Windows 和 Codex App 不是默认体验，支持较弱）
- 已装 Codex CLI：`npm install -g oh-my-codex`
- 没装 Codex CLI：`npm install -g @openai/codex` 后再 `npm install -g oh-my-codex`；不要用 `npm install -g @openai/codex oh-my-codex` 覆盖 Homebrew 已有的 `codex` 二进制
- 升级后需手动执行 setup 命令，或用 `omx update` 检查 npm 并刷新 setup；后续步骤见 README 的 Getting Started 文档
