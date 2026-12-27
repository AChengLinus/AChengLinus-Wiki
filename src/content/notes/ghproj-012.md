---
title: "Step-Video-T2V：开源多模态模型"
description: "开源多模态模型 · stepfun-ai/Step-Video-T2V · ⭐ 3.2k"
pubDate: "2025-02-23"
heroImage: "/images/notes/stepfun-ai-step-video-t2v/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "音视频"]
---

> 💡 开源多模态模型

## 📦 项目信息

- 🔗 GitHub：[stepfun-ai/Step-Video-T2V](https://github.com/stepfun-ai/Step-Video-T2V)
- ⭐ 3.2k star ｜ ⚖️ MIT

## 🎯 有什么用

Step-Video-T2V 是阶跃星辰开源的一个文生视频模型，30B 参数，能根据中英文提示词生成最长 204 帧的视频，适合做 AI 视频生成研究、评测和二次开发的团队。

## 🧩 能解决什么

- 从文本提示词直接生成视频，中文和英文提示都能处理
- 通过 Video-DPO 后训练减少画面伪影，让视频更平滑真实
- 用深度压缩的 Video-VAE（16x16 空间、8x 时间压缩）降低训练和推理开销，另有 Turbo 版本可选
- 提供自建的评测基准 Step-Video-T2V-Eval，方便横向对比开源与商用引擎的效果

## 🚀 怎么部署

- 安装步骤、依赖和启动命令请以仓库 README 的 Model Usage / Quick Start 章节为准；我拿到的 README 摘录里没有安装命令
- 模型权重从 HuggingFace 下载：`stepfun-ai/stepvideo-t2v` 和 `stepfun-ai/stepvideo-t2v-turbo`
- 不想本地部署可以先用官方网页版在线体验：https://yuewen.cn/videos
- 注意这是 30B 参数的大模型，本地运行对显存和硬件要求较高，请先确认 README 中的硬件说明
