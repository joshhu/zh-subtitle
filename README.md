# zh-subtitle

Claude Code Skill：影片字幕翻譯工具。

自動偵測影片字幕/音訊軌，提取或語音轉錄後，翻譯成繁體中文（台灣用語），輸出 SRT 字幕檔。

## 功能

- 支援 mkv、mp4 等常見影片格式
- 自動偵測文字型字幕軌（subrip, ass, ssa, webvtt, mov_text）
- 無字幕時使用 OpenAI Whisper 語音轉錄
- 翻譯成繁體中文台灣用語
- 智慧斷句：合併英文字幕後依中文語意重新斷句，避免句子被切斷

## 系統需求

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- `ffprobe` / `ffmpeg`
- `whisper`（OpenAI Whisper CLI，turbo 模型）

## 安裝

將 `SKILL.md` 放入 Claude Code 的 skill 目錄：

```bash
mkdir -p ~/.claude/skills/zh-subtitle
cp SKILL.md ~/.claude/skills/zh-subtitle/
```

## 使用方式

在 Claude Code 中執行：

```
/zh-subtitle /path/to/video.mp4
```

## 授權

MIT License
