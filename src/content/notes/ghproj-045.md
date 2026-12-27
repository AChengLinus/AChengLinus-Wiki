---
title: "PlayCanvas Engine：Web 原生 3D 引擎"
description: "Web 原生 3D 引擎 · playcanvas/engine · ⭐ 18k"
pubDate: "2025-11-29"
heroImage: "/images/notes/playcanvas-engine/cover.webp"
badge: "知识库"
tags: ["知识库", "游戏3D", "设计"]
---

> 💡 Web 原生 3D 引擎

## 📦 项目信息

- 🔗 GitHub：[playcanvas/engine](https://github.com/playcanvas/engine)
- ⭐ 18k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`3d-gaussian-splatting` `3dgs` `game-development` `game-engine` `gamedev` `gaussian-splatting` `gltf` `hacktoberfest`
- 🌐 官网：https://playcanvas.com

## 📝 仓库简介

Open-source web graphics engine built on WebGPU and WebGL2

## 🎯 有什么用

PlayCanvas 是一个基于 WebGPU 和 WebGL2 的开源 Web 3D 引擎，用来在浏览器里做可交互的 2D/3D 应用、游戏和可视化。适合做网页 3D 的开发者，以及需要跨设备运行、又不想依赖本地安装的团队。

## 🧩 能解决什么

- 在浏览器里搭建 3D 场景：PBR 材质、集群光照、软阴影、WebGPU 计算着色器
- 做带后期特效的画面：bloom、SSAO、TAA、景深、调色等 HDR 管线
- 接入 3D Gaussian Splatting 的加载、流式传输与渲染
- 补全游戏常用能力：ammo.js 物理、状态机动画、粒子、3D 音频、输入、XR、UI
- 用 glTF 2.0 配合 Draco/Meshopt/Basis 压缩做资源异步流式加载

## 🚀 怎么部署

- 用 npm 安装：`npm install playcanvas`
- 或者用脚手架快速建项目：`npm create playcanvas@latest`
- 包自带 TypeScript 声明，也可以不打包，直接通过 import map 加 CDN 版本运行（见 README 中的 Using the Engine Standalone）
- 最小示例：`import * as pc from 'playcanvas'`，调用 `pc.createGraphicsDevice` 创建 WebGPU 优先、回退 WebGL2 的设备，再 `app.start()` 启动
