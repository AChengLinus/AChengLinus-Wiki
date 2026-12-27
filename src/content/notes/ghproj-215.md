---
title: "freellmapi：免费模型资源聚合路由"
description: "免费模型资源聚合路由 · tashfeenahmed/freellmapi · ⭐ 69k"
pubDate: "2026-08-29"
heroImage: "/images/notes/tashfeenahmed-freellmapi/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "数据"]
---

> 💡 免费模型资源聚合路由

## 📦 项目信息

- 🔗 GitHub：[tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi)
- ⭐ 69k star ｜ ⚖️ MIT
- 🌐 官网：https://freellmapi.co

## 📝 仓库简介

10.1 billion tokens per month. 87 free LLM providers. 1,313 free model endpoints. All behind one /v1 endpoint, plus any custom OpenAI-compatible endpoint. Smart routing, automatic failover, encrypted keys. Personal experimentation only.

## 🎯 有什么用

FreeLLMAPI 把 87 家免费 LLM 提供商的免费额度聚合到一个 OpenAI 兼容的 `/v1` 接口后面，让各类 OpenAI 客户端或编码 agent 透明调用。适合想用免费推理额度、又不想管理几十套 SDK 和限流的个人开发者和小团队。

## 🧩 能解决什么

- 把几十家提供商的免费额度集中到一个 OpenAI 兼容端点，客户端只需配置一个地址。
- 路由自动挑选可用模型，遇到限流就回退到下一个提供商，减少请求失败。
- 按 key 记录用量，帮你控制在各家免费额度上限之内。
- 模型目录可通过签名 feed 自动更新，提供商上新或调整配额时不用重新 pull 代码。

## 🚀 怎么部署

- 提供 macOS、Windows（直装包和 Microsoft Store）、App Store、Google Play 桌面与移动端应用，可直接下载安装。
- 支持用 Docker 自托管，具体步骤见 README 的安装文档 `docs/en/install/01-install.md#docker-compose`。
- 也可按 README 的 Quick Start 本地运行，启动后把 OpenAI 客户端指向本地 `/v1` 接口即可；系统要求与详细命令以仓库安装文档为准。
