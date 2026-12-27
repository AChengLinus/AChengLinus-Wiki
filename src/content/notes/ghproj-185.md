---
title: "exercises-dataset：1324 个健身动作数据集"
description: "1324 个健身动作数据集 · hasaneyldrm/exercises-dataset · ⭐ 25k"
pubDate: "2026-07-18"
heroImage: "/images/notes/hasaneyldrm-exercises-dataset/cover.webp"
badge: "知识库"
tags: ["知识库", "数据", "AI", "设计"]
---

> 💡 1324 个健身动作数据集

## 📦 项目信息

- 🔗 GitHub：[hasaneyldrm/exercises-dataset](https://github.com/hasaneyldrm/exercises-dataset)
- ⭐ 25k star
- 🏷️ 仓库标签：`dataset` `exercise-database` `exercises` `fitness` `fitness-app` `gym` `json` `logpress`

## 📝 仓库简介

1,324-exercise fitness dataset — animation GIFs, 180×180 thumbnails, muscle-group & equipment data, and step-by-step instructions in 6 languages. The exercise data layer behind the LogPress app.

## 🎯 有什么用

这是包含 1324 个健身动作的数据集，每个动作都配有动画 GIF、180×180 缩略图，以及分类、目标肌群、器械和 10 种语言的分步说明，适合开发健身 App、做动作推荐、动作识别或健康研究的开发者和研究者。

## 🧩 能解决什么

- 搭建健身和训练计划类应用，直接用它作为动作数据的底层库
- 做动作识别、推荐或健康相关的机器学习项目与调研
- 在不用写后端的情况下，通过 `index.html` 在浏览器中按分类、器械、目标肌群搜索和筛选动作
- 借助 `setup.html` 生成的建表 SQL 和多种语言的 API 调用示例，把数据接入自己的数据库或 REST 接口

## 🚀 怎么部署

- 直接在浏览器中打开 `index.html`（动作浏览器）或 `setup.html`（集成指南），不需要服务器
- 数据层位于 `data/exercises.json`，它是包含 1324 条记录的 JSON 数组，并配有 `data/exercises.schema.json` 定义结构，可以导入自己的后端
- 按 `setup.html` 的步骤执行建表 SQL，生成 1324 条 INSERT 语句并导入数据库，再复制对应语言（JavaScript/Python/C#/Java/PHP/Go/cURL）的示例调用 API
- 媒体素材版权归 Gym visual，使用前请查看仓库的 `LICENSE` 与 `NOTICE.md` 中的条款
