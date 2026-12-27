---
title: "See-through：动漫角色图拆成可编辑分层素材"
description: "动漫角色图拆成可编辑分层素材 · shitagaki-lab/see-through · ⭐ 6.5k"
pubDate: "2026-11-07"
heroImage: "/images/notes/shitagaki-lab-see-through/cover.webp"
badge: "知识库"
tags: ["知识库", "设计"]
---

> 💡 动漫角色图拆成可编辑分层素材

## 📦 项目信息

- 🔗 GitHub：[shitagaki-lab/see-through](https://github.com/shitagaki-lab/see-through)
- ⭐ 6.5k star ｜ ⚖️ Apache-2.0

## 📝 仓库简介

"Single-image Layer Decomposition for Anime Characters" (SIGGRAPH 2026 Conference Paper)

## 🎯 有什么用

把一张静态动漫角色插画自动拆成可编辑的分层素材（PSD），最多可分出 23 层，覆盖头发、脸、眼睛、服装、配饰等，并推断绘制顺序。适合 Live2D 建模、动画制作、插画二次创作的设计师和开发者。

## 🧩 能解决什么

- 单张图就能拆层，不用手动画遮罩、一层层抠，省掉重复劳动
- 各层都做了补全（inpainted），抠掉遮挡后不会露空白，便于改姿势或做形变
- 自动推断图层前后关系和绘制顺序，可直接搭 2.5D 模型
- 提供 HuggingFace（ZeroGPU）和 ModelScope 在线演示，不想本地装环境也能先试效果

## 🚀 怎么部署

- 建环境：`conda create -n see_through python=3.12 -y` 并激活
- 装 PyTorch（README 示例为 CUDA 12.8）：`pip install torch==2.8.0+cu128 torchvision==0.23.0+cu128 torchaudio==2.8.0+cu128 --index-url https://download.pytorch.org/whl/cu128`；aarch64 用户改用 torch>=2.9.0，AMD 用户按本地 ROCm 版本装对应 wheel
- 装依赖：`pip install -r requirements.txt`，再建资源软链 `ln -sf common/assets assets`
- 可选插件按需装：人体部位解析（detectron2）、SAM2、mmdet 实例分割；在仓库根目录运行主流程 `inference/scripts/inference_psd.py`，模型从 HuggingFace 下载（LayerDiff 3D、Marigold Depth、SAM Body Parsing）
