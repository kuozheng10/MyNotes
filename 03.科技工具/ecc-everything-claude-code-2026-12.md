---
title: ECC（Everything Claude Code）——329 個技能的大禮包，先不裝
source: "[FB Reel Lynexaai](https://www.facebook.com/reel/1068503558838139)（2026-12-18）、[GitHub affaan-m/ECC](https://github.com/affaan-m/ECC)"
tags: [Claude Code, ECC, skill, subagent, hooks, plugin]
date: 2026-12-29
category: 科技工具
---

# ECC：把 Claude Code 變成一個開發團隊

> 派哥丟 FB 影片說「記一下」。作者要留言「ECC」才給連結，下面是我查 GitHub 的結果。

## 一句話

一位工程師把用了 10 個多月的 Claude Code 設定全部公開，免費（MIT 授權）。影片說團隊用它拿過黑客松冠軍，這點我沒查證。

- GitHub：affaan-m/ECC，約 33 萬星（2026-12-29 查）
- 內容比影片說的多：**72 個子代理、329 個技能、99 個指令**，加上自動化 hooks、記憶、安全掃描 AgentShield
- 也支援 Codex、Cursor、Gemini 等

## 它的工作流程

先計畫 → 寫測試 → 實作 → 用新的對話審查 → 驗證 → 記住 → 改進

## 對派哥：先不裝

- 你已經有 70 個左右的技能，再加 329 個，Claude 更容易挑錯，也更吃額度
- 它的 hooks 和記憶會跟你現有的記憶、GBrain、交班單重疊
- 你要的「寫完審查、存記憶」現有的都有了

**值得借的**：審查時開新的對話，不要讓寫的人自己審；裝新技能前先掃一次安全。

**哪天要裝**：官方指令是 `npx ecc-universal@2.2.3 setup`。只從官方 GitHub 或 npm 裝，外掛和手動安裝選一種，兩種都裝會重複執行。先裝在單一專案試，不要裝全域。

## 相關筆記

- [[airi-25-claude-code-plugins-top5-2026-12]] — 其他熱門外掛
- [[claude-code-setup-plugin-2026-06]] — 官方的設定建議外掛
- [[ponytail-ai-simplicity-plugin]] — 反方向：越少越好
