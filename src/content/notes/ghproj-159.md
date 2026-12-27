---
title: "Career-Ops：AI驱动的求职系统"
description: "AI驱动的求职系统 · santifer/career-ops · ⭐ 91k"
pubDate: "2026-06-13"
heroImage: "/images/notes/santifer-career-ops/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "系统工具"]
---

> 💡 AI驱动的求职系统

## 📦 项目信息

- 🔗 GitHub：[santifer/career-ops](https://github.com/santifer/career-ops)
- ⭐ 91k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agent-skills` `ai-agent` `ai-job-search` `ats` `career-ops` `claude-code` `claude-code-plugin` `claude-plugin`
- 🌐 官网：https://career-ops.org

## 📝 仓库简介

Open-source AI job search agent and job finder with a shared map of who's hiring: millions of job postings from tens of thousands of companies. Scores each job 1-5 against your CV, tailors an ATS-friendly resume and cover letter, preps interviews and tracks applications. You press Submit. Runs locally in Claude Code, Codex and other AI CLIs.

## 🎯 有什么用

Career-Ops 是一个开源、AI 驱动的求职代理（AI job search agent），通过扫描脚本把职位送到你面前，减少 agent 自己上网搜索的 token 消耗。

## 🧩 能解决什么

- 自动化求职搜索：职位通过 scan 脚本推送给用户，而不是让 agent 在网页上逐个查找
- 省 token：减少 agent 联网检索带来的 token 消耗
- 保护隐私：CV 永远不会发送到 Map，工具内没有账号与分析追踪
- 开源协作：可在社区中与其他求职者对比、修复各自的配置

## 🚀 怎么部署

- 按 README 的 Quick Start 安装 career-ops，并在首次扫描询问时选择同意
- 安装会从 npm 下载依赖包，并为 Playwright 下载浏览器
- 可直接在浏览器中使用 Map（career-ops.org/map），Web 应用会向 GitHub 查询是否有新版本
- 在开发模式下运行 Next.js 时，也会向 npm 检查自身的最新版本
