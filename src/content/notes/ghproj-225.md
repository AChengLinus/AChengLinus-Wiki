---
title: "Laya：面向结构化决策的开源模型"
description: "面向结构化决策的开源模型 · NandhaKishorM/laya · ⭐ 37k"
pubDate: "2026-09-26"
heroImage: "/images/notes/nandhakishorm-laya/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 面向结构化决策的开源模型

## 📦 项目信息

- 🔗 GitHub：[NandhaKishorM/laya](https://github.com/NandhaKishorM/laya)
- ⭐ 37k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`calibration` `classification` `decision-model` `huggingface` `jev` `modernbert` `multilingual` `nlp`
- 🌐 官网：https://huggingface.co/convaiinnovations/laya

## 📝 仓库简介

Non-autoregressive System 1 decision engine. Typed choice, score and yes/no decisions over any text in a single forward pass, in 100+ languages, with a router that picks the right checkpoint per request.

## 🎯 有什么用

Laya 是一个面向结构化决策的开源模型，能直接给文本、图像、音频和视频给出带概率的类型化答案，并允许模型在不确定时选择不作出判断。适合需要在 AI 智能体或工作流里做分类、路由等判断，且希望在本机自托管运行的开发者。

## 🧩 能解决什么

- 给客服工单、邮件等做分类路由，例如判断由 billing 还是 technical 处理，并返回选项概率和预测集。
- 处理长内容（约 73k tokens 上下文），整份合同、长对话、日志可以一次读完再决策。
- 不确定时给出 abstain 和 route（auto/review），把模棱两可的样本交给人工复核，而不是硬猜。
- 不需要生成文本，一次前向计算完成决策，成本固定、结果确定；可以把任意 0.8B 到 27B 的 LLM 当作 reader 叠加决策引擎。

## 🚀 怎么部署

- 要求 Python 3.10 及以上，用 `pip install -U laya` 安装。
- 安装后 `import laya`，用 `laya.Agent(vegaml=True)` 创建智能体，调用 `agent.predict(...)` 并传入问题与选项定义即可得到答案。
- 不传参数调用 `laya.Agent()` 会加载英文编码器检查点，在英文短决策上更快；HTTP 服务、MCP、LangChain、ONNX、图像/音频等可选依赖需按 README 的 Installation details 额外安装。
