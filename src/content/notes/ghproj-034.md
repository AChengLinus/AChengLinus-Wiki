---
title: "code-server：浏览器中运行VSCode"
description: "浏览器中运行VSCode · coder/code-server · ⭐ 80k"
pubDate: "2025-04-26"
heroImage: "/images/notes/coder-code-server/cover.webp"
badge: "知识库"
tags: ["知识库", "网络", "编程工具", "系统工具"]
---

> 💡 浏览器中运行VSCode

## 📦 项目信息

- 🔗 GitHub：[coder/code-server](https://github.com/coder/code-server)
- ⭐ 80k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`browser-ide` `dev-tools` `development-environment` `ide` `remote-work` `vscode` `vscode-remote`
- 🌐 官网：https://coder.com

## 📝 仓库简介

VS Code in the browser.

## 🎯 有什么用

code-server 让你在任意机器上运行 VS Code，然后直接用浏览器打开使用。它适合想在任何设备上保持统一开发环境、或者想把开发工作放到云服务器上的人。

## 🧩 能解决什么

- 在任意设备上编码，开发环境保持一致
- 把测试、编译、下载等重活放到云服务器上跑，节省本地电量
- 用浏览器就能访问远程 VS Code，不用在每台机器上重复配环境

## 🚀 怎么部署

- 官方安装脚本：`curl -fsSL https://code-server.dev/install.sh | sh`，想先看流程可以加 `--dry-run` 预演
- 也可以手动安装，按官方文档步骤执行
- 团队使用可以配合 coder/coder 统一部署管理
- 项目里已经用 devcontainers 的话，可以用官方提供的 code-server devcontainer feature
