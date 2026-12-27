---
title: "CrossDesk：跨平台远程桌面工具"
description: "跨平台远程桌面工具 · kunkundi/crossdesk · ⭐ 15k"
pubDate: "2026-12-12"
heroImage: "/images/notes/kunkundi-crossdesk/cover.webp"
badge: "知识库"
tags: ["知识库", "编程工具", "AI", "系统工具"]
---

> 💡 跨平台远程桌面工具

## 📦 项目信息

- 🔗 GitHub：[kunkundi/crossdesk](https://github.com/kunkundi/crossdesk)
- ⭐ 15k star ｜ ⚖️ GPL-3.0
- 🏷️ 仓库标签：`cli` `cplusplus` `dsh-plugin` `libdatachannel` `mcp` `remote-control` `remote-desktop` `rtc`
- 🌐 官网：https://www.crossdesk.cn

## 📝 仓库简介

A lightweight, cross-platform remote desktop software with support for Web Client access

## 🎯 有什么用

CrossDesk 是一个轻量级跨平台远程桌面工具，可以从电脑、浏览器、手机和终端连接并控制远程桌面，还能用 DeskHub 集中查看和管理多台设备。适合需要远程办公、协助他人或跨设备运维的个人和团队。

## 🧩 能解决什么

- 跨平台远程控制：从电脑、浏览器或 iOS/Android 客户端控制 Windows、macOS、Linux 桌面。
- 局域网直连：桌面、Android、iOS 和 HarmonyOS 客户端可用主机 IP 或主机名、端口和密码直连，由主机本地校验连接。
- 终端远程操作：在命令行按设备 ID 查看和控制远程桌面，支持 ANSI、Kitty、Sixel 渲染，以及缩放平移等。
- 自主部署：基于 MiniRTC，支持自托管，适合不想依赖第三方服务的场景。

## 🚀 怎么部署

- 从 GitHub Releases 下载对应平台的安装包，支持 Windows、macOS、Linux 等平台。
- 网页端可直接打开 `https://web.crossdesk.cn/` 使用，无需安装。
- 终端 CLI 以 npm 包 `@chunkdash/crossdesk-cli` 提供。
- 自托管服务和从源码构建的具体步骤请参考 README 的 Self-hosting、Build guide 和 Quick start 章节。
