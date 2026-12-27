---
title: "agent-skills：生产级工程 Agent 技能包"
description: "生产级工程 Agent 技能包 · addyosmani/agent-skills · ⭐ 127k"
pubDate: "2026-06-20"
heroImage: "/images/notes/addyosmani-agent-skills/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具"]
---

> 💡 生产级工程 Agent 技能包

## 📦 项目信息

- 🔗 GitHub：[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)
- ⭐ 127k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agent-skills` `antigravity` `claude-code` `codex` `cursor` `skills`
- 🌐 官网：https://skills.addy.ie

## 📝 仓库简介

Production-grade engineering skills for AI coding agents.

## 🎯 有什么用

一套给 AI 编程 Agent 用的生产线工程技能包，把资深工程师在软件开发各阶段的工作流、质量关卡和最佳实践打包成可复用技能，让 Agent 稳定遵循而不是每次临场发挥。适合用 Claude Code、Cursor、Codex、Copilot 等 AI 编码工具做真实项目开发的工程师。

## 🧩 能解决什么

- 覆盖从想法到上线的完整开发流程：10 个斜杠命令分别对应需求定义 /spec、任务规划 /plan、增量开发 /build、测试验证 /test、评审 /review、上线 /ship 等环节，命令会自动激活对应技能。
- 把质量关卡内置化：如 test-driven-development 强制红-绿-重构，code-review-and-quality 提供合并前的五轴评审，/constraints 让约束定一次、处处生效。
- 专项审查场景可直接调用：/webperf 做 Web 性能审计（先测量再优化）、/a11y 做无障碍审计（自动化为冒烟测试、人工复核收尾）、/code-simplify 简化代码。
- 减少人工在任务之间来回切换：/build auto 只需批准一次计划即可自主实现，但每个任务仍测试驱动并单独提交，遇到失败或高风险步骤会暂停。

## 🚀 怎么部署

- 通用方式（推荐）：用 skills CLI 一条命令安装到 70+ Agent，执行 `npx skills add addyosmani/agent-skills`；想先浏览用 `--list`，装单个技能用 `--skill <名称>`（如 `--skill code-review-and-quality`）。
- Claude Code：先在 Claude Code 里执行 `/plugin marketplace add addyosmani/agent-skills`，再执行 `/plugin install agent-skills@addy-agent-skills`；本地开发也可 `git clone` 后执行 `claude --plugin-dir /path/to/agent-skills`（遇到 SSH 权限报错时改用 HTTPS URL 或配置 git 重写）。
- Cursor：把工作流技能同步到项目的 `.cursor/skills/`，简短策略放 `.cursor/rules/*.mdc`（不要把整个技能粘进 rules），细节见 docs/cursor-setup.md。
- 其他工具：Antigravity CLI 用 `agy plugin install https://github.com/addyosmani/agent-skills.git`；Gemini CLI 用 `gemini skills install https://github.com/addyosmani/agent-skills.git --path skills`，其余支持的 Agent 见 README 的 Quick Start 各折叠小节。
