---
title: "SAM 3D：3D 建模模型"
description: "3D 建模模型 · facebookresearch/sam-3d-objects · ⭐ 7.9k"
pubDate: "2025-11-29"
heroImage: "/images/notes/facebookresearch-sam-3d-objects/cover.webp"
badge: "知识库"
tags: ["知识库", "游戏3D", "AI"]
---

> 💡 3D 建模模型

## 📦 项目信息

- 🔗 GitHub：[facebookresearch/sam-3d-objects](https://github.com/facebookresearch/sam-3d-objects)
- ⭐ 7.9k star

## 📝 仓库简介

SAM 3D Objects.

## 🎯 有什么用

SAM 3D Objects 是 Meta 出品的 3D 重建基础模型：给定一张图片和其中的物体掩码，就能重建出完整的 3D 形状、纹理和布局。适合做 3D 建模、游戏资产制作和计算机视觉研究的开发者和研究者。

## 🧩 能解决什么

- 从单张自然图片把物体转成带姿态、形状、纹理的 3D 模型，输出可保存为 Gaussian splat（PLY）
- 在遮挡、杂物多、物体小、姿态怪的真实场景里重建，这是它的强项
- 支持同一张图里多个物体的批量重建，适合快速搭建游戏或展示用的 3D 资产
- 可以与 SAM 3D Body 配合，把人体网格和物体网格对齐到同一坐标系

## 🚀 怎么部署

- 先按 README 指向的 `doc/setup.md` 完成环境安装
- 快速体验：直接运行 `python demo.py`，或参考 `notebook/demo_single_object.ipynb`（单物体）和 `notebook/demo_multi_object.ipynb`（多物体）
- 在代码中调用 `Inference(config_path, compile=False)`，其中 `config_path` 为 `checkpoints/hf/pipeline.yaml`，传入图片和掩码即可得到结果
- 模型权重和代码采用 SAM License，权重需按 README 说明获取，详情以仓库 Quick Start 为准
