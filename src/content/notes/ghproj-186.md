---
title: "Kimi k3：Kimi 最新旗舰模型"
description: "Kimi 最新旗舰模型 · MoonshotAI/kimi-code · ⭐ 8.5k"
pubDate: "2026-07-25"
heroImage: "/images/notes/moonshotai-kimi-code/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具"]
---

> 💡 Kimi 最新旗舰模型

## 📦 项目信息

- 🔗 GitHub：[MoonshotAI/kimi-code](https://github.com/MoonshotAI/kimi-code)
- ⭐ 8.5k star ｜ ⚖️ MIT
- 🌐 官网：https://www.kimi.com/code/docs/

## 📝 仓库简介

Kimi Code CLI — The Starting Point for Next-Gen Agents

## 🎯 有什么用

Kimi Code CLI 是运行在终端里的 AI 编程助手，能读写代码、执行命令、搜索文件、抓取网页，并根据执行结果自动决定下一步。适合习惯在命令行里工作的开发者，默认配合 Moonshot AI 的 Kimi 模型，也能接入其他兼容服务商。

## 🧩 能解决什么

- 在终端里让 AI 读代码、改代码、跑 shell 命令，适合接手一个老项目后快速搞懂它的目录结构和主要逻辑
- 提供一套专门为较长时间的编程会话设计的 TUI，启动快、界面不占空间，省去手动配置 Node.js 环境、处理全局模块冲突的麻烦
- 既能把录屏、视频拖进对话，让 AI 根据视频内容生成代码或参考效果，也能用 `/mcp-config` 通过对话方式配置 MCP 服务器，还能从市场或任意 GitHub 仓库装技能、MCP 服务器和数据源
- 自带 `coder`、`explore`、`plan` 子代理，能在隔离上下文里并行干活；另外支持生命周期钩子，用来拦截高风险工具调用，并通过 `kimi acp` 把会话接入 Zed、JetBrains 等编辑器

## 🚀 怎么部署

- 用官方脚本安装，不需要 Node.js：macOS/Linux 运行 `curl -fsSL https://code.kimi.com/kimi-code/install.sh | bash`；Windows 在 PowerShell 里运行 `irm https://code.kimi.com/kimi-code/install.ps1 | iex`（首次启动前要先装 Git for Windows，自定义路径需设置 `KIMI_SHELL_PATH`）
- 重开一个 shell 会话，用 `kimi --version` 验证；进入项目目录运行 `kimi` 打开交互界面，首次使用在界面里执行 `/login`，选择 Kimi Code OAuth 或 Moonshot AI 开放平台的 API key
- 想接入 IDE 的话，登录一次后让编辑器调用 `kimi acp` 子命令即可（如 Zed 在 `settings.json` 里配 `command: kimi`、`args: ["acp"]`）
- 从源码开发需要 Node.js ≥ 24.16.0 和 pnpm 10.33.0，clone 后运行 `pnpm install`，再用 `pnpm dev:cli`、`pnpm test`、`pnpm build`；更多细节见 README 的 Quick Start 和官方文档
