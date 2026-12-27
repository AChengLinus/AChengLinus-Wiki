---
title: "CLI-Anything：把任何软件变成AI可用的CLI"
description: "把任何软件变成AI可用的CLI · HKUDS/CLI-Anything · ⭐ 76k"
pubDate: "2026-05-23"
heroImage: "/images/notes/hkuds-cli-anything/cover.webp"
badge: "知识库"
tags: ["知识库", "编程工具", "AI", "网络"]
---

> 💡 把任何软件变成AI可用的CLI

## 📦 项目信息

- 🔗 GitHub：[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)
- ⭐ 76k star ｜ ⚖️ Apache-2.0
- 🌐 官网：https://clianything.cc/

## 📝 仓库简介

"CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: https://clianything.cc/

## 🎯 有什么用

CLI-Anything 是给各类软件生成命令行接口的工具，目标是把软件改造成 AI Agent 能直接调用的 CLI，让 Pi、OpenClaw、Cursor、Claude Code 等 Agent 能操作真实软件并产出实际文件。适合想让 Agent 操作 CAD、3D、图表、视频等软件的人，也适合想为某款软件贡献 CLI 适配器的开发者。

## 🧩 能解决什么

- 为原本只有图形界面的软件补齐 CLI，方便 AI Agent 调用，产出 CAD 建模、3D 场景、图表、字幕等真实产物。
- 让生成的 CLI 支持 JSON 和人类可读两种输出，机器解析和人工查看都方便。
- 通过社区 CLI-Hub 统一浏览、安装、管理各种社区已经写好的 CLI，不用自己从头写。
- 内置预览、实时预览和轨迹循环（trajectory loop），让 Agent 边执行边检查结果，减少出错。

## 🚀 怎么部署

- 用 CLI-Hub 安装现成的 CLI：`pip install cli-anything-hub`，然后 `cli-hub install <name>` 浏览、安装和管理社区 CLI。
- 直接运行项目自带的脚本或工具生成目标软件的 CLI，再用生成的 CLI 配合你的 Agent（Pi、OpenClaw、nanobot、Cursor、Claude Code 等）调用。
- 环境要求 Python ≥3.10，命令行框架为 Click ≥8.0；完整步骤和具体命令见 README 的 Quick Start 和 README_CN.md。
- 想贡献新 CLI 时，可参考 CONTRIBUTING.md 提交 PR，合入后 CLI-Hub 会即时更新。
