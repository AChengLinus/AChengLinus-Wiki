---
title: "fizzy：看板工具"
description: "看板工具 · basecamp/fizzy · ⭐ 8.3k"
pubDate: "2025-12-14"
heroImage: "/images/notes/basecamp-fizzy/cover.webp"
badge: "知识库"
tags: ["知识库", "效率工具", "AI"]
---

> 💡 看板工具

## 📦 项目信息

- 🔗 GitHub：[basecamp/fizzy](https://github.com/basecamp/fizzy)
- ⭐ 8.3k star
- 🏷️ 仓库标签：`hotwire` `kanban` `rails` `ruby`
- 🌐 官网：https://fizzy.do

## 📝 仓库简介

Kanban as it should be. Not as it has been.

## 🎯 有什么用

Fizzy 是 37signals 推出的看板工具，用于跟踪议题和想法，适合希望自建任务管理系统的团队或个人。

## 🧩 能解决什么

- 用看板管理议题和想法，按阶段推进任务
- 替代第三方在线看板服务，数据掌握在自己手里
- 单机部署即可跑起一套完整功能，适合小团队自托管
- 可自行修改源码，按需定制功能

## 🚀 怎么部署

- 最简单的方式是用 ONCE 自托管，在目标机器执行 `curl https://get.once.com/fizzy | sh`，脚本会引导初始设置并自动保持更新
- 想自己管理镜像，可用官方预构建 Docker 镜像，细节见 README 的 Docker 部署指南（docs/docker-deployment.md）
- 需要改代码再部署，推荐用 Kamal，完整步骤见 Kamal 部署指南（docs/kamal-deployment.md）
- 本地开发与二次开发参考开发指南（docs/development.md），提交代码前先看 STYLE.md
