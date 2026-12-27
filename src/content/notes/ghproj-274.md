---
title: "Decepticon：多 Agent 协作的红队安全评估框架"
description: "多 Agent 协作的红队安全评估框架 · BitterSecurity/Decepticon · ⭐ 24k"
pubDate: "2026-12-19"
heroImage: "/images/notes/bittersecurity-decepticon/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "安全", "设计"]
---

> 💡 多 Agent 协作的红队安全评估框架

## 📦 项目信息

- 🔗 GitHub：[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
- ⭐ 24k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agent` `ai` `ai-penetration-testing` `aof` `autonomous-exploit-testing` `cybersecurity` `generative-ai` `hacking`
- 🌐 官网：https://decepticon.red

## 📝 仓库简介

Autonomous Hacking Agent for Red Team.

## 🎯 有什么用

Decepticon 是一个多 Agent 协作的红队安全评估框架，定位为“自主红队 Agent”。它面向做安全评估、红队演练的安全工程师和研究人员。

## 🧩 能解决什么

- 用多个 Agent 协作完成红队式安全评估，不再只是“跑个 nmap 出一份报告”。
- 适合需要在可控环境里做自动化渗透测试、漏洞发现与验证的团队。
- 提供终端 CLI 和 Docker Compose 栈，方便在本地或服务器上把评估流程跑起来。
- 需要注意的是，桌面端目前只是预约早期体验，尚未发布；也没有移动端。

## 🚀 怎么部署

- 官方建议从最新 OSS 正式版安装（仓库 Releases 里的 latest），它包含终端 CLI 和配套的 Docker Compose 栈。
- 发布版 v2.2.2 的 Compose 使用 `decepticon-langgraph` 和 `langgraph dev`；直播源码版 Compose 会启动 `decepticon-quantum-agent`，并 exec 执行 `decepticon-quantum-server`。
- 具体安装命令 README 摘录里没有写全，请以 README 的 Quick Start 为准。
- 桌面 App 处于 Early Access 候补阶段，当前 OSS 安装包不含桌面端和移动端。
