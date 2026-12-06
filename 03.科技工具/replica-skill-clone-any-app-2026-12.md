---
title: Replica Skill：11 個免費 Claude Skill 複製任何 App（拆解→重做→測試→修使用者痛點）
source: https://www.facebook.com/share/r/1BAi2fQn2M/?mibextid=wwXIfr
repo: https://github.com/Jakeschincariol/replica-skill
author: AI小魔女Airi（FB Reel）；Skill 作者 Jake Schincariol
tags: [AI工具, Claude Code, Skill, 複製App, 產品開發, 開源]
date: 2026-12-02
category: 科技工具
---

# Replica Skill：11 個 Claude Skill 複製任何 App

> 白話：一包免費（MIT）的 Claude Skill，把「抄一個 App 自己做」拆成 11 步：先拆解別人的 App 長什麼樣，再重做、抓 bug、跟原版比完成度，最後讀原 App 的負評把大家最討厭的地方修掉，變成你能賣的版本。FB Reel 說「留言拿連結」，其實 GitHub 公開就有，不用留言。
>
> 作者強調：**只複製功能跟流程（clean-room），不抄程式碼、logo、文案、內容**，Skill 裡有擋。

## 基本資料（2026-12-02 查 GitHub）
| 項目 | 內容 |
|---|---|
| Repo | github.com/Jakeschincariol/replica-skill |
| Stars | 約 11,100 |
| 授權 | MIT，免費、不用註冊、不用 API key |
| 需求 | Python 3.8+（不用 pip install） |
| 建立 | 2026-10-03 |

## 11 個 Skill（照順序跑，每步讀上一步寫在 `replica/` 資料夾的結果）
| 指令 | 做什麼 |
|---|---|
| `/replica-recon` | 拆解目標 App：畫面、流程、元件、資料模型（從公開頁面、截圖、商店頁、你自己的帳號） |
| `/replica-architect` | 規劃技術架構、DB schema、API |
| `/replica-design` | 重建設計系統（顏色、字型、間距、元件）成 tokens |
| `/replica-build` | 照拆解結果一頁一頁重做 |
| `/replica-backend` | 登入、資料庫、金流、串接 |
| `/replica-test` | 把每個流程點過一遍抓 bug |
| `/replica-diff` | 跟原版比，給完成度分數＋缺什麼 |
| `/replica-entrepreneur` | 讀真實使用者負評 → 變成修正清單＋市場定位 |
| `/replica-brand` | 取名、換品牌 |
| `/replica-launch` | Landing page、定價、App Store 上架文案 |
| `/replica-deploy` | 上線到自己的網域 |

流程：recon → architect → design → build → backend → test → diff → entrepreneur → brand → launch → deploy

## 安裝
- Claude 對話直接貼 repo 網址＋「install skill」
- Claude Code plugin：`/plugin marketplace add Jakeschincariol/replica-skill` → `/plugin install replica-skill@replica-skill`（指令會變 `/replica-skill:replica-recon`）
- 或 clone 後 `cp -r replica-skill/replica-* ~/.claude/skills/`（指令是 `/replica-recon`）

## 派哥註記
- 最有料的是 **`replica-entrepreneur`**：讀負評找痛點這招，單獨拿來評估「要不要自己做某個工具」也好用，不一定要整包跑
- `replica-design` 跟 [[awesome-design-md]] 那種「把網站設計系統抽成 DESIGN.md」是同一路
- 有附 Python 工具，裝之前照慣例先看過 SKILL.md 跟 scripts 再裝（先查有沒有重複的 skill）
- 「複製 App」法律風險要自己顧：功能流程可以參考，商標、文案、素材不要碰

## 相關筆記
- [[awesome-design-md]] — 抽網站設計系統成 DESIGN.md
- [[static-site-ai-rebuild-2026-07]] — 用 AI 把舊網站重建成靜態站
- [[eli5-plugin-marketplace-2026-08]] — Claude Code plugin marketplace 怎麼裝
- [[anthropic-skill-three-layers-2026-06]] — Skill 三層結構

- [[snag-app-solo-founder-30k-mrr-playbook-2026-12]] — 大學生做 Snag App 月收 3 萬美元：抄已在賺的＋Claude Code 4 小時寫完＋素人影片測廣告＋LTV 算預算
