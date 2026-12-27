---
title: "Agent-Reach：给 Agent 一键装上互联网能力"
description: "给 Agent 一键装上互联网能力 · Panniantong/Agent-Reach · ⭐ 125k"
pubDate: "2026-06-27"
heroImage: "/images/notes/panniantong-agent-reach/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "数据"]
---

> 💡 给 Agent 一键装上互联网能力

## 📦 项目信息

- 🔗 GitHub：[Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)
- ⭐ 125k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agent-infrastructure` `ai-agent` `ai-search` `automation` `bilibili` `claude-code` `cli` `cursor`
- 🌐 官网：https://agent-reach.ai

## 📝 仓库简介

Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — one CLI, zero API fees.

## 🎯 有什么用

Agent Reach 是一个 MIT 开源的本地工具，可以给 Claude Code、Codex、Cursor、OpenClaw、WorkBuddy 等 Agent 一键装上“互联网能力”，让 AI 真正读懂小红书、B站、YouTube、Reddit 等内容，而不只是搜个标题；它适合用本机 Agent、并且不介意自己登录平台账号的用户。

## 🧩 能解决什么

- 读取需要登录才能看全的内容，如小红书笔记与评论、职场招聘 JD、社交平台动态
- 抓取 B站、YouTube 字幕，以及 YouTube 视频、小宇宙播客的语音转文字，提取视频或播客里的干货
- 覆盖通用搜索搜不全的中文社区和垂直站点，如小红书、B站、V2EX、雪球
- 返回干净的结构化信息，如雪球行情、V2EX 帖子与完整回复、GitHub 仓库和 Issue 讨论
- 接好后直接用大白话提问，例如搜小红书避坑评价、总结视频字幕、在 Reddit 和 V2EX 做优缺点对比

## 🚀 怎么部署

- 免费开源版：把这一句话直接发给你的 Agent（安装和升级都用它）：`帮我安装 Agent Reach：https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md`
- 本地安装需要 Python 3.10+，覆盖 14 个渠道；登录态只留在本机，不上传，也不读密码库
- 也可以用官方云端版（免安装，网页或手机端可用）：支持远程 MCP 的 Agent 直接按 `https://agent-reach.ai/llms.txt` 完成配置；ChatGPT、Claude 网页或 App 在“连接器”设置中手动添加 `https://agent-reach.ai/mcp/` 并完成 OAuth 授权
- 更详细的安装步骤见 README 的“免费本地安装”章节
