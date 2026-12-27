---
title: "Sure：可以自己部署的个人财务账本"
description: "可以自己部署的个人财务账本 · we-promise/sure · ⭐ 20k"
pubDate: "2026-11-21"
heroImage: "/images/notes/we-promise-sure/cover.webp"
badge: "知识库"
tags: ["知识库"]
---

> 💡 可以自己部署的个人财务账本

## 📦 项目信息

- 🔗 GitHub：[we-promise/sure](https://github.com/we-promise/sure)
- ⭐ 20k star ｜ ⚖️ AGPL-3.0
- 🌐 官网：https://sure.am

## 📝 仓库简介

The personal finance app for everyone (by everyone)

## 🎯 有什么用

Sure 是一个可以自己部署的个人财务账本应用，用来查看现金流、净资产、支出和资金流出等情况，还能通过 AI 助手回答有关储蓄的问题。它适合希望免费自行托管、同时管理个人和家庭财务数据的人。

## 🧩 能解决什么

- 在同一个仪表盘查看现金流、净资产、支出和资金流出等财务概览
- 通过 AI 助手询问储蓄相关问题，辅助分析账目
- 提供浏览器、macOS 桌面端、移动端、API 客户端和 LLM 代理等多种访问入口
- 衍生自已停止维护的 Maybe Finance 项目，以社区 fork 的形式继续维护代码

## 🚀 怎么部署

- 推荐用 Docker 自托管：按照 `docs/hosting/docker.md` 的指南操作，并从最新 release 下载 compose 文件；`main` 上的 `compose.example*.yml` 跟随开发进度，可能比 `stable` 镜像更新的版本要求更高
- 本地开发环境需要 Ruby（版本见 `.ruby-version`）、PostgreSQL 和 Redis
- 开发环境启动：`bin/setup`、`bin/dev`，然后访问 http://localhost:3000；可选执行 `rake demo_data:default` 加载演示数据（账号为 `user@example.com`，密码为 `Password1!`）
- 更完整的初始配置说明请查看 README 及 wiki 中的 Mac、Linux、Windows 开发指南和 dev container 指南
