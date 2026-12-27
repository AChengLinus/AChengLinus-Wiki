---
title: "Claude-BugHunter：安全研究的Claude Code技能包"
description: "安全研究的Claude Code技能包 · elementalsouls/Claude-BugHunter · ⭐ 41k"
pubDate: "2026-11-28"
heroImage: "/images/notes/elementalsouls-claude-bughunter/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "安全", "编程工具"]
---

> 💡 安全研究的Claude Code技能包

## 📦 项目信息

- 🔗 GitHub：[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)
- ⭐ 41k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`ai-security` `anthropic` `application-security` `bug-bounty` `bugbounty` `bugcrowd` `claude` `claude-code`
- 🌐 官网：https://elementalsouls.github.io/Claude-BugHunter/

## 📝 仓库简介

A Claude Code skill bundle for bug hunting and external red-team work - 88 skills, 17 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.

## 🎯 有什么用

这是一套给 Claude Code 用的安全研究技能包，装了之后 Claude 会按资深漏洞挖掘研究员或红队操作员的思路干活，适合做授权渗透测试、漏洞赏金和外部红队的安全从业者。

## 🧩 能解决什么

- 内置 88 个技能、17 个斜杠命令和 681 条公开漏洞报告模式，覆盖 24 类核心漏洞，按话题自动加载，不用记技能名
- 提供 Web 漏洞挖掘的检测模式、payload、绕过表和攻击链模板
- 覆盖 M365/Entra、Okta、vCenter、SSL-VPN、SharePoint、云 IAM 等企业平台与基础设施的攻击链
- 附带分诊验证、VRT 严重性评级、越界（OOS）申诉、PII 脱敏和红队交付物，帮助把控范围与合规

## 🚀 怎么部署

- 推荐在 Claude Code 里用插件方式安装：`/plugin marketplace add elementalsouls/Claude-BugHunter`，然后 `/plugin install claude-bughunter@elementalsouls`
- 或者克隆后执行复制安装：`bash scripts/install.sh`（Windows 用 `pwsh ./scripts/install.ps1`），会把技能和命令复制到 `~/.claude/` 并配置 `hunt` 项目脚手架
- 想同时装到 Claude Code、OpenCode、Codex CLI、Hermes Agent、AntiGravity 上：`bash scripts/install.sh --all --burp-mcp`
- 命令行工具可单独装：`pipx install claude-bughunter`；HackerOne API 账号可选填，留空也能用
