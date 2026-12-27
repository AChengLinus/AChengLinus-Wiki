---
title: "DocuSeal：开源电子签"
description: "开源电子签 · docusealco/docuseal · ⭐ 19k"
pubDate: "2026-05-16"
heroImage: "/images/notes/docusealco-docuseal/cover.webp"
badge: "知识库"
tags: ["知识库", "效率工具", "AI"]
---

> 💡 开源电子签

## 📦 项目信息

- 🔗 GitHub：[docusealco/docuseal](https://github.com/docusealco/docuseal)
- ⭐ 19k star ｜ ⚖️ AGPL-3.0
- 🏷️ 仓库标签：`document-signing` `documents` `e-signature` `hotwired-turbo` `open-source` `pdf` `pdf-sign` `pdf-signature`
- 🌐 官网：https://www.docuseal.com

## 📝 仓库简介

Open source DocuSign alternative. Create, fill, and sign digital documents ✍️

## 🎯 有什么用

DocuSeal 是一个开源在线文档填写与电子签平台，可把 PDF 做成表单发给他人填写并签名，也能用于管理模板、自动发送邮件、审核提交和通过 API/Webhook 集成；它适合需要自建电子签流程的团队，以及需要将签署能力嵌入自有产品的开发者。

## 🧩 能解决什么

- 用所见即所得的表单设计器把 PDF 变成可填可签的表单，支持签名、日期、文件、复选框等 12 种字段
- 一份文档支持多位提交人签署，支持自动邮件通知（SMTP），也能用 Webhook 把签署结果推送给自己的系统
- 签名流程针对手机端做了优化，支持多种界面语言，海外用户也能直接用
- 已签名文件可以保存到本地磁盘或 AWS S3、Google Storage、Azure 云存储，并支持验证 PDF 签名的有效性

## 🚀 怎么部署

- Docker 一行启动：`docker run --name docuseal -p 3000:3000 -v .:/data docuseal/docuseal`，默认用 SQLite 存数据
- 需要 Postgres 或 MySQL 时，指定 `DATABASE_URL` 环境变量即可
- Docker Compose：先 `curl https://raw.githubusercontent.com/docusealco/docuseal/master/docker-compose.yml > docker-compose.yml`，再 `sudo HOST=your-domain-name.com docker compose up`（用 Caddy 自动签发 HTTPS 证书，需要先让 DNS 指向服务器）
- 也支持用一键按钮部署到 Heroku、Railway、DigitalOcean、Render，具体步骤看 README 的 Deploy 一节
