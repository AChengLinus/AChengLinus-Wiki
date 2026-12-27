---
title: "keyStats：键盘、鼠标统计工具"
description: "键盘、鼠标统计工具 · debugtheworldbot/keyStats · ⭐ 1.5k"
pubDate: "2026-02-08"
heroImage: "/images/notes/debugtheworldbot-keystats/cover.webp"
badge: "知识库"
tags: ["知识库", "系统工具"]
---

> 💡 键盘、鼠标统计工具

## 📦 项目信息

- 🔗 GitHub：[debugtheworldbot/keyStats](https://github.com/debugtheworldbot/keyStats)
- ⭐ 1.5k star ｜ ⚖️ MIT
- 🌐 官网：https://keystats.vercel.app

## 📝 仓库简介

Keyboard & Mouse Stats for macOS/Windows.

## 🎯 有什么用

KeyStats 是一款轻量的原生菜单栏应用，支持 macOS 和 Windows，用来实时统计每天敲了多少次键盘、左右键各点了几下、鼠标移动和滚轮滚动的累计距离。适合想知道自己日常键鼠使用强度的人，支持多设备端到端加密同步。

## 🧩 能解决什么

- 每天自动统计并保存键盘敲击次数，到零点自动清零，重启应用也不会丢数据
- 分别统计鼠标左键、右键的点击次数，以及鼠标移动总距离和页面滚动累计距离
- 在 macOS 菜单栏直接查看核心数据，点开图标能看完整统计面板
- 已配对的设备之间可以端到端加密同步每日键盘敲击数与鼠标点击次数

## 🚀 怎么部署

- macOS：用 `brew tap debugtheworldbot/keystats` 然后 `brew install keystats`，也可以从 GitHub Releases 下载安装包
- Windows：用 `scoop bucket add keystats https://github.com/debugtheworldbot/scoop-keystats` 然后 `scoop install keystats`，或从 GitHub Releases 下载；系统需 Windows 10 1903+ 或 Windows 11，自带 .NET Framework 4.8 无需额外安装
- macOS 首次运行要授予「辅助功能」权限，否则无法采集任何数据；无签名版本重装后需要删除旧的授权条目，再重新申请
- Linux 版本按 README 指向的第三方仓库下载使用；其他情况可以参考 README 里的 Installation & Usage 一节
