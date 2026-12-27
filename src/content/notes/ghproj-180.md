---
title: "OfficeCLI：给 AI Agent 用的 Office 文档命令行工具"
description: "给 AI Agent 用的 Office 文档命令行工具 · iOfficeAI/OfficeCLI · ⭐ 34k"
pubDate: "2026-07-11"
heroImage: "/images/notes/iofficeai-officecli/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "设计"]
---

> 💡 给 AI Agent 用的 Office 文档命令行工具

## 📦 项目信息

- 🔗 GitHub：[iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI)
- ⭐ 34k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agent` `ai` `claude-code` `cli` `codex` `docx` `excel` `office`
- 🌐 官网：https://officecli.ai

## 📝 仓库简介

OfficeCLI is the first and best Office suite purpose-built for AI agents to read, edit, and automate Word, Excel, and PowerPoint files. Free, open-source, single binary, no Office installation required.

## 🎯 有什么用

OfficeCLI 是给 AI Agent 用的 Office 命令行工具，可用一条命令让 AI 读写并生成 Word、Excel、PowerPoint 文档，适合需要 AI 自动产出或修改 Office 文件的开发者和知识工作者。

## 🧩 能解决什么

- 让 AI Agent 不依赖 Office 软件，直接创建、读取和编辑 .docx/.xlsx/.pptx 文件
- 内置 HTML 渲染引擎，可把文档渲染成 HTML 或 PNG，方便 AI 检查效果并反复修改
- 用命令行即可生成演示文稿、文档和表格，支持 outline、HTML 预览和 JSON 查询元素
- 通过 officecli watch 在浏览器中实时预览每次修改的结果

## 🚀 怎么部署

- 让 AI Agent 自行安装：把 `curl -fsSL https://officecli.ai/SKILL.md` 发给 Agent，它会读技能文件并自动安装
- 用 CLI 安装：从 GitHub Releases 下载对应平台的二进制文件，再运行 `officecli install`，此命令会把程序加入 PATH，并把 skill 安装到已检测到的 AI 编程工具
- 在 macOS 或 Linux 上用脚本安装：`curl -fsSL https://raw.githubusercontent.com/iOfficeAI/OfficeCLI/main/install.sh | bash`；在 Windows PowerShell 中用 `irm https://raw.githubusercontent.com/iOfficeAI/OfficeCLI/main/install.ps1 | iex`
- 也支持 `brew install officecli` 或 `npm install -g @officecli/officecli`
