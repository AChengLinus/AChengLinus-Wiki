---
title: "Cinetic：让 AI 用代码做动画的 Skill"
description: "让 AI 用代码做动画的 Skill · Leonxlnx/cinetic · ⭐ 14k"
pubDate: "2026-12-26"
heroImage: "/images/notes/leonxlnx-cinetic/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "设计"]
---

> 💡 让 AI 用代码做动画的 Skill

## 📦 项目信息

- 🔗 GitHub：[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)
- ⭐ 14k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agent-skills` `claude-code` `claude-skills` `launch-video` `motion-design` `remotion`

## 📝 仓库简介

Cinematic launch films and motion design from code, directed by your coding agent.

## 🎯 有什么用

Cinetic Studio 是一个给编程 agent 用的动效设计 Skill：你给它一份需求（发布会、功能演示、产品更新或解说视频），它帮你写脚本、做动画、配音乐、检查导出，最后交付成片和可修改的源码。适合想用 AI 做产品短片、宣传片的开发者和设计人员。

## 🧩 能解决什么

- 发布会、feature demo、产品更新、科普解说这类短片，从脚本到成片一次做完，还能拿到代码继续改。
- 3.1 新增了把动态镜头放进文字、让文字沿路径弯曲的能力，还能用 `phrasing.html` 对着波形图逐词调整时间，让字幕和动效贴合配音。
- 官方给了 examples/jump、examples/launch、examples/loop 这类案例，改一个颜色变量就能看效果，方便学习怎么剪辑、怎么做出无缝循环。
- 没有参考片也能直接开始；有参考片的话可以告诉 agent 研究哪一段，它会比对本地文件里的节奏和运动，再制作原创画面。

## 🚀 怎么部署

- 本地版：把 `skills/cinetic-studio` 整个文件夹（保持文件夹名和内容不变）复制到 agent 的 skills 目录。
- 默认分支版：在终端跑 `npx skills add Leonxlnx/cinetic --skill cinetic-studio`。
- 插件方式：Codex CLI 跑 `codex plugin marketplace add Leonxlnx/cinetic` 和 `codex plugin add cinetic@cinetic`；Claude Code 里逐条执行 `/plugin marketplace add Leonxlnx/cinetic` 和 `/plugin install cinetic@cinetic`。
- 本地渲染依赖 Python 3.10+ 和带 libx264、ffprobe 的 FFmpeg，绘图、音频、审片工具要在项目的 Python 环境里装 `numpy scipy skia-python uharfbuzz opencv-python-headless`；要逐帧导出 Canvas 的话再加 Python Playwright 和本地 Chromium。详细步骤见 README 的 Install Studio 和 docs/studio.md。
