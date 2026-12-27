---
title: "munder-difflin：一间 Agent 组成的办公室"
description: "一间 Agent 组成的办公室 · chaitanyagiri/munder-difflin · ⭐ 11k"
pubDate: "2026-08-29"
heroImage: "/images/notes/chaitanyagiri-munder-difflin/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "设计"]
---

> 💡 一间 Agent 组成的办公室

## 📦 项目信息

- 🔗 GitHub：[chaitanyagiri/munder-difflin](https://github.com/chaitanyagiri/munder-difflin)
- ⭐ 11k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agent-harness` `agent-orchestration` `agent-team` `agentic-ai` `ai-agent` `ai-agents` `ai-assistant` `ai-tools`
- 🌐 官网：https://munderdiffl.in

## 📝 仓库简介

Coolest app to use agents. A local, multi provider and open source grok bot alternative. Build custom worlds for your claude code and codex like agents

## 🎯 有什么用

Munder Difflin 是一个桌面应用，能把你已经在付费的 AI 订阅组织成一支“AI 办公室”：你招募 Agent，为每个 Agent 设置角色、头像和模型，再用日常语言把研究、写作、分析、计划以及代码任务交给他们；这些 Agent 会自行规划、执行并汇报。它适合已经在使用 Claude Code、Codex、Gemini CLI 等命令行工具、想在自己电脑上运行多 Agent 协作的个人用户。

## 🧩 能解决什么

- 用已有订阅运行多 Agent：每个 Agent 执行的都是你已登录的真实 CLI，项目本身不另行出售模型访问权限
- 统一入口编排：由 Michael（orchestrator）接收你的需求，并把需求分派给合适的 Agent；需要你决策的事项（例如花钱、删除、改动范围）会进入 Ask me
- 数据保存在本机：Agent、记忆和任务都是你选定文件夹里的纯文本文件，可打开、备份或删除
- 多引擎混用：Claude Code、Codex、Gemini CLI、Grok、Kimi Code、Qwen、Cursor 等 12 种引擎，再加上自定义命令，同一个办公室可以混用
- 内置防护机制：断路器会监控 Agent 是否出现循环、错误风暴或花费失控，你也可以为每个 Agent 设置 token 上限

## 🚀 怎么部署

- 项目目前以源代码形式发布，需要自行构建：按 README 的 "Build from source" 一节操作（约几分钟）
- 支持 macOS、Windows、Linux
- 每个 Agent 依赖你本机已安装的 CLI：缺少哪个 CLI，Agent 终端里就会显示卡片；点 Install 可运行安装器，再在应用内登录
- API Key 和本地模型（Ollama、LM Studio、vLLM）在 Settings → Agents & Models 里配置
