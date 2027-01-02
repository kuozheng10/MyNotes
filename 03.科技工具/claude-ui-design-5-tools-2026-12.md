---
title: Claude 做網頁不要一臉 AI 味——5 個設計工具（Astryx、Hallmark、21st、Hairline、Unslop）
source: "[FB Reel AIharrylee](https://www.facebook.com/reel/1509487344650461)（2026-12-28）"
tags: [Claude Code, UI, 設計, skill, MCP]
date: 2026-12-29
category: 科技工具
---

# 5 個讓 Claude 設計更好看的工具

> 派哥丟 FB 影片說「記一下」。作者要留言「設計」才給連結，下面是我自己找到的 GitHub，星數 2026-12-29 查。

| 工具 | 做什麼 | GitHub | 星數 |
|---|---|---|---|
| **Astryx** | Meta 開源的設計系統，元件風格一致 | meta/astryx | 3.8 萬 |
| **Hallmark** | 50 種設計主題，專治「一看就是 AI 做的」 | Nutlope/hallmark | 7.4 萬 |
| **21st MCP** | 1 萬多個現成元件可以挑 | 21st-dev/magic-mcp | 7,300 |
| **Hairline** | 會跟著滑鼠動的線條立體圖 | lucasmarkes/hairline | 5,500 |
| **Unslop** | 檢查做好的畫面，找出 AI 味再重做 | heydamir/unslop | 3.5 萬 |

- Unslop 同名的很多，影片沒露出網址，我選星數最高、說明最吻合的那個
- 前四個授權是 MIT 或 ISC

## 對派哥

**先不裝。** 你已經有 impeccable、emil-design-eng、frontend-design、ui-ux-pro-max 這幾個設計技能，再疊會互相打架。

- **真的要試，選 Hallmark**：主題多，可以拿一頁儀表板做前後對照
- 溝通板或儀表板做完覺得有 AI 味，再試 Unslop
- Astryx 要整個專案改用它的元件，現有的不值得搬
- Hairline 是裝飾用，你的工具用不到

## 續篇：5 個網頁動效元件網站（2026-12-30 補）

> 派哥在 TG 貼文字說「記一下」，沒附來源連結。原文主張：AI 做的網頁看起來都差不多，缺的是動效元件；接案做落地頁先從這裡挑，比從零刻快。星數、授權 2026-12-30 查。

| 網站 | 拿來做什麼 | 授權／費用 | GitHub 星數 |
|---|---|---|---|
| [React Bits](https://reactbits.dev) | 文字、背景動畫，複製就能用 | 可商用，**不能把元件本身拿去賣**（MIT＋Commons Clause） | 5.5 萬 |
| [Magic UI](https://magicui.design) | 落地頁區塊、動效元件 | 開源版 MIT | 2.5 萬 |
| [Aceternity UI](https://ui.aceternity.com) | 首頁最上面的大畫面，效果最搶眼 | 有免費元件；全套付費 US$169（一年更新）／US$199（終身） | — |
| [Uiverse](https://uiverse.io) | 按鈕、載入動畫等小元件（CSS 或 Tailwind） | 元件庫 MIT | 1.6 萬 |
| [21st.dev](https://21st.dev) | 逛別人做好的完整區塊找靈感 | 每個元件授權看原作者，用之前要看；示範圖片不能拿來用 | 5,700 |

- Uiverse 擋自動讀取，網站本身我沒看到內容，授權是看它的 GitHub（uiverse-io/galaxy）
- 21st.dev 就是上面表格「21st MCP」的同一家

### 我的看法

- 原文說對一半：動效能讓頁面有記憶點，但「AI 味」多半來自配色、字體、排版都用預設值。只加動畫，會變成**會動的 AI 味**
- 一頁挑 **1～2 個**就好，疊太多會花又會慢

### 對派哥

- **要做一頁式介紹網頁時再來挑**，現在不用裝
- 儀表板、記帳 App 每天看，不適合花俏動畫；最多用在數字跳動、載入中
- **溝通板不要加**：會動的背景容易讓妘妘分心
- 用法：把喜歡的元件網址丟給 Claude，說「首頁標題用這個，顏色照我的，手機要順，系統設定減少動態時要關掉」

## 相關筆記

- [[airi-25-claude-code-plugins-top5-2026-12]] — Unslop 安裝方式
- [[emil-kowalski-design-eng-skills-2026-07]] — 已裝的設計技能
- [[lutu-travel-app-ui-icons-2027-01]] — 可愛繪本風 UI 和圖示拆解
