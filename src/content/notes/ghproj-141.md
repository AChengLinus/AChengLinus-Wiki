---
title: "awesome-codex-skills：Codex 技能生态精选"
description: "Codex 技能生态精选 · ComposioHQ/awesome-codex-skills · ⭐ 18k"
pubDate: "2026-05-02"
heroImage: "/images/notes/composiohq-awesome-codex-skills/cover.webp"
badge: "知识库"
tags: ["知识库", "编程工具", "AI"]
---

> 💡 Codex 技能生态精选

## 📦 项目信息

- 🔗 GitHub：[ComposioHQ/awesome-codex-skills](https://github.com/ComposioHQ/awesome-codex-skills)
- ⭐ 18k star
- 🏷️ 仓库标签：`awesome` `awesome-lists` `awesome-resources` `codex` `codex-cli` `codex-skills` `coding-agent-skills` `coding-agents`

## 📝 仓库简介

A curated list of practical Codex skills for automating workflows across the Codex CLI and API.

## 🎯 有什么用

ComposioHQ 维护的 Codex 技能精选清单，收录一批可直接装进 Codex CLI/API 的实用技能，适合想让 Codex 按固定套路自动干活的开发者。

## 🧩 能解决什么

- 给 Codex 补充现成技能，减少每次重复写提示词：如临时会议纪要、表格公式助手、代码迁移批量改造。
- 覆盖开发与代码工具、效率协作、写作沟通、数据分析、元工具等分类，方便按场景挑选。
- 提供技能安装器和手动安装两种方式，装完重启 Codex，就能按 `description` 自动触发匹配技能。
- 由生态各方贡献技能，可直接参考或提交 PR，按清单中的 GitHub 链接安装社区技能。

## 🚀 怎么部署

- 克隆仓库：`git clone https://github.com/ComposioHQ/awesome-codex-skills.git`，然后进入目录执行安装脚本：`python skill-installer/scripts/install-skill-from-github.py --repo ComposioHQ/awesome-codex-skills --path <技能名>`，技能会装到 `$CODEX_HOME/skills`（默认 `~/.codex/skills`）。
- 手动安装：把想要的技能文件夹复制到 `$CODEX_HOME/skills/`（默认 `~/.codex/skills/`）。
- 安装后重启 Codex 加载新技能元数据，下次会话描述任务或直接点名技能即可触发。
- 部分社区技能的安装命令已写在 README 的 Skills 条目里（如 brooks-lint、codebase-recon），更多细节见 README 的 Quickstart 说明。
