---
title: "Embodied-AI-Guide：具身智能资料库"
description: "具身智能资料库 · TianxingChen/Embodied-AI-Guide · ⭐ 17k"
pubDate: "2025-12-14"
heroImage: "/images/notes/tianxingchen-embodied-ai-guide/cover.webp"
badge: "知识库"
tags: ["知识库", "机器人", "AI", "编程工具"]
---

> 💡 具身智能资料库

## 📦 项目信息

- 🔗 GitHub：[TianxingChen/Embodied-AI-Guide](https://github.com/TianxingChen/Embodied-AI-Guide)
- ⭐ 17k star
- 🏷️ 仓库标签：`embodied` `embodied-ai` `guide` `robot` `robotic` `robotics` `tutorial`
- 🌐 官网：https://github.com/TianxingChen/Embodied-AI-Guide

## 📝 仓库简介

[Lumina具身智能社区] 具身智能技术指南 Embodied-AI-Guide.

## 🎯 有什么用

面向学习与实践的具身智能中文知识库和资料索引，偏「百科全书」定位；帮助新人快速建立领域认知，并以实践项目带大家动手入门具身智能。

## 🧩 能解决什么

- 快速建立具身智能领域认知，梳理当前涉及的主要技术及不同技术能解决的问题
- 通过 RoboTwin/XPolicyLab 实践项目动手入门，覆盖仿真数据合成、环境配置、数据准备与 ACT 策略训练
- 提供算法、基础设施、控制、硬件等资料索引，便于后续深入时有头绪

## 🚀 怎么部署

- 按安装文档配置 RoboTwin 平台环境；克隆时需递归拉取子模块：`git clone --recurse-submodules https://github.com/RoboTwin-Platform/RoboTwin.git`，已克隆则执行 `git submodule update --init --recursive XPolicyLab`
- 准备数据：推荐直接下载开源轨迹，例如 `bash scripts/download_xpolicylab_data.sh beat_block_hammer`；自定义采集可运行 `bash collect_data.sh beat_block_hammer demo_clean 0`
- 训练 ACT 策略：进入 `XPolicyLab/policy/ACT`，执行 `bash install.sh`，再运行 `bash process_data.sh <bench_name> <ckpt_name> <env_cfg_type> <action_type>` 和 `bash train.sh <bench_name> <ckpt_name> <env_cfg_type> <action_type> <seed> <gpu_id>`
