---
title: "zeroclaw：Rust 版openclaw替代"
description: "Rust 版openclaw替代 · zeroclaw-labs/zeroclaw · ⭐ 34k"
pubDate: "2026-02-28"
heroImage: "/images/notes/zeroclaw-labs-zeroclaw/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 Rust 版openclaw替代

## 📦 项目信息

- 🔗 GitHub：[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)
- ⭐ 34k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agent` `agentic` `ai` `ai-assistant` `hermes-agent` `infra` `llm` `ml`
- 🌐 官网：https://www.zeroclaw.com/

## 📝 仓库简介

Fast, small, and fully autonomous AI personal assistant infrastructure, any OS, any platform — deploy anywhere, swap anything 🦀

## 🎯 有什么用

ZeroClaw 是一个用 Rust 写的个人 AI 助手运行时，单个二进制文件就能跑起来，能接各家大模型，并通过 Discord、Telegram、邮件、命令行等几十个渠道与你对话。想在自己机器上掌控 agent 和数据、又不想用云端服务的人适合用。

## 🧩 能解决什么

- 多渠道统一接入：Discord、Telegram、Matrix、邮件、webhook、CLI 的消息都进同一个 agent 循环
- 不绑定模型提供商：Anthropic、OpenAI、本地 Ollama 或其他兼容 OpenAI 的接口，还支持回退链和路由
- 默认受监督执行：中风险操作需审批、高风险直接拦截，支持工作区边界、命令策略和 OS 级沙箱
- 还能连硬件（树莓派、STM32、Arduino、ESP32 的 GPIO/I2C/SPI/USB），并带 Web 网关和仪表盘做聊天、配置、定时任务管理

## 🚀 怎么部署

- Unix 推荐执行 `curl -fsSL https://raw.githubusercontent.com/zeroclaw-labs/zeroclaw/master/install.sh | sh`，再运行 `zeroclaw quickstart`
- Windows 推荐用文档里的预编译 PowerShell 安装路径，装发布版、配好 PATH 并启动 Quickstart
- 初始化后 `zeroclaw agent -a <alias>` 进入交互对话，`zeroclaw service install` 和 `zeroclaw service start` 可注册为 systemd/launchctl/Windows 后台服务常驻
- 源码构建、功能选择、Docker、NixOS 等平台说明见 README 的 Quick start 和 setup 各平台文档
