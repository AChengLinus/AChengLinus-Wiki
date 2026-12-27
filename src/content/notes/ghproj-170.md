---
title: "codebase-memory-mcp：代码库记忆 MCP"
description: "代码库记忆 MCP · DeusData/codebase-memory-mcp · ⭐ 50k"
pubDate: "2026-06-27"
heroImage: "/images/notes/deusdata-codebase-memory-mcp/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "数据"]
---

> 💡 代码库记忆 MCP

## 📦 项目信息

- 🔗 GitHub：[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)
- ⭐ 50k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`aider` `ast` `claude-code` `code-analysis` `code-intelligence` `codex` `cursor` `cypher`
- 🌐 官网：https://deusdata.github.io/codebase-memory-mcp/

## 📝 仓库简介

Local code intelligence for developers and AI agents. Connect code, docs and infrastructure in a persistent graph, with CBM Lens, MCP tools, agent integrations and change-aware test selection.

## 🎯 有什么用

为 AI 编程代理提供本地代码库记忆与代码智能：通过 MCP 暴露 17 个工具，结合符号/文本/语义搜索、调用关系与文档索引，帮助理解代码库。

## 🧩 能解决什么

- 用符号、文本、语义搜索及调用者、依赖、源码片段快速定位相关代码，减少重复读文件和 token 消耗
- 将文档章节、PDF、架构决策链接到代码实现，并追踪 Docker、Kubernetes、Terraform 等基础设施关系
- 在改动前检查受影响符号、对比索引快照并查找相关测试，支持 Smart CI 影响分析
- 通过 CBM Lens 可视化代码关系，或让代理使用安装器生成的配置、技能与 hooks；索引和查询无需托管服务或 API key

## 🚀 怎么部署

- macOS/Linux：`curl -fsSL https://raw.githubusercontent.com/DeusData/codebase-memory-mcp/main/install.sh | bash`
- Windows PowerShell：下载 `install.ps1`，可执行 `Unblock-File .\install.ps1` 后运行 `.\install.ps1`
- 安装后启动 CBM Lens：`codebase-memory-mcp daemon start --open --port=9749`
- 可选参数：`--skip-config`（仅安装二进制、不配置代理）、`--dir=<path>`（自定义安装目录）；也可使用 Nix 或源码构建
