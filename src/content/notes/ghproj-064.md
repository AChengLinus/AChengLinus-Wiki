---
title: "jellyfin-desktop：jellyfin桌面端"
description: "jellyfin桌面端 · jellyfin/jellyfin-desktop · ⭐ 6.2k"
pubDate: "2025-12-21"
heroImage: "/images/notes/jellyfin-jellyfin-desktop/cover.webp"
badge: "知识库"
tags: ["知识库", "编程工具", "系统工具"]
---

> 💡 jellyfin桌面端

## 📦 项目信息

- 🔗 GitHub：[jellyfin/jellyfin-desktop](https://github.com/jellyfin/jellyfin-desktop)
- ⭐ 6.2k star ｜ ⚖️ GPL-2.0
- 🏷️ 仓库标签：`jellyfin` `jellyfin-client`

## 📝 仓库简介

Jellyfin Desktop Client.

## 🎯 有什么用

Jellyfin Desktop 是用 Qt WebEngine 和 libmpv 构建的 Jellyfin 桌面客户端，支持音频直通、硬件解码，以及更多无需转码就能直接播放的格式。适合想在电脑上本地播放 Jellyfin 媒体库、并减少服务端转码压力的用户。

## 🧩 能解决什么

- 播放时支持音频直通和硬件解码，减少 CPU 占用
- 直接播放更多格式的媒体，尽量不依赖服务端转码
- 通过 mpv.conf 自定义 MPV 播放参数
- 在 Windows、macOS、Linux 上获得一致的桌面端观影体验

## 🚀 怎么部署

- Linux 用户可从 Flathub 安装：`org.jellyfin.JellyfinDesktop`
- 开发版构建可从官方仓库下载：macOS（Apple Silicon）获取 dmg，Windows 获取 x64 安装包或便携版，Linux 获取 `jellyfin-desktop-x86_64.AppImage`
- 需要自行编译时，请参考仓库 `dev/` 目录中的各平台构建说明
- 配置文件、缓存和日志都保存在各平台的 `profiles/<profile-id>/` 目录下
