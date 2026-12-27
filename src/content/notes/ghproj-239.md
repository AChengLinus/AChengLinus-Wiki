---
title: "openGym：可自部署的健身应用"
description: "可自部署的健身应用 · DuarteSantos8/openGym · ⭐ 28k"
pubDate: "2026-10-11"
heroImage: "/images/notes/duartesantos8-opengym/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "安全", "效率工具"]
---

> 💡 可自部署的健身应用

## 📦 项目信息

- 🔗 GitHub：[DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym)
- ⭐ 28k star ｜ ⚖️ AGPL-3.0
- 🏷️ 仓库标签：`apple-watch` `bodyweight` `docker` `fitness` `fitness-tracker` `gym` `health` `ios`
- 🌐 官网：https://opengym.ch

## 📝 仓库简介

Open-source gym & body-weight tracker, now in the App Store (iPhone + Apple Watch) and as an Android APK. Plan routines, log workouts, see which muscles are trained, import from Strong/Hevy/FitNotes. Self-host it or use it on the phone alone.

## 🎯 有什么用

openGym 是一个可以自己部署的健身和训练记录应用：训练计划、动作库和训练数据都存在你自己的服务器上，同时具备手机 App 的体验，包括离线可用、多端同步和主屏幕安装。它适合重视数据隐私、不想被订阅绑定、愿意自己用 Docker 维护服务的个人健身爱好者。

## 🧩 能解决什么

- 数据归自己：把数据保存在自己控制的目录里，不用注册别人服务器的账号，也没有订阅、广告和遥测数据收集。
- 训练计划：按周几安排 routine，动作库有 5600+ 个动作并带动画演示，可按肌群和自有器械筛选；内置 Push/Pull/Legs、Upper/Lower、Full Body、5×5 四套可直接编辑的入门计划，也支持 A/B/C 轮换排期。
- 训练记录：训练过程有引导，重量自动沿用上次记录，有休息计时和 PR 提示，可记录 RIR/RPE 强度、杠铃片重量计算，以及多间健身房的器械配置；也支持超级组、递减组、计时动作等进阶练法。
- 自建动作：支持添加自己的动作，并附带图片或视频，上传前会在设备端移除位置信息。

## 🚀 怎么部署

- 用 Docker 自托管：README 说一条 `docker compose up` 就能跑起来，具体步骤见仓库的 `docs/SELF_HOSTING.md`。
- 先试用：在浏览器中打开 demo（https://opengym.ch/demo/），就可以体验真实应用和示例数据，不需要安装。
- 客户端：iOS 版在 App Store 下载；Android 版从 `releases/latest` 下载 APK。
- 项目采用 AGPL-3.0 协议，可以 fork 后自行修改。
