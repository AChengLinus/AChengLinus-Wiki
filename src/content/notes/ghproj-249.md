---
title: "dsh-superagent-prototype：基于 DeepSeek Harness 的超级智能体"
description: "基于 DeepSeek Harness 的超级智能体 · deepseek-ai/dsh-superagent-prototype · ⭐ 26k"
pubDate: "2026-11-07"
heroImage: "/images/notes/deepseek-ai-dsh-superagent-prototype/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 基于 DeepSeek Harness 的超级智能体

## 📦 项目信息

- 🔗 GitHub：[deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype)
- ⭐ 26k star ｜ ⚖️ MIT

## 📝 仓库简介

Towards a More Autonomous Agent System.

## 🎯 有什么用

一个面向单个 GitHub 仓库的主动式编码智能体，打包成 DeepSeek Harness 的 bundle（插件包）；它监听 GitHub（可选飞书），有人提出请求时就创建一个工作项，在专属的会话和目录里处理工作，再回到原对话里回复，例如给出一个 PR。它属于研究原型，仅供参考，并非官方 DeepSeek 产品，也不适合直接上生产，适合想在自己仓库里试用这类协作方式的团队和研究者。

## 🧩 能解决什么

- 把 GitHub（可选飞书）上的请求自动转成工作项，由智能体在独立会话和目录中执行，再回到原对话交付结果，例如给出一个 PR
- 只在有人明确请求或团队事先设定的规则允许时才行动，只为需要人处理的场景或能直接使用的结果发言，避免无意义地占用团队注意力
- 提供一个网页面板，集中展示哪些事项需要人来看
- 附有编号文档（从 philosophy、领域模型、授权、执行、提示词、面板到架构、部署、cookbook），涵盖增加 Source 等扩展方式

## 🚀 怎么部署

- 按 README 的指引，把文档 000～008 按编号顺序读一遍，重点看 `docs/006-deployment.md` 里的手动配置、升级和排错
- README 推荐让编码智能体陪你安装：在编码智能体里让它读仓库里的 `SETUP.md`，按其中流程一步步配置，它会一次给出完整计划
- 开发侧校验命令是 `pnpm check`（类型检查、测试与构建）
- 安装步骤较多，具体依赖与配置项以 `SETUP.md` 和 `docs/006-deployment.md` 为准
