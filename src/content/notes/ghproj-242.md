---
title: "OpenRig：组织多个 Agent 的工具"
description: "组织多个 Agent 的工具 · mvschwarz/openrig · ⭐ 9.2k"
pubDate: "2026-10-17"
heroImage: "/images/notes/mvschwarz-openrig/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "设计"]
---

> 💡 组织多个 Agent 的工具

## 📦 项目信息

- 🔗 GitHub：[mvschwarz/openrig](https://github.com/mvschwarz/openrig)
- ⭐ 9.2k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agent-harness` `agent-orchestration` `agent-skills` `ai-coding` `claude-code` `cli` `codex-cli` `multi-agent`
- 🌐 官网：https://openrig.dev

## 📝 仓库简介

Build your own network of agents from Claude Code, Codex and Pi: persistent teams with roles, shared context and owned work.

## 🎯 有什么用

OpenRig 是开源的多 Agent 编排工具：把 Claude Code、Codex 等 AI 编程 Agent 组织成一个长期在线的团队，由主 Agent 协调专家分工并汇报结果，适合想在一台电脑上把 AI 编程助手变成团队来用的人。

## 🧩 能解决什么

- 把分散的终端会话组织成有档案、有上下文延续的 Agent 团队，避免每天重新解释背景
- 在同一个团队里混用 Claude Code 和 Codex，统一管理而不是分别开终端
- 通过 Studio 网页集中查看需要你回复的问题、权限提示、任务进展和团队产出，不用一直盯终端
- 适合长期在某个代码仓库上推进持续工作的场景，目标和交付过程会被记录成 mission

## 🚀 怎么部署

- 全局安装：`npm install -g @openrig/cli`
- 运行 `rig setup` 检查 Claude Code、Codex 是否安装并登录（Codex 用 `codex login`），然后 `rig up starter` 在当前目录启动示例团队，换目录加 `--cwd <folder>`
- 用 `rig daemon start` 启动后台服务，`rig ui open` 打开本机 Studio 页面；终端界面用 `rig tui`
- Studio 默认只监听本机，如需远程访问可走 SSH 端口转发或 Tailscale Serve；想让它开机自启可参考 README 里的 systemd、launchd 说明
