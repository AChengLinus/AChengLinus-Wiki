---
title: "nginx-proxy-manager：Nginx可视化管理工具"
description: "Nginx可视化管理工具 · NginxProxyManager/nginx-proxy-manager · ⭐ 35k"
pubDate: "2025-12-06"
heroImage: "/images/notes/nginxproxymanager-nginx-proxy-manager/cover.webp"
badge: "知识库"
tags: ["知识库", "网络", "AI", "数据"]
---

> 💡 Nginx可视化管理工具

## 📦 项目信息

- 🔗 GitHub：[NginxProxyManager/nginx-proxy-manager](https://github.com/NginxProxyManager/nginx-proxy-manager)
- ⭐ 35k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`nginx` `nginx-proxy`
- 🌐 官网：https://nginxproxymanager.com

## 📝 仓库简介

Docker container for managing Nginx proxy hosts with a simple, powerful interface

## 🎯 有什么用

Nginx Proxy Manager 是一个基于 Docker 的 Nginx 可视化管理工具，能把家里或服务器上跑的网站通过反向代理对外发布，并自动处理 SSL，适合不想学 Nginx 配置细节的自建服务用户。

## 🧩 能解决什么

- 不用懂 Nginx 就能创建转发域名、重定向、stream 流和 404 主机
- 通过 Let's Encrypt 免费签发 SSL 证书，也支持用自己的自定义证书
- 提供访问列表和基础 HTTP 认证，给站点加一层访问控制
- 自带用户管理、权限和审计日志，管理员界面美观安全（基于 Tabler）

## 🚀 怎么部署

- 先安装 Docker，再准备一个 docker-compose.yml，镜像用 `docker.io/jc21/nginx-proxy-manager:latest`
- 映射端口 `80:80`、`81:81`、`443:443`，并挂载 `./data:/data` 和 `./letsencrypt:/etc/letsencrypt`
- 执行 `docker compose up -d` 启动
- 浏览器打开 `http://127.0.0.1:81` 进入管理界面（首次可能因生成密钥稍慢）
