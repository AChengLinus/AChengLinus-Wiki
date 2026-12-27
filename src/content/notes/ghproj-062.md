---
title: "claude-mem：Claude Code 记忆插件"
description: "Claude Code 记忆插件 · thedotmack/claude-mem · ⭐ 124k"
pubDate: "2025-12-21"
heroImage: "/images/notes/thedotmack-claude-mem/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "数据"]
---

> 💡 Claude Code 记忆插件

## 📦 项目信息

- 🔗 GitHub：[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)
- ⭐ 124k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `chromadb` `claude` `claude-agent-sdk`
- 🌐 官网：https://claude-mem.ai

## 📝 仓库简介

Persistent Context Across Sessions for Every Agent – Captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions. Works with Claude Code, OpenClaw, Codex, Gemini, Hermes, Copilot, OpenCode + More

## 🎯 有什么用

Claude-Mem 是给 Claude Code 用的记忆插件：它在旁边运行一个「记笔记」的第二个 agent，把会话中重要的东西记下来，下个会话开始时先给一份简短索引，需要细节时再调出来。适合经常用 Claude Code 写代码、又不想每次从零开始重复交代上下文的开发者。

## 🧩 能解决什么

- 每个新会话都从零开始，反复读同一批文件、反复问同样的问题
- 之前一起修过的坑，下次又踩一遍
- 跨会话的上下文没法延续，重要结论留不下来
- 记忆太多又不想全塞进上下文，可以按需检索细节（README 提到有 MCP 搜索工具）

## 🚀 怎么部署

- README 有 Quick Start 章节，按里面的步骤安装
- 环境要求：Node `^20.19 || >=22.12`
- 版本 17.21.0，Apache-2.0 协议
- 具体安装命令和配置项（Configuration、Troubleshooting 章节）本次摘录里没出现，请以仓库 README 的 Quick Start 为准
