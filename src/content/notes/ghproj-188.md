---
title: "Openship：开源自托管部署平台"
description: "开源自托管部署平台 · oblien/openship · ⭐ 16k"
pubDate: "2026-07-25"
heroImage: "/images/notes/oblien-openship/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "系统工具"]
---

> 💡 开源自托管部署平台

## 📦 项目信息

- 🔗 GitHub：[oblien/openship](https://github.com/oblien/openship)
- ⭐ 16k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agents` `ai` `deployments` `self-hosted`
- 🌐 官网：https://openship.io

## 📝 仓库简介

Self-hosted deployment platform.

## 🎯 有什么用

Openship 是一个开源、可自托管的部署平台，内置 CI/CD：把仓库地址告诉它，它就能负责构建、发布、路由和 TLS。它适合想把应用部署在自己机器上、但不想自己运维一整套基础设施的个人和团队。

## 🧩 能解决什么

- 把一个仓库交给它，就能自动完成构建、发布、路由和 HTTPS 终止。
- 控制面有三种运行方式：桌面 App（本地运行，通过 SSH 连接服务器）、自托管服务器（支持 push-to-deploy 和团队协作）、Openship Cloud（免运维）。
- 在 Linux 上使用 Docker 时，它会以 Compose 模式启动完整服务栈（Postgres、Redis、API、Dashboard 和 OpenResty 边缘），同一台机器既能托管应用，也能自动配置域名和 Let's Encrypt 证书。
- 可以通过桌面 App、Web Dashboard 或 CLI 三种入口操作。

## 🚀 怎么部署

- 个人使用可以直接下载桌面 App（macOS 为 dmg、Windows 为 zip、Linux 为 AppImage）；控制面只在 App 打开时运行在本地，并通过 SSH 连接服务器部署，也可以用 `openship install` 启动。
- 团队或需要常驻运行时，可以用 `curl -fsSL https://get.openship.io | sh` 安装；也可以用 `npm i -g openship` 安装（需要 Node 22+）。
- 运行 `openship` 会启动交互式向导，创建管理员、配置域名，并把它注册为开机服务；CI 或无头机器可以直接运行 `openship up`，把它作为后台服务启动。加上 `--public-url https://openship.example.com`，可以在自有域名上提供面板；边缘和 TLS 由它处理。
- 在 Linux 且有 Docker 时默认使用 Compose 模式（也可以用 `--compose` 强制启用）；其他环境（macOS、Windows 或无 Docker 的 Linux）会自动使用 bare 模式，以单进程和内嵌数据库运行。
