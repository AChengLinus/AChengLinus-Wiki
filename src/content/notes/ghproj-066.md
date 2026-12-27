---
title: "vibe-kanban：AI 编码代理的编排平台"
description: "AI 编码代理的编排平台 · BloopAI/vibe-kanban · ⭐ 29k"
pubDate: "2026-01-02"
heroImage: "/images/notes/bloopai-vibe-kanban/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "效率工具"]
---

> 💡 AI 编码代理的编排平台

## 📦 项目信息

- 🔗 GitHub：[BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban)
- ⭐ 29k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agent` `ai-agents` `kanban` `management` `task-manager`
- 🌐 官网：https://www.vibekanban.com/

## 📝 仓库简介

Get 10X more out of Claude Code, Codex or any coding agent

## 🎯 有什么用

Vibe Kanban 是一个用于编排 AI 编码代理的工具：它让你用看板规划任务，再在工作区里让 AI 编码代理执行任务并审查代码改动。它适合需要同时使用多个编码代理（如 Claude Code、Codex、Gemini CLI 等）的开发者或团队。请注意：README 顶部已公告，项目正在停止维护（sunsetting）。

## 🧩 能解决什么

- 用看板管理规划和任务分配：创建、排序和指派任务，支持个人使用或团队协作。
- 为每个任务建立工作区，为代理提供独立分支、终端和开发服务器，使多个代理互不干扰地并行工作。
- 直接在看板里审查 diff、查看变更并写内联评论，把反馈发给代理，无需切换工具。
- 内置浏览器预览，带有 devtools、检查模式和移动设备模拟；还可用 AI 生成 PR 描述，在 GitHub 上审查并合并。

## 🚀 怎么部署

- 先完成你常用编码代理的登录认证，然后在终端运行 `npx vibe-kanban` 即可启动使用。
- 完整安装步骤和受支持的代理清单，见官方文档 https://vibekanban.com/docs 和文档中的 supported coding agents。
- 源码开发需要 Rust（最新稳定版）、Node.js ≥20 和 pnpm ≥8；安装依赖用 `pnpm i`，启动后端和前端用 `pnpm run dev`。
- 在 macOS 上可从源码构建：运行 `./local-build.sh`，再用 `cd npx-cli && node bin/cli.js` 测试；还支持自托管，具体见 self-hosting guide。
