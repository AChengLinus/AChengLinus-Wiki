---
title: "security-audit-skill：Cloudflare 的代码安全审计 Skill"
description: "Cloudflare 的代码安全审计 Skill · cloudflare/security-audit-skill · ⭐ 90k"
pubDate: "2026-09-26"
heroImage: "/images/notes/cloudflare-security-audit-skill/cover.webp"
badge: "知识库"
tags: ["知识库", "安全", "编程工具", "AI"]
---

> 💡 Cloudflare 的代码安全审计 Skill

## 📦 项目信息

- 🔗 GitHub：[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)
- ⭐ 90k star ｜ ⚖️ MIT

## 📝 仓库简介

A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings

## 🎯 有什么用

这是 Cloudflare 开源的一个编码 Agent Skill，能把你的 AI 编程助手变成安全审计员：通读整个代码库找安全缺陷，在 CI 里对照审计结果审查每次改动，还能用多个隔离 Agent 复现可疑问题。适合想给项目做代码安全审计、又不想自己搭一整套漏洞挖掘工具的研发和安全团队。

## 🧩 能解决什么

- 对中大型仓库做全量安全审计，产出报告：每条缺陷都带攻击路径、影响、修复建议，以及第二方独立复核的结论
- 在 CI 中针对分支相对 main 的改动做安全审查，避免新代码引入问题
- 为仓库自动撰写威胁模型文件
- 需要深挖时启用六阶段多 Agent 工作流，在沙箱中复现发现的问题；同一份代码跑两次可以拿到不同缺陷，再合并成一份报告
- 不信任的代码不用在本机直接跑，可以放进一次性容器或虚拟机里审计

## 🚀 怎么部署

- 前提条件：具备 sub-agent 能力的编码 Agent（OpenCode、Claude Code、Codex、GitHub Copilot、Pi / oh-my-pi）、Node.js 18+ 和 git
- 克隆仓库 `git clone https://github.com/cloudflare/security-audit-skill.git ~/src/security-audit-skill`，再把 `skills/security-audit` 复制（不是软链）到你所用 harness 的 skills 目录，例如 Claude Code 的 `~/.claude/skills/`、OpenCode 的 `~/.config/opencode/skills/`，并用 `ls "$SKILLS/security-audit/SKILL.md"` 确认
- 在仓库外的目录启动 Agent，然后直接说 `security audit this codebase` 或 `security review of this branch against main`；Agent 会先说明计划、Agent 数量和预估开销，征得同意后开始
- 建议按 README 的「Running in a container」用 Docker/Podman 运行：仓库以只读方式挂载、只给一个可写输出目录、仅放行模型提供方的网络、不要挂载家目录；细节见 `containers/README.md`
