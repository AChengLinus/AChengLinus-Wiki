---
title: "clay：高性能2D UI 布局库"
description: "高性能2D UI 布局库 · nicbarker/clay · ⭐ 19k"
pubDate: "2025-03-09"
heroImage: "/images/notes/nicbarker-clay/cover.webp"
badge: "知识库"
tags: ["知识库", "设计"]
---

> 💡 高性能2D UI 布局库

## 📦 项目信息

- 🔗 GitHub：[nicbarker/clay](https://github.com/nicbarker/clay)
- ⭐ 19k star ｜ ⚖️ Zlib
- 🏷️ 仓库标签：`layout` `ui`
- 🌐 官网：https://nicbarker.com/clay

## 📝 仓库简介

High performance UI layout library in C.

## 🎯 有什么用

Clay 是一个用 C 编写的高性能 2D UI 布局库，本身不负责绘制，只计算布局。它适合需要极快布局性能、又不想引入依赖的开发者，常用于游戏引擎、嵌入式设备和浏览器（Wasm）等场景。

## 🧩 能解决什么

- 提供微秒级的布局计算，并且布局模型类似 Flex-box，支持文字换行、滚动容器和宽高比缩放等响应式布局。
- 所有代码只有一个约 4.8k 行的 clay.h，零依赖且不链接标准库；它用静态 arena 分配内存，不使用 malloc/free，8192 个元素约占 3.5MB。
- 与渲染器无关：它输出排好序的渲染图元列表，可交给任意 3D 引擎合成，示例中甚至能编译成 HTML。
- 采用类似 React 的嵌套声明式语法，并提供 Transition API，便于实现布局动画。

## 🚀 怎么部署

- 下载或克隆 clay.h，在同一个文件中先定义 `#define CLAY_IMPLEMENTATION`，再 `#include "clay.h"`。
- 用 `Clay_MinMemorySize()` 计算所需内存，用 `Clay_CreateArenaWithCapacityAndMemory()` 创建 arena，再调用 `Clay_Initialize(arena, 尺寸, 错误处理)` 完成初始化。
- 每帧在 `Clay_BeginLayout()` 和 `Clay_EndLayout()` 之间声明布局，并按需调用 `Clay_SetLayoutDimensions`、`Clay_SetPointerState` 和 `Clay_UpdateScrollContainers` 处理缩放、指针和滚动。
- 文字尺寸需要由你自己的 MeasureText 回调或 renderers 目录中的实现处理；完整步骤见 README 的 Quick Start 与 examples 目录。
