---
title: "reverse-skill：面向逆向和安全研究的 Skill 路由包"
description: "面向逆向和安全研究的 Skill 路由包 · zhaoxuya520/reverse-skill · ⭐ 47k"
pubDate: "2026-08-08"
heroImage: "/images/notes/zhaoxuya520-reverse-skill/cover.webp"
badge: "知识库"
tags: ["知识库", "编程工具", "AI", "安全"]
---

> 💡 面向逆向和安全研究的 Skill 路由包

## 📦 项目信息

- 🔗 GitHub：[zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill)
- ⭐ 47k star ｜ ⚖️ MIT

## 📝 仓库简介

Reverse Engineering / Authorized Penetration Testing / Security Research Skill Router Pack AI-powered routing + On-demand toolchain bootstrapping + Self-evolving knowledge base Supports Claude Code, Kiro, Cursor, Cline, and other AI coding clients 逆向/渗透/安全技能路由包 - AI 自动路由 + 按需自举工具链 + 自动进化经验库 | 支持 Claude Code / Kiro / Cursor / Cline 等代码 AI 客户端

## 🎯 有什么用

reverse-skill 是一个面向逆向工程与安全研究的 Skill 路由包：当 AI Agent（Claude Code、Codex、Cursor、OpenCode 等兼容客户端）接到 APK、二进制、前端 JS 加密、CTF 题目或渗透测试目标时，它会自动把任务路由到对应的方法论和工具链，避免靠猜来敲命令。适合从事逆向、安全研究和 CTF 的开发者，以及给这类工作配置 AI 助手的用户。

## 🧩 能解决什么

- 解决“该用 jadx、apktool、Frida、IDA 还是 BurpSuite”这类工具选择问题，按任务场景路由到正确的工具
- APK、ELF、JS、PCAP、CTF 各有不同 playbook，不用一套流程硬套所有目标
- 工具、MCP server、脚本分散在不同机器上时，可以先检查哪些工具可用
- 把经验记录到 timeline 和 Evidence→Finding→Path 中，并写入 report 与 field-journal，减少相同的错误被反复犯

## 🚀 怎么部署

- README 摘录未展开安装细节，请按仓库 README 的 Getting Started / Usage 一节执行
- 如果使用 AI Agent，先读 `README_AI.md` 并严格按其指示执行
- 路由主入口是 `skills/MASTER-ROUTING.md`，也可以运行 `master-route.ps1`（Windows）或 `master-route.sh`（Ubuntu）
- 完整路由矩阵见 `skills/routing.md`，运维约定见 `skills/ops/`
