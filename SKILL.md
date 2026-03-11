---
name: zh-subtitle
description: 影片字幕翻譯工具。將影片中的字幕提取或語音轉錄後，翻譯成繁體中文（台灣用語）。支援 mkv、mp4 等常見格式。使用者提供影片路徑即可自動完成全部流程。
---

# 影片字幕翻譯 Skill

## 概述

自動偵測影片字幕/音訊軌，提取或轉錄後翻譯成繁體中文，輸出 SRT 字幕檔。

## 系統需求

- `ffprobe` / `ffmpeg`：偵測影片資訊、提取字幕與音訊
- `whisper`（OpenAI Whisper CLI）：語音轉文字（使用 turbo 模型）
- Claude Code 內建 LLM：直接翻譯字幕

## 工作流程

收到影片路徑後，依序執行以下步驟：

### Step 1: 偵測影片格式與軌道

```bash
ffprobe -v quiet -print_format json -show_streams -show_format <video>
```

分析結果：
- 辨識格式（mkv, mp4 等）
- 找字幕軌：文字型（subrip, ass, ssa, webvtt, mov_text）vs 圖片型（hdmv_pgs_subtitle, dvd_subtitle）
- 找音訊軌

### Step 2: 決策

| 情境 | 動作 |
|------|------|
| 有文字型字幕且非繁中 | → Step 3a（提取字幕） |
| 無可用字幕但有音訊 | → Step 3b（whisper 轉錄） |
| 都沒有 | → 告知使用者無法處理 |

### Step 3a: 提取現有文字字幕

```bash
ffmpeg -y -i <video> -map 0:s:<index> -c:s srt /tmp/extracted.srt
```

若有多條字幕軌，優先選非繁中的文字型字幕（英文優先）。

### Step 3b: 提取音訊 + Whisper 轉錄

```bash
# 提取音訊
ffmpeg -y -i <video> -vn -acodec pcm_s16le -ar 16000 -ac 1 /tmp/audio.wav

# Whisper 轉錄（turbo 模型）
# --word_timestamps True：啟用逐字時間戳，讓斷句更精準
# --max_line_count 1：每條字幕限制一行
# --max_words_per_line 15：每行最多 15 個英文單字，避免過長
whisper /tmp/audio.wav --model turbo --output_format srt --output_dir /tmp \
  --word_timestamps True --max_line_count 1 --max_words_per_line 15
```

注意：turbo 模型首次使用會自動下載（約 1.5GB）。

### Step 4: 重新斷句與翻譯

Whisper 的斷句是基於英文語句節奏，直接逐條翻譯會導致中文句子被切成兩半、語意不完整。因此翻譯時必須**先合併再重新斷句**。

**流程：**

1. 用 Read 工具讀取 SRT 檔
2. **合併所有字幕文字**成連續段落，同時記錄每條字幕的起止時間
3. **翻譯整段文字**成繁體中文
4. **依中文語意重新斷句**，按照以下原則切分：
   - 每條字幕是一個完整語意單元（完整的句子或子句）
   - 不要把一句話切成兩條字幕
   - 每條字幕長度控制在 15-25 個中文字以內
   - 根據語意斷點重新分配時間碼（按照原始時間軸的比例分配）
5. **重新編號**：從 1 開始連續編號
6. 用 Write 工具寫出完整的 SRT 檔

**斷句範例：**

原始 Whisper 輸出（英文斷句不適合中文）：
```
1
00:00:13,000 --> 00:00:19,220
and they claim it gets over four times the peak gpu compute for ai compared

2
00:00:19,220 --> 00:00:19,780
to the previous

3
00:00:19,780 --> 00:00:23,780
generation and up to 614 gigabytes per second of memory bandwidth
```

正確做法（合併後按中文語意重新斷句）：
```
1
00:00:13,000 --> 00:00:19,780
他們聲稱 AI 的峰值 GPU 運算效能比上一代快了四倍以上

2
00:00:19,780 --> 00:00:23,780
記憶體頻寬高達每秒 614 GB
```

**翻譯原則：**

1. **繁體中文台灣用語**
   - 「影片」非「視頻」
   - 「軟體」非「軟件」
   - 「程式」非「程序」
   - 「記憶體」非「內存」
   - 「網路」非「網絡」
2. **口語自然、簡潔**，符合台灣日常說話習慣
3. **保留格式標籤**：`<i>`、`<b>` 等標籤原封不動
4. **每條字幕只放一行**，不要折成兩行
5. **時間碼不可重疊**，且必須覆蓋原始的完整時間範圍

### Step 5: 輸出

- 檔名：`{影片主檔名}.srt`（與影片同名，不加語言標記）
- 位置：與影片相同的目錄
- 編碼：UTF-8

## 使用方式

使用者只需提供影片路徑，例如：

```
/zh-subtitle /path/to/movie.mkv
```

或直接說「幫我翻譯這個影片的字幕」並給出路徑。

## 注意事項

- 長影片的 whisper 轉錄可能需要較長時間
- 圖片型字幕（PGS、DVD）無法直接提取文字，需走 whisper 路線
- 翻譯後的字幕條數可能與原文不同，這是正常的（中文斷句邏輯與英文不同）
- 每條中文字幕控制在 15-25 字以內，避免溢出畫面
