---
title: "andrej-karpathy-skills：Karpathy 亲授的 Claude Code 使用秘籍"
description: "Karpathy 亲授的 Claude Code 使用秘籍 · forrestchang/andrej-karpathy-skills · ⭐ 243k"
pubDate: "2026-04-18"
heroImage: "/images/notes/forrestchang-andrej-karpathy-skills/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具"]
---

> 💡 Karpathy 亲授的 Claude Code 使用秘籍

## 📦 项目信息

- 🔗 GitHub：[forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills)
- ⭐ 243k star

## 📝 仓库简介

A single CLAUDE.md file to improve Claude Code behavior, derived from Andrej Karpathy's observations on LLM coding pitfalls.

## 🎯 有什么用

这是一份单个 `CLAUDE.md` 文件，把 Andrej Karpathy 对 LLM 写代码毛病的观察整理成 4 条规则，用来约束 Claude Code 的行为。适合用 Claude Code 或 Cursor 写代码、又常被 AI 改坏代码或过度设计的开发者。

## 🧩 能解决什么

- 模型自己乱猜需求、不确认就往下跑，不谈取舍也不提问
- 代码过度复杂、抽象层堆砌、100 行能写完却写了 1000 行
- 顺手改动不相干代码、删掉自己没搞懂的注释和死代码
- 需求模糊时来回澄清，缺少可验证的成功标准

## 🚀 怎么部署

- 推荐用 Claude Code 插件安装：先 `/plugin marketplace add forrestchang/andrej-karpathy-skills`，再 `/plugin install andrej-karpathy-skills@karpathy-skills`
- 也可以按项目放：新项目用 `curl -o CLAUDE.md https://raw.githubusercontent.com/forrestchang/andrej-karpathy-skills/main/CLAUDE.md` 下载；已有项目则把同一 URL 的内容追加到现有 `CLAUDE.md`
- 用 Cursor 的话，仓库自带 `.cursor/rules/karpathy-guidelines.mdc` 项目规则，具体用法见 `CURSOR.md`
- 和项目自己的规范合并使用：在 `CLAUDE.md` 里另加项目专属段落，细节看 README 的 Customization 部分
