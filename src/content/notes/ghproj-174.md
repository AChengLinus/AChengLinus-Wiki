---
title: "AI Berkshire：AI 时代的价值投资研究框架"
description: "AI 时代的价值投资研究框架 · xbtlin/ai-berkshire · ⭐ 18k"
pubDate: "2026-07-04"
heroImage: "/images/notes/xbtlin-ai-berkshire/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具"]
---

> 💡 AI 时代的价值投资研究框架

## 📦 项目信息

- 🔗 GitHub：[xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire)
- ⭐ 18k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`ai` `ai-agent` `anthropic` `berkshire-hathaway` `charlie-munger` `china-stock` `claude` `claude-code`
- 🌐 官网：https://xbtlin.github.io/ai-berkshire/

## 📝 仓库简介

AI 时代的伯克希尔：支持 Claude Code / Codex / WorkBuddy 的价值投资研究框架。巴菲特·芒格·段永平·李录四大师方法论 + 多Agent并行研究。 | AI-era Berkshire: a value investing research framework for Claude Code / Codex / WorkBuddy. 4 masters' methodologies + multi-agent adversarial analysis.

## 🎯 有什么用

AI Berkshire 是一套可在 Claude Code、Codex 和 WorkBuddy 中使用的投资研究 Skill 合集，它将巴菲特、芒格、段永平、李录四位价值投资大师的方法论系统化、结构化，通过 AI Agent 实现专业级投资研究。一个人 + AI Agent = 一个投研团队。

## 🧩 能解决什么

- 把四位价值投资大师的方法论结构化、可复用，变成 AI Agent 可执行的投研 Skill。
- 提供深度研究、团队研究、管理层深挖、私有公司研究、公司系列研究等固定研究流程（如 `/investment-research 腾讯`、`/investment-team 美团`、`/management-deep-dive 王兴 美团`）。
- 支持财报分析场景（如 `/earnings-review 腾讯 2025Q4`）。
- 附带互动财报课程与成品报告阅读站，便于系统学习与查阅历史研究成果。

## 🚀 怎么部署

- 先安装 AI 客户端：Claude Code 用 `npm install -g @anthropic-ai/claude-code`；Codex 用 `npm install -g @openai/codex` 或 `curl -fsSL https://chatgpt.com/codex/install.sh | sh`，用 `codex --version` 验证。
- 克隆仓库：`git clone https://github.com/xbtlin/ai-berkshire.git` 并 `cd ai-berkshire`。
- Claude Code 用户执行 `./scripts/install-claude-commands.sh`（Windows 用 `.\scripts\install-claude-commands.bat`）把 skills 复制到全局 commands 目录。
- Codex 用户执行 `./scripts/install-codex-skills.sh` 安装到 `~/.codex/skills`，可选执行 `./scripts/install-codex-prompts.sh` 安装 slash prompts；之后在客户端中直接调用 `/investment-research 腾讯` 等命令。
