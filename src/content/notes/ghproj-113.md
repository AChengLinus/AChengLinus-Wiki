---
title: "OpenViking：上下文数据库"
description: "上下文数据库 · volcengine/OpenViking · ⭐ 44k"
pubDate: "2026-03-21"
heroImage: "/images/notes/volcengine-openviking/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "数据"]
---

> 💡 上下文数据库

## 📦 项目信息

- 🔗 GitHub：[volcengine/OpenViking](https://github.com/volcengine/OpenViking)
- ⭐ 44k star ｜ ⚖️ AGPL-3.0
- 🏷️ 仓库标签：`agent-context` `agent-memory` `agent-plugins` `agentic-rag` `context-database` `dsh-plugin` `knowledge-base` `magpie-plugin`
- 🌐 官网：https://openviking.ai

## 📝 仓库简介

Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills.

## 🎯 有什么用

OpenViking 是面向 AI Agent 的上下文数据库，用统一的 viking:// 文件系统管理资源、记忆和技能，让 Agent 可以浏览和检索完整上下文。

## 🧩 能解决什么

- 把知识（文档/代码）、记忆（用户偏好与经验）和技能统一到一个文件系统中，避免上下文分散
- 借助 viking:// URI 和 ov CLI 提供的 ls/tree/find/grep 命令来浏览和检索上下文
- 提供跨会话上下文：通过插件在每次提示词输入前读取上下文，并把每轮对话写入记忆，已兼容 Claude Code、Cursor、Codex 等编码 Agent
- 既可使用自托管服务，也可使用火山引擎或 BytePlus 的托管服务作为 RAG 与记忆检索后端

## 🚀 怎么部署

- 使用本地工具安装并初始化：`uv tool install openviking --upgrade && openviking-server init`，它会生成 `~/.openviking/ov.conf` 并配置模型；运行需要 uv、Python 3.10+ 以及带 embedding 和 VLM 的模型提供商，服务在前台运行，因此需要保持终端开启
- 也可让 Agent 按 `https://docs.openviking.ai/en/agents/onboarding` 指南引导部署；或直接使用浏览器访问 OpenViking Studio，自托管方式参考 `web-studio/README.md`
- 使用托管服务时，在火山引擎或 BytePlus 控制台创建 API Key，在初始化向导中选择对应选项即可自动填写服务地址（手动填写 `https://api.vikingdb.cn-beijing.volces.com/openviking`）
- 服务启动后用 `ov status` 确认状态，用 `ov add-resource https://github.com/volcengine/OpenViking` 导入资源，用 `ov task status TASK_ID` 查看进度，再用 `ov find "what is openviking"` 进行检索
