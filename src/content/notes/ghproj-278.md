---
title: "GNM：谷歌开源的 3D 数字人模型"
description: "谷歌开源的 3D 数字人模型 · google/GNM · ⭐ 10k"
pubDate: "2026-12-26"
heroImage: "/images/notes/google-gnm/cover.webp"
badge: "知识库"
tags: ["知识库", "游戏3D", "AI"]
---

> 💡 谷歌开源的 3D 数字人模型

## 📦 项目信息

- 🔗 GitHub：[google/GNM](https://github.com/google/GNM)
- ⭐ 10k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`3dmm` `digital-human` `gnm` `parametric-model`
- 🌐 官网：https://google.github.io/GNM/

## 📝 仓库简介

An open ecosystem of parametric human models and perception stacks, starting with GNM Head.

## 🎯 有什么用

谷歌开源的参数化 3D 数字人模型家族（GNM），用统计模型表示人体几何与外观，适合做计算机视觉、图形学和生成式 AI 的开发者与研究者。

## 🧩 能解决什么

- 生成高保真的 3D 人头模型，可控制皮肤、眼球、牙齿和舌头，并支持语义参数采样
- 提供全身、头部与手部统一建模的预览版 GNM Body，支持分离开的骨骼与软组织结构身份、表情和关节姿态
- 从单目 RGB 图像或视频推断并拟合出可表达 3D 人头网格（GNM Head Prediction）
- 支持 NumPy、JAX、PyTorch、TensorFlow 多种框架后端，Apache 2.0 允许商用和非商用

## 🚀 怎么部署

- 需 Python 3.12+，建议先建干净虚拟环境：`mamba create -n gnm python=3.12` 再 `mamba activate gnm`
- 渲染依赖 Mitsuba，默认使用 Dr.Jit 的 `llvm_ad_rgb` CPU 后端，需要 LLVM >= 15（NVIDIA GPU 可传 `device=RenderDevice.GPU`），Linux 通常会自动识别系统 LLVM
- 运行 GNM Head Prediction 还需 `ffmpeg` 等运行时依赖，具体以根目录 `README.md` 的安装指南和各子包 README 为准
- 详细的模块安装与示例请参照 `gnm/shape/README.md`（Shape）和 `gnm/prediction/README.md`（Prediction）
