---
title: "Argus：现代化的 Windows 任务管理器"
description: "现代化的 Windows 任务管理器 · Ray-lea/Argus · ⭐ 39k"
pubDate: "2026-12-26"
heroImage: "/images/notes/ray-lea-argus/cover.webp"
badge: "知识库"
tags: ["知识库", "系统工具", "设计"]
---

> 💡 现代化的 Windows 任务管理器

## 📦 项目信息

- 🔗 GitHub：[Ray-lea/Argus](https://github.com/Ray-lea/Argus)
- ⭐ 39k star ｜ ⚖️ AGPL-3.0
- 🏷️ 仓库标签：`gpui` `process-manager` `rust` `system-monitor` `task-manager` `windows` `windows-11`
- 🌐 官网：https://argustask.com

## 📝 仓库简介

现代 Windows 任务管理器 · A modern task manager for Windows, built with Rust and GPUI Kit.

## 🎯 有什么用

Argus 是一款快速、现代、信息丰富的 Windows 任务管理器，用于在本机查看进程、硬件、网络连接与资源占用等数据。

## 🧩 能解决什么

- 快速查看进程、硬件、网络连接与资源占用信息
- 提供现代化的界面与丰富的信息展示
- 支持 Windows 10 22H2（19045）及以上版本，以及 x64 与 ARM64 架构
- 在本机处理数据，不含使用遥测、广告追踪或自动崩溃上报

## 🚀 怎么部署

- 从 GitHub Releases 或官网下载页获取最新版本，可选择安装版或免安装版
- 系统需为 Windows 10 22H2（内部版本 19045）及以上，支持 x64 与 ARM64，并具备支持 DirectX 11 的图形设备与驱动
- 从源码构建需准备 Rust stable MSVC 工具链（1.100.0 及以上）、Node.js 26.x（或 24.x LTS）、pnpm 12.30.1 及 Visual Studio Build Tools
- 在仓库根目录用 PowerShell 运行 `.\start.bat` 启动开发模式，运行 `.\start.bat build` 进行发布构建并生成 `target\release\argus.exe`
