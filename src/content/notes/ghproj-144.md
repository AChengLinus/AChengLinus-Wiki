---
title: "financial-services：Anthropic 的金融行业 Agent 集合"
description: "Anthropic 的金融行业 Agent 集合 · anthropics/financial-services · ⭐ 42k"
pubDate: "2026-05-16"
heroImage: "/images/notes/anthropics-financial-services/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 Anthropic 的金融行业 Agent 集合

## 📦 项目信息

- 🔗 GitHub：[anthropics/financial-services](https://github.com/anthropics/financial-services)
- ⭐ 42k star ｜ ⚖️ Apache-2.0

## 🎯 有什么用

Anthropic 开源的金融行业 Agent 集合，面向投行、股票研究、私募股权和财富管理等场景，提供可即用的参考 Agent、技能包与数据连接器，给分析师和金融科技团队做打底模板。

## 🧩 能解决什么

- 覆盖 Pitch Agent、Market Researcher、Earnings Reviewer、Model Builder 等端到端工作流，从 comps、LBO、DCF 到路演材料和研报初稿一条龙起草
- 解决基金后台与财务运营的琐事：GL 对账找差异、月末结账、估值复核、LP 报表分发前审计
- 解决运营开户的合规初筛：KYC Screener 解析材料、跑规则引擎、标出缺口
- 所有产出都停在人工签核前，不做投资建议、不执行交易、不记账，适合需要留痕复核的机构流程

## 🚀 怎么部署

- 在 Claude Cowork 里打开 Settings → Plugins → Add plugin，粘贴仓库地址 `https://github.com/anthropics/financial-services` 按需选择 Agent 和垂直包，或上传 `plugins/` 下任意目录的 zip
- Claude Code 中先执行 `claude plugin marketplace add anthropics/financial-services`，再安装核心技能包 `claude plugin install financial-analysis@claude-for-financial-services` 和所需 Agent
- 通过 Claude Managed Agents 部署：设置 `ANTHROPIC_API_KEY` 后运行 `scripts/deploy-managed-agent.sh gl-reconciler`，部署脚本会解析引用、上传技能并创建子 Agent
- 也可以直接按 `managed-agent-cookbooks/` 下各 Agent 目录的说明，把同一套 system prompt 和技能接入自己的编排层
