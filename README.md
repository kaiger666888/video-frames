# video-frames

🎬 使用 ffmpeg 从视频中提取单帧画面或生成缩略图的 OpenClaw 技能。

## 功能

- 提取视频首帧
- 按时间戳提取帧
- 按帧索引提取帧
- 支持 JPG（快速分享）和 PNG（高清画面）输出

## 依赖

- **ffmpeg** 5.0+

## 安装

```bash
# 通过 ClawHub 安装
clawhub install video-frames

# 手动安装
# Ubuntu/Debian
sudo apt install ffmpeg

# macOS
brew install ffmpeg
```

## 使用示例

```bash
# 提取首帧
scripts/frame.sh video.mp4 --out /tmp/frame.jpg

# 提取第 10 秒的画面
scripts/frame.sh video.mp4 --time 00:00:10 --out /tmp/frame-10s.jpg

# 按帧索引提取（第 100 帧）
scripts/frame.sh video.mp4 --index 100 --out /tmp/frame100.png
```

## 目录结构

```
video-frames/
├── SKILL.md           # 技能定义文件
├── README.md          # 本文件
├── CHANGELOG.md       # 版本记录
└── scripts/
    └── frame.sh       # 帧提取脚本
```

## 许可

MIT
