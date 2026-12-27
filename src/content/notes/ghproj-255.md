---
title: "T3 Code：跨设备多 Agent 编程工作台"
description: "跨设备多 Agent 编程工作台 · pingdotgg/t3code · ⭐ 113k"
pubDate: "2026-11-14"
heroImage: "/images/notes/pingdotgg-t3code/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具"]
---

> 💡 跨设备多 Agent 编程工作台

## 📦 项目信息

- 🔗 GitHub：[pingdotgg/t3code](https://github.com/pingdotgg/t3code)
- ⭐ 113k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agent-orchestration` `agents` `ai` `chatgpt` `claude` `claude-code` `code` `vibe-coding`
- 🌐 官网：https://t3.codes

## 📝 仓库简介

The best way to control Claude Code, Codex and more from any computer or phone

## 🎯 有什么用

T3 Code 是开源的编程 Agent 控制台，在你自己机器上运行 Claude Code、Codex、Copilot 等 Agent，并提供桌面端、网页端和手机端统一界面。适合已订阅各家 Agent、想跨设备连续推进任务、需要远程接手和内置 Git 流程的开发者。

## 🧩 能解决什么

- 已安装并登录多个编程 Agent 时，可统一接入 Claude Code、Codex、OpenCode、GitHub Copilot 等，中途切换模型，也能让 Agent 之间交接任务。
- 在电脑上开线程，在手机或另一台设备上审批下一步命令，远程访问支持局域网、Tailscale 或 T3 Connect。
- 每个线程有独立 worktree，可直接查看 diff，并一键提交、推送、开 PR。
- 不转卖 token，直接使用你已有的 Agent 订阅；源码采用 MIT，可自行 fork。

## 🚀 怎么部署

- 桌面端：从 t3.codes/download 下载 macOS、Windows、Linux 版本；也可用 `brew install --cask t3-code`、`winget install T3Tools.T3Code`、`yay -S t3code-bin` 等包管理器安装。
- 命令行：运行 `curl -fsSL https://t3.codes/install.sh | sh` 安装 `t3`，再运行 `t3` 启动服务并打开网页版；Windows 用 `irm https://t3.codes/install.ps1 | iex`，免安装可试 `npx t3@latest`。
- 手机端：App Store 或 Google Play 安装 App，再按 README 的 remote access 文档连接电脑。
- 前置条件：先安装并登录一个 Agent（如 `claude auth login` 或 `codex login`）；各 Agent 配置步骤见 docs/user/install.md#providers。
