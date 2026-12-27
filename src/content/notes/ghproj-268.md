---
title: "PaperOrchestra：多 Agent 论文写作框架"
description: "多 Agent 论文写作框架 · google-research/paper-orchestra · ⭐ 8.4k"
pubDate: "2026-11-28"
heroImage: "/images/notes/google-research-paper-orchestra/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 多 Agent 论文写作框架

## 📦 项目信息

- 🔗 GitHub：[google-research/paper-orchestra](https://github.com/google-research/paper-orchestra)
- ⭐ 8.4k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`ai-research-assistant` `multi-agent-systems`
- 🌐 官网：https://yiwen-song.github.io/paper_orchestra/

## 📝 仓库简介

PaperOrchestra is a multi-agent framework for automated AI research paper writing.

## 🎯 有什么用

PaperOrchestra 是 Google Cloud AI Research 开源的多 Agent 论文写作框架，能把零散的想法和实验日志自动转成可投稿的 LaTeX 稿件。适合想把研究工作快速整理成论文的 AI 科研人员和团队。

## 🧩 能解决什么

- 根据原始研究材料自动生成论文大纲并组织章节写作，省去从零搭骨架的工夫。
- 自动检索、筛选并整合相关文献，补上文献综述这块最费时的工作。
- 支持根据代码生成图表，也可纳入概念示意图，减少排版绘图的手工活。
- 按目标会议模板输出可投稿的 LaTeX 稿件，自动适配不同会议格式。

## 🚀 怎么部署

- 用 Conda 建环境：`conda create -n paper_orchestra python=3.11`，激活后 `pip install -r requirements.txt`。
- 在项目根目录建 `.env`，按需填 `SEMANTIC_SCHOLAR_API_KEY`、`OPENAI_API_KEY`、`GEMINI_API_KEY` 或 Vertex AI 相关配置；要跑 demo 发邮件还需 `SMTP_EMAIL`、`SMTP_PASSWORD`。
- 运行：`./paper_writing_cli.sh`，或直接用 Python CLI：`python paper_writing_cli.py --raw_materials_dir ... --latex_template_dir ... --output_dir ... --use_plotting true`。
- 数据集未随仓库提供，需另行下载后放到 `datasets/` 目录；交互式 Streamlit demo 的启动方式见 `frontend/README.md`。
