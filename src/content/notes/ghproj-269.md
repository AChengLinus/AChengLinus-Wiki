---
title: "FreeHand：微软的极简 harness"
description: "微软的极简 harness · microsoft/FreeHand · ⭐ 15k"
pubDate: "2026-12-12"
heroImage: "/images/notes/microsoft-freehand/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "数据"]
---

> 💡 微软的极简 harness

## 📦 项目信息

- 🔗 GitHub：[microsoft/FreeHand](https://github.com/microsoft/FreeHand)
- ⭐ 15k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agent-harness` `agentopt` `ai-agents` `cli` `coding-agent` `llm-agents` `terminal-agent`
- 🌐 官网：https://microsoft.github.io/FreeHand/

## 📝 仓库简介

The bitter lesson, applied to agent harnesses: preset workflows help weaker models but hold frontier ones back. Freehand keeps only one bash tool, a ~200-word prompt, a context the model manages itself, and a meter for context, cost and time, and leaves the rest to the model.

## 🎯 有什么用

FreeHand 是微软的极简 agent harness：给模型约 200 词的运行时说明，只提供一个 `bash` 工具，并把上下文控制权交给模型，适合使用前沿模型做代码任务的开发者。

## 🧩 能解决什么

- 替代传统的重型 harness，在前沿模型上取得更高分数、更低成本和更快的平均耗时
- 通过 `bash` 工具，让模型在一个轻量的运行时环境中控制任务与上下文
- 与 Codex、Claude Code、Gemini CLI、OpenCode 等 harness 对比选型时有实际基准数据
- 支持在终端、网页界面和桌面 App 中使用，并可在 macOS、Linux 和 Windows（预览）中运行

## 🚀 怎么部署

- macOS/Linux 可用安装脚本：`curl -LsSf https://raw.githubusercontent.com/microsoft/FreeHand/main/install.sh | sh`
- 或者从 PyPI 安装（需要 Python 3.10+）：`pip install freehand-ai` 或 `uv tool install freehand-ai`
- Windows 原生支持为预览版：安装 x64 桌面 App，或安装 Git for Windows 与 uv 后运行 `uv tool install --python 3.12 freehand-ai`，再用 `freehand doctor` 检查
- 安装后先执行 `freehand login`，详细步骤见 README 的 Quick start；注意它没有沙箱，因此运行不可信代码时请使用容器或虚拟机
