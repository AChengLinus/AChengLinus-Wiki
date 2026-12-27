---
title: "source-sdk-2013：V社的游戏SDK"
description: "V社的游戏SDK · ValveSoftware/source-sdk-2013 · ⭐ 10k"
pubDate: "2025-02-23"
heroImage: "/images/notes/valvesoftware-source-sdk-2013/cover.webp"
badge: "知识库"
tags: ["知识库", "编程工具", "游戏3D"]
---

> 💡 V社的游戏SDK

## 📦 项目信息

- 🔗 GitHub：[ValveSoftware/source-sdk-2013](https://github.com/ValveSoftware/source-sdk-2013)
- ⭐ 10k star
- 🌐 官网：https://developer.valvesoftware.com/wiki/SDK2013_GettingStarted

## 📝 仓库简介

The 2013 edition of the Source SDK.

## 🎯 有什么用

这是 V 社 Source 引擎的官方游戏 SDK 源码，包含 Half-Life 2、HL2: DM 和 Team Fortress 2 的游戏代码。适合想基于 Source 引擎开发或修改模组（mod）的开发者、独立团队使用。

## 🧩 能解决什么

- 基于官方游戏代码制作自定义 mod，不用从零搭建
- 直接参考 TF2、HL2 等游戏的实现来做开发
- 通过 Steam 分发自己的 mod，或用本地方式运行 mod
- 在 Windows 和 Linux 两个平台上生成工程并编译

## 🚀 怎么部署

- 先通过 Steam 安装 Source SDK 2013 Multiplayer，再执行 `git clone https://github.com/ValveSoftware/source-sdk-2013`
- Windows：安装 Visual Studio 2022（Desktop development with C++）和 Python 3.13+，进入 `src` 运行 `createallprojects.bat` 生成 `everything.sln`，然后 Build Solution，把想运行的 `Client (Mod Name)` 设为启动项目并调试
- Linux：安装 podman，进入 `src` 运行 `./buildallprojects` 自动构建，之后在 `game` 目录运行 `./mod_tf` 之类的启动脚本
- 要上架 Steam 的 mod 必须基于 Steam Runtime 构建（Linux 的上述流程已自动处理）；分发布置可参考 README 里的 Steam 官方链接
