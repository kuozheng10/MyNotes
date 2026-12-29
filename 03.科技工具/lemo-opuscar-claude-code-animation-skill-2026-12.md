---
title: Lemo-Opuscar：讓 Claude Code 純寫程式做動畫短片的 skill（99 種風格）
source: https://www.facebook.com/reel/2375690069873326
repo: https://github.com/lemomo-ai/lemo-opuscar
author: FB Reel 九安娜 Joanna Huang（2026-12-21）；skill 作者 Lemomo
tags: [AI工具, Agent Skill, Claude Code, 動畫, 影片, 開源]
date: 2026-12-29
category: 科技工具
---

# Lemo-Opuscar：Claude Code 純寫程式做動畫短片

> 派哥丟 FB Reel 說「記一下 研究一下」。影片**沒講 skill 名稱**（要留言「動畫」才給教學），是我用「99 種風格＋三萬多星」對出來的：[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)，兩個數字都吻合。以下以 GitHub README 為準。

## 是什麼

- 一套影片風格工具箱：選風格＋講故事，Claude 從劇本、分鏡、畫面到旁白、字幕、配樂全部寫程式做出來，**不用 AI 影片生成模型**
- 2026-09-26 建立，查的時候約 **34,110 星**；99 種風格分 15 類（水彩、白板、粉筆、剪紙、浮世繪、藍圖、像素遊戲、80 年代動畫…）
- 先看畫廊挑風格：[中文畫廊](https://lemomo-ai.github.io/lemo-opuscar/zh/)

## 影片建議的用途

- 命理：明年犯太歲生肖做成動畫
- 美業：呈現服務特色
- 理財保險：用動畫講複雜的保障觀念

## 安裝與用法

```bash
claude plugin marketplace add lemomo-ai/lemo-opuscar
claude plugin install lemo-opuscar@lemolab
```

裝好直接講一句話：

- 「用剪紙風格，做一支 10 秒的短片，主題是…」
- 「用水彩風格做 45 秒影片，溫暖女聲旁白」

第一次用會把整套庫抓到 `~/lemo-opuscar`（repo 約 217 MB，另外還要裝套件）。移除：`claude plugin uninstall lemo-opuscar@lemolab`，再刪掉該資料夾。

## 成本與限制

| 項目 | 內容 |
|---|---|
| 時間 | 官方說一支片約 **30～60 分鐘** |
| 額度 | 官方只說「相當多 token」，沒給數字 |
| 模型 | 為 Claude 設計，建議 effort 開 high |
| 需要 | Node 20+、ffmpeg 7+、Python 3.11+（或 uv） |
| 輸出 | 預設 1920×1080、24fps；直式要另外講 |
| 例外 | 漫畫分格、文字快閃、歷史漫畫 3 種要另接生圖工具（例如 Codex CLI） |
| 中文旁白 | 首選走微軟 Edge TTS 線上服務（要連網，商用要自己看微軟條款）；離線可用 Kokoro，官方說音色較平 |

## 授權

- 程式碼 MIT；風格說明文件是 CC BY-NC（不能拿去轉賣）
- **自己做出來的影片歸自己，可以商用，不用標註**；片中用到的第三方素材照各自授權

## 對派哥

- **派哥的 Mac 符合需求**：Node 24、ffmpeg 8.1、有 uv；硬碟剩約 32 GB，夠用
- 適合：給妘妘的短故事（蠟筆繪本、水彩風格）、解說概念的短片、做給家人看的旅遊回顧
- 不適合：要真人實景感的影片 → 用 Veo（`veo-video-gen` skill）或 [[muse-video-2-guide-2026-12]]
- 跟 [[papercraft-agent-skill-pop-up-3d-2026-12]] 比：papercraft 只有立體紙雕一種風格但能互動；這套風格多、有旁白配樂，只輸出影片
- **建議**：已安裝，直接講主題就能做。要講解觀念就用「主持人＋道具示範」（見下方第三支）

## 實測（2026-12-29，已安裝）

- 做了一支 11.5 秒直式「小兔子找月亮」（蠟筆繪本風、中文旁白、自動配樂），放在本機 `~/lemo-films/bunny-moon/`
- 算圖很快：整支重算約 30 秒；花時間的是下載和寫程式
- **安裝坑 1**：`marketplace add lemomo-ai/lemo-opuscar` 走 SSH 失敗，改用 `https://github.com/lemomo-ai/lemo-opuscar.git`
- **安裝坑 2**：repo 大，預設 120 秒逾時，要加 `CLAUDE_CODE_PLUGIN_GIT_TIMEOUT_MS=900000`
- 台灣口音旁白用 `zh-TW-HsiaoChenNeural`，繁中手寫字型用 Iansui（芫荽，OFL）

### 四支片比較（同一天做的）

| 片 | 長度 | 製作時間 | 5 小時視窗用量 | 心得 |
|---|---|---|---|---|
| 小兔子找月亮（蠟筆） | 11.5 秒 | 約 15 分（含安裝） | 沒量到 | 適合短故事 |
| 珍奶設計圖（藍圖） | 61 秒 | 約 10 分 | 約 4% | 派哥評：**不夠生動** |
| 五五投資法（女秘書主講） | 2 分鐘 | 約 25 分 | 約 5% | 人物細緻、會對嘴，另外用了 Gemini 生圖 |
| 五五投資法真人版 | 1 分 42 秒 | 約 15 分 | 約 2% | 擬真人物，照片做的，手勢是切換的不是連續動作 |

- 用量是整個帳號的數字，抓大概就好；週用量四支合計約 +1%
- **人物要細緻，純程式畫不出來**。做法：Gemini 生一張角色 → 用「只改這裡，其他不動」生其他姿勢、嘴型、眨眼 → 去綠幕 → 程式控制對嘴、點頭、揮手
- **真人風格不要用綠幕**：頭髮邊緣和綠光很難去乾淨，直接叫 Gemini 把人生在場景裡，再用「只改這裡」換手勢，背景才會一致
- 嘴型圖只切嘴巴那一小塊貼上去，同一組嘴型可以給所有姿勢共用
- **旁白坑**：Gemini TTS 會把導演指示一起唸出來，也很快撞到配額；微軟 Edge TTS 一次送太多句會斷線，兩句兩句送就好
- **破音字坑**：「調回」「調一次」疑似被唸成ㄉㄧㄠˋ，改寫成「拉回」「調整一次」就避開了；旁白做完要用語音辨識聽寫一次
- TG 傳檔上限 50 MB，兩分鐘高畫質版 62 MB 要先壓縮

## 其他人的介紹

- [FB Reel：AIharrylee](https://www.facebook.com/reel/2259729437941688/)（派哥 2026-12-29 丟的）：同一個工具，要留言「影片」才給連結，不用留，上面都有
  - 他寫 **66 種**風格；本機裝的版本實際是 **99 種**，應該是舊數字
  - 他提到「10 分鐘完成」，自己也註明不是每支都能保證；跟我們實測 1 分鐘片約 10 分鐘差不多
  - **可以試的新點子**：給參考圖片或影片，加上品牌色和 Logo，做成自己的專屬風格

## 相關筆記

- [[papercraft-agent-skill-pop-up-3d-2026-12]] — 立體紙雕風格 skill
- [[higgsfield-mcp-claude-video-gen-2026-07]] — Claude 接影片生成模型
- [[muse-video-2-guide-2026-12]] — Muse Video 2 影片生成
- [[claude-code-video-editing-4-steps-2026-12]] — 用 Claude Code 剪自己拍的影片
- [[hyperframes-heygen-html-to-video-2026-12]] — HyperFrames：Claude 寫網頁變影片（已安裝）
- [[ai-video-sound-earshot-openverse-elevenlabs-2026-12]] — 讓 AI 剪片聽得見的 3 個聲音工具
