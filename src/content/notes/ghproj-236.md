---
title: "AnyPS5：将 PS5 游戏移植到电脑工具"
description: "将 PS5 游戏移植到电脑工具 · boykopovar/AnyPS5 · ⭐ 64k"
pubDate: "2026-10-11"
heroImage: "/images/notes/boykopovar-anyps5/cover.webp"
badge: "知识库"
tags: ["知识库", "游戏3D", "系统工具", "设计"]
---

> 💡 将 PS5 游戏移植到电脑工具

## 📦 项目信息

- 🔗 GitHub：[boykopovar/AnyPS5](https://github.com/boykopovar/AnyPS5)
- ⭐ 64k star ｜ ⚖️ GPL-2.0
- 🏷️ 仓库标签：`anyps5` `dynamic-library` `game-porting` `ps5` `ps5-tools` `spir-v` `vulkan`
- 🌐 官网：https://anyps5.gg

## 📝 仓库简介

Tool for automatic PS5 executables porting to Linux and Windows

## 🎯 有什么用

AnyPS5 是一个把 PS5 可执行文件自动移植到 Linux 和 Windows 的工具，通过 relinker 转换成目标系统的原生格式，不做模拟、也不起独立运行时进程。适合想研究 PS5 游戏移植、兼容性和游戏保存的开发者。

## 🧩 能解决什么

- 将 PS5 可执行文件重链接为 Linux 或 Windows 的原生可执行格式
- 提供系统 prx 库的实现，供动态链接使用，避免依赖模拟器
- 自带着色器重编译器，可把 PS5 着色器转成 SPIR-V
- 用本地诊断工具查看运行报告和性能追踪（`tools/diagnostics.py`）
- 支持 SDL 手柄映射，并可用 `anyps5-input.ini` 配置键盘鼠标操作

## 🚀 怎么部署

- 想快速试用的，可以直接用网页版转换器，文件不上传、留在本地
- 没有在 README 摘录中给出构建命令，编译步骤请参考 `docs/dev/BUILD.md`，使用方式见 `docs/user/USAGE.md`
- 只包含 relinker 的构建也能在 macOS（含 Apple silicon）上运行
- 诊断工具需要 Python 3.10 以上：`python tools/diagnostics.py summary docs/run-report-fixtures/stop-missing-function.json --json`
