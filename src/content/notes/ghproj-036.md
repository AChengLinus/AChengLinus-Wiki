---
title: "Strix：AI 智能渗透测"
description: "AI 智能渗透测 · usestrix/strix · ⭐ 82k"
pubDate: "2025-11-15"
heroImage: "/images/notes/usestrix-strix/cover.webp"
badge: "知识库"
tags: ["知识库", "安全", "AI", "数据"]
---

> 💡 AI 智能渗透测

## 📦 项目信息

- 🔗 GitHub：[usestrix/strix](https://github.com/usestrix/strix)
- ⭐ 82k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agents` `ai-hacking` `ai-penetration-testing` `ai-pentesting` `ai-security` `artificial-intelligence` `bug-bounty` `code-quality`
- 🌐 官网：https://strix.ai

## 📝 仓库简介

Open-source AI penetration testing tool to find and fix your app’s vulnerabilities.

## 🎯 有什么用

Strix 是一个开源的 AI 自动化渗透测试工具：让 AI 代理像真正的黑客一样实际运行你的代码，动态找出漏洞并用可运行的 PoC 加以验证。它适合需要快速做安全测试的开发者和安全团队，也适合想避开静态扫描误报、省去人工渗透测试成本的人。

## 🧩 能解决什么

- 应用安全测试：发现并验证应用中的关键漏洞，产出真实可复现的 PoC，而不是静态扫描的误报
- 快速渗透测试：在 CI/CD 里每个 PR 自动扫描，在漏洞进入生产前拦截，把渗透测试速度从几周提升到几小时
- Bug Bounty 自动化：自动做漏洞挖掘研究并生成 PoC，便于更快提交报告
- 自动修复与报告：生成补丁和符合合规要求的渗透测试报告，多智能体协作编排，可扩展到大规模扫描

## 🚀 怎么部署

- 依赖 Docker（运行状态）和任意受支持的 LLM API Key（OpenAI、Anthropic、Google 等）
- 用 `curl -sSL https://strix.ai/install | bash` 安装，然后设置 `export STRIX_LLM="..."` 和 `export LLM_API_KEY="your-api-key"`
- 运行 `strix --target ./app-directory` 开始首次扫描，结果保存在 `strix_runs/<run-name>`
- 更新用 `strix --update`，或重新运行安装脚本；用 pipx、uv 或 pip 安装的，可按提示执行 `pipx upgrade strix-agent` 等命令；也可选 Strix Cloud 免部署使用
