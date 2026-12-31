---
title: Claude 接 Google 地圖（官方 MCP）：查路況、停車場，兩種接法
source: https://www.facebook.com/share/1AHeHxnmET/
author: Weichu Chen（FB，標示 AI 內容）
tags: [AI工具, Claude, Claude Code, MCP, Google Maps, 旅遊]
date: 2026-12-31
category: 科技工具
---

# Claude 接 Google 地圖（官方 MCP）

> 白話：沒接地圖時 Claude 只能猜車程；接上後會真的去查。派哥 12-31 說「紀一下 參考」。

## 作者的例子
問「下班去看書展，幾點出發比較不塞？」

| 出發 | 17:00 | 17:30 | 18:00 | **18:30** | 19:00 |
|---|---|---|---|---|---|
| 車程 | 35 分 | 35 分 | 35 分 | **30 分** | 28 分 |

- 接之前：猜 19:00 出發、抓 40 分鐘
- 接之後：建議 18:30，只比 19:00 多 2 分鐘，但早 28 分鐘到
- 再問停車（不要機械式）→ 找到平面停車場，走路 7 分鐘到；地址寫進行事曆，點了就能導航（寫行事曆是另外的行事曆連接器，不是地圖 MCP）

## 接法 A：claude.ai 連接器（作者的做法）
1. Google Cloud 開啟「Maps Experience agent tools」，建立 OAuth 的 Client ID 和 Client secret
2. Claude → Connectors → 新增自訂連接器，網址 `https://mapstools.googleapis.com/mcp`，填 ID 和 secret，登入 Google

⚠️ 作者沒提：官方步驟要求這個 Cloud 專案**開啟計費（綁付款方式）**。

## 接法 B：Claude Code + Demo Key（不用綁卡）
官方寫 Demo Key 支援這個服務，放在 `X-Goog-Api-Key` 標頭即可。key 存 `~/.claude/env.sh`，不要貼進聊天或筆記。我還沒實測。

## 費用（官方價目表，2026-12-31 查）
| 等級 | 每月免費 | 超過後每 1,000 次 | 內容 |
|---|---|---|---|
| Essentials | 10,000 次 | US$7 起 | 找店、不含即時路況的車程、天氣 |
| Pro | 5,000 次 | US$14 起 | **即時路況**、沿路找店、評論重點 |
| Demo Key | 每天 100 次 | 不收費，暫停到隔天 | 能不能用 Pro 選項，官方沒寫清楚 |

- 作者說的「進階每月免費 5,000 次」正確；他換算每天約 150 次
- 問一次可能查好幾次：上面比 5 個時段，至少就是 5 次路線查詢

## 注意
- 路況要指定才會算，**預設不含路況**。提問時要講「請考慮路況」
- 未來時段的車程是預估，不是保證；開車最遠可查 365 天後
- 沒有逐步導航；停車場**剩餘車位**查不到
- 日本電車、公車大概查不到，細節見 [[muse-taiwan-usage-notes-2026-12]]

## 相關筆記
- [[muse-taiwan-usage-notes-2026-12]]：同一個 MCP 接到 Muse、完整限制
- [[muse-prompt-library-2026-12]]：「改天去」「行程健檢」提示詞
