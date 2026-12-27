---
title: "i-have-adhd：让 AI 编程助手输出更直接"
description: "让 AI 编程助手输出更直接 · ayghri/i-have-adhd · ⭐ 68k"
pubDate: "2026-09-19"
heroImage: "/images/notes/ayghri-i-have-adhd/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "效率工具"]
---

> 💡 让 AI 编程助手输出更直接

## 📦 项目信息

- 🔗 GitHub：[ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd)
- ⭐ 68k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`adhd` `claude-` `claude-code-plugin` `claude-skills` `developer-tools` `productivity`

## 📝 仓库简介

A skill to stop your coding agent from burying the answer. ADHD-friendly output.

## 🎯 有什么用

这是一个给 AI 编程助手用的 skill（技能或插件），让助手把答案放在最前面：先给行动，步骤编号，并去掉“好问题”“希望有帮助”之类的客套和铺垫。适合嫌 AI 回复啰嗦、只想快速拿到下一步操作的人。

## 🧩 能解决什么

- 回答里客套话和铺垫太多，真正要做的事被埋在长篇大论中，于是把下一步动作放到开头。
- 多步骤任务说不清楚，它强制编号，并控制在 5 条以内。
- 一轮对话结束后，不知道下一步该做什么，因此每轮重申当前状态，结尾给一个具体的下一步。
- 遇错时容易被吓到，也怕只得到含糊的时间估计，因此错误用平铺直叙的方式说，时间估计用分钟数说清楚。

## 🚀 怎么部署

- 在 CLI 提示词里直接粘贴：`Install the i-have-adhd skill/plugin from https://github.com/ayghri/i-have-adhd, refer to the repo's AGENTS.md for instructions.`
- 或按仓库 INSTALL.md 里的安装说明操作。
- 在 Claude 环境中，也可以先移除上游副本，再添加自己的 fork：先执行 `claude plugin marketplace remove i-have-adhd`，再执行 `claude plugin marketplace add <your-username>/i-have-adhd`，最后执行 `claude plugin install i-have-adhd@i-have-adhd`；重启助手后重新调用 `/i-have-adhd`。
- 想调整规则，可以 fork 后改 `skills/i-have-adhd/SKILL.md`，再按上面的方式装入自己的版本。
