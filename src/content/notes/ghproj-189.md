---
title: "Hallmark：反 AI 味设计 Skill"
description: "反 AI 味设计 Skill · Nutlope/hallmark · ⭐ 73k"
pubDate: "2026-07-25"
heroImage: "/images/notes/nutlope-hallmark/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "设计"]
---

> 💡 反 AI 味设计 Skill

## 📦 项目信息

- 🔗 GitHub：[Nutlope/hallmark](https://github.com/Nutlope/hallmark)
- ⭐ 73k star ｜ ⚖️ MIT
- 🌐 官网：https://www.usehallmark.com/

## 📝 仓库简介

Anti-AI-slop design skill for Claude Code, Cursor, and Codex.

## 🎯 有什么用

Hallmark 是一个给 Claude Code、Codex、Cursor、OpenCode 用的设计 Skill，专门避免生成带有 AI 味、看起来像由 AI 生成的网页，并内置 50 套主题。适合需要让 AI 生成界面更接近真实设计稿的前端、产品与设计团队。

## 🧩 能解决什么

- 消除常见 AI 生成网页的痕迹：每个标题上方都加小标签、把关键字放大写成全大写、页面只有空框架或纯照片、首屏内容错位、每页底部都塞订阅表单、提交表单后不真正发送却显示感谢页等
- 按页面用途搭建结构，而非套模板：预约页能预约、商店能卖货、通讯能订阅
- 用真实素材而非编造内容：支持 755 张开放授权照片并提供署名，也可直接对真实产品截图（URL、dev server 或应用）
- 自带质量检查：楼层门槛检查（对比度、焦点、减少动效、编造事实等）加上 50 套主题中的材料与浏览器渲染检查，还能用 `/hallmark audit <path>` 做审计、用 `/hallmark redesign <path>` 保留内容和逻辑做改版

## 🚀 怎么部署

- 本仓库未在 README 中给出安装命令，实际以它作为 Claude Code 等 AI 编程工具的 Skill 使用，具体安装步骤请以仓库 README 为准
- 安装后，在项目里通过 `scripts/theme.mjs` 抽主题（`theme.mjs deal` 抽 3 套主题，`draw` 抽页面结构），再用 `scripts/sloplint.mjs --render` 在 8 种宽度下检查页面
- 改版与审计命令：`/hallmark redesign <path>`、`/hallmark audit <path>
- 页面产出为自包含的 HTML 和 CSS，CSS 开头会注释记录本次设计决策
