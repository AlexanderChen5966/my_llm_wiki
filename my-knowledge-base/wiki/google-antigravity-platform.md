---
title: Google Antigravity：從 AI IDE 到 Agent 開發平台
date: 2026-05-28
tags: [ai/agent, dev/architecture]
source: https://www.darrelltw.com/google-antigravity-ide/
source_2: https://medium.com/@simon3458/google-io-2026-antigravity-cli-cb19b42706a6
source_3: https://www.bnext.com.tw/article/93387/google-antigravity-knowledge-work-guide
type: article
status: processed
asset_value: 36
---

## T（核心論點）

Google Antigravity 在 Google I/O 2026（5/19）從單一 AI Coding IDE 進化為完整 Agent 開發平台：Antigravity Harness 統一了 Gemini API Managed Agents、AI Studio、桌面版三條產品線，同時把 Gemini CLI 併入並以 Go 重寫為 Antigravity CLI（`agy`）。

## B（適用場景）

**適用：** 正在用 Gemini CLI 的開發者需要在 6/18 前遷移；想使用 Google 生態 Agent 開發平台（類似 Codex App 但對 Google 工具鏈）。

**不適用 / 注意：** Antigravity CLI 是 Gemini CLI 的替代品而非升級——指令語法全面更換（`gemini` → `agy`），設定路徑也改變。

## R（三大產品架構）

| 產品 | 定位 | 類比 |
|------|------|------|
| **Antigravity**（桌面 app）| 多 session 任務管理介面 | 類似 Codex App |
| **Antigravity IDE**| 原 Antigravity，重命名 | 類似 Cursor/Windsurf |
| **Antigravity CLI**（`agy`）| 取代 Gemini CLI，Go 重寫 | 類似 Gemini CLI |

共用底層：**Antigravity Harness**（agent runtime）。

## Gemini CLI → Antigravity CLI 遷移指南

**遷移期限**：2026-05-19 至 2026-06-18（30 天）

**指令更換**：
```bash
# 舊
gemini "explain this code"

# 新
agy "explain this code"
```

**設定搬家**（官方工具自動完成）：
- `~/.gemini/` → Antigravity 設定目錄
- 自訂指令、MCP server、hooks、skills 全部可遷移

**安裝 Antigravity CLI**：
```bash
# macOS (30 秒安裝)
brew install google/antigravity/agy
```

## C（關鍵行動）

- [ ] 若使用 Gemini CLI，在 2026-06-18 前完成遷移（CI 腳本中的 `gemini` 要換成 `agy`）
- [ ] 確認 `~/.gemini/` 的 MCP server 設定是否正確搬到新路徑
- [ ] 評估 Antigravity App 是否適合取代現有 Codex App 工作流

## 補充資料：Claude → Antigravity 2.0 MCP 移植防坑

來源：BASHCAT（hackmd.io，2026-05-25）

**核心問題**：Claude Desktop 的 MCP 設定直接移植到 Antigravity 2.0 會靜默失敗（Silent Failure）——遠端 HTTP MCP 連線無聲失效，`npx` 啟動的工具找不到命令。

| 問題 | 原因 | 解法 |
|------|------|------|
| 遠端 HTTP MCP 失效 | 執行 context 的認證/代理設定不同 | 改用 stdio 模式或重新設定認證 |
| `npx` 找不到命令 | Antigravity 的 PATH 未繼承 Node 路徑 | 改用絕對路徑 `~/.nvm/versions/node/.../bin/npx` |

原文附 Python 腳本可自動轉換 Claude Desktop MCP 設定為 Antigravity 格式。移植後務必逐一測試。

**2026-12-15 補充（來源：數位時代〈Antigravity 的「非工程師」入門教學！讓AI整理整個資料夾，報價單、會議紀錄都能做成總覽〉，一天一AI，2026-12-08，https://www.bnext.com.tw/article/93387/google-antigravity-knowledge-work-guide）**

> 作者有實際安裝試用；功能與方案資訊整理至 2026-12-07，以 Google 官方公告為準。檔尾業配與付費服務推廣略過。

- **Knowledge Work 介面（2026-11 新增）**：首次啟動會問平常做哪類工作，選 Knowledge Work 後畫面以對話、文件與工作成果為主，收起終端機與程式碼功能；官方說明它和 Software Engineering 用的是**同一個 AI 代理，只是畫面不同**。桌面版支援 macOS、Windows、Linux，選單英文但可用中文下指令。和網頁版 Gemini 的差別：能直接開本機工作資料夾、讀多份檔案、把成果存成新文件
- **方案（依官方 Docs）**：免費帳號與 Google AI Plus 可用 Gemini 4 Hydrogen、額度每週更新；AI Pro／Ultra 額度較高、可用更多模型
- 🔴 **作者實測與官方文件不一致**：官方 Docs 說 Business 與 Gemini Enterprise 帳號不能切換介面，但作者用**公司帳號實測可以切到 Knowledge Work**——帳號類型的實際行為要自己確認，不要只看文件
- **裝好先改兩個設定**：Settings → General 的 **Permission preset** 改 **Request Review**（執行指令或需審核的操作前先問）；AI Pro／Ultra 到 Settings → Models 把 **AI Credit Overages** 設 **Never**（額度用完不自動扣額外點數）
- **內建 `/grill-me`**：需求說不清時，它會用卡片一次問一題並附建議答案；可加一句「等我確認計畫後再執行」先看計畫。作者也請它把在 Claude 做好的工作流同步裝進 Antigravity——整理成流程的工作方法換工具時不一定要重來
- **輸出檢查清單**：有沒有漏檔、金額／日期／人名有沒有抄錯（掃描檔特別注意）、模糊資訊有沒有標「待確認」、重要內容能否附原始頁碼；也要看語意（例：兩家都報 10 萬，一家含稅一家未稅）。發現錯可選取文字按 **Quote** 針對該段追問
- **第一次使用的三個提醒**：檔案在本機不代表只在本機處理（內容仍可能送到雲端模型）；先複製檔案到新資料夾再測；先用 3–5 份非機密檔案試格式與正確性。同類的桌面代理操作本機檔案做法可對照 [[gemini-desktop-assign-mode-obsidian-computer-use]]

## 相關連結

- [[dual-tool-strategy]] — Gemini CLI + Claude Code 雙工具策略（CLI 工具已替換為 agy）
- [[gemini-cli-subagent]] — Gemini CLI 接入 Claude Code 具體設定（指令需更新為 agy）
- [[google-adk-2-graph-workflow]] — Google ADK 2.0（Antigravity Harness 底層）
