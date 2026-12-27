---
title: "browser-use：AI控制浏览器"
description: "AI控制浏览器 · browser-use/browser-use · ⭐ 124k"
pubDate: "2025-02-09"
heroImage: "/images/notes/browser-use-browser-use/cover.webp"
badge: "知识库"
tags: ["知识库", "网络", "AI", "编程工具"]
---

> 💡 AI控制浏览器

## 📦 项目信息

- 🔗 GitHub：[browser-use/browser-use](https://github.com/browser-use/browser-use)
- ⭐ 124k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`ai-agents` `ai-tools` `browser-agent` `browser-automation` `browser-infrastructure` `browser-use` `cdp` `cloud-browser`
- 🌐 官网：https://browser-use.com

## 📝 仓库简介

Stealth browser infrastructure for AI agents.

## 🎯 有什么用

Browser Use 是一个开源浏览器代理：给它一个任务，模型就在真实 Chrome 里写 Python（持久 REPL + browser-harness 辅助函数）动手完成，通过 Chrome DevTools Protocol 操控浏览器。适合想让 AI 自动上网办事的开发者，也能直接跑在本地或 Browser Use 云端，MIT 许可。

## 🧩 能解决什么

- 让 AI 代理自动完成网页操作，比如查空位、选日期时间、处理验证码、预约驾照考试等
- 把网页导航做成人类式的点击和填写，而不是只靠 API 或爬虫
- 需要通过 CDP 直接控制浏览器、复用同一个 REPL 会话执行多步任务的场景
- 想让代理跑在带反检测、验证码和住宅代理的云端浏览器上，或自己本地跑都行

## 🚀 怎么部署

- 用 Python 库在本地跑开源代理：README 提到装的时候要精确锁版本，如 `browser-use==1.0.12`，不要用 `>=`
- 三条路径可选：全托管云 Agent、CLI、Python 库；后两者既能跑云端浏览器也能驱动本地浏览器
- 用 CLI 时可以发反馈，例如 `browser-use feedback "kind: integration_report ..."`
- 详细安装和其他入口看 README 的 Quickstart 与 `docs.browser-use.com`
