---
title: "DeepSeek-TUI：DeepSeek V4的编程 Agent"
description: "DeepSeek V4的编程 Agent · Hmbown/DeepSeek-TUI · ⭐ 41k"
pubDate: "2026-05-16"
heroImage: "/images/notes/hmbown-deepseek-tui/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "设计"]
---

> 💡 DeepSeek V4的编程 Agent

## 📦 项目信息

- 🔗 GitHub：[Hmbown/DeepSeek-TUI](https://github.com/Hmbown/DeepSeek-TUI)
- ⭐ 41k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agent-client-protocol` `agent-orchestration` `ai-agent` `ai-coding` `cli` `coding-agent` `deepseek` `developer-tools`
- 🌐 官网：https://codewhale.net/

## 📝 仓库简介

Open-source agent for terminal, web, and desktop. Contributions always welcome!

## 🎯 有什么用

Codewhale 是一个用 Rust 写的开源编程 Agent（README 里叫 Codewhale，仓库标签是 DeepSeek-TUI），可以在桌面应用或终端里使用。它不绑定模型，也支持把任务拆给多个 Agent 执行，适合想在自己电脑上、用可审查的代码来跑 AI 编程助手的开发者。

## 🧩 能解决什么

- 直接在终端或桌面里给 Agent 派任务，比如修测试、改文件并解释改动
- 支持 50+ 模型提供方和本地模型（Anthropic、OpenAI、DeepSeek、Ollama、vLLM 等），可用 `/model` 随时切换、`/model auto` 自动路由
- 改文件、跑命令前会要求批准，支持 `/undo` 回滚上一轮改动、`/restore` 还原到更早快照
- 用 `/receipts` 记录改过的文件、执行的命令、Web/MCP 调用和子 Agent 情况，方便复盘

## 🚀 怎么部署

- 桌面版：从 codewhale.net/install 下载 macOS（Apple silicon 或 Intel）或 Linux x64 的安装包；Windows 没有桌面版
- 终端版一键安装：`curl -fsSL https://codewhale.net/install.sh | sh`（macOS/Linux，装到 `~/.local/bin`）
- 其他方式：Windows 用 `winget install --id HunterBown.CodeWhale --exact --source winget`，或 `npm install -g codewhale`、`cargo install codewhale-cli --locked`
- 运行：在 git 仓库根目录执行 `codewhale`，用 `/connect` 接入账号、API Key 或本地模型，细节见 README 的 Quickstart 和 docs/INSTALL.md
