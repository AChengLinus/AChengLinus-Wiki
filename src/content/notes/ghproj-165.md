---
title: "cosmos：NVIDIA 物理AI世界模型平台"
description: "NVIDIA 物理AI世界模型平台 · NVIDIA/cosmos · ⭐ 13k"
pubDate: "2026-06-20"
heroImage: "/images/notes/nvidia-cosmos/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "机器人", "编程工具"]
---

> 💡 NVIDIA 物理AI世界模型平台

## 📦 项目信息

- 🔗 GitHub：[NVIDIA/cosmos](https://github.com/NVIDIA/cosmos)
- ⭐ 13k star
- 🌐 官网：https://www.nvidia.com/en-us/ai/cosmos/

## 📝 仓库简介

NVIDIA Cosmos is an open platform of world models, datasets, and tools that enables developers to build Physical AI for robots, autonomous vehicles, smart infrastructure, and more.

## 🎯 有什么用

NVIDIA Cosmos 是一个面向物理 AI（机器人、自动驾驶、智能制造、医疗、农业等）的开源世界模型平台。核心是 Cosmos 3 系列全模态世界模型：Reasoner 负责看懂场景、做任务规划，Generator 负责生成视频、音频和动作。适合做具身智能、驾驶仿真和合成数据的开发者使用。

## 🧩 能解决什么

- 物理感知的视频生成与未来预测，比如牛顿摆这类带物理规律的模拟
- 为自动驾驶、机器人提供世界仿真和合成训练数据
- 动作策略（policy）训练与评测，如机器人抓取/操作任务
- 复杂场景下的世界推理与风险预判，如行车中预测可能冲出的行人
- 提供数据整理、训练基础设施和模型评测工具链，覆盖从数据到部署的全流程

## 🚀 怎么部署

- 想快速体验，可先在浏览器中试用，无需安装：https://build.nvidia.com/nvidia/cosmos3-nano
- 按 README 的 Quickstart 和「Generate your first video」章节走第一步，具体安装命令以 README 为准
- 模型权重从 Hugging Face 的 Cosmos 3 合集获取，训练/微调可用 Cosmos Framework（支持 SFT、LoRA、RL、蒸馏）
- 端侧实时部署可用 Cosmos3-Edge（4B 规模，支持 Jetson AGX Orin/Thor、RTX Pro 6000）
