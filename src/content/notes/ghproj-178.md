---
title: "caveman：让 AI Agent 少说废话的 skill/plugin"
description: "让 AI Agent 少说废话的 skill/plugin · JuliusBrussee/caveman · ⭐ 129k"
pubDate: "2026-07-11"
heroImage: "/images/notes/juliusbrussee-caveman/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "网络"]
---

> 💡 让 AI Agent 少说废话的 skill/plugin

## 📦 项目信息

- 🔗 GitHub：[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)
- ⭐ 129k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`ai` `anthropic` `caveman` `claude` `claude-code` `llm` `meme` `prompt-engineering`
- 🌐 官网：https://docs.caveman.so/caveman

## 📝 仓库简介

why use many token when few token do trick. Skill + local proxy for coding agents: shorter answers, smaller tool output, every original recoverable.

## 🎯 有什么用

Caveman 是一个用来让 AI 编程 Agent 少说废话的 skill 或 plugin。它让 Agent 的回答更短，同时保持代码精确，适合希望降低 token 消耗的开发者。

## 🧩 能解决什么

- 把冗长的解释压缩成更短的回答，官方示例中同一个修复从 63 token 降到 20 token
- 在模型读取前精简日志、代码、diff、JSON、CSV、文档和测试输出，减少上下文占用
- 削减整段 Claude Code 会话的开销：README 声称在 32 个编码与运维任务中节省 42.9%
- 兼容 Claude、Codex、Gemini CLI、OpenCode 等 30 多种 Agent

## 🚀 怎么部署

- 运行 `npx @caveman-ai/cli@latest`，按提示确认即可，需要 Node.js 22.13+
- 安装后，直接运行 `claude`、Codex、Gemini CLI 等命令时都会自动采用 caveman 风格
- 如果之前装过 4.0 之前的旧版，要加上 `@latest`；已经配置过的话，可以用 `caveman setup` 重新打开设置界面
- 如果只想要更短的答案，可以只安装 skill 部分
