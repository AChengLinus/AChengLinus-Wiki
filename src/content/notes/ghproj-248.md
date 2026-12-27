---
title: "AI Pose Gallery 中文版：AI姿势参考图库"
description: "AI姿势参考图库 · anhao/ai-pose-gallery-zh · ⭐ 11k"
pubDate: "2026-10-31"
heroImage: "/images/notes/anhao-ai-pose-gallery-zh/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "设计"]
---

> 💡 AI姿势参考图库

## 📦 项目信息

- 🔗 GitHub：[anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh)
- ⭐ 11k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`ai-art` `character-design` `character-reference` `character-sheet` `chinese` `cloudflare-pages` `cloudflare-workers` `comfyui`
- 🌐 官网：https://ai-pose-gallery.anhao.app

## 📝 仓库简介

Open-source AI Character Reference Workbench & ComfyUI Plugin — 4-in-1 gallery with 1,000 Original Character Sheets (3-view + outfit breakdown), Pose (Depth), Costume & Portrait + GPT Image, Gemini, Qwen, Doubao, PixAI & ComfyUI Studio (中文 / EN / ไทย)

## 🎯 有什么用

这是一个把姿势、服装、人像、原创角色卡四类 AI 绘画参考图库整合到一起的中文工作台，共 7,162 条参考、14,022 张本地高清图，支持中英泰三语，适合画师、AI 绘图创作者和 ComfyUI 用户找参考、拼提示词。

## 🧩 能解决什么

- 原站元数据全是日文、分散在三个站点，这里做了三站合一和全量中文化，检索和浏览更方便。
- 用「AI 角色合成台」自由组合 人像、服装、姿势，或者采用角色卡加姿势的模式，自动组装纯中文结构化提示词，12 种画风预设一键切换。
- 姿势库可在素体白模与深度图（Depth）之间一键切换，深度图可直接接 ControlNet Depth。
- 提供零安装 Remote MCP 端点，Codex、Claude Code、Cursor 等外部 AI Agent 填一行 URL 就能检索全站资产、组 Prompt，不用克隆 6.8 GB 图库。

## 🚀 怎么部署

- 最省事的是直接用在线演示 `https://ai-pose-gallery.anhao.app/`，或连接 Remote MCP 端点 `https://ai-pose-gallery.anhao.app/mcp`。
- 想本地跑完整图库：克隆仓库后按 README 的启动说明运行，支持纯离线浏览与静态托管。
- 要在 ComfyUI 里用，直接 `git clone` 到 `ComfyUI/custom_nodes/`，即可获得姿势、服装、人像、三合一角色配方四个自定义节点和中文选图弹窗。
- 合成台可对接 Google Gemini、OpenAI GPT Image、阿里云百炼、火山方舟以及本地 ComfyUI，API Key 等配置细节请看 README 对应章节。
