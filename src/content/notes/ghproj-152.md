---
title: "LingBot-Map：流式3D重建基础模型"
description: "流式3D重建基础模型 · Robbyant/lingbot-map · ⭐ 20k"
pubDate: "2026-05-23"
heroImage: "/images/notes/robbyant-lingbot-map/cover.webp"
badge: "知识库"
tags: ["知识库", "游戏3D", "AI"]
---

> 💡 流式3D重建基础模型

## 📦 项目信息

- 🔗 GitHub：[Robbyant/lingbot-map](https://github.com/Robbyant/lingbot-map)
- ⭐ 20k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`3d-reconstruction` `3d-vision` `computer-vision` `multi-view-stereo` `reconstruction` `slam`

## 📝 仓库简介

[ECCV 2026 Best Paper Award Candidate] LingBot-Map: Geometric Context Transformer for Streaming 3D Reconstruction

## 🎯 有什么用

LingBot-Map 是 Robbyant 开源的流式 3D 重建基础模型，基于 Geometric Context Transformer，输入视频流即可做前馈式三维重建。适合做机器人/自动驾驶 SLAM、长视频三维场景重建和游戏 3D 内容生产的开发者。

## 🧩 能解决什么

- 长序列流式 3D 重建：借助 paged KV cache 注意力，在 518×378 分辨率下约 20 FPS 推理，支持超过 1 万帧的长序列。
- 一站式解决几何一致性问题：通过 anchor context、pose-reference window 和 trajectory memory，把坐标锚定、稠密几何线索和远程漂移校正统一在一个流式框架里。
- 长视频场景重建：官方提供约 2.5 万帧、13 分钟室内漫游示例，以及室外、航拍、LingBot-World 等演示脚本。
- 主流基准评测：已发布 KITTI、Oxford Spires、TUM-D、ETH3D、Tanks and Temples 等数据集的评测脚本。

## 🚀 怎么部署

- 建环境：`conda create -n lingbot-map python=3.10 -y`，然后 `conda activate lingbot-map`。
- 装依赖：`pip install torch==2.8.0 torchvision==0.23.0 --index-url https://download.pytorch.org/whl/cu128`，再 `pip install -e .`；推荐再装 FlashInfer 以获得最佳流式推理性能（首次使用会 JIT 编译 CUDA kernel）。
- 运行：看 README 的 Quick Start，`python demo.py` 做交互演示；长序列可用窗口化推理，离线渲染用 `demo_render/batch_demo.py`。
- 模型权重可从 HuggingFace（robbyant/lingbot-map）或 ModelScope 下载，Apache-2.0 许可。更新版本在 lingbot-map-v2 仓库。
