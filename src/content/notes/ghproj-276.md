---
title: "Context Mode：编程 Agent 的上下文管理插件"
description: "编程 Agent 的上下文管理插件 · mksglu/context-mode · ⭐ 45k"
pubDate: "2026-12-19"
heroImage: "/images/notes/mksglu-context-mode/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "数据"]
---

> 💡 编程 Agent 的上下文管理插件

## 📦 项目信息

- 🔗 GitHub：[mksglu/context-mode](https://github.com/mksglu/context-mode)
- ⭐ 45k star
- 🏷️ 仓库标签：`antigravity` `claude` `claude-code` `claude-code-hooks` `claude-code-plugins` `claude-code-skill` `codex` `codex-cli`
- 🌐 官网：https://contextmode.ai/engine

## 📝 仓库简介

Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and 4 more agents. Zero telemetry.

## 🎯 有什么用

Context Mode 是一个免费、本地运行的编程 Agent 上下文管理插件，支持 11 种编程 Agent；它把工具输出和搜索放进行本地 SQLite 索引，只把 Agent 需要的部分返回上下文窗口。适合想节省 token、又在意数据留在自己机器上的开发者。

## 🧩 能解决什么

- 大幅压缩上下文占用：在 36 条原始输出 ≥10KB 的基准测试中，返回内容的中位数比原始输出小 99.4%。
- 避免上下文被截断或丢失：完整输出存进 `~/.context-mode` 下的 `context.db`，Agent 按需检索。
- 适合读大文件、跑命令、抓网页后需要筛选结果的场景，替代把全部原始输出塞进上下文。
- 隐私与离线使用：零遥测、数据只存本机，装好后可离线跑沙箱、索引和搜索。
- Code Mode：让 Agent 写小脚本处理数据，只把脚本打印的结果送进上下文。

## 🚀 怎么部署

- 这是 npm 包 `context-mode`，按 README 的 Install 说明选择自己用的 Agent（共支持 11 种）。
- Agent 安装时按 README 指引阅读 `install.md`。
- README 摘录在安装部分被截断，具体安装命令请以仓库的 Install / Quick Start 为准。
