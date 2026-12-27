---
title: "ffmpeg-skill：本地 Agent 剪视频的技能"
description: "本地 Agent 剪视频的技能 · kajisho5/ffmpeg-skill · ⭐ 19k"
pubDate: "2026-11-28"
heroImage: "/images/notes/kajisho5-ffmpeg-skill/cover.webp"
badge: "知识库"
tags: ["知识库", "AI", "编程工具", "音视频"]
---

> 💡 本地 Agent 剪视频的技能

## 📦 项目信息

- 🔗 GitHub：[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)
- ⭐ 19k star ｜ ⚖️ MIT
- 🏷️ 仓库标签：`agent-skills` `ai-agents` `audio-processing` `captions` `claude-code` `codex` `coding-agent` `cursor`
- 🌐 官网：https://kajisho5.github.io/ffmpeg-skill/

## 📝 仓库简介

Video editing for AI agents: say what should change, one call makes it with FFmpeg on your machine and checks the file. Captions, vertical, pauses out, loudness. For Claude Code, Cursor and Codex. No cloud, no API keys.

## 🎯 有什么用

一个给本地 AI Agent 用的视频剪辑技能：你用自然语言说想改什么，它用一条命令、一次编码完成，并检查写出的文件。适合在 Claude Code、Cursor、Codex 等支持 skill 的 Agent 里做本地视频处理的人，全程只依赖 FFmpeg，不用账号和 API key，不上传文件。

## 🧩 能解决什么

- 按需求剪：截取片段、去掉某段、多段拼接加转场、变速、淡入淡出
- 改画幅和构图：转 9:16、1:1、4:5，自动跟随画面里的人脸，或加黑边、模糊填充，并针对 TikTok、Reels、Shorts、X、LinkedIn、YouTube 出对应规格
- 加内容：字幕（SRT 或自动识别）、标题、文字、logo，还支持绿幕换背景
- 处理声音：响度标准化、降噪、换配乐或音轨、静音；还能按空格和口头禅剪掉停顿（需语音识别），并生成前后对比图方便检查

## 🚀 怎么部署

- 运行 `npx ffmpeg-skill setup` 即可安装：它会把技能放到本机 Agent 的 skills 目录（支持 Claude Code、Cursor、Codex、Gemini CLI、GitHub Copilot 等），缺 FFmpeg 时会一并装上；其他 Agent 用 `npx ffmpeg-skill setup --dir ITS_FOLDER_OF_SKILLS`
- 需要自动字幕或去口头禅时，额外装一次语音识别：`npx ffmpeg-skill setup speech`（Whisper small，约 250 MB，不需要 Python），也可改用 whisper.cpp、faster-whisper、Parakeet 等，配置方法见 README 链接的 docs/listeners.md
- 没有 shell 的应用可按 MCP server 接入：`npx -y ffmpeg-skill mcp`，用 `FFMPEG_SKILL_ROOTS` 指定允许读写的目录
- 也可直接在命令行用，如 `ffmpeg-skill make short talk.mp4 --title "..."`、`ffmpeg-skill edit talk.mp4 -o out.mp4 ...`
