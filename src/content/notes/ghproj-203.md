---
title: "prime-agent：Prime Intellect 开源的自进化 RLM 编程与研究 Agent"
description: "Prime Intellect 开源的自进化 RLM 编程与研究 Agent · PrimeIntellect-ai/prime-agent · ⭐ 23k"
pubDate: "2026-08-15"
heroImage: "/images/notes/primeintellect-ai-prime-agent/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具"]
---

> 💡 Prime Intellect 开源的自进化 RLM 编程与研究 Agent

## 📦 项目信息

- 🔗 GitHub：[PrimeIntellect-ai/prime-agent](https://github.com/PrimeIntellect-ai/prime-agent)
- ⭐ 23k star

## 📝 仓库简介

A self-improving RLM agent for coding workflows and long-running autonomous tasks.

## 🎯 有什么用

Prime Agent 是 Prime Intellect 开源的编程与研究 Agent，目标是支持长时间运行的任务。它把上下文当作变量、把子 Agent 当作函数调用，并在持久 Python REPL 里执行操作，适合做研究、评测和需要长时间自主推进的开发工作。

## 🧩 能解决什么

- 长任务跑到一半中断：daemon 后台会话断开终端后仍继续运行，可以 `prime-agent attach` 重新接上。
- 并行或后台作业：内置 `rlm.spawn(...)` 生成真实子 Agent，并在代码里直接拿回结果。
- 会话经验难复用：`/refine` 把轨迹中的小教训写入补充提示、记忆、技能描述或子 Agent 规格，带历史记录且可回滚。
- 多 Agent 协作：运行中的 Agent 可互相发现、发消息、互相编排，不必都经过用户。

## 🚀 怎么部署

- Linux/macOS 一键安装：`curl -fsSL https://app.primeintellect.ai/prime-agent/install.sh | sh`；Windows 用 PowerShell：`irm https://app.primeintellect.ai/prime-agent/install.ps1 | iex`（会校验 checksum）。
- 进入要工作的项目目录后运行 `prime-agent`，首次启动执行 `/login` 选择订阅或 API Key 提供方。
- 常用运维命令：`prime-agent status`、`prime-agent doctor --fix`、`prime-agent update`、`prime-agent agents`、`prime-agent shutdown`。
- 注意 README 明确说它不是安全沙箱，会以你的用户权限执行模型生成的 Python 和项目命令；建议在一次性 clone 或外部沙箱里跑，更多细节看 README 的 Quick Start。
