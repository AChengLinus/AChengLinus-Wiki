---
title: "bitchat：去中心化离线聊天应用"
description: "去中心化离线聊天应用 · permissionlesstech/bitchat · ⭐ 37k"
pubDate: "2026-08-01"
heroImage: "/images/notes/permissionlesstech-bitchat/cover.webp"
badge: "知识库"
tags: ["知识库", "数据", "系统工具"]
---

> 💡 去中心化离线聊天应用

## 📦 项目信息

- 🔗 GitHub：[permissionlesstech/bitchat](https://github.com/permissionlesstech/bitchat)
- ⭐ 37k star ｜ ⚖️ Unlicense
- 🏷️ 仓库标签：`bluetooth` `bluetooth-le` `decentralized` `e2e-encryption` `ios` `macos` `mesh-network` `messaging`

## 📝 仓库简介

bluetooth mesh chat, IRC vibes.

## 🎯 有什么用

一款去中心化的点对点聊天应用，采用双传输架构：用本地蓝牙 mesh 网络实现离线通信，并通过互联网上的 Nostr 协议连接全球。无需账号、手机号和中心服务器。

## 🧩 能解决什么

- 无需注册或手机号即可通信，没有中心服务器，降低被追踪与审查的风险
- 蓝牙 mesh 让附近设备在无网络环境下也能离线聊天
- Nostr 中继网络提供全球可达的互联网通信，并支持基于 geohash 的位置频道
- 端到端加密与前向保密，媒体文件在本地用 AES-256-GCM 加密后再经 Tor 上传至 Blossom 服务器
- 传输不可用时消息自动排队，待连接恢复后自动投递；另有 UWB、Wi-Fi、LoRa 等可选无线电层

## 🚀 怎么部署

- 从官方 App Store 或 Play Store 安装，或自行验证源码后从源码构建
- 用 Xcode 打开工程：`open bitchat.xcodeproj`；如需真机签名，先执行 `cp Configs/Local.xcconfig.example Configs/Local.xcconfig`，并把示例中的 Team ID 替换为你的 Apple Developer Team ID
- 运行测试：`swift test`；iOS 模拟器测试用 `xcodebuild -project bitchat.xcodeproj -scheme "bitchat (iOS)" -sdk iphonesimulator -destination 'platform=iOS Simulator,name=iPhone 17' test`；如果该模拟器不可用，就用 `xcodebuild -showdestinations` 查看可用模拟器
- 使用 just：先运行 `brew install just`，再运行 `just check` 和 `just run`；其中 `just build` 和 `just run` 使用 `bitchat (macOS)` scheme，并输出到 `.DerivedData/` 目录
