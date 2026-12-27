---
title: "container：苹果官方容器工具"
description: "苹果官方容器工具 · apple/container · ⭐ 53k"
pubDate: "2026-06-20"
heroImage: "/images/notes/apple-container/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "设计", "系统工具"]
---

> 💡 苹果官方容器工具

## 📦 项目信息

- 🔗 GitHub：[apple/container](https://github.com/apple/container)
- ⭐ 53k star ｜ ⚖️ Apache-2.0
- 🌐 官网：https://apple.github.io/container/documentation/

## 📝 仓库简介

A tool for creating and running Linux containers using lightweight virtual machines on a Mac. It is written in Swift, and optimized for Apple silicon. - GitHub - apple/container: A tool for creating and running Linux containers using lightweight virtual machines on a Mac. It is written in Swift, and optimized for Apple silicon.

## 🎯 有什么用

苹果官方开源的命令行容器工具，用 Swift 编写，能在 Mac 上把 Linux 容器作为轻量虚拟机创建并运行。它面向使用 Apple 芯片 Mac、需要在本机运行和开发 Linux 容器的开发者。

## 🧩 能解决什么

- 在 Apple 芯片 Mac 上直接运行 Linux 容器，不必依赖其他虚拟机软件
- 拉取并运行任意标准容器仓库中的 OCI 兼容镜像，也能推送自己构建的镜像
- 用 `container run --rm alpine echo hello` 这类命令快速验证环境，或按教程构建并发布自己的 Web 服务镜像
- 借助 container-examples 仓库中的示例，在容器机里用 VS Code 开发 Linux 应用，或在容器集群中运行三层应用

## 🚀 怎么部署

- 要求 Apple 芯片 Mac 和 macOS 26 及以上版本；从 GitHub release 页面下载已签名的安装包，双击并按提示安装（需要管理员密码，文件安装到 `/usr/local`）
- 安装后启动系统服务：`container system start`
- 运行第一个容器：`container run --rm alpine echo hello`
- 升级或降级前先 `container system stop`，再用 `/usr/local/bin/update-container.sh`（降级需先 `/usr/local/bin/uninstall-container.sh -k`）；卸载用 `/usr/local/bin/uninstall-container.sh -d` 或 `-k`
