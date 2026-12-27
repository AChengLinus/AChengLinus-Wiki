---
title: "Project N.O.M.A.D.：离线生存计算机"
description: "离线生存计算机 · Crosstalk-Solutions/project-nomad · ⭐ 46k"
pubDate: "2026-03-28"
heroImage: "/images/notes/crosstalk-solutions-project-nomad/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "效率工具", "系统工具"]
---

> 💡 离线生存计算机

## 📦 项目信息

- 🔗 GitHub：[Crosstalk-Solutions/project-nomad](https://github.com/Crosstalk-Solutions/project-nomad)
- ⭐ 46k star ｜ ⚖️ Apache-2.0
- 🌐 官网：https://www.projectnomad.us

## 📝 仓库简介

Project NOMAD is an offline-first knowledge and education server. Wikipedia, thousands of books, courses, maps, and optional local AI, all running on hardware you own with no internet required.

## 🎯 有什么用

Project NOMAD 是一套自包含的离线优先知识与教育服务器，内置 AI 对话、离线维基百科、课程平台、离线地图等工具，适合想在断网或野外环境下保住信息与知识的人，比如家庭应急、野外工作站、无网络地区教学。

## 🧩 能解决什么

- 断网时仍能查资料：用 Kiwix 提供离线维基百科、医疗参考、生存指南和电子书。
- 没有网络也能继续学习：用 Kolibri 提供可跟踪进度的可汗学院课程，支持多用户。
- 本地 AI 助手：用 Ollama 加 Qdrant 运行本地对话、上传文档并做语义检索（RAG）。
- 其他应急场景：离线区域地图、CyberChef 数据加解密分析、本地 Markdown 笔记，以及一键应用目录（含 PDF 工具、密码管理器等）。

## 🚀 怎么部署

- 需要 Debian 系系统（官方推荐 Ubuntu 26.04 LTS，兼容 24.04 LTS 和 Debian 12），安装全程在终端进行，用浏览器访问 `http://localhost:8080`。
- 一行命令快速安装：`sudo apt-get update && sudo apt-get install -y curl && curl -fsSL https://raw.githubusercontent.com/Crosstalk-Solutions/project-nomad/refs/heads/main/install/install_nomad.sh -o install_nomad.sh && sudo bash install_nomad.sh`。
- 进阶方式：复制官方 Docker Compose 模板为 `docker-compose.yml`，替换占位符后执行 `docker compose up -d`，适合熟悉 Docker 的用户。
- Windows 用户可参考 README 中提供的 WSL2 安装指南（社区支持）；内存和磁盘需求方面，README 建议 AI 场景使用带 GPU 的设备，详见文档中的 Device Requirements。
