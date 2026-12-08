---
title: AI 週報：Inkling 2 Mini（Mac 本機跑的寫程式模型）＋ Ideogram 4.6（只改圖上指定細節）
tags: [AI週報, 本地模型, Thinking Machines Lab, Inkling, 開放權重, Mac, Apple Silicon, Ideogram, AI修圖, 生圖]
date: 2026-12-09
category: 科技工具
source: "[FB Reel TMR 行銷資料科學](https://www.facebook.com/reel/2232447154342687)"
---

# AI 週報：小模型 Inkling 2 Mini ＋ 修圖模型 Ideogram 4.6

> 派哥在 TG 丟 FB Reel 說「記一下」。**影片內容讀不到（FB Reel 限制），以下只有貼文文字說明**。作者 TMR 行銷資料科學，文末是課程推廣。兩個都是我知識截止後的新東西，數字都是作者轉述的官方說法，我沒查證。

## 1. Inkling 2 Mini（Thinking Machines Lab）

- **公開模型權重**（開放權重，可以下載自己跑）
- 做法：讓模型的部分層**反覆運算**，用更少的生成字詞完成推理
- 官方說：在**千億參數以下**的開放權重模型中，多項**程式開發評測第一**
- 硬體：**Apple 晶片、記憶體至少 32 GB 的 Mac** 就能本機執行

## 2. Ideogram 4.6

- 強項：**只改圖上指定的細節**，其他保留原圖（例：商品圖材質從金屬換皮革、換衣服、改圖中文字）
- Rapidata 多步驟修圖評測 **11/17 榜單 1,892 分第一**
- 支援**原生 4K** 生圖

## ⚠️ 我補的

1. 「評測第一」是官方/榜單說法，實際寫程式能力要自己測，小模型通常還是比不上雲端大模型
2. 32 GB 是最低門檻，跑起來的速度要看實際機器
3. 要試的話先查 Thinking Machines Lab 官方頁面跟授權條款（能不能商用）

## 對派哥的意義

- 想在 Mac 本機跑寫程式模型（不花 API 額度、資料不出電腦）可以列入觀察，跟 [[apple-mlx-local-agent-2026-06]] 的本地 Agent 思路一樣。⚠️ 但派哥這台 Mac 是 **16 GB**（2026-12-09 查），不到 32 GB 門檻，目前跑不動
- save-sop 初篩用的本地模型是 MLX 的 Qwen3-4B，如果之後要換更強的本地模型，這顆可以當候選（要實測）
- Ideogram 4.6 適合改商品圖、圖卡上的字，跟從零生圖是不同用途

## 相關筆記

- [[apple-mlx-local-agent-2026-06]] — Apple MLX 本地跑 Agent
- [[local-agent-mcp-strategy-2026-08]] — 本地 Agent 策略
