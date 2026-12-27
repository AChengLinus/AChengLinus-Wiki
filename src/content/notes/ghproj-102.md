---
title: "pentagi：AI 渗透测试系统"
description: "AI 渗透测试系统 · vxcontrol/pentagi · ⭐ 37k"
pubDate: "2026-02-28"
heroImage: "/images/notes/vxcontrol-pentagi/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "安全", "系统工具"]
---

> 💡 AI 渗透测试系统

## 📦 项目信息

- 🔗 GitHub：[vxcontrol/pentagi](https://github.com/vxcontrol/pentagi)
- ⭐ 37k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`ai-agents` `ai-security-tool` `anthropic` `autonomous-agents` `golang` `gpt` `graphql` `multi-agent-system`
- 🌐 官网：https://pentagi.com

## 📝 仓库简介

Fully autonomous AI Agents system capable of performing complex penetration testing tasks

## 🎯 有什么用

PentAGI 是一个开源的、自托管的 AI 渗透测试系统。你只要用自然语言描述目标，多智能体团队就会在隔离的 Docker 沙箱中调用 nmap、Metasploit、sqlmap 等 20 多种工具完成自主测试并输出报告。它面向安全工程师、渗透测试人员和安全研究人员，仅用于获得授权的测试。

## 🧩 能解决什么

- 把渗透测试的规划、执行、记忆和总结交给 AI 智能体，减少人工重复操作
- 在隔离的 Docker 沙箱中运行 nmap、Metasploit、sqlmap 等工具，兼顾自动化与安全性
- 支持 10 家以上云端 LLM、OpenAI 兼容网关以及通过 Ollama 或 vLLM 运行的本地模型，可自主选择并托管推理过程
- 用 PostgreSQL 和 pgvector 存储历史结果，可选 Neo4j 知识图谱记录主机、服务和发现，并通过 REST、GraphQL API 自动化
- 面向小型开放模型提供执行监控和任务规划，提升可靠性

## 🚀 怎么部署

- README 提供 Linux、macOS、Windows 交互式安装器，用 Docker Compose 一键部署，具体步骤见 README 的 Quick Start
- 通过环境变量或配置文件接入 LLM 供应商，可配置 OpenAI、Anthropic、Gemini、AWS Bedrock、Azure OpenAI、Ollama 等多种后端
- 支持多实例运行（配置 TENANT_ID），并可选接入 Langfuse 做 LLM 追踪、Neo4j 知识图谱、GitHub 或 Google OAuth 等高级组件
- 需要从源码构建或开发调试时，可参考 README 的 Development 与 Building 章节；构建命令以 README 为准
