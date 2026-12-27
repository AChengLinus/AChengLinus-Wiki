---
title: "Horizon：用 Rust 重写的《我的世界》Java 版"
description: "用 Rust 重写的《我的世界》Java 版 · horizon-rust/horizon · ⭐ 16k"
pubDate: "2026-12-19"
heroImage: "/images/notes/horizon-rust-horizon/cover.webp"
badge: "知识库"
tags: ["知识库", "游戏3D", "系统工具", "设计"]
---

> 💡 用 Rust 重写的《我的世界》Java 版

## 📦 项目信息

- 🔗 GitHub：[horizon-rust/horizon](https://github.com/horizon-rust/horizon)
- ⭐ 16k star ｜ ⚖️ LGPL-3.0
- 🏷️ 仓库标签：`game-engine` `gamedev` `linux` `minecraft` `minecraft-java` `reimplementation` `rust` `voxel`
- 🌐 官网：https://playhorizon.dev

## 📝 仓库简介

Minecraft 26.4 rewritten in Rust.

## 🎯 有什么用

Horizon 是用 Rust 从零重写的《我的世界》Java 版客户端与服务器，能直接打开原有存档、连上原版和 Horizon 服务器，适合想用更高性能继续玩原版生存、并愿意折腾新模组体系的玩家。

## 🧩 能解决什么

- 性能提升：启动速度号称比加了模组的 Java 快 3.5 倍，帧率比装了 Sodium 的 Java 高约 38%（基于 README 引用的 2026 年 10 月基准测试）。
- 保留原版体验：生存、创造、硬核模式以及地形、生物、村民、红石都与原版一致，原有存档无需转换即可打开。
- 支持联机：可以连原版和 Horizon 服务器，也可以局域网联机或用邀请码邀请好友，还提供专用服务器软件。
- 扩展玩法：有自研模组系统和光影包，支持缩放到 1024 区块的视距、HDR、手柄和动态光源。

## 🚀 怎么部署

- 前提是先拥有《我的世界：Java 版》，安装 26.4.1 版本并启动一次；Horizon 不自带游戏文件，它从这里构建。
- 从 playhorizon.dev 或本仓库的 Releases 下载启动器，支持 Windows（x64/ARM64）、macOS 12+ 和 Linux x86-64。
- 安装步骤见官方安装文档（playhorizon.dev/docs/install），自己编译可以按 docs/native-client.md 的「Run from a checkout」操作。
- 如果自行部署社区联机服务，可以采用 Horizon 各自的 Rust 专用服务器；官方 SMP 服务地址为 play.playhorizon.dev，搭建步骤见 docs/hosting。
