---
title: "gods-eye-view：基于公开数据的 3D 地球观测台"
description: "基于公开数据的 3D 地球观测台 · bilawalsidhu/gods-eye-view · ⭐ 70k"
pubDate: "2026-09-06"
heroImage: "/images/notes/bilawalsidhu-gods-eye-view/cover.webp"
badge: "知识库"
tags: ["知识库", "游戏3D", "AI", "数据"]
---

> 💡 基于公开数据的 3D 地球观测台

## 📦 项目信息

- 🔗 GitHub：[bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view)
- ⭐ 70k star
- 🏷️ 仓库标签：`3d-globe` `cesium` `flight-tracking` `geospatial` `geospatial-intelligence` `gis` `osint` `photogrammetry`
- 🌐 官网：https://godseyeview.ai/

## 📝 仓库简介

God's Eye View: a spy satellite simulator in your browser, except the data is real. Live open source spatial intelligence on a photorealistic 3D globe. Official site: godseyeview.ai

## 🎯 有什么用

一个基于公开数据的 3D 地球观测台：把航班应答机、船舶信标、卫星、地震、公共摄像头、无线电和发射等公开信号汇聚到同一个可交互的地球上，可点击追踪，并支持 FLIR 模式。

## 🧩 能解决什么

- 将分散的公开数据源（航班、船舶、卫星、地震、公共摄像头等）统一到一个可探索的 3D 地球上
- 点击任何卫星、飞机、船舶或公共摄像头即可实时追踪
- 本地运行无需账号或 API 密钥，开箱即用（Esri 卫星影像 + 免密钥地形，OSM 作为回退）
- 可通过添加 Cesium ion token 或 Google Maps key 获得逼真的 3D 影像与地点搜索

## 🚀 怎么部署

- 一键安装（无终端）：安装或更新 Pinokio 至 8.2 或更高版本，打开 `pinokio.co/apps/github-com-bilawalsidhu-gods-eye-view`，点击 Install 再点击 Start，启动器会自动安装锁定依赖、选择空闲本地端口并在系统浏览器中打开应用（支持 Windows/macOS/Linux）
- 终端运行：按 README 的 Quick Start 章节从终端启动项目（"Run it from the terminal"）
- 添加密钥：在应用内的 POWER UP 面板添加 Cesium ion token（个人非商业用途）或 Google Maps key（按量计费），以启用逼真 3D 与 Google 地点搜索
- 若地球渲染很卡：将 Pinokio 显示的本地服务器 URL 复制到支持硬件加速的普通浏览器中打开，而不是使用内嵌视图
