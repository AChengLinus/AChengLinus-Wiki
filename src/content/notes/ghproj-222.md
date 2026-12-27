---
title: "colibri：消费级和异构硬件上运行前沿 MoE 模型"
description: "消费级和异构硬件上运行前沿 MoE 模型 · JustVugg/colibri · ⭐ 58k"
pubDate: "2026-09-19"
heroImage: "/images/notes/justvugg-colibri/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "机器人"]
---

> 💡 消费级和异构硬件上运行前沿 MoE 模型

## 📦 项目信息

- 🔗 GitHub：[JustVugg/colibri](https://github.com/JustVugg/colibri)
- ⭐ 58k star ｜ ⚖️ Apache-2.0
- 🌐 官网：https://justvugg.github.io/colibri

## 📝 仓库简介

A hierarchical inference engine for frontier MoE models: hot experts on the GPU (CUDA, Vulkan), warm ones in RAM, cold ones streamed from NVMe. Written in C, runs on the hardware you already own.

## 🎯 有什么用

colibri 是个纯 C 写的小引擎，用来在消费级电脑上运行几百亿参数的大 MoE 模型：每个 token 只调用专家的一部分，所以把模型放内存里，其余专家按需从硬盘读。适合想在普通机器上运行开源大模型、又不想依赖 GPU 的人。

## 🧩 能解决什么

- 把 744B 级别的 MoE 模型（如 GLM-5.2）放到只有 8~16 GB 内存的机器上运行，模型主体流式从磁盘读取。
- 解决没有高端显卡的问题：CPU 能跑，也能通过 Vulkan 或 CUDA 使用现成的 GPU。
- 直接读取已发布的 GGUF 文件，不用另外转换模型。
- 自带十多个引擎，覆盖语言模型、画图、决策模型，可切换不同模型。

## 🚀 怎么部署

- 先确认需要 8 GB 以上内存、22 GB 以上空闲磁盘，并且有网络连接；显卡可选。
- Windows 下载 ZIP 并解压后双击 `START-HERE.bat`；Linux/macOS 克隆仓库后执行 `./start-here.sh`，具体步骤看 README 的 Get started。
- 脚本会检测机器、推荐模型、编译或下载引擎、下载模型（支持断点续传），然后启动并打开浏览器聊天界面。
- 下次直接再次运行 `START-HERE.bat` 或 `./start-here.sh`；用 `c/coli status` 查看状态，用 `c/coli stop` 停止。
