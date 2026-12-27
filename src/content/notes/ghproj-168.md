---
title: "Maigret：用户名情报搜索工具"
description: "用户名情报搜索工具 · soxoj/maigret · ⭐ 42k"
pubDate: "2026-06-27"
heroImage: "/images/notes/soxoj-maigret/cover.webp"
badge: "知识库"
tags: ["知识库", "编程工具", "AI", "安全"]
---

> 💡 用户名情报搜索工具

## 📦 项目信息

- 🔗 GitHub：[soxoj/maigret](https://github.com/soxoj/maigret)
- ⭐ 42k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`cli` `cybersecurity` `identification` `information-gathering` `infosec` `investigation` `open-source` `osint`
- 🌐 官网：https://maigret.app/gh

## 📝 仓库简介

🕵️‍♂️ Collect a dossier on a person by username from 6K websites

## 🎯 有什么用

Maigret 是个只凭用户名就能在大量网站查账号的工具，会收集各站点页面上能拿到的公开信息，适合做 OSINT 调查、安全评估、身份关联分析的人。

## 🧩 能解决什么

- 拿到一个用户名后，查它在 500+ 高流量站点以及 10,000+ 总站点上是否存在账号。
- 从个人主页和站点 API 里提取资料，包括指向其他账号的链接，并据此继续使用发现的用户名递归搜索。
- 支持用 `--tags` 按分类或国家缩小范围，或用 `-a` 全量扫描，也可嵌入 Python 项目里调用。
- 不需要 API key，命令行直接跑；README 提到还有 AI 画像演示，但那是实验性的操作。

## 🚀 怎么部署

- 需要 Python 3.10 或更高版本。
- 用 pip 安装：`pip install maigret`。
- 直接运行：`maigret YOUR_USERNAME`。
- 不想安装可以试试社区 Telegram 机器人或 Cloud Shell；想要 Web UI、库用法等细节，看 README 里的 Quick Start 和官方文档。
