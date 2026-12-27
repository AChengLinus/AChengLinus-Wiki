---
title: "OmniRoute：免费 AI 网关与多模型路由代理"
description: "免费 AI 网关与多模型路由代理 · diegosouzapw/OmniRoute · ⭐ 97k"
pubDate: "2026-07-25"
heroImage: "/images/notes/diegosouzapw-omniroute/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "网络"]
---

> 💡 免费 AI 网关与多模型路由代理

## 📦 项目信息

- 🔗 GitHub：[diegosouzapw/OmniRoute](https://github.com/diegosouzapw/OmniRoute)
- ⭐ 97k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`a2a` `ai-agents` `ai-gateway` `anthropic` `claude` `claude-code` `cline` `codex`
- 🌐 官网：https://omniroute.online

## 📝 仓库简介

~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models. One OpenAI-compatible endpoint. Smart routing, quota-aware fallback, caching, token compression, encrypted keys. Free and open source (MIT). Works with Claude Code, Codex, Cursor, Cline and Copilot.

## 🎯 有什么用

OmniRoute 是一个开源 AI 网关/多模型路由代理：一个 /v1 端点后面接上各家的免费额度和你自己的付费 key，用户发请求时它自动选路、遇到限额自动切下一家。适合用 Claude Code、Codex、Cursor、Cline、Copilot 这类工具、想少花钱或不中断干活的开发者。

## 🧩 能解决什么

- 把多家 AI 提供商的免费额度和自己已有的账号集中到一个 OpenAI 风格端点，不用逐个配置、逐个切换。
- 某个提供商的额度用完后自动切换到下一个，降低写代码时被 rate limit 打断的风险。
- 记录各家配额剩余情况（README 提到 /dashboard/free-tiers 页面），配合提示词压缩（RTK + Caveman，README 称可省 15–95% token）让每份额度更耐用。
- 也支持接入自己的付费 key 和自定义的 OpenAI 兼容 / Anthropic 端点，并提供 22 种路由策略。

## 🚀 怎么部署

- npm 安装：README 提供 npm 入口，包名为 `omniroute`（如 `npm install omniroute`）。
- Docker 运行：README 提供 Docker Hub 镜像，镜像名为 `cheaperinference/omniroute`。
- 桌面端：README 提供 macOS、Windows、Linux 安装包，从项目的 GitHub Releases 页面下载。
- 需要自己注册各提供商的账号并填入凭证（README 说明这些是第三方免费额度，不是 OmniRoute 发放的 token）。具体启动命令和初始配置步骤在 README 摘录中没有完整给出，请以 README 的 Quick Start 和 docs 文档为准。
