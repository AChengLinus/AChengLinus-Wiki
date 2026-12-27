---
title: "PhotoGIMP：把 GIMP 改造成 Photoshop 风格的补丁"
description: "把 GIMP 改造成 Photoshop 风格的补丁 · Diolinux/PhotoGIMP · ⭐ 19k"
pubDate: "2026-07-11"
heroImage: "/images/notes/diolinux-photogimp/cover.webp"
badge: "知识库"
tags: ["知识库"]
---

> 💡 把 GIMP 改造成 Photoshop 风格的补丁

## 📦 项目信息

- 🔗 GitHub：[Diolinux/PhotoGIMP](https://github.com/Diolinux/PhotoGIMP)
- ⭐ 19k star ｜ ⚖️ GPL-3.0

## 📝 仓库简介

A Patch for GIMP 3+ for Photoshop Users.

## 🎯 有什么用

PhotoGIMP 是一个免费开源补丁，把 GIMP 布局改成接近 Adobe Photoshop 的风格，让从 Photoshop 转用 GIMP 的人更快上手。

## 🧩 能解决什么

- 工具面板按 Photoshop 习惯重新排布，减少换软件后的找工具成本
- 提供 Photoshop 风格快捷键，沿用 Adobe 官方文档的 Windows 版键位
- 默认设置优化画布空间，并换成 PhotoGIMP 专属启动画面、图标和名称

## 🚀 怎么部署

- 先安装 GIMP 3.0 或更高版本，并打开一次再关闭，让它生成配置目录
- 从 GitHub Releases 下载 `PhotoGIMP-linux.zip`，解压到任意目录
- 进入解压目录运行安装脚本：`chmod +x install.sh && ./install.sh`；脚本会自动备份原配置并识别 Flatpak 或原生 GIMP
- 也可以手动把 `.config` 和 `.local` 内容复制到用户主目录；安装会覆盖现有 GIMP 配置，建议先备份 `~/.config/GIMP/<版本>`
