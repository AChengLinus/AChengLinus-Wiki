---
title: "Milvus：向量数据库"
description: "向量数据库 · milvus-io/milvus · ⭐ 47k"
pubDate: "2025-11-29"
heroImage: "/images/notes/milvus-io-milvus/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "数据", "设计"]
---

> 💡 向量数据库

## 📦 项目信息

- 🔗 GitHub：[milvus-io/milvus](https://github.com/milvus-io/milvus)
- ⭐ 47k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`anns` `cloud-native` `diskann` `distributed` `embedding-database` `embedding-similarity` `embedding-store` `faiss`
- 🌐 官网：https://milvus.io

## 📝 仓库简介

Milvus is a high-performance, cloud-native vector database built for scalable vector ANN search

## 🎯 有什么用

Milvus 是一个面向规模设计的高性能向量数据库，用 Go 和 C++ 编写。它把文本、图像、多模态等非结构化数据转成的向量高效组织起来并支持快速检索，适合构建 RAG、语义搜索、推荐等 AI 应用的开发团队。

## 🧩 能解决什么

- 海量非结构化数据（文本、图像、多模态）的向量存储与相似度检索
- 在数十亿级向量上承载高并发查询，支持实时流式数据更新，保证数据新鲜度
- 结合标量字段做元数据过滤或混合检索
- 按需要把系统从单机逐步扩展到完全分布式、K8s 原生架构，并借助 CPU/GPU 硬件加速降低搜索延迟

## 🚀 怎么部署

- 用 Python 快速上手：`pip install -U pymilvus`，再用 `MilvusClient` 创建客户端
- 本地轻量模式：安装 `pymilvus[milvus-lite]`，然后 `MilvusClient("milvus_demo.db")` 即可生成一个本地向量库
- 连接自建服务或 Zilliz Cloud：`MilvusClient(uri=..., token=...)`
- 单机部署可使用 Standalone 模式（Docker），大规模场景使用分布式 K8s 原生部署，具体步骤见 README 的 Quickstart 和相关安装文档
