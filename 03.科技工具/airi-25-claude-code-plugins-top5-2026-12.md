---
title: 「25 個 Claude Code 免費外掛」前 5 名——Ponytail、Unslop、Google Elephant-Goldfish、Agent Reach、Claude Code Setup
tags: [claude-code, plugin, skill, ponytail, unslop, elephant-goldfish, agent-reach, claude-code-setup, 工具清單]
source: "[FB Reel｜AI小魔女Airi](https://www.facebook.com/reel/1307819018201444)"
date: 2026-12-07
---

# 「25 個 Claude Code 免費外掛」前 5 名

> 派哥在 TG 丟 FB Reel 說「記一下」。作者「AI小魔女Airi」只公開前 5 個，**剩下 20 個要留言「25」才私訊給你**（典型的留言導流，1,417 則留言大多是「25」）。我沒有幫你留言，只整理公開的 5 個，並各自查了原始出處。

## 總表

| # | 名稱 | 作者說的 | 實際是什麼（我查的） | 你的狀態 |
|---|---|---|---|---|
| 1 | **Ponytail** | 省額度，用量砍半、準度不變 | 讓 AI 少寫不必要程式碼的原則／plugin | ✅ **已經在用**，CLAUDE.md 叫 Codex 的開頭那段就是 Ponytail 原則，見 [[ponytail-ai-simplicity-plugin]] |
| 2 | **Unslop** | 拯救醜醜的 AI 介面，一鍵升級設計師等級 | heydamir/unslop：Claude skill，把「一看就是 AI 做的」介面重新設計成有個性的畫面 | ❌ 沒裝；你已經有 emil-design-eng、impeccable 等設計 skill |
| 3 | **Google Elephant-Goldfish Model** | 專治 AI 亂寫 Bug，Google 工程師每天在用 | **不是模型，是 plugin**。Google 2026-10-22 開源（Apache 2.0）：讓 AI 先寫設計文件再寫程式 | ❌ 沒裝；**最值得試** |
| 4 | **Agent Reach** | 免費抓全網資料（IG、Reddit、LinkedIn） | 開源 Python CLI，讓 Claude Code 等 agent **唯讀**存取 GitHub、YouTube、Reddit、X 等網站 | ❌ 沒裝 |
| 5 | **Claude Code Setup** | Anthropic 官方，自動掃專案配好 Skills 跟 MCP | Anthropic 官方 plugin（claude-automation-recommender） | ✅ **已經裝了**，見 [[claude-code-setup-plugin-2026-06]] |

## 細節

### Unslop
- GitHub：heydamir/unslop
- 安裝：`claude plugin install unslop --marketplace heydamir/unslop`
- 另一個同名的 0design/unslop-skill 需要 Node.js 20+ 跟另外的 MCP server，不要裝錯
- 有評論說目前是早期專案、只有一個人在維護

### Google Elephant-Goldfish Model（EGM）
- GitHub：google/elephant-goldfish-model，Google 開源部落格 2026-10-22 發表
- 做法：
  - **大象（elephant）**：記得全部脈絡的那個 session，負責寫設計文件（spec）
  - **金魚（goldfish）**：什麼都不記得的全新 session，負責審查。因為沒有前面的包袱，比較抓得到問題
  - AI 要先把設計文件寫好、被審過、能辯護，**才可以開始改程式碼**
- README 自己說：小又明確的 bug 照平常方式修就好，不用每次都走這套
- **跟你的規範很合**：CLAUDE.md 第 6 條「改動前先問 Spec」、investment/ 要 Gemini review 的規矩，EGM 就是把這件事自動化

### Agent Reach
- 讓 agent 唯讀讀取 GitHub、YouTube、Reddit、X 等，MIT 授權
- ⚠️ **PyPI 上叫 agent-reach 的套件不是這個專案**，要照 GitHub 上的安裝說明裝
- 另有一個同名的 bojieli/agentreach，是完全不同的東西（讓 agent 透過 SSH 遠端執行）
- 作者說能抓 IG、LinkedIn，我查到的說明主要是 GitHub／YouTube／Reddit／X，IG、LinkedIn 這種要登入的大概不穩
- 你現在抓社群貼文是用 claude-in-chrome（用你登入的 Chrome），私密社團也能看，其實比這個強

## 對派哥的意義

- 5 個裡面 **2 個你已經有**（Ponytail、Claude Code Setup）
- **最值得試：Elephant-Goldfish**，跟你「先寫 spec 再改 code」的規矩一樣，可以拿 investment/ 下一次非小修來試
- Unslop 等下次做 UI（溝通板、儀表板）再考慮，跟現有設計 skill 比一下
- Agent Reach 優先度低，claude-in-chrome 已經夠用
- 剩下 20 個要留言才拿得到，不值得為了清單去留言

## 相關筆記

- [[ponytail-ai-simplicity-plugin]]：Ponytail 原則
- [[claude-code-setup-plugin-2026-06]]：Anthropic 官方 setup plugin
- [[emil-kowalski-design-eng-skills-2026-07]]：已在用的設計 skill
- [[agent-skill-eval-best-practices-2026-07]]：裝 skill 前怎麼評估
- [[claude-ui-design-5-tools-2026-12]] — Astryx、Hallmark 等 5 個設計工具
- [[ecc-everything-claude-code-2026-12]] — ECC 329 個技能大禮包，先不裝
