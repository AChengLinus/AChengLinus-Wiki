---
title: "Rattle：Anthropic 推出的新编程语言"
description: "Anthropic 推出的新编程语言 · anthropics/rattle · ⭐ 33k"
pubDate: "2026-12-26"
heroImage: "/images/notes/anthropics-rattle/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具"]
---

> 💡 Anthropic 推出的新编程语言

## 📦 项目信息

- 🔗 GitHub：[anthropics/rattle](https://github.com/anthropics/rattle)
- ⭐ 33k star ｜ ⚖️ Apache-2.0

## 🎯 有什么用

Rattle 是 Anthropic 推出的类 Rust、依赖类型的编程语言研究预览版，目标是让通用程序从源码到可执行字节都做到端到端形式化验证，同时编译快、产物快。适合做系统级程序、需要强正确性证明的开发者，以及让 AI 模型参与机械化证明的场景。

## 🧩 能解决什么

- 编写内存安全且可做强正确性证明的系统程序（OS 内核、驱动、运行时、分布式系统等）
- 用 `requires`/`ensures` 契约在 AnTT 证明助手中写规格与证明，并自动生成 MIR 层的证明义务
- 借助已验证的编译器后端（含自举、自托管 O3 后端）把 MIR 降到 x86 Linux 可执行文件，并保证语义保持
- 在形式化的 x86 处理器与 Linux 进程模型上运行真实内核与用户态程序（GCC、Python、nginx、Doom 等）做验证
- 配合 Agent Skills 格式的两个 skill，让 AI 模型辅助编写 Rattle 程序与证明

## 🚀 怎么部署

- 目前是研究预览：官方不维护、不接受贡献，且未做安全审计，不要用于部署或验证不受信任的代码
- 写 Rattle 程序：按 `rattle/README.md` 的 Building from source 从源码构建编译器，再读 `rattle/docs/GUIDE.md`
- 学 AnTT 看 `antt/docs/primer.md`；给 AI 模型使用可复制 `skills` 目录下的两个 skill 到工具的 skills 文件夹
- 要在 x86 处理器模型上跑二进制，按 `x86-model/README.md` 的构建说明操作，并参考 `x86-model/x86-examples/README.md` 的示例
