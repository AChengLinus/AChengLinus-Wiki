---
title: "beads：编程智能体的记忆工具"
description: "编程智能体的记忆工具 · gastownhall/beads · ⭐ 30k"
pubDate: "2026-02-08"
heroImage: "/images/notes/gastownhall-beads/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具"]
---

> 💡 编程智能体的记忆工具

## 📦 项目信息

- 🔗 GitHub：[gastownhall/beads](https://github.com/gastownhall/beads)
- ⭐ 30k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agents` `claude-code` `coding`
- 🌐 官网：https://beads.gascity.com

## 📝 仓库简介

Beads - A memory upgrade for your coding agent.

## 🎯 有什么用

Beads（bd）是给编程智能体用的持久化记忆和任务追踪工具，用依赖感知的图结构替代杂乱的 Markdown 计划。适合需要处理长周期任务、多智能体协作的开发者和使用 Claude Code、Codex 等工具的团队。

## 🧩 能解决什么

- 用依赖图管理任务：`bd ready` 列出可领任务，`bd update <id> --claim` 原子认领，`bd close` 关闭后自动释放下游阻塞
- 多智能体、多分支协作不冲突：基于哈希的 ID（如 `bd-a1b2`），配合 Dolt 的版本化 SQL、单元格级合并和原生分支
- 长任务不丢上下文：`bd remember` 存项目记忆、`bd prime` 注入工作流上下文，旧任务可由 compaction 语义压缩节省上下文窗口
- 数据可同步：通过 `bd dolt push / pull` 在多台机器、多个智能体之间同步，另外支持消息线程和图链接（relates-to、duplicates、supersedes 等）

## 🚀 怎么部署

- 一次性安装 CLI：`brew install beads`（npm、PyPI 也有对应包），不需要把仓库克隆进你的项目
- 进入你的项目初始化：`cd your-project && bd init`，默认会更新 `AGENTS.md` 并安装 Claude Code、Codex、Cursor 集成
- 按所用智能体补充配置：`bd setup codex`、`bd setup claude`、`bd setup factory`、`bd setup cursor` 等，`bd setup --list` 可查看全部
- 未覆盖的智能体可运行 `bd onboard`，把打印的片段粘进智能体读取的指令文件；不想提交文件用 `bd init --stealth`，开源贡献者用 `bd init --contributor`
