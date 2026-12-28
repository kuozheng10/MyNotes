---
title: papercraft：讓 AI 做出「立體紙雕書」風格網頁／遊戲／影片的 Agent Skill
source: https://www.facebook.com/share/r/1AEtchqson/
repo: https://github.com/xikhar/papercraft
author: FB「AI懶人報」Reel（@ai.lanrenbao）
tags: [AI工具, Agent Skill, Claude Code, Codex, three.js, 網頁設計, 動畫, 紙雕, 開源]
date: 2026-12-26
category: 科技工具
---

# papercraft：立體紙雕書風格的 Agent Skill

> 派哥丟 FB Reel 說「記一下」。Reel 標題是「AI 做的網頁都長一樣？裝這個 skill，一段話變成一本會彈起來的立體書」。內容另外用 GitHub README 查證。

## 是什麼

- GitHub [xikhar/papercraft](https://github.com/xikhar/papercraft)，MIT 開源，2026-11-21 建立，查的時候約 **5,270 星**（Reel 說「不到四週破 4,700 星」）
- 一個 Agent Skill，讓 AI 用「手工立體紙雕」風格做網頁、互動場景、遊戲、動畫、影片：卡紙切邊、摺線彈起、柔和陰影、移軸微距鏡頭、紙張聲音
- 經驗來自作者自己做過的 three.js 立體書遊戲（Papertrails），把「怎樣看起來像真的紙模型」的參數都寫進 skill

## 重點

| 項目 | 內容 |
|---|---|
| 不用生圖模型 | 卡紙、陰影、紙片聲都是程式當場算的；也可以接自己的圖或 fal 等生圖服務 |
| 同一場景多種輸出 | 可以用鍵盤走進去逛，也能輸出直式短片；`capture.py` 輸出靜態圖和 MP4（`--size reel`、`square`、`4k`…） |
| 支援的 agent | Claude Code、Codex、Cursor、Gemini CLI、OpenCode 等支援 Agent Skills 的都可以 |
| 實測 | AI懶人報做「台北 101＋夜市」，畫面裡立起 370 張紙卡 |

## 安裝與用法

```bash
npx skills add xikhar/papercraft
```

或是把 `skills/papercraft/` 複製到 agent 的 skills 資料夾。裝好直接講，例如：

- 「把我們烘焙店的首頁做成立體故事書的感覺」
- 「一個 20 秒的紙雕城市甦醒動畫，輸出 mp4」
- 「8 秒直式 Reel，紙做的燈塔小鎮在清晨甦醒」
- 「照我附的照片配色，做一個水上高腳屋夜市」

本機開 `skills/papercraft/assets/gallery/index.html` 可以離線看範例集。

## 對派哥

- 想讓網頁或短片「不像 AI 做的」時可以用，例如 AAC 溝通板、儀表板的展示頁，或做給妘妘看的互動小場景
- 跟派哥的 [[paper-cover]]（照片轉手繪紙感插畫，靜態圖）不一樣：這個是 3D 立體、會動、可以互動
- 要裝的話先確認 `~/.claude/skills/` 沒有同名 skill；第三方 skill 裝之前先看一下內容（會跑 `capture.py` 等腳本）

## 相關筆記

- [[emil-kowalski-design-eng-skills-2026-07]] — UI 動畫設計 skill
- [[html-anything-agentic-html-editor-2026-08]] — AI 做 HTML 頁面
- [[replica-skill-clone-any-app-2026-12]] — 另一個網頁相關 skill
- [[higgsfield-mcp-claude-video-gen-2026-07]] — Claude 生影片
- [[lemo-opuscar-claude-code-animation-skill-2026-12]] — Claude Code 純寫程式做動畫短片，99 種風格
