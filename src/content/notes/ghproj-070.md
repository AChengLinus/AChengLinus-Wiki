---
title: "fresh：终端文本编辑器"
description: "终端文本编辑器 · sinelaw/fresh · ⭐ 9.9k"
pubDate: "2026-01-02"
heroImage: "/images/notes/sinelaw-fresh/cover.webp"
badge: "知识库"
tags: ["知识库", "编程工具"]
---

> 💡 终端文本编辑器

## 📦 项目信息

- 🔗 GitHub：[sinelaw/fresh](https://github.com/sinelaw/fresh)
- ⭐ 9.9k star ｜ ⚖️ GPL-3.0
- 🏷️ 仓库标签：`ide` `terminal-based` `text-editor`
- 🌐 官网：https://getfresh.dev/

## 📝 仓库简介

Terminal based IDE & text editor: easy, powerful and fast

## 🎯 有什么用

Fresh 是一款开箱即用的终端文本编辑器，把 VS Code、Sublime Text 的操作体验带到命令行：无需配置，没有模式切换，也无需记忆快捷键，适合习惯图形编辑器、又想在终端里高效写代码的人。

## 🧩 能解决什么

- 打开几 GB 的大文件时仍能保持低延迟和很小内存占用，编辑超大日志和代码文件不卡顿
- 内置 LSP 支持（跳转定义、引用、补全、重命名、诊断）、git 集成（blame、log、diff 审阅）和命令面板，接近 IDE 体验
- 多光标、分屏、文件树、集成终端、宏、Markdown 预览等编辑和布局功能一应俱全
- Orchestrator 为每个 git worktree 分配独立工作区，可同时运行终端、长命令和 claude、codex 等编码代理，并支持 SSH 远程工作区

## 🚀 怎么部署

- 一键安装脚本：`curl -fsSL https://raw.githubusercontent.com/sinelaw/fresh/refs/heads/master/scripts/install.sh | sh`；Linux 默认安装自更新、无需 root 的通用静态二进制，macOS 走 Homebrew，之后可用 `fresh --update` 升级
- 也可指定包管理器：`curl -fsSL .../install.sh | sh -s -- --method=deb`，支持 `rpm`、`aur`、`nix`、`cargo`、`npm`、`brew`、`appimage` 等
- 按平台选择：Windows 用 winget，Arch 用 AUR，Debian/Ubuntu 用 .deb，Fedora/RHEL/OpenSUSE 用 .rpm，FreeBSD 用 ports/pkg，另有 npm、cargo、Nix、AppImage、Flatpak 和桌面 GUI 版
- 详细安装说明见 README 的 Installation / Quick Install 章节；运行 `fresh` 启动，`fresh --diff` 可对比文件
