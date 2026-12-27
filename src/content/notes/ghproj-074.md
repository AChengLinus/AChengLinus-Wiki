---
title: "TARS：AI操作电脑"
description: "AI操作电脑 · bytedance/UI-TARS-desktop · ⭐ 40k"
pubDate: "2026-01-17"
heroImage: "/images/notes/bytedance-ui-tars-desktop/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "设计", "系统工具"]
---

> 💡 AI操作电脑

## 📦 项目信息

- 🔗 GitHub：[bytedance/UI-TARS-desktop](https://github.com/bytedance/UI-TARS-desktop)
- ⭐ 40k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agent` `agent-tars` `browser-use` `computer-use` `cowork` `gui-agent` `gui-operator` `mcp`
- 🌐 官网：https://agent-tars.com

## 📝 仓库简介

The Open-Source Multimodal AI Agent Stack: Connecting Cutting-Edge AI Models and Agent Infra

## 🎯 有什么用

TARS 是字节跳动开源的多模态 AI Agent 技术栈，包含面向终端、浏览器和产品的通用 Agent TARS，以及基于 UI-TARS 模型的桌面应用 UI-TARS Desktop，适合想让 AI 直接操作电脑、浏览器并完成任务开发者和用户。

## 🧩 能解决什么

- 用 GUI Agent 和视觉能力让 AI 直接操作电脑桌面与浏览器，替代重复的手动点击流程。
- 在终端或 Web UI 中以接近人类的方式完成多步骤任务，并可接入 MCP 工具。
- 通过本地或远程的计算机与浏览器 Operator，远程控制任意电脑或浏览器（v0.2.0 起免费、免配置）。
- 用 UI TARS SDK 跨平台构建自己的 GUI 自动化 Agent。

## 🚀 怎么部署

- Agent TARS 提供 CLI 和 Web UI，CLI 对应 npm 包 `@agent-tars/cli`，具体安装与运行命令见 README 的 Quick Start 和官方 CLI 文档。
- UI-TARS Desktop 为桌面应用，安装后可按文档选择运行本地 Operator 或远程 Operator（本地/远程电脑与浏览器）。
- 需要自建模型时可参考 README 中的 Cloud Deployment / GUI 模型部署教程，支持 ModelScope 平台部署；更多步骤以 README 的 Quick Start 为准。
