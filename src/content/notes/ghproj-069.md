---
title: "Mole：macOS 系统清理工具"
description: "macOS 系统清理工具 · tw93/Mole · ⭐ 79k"
pubDate: "2026-01-02"
heroImage: "/images/notes/tw93-mole/cover.webp"
badge: "知识库"
tags: ["知识库", "系统工具", "AI", "编程工具"]
---

> 💡 macOS 系统清理工具

## 📦 项目信息

- 🔗 GitHub：[tw93/Mole](https://github.com/tw93/Mole)
- ⭐ 79k star ｜ ⚖️ GPL-3.0
- 🏷️ 仓库标签：`analyzer` `appcleaner` `clean` `cleaner` `cleanmymac` `command-line` `daisydisk` `deepseek-harness`
- 🌐 官网：https://mole.fit

## 📝 仓库简介

🐹 Open-source Mac and PC cleaner. Keep your machine clean, light, and running like new. Fast CLI, plus native Mac and Windows apps.

## 🎯 有什么用

Mole 是免费开源的 macOS 命令行系统清理工具（命令为 `mo`），可以深度清理、卸载应用、分析磁盘、优化系统并实时监控，适合希望让 Mac 保持干净、习惯使用终端的用户，也适合让 AI 代理代为处理的用户。它需要 macOS 12 或更高版本，支持 Intel 与 Apple Silicon。

## 🧩 能解决什么

- 深度清理缓存、日志、残留和孤立的应用数据，回收磁盘空间
- 一键卸载应用，同时清除 LaunchAgents、偏好设置等残留文件
- 用交互式 TUI 查看磁盘占用、查找大文件并浏览目录
- 清理项目构建产物和安装包，刷新 DNS、QuickLook 图标并优化系统数据库
- 实时查看 CPU、内存、磁盘 I/O、网络和进程状态
- 支持 `--dry-run` 预览，配合 AI 代理时会先预览再动手

## 🚀 怎么部署

- 用 Homebrew 安装：`brew install mole`（仅安装 CLI）
- 或者用脚本安装：`curl -fsSL https://raw.githubusercontent.com/tw93/mole/main/install.sh | bash`，也可以指定版本号或 `main`
- 安装后直接运行 `mo` 进入交互菜单，或者运行 `mo clean`、`mo uninstall`、`mo analyze`、`mo status` 等子命令
- 也可以接入 AI 代理：先运行 `npx skills add tw93/Mole -a claude-code codex cursor -g -y`，或者先让代理读取 `llms.txt` 再安装
- 桌面版 Mole app 是单独下载的应用，不在本仓库的 CLI 里
