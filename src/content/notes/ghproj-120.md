---
title: "Pretext：纯 TS 的文本测量与排版引擎"
description: "纯 TS 的文本测量与排版引擎 · chenglou/pretext · ⭐ 51k"
pubDate: "2026-04-04"
heroImage: "/images/notes/chenglou-pretext/cover.webp"
badge: "知识库"
tags: ["知识库", "游戏3D", "设计"]
---

> 💡 纯 TS 的文本测量与排版引擎

## 📦 项目信息

- 🔗 GitHub：[chenglou/pretext](https://github.com/chenglou/pretext)
- ⭐ 51k star
- 🏷️ 仓库标签：`canvas` `javascript` `line-breaking` `occlusion` `text-layout` `text-measurement` `typescript` `typography`
- 🌐 官网：https://chenglou.me/pretext/

## 📝 仓库简介

Fast, accurate & comprehensive text measurement & layout

## 🎯 有什么用

Pretext 是一个纯 JavaScript/TypeScript 的多行文本测量与排版引擎，可以脱离 DOM 独立计算文本高度与换行，适合做虚拟列表、聊天消息、瀑布流布局等需要预估文本尺寸的前端场景。

## 🧩 能解决什么

- 无需调用 `getBoundingClientRect`、`offsetHeight` 等 DOM 测量，就能算出段落高度和行数，避免触发浏览器重排
- 支持按固定宽度或逐行动态宽度排版，文本可以渲染到 DOM、Canvas 和 SVG
- 适用于长列表虚拟化、滚动位置重新锚定、无闪烁加载等场景，也能在没有浏览器的情况下做开发期校验，防止文本意外溢出
- 能算出最宽那行的宽度（shrink-wrap），可用于聊天气泡按内容紧凑定宽这类原本很难实现的需求

## 🚀 怎么部署

- 安装：运行 `npm install @chenglou/pretext`
- 使用：引入 `prepare` 和 `layout`，先调用 `prepare` 一次性测量文本，再在 resize 等场景反复调用 `layout`；相同文本和字体不要重复调用 `prepare`
- 运行 demos：`git clone` 仓库后执行 `bun install`，再执行 `bun start`，打开 http://localhost:3000/demos（Windows 用 `bun run start:windows`）
- 在线查看：见 chenglou.me/pretext；注意 demos 不打进 npm 包
