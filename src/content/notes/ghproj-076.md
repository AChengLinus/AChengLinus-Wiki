---
title: "icloud_photos_downloader：icloud下载工具"
description: "icloud下载工具 · icloud-photos-downloader/icloud_photos_downloader · ⭐ 13k"
pubDate: "2026-01-17"
heroImage: "/images/notes/icloud-photos-downloader-icloud_photos_downloader/cover.webp"
badge: "知识库"
tags: ["知识库", "网络"]
---

> 💡 icloud下载工具

## 📦 项目信息

- 🔗 GitHub：[icloud-photos-downloader/icloud_photos_downloader](https://github.com/icloud-photos-downloader/icloud_photos_downloader)
- ⭐ 13k star ｜ ⚖️ MIT
- 🌐 官网：https://icloud-photos-downloader.github.io/icloud_photos_downloader/

## 📝 仓库简介

A command-line tool to download photos from iCloud

## 🎯 有什么用

icloudpd 是一个命令行工具，用来把 iCloud 里的照片批量下载到本地；适合想把 iCloud 照片归档到自己的电脑、服务器或 NAS 上的个人用户。

## 🧩 能解决什么

- 一次拷贝全部 iCloud 照片，适合全量备份
- 支持 Copy、Sync、Move 三种模式，可自动删除 iCloud 中已移除的本地跟踪文件，或反过来清理云端
- 按间隔持续监控 iCloud 变化，支持增量下载（`--watch-with-interval`、`--until-found`、`--recent`）
- 分别保存 Live Photos 的图片和视频文件，支持 RAW 与 RAW+JPEG，同名照片自动去重，可用 `--set-exif-datetime` 修正 EXIF 时间
- 共享图库里的照片移出后，可用 `--prune-orphans` 把本地文件归档到 `.icloudpd-pruned/`，不会直接永久删除

## 🚀 怎么部署

- 从 GitHub Release 页面下载对应平台的可执行文件直接运行；Linux、Windows、macOS 及 NAS 均可用，注意可执行文件叫 `icloudpd`，不叫 `icloud`
- 也可通过包管理器安装：Docker、PyPI、AUR、npm，或从源码自行构建
- 常用运行示例：`icloudpd --directory /data --username my@email.address --watch-with-interval 3600`
- 首次使用需在 iCloud 账号中开启 Access iCloud Data on the Web；如果启用了 Advanced Data Protection，要关闭它，或加上 `--adp-web-access` 参数，否则会被服务器拒绝（ACCESS_DENIED）
