---
title: "text-to-cad：CAD 的 Agent Skills 技能库"
description: "CAD 的 Agent Skills 技能库 · earthtojake/text-to-cad · ⭐ 29k"
pubDate: "2026-09-19"
heroImage: "/images/notes/earthtojake-text-to-cad/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "机器人", "设计"]
---

> 💡 CAD 的 Agent Skills 技能库

## 📦 项目信息

- 🔗 GitHub：[earthtojake/text-to-cad](https://github.com/earthtojake/text-to-cad)
- ⭐ 29k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agents` `ai-agents` `cad` `mechanical-engineering` `robotics` `step` `stl` `stp`
- 🌐 官网：https://www.texttocad.dev

## 📝 仓库简介

Design physical products with AI.

## 🎯 有什么用

text-to-cad 是一个面向 AI 编程 Agent 的 CAD 技能库，让 Agent 通过写 Python 脚本生成三维零件与装配体，并导出 STEP、GLB、STL、3MF 等格式。适合机械工程师、硬件/机器人开发者等想把设计流程交给 AI Agent 的人。

## 🧩 能解决什么

- 用自然语言让 Agent 生成零件和装配体模型，并支持关节和动画
- 做可制造性检查（能否机加工、折弯、注塑、3D 打印）和基于 CalculiX 的应力校核
- 生成带尺寸标注的工程图纸 PDF 和 Blender 渲染图、转盘视频
- 设计 KiCad 电路板，并检查 ERC/DRC、导出生产文件；还能输出机器人 URDF/SRDF/MJCF 描述
- 对接 SendCutSend 钣金/激光切割检查，以及 OrcaSlicer 切片并发送到 Bambu 打印

## 🚀 怎么部署

- macOS/Linux 一行安装：`curl -fsSL https://texttocad.dev/install.sh | sh`
- Windows PowerShell：`irm https://www.texttocad.dev/install.ps1 | iex`
- 安装脚本会补装 uv、安装 `cad` 命令行工具，并自动把插件装到本机已识别的 Agent 应用（如 Claude Code、Codex、Cursor、Gemini CLI 等），同时开启自动更新
- Kimi Code 需手动安装；手动逐应用安装、更新和卸载方式见仓库 `docs/install.md`
