---
title: "Astryx：Agent 友好的设计系统"
description: "Agent 友好的设计系统 · meta/astryx · ⭐ 38k"
pubDate: "2026-11-14"
heroImage: "/images/notes/meta-astryx/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "设计", "系统工具"]
---

> 💡 Agent 友好的设计系统

## 📦 项目信息

- 🔗 GitHub：[meta/astryx](https://github.com/meta/astryx)
- ⭐ 38k star ｜ ⚖️ MIT
- 🌐 官网：http://astryx.atmeta.com

## 📝 仓库简介

An open source design system that's fully customizable and agent ready

## 🎯 有什么用

Astryx 是 Meta 开源的 React 设计系统（目前 Beta），包含 150+ 无障碍组件、主题系统和 CLI。它基于 React 19 与 StyleX，兼顾人写代码和 AI 助手协作的场景，适合需要品牌定制、希望不被样式方案绑死的团队。

## 🧩 能解决什么

- 需要一套现成组件库却不想被包装层锁死：组件导出底层构件，`swizzle` 还能把源码直接搬进项目自行维护
- 已有 Tailwind、CSS Modules 或普通 CSS：用 `className` 覆盖样式，不必迁就 StyleX，主题只是 CSS 自定义属性覆盖
- 人和 AI 助手用同一套工具：`init` 会把 Astryx 使用指南写进 `AGENTS.md`/`CLAUDE.md`，文档与 CLI 统一参考
- 需要开箱即用的品牌皮肤与暗色模式：提供七套现成主题（neutral、butter、chocolate、matcha、stone、gothic、y2k）及模板
- 组件缺少文档或样例时：CLI 提供组件文档、模板、脚手架和 codemod

## 🚀 怎么部署

- 安装依赖：`npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex`，并 `npm install -D @astryxdesign/cli`（pnpm/yarn 有对应命令）
- 运行 `npx @astryxdesign/cli init`：按提示配置样式和主题，并生成 `AGENTS.md`/`CLAUDE.md` 指南
- 可选全局安装 `npm i -g @astryxdesign/cli`，让 CLI 在任何目录可用
- 接入方式只是引入几段 CSS 和一个主题 Provider，无需 build 插件或 PostCSS/Babel 配置；Next.js、Tailwind、Vite、CDN 的完整步骤见 `packages/core/README.md#quick-start`
