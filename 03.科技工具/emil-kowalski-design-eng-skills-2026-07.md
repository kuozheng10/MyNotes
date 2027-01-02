---
tags: [ai-coding, claude-code, skill, ui-design, animation, frontend, open-source]
source: https://github.com/emilkowalski/skills
date: 2026-07-04
category: 03.科技工具
---

# Emil Kowalski：給 Coding Agent 的設計工程 Skills

> **一句話**：前 Vercel / Linear 設計工程師（Sonner、Vaul 元件作者）把多年 UI/動畫審美經驗包成 Skills，讓 Codex / Claude Code / Cursor 寫 UI 動畫時更接近資深設計工程師的判斷。

---

## 核心理念

> "AI doesn't replace such expertise, it amplifies what you can get out of it."

這些 skills 專門解決 AI coding agent 常犯的設計錯誤：選錯緩動函數（easing）、用不恰當的視覺元素等——AI 不是不會做動畫，是沒有品味判斷力，這套 skills 就是把品味判斷力外部化。

## 三個 Skills

| Skill | 用途 |
|-------|------|
| **emil-design-eng** | 主要技能，涵蓋動畫與設計建議 |
| **review-animations** | 依特定規則嚴格審查動畫實作 |
| **animation-vocabulary** | 教你用精確詞彙跟 AI 溝通動畫需求，講對詞才能要到對的效果 |

## 安裝方式

```bash
npx skills@latest add emilkowalski/skills
```

## 專案數據

| 指標 | 數字 |
|------|------|
| Stars | 4.8k |
| Forks | 334 |
| License | MIT |
| Commits | 17（精簡） |

## 延伸資源

- animations.dev — 作者的動畫專業知識網站
- emilkowal.ski/skill — 完整介紹

---

## 對派哥的意義

- 派哥已有 `frontend-design`、`impeccable`、`web-design-guidelines` 等 UI 設計相關 skill，這套是**作者本人（真正資深設計工程師）背書**的版本，專攻動畫細節（緩動函數、視覺元素選擇），跟現有 skill 互補而非取代
- 若之後有派哥自己的 Vercel 專案（investment-dashboard / my-wallet-trip / insurance-tracker）要做動畫細節優化，可以考慮安裝這套來源

## 相關筆記

- [[eli5-plugin-marketplace-2026-08]] — Skills 生態演進「中期：有人把 skill 打包成模組」的代表案例，這套就是；現在進到官方 marketplace 階段
- [[claude-ui-design-5-tools-2026-12]] — Astryx、Hallmark 等 5 個設計工具
- [[lutu-travel-app-ui-icons-2027-01]] — 可愛繪本風 UI 和圖示拆解
- [[stash-savings-app-ui-goal-progress-2027-01]] — 存錢 App UI：讓人看到目標越來越近
