---
title: "Impeccable：提升 AI 前端设计的skill"
description: "提升 AI 前端设计的skill · pbakaus/impeccable · ⭐ 131k"
pubDate: "2026-10-11"
heroImage: "/images/notes/pbakaus-impeccable/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "设计", "编程工具"]
---

> 💡 提升 AI 前端设计的skill

## 📦 项目信息

- 🔗 GitHub：[pbakaus/impeccable](https://github.com/pbakaus/impeccable)
- ⭐ 131k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agent-skills` `ai` `anti-slop` `design` `slop`
- 🌐 官网：https://impeccable.style

## 📝 仓库简介

The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop before it ships.

## 🎯 有什么用

Impeccable 是一个给 AI 编程工具用的前端设计 skill：装进 agent 后，它能按你的指令直接修改现有界面，并用 critique、audit 检查设计质量，还能通过 63 条规则识别 AI 生成的“模板感”设计。适合用 Claude Code、Codex CLI、Cursor 这类工具做前端页面，希望减少“一眼 AI 味”、提升成品品味的人。

## 🧩 能解决什么

- 解决 AI 默认生成同一套样式的问题：Inter 字体、蓝紫渐变、卡片套卡片，以及橙色背景配灰字等固定模板
- 明确表达修改要求（如“更有冲击力”“更安静”），用 `bolder`、`quieter`、`distill` 等 24 个命令替代含糊的“让它好看点”，并精确指定要改的元素
- 提供带评分的评审：`critique` 按可用性原则给设计打分并排序修改优先级，`audit` 按 P0 到 P3 检查无障碍、性能、主题和响应式问题
- 能用本地规则检查设计问题：63 条确定性规则、不调用 LLM，能标出固定模板感，以及内边距过紧、标题层级跳跃等质量问题
- 适合在已有页面上迭代优化；也能从零开始建页面，但不如已有界面效果好

## 🚀 怎么部署

- 在项目根目录执行 `npx impeccable install`，它会为你的编码工具安装 skill，无需账号
- 重新加载编码工具，然后在 agent 中运行 `/impeccable init`（Codex 里用 `$impeccable init`）；它读完代码后会生成 `PRODUCT.md`
- 之后用「命令 + 目标」的方式调用，例如 `/impeccable critique the pricing cards`；需要把现有视觉规范整理出来时运行 `/impeccable document`
- 在 Codex 中改以 `/skills` 或 `$impeccable` 调用；完整文档见 impeccable.style/docs
