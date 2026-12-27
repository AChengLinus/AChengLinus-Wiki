---
title: "Librepods：airpods扩展工具"
description: "airpods扩展工具 · librepods-org/librepods · ⭐ 31k"
pubDate: "2025-11-29"
heroImage: "/images/notes/librepods-org-librepods/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "系统工具", "设计"]
---

> 💡 airpods扩展工具

## 📦 项目信息

- 🔗 GitHub：[librepods-org/librepods](https://github.com/librepods-org/librepods)
- ⭐ 31k star ｜ ⚖️ GPL-3.0
- 🏷️ 仓库标签：`accessiblity` `airpods` `android` `battery-monitor` `conversational-awareness` `ear-detection` `hearing-aid` `hearing-aids`

## 📝 仓库简介

AirPods liberated from Apple's ecosystem.

## 🎯 有什么用

LibrePods 是一个 AirPods 扩展工具，面向 Android 和 Linux 设备，提供与 AirPods 相关的功能支持与兼容性增强。

## 🧩 能解决什么

- 解决非 Apple 设备使用 AirPods 时功能受限的问题
- 通过 VendorID Spoofing 将设备伪装为 Apple 设备，从而解锁部分特殊功能
- 提供 Android 与 Linux 两个平台的安装与使用方案
- Android 端还提供 `android/rewrite` 分支的构建版本

## 🚀 怎么部署

- Android：按照 `/android/README.md` 中的说明安装；也可查看 `android/rewrite` 分支的 GitHub Actions 构建产物
- Linux：按照 `/linux/README.md` 中的说明安装；相关支持可参考 PR #655
- Linux 可选启用 VendorID Spoofing：编辑 `/etc/bluetooth/main.conf`，添加 `DeviceID = bluetooth:004C:0000:0000`
- Android 可选启用 VendorID Spoofing：在应用设置中开启 `act as Apple device`
