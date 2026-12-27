---
title: "Open Code Review：阿里开源的 AI 代码审查工具"
description: "阿里开源的 AI 代码审查工具 · alibaba/open-code-review · ⭐ 62k"
pubDate: "2026-08-01"
heroImage: "/images/notes/alibaba-open-code-review/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "数据", "编程工具"]
---

> 💡 阿里开源的 AI 代码审查工具

## 📦 项目信息

- 🔗 GitHub：[alibaba/open-code-review](https://github.com/alibaba/open-code-review)
- ⭐ 62k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agent` `agent-skills` `code-review` `code-review-assistant` `harness` `repository-level-context`
- 🌐 官网：https://open-codereview.ai

## 📝 仓库简介

Secure, fast, efficient, battle-tested at Alibaba's scale. Hybrid architecture code review tool: deterministic pipelines + LLM Agent, precise line-level comments, built-in multi-language ruleset (NPE, thread-safety, XSS, SQL injection), OpenAI & Anthropic compatible.

## 🎯 有什么用

Open CodeReview 是阿里开源的 AI 代码审查工具，提供 OCR 专用审查 agent 与审查流水线，可接入 Claude Code、Codex、Cursor 等支持 Agent Skills 的编程 agent 使用。

## 🧩 能解决什么

- 对暂存、未暂存、未跟踪改动或分支差异进行 AI 代码审查，支持工作区、当前分支、分支区间等审查范围
- 用 AACR-Bench 等基准持续优化审查质量，并在审查质量、token 用量和审查耗时之间取得平衡
- 提供 Native（OCR 自带的专用审查流程）与 Delegation（使用宿主 agent 的模型和认证）两种模式，没有单独 API Key 时可先用 Delegation 模式
- 提供文件筛选、规则解析、覆盖率要求与结构化报告等流水线和护栏能力

## 🚀 怎么部署

- 在待审查项目目录下运行 `npx skills add alibaba/open-code-review`，按安装器提示选择所需 skill 和目标 agent
- 安装 CLI：`npm install -g @alibaba-group/open-code-review`，安装后全局可用 `ocr` 命令（需 Git >= 2.41）
- Native 模式需先配置模型：`ocr config provider` 与 `ocr config model`；Delegation 模式无需单独的 LLM 配置，但需宿主 agent 自身的认证和额度
- 审查时运行 `ocr review`（工作区改动）、`ocr review --from main`（当前分支 diff）等命令
