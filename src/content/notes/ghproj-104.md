---
title: "CoPaw：阿里的openclaw替代"
description: "阿里的openclaw替代 · agentscope-ai/QwenPaw · ⭐ 39k"
pubDate: "2026-03-07"
heroImage: "/images/notes/agentscope-ai-qwenpaw/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "数据", "设计"]
---

> 💡 阿里的openclaw替代

## 📦 项目信息

- 🔗 GitHub：[agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- ⭐ 39k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agent` `agent-harness` `agentscope` `ai-agent` `ai-agents` `chatbot` `harness-engineering` `llm-tools`
- 🌐 官网：http://qwenpaw.agentscope.io/

## 📝 仓库简介

Your Personal AI Assistant; easy to install, deploy on your own machine or on the cloud; supports multiple chat apps with easily extensible capabilities.

## 🎯 有什么用

QwenPaw 是一个个人 AI 助手，既能本地运行，也能部署到云端，支持 Skills、插件扩展，并可接入钉钉、飞书、微信、Discord、Telegram 等渠道。适合想要私有化部署 AI 助手、同时需要记忆能力和工具调用能力的个人与团队。

## 🧩 能解决什么

- 记住上下文：三层记忆（实时工作上下文、完整历史、自进化知识库），对话和资料会持续沉淀为可读、可搜索的 Markdown 记忆
- 不依赖云端：内置 QwenPaw Local 运行时，无需 API key，可离线运行；也能接 Ollama、LM Studio 或 14+ 家云服务商
- 既要安全又敢放手：内核级沙箱、工具防护、文件防护、Skill 扫描和访问策略，危险命令在执行前就会被拦截
- 多智能体和并行：可派生独立子智能体，每个子智能体有独立记忆和技能，并用 ACP 协议做跨系统编排
- 一个实例就能连通多个渠道：在钉钉、飞书、微信、Discord、Telegram、iMessage、QQ 之间接收消息并回复，另有控制台、TUI 和桌面端

## 🚀 怎么部署

- 需要 Python 3.11 ~ <3.14，从 PyPI 安装（包名 `qwenpaw`），具体安装命令见 README 或官方文档
- 最省事的是选本地模式：直接使用内置 QwenPaw Local 运行时，无需 API key 或云服务
- 也可以用 Ollama、LM Studio 或 14+ 家云模型服务商作为模型后端
- 装好后可通过 Web 控制台、TUI 或桌面应用使用，并接入钉钉、飞书、微信等渠道；完整步骤见文档 https://qwenpaw.agentscope.io/
