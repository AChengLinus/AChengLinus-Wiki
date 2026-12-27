---
title: "Freefall：OpenAI Skydive 的开源替代品"
description: "OpenAI Skydive 的开源替代品 · walidboulanouar/freefall · ⭐ 44k"
pubDate: "2026-12-19"
heroImage: "/images/notes/walidboulanouar-freefall/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "系统工具", "设计"]
---

> 💡 OpenAI Skydive 的开源替代品

## 📦 项目信息

- 🔗 GitHub：[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)
- ⭐ 44k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`ai-agent` `claude` `computer-use` `desktop-agent` `gemini` `linux` `llm` `macos`
- 🌐 官网：https://freefall.run

## 📝 仓库简介

The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + screen agent for macOS that works with any model.

## 🎯 有什么用

Freefall 是一个面向 Mac、Windows 和 Linux 的语音与屏幕操作代理，能听懂你说的话并直接替你操作电脑。适合想要一个不绑定特定模型、可自行运行的开源替代方案的个人用户。

## 🧩 能解决什么

- 说一句"打开 Calculator"这类请求，它就定位到屏幕上的目标并完成操作。
- 一个代理可以接入任意模型：OpenAI、Anthropic、Google Gemini、OpenRouter，或本地运行的模型。
- 边说边执行，边上传屏幕和语音流，把快速判断交给决策模型，大模型只管规划。
- 随时按两下 Esc 中断，控制权仍在用户手里。

## 🚀 怎么部署

- Mac 一键安装：在终端执行 `curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh`，或从 Releases 页下载 DMG（要求 macOS 14+、Apple 芯片）。
- 安装后按引导选择模型并填入 Key（也可选 Demo 免 Key），再开启它请求的屏幕、麦克风等权限。
- 通过菜单栏图标或快捷键（默认 Control+Space）发起请求；Windows MSI 和 Linux AppImage 目前仍是 preview 版本。
- Homebrew 尚未发布；从源码构建需先执行 `xcode-select --install` 装命令行工具，并准备 Python 3.11+，详见 README。
