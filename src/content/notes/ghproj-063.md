---
title: "zerobyte：自动化备份工具"
description: "自动化备份工具 · nicotsx/zerobyte · ⭐ 7.6k"
pubDate: "2025-12-21"
heroImage: "/images/notes/nicotsx-zerobyte/cover.webp"
badge: "知识库"
tags: ["知识库", "设计"]
---

> 💡 自动化备份工具

## 📦 项目信息

- 🔗 GitHub：[nicotsx/zerobyte](https://github.com/nicotsx/zerobyte)
- ⭐ 7.6k star ｜ ⚖️ AGPL-3.0
- 🏷️ 仓库标签：`backup` `backup-utility` `restic` `self-hosted`
- 🌐 官网：https://zerobyte.app

## 📝 仓库简介

Backup automation for self-hosters. Built on top of restic

## 🎯 有什么用

Zerobyte 是一个基于 Restic 的开源自托管备份工具，提供干净的 Web 界面来定时备份、监控、恢复和维护加密备份。适合想统一管理本地磁盘、NAS、远程服务器和云存储备份的个人或团队。

## 🧩 能解决什么

- 统一调度多来源备份：本地目录、NFS/SMB 共享、WebDAV、SFTP 和 rclone 远程，并能在共享断连后自动重挂载
- 备份到任意存储后端：本地磁盘、S3 兼容存储、Cloudflare R2、GCS、Azure Blob、REST 服务器等，数据在离开服务器前已加密去重压缩
- 在网页里浏览快照、按需恢复单个文件或整个目录，无需手动操作 CLI
- 支持镜像仓库实现 3-2-1 策略，并提供邮件、Slack、Discord、Telegram 等多通道通知和仓库维护
- 团队协作：组织、OIDC 单点登录、双因素认证和 Passkey

## 🚀 怎么部署

- 需要 Docker 和 Docker Compose，README 给出了 `compose.yaml` 示例（镜像 `ghcr.io/nicotsx/zerobyte:v0.47`，端口 4096，挂载 `/var/lib/zerobyte`）
- 运行 `docker compose up -d`，然后访问 `http://<your-server-ip>:4096` 创建管理员账号
- 配置时注意设置 `TZ`、`BASE_URL` 和用 `openssl rand -hex 32` 生成的 `APP_SECRET`
- 仅备份本地文件夹时可用不需要 `SYS_ADMIN` 的简化安装；完整说明见 [安装指南](https://zerobyte.app/docs/installation) 和 [Quick start](https://zerobyte.app/docs/quickstart)
