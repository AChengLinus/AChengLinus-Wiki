---
title: "Anatomy：生成交互式技术图解的 Skill"
description: "生成交互式技术图解的 Skill · wheresryan22/anatomy · ⭐ 33k"
pubDate: "2026-10-17"
heroImage: "/images/notes/wheresryan22-anatomy/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "设计", "游戏3D"]
---

> 💡 生成交互式技术图解的 Skill

## 📦 项目信息

- 🔗 GitHub：[wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)
- ⭐ 33k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agent-skill` `open-source` `svg` `vizualization`
- 🌐 官网：https://skills.wheresryan.sh/anatomy

## 📝 仓库简介

An agent skill for creating detailed, interactive isometric illustrations of real-world machines and complex systems. Generates polished SVGs with optional WebGL shaders and 3D effects.

## 🎯 有什么用

Anatomy 是一个 Claude Skill，把抽象的技术概念做成真正能动的交互式等距图解：用几十个带阴影的小零件拼出一个实物，再配上标题、提示和实时读数。适合需要向别人讲清技术原理的开发者、技术写作者和设计人员。

## 🧩 能解决什么

- 解释难以用文字讲清的概念，比如用密码锁比喻缓存键，用龙门绘图仪比喻多画布共用一个 GPU 上下文。
- 生成带交互的技术示意图，支持鼠标悬停、键盘操作下平稳移动，数字读数与驱动零件的模型一致。
- 输出 SVG、WebGL 和 3D 形式，3D 模式仍处于 beta，可用于教学演示、文档配图和视频展示。
- 让 AI 自己检查图解质量，通过放大每个接合处，验证悬停拆解、装配过程中的零件不会互相穿透。

## 🚀 怎么部署

- 用 `npx skills add wheresryan22/anatomy -g` 安装，CLI 会询问要配置哪些 agent（Claude Code、Antigravity、OpenCode、Codex、MiniMax Code），也可以加 `-a claude-code` 这类参数跳过提问。
- 安装后在 Claude Code 等工具里调用，例如 `/anatomy explain how a token bucket rate limiter works, interactive`；Codex 里改用 `$anatomy`。
- 不需要 API key，也不用 `npm install`，只依赖 Node 内置模块，但要求 Node ≥ 20.10。
- 其他安装细节以 README 的 Quick Start 为准。
