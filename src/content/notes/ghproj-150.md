---
title: "CloakBrowser：隐身Chromium"
description: "隐身Chromium · CloakHQ/CloakBrowser · ⭐ 36k"
pubDate: "2026-05-23"
heroImage: "/images/notes/cloakhq-cloakbrowser/cover.webp"
badge: "知识库"
tags: ["知识库", "网络", "编程工具", "AI"]
---

> 💡 隐身Chromium

## 📦 项目信息

- 🔗 GitHub：[CloakHQ/CloakBrowser](https://github.com/CloakHQ/CloakBrowser)
- ⭐ 36k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`ai-agents` `anti-detect` `antidetect-browser` `bot-detection` `browser-automation` `captcha-bypass` `chromium` `cloudflare`
- 🌐 官网：https://cloakbrowser.dev/

## 📝 仓库简介

Stealth Chromium that passes every bot detection test. Drop-in Playwright replacement with source-level fingerprint patches. 50+ tests passed.

## 🎯 有什么用

一个做了源码级改造的隐身 Chromium：指纹在 C++ 层修改，不靠改配置或注入 JS，反爬系统会把它当成正常浏览器。适合做自动化抓取、风控对抗测试，或者用 Playwright/Puppeteer 写脚本又经常被拦的开发者。

## 🧩 能解决什么

- 通过 Cloudflare Turnstile、FingerprintJS、BrowserScan 等 50+ 检测站点，绕开常见 bot 检测
- 不想重写代码：它直接替代 Playwright/Puppeteer，API 一样，改一行 import 就能用（也支持 Puppeteer 和 .NET）
- `humanize=True` 一个开关搞定拟人化鼠标轨迹、键盘节奏和滚动行为，过行为检测
- 配住宅代理时可用 `geoip=True` 让时区和语言跟代理 IP 对上，降低被识别的概率

## 🚀 怎么部署

- Python：`pip install cloakbrowser`；JS：`npm install cloakbrowser playwright-core`（或 `puppeteer-core`）；.NET：`dotnet add package CloakBrowser`
- 首次运行会自动下载对应平台的 Chromium 二进制（约 200MB，本地缓存）；每次启动都要 license key，终端里会提示用邮箱免费领，CI/Docker 无终端环境则设环境变量 `CLOAKBROWSER_LICENSE_KEY`
- 想先试试不用装：`docker run --rm -it cloakhq/cloakbrowser cloaktest`
- 代码里 `from cloakbrowser import launch` 然后 `browser = launch()`，其余照旧；需要自动识别代理地区再装 `pip install 'cloakbrowser[geoip]'`
