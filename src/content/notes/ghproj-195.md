---
title: "book-to-skill：把技术书变成Skill"
description: "把技术书变成Skill · virgiliojr94/book-to-skill · ⭐ 41k"
pubDate: "2026-08-01"
heroImage: "/images/notes/virgiliojr94-book-to-skill/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "效率工具"]
---

> 💡 把技术书变成Skill

## 📦 项目信息

- 🔗 GitHub：[virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill)
- ⭐ 41k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agent-skills` `ai-agents` `book-to-skill` `context-engineering` `document-processing` `edtech` `knowledge-base` `knowledge-management`

## 📝 仓库简介

Turn books and documents into structured, on-demand Agent Skills — ready to study, reference, and apply knowledge across AI agents.

## 🎯 有什么用

把技术书、文档文件夹或资料集合编译成统一结构的 Agent Skill（SKILL.md + 章节文件 + 词汇表等），供 GitHub Copilot CLI、Amp、Claude Code、Codex、Hermes Agent、OpenCode、OpenClaw 等宿主按需加载使用。

## 🧩 能解决什么

- 解决 Agent 面对 PDF 时要么幻觉要么说“没有相关内容”的问题
- 不用翻 PDF，直接输入 `/your-book-slug replication` 让 Agent 读取对应章节作答
- 生成结构化产物：`SKILL.md` 核心心智模型与章节索引、按需加载的 `chapters/ch01-*.md`、`glossary.md`、`patterns.md`
- 没有本地文件时，可通过 MCP 按书名/作者/ISBN/DOI 搜索并逐章转换成 Skill，无需在磁盘保留永久副本
- 支持 analyze-only、generate-from-analysis、update/fold-in 等转换流程，转换后可发布到 GitHub 供 `npx skills add` 安装

## 🚀 怎么部署

- 一行命令安装（跨 Agent Skills CLI）：`npx skills add virgiliojr94/book-to-skill`
- 手动克隆到宿主 skills 目录：`git clone https://github.com/virgiliojr94/book-to-skill.git ~/.claude/skills/book-to-skill`（Copilot CLI 用 `~/.copilot/skills/`，Amp/跨 Agent 用 `~/.agents/skills/`，Hermes 用 `${HERMES_HOME:-$HOME/.hermes}/skills/<category>/`，OpenClaw 用 `${OPENCLAW_STATE_DIR:-$HOME/.openclaw}/skills/`，OpenCode 用 `~/.agents/skills/`）
- 可选浏览器界面：使用仓库内 `ui/` 的本地 Web 版 Book-to-Skill Studio，上传书并审阅提取出的章节
- 可选 MCP 搜索模式：在宿主 Agent 中配置 `libgen-mcp` 等 MCP book provider，然后运行 `/book-to-skill search "Pro Git"`（未配置时该命令会引导安装配置）
