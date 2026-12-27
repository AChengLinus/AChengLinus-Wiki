---
title: "openai-agents-python：OpenAI的Agent开发工具"
description: "OpenAI的Agent开发工具 · openai/openai-agents-python · ⭐ 32k"
pubDate: "2025-03-15"
heroImage: "/images/notes/openai-openai-agents-python/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 OpenAI的Agent开发工具

## 📦 项目信息

- 🔗 GitHub：[openai/openai-agents-python](https://github.com/openai/openai-agents-python)
- ⭐ 32k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agents` `ai` `framework` `harness` `llm` `openai` `python`
- 🌐 官网：https://openai.github.io/openai-agents-python/

## 📝 仓库简介

A lightweight, powerful framework for multi-agent workflows

## 🎯 有什么用

OpenAI Agents SDK 是一个轻量但功能完整的多智能体工作流开发框架，Python 版本，支持 OpenAI Responses/Chat Completions 以及 100+ 其他 LLM，适合想快速搭建多智能体、语音或沙箱执行环境的开发者。

## 🧩 能解决什么

- 用 Agent、handoff、agents-as-tools 组织多智能体协作与任务分派
- 通过 Tools（函数、MCP、托管工具）让模型真正执行操作
- 用 Guardrails 做输入输出安全校验，Human in the loop 让人参与流程
- 用 Sessions 管理对话历史、Tracing 追踪调试运行过程；另有 Realtime/Voice 实时语音与 Sandbox 长任务场景

## 🚀 怎么部署

- 要求 Python 3.10+，建议在虚拟环境中安装：`python -m venv .venv`、`source .venv/bin/activate`、`pip install openai-agents`
- 或用 uv：`uv init`、`uv add openai-agents`
- 语音/Redis 支持用可选依赖：`pip install 'openai-agents[voice]'`、`pip install 'openai-agents[redis]'`
- 运行前设置 `OPENAI_API_KEY`，再跑最简示例（Agent + Runner.run_sync）；Sandbox 在 macOS/Linux 用 UnixLocalSandboxClient，Windows 需 Docker 或托管沙箱，详见 README 的 Get started
