---
title: "agency-agents：AI代理事务所"
description: "AI代理事务所 · msitarzewski/agency-agents · ⭐ 178k"
pubDate: "2026-03-21"
heroImage: "/images/notes/msitarzewski-agency-agents/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "游戏3D", "网络"]
---

> 💡 AI代理事务所

## 📦 项目信息

- 🔗 GitHub：[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)
- ⭐ 178k star ｜ ⚖️ MIT

## 📝 仓库简介

A complete AI agency at your fingertips - From frontend wizards to Reddit community ninjas, from whimsy injectors to reality checkers. Each agent is a specialized expert with personality, processes, and proven deliverables.

## 🎯 有什么用

这是一个 AI 代理（Agent）角色集合库，包含前端、UI 设计、安全、社区运营等各类有性格、有工作流、有交付物的专家型代理，适合用 Claude Code、Cursor 等工具做开发的个人和团队按需调用。

## 🧩 能解决什么

- 让通用 AI 变成有明确分工和专业领域的“虚拟员工”，而不再只是泛用提示词模板
- 提供可直接使用的代理文件，每个文件含身份设定、核心任务与工作流、代码示例和成功指标
- 支持按部门或单个代理装配不同规模的团队，例如只安装 engineering、security，或指定 frontend-developer、ui-designer
- 可把同一套代理转换后用在 Claude Code、Cursor、Codex、Gemini CLI、Copilot、Aider、Windsurf 等十余种工具里

## 🚀 怎么部署

- 最省事：下载桌面端应用（macOS/Linux/Windows），在界面里一键浏览并安装到 Claude Code、Cursor 等工具；Mac 上可用 `brew install --cask msitarzewski/agency-agents/agency-agents`
- Claude Code 用户直接跑 `./scripts/install.sh --tool claude-code`，或手动 `cp engineering/*.md ~/.claude/agents/`
- 其他工具：先执行 `./scripts/convert.sh` 生成集成文件，再 `./scripts/install.sh` 交互安装，或加 `--tool cursor`、`--tool gemini-cli` 等指定目标
- 想只装需要的团队可用 `./scripts/install.sh --tool claude-code --division engineering,security`、`--agent frontend-developer,ui-designer` 或 `--agents-file team.txt`；`--list teams` 可查看团队和代理数量，`--dry-run` 可先试运行
