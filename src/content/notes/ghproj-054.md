---
title: "Open-AutoGLM：手机端智能助理"
description: "手机端智能助理 · zai-org/Open-AutoGLM · ⭐ 27k"
pubDate: "2025-12-14"
heroImage: "/images/notes/zai-org-open-autoglm/cover.webp"
badge: "知识库"
tags: ["知识库", "AI"]
---

> 💡 手机端智能助理

## 📦 项目信息

- 🔗 GitHub：[zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM)
- ⭐ 27k star ｜ ⚖️ Apache-2.0
- 🏷️ 仓库标签：`agent` `phone-use-agent`
- 🌐 官网：https://autoglm.z.ai/blog

## 📝 仓库简介

An Open Phone Agent Model & Framework. Unlocking the AI Phone for Everyone

## 🎯 有什么用

Open-AutoGLM（Phone Agent）是一个基于 AutoGLM 手机端模型的多模态手机智能助理框架，能理解屏幕内容并通过 ADB 自动操作手机；适合做手机自动化和 AI Agent 研究的开发者和爱好者。

## 🧩 能解决什么

- 用自然语言下达任务，比如“打开小红书搜索美食”，系统会自动解析意图并执行完整操作流程
- 通过视觉语言模型识别屏幕内容并规划下一步动作，完成跨应用的操作任务
- 内置敏感操作确认，遇到登录或验证码场景时可人工接管
- 支持 WiFi 或网络远程 ADB 调试，方便远程控制和开发；也可通过 Midscene.js 接入 iOS 和 Android 自动化

## 🚀 怎么部署

- 安装 Python 3.10+ 并执行 `pip install -r requirements.txt` 和 `pip install -e .`
- Android 设备需配置 ADB，鸿蒙需 HDC，开启开发者模式和 USB 调试；Android 还要装 ADB Keyboard 用于文本输入，iPhone 参考 docs/ios_setup/ios_setup.md
- 启动模型服务：可用智谱 BigModel 或 ModelScope 的 API Key，或按 requirements.txt 自行部署模型
- 例如使用智谱接口运行：`python main.py --base-url https://open.bigmodel.cn/api/paas/v4 --model "autoglm-phone" --apikey "your-key" "打开美团搜索附近的火锅店"`
