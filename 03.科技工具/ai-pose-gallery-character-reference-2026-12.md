---
title: AI Pose Gallery 中文版——挑人物、衣服、姿勢，自動組好生圖提示詞的網站
tags: [AI生圖, 提示詞, 角色設定卡, 角色一致性, Muse, GitHub]
date: 2026-12-30
category: AI工具
source: "[Threads juzi3839](https://www.threads.com/@juzi3839/post/DhhtCa-jAUp)、[GitHub anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh)"
---

# AI Pose Gallery：像換裝遊戲一樣組生圖提示詞

> 派哥在 TG 丟 Threads 連結問「記一下 有用嗎？」。我看了 GitHub 說明，確認網站打得開；**沒有實際拿它生圖**。

## 有用嗎

**有一點用，當查詢網站就好，不用安裝。** 最值得用的是「角色卡」：做影片時讓同一個人物從頭到尾長得一樣。平常不做人物圖就用不到。

## 是什麼

- 網站：<https://ai-pose-gallery.anhao.app/>（免安裝，手機可開，介面是簡體中文）
- 1,000 張原創角色卡、3,224 套服裝、1,439 個姿勢、1,499 位人像、12 種畫風
- 挑好後自動組出提示詞。**不填 API key 也能複製提示詞**，拿去別的工具用
- GitHub 約 13,000 星，2026-10-27 建立，12-29 還在更新（2026-12-30 查）

## 派哥怎麼用

1. 開 [角色卡創作台](https://ai-pose-gallery.anhao.app/character-studio)，選版式和風格
2. 複製提示詞，貼到 Muse 或 ChatGPT，生出一張「正面／側面／背面」角色卡
3. 之後每一場圖、每一段影片都附上這張卡，人物比較不會變臉

接法跟 [[muse-video-2-guide-2026-12]] 的「角色圖只做一次」一樣，這個網站是幫忙省掉寫提示詞。

## ⚠️ 注意

- **API key 不要填進這個網站**：它支援填 key 直接生圖，而且通義千問、豆包會經過它的伺服器轉送。複製提示詞就夠用
- **圖片不等於免費商用**：GitHub 標的 MIT 是專案授權，但 README 寫明姿勢、服裝、人像圖的版權屬於原作者，只供學習創作。要公開發的影片，用自己生的角色，不要直接拿圖庫的圖
- **有成人內容**：預設安全模式會藏起來，別關，也別直接給小孩用
- 不要上傳家人照片
- 不用整包下載：README 寫圖庫約 6.8 GB

## 給 Claude 用的方式（沒裝）

有免費、只讀的 MCP：`https://ai-pose-gallery.anhao.app/mcp`，可以讓 Claude 直接搜服裝和姿勢。現在用量不大，先不接；常做人物影片再說。

## 相關筆記

- [[muse-video-2-guide-2026-12]] — Muse 影片攻略，角色圖＋場景圖做法
- [[awesome-gpt-image2-prompts]] — GPT Image 提示詞庫
- [[muse-prompt-library-2026-12]] — Muse 提示詞庫
