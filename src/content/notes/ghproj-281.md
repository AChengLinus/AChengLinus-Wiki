---
title: "Anarlog：可以离线使用的 AI 会议笔记"
description: "可以离线使用的 AI 会议笔记 · fastrepl/anarlog · ⭐ 15k"
pubDate: "2026-12-26"
heroImage: "/images/notes/fastrepl-anarlog/cover.webp"
badge: "知识库"
tags: ["知识库", "效率工具", "AI", "数据"]
---

> 💡 可以离线使用的 AI 会议笔记

## 📦 项目信息

- 🔗 GitHub：[fastrepl/anarlog](https://github.com/fastrepl/anarlog)
- ⭐ 15k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`ai-notetaker` `byok` `gpui` `local-first` `mcp` `meeting-notes` `notetaking` `open-source`
- 🌐 官网：https://anarlog.so

## 📝 仓库简介

Open-source, local-first AI notepad for private meetings. Bot-free, local SQLite, BYOK & native Rust/GPUI alternative to Granola.

## 🎯 有什么用

Anarlog 是一款可离线使用的开源 AI 会议笔记工具，会直接在设备上录制会议音频并转写内容，再把笔记保存在本地 SQLite 数据库里。它适合希望会议内容不出本机、也不让机器人加入通话的人使用。

## 🧩 能解决什么

- 会议记录不派机器人进会议，直接采集本机音频，通话列表里不会多出一个参会者
- 支持在设备端转写：在 Apple Silicon 上可用 Soniqo / Apple Speech 实时转写，也可用内置 Whisper 批量转写
- 会议笔记全部落在本地 SQLite，方便对数据留存和离线使用有要求的场景
- 可作为闭源 Granola 的开源替代方案

## 🚀 怎么部署

- macOS 15 及以上：`brew install --cask anarlog`，或从官网下载 DMG
- Windows 10/11 (x64, Beta)：先 `winget install --id Microsoft.VCRedist.2015+.x64 --exact --source winget`，再 `winget install --id XPDLN196NKSW10 --source msstore`
- Linux (Beta)：Debian 13 / Ubuntu 24.04+ 可按 README 添加签名 APT 源后 `sudo apt install anarlog`；Arch 用仓库内 PKGBUILD 执行 `makepkg -si`；其他发行版可用 `brew install --cask anarlog` 安装 AppImage
- 安装细节见 docs.anarlog.so/desktop-installation，装完按 Quick Start 录制第一场会议
