---
title: "monty：安全Python 解释器"
description: "安全Python 解释器 · pydantic/monty · ⭐ 10k"
pubDate: "2026-02-15"
heroImage: "/images/notes/pydantic-monty/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "安全"]
---

> 💡 安全Python 解释器

## 📦 项目信息

- 🔗 GitHub：[pydantic/monty](https://github.com/pydantic/monty)
- ⭐ 10k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`python` `rust` `sandbox` `sandboxing`
- 🌐 官网：https://pydantic.dev/docs/monty/

## 📝 仓库简介

A secure Python sandbox, written in Rust, for code written by AI.

## 🎯 有什么用

Monty 是用 Rust 写的安全 Python 沙箱，专门用来运行 AI 生成的代码，适合在智能体或自动化流程里需要执行模型输出 Python 代码的开发者。

## 🧩 能解决什么

- 替代基于容器的沙箱，省掉启动和网络开销：从池里取一个沙箱不到 1ms，而沙箱服务通常要 1500ms 左右。
- 隔离不可信代码：沙箱里没有文件系统、环境变量和网络，只能通过你传入的函数和挂载访问宿主机。
- 调用宿主能力：可以用外部函数和输入给沙箱里的代码喂数据，计算留在沙箱内，调用留在宿主侧。
- 支撑 Pydantic AI 的 Code Mode，支持快照和资源限制等控制手段。

## 🚀 怎么部署

- 按语言选择安装方式：`uv add pydantic-monty`（Python）、`npm install @pydantic/monty`（JS/TS）、`cargo add monty`（Rust）。
- Python 里用 `Monty()` 创建池，通过 `pool.checkout()` 取会话，再调 `session.feed_run(code, inputs=..., external_lookup=...)` 执行。
- 更多细节看 `docs/` 或官网 pydantic.dev/docs/monty 的 Quick Start（Python、JavaScript、Rust 各有一份）。
- 也可以直接用托管版的 Agent Sandboxes（跑在 Pydantic Logfire 里，每次运行都有追踪）。
