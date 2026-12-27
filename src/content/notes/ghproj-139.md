---
title: "Hackingtool：一站式黑客工具箱"
description: "一站式黑客工具箱 · Z4nzu/hackingtool · ⭐ 83k"
pubDate: "2026-05-02"
heroImage: "/images/notes/z4nzu-hackingtool/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "安全", "系统工具"]
---

> 💡 一站式黑客工具箱

## 📦 项目信息

- 🔗 GitHub：[Z4nzu/hackingtool](https://github.com/Z4nzu/hackingtool)
- ⭐ 83k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`ai-all-in-one-hackingtool` `ai-hacking` `ai-security-tool` `ai-security-tools` `allinonehackingtool` `besthackingtool` `ctf-tools` `ddos-attack-tool`

## 📝 仓库简介

ALL IN ONE Hacking Tool For Hackers.

## 🎯 有什么用

Hackingtool 是一个面向授权安全测试的综合工具箱：它聚合了 219 款工具，覆盖 21 个类别，并提供了一个 AI 层，把用自然语言说出的需求转换成对应的工具和具体命令。它适合渗透测试人员、红队和蓝队/SOC 与 DFIR 分析人员、OSINT 研究者、漏洞赏金猎人、CTF 选手和安全专业的学生。

## 🧩 能解决什么

- 把“要做什么”用大白话说出来，就能对应到合适的工具和现成命令，不用翻遍 Git 仓库找工具。
- 覆盖侦察、OSINT、Web、无线、钓鱼、取证、后渗透等 21 个类别；通过交互式控制台搜索、安装并运行其中的工具。
- 目录里没有合适工具时，`/find` 先搜索本地目录，再搜索 GitHub API，并列出真实在维护的项目以及排序理由。
- `/goal` 可以按步骤规划一次测试目标，随后汇总发现并起草测试报告；默认情况下，它不会自动执行命令，也不需要强制的 sudo。

## 🚀 怎么部署

- 项目基于 Python 3.10+，支持 Linux、Kali、Parrot、macOS；具体步骤见 README 的 Installation 章节。
- 推荐方式是用 `pipx` 从源码安装；另有开发模式和 `Docker` 方式可选。
- 如果要用 AI 功能，需要自备 API key 或使用本地模型，相关配置位于 Settings and the AI layer。
- 首次安装后，可以参照 README 的 Quick Commands 和 docs/HOW-TO-USE.md 入门。
