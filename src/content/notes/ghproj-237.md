---
title: "REA：让 Agent 逆向分析一切软件的工具"
description: "让 Agent 逆向分析一切软件的工具 · morluto/rea · ⭐ 512k"
pubDate: "2026-10-11"
heroImage: "/images/notes/morluto-rea/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "数据", "安全"]
---

> 💡 让 Agent 逆向分析一切软件的工具

## 📦 项目信息

- 🔗 GitHub：[morluto/rea](https://github.com/morluto/rea)
- ⭐ 512k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agent-skills` `ai` `android` `claude-code` `cli` `cpp` `dsh-plugin` `html`
- 🌐 官网：https://rea.tools

## 📝 仓库简介

Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries. Discord: https://discord.gg/reatools

## 🎯 有什么用

REA 是一个让编码 Agent 在本地逆向分析软件的工具：当你手上有软件的构建产物或录制数据时，REA 能查清功能实现方式，并给出函数、模块关系、网络请求等证据；它适合想弄清某个 App、游戏或网页功能原理、再为自己项目复刻该功能的开发者。

## 🧩 能解决什么

- 搞清楚某个 App、游戏或网页的某个功能到底是怎么实现的，细到二进制层面的函数和指令
- 分析后给出可复核的证据（函数、模块关系、网络请求），并说明这次检查的范围和局限
- 以案例形式复刻功能：比如找出游戏加速规则后做个带速度滑杆的版本、追踪 Notion 桌面版的复制链路
- 逆向 Android 应用里的登录验证码逻辑等场景

## 🚀 怎么部署

- 先按官方指南 rea.tools 的 Get started 操作；已装 Node.js 的话，在项目外的可信目录运行 `npx rea-agents setup`，选择你的 Agent、确认安装计划，然后重启 Agent（安装前会备份现有配置）
- 和 Agent 一起使用：通过 MCP 接入；或者在终端单独运行某次分析
- 原生分析用 Hopper、Ghidra、IDA 或 Kuna，装了哪个用哪个，setup 过程也可以在你同意后帮你安装 Hopper
- 后续升级再跑一次 `npx rea-agents@latest setup`，或让 Agent 帮你更新；其他本地 MCP 服务请在安装文档中查找 manual registration，NixOS 和故障排查也在该文档里
