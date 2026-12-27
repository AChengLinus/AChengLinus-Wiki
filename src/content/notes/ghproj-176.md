---
title: "ai-job-search：基于 Claude Code 的 AI 求职工作流"
description: "基于 Claude Code 的 AI 求职工作流 · MadsLorentzen/ai-job-search · ⭐ 77k"
pubDate: "2026-07-11"
heroImage: "/images/notes/madslorentzen-ai-job-search/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "设计"]
---

> 💡 基于 Claude Code 的 AI 求职工作流

## 📦 项目信息

- 🔗 GitHub：[MadsLorentzen/ai-job-search](https://github.com/MadsLorentzen/ai-job-search)
- ⭐ 77k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`ai` `ai-agents` `career` `claude-code` `cover-letter` `cv` `interview-preparation` `job-application`

## 📝 仓库简介

The job search that runs on your machine. AI job application framework built on Claude Code: evaluate postings, tailor CVs, write cover letters, prep interviews. Fork it and own it.

## 🎯 有什么用

一套基于 Claude Code 的 AI 求职工作流：它把 Claude Code 变成覆盖全流程的求职助手。你只需填好自己的资料，然后让 Claude 帮你评估岗位、修改简历、写求职信并准备面试。适合想系统化、批量投递岗位的求职者。

## 🧩 能解决什么

- 从空白的个人资料开始，整理出可复用的候选人档案
- 抓取招聘信息、按匹配度给岗位排序和筛选
- 针对每个岗位定制 CV 和求职信，并检查 ATS 能否解析
- 按面试轮次准备，并追踪每次投递的结果

## 🚀 怎么部署

- 先准备：Claude Code（需订阅或 API 额度）、Python 3.10+、Bun、LaTeX（含 lualatex/xelatex），可选 `pip install pypdf`
- 按 README 的 Quick start 操作：Fork 仓库、填写个人资料，再依次运行 `/setup`、`/scrape`、`/rank`、`/apply`、`/interview`、`/outcome`
- 求职网站的搜索技能存放在 community-portals 中；你可以复制需要的目录，或运行 `/add-portal` 自建，LaTeX 依赖细节见 SETUP.md
