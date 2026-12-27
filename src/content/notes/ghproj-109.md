---
title: "promptfoo：AI安全工具"
description: "AI安全工具 · promptfoo/promptfoo · ⭐ 29k"
pubDate: "2026-03-21"
heroImage: "/images/notes/promptfoo-promptfoo/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "安全", "数据"]
---

> 💡 AI安全工具

## 📦 项目信息

- 🔗 GitHub：[promptfoo/promptfoo](https://github.com/promptfoo/promptfoo)
- ⭐ 29k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`ci` `ci-cd` `cicd` `evaluation` `evaluation-framework` `llm` `llm-eval` `llm-evaluation`
- 🌐 官网：https://promptfoo.dev

## 📝 仓库简介

Test your prompts, agents, and RAGs. Red teaming/pentesting/vulnerability scanning for AI. Compare performance of GPT, Claude, Gemini, DeepSeek, and more. Simple declarative configs with command line and CI/CD integration. Used by OpenAI and Anthropic.

## 🎯 有什么用

promptfoo 是一个命令行工具和代码库，用于评估和红队测试基于 LLM 的应用，适合开发 LLM 应用并关注安全与可靠性的开发者。

## 🧩 能解决什么

- 用自动化评估替代反复试错，测试提示词和模型的效果
- 通过红队测试和漏洞扫描加固 LLM 应用的安全
- 并排对比 OpenAI、Anthropic、Azure、Bedrock、Ollama 等多个模型
- 在 CI/CD 中自动跑检查，并用代码扫描审查 PR 中的 LLM 安全与合规问题
- 把评估结果、漏洞报告分享给团队

## 🚀 怎么部署

- 用 `npm install -g promptfoo` 全局安装，也可以用 `brew install promptfoo`、`pip install promptfoo`，或用 `npx promptfoo@latest` 免安装运行
- 从环境变量设置模型 API key，例如 `export OPENAI_API_KEY=sk-abc123`
- 运行 `promptfoo init --example getting-started` 初始化示例，进入目录后执行 `promptfoo eval` 运行评估，`promptfoo view` 查看结果
- 其他用法可参考 README 的 Quick Start 及官方 Getting Started、Red Teaming 文档
