---
title: "LaunchNext：开源版的MAC Launchpad"
description: "开源版的MAC Launchpad · RoversX/LaunchNext · ⭐ 3.3k"
pubDate: "2025-12-06"
heroImage: "/images/notes/roversx-launchnext/cover.webp"
badge: "知识库"
tags: ["知识库", "系统工具"]
---

> 💡 开源版的MAC Launchpad

## 📦 项目信息

- 🔗 GitHub：[RoversX/LaunchNext](https://github.com/RoversX/LaunchNext)
- ⭐ 3.3k star ｜ ⚖️ GPL-3.0
- 🌐 官网：https://closex.org/launchnext/

## 📝 仓库简介

Bring your Launchpad back in MacOS26+ ,highly customizable, powerful, free.

## 🎯 有什么用

LaunchNext 是 macOS 上的开源 Launchpad 替代品，用来恢复经典的应用图标网格、文件夹和拖拽布局体验。适合升级到 macOS 26 (Tahoe)、觉得系统自带启动台不好用的人。

## 🧩 能解决什么

- 从旧版 Launchpad 一键导入，直接读取系统 SQLite 数据库还原原有文件夹、图标位置和布局
- 补回 Tahoe 砍掉的用户自建文件夹、拖拽自定义和可视化应用管理
- 提供模糊搜索、键盘导航、隐藏图标名称、自定义图标尺寸等启动台体验
- 支持热角、触控板手势和 4/5 指手势唤起，还带 CLI/TUI、备份和语音等无障碍支持

## 🚀 怎么部署

- 推荐用 Homebrew 安装：`brew install --cask RoversX/homebrew-tap/launchnext`；或到 GitHub Releases 页面下载最新版
- 若 macOS 拦截未签名应用，可执行 `sudo xattr -r -d com.apple.quarantine /Applications/LaunchNext.app` 去掉隔离标记
- 从源码构建需 macOS 26 (Tahoe) 或更高版本、Xcode 26，`git clone` 后 `open LaunchNext.xcodeproj`，将 Signing 的 Team 设为 None、选择 Sign to Run Locally，再选 My Mac 运行（⌘+R）
- 应用自带更新器，Homebrew cask 主要用于安装和手动升级；更详细的步骤见 README 与官方文档
