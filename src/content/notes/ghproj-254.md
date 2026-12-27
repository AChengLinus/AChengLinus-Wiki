---
title: "OpenMausBot：开源版Grok Bot"
description: "开源版Grok Bot · milind-soni/OpenMausBot · ⭐ 33k"
pubDate: "2026-11-14"
heroImage: "/images/notes/milind-soni-openmausbot/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "系统工具", "编程工具"]
---

> 💡 开源版Grok Bot

## 📦 项目信息

- 🔗 GitHub：[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)
- ⭐ 33k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`ai-agents` `claude-code` `codex` `computer-use` `docker` `electron` `grok` `grok-bot`
- 🌐 官网：https://www.mausbot.com/

## 📝 仓库简介

Open-source Grok Bot alternative with a virtual machine that bots can use

## 🎯 有什么用

OpenMausBot 是一款开源版 Grok Bot，也叫 MausBot（曾用名 OpenGrokBot）。它是一款桌面聊天应用；侧边栏里每个对话都是真正在本地运行的 AI agent（Claude 或 Codex），并且各自有独立的性格、模型、云电脑和已连接的应用。它适合想要本地优先、自带模型、自带 agent，且不想被单一厂商绑定的个人用户。

## 🧩 能解决什么

- 想在聊天式界面里同时管理多个 AI 助手：每个 bot 都有独立设定，你可以像联系人一样与它对话，并查看它执行任务的过程
- 希望由自己决定使用哪个模型（Claude、Codex），由本地运行，不必再切换到另一套云服务
- 关键操作由你确认：可以审批 bot 执行的步骤，同时避免放手不管带来的风险
- 需要扩展能力时，可以连接外部应用：可选开启 Hindsight，为每个 bot 单独设置长期记忆库；也可以接入 AdPlug，用于审计广告账户

## 🚀 怎么部署

- 直接下载安装包：从 GitHub Releases（milind-soni/OpenMausBot）或官网 openmausbot.com/download 获取
- macOS：提供 Apple silicon 和 Intel 两种 .dmg（已签名并公证）；Windows：x64 的 `OpenMausBot-setup.exe`
- Linux：Ubuntu 24.04 x64 使用 `OpenMausBot-amd64.deb` 或 AppImage beta；Fedora x64 使用 .rpm
- 运行前提是本地已安装 Claude 或 Codex；README 摘录没有提供从源码构建的具体命令，因此请以 README 的 Quick Start 或官网说明为准
