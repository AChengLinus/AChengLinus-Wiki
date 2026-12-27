---
title: "cosmic：linux桌面环境"
description: "linux桌面环境 · pop-os/cosmic-epoch · ⭐ 7.2k"
pubDate: "2025-12-21"
heroImage: "/images/notes/pop-os-cosmic-epoch/cover.webp"
badge: "知识库"
tags: ["知识库", "系统工具", "设计"]
---

> 💡 linux桌面环境

## 📦 项目信息

- 🔗 GitHub：[pop-os/cosmic-epoch](https://github.com/pop-os/cosmic-epoch)
- ⭐ 7.2k star
- 🌐 官网：https://system76.com/cosmic

## 📝 仓库简介

Next generation Cosmic desktop environment.

## 🎯 有什么用

COSMIC 是一个 Linux 桌面环境，主打性能、效率和个性化，适合想在 Pop!_OS、Arch、Fedora 等发行版上换用整套桌面体验的用户。

## 🧩 能解决什么

- 提供完整的桌面组件，包括面板、应用启动器、文件管理器、终端、设置等
- 用 libcosmic 工具链开发应用和小部件
- 支持 Pop!_OS 24.04 的正式版（Epoch 1），也可在 Arch、Fedora 41+ 上安装
- 在 Pop!_OS 22.04 上仍可单独安装 cosmic-edit、cosmic-files 等应用，用于 GNOME 会话

## 🚀 怎么部署

- Pop!_OS 24.04：用最新 ISO 安装，或在 22.04 上执行 `pop-upgrade release upgrade -f` 升级
- Arch Linux：`pacman -S cosmic-session` 或 `pacman -S cosmic`
- Fedora 41+：`sudo dnf install @cosmic-desktop-environment`
- 安装后注销，点击用户名，在右下角的齿轮中选择 COSMIC，然后登录；更多发行版说明请查看 README
