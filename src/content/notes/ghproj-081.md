---
title: "chrome-devtools-mcp：浏览器MCP"
description: "浏览器MCP · ChromeDevTools/chrome-devtools-mcp · ⭐ 65k"
pubDate: "2026-01-24"
heroImage: "/images/notes/chromedevtools-chrome-devtools-mcp/cover.webp"
badge: "知识库"
tags: ["知识库", "编程工具", "AI", "网络"]
---

> 💡 浏览器MCP

## 📦 项目信息

- 🔗 GitHub：[ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)
- ⭐ 65k star
- 🏷️ 仓库标签：`browser` `chrome` `chrome-devtools` `debugging` `devtools` `mcp` `mcp-server` `puppeteer`
- 🌐 官网：https://developer.chrome.com/docs/devtools/agents

## 📝 仓库简介

Chrome DevTools for coding agents.

## 🎯 有什么用

Chrome DevTools MCP 是一个让 AI 编程助手直接控制和查看真实 Chrome 浏览器的工具，提供 MCP 服务和命令行两种用法。它适合想让 AI 自动操作浏览器页面、排查问题或分析性能的开发者。

## 🧩 能解决什么

- 录制性能 trace，并提取可执行的性能优化建议，还支持查看 CrUX 真实用户数据
- 分析网络请求、截图、查看控制台报错（含 source map 堆栈），辅助调试
- 基于 puppeteer 做可靠的浏览器自动化操作，并自动等待操作结果
- 内置技能可指导 AI 审计和修复无障碍问题、cookie 与会话调试、优化 LCP 等

## 🚀 怎么部署

- 前置条件：Node.js LTS、npm，以及当前稳定版或更新的 Chrome
- 在 MCP 客户端配置里加入：`"command": "npx", "args": ["-y", "chrome-devtools-mcp@latest"]`
- 也可以用命令行：先 `npm i chrome-devtools-mcp@latest -g`，再运行 `chrome-devtools navigate_page 1 --url "..."` 等命令
- 想关闭使用统计或更新检查，可分别加 `--no-usage-statistics`、`--no-performance-crux` 等参数，详见 README 和客户端配置指南
