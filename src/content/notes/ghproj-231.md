---
title: "video-use：剪视频的开源 Skill"
description: "剪视频的开源 Skill · browser-use/video-use · ⭐ 33k"
pubDate: "2026-10-05"
heroImage: "/images/notes/browser-use-video-use/cover.webp"
badge: "知识库"
tags: ["知识库", "编程工具", "音视频", "AI"]
---

> 💡 剪视频的开源 Skill

## 📦 项目信息

- 🔗 GitHub：[browser-use/video-use](https://github.com/browser-use/video-use)
- ⭐ 33k star ｜ ⚖️ MIT
- 🌐 官网：https://video-use.com

## 📝 仓库简介

Edit videos with coding agents.

## 🎯 有什么用

video-use 是一个开源的剪视频 Skill：把原始素材放进文件夹，用 Claude Code（或 Codex、Hermes 等能执行命令的 agent）对话下指令，它就能产出 `final.mp4`。适合想用 AI 自动剪口播、访谈、教程、旅拍、混剪等各类视频的内容创作者和技术用户。

## 🧩 能解决什么

- 自动剪掉「嗯」「啊」等口癖、说错重来的部分和片段之间的空白
- 每段自动调色（暖调电影感、中性、或自定义 ffmpeg 链），每个切点做 30ms 音频淡入淡出，避免爆音
- 按你的风格烧录字幕，并可用 HyperFrames、Remotion、Manim 或 PIL 生成动画叠加
- 只读取文字转录（每条素材调一次 ElevenLabs Scribe），在关键节点再按需生成时间线视觉图，避免逐帧消耗 token
- 渲染后自行在切点处检查画面跳变和字幕遮挡，最多修 3 轮再给你预览；会话记忆写入 `project.md`，下次接着用

## 🚀 怎么部署

- 最省事：把 README 的 Setup prompt 粘给 Claude Code、Codex、Hermes、Openclaw 等 agent，它会自己 clone、装依赖、注册 skill，并提示你粘贴一次 ElevenLabs API key
- 手动安装：`git clone https://github.com/browser-use/video-use ~/Developer/video-use`，再 symlink 到 `~/.claude/skills/video-use` 或 `~/.codex/skills/video-use`
- 装依赖：`uv sync`（或 `pip install -e .`）、`brew install ffmpeg`，可选 `brew install yt-dlp` 下载在线素材；然后 `cp .env.example .env` 填 `ELEVENLABS_API_KEY`
- 运行：`cd /path/to/your/videos` 后启动 `claude`，说一句“edit these into a launch video”，产物放在素材目录下的 `edit/` 里，skill 目录保持干净
