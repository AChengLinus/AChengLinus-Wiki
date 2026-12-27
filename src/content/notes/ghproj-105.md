---
title: "RuView：WiFi 感知人体活动"
description: "WiFi 感知人体活动 · ruvnet/RuView · ⭐ 111k"
pubDate: "2026-03-07"
heroImage: "/images/notes/ruvnet-ruview/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "安全", "编程工具"]
---

> 💡 WiFi 感知人体活动

## 📦 项目信息

- 🔗 GitHub：[ruvnet/RuView](https://github.com/ruvnet/RuView)
- ⭐ 111k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`claude` `claude-code` `esp32` `firmware` `home-assistant` `home-automation` `iot` `mcp`
- 🌐 官网：https://cognitum.one

## 📝 仓库简介

π RuView turns commodity WiFi signals into real-time spatial intelligence, vital sign monitoring, and presence detection — all without a single pixel of video.

## 🎯 有什么用

RuView 是一个基于 WiFi 信号的人体感知项目，可在边缘硬件上实现存在检测、姿态估计以及呼吸和心率监测。它无需摄像头、云端或互联网。

## 🧩 能解决什么

- 通过 WiFi CSI 感知人体活动、姿态、呼吸和心率。
- 提供存在检测与睡眠、活动、跌倒风险等语义状态，并可接入智能家居。
- 使用 ESP32 节点组网，在本地边缘运行，无需摄像头和云。

## 🚀 怎么部署

- 运行 `npx @ruvnet/ruview@0.9.1 doctor` 检查本地环境，并用 `npx @ruvnet/ruview@0.9.1 guidance --topic sensing --query "model loading"` 获取指引。
- 用 `npx @ruvnet/ruview@0.9.1 devices` 查看硬件，用 `npx @ruvnet/ruview@0.9.1 esp32 --watch` 查看实时 CSI，或用 `npx @ruvnet/ruview@0.9.1 esp32 --seconds 45 --analyze` 进行分析。
- 使用多架构 Docker 镜像 `ruvnet/wifi-densepose`（amd64 + arm64）部署。
- 接入 Home Assistant 时添加 `--mqtt` 参数，或作为 Matter Bridge 配对到 Apple Home、Google Home、Alexa、SmartThings。
