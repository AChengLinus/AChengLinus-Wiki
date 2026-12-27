---
title: "Planning-with-Files：AI Agent 持久化规划工具"
description: "AI Agent 持久化规划工具 · OthmanAdi/planning-with-files · ⭐ 29k"
pubDate: "2026-06-13"
heroImage: "/images/notes/othmanadi-planning-with-files/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "效率工具"]
---

> 💡 AI Agent 持久化规划工具

## 📦 项目信息

- 🔗 GitHub：[OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files)
- ⭐ 29k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agent-skills` `autonomous-agents` `claude` `claude-code` `claude-code-skills` `claude-skills` `codex` `coding-agent`
- 🌐 官网：https://planningwithfiles.tech/

## 📝 仓库简介

Planning with Files (PWF) is a Markdown planning skill for AI coding agents. Resume work after a context reset, keep parallel tasks separate and record what was tested. Works with Claude Code, Codex, Cursor, OpenCode, GitHub Copilot, Hermes Agent and Pi.

## 🎯 有什么用

一个给 AI 编程 Agent 用的开源规划 skill，让 Claude Code、Codex、Cursor 把目标、约束、决策和测试结果写进 Markdown 文件，避免长对话里忘记需求或计划跑偏。适合用 AI Agent 做多步骤编程、需要跨会话续接任务的人。

## 🧩 能解决什么

- 解决上下文漂移：对话变长后 Agent 忘记约束，`task_plan.md` 保存目标、约束和下一步。
- 解决计划漂移：新请求悄悄覆盖旧需求，`findings.md` 记录决策和理由，方便追问哪些要求仍然有效。
- 支持上下文重置、崩溃或交接后继续同一任务：目标、修正和测试结果存在三个 Markdown 文件里。
- 降低“说做完了但漏了需求”的风险：可选验证守卫会标出缺失、失败或过期的检查。

## 🚀 怎么部署

- 按 README 的 Quick Install 说明，把 `planning-with-files` skill 安装到 Claude Code、Codex 或 Cursor 中。
- 在项目里使用 `task_plan.md`、`findings.md`、`progress.md` 三个 Markdown 文件记录计划、发现和进度。
- 如需核对需求是否真的验证过，启用可选的 verification guard，参考 `skills/planning-with-files/verification.md`。
- 在支持的宿主上可配置 hooks，让选中的计划在对话中自动带回；具体步骤以 README 的安装和 reset/handoff 示例为准。
