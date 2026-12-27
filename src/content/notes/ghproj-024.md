---
title: "SpacetimeDB：高性能游戏数据库"
description: "高性能游戏数据库 · clockworklabs/SpacetimeDB · ⭐ 26k"
pubDate: "2025-03-09"
heroImage: "/images/notes/clockworklabs-spacetimedb/cover.webp"
badge: "知识库"
tags: ["知识库", "数据", "游戏3D", "系统工具"]
---

> 💡 高性能游戏数据库

## 📦 项目信息

- 🔗 GitHub：[clockworklabs/SpacetimeDB](https://github.com/clockworklabs/SpacetimeDB)
- ⭐ 26k star
- 🏷️ 仓库标签：`database` `dataoriented` `game-development` `mmorpg-server` `relational` `relational-database` `web-development` `web-framework`
- 🌐 官网：https://spacetimedb.com

## 📝 仓库简介

Development at the speed of light.

## 🎯 有什么用

SpacetimeDB 是一个「既是关系型数据库、又是服务器」的数据库，你把业务逻辑作为 module 直接上传进去，客户端直连数据库即可，不用再单独部署服务器。适合做实时响应型应用，比如协作工具、仪表盘、聊天这类 Web 应用，以及多人游戏。

## 🧩 能解决什么

- 去掉客户端与数据库之间那一层 Web 或游戏服务器，客户端直连数据库、执行 module 里的逻辑
- 权限和鉴权逻辑直接写在 module 里，像写普通服务端一样
- 用一门语言写完整个应用、部署成单个二进制，省掉 webserver、容器、Kubernetes、VM 和缓存这些基础设施
- 实时把状态变更同步给所有在线客户端，提供传统 RDBMS 的 ACID 保证，并针对低延迟做了优化
- 热数据常驻内存，适合对速度敏感的游戏与实时场景

## 🚀 怎么部署

- 用 Rust、C#、TypeScript 或 C++（共 4 种语言）写 schema 和业务逻辑，作为 module；SpacetimeDB 会自动编译并运行在数据库里
- 整个应用可以打包成单个二进制部署；官方也提供 Docker 镜像 `clockworklabs/spacetimedb`
- 具体安装与启动步骤，README 摘录未完整给出，请按 README 中的 Quick Start 和各语言快速上手文档（spacetimedb.com/docs/quickstarts）操作
