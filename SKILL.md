---
name: video-frames
description: Extract frames or short clips from videos using ffmpeg.
version: 0.1.0
author: kaiger666888
tags: [video, ffmpeg, frame-extraction, thumbnail]
---

# Video Frames (ffmpeg)

激活条件：用户提到 '提取帧'、'截图'、'帧提取'、'extract frame'、'thumbnail'、'视频截图'、'frame' 时激活。适用于从视频中提取单帧画面或生成缩略图。

## 依赖

| 依赖 | 版本 | 安装方式 |
|------|------|----------|
| ffmpeg | 5.0+ | `apt install ffmpeg` 或 `brew install ffmpeg` |

### 前置检查
1. 确认 ffmpeg 可用：`ffmpeg -version`
2. 如不可用，执行对应平台的安装命令

## 工作流程（Agent 执行指南）

### 主流程

1. 确认视频文件路径和用户需求（时间点 / 首帧 / 帧索引）
2. 调用 `scripts/frame.sh` 提取帧：
   - **首帧**：`frame.sh <video> --out <output.jpg>`
   - **指定时间**：`frame.sh <video> --time HH:MM:SS --out <output.jpg>`
   - **指定帧索引**：`frame.sh <video> --index N --out <output.png>`
3. 用 `message` tool 的 `media` 参数发送结果图片

### 交付结果
- 用 `message` tool 的 `media` 参数发送提取的帧图片

## 参数说明

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| video-file | string | — | 输入视频路径（第一个位置参数） |
| --time | string | — | 时间戳，格式 HH:MM:SS |
| --index | int | — | 帧索引号（从 0 开始） |
| --out | string | — | 输出图片路径（必须） |

## 注意事项
- 快速分享用 `.jpg`，需要清晰画面用 `.png`
- `--time` 适合"这个时间点发生了什么"的场景
- `--index` 适合精确按帧号提取
