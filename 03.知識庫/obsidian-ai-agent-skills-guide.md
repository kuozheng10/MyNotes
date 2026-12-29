---
title: Obsidian × AI Agent — 必裝 Skills 與避坑指南
tags: [obsidian, openclaw, skill, defuddle, mermaid, excalidraw, 知識管理, 必學]
date: 2026-04-11
category: AI工具
source: https://youtu.be/ivApMNUlmWg
---

## 核心原則

> 「Skill 不能亂裝」— 裝錯 Skill 會狂耗 Token，知識庫效率反而更差。

---

## ❌ 避坑

### 不要用 OpenClaw 官方庫的舊版 Obsidian Skill
- 只做底層讀寫，**狂耗 Token**
- 改裝 **官方正版 obsidian CLI**（最低 token 消耗）

---

## ✅ 必裝

### 1. defuddle（神級剪藏）
- 網頁 + YouTube 剪藏工具
- **免設定 Cookie** 即可精準轉錄圖文與影片精華
- 目前派哥的 summarize_url.sh 用 Gemini CLI 抓，可評估是否換 defuddle

### 2. Obsidian Markdown Skill（排版禁忌設定）
AI 常有「格式幻覺」，把你的排版規則寫進 Skill：
```
禁用規則：
- 禁用一級標題（# H1）→ 改用 H2 開始
- 拒絕過度縮排（超過 2 層的列表）
- 不加多餘的粗體強調
```
→ 產出筆記可直接發文，不用再修格式

### 3. 視覺化三劍客（Axton 優化版）
捨棄官方白板工具，改用 AI 博主 Axton 的版本：

| 工具 | 用途 | 解決問題 |
|------|------|----------|
| **json-canvas** | 心智圖 / 白板 | 文字溢出問題 |
| **Mermaid** | 流程圖 / 架構圖 | 圖形精準對齊 |
| **Excalidraw** | 手繪風示意圖 | 自由排版 |

---

## 對派哥的直接應用

| 現狀 | 可改進 |
|------|--------|
| 用 obsidian-llm-knowledge-management Skill | 評估換 obsidian CLI（省 token） |
| summarize_url.sh 用 Gemini 抓網頁 | 評估加入 defuddle 提升品質 |
| MyNotes 無視覺化 | 加 Mermaid 生成概念地圖（健檢時） |
| AI 生成 md 排版不一致 | 在 CLAUDE.md 加 Markdown 排版規則 |

---

## 續篇：官方 Connectors，讓不同 AI 共用一個筆記庫（2026-12-29 補）

> 來源：[FB Desolve.AI](https://www.facebook.com/watch/?v=1624446502783250)（2026-12-28），對照 [Obsidian 官方說明](https://obsidian.md/help/connectors)。

**在解決什麼**：昨天跟 ChatGPT 討論的，今天 Claude 不知道。把重點存進同一個 Obsidian，兩邊都去讀，不用複製聊天記錄。

**三步**
1. 寫一篇「About Me」：職業、工作習慣、喜歡的回答方式、進行中的專案
2. 在 ChatGPT、Claude 的外掛目錄搜 Obsidian，裝上
3. 每次開工先叫 AI 讀這篇

**接力的兩句話**
- 討論完：「幫我把今天討論的內容、已經確認的決定、接下來要做的事，全部更新到 Obsidian。」
- 換另一個 AI：「讀 Obsidian 裡最新的專案筆記，照已經確認的方案繼續做。」

**官方說明補充**
- 支援 Claude、ChatGPT、Codex、Cursor、Muse、OpenClaw、Hermes 等
- 內容是 7 個技能：Markdown、Bases、Canvas、CLI、Headless、defuddle、knap
- CLI 那個要開著 Obsidian 桌面 App，並打開設定裡的 Obsidian CLI
- Muse 在雲端跑，不能用 CLI；要用 Headless 的話，筆記會同步到 Meta 的雲端
- AI 讀到的筆記會送給那家的模型，密碼、銀行資料不要放

**對派哥：觀念已經在用，不用裝**
- MyNotes 就是共用筆記庫，[[North Star]] 就是 About Me，Claude 每次開工會自動讀
- MyNotes 是公開的，要讓 ChatGPT 或 Muse 認識你，叫它讀 `https://github.com/kuozheng10/MyNotes/blob/main/North%20Star.md` 就行（還沒實測）
- 缺的是反方向：ChatGPT、Muse 的結論存不回來。Muse 可以走 Drive 收件匣，ChatGPT 目前貼到 TG 說「記一下」
- North Star 停在 2026-04-06，該更新了

---

## 連結筆記
- [[cross-model-workflow-three-paths]] — 多個 AI 接力的三種做法
- [[muse-taiwan-usage-notes-2026-12]] — Muse 使用心得
- [[obsidian-llm-knowledge-management]] — Obsidian × LLM 知識管理
- [[vault-search-obsidian-plugin]] — Obsidian Vault Search
- [[claude-token-saving-tips]] — Claude 省 token 策略
- [[toonify-mcp-token-compress]] — Token 壓縮工具
