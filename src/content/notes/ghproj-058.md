---
title: "kaiju：GO语言的游戏引擎"
description: "GO语言的游戏引擎 · KaijuEngine/kaiju · ⭐ 4.8k"
pubDate: "2025-12-14"
heroImage: "/images/notes/kaijuengine-kaiju/cover.webp"
badge: "知识库"
tags: ["知识库", "游戏3D", "AI", "系统工具"]
---

> 💡 GO语言的游戏引擎

## 📦 项目信息

- 🔗 GitHub：[KaijuEngine/kaiju](https://github.com/KaijuEngine/kaiju)
- ⭐ 4.8k star
- 🏷️ 仓库标签：`2d-game-engine` `3d-game-engine` `ai-agents` `ai-assisted` `game-development` `game-editor` `game-engine` `gamedev`
- 🌐 官网：https://kaijuengine.com/

## 📝 仓库简介

Open source 2D and 3D game engine built with Go and Vulkan. Visual tools for artists, AI-assisted game development, built-in MCP server and Lua automation.

## 🎯 有什么用

Kaiju 是一个用 Go 编写的开源 2D/3D 游戏引擎，带有可视化编辑器和 Vulkan 渲染器，支持用 Go 或 Lua 写游戏逻辑，还能接入 AI 编码代理。适合想用现成引擎做完整游戏、而不是让 AI 从零生成游戏原型的开发者和美术爱好者。

## 🧩 能解决什么

- 想快速把游戏做出来：用现成引擎和编辑器搭关卡、写玩法，省下时间和 token 去打磨自己的游戏。
- 想让 AI 帮忙改场景：内置 Model Context Protocol (MCP) 服务器，Lua 脚本可以在编辑器或命令行里无头执行，AI 代理能看到未保存的编辑，改动会合并成一个撤销步骤。
- 想让美术也能调参数：用 Go 写组件并在 inspector 中暴露参数，用 Lua 扩展（支持热重载）给关卡设计师做工具，Go 插件可以加整个工作区。
- 想排查性能问题：官方基准测试 Jungle Ruins 使用超过 800 万次放置的 Blender 场景，并介绍如何采集 Go 执行 trace 来定位卡顿。

## 🚀 怎么部署

- 按 README 的 Build Kaiju from source 从源码构建（Windows、Linux 支持，macOS 见文档）；README 里的构建命令被截断，具体步骤请查看该节。
- 编辑器可执行文件本身也能当命令行工具用：PowerShell 里运行 `.\kaijuengine.com.exe guide`，Linux/macOS 里运行 `./kaijuengine.com guide`，即可获得离线上手引导。
- 上手路径可选：从编辑器开始、用 Go 直接做游戏，或连接 MCP 客户端；对应文档见 `docs/getting_started/` 和 `docs/engine/automation_mcp.md`。
- 在线文档在 https://kaijuengine.com/ ，另外（原文为“有”）面向 AI 代理的文档索引 `docs/llms.txt`。
