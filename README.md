# 📚 academic-reference-finder — 學術文獻查找技能（零金鑰）

> 丟幾個關鍵字給 AI Agent，自動搜尋相關文獻：**期刊論文優先、附完整引用格式與摘要**，
> 並優先提供可免費下載的版本連結。寫報告、做行動研究、指導科展都用得上。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## 這是什麼

一個給 Claude Code / OpenCode / Codex 等 AI Agent 用的文獻查找技能：

- 依可信度排序來源：期刊論文 → 專書 → 官方報告 → 其他
- 每筆附**完整引用格式**（APA 等）與摘要說明
- 優先給**可免費下載**的全文連結（OA 版本、預印本）
- **完全免 API 金鑰**（使用 Agent 內建的網路搜尋能力）

## 安裝方式

**Claude Code**（下載 ZIP 或 clone 後）：
```powershell
Copy-Item -Recurse skill "$env:USERPROFILE\.claude\skills\academic-reference-finder"
```

**OpenCode**：目標改為 `~/.config/opencode/skills/academic-reference-finder`。

## 需求

- Agent 需具備網路搜尋能力（Claude Code 內建 WebSearch 即可）

## 怎麼觸發

對你的 Agent 說：「幫我找 XXX 的文獻」「查一下差異化教學相關的論文」「我需要這個主題的 references」。

## 授權

MIT — 歡迎老師們自由使用與改作。
