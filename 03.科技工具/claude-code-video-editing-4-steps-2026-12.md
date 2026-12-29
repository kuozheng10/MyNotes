---
title: 用 Claude Code 剪片——4 步驟，丟參考片讓它學你的節奏
source: "[FB Reel Genai Nicholas](https://www.facebook.com/reel/1119801697758836)（2026-11-07）"
tags: [Claude Code, Codex, 剪片, 影片, ffmpeg, Whisper]
date: 2026-12-29
category: 科技工具
---

# 用 Claude Code 剪片：4 步驟

> 派哥丟 FB 影片說「記一下」。55 秒短片，完整教程和提示詞要在貼文留言「AICUT」才會私訊。

## 一句話

**不會剪輯也能用：丟原片＋3～5 支喜歡的參考片，讓 AI 學節奏，改到滿意後叫它記住。**

## 4 步

1. **裝桌面版** Claude 或 ChatGPT（網頁版碰不到電腦裡的檔案）。Claude Code 要 Pro 以上
2. **建一個資料夾**，在 Claude Code／Codex 裡打開它，貼上設定提示詞，讓它自己建好環境
3. **餵參考片**：有自己的舊片最好；沒有就找 3～5 支喜歡的，**風格不要差太遠**
4. **調整**：不滿意就叫它改，定版後叫它把這個節奏記下來，下次照做

## 設定提示詞的重點（影片裡露出的部分）

- 三個資料夾：`raw` 原片、`references` 參考片、`exports` 成品
- 檢查 ffmpeg、ffprobe、Python 3、Whisper；缺什麼先問過才裝
- 規則寫進 CLAUDE.md：原片永遠不改，中間檔和成品分開放
- **AI 不能直接看影片、聽聲音**：看畫面要用 ffmpeg 抽成圖片，聽內容要用 Whisper 轉成文字

## ⚠️ 不要照做的一點

作者叫人把權限開成 **Bypass permissions**（不再逐步確認）。影片自己也標了「官方建議只在隔離環境用」。剪片用一般模式或 Accept edits 就夠，裝東西、刪檔案還是要看過。

## 可直接貼的版本（我重寫的，不是作者原文）

```
把這個資料夾設定成我的剪片工作室。
1. 建三個資料夾：raw 放原片、references 放參考片、exports 放成品。
2. 檢查有沒有 ffmpeg、Python 3、Whisper，缺的先告訴我，我同意才裝。
3. 把這些規則寫進 CLAUDE.md：
   原片不能改、不能刪；中間檔放 exports/_work。
   先用 Whisper 轉逐字稿、用 ffmpeg 抽圖看畫面，再決定怎麼剪。
   先給我剪輯清單（留哪幾段、幾秒到幾秒、為什麼），我同意才輸出。
   剪掉口誤、重複、超過 0.6 秒的停頓，但不要改變我的意思。
   字幕用繁體中文，不要蓋到臉。
4. 分析 references 裡每支片：平均幾秒換一次畫面、開頭 3 秒怎麼抓人、字幕樣式，寫成 style.md。
5. 每次定版後，把我改過的地方更新到 style.md，下次照做。
```

## 對派哥

- 這台 Mac 的 ffmpeg、Whisper、Python 都有了，不用另外裝，直接叫 Claude 剪就行
- 適合：旅遊片剪短、講話影片去停頓＋上字幕
- 不適合：靠感覺的配樂卡點和笑點，AI 聽不到音樂，要自己看過
- 妘妘和家人的影片：畫面抽圖後會送到 AI 看，介意的片段先拿掉

## 相關筆記

- [[lemo-opuscar-claude-code-animation-skill-2026-12]] — 用 Claude Code 寫程式做動畫短片
- [[muse-video-2-guide-2026-12]] — 用 Muse 直接生成影片
- [[higgsfield-mcp-claude-video-gen-2026-07]] — Claude 串 AI 影片生成
- [[hyperframes-heygen-html-to-video-2026-12]] — HyperFrames：Claude 寫網頁變影片（已安裝）
- [[ai-video-sound-earshot-openverse-elevenlabs-2026-12]] — 讓 AI 剪片聽得見的 3 個聲音工具
