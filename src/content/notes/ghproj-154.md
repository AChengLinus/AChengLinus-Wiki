---
title: "Headroom：AI 上下文压缩神器"
description: "AI 上下文压缩神器 · chopratejas/headroom · ⭐ 83k"
pubDate: "2026-06-06"
heroImage: "/images/notes/chopratejas-headroom/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "网络"]
---

> 💡 AI 上下文压缩神器

## 📦 项目信息

- 🔗 GitHub：[chopratejas/headroom](https://github.com/chopratejas/headroom)
- ⭐ 83k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agent` `ai` `anthropic` `claude-code` `compression` `context-engineering` `context-window` `cursor`
- 🌐 官网：https://docs.headroomlabs.ai/docs

## 📝 仓库简介

Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers. Library, proxy, MCP server.

## 🎯 有什么用

Headroom 是一个 AI 上下文压缩层，在提示词和工具输出送进 LLM 之前先做本地压缩：答案基本不变，但输入 token 更少。它适合调用 LLM 的应用开发者，以及运行 Claude Code、Codex、Cursor 等编程 agent 的人。

## 🧩 能解决什么

- 压缩工具输出、日志、RAG 片段、文件和对话历史；实测在四个 agent 场景下输入 token 少 21–57%，在重复 JSON 数组和日志行上减少 90% 以上，原文（如 FATAL 日志行）可逐字节保留。
- 不改代码也能给 Claude Code、Codex、Cursor、Copilot、Aider、OpenCode 等编程 agent 接入上下文压缩。
- 压缩可逆（CCR）：原始内容缓存在本地，按需取回；压缩全程在你本机运行，原文和文件内容不会被上传。
- 附带输出 token 削减、跨 agent 共享记忆去重，以及 `headroom learn` 从失败会话中提炼纠错并写入 `CLAUDE.local.md` 等文件。

## 🚀 怎么部署

- 在应用内以库调用：`pip install headroom-ai`（TypeScript 用 `npm install headroom-ai`），代码中 `from headroom import compress`，然后 `result = compress(messages, model="gpt-4o")`，不需要 API key，也不下载模型；如需完全离线，可设置 `HEADROOM_OFFLINE=1`。
- 以代理方式运行（零代码改动、支持任意语言）：`pip install "headroom-ai[proxy]"`，再 `headroom proxy --port 8787`。
- 包装编程 agent：`uv tool install --python 3.13 "headroom-ai[all]"`，再 `headroom wrap claude`（也支持 codex、cursor、aider 等），用 `headroom unwrap <tool>` 撤销。
- 其他方式：MCP 服务器提供 `headroom_compress`、`headroom_retrieve`、`headroom_stats`；更多细节见 README 的 Quickstart 与 docs.headroomlabs.ai 文档。
