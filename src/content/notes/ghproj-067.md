---
title: "skills：Claude skill"
description: "Claude skill · anthropics/skills · ⭐ 213k"
pubDate: "2026-01-02"
heroImage: "/images/notes/anthropics-skills/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 Claude skill

## 📦 项目信息

- 🔗 GitHub：[anthropics/skills](https://github.com/anthropics/skills)
- ⭐ 213k star
- 🏷️ 仓库标签：`agent-skills`

## 📝 仓库简介

Public repository for Agent Skills.

## 🎯 有什么用

这是 Anthropic 官方开源的 Claude Skills 示例仓库，里面是各种可直接参考或使用的 skill 文件夹（每个含 SKILL.md 指令与资源），适合想了解 skill 写法、或想给 Claude 补专项能力的开发者。

## 🧩 能解决什么

- 让 Claude 按固定流程完成特定任务，比如按公司品牌规范做文档、按组织工作流分析数据、自动化个人事务
- 提供创意设计、技术开发（如测试 Web 应用、生成 MCP server）、企业沟通等各类现成示例，可照抄或改造成自己的 skill
- docx/pdf/pptx/xlsx 这四个文档处理 skill 是 Claude 文档能力的底层实现，可作为复杂生产级 skill 的参考
- 附带 Agent Skills 规范和 skill 模板，方便从零搭一个自定义 skill

## 🚀 怎么部署

- 在 Claude Code 里把仓库注册成插件市场：`/plugin marketplace add anthropics/skills`
- 再安装插件包：`/plugin install document-skills@anthropic-agent-skills` 或 `/plugin install example-skills@anthropic-agent-skills`，装完后直接点名 skill 使用
- Claude.ai 付费版已内置这些示例 skill；自行上传自定义 skill 按官方「Using skills in Claude」文档操作
- 也可通过 Claude API 使用预置 skill 或上传自定义 skill，见 Skills API Quickstart
