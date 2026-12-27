---
title: "MiniMax-H3：MiniMax 开源的全模态音视频生成模型"
description: "MiniMax 开源的全模态音视频生成模型 · MiniMax-AI/MiniMax-H3 · ⭐ 13k"
pubDate: "2026-08-08"
heroImage: "/images/notes/minimax-ai-minimax-h3/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "音视频"]
---

> 💡 MiniMax 开源的全模态音视频生成模型

## 📦 项目信息

- 🔗 GitHub：[MiniMax-AI/MiniMax-H3](https://github.com/MiniMax-AI/MiniMax-H3)
- ⭐ 13k star

## 🎯 有什么用

MiniMax-H3 是 MiniMax 开源的全模态音视频生成模型：能联合理解文本、图像、视频和音频，并生成最高 2K、最长 15 秒且带原生立体声的视频。适合做视频创作、营销广告、动画短片，以及接 API 的开发者和需要本地/在线生成内容的团队。

## 🧩 能解决什么

- 生成带原生立体声的视频，最高 2K 分辨率、最长 15 秒，省去后期配音和音画对齐
- 统一理解文本、图像、视频、音频混合输入的多模态上下文，支持文生视频、关键帧和全参考（Ref2VA）等模式
- 提供提示词写作 Skill，帮用户写出高质量生成提示词，兼容 Claude Code、Cursor、Codex 等通用 Agent
- 通过官方 API 或 Web/桌面端直接使用，无需自己搭环境

## 🚀 怎么部署

- 通过官方在线 API 调用：Global 用 platform.minimax.io，国内用 platform.minimaxi.com
- 通过 WebApp/桌面端直接上手：hailuoai.video / hailuoai.com，桌面端为 hub.minimax.io / hub.minimaxi.com
- 安装提示词 Skill：`npx skills add https://github.com/MiniMax-AI/MiniMax-H3 --skill h3-prompt-writing`
- 模型权重在 Hugging Face（MiniMaxAI/MiniMax-H3）和 ModelScope 提供；其余八套风格化 Skill 依赖 MiniMax Hub 画布工作流，暂不适配通用 Agent，具体运行方式请以 README 的 Quick Start 为准
