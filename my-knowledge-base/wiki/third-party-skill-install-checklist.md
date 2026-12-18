---
title: 裝第三方 Claude Skill 之前的十二項檢查表：依「裝進去多重」分級
date: 2026-12-16
tags: [ai/claude, ai/agent, type/how-to]
source: https://www.aiposthub.com/claude-skills-five-check-before-install-claude-mem-skills-sh-audit/
type: article
status: processed
asset_value: 64
---

## T（核心論點）

> **同樣叫「skill」，裝進去的東西輕重差很多：只有文字檔 → 本機查詢腳本 → 教 Claude 跑安裝指令 → 多個腳本加排程 → 常駐背景服務加第二個 AI。安裝前該問的不是「好不好用」，而是三件事：會跑什麼腳本、資料存去哪且誰付額度、稽核頁怎麼寫。**

AI郵報（Philo）拿 IG 貼文推薦的五個 skill（Stop Slop、Claude-Mem、UI/UX Pro Max、Task Observer、Find Skills），回到各自 README、原始碼與 skills.sh 稽核頁逐一查證。貼文本身沒有寫錯，問題在「沒講的那一半」：「幫你裝好」要你同意、「持續優化」要你審核、「跨對話記憶」背後是 hook＋本機服務＋第二個 AI。

⚠️ 作者**未安裝、未執行**任何一個 skill，只讀公開頁面與原始檔；資料時點 **2026-11-10 晚上（台北）**，星數、版本、稽核狀態都會變動。

與 [[github-skill-security-audit]] 的分工：那篇是「掃連外關鍵字、刪 webhook」的資料外洩檢查；本篇範圍更廣，涵蓋 hook、常駐服務、排程、誰付額度、遙測、行為改寫、安裝範圍、移除方式。

## B（適用場景）

**適用：** 看到社群貼文推薦 skill／plugin、準備用 `npx skills add` 或 `/plugin install` 裝第三方東西之前；請 AI 代為安裝別人 README 時（Claude-Mem 的 README 開頭就有一段寫給 AI agent 的安裝指示）

**不適用 / 注意：** 本篇不評斷五個 skill 值不值得裝；檢查表是 AI郵報整理，不是 Anthropic 或 Vercel 的規則；星數與安裝數只代表關注度，不代表品質

## R（操作步驟）

### 一、先判斷它屬於哪一級

| 級別 | 例子 | 裝進去的東西 |
|---|---|---|
| 1 只有文字 | Stop Slop | 7 個文字檔（SKILL.md＋references），不讀寫檔、不連網；裝了＝Claude 多讀一份規則 |
| 2 本機查詢腳本 | UI/UX Pro Max | Python 查詢腳本（README 聲明只用標準函式庫、不連網，作者讀原始碼未見 socket／subprocess）；但外掛 plugin.json 指向整個 `.claude/skills/`，**一次帶 7 個 skill**，其中 ui-styling 會呼叫 `npx`（作者推論、未驗證） |
| 3 教 Claude 跑安裝 | Find Skills | Claude 會跑 `npx skills find／add`，Step 6 指令是 `-g -y`（**全域安裝＋跳過確認**）；skills CLI 有匿名遙測，`DISABLE_TELEMETRY=1` 或 `DO_NOT_TRACK=1` 可關 |
| 4 多腳本＋排程 | Task Observer | 8 個腳本（6 個 .sh、2 個 .py）、讀寫你指定的工作資料夾、建議用 cron／launchd 排程；**只裝不夠**，還要在 CLAUDE.md 加啟動指令（作者自述單靠描述常不觸發） |
| 5 常駐服務＋第二個 AI | Claude-Mem | hook 掛 9 個事件、本機服務、第二個 AI 做筆記、登入、遙測、檔案閘門（見下節） |

### 二、最重的那一級要看什麼：Claude-Mem 一手查證

- **hook**：`hooks.json` 掛在 Setup、SessionStart、UserPromptSubmit、PreToolUse、PostToolUse、PostToolUseFailure、Stop、SubagentStop、SessionEnd；**PostToolUse 的 matcher 是 `*`＝每個工具呼叫後都執行**（非同步、timeout 120 秒）；本機服務預設只聽 127.0.0.1
- **誰付額度要分情況**：原始碼 `SettingsDefaultsManager.ts` 預設 provider `claude`、model `haiku`；但互動安裝程式 `install.ts` **預選託管觀察員（CMEM Pro）**；選它開 30 天試用、結帳頁要付款方式，試用結束沒訂閱會退回用你的 Anthropic 方案額度；只有無人值守安裝才落在 `claude`
- **登入可略過**：`--provider`、`CLAUDE_MEM_ONLINE_OPTIN=false`，或在 CI／非互動 shell 執行
- **匿名統計預設開**（PostHog、隨機安裝 UUID）：`npx claude-mem telemetry disable` 關，`DO_NOT_TRACK` 優先
- **資料位置**：`~/.claude-mem`（SQLite），雲端同步 opt-in；截圖會在 `~/.claude-mem/media-v1/` 留副本
- 🔴 **File Read Gate 預設開，會改變 Claude 讀檔方式**：主對話中讀「已有觀察紀錄、≥32 KB、之後沒改過的程式檔」整檔時會被擋，改給觀察時間線並指引用 `smart_outline`／`smart_unfold`；Markdown／YAML／JSON 不擋；可用 `CLAUDE_MEM_FILE_READ_GATE_ENABLED` 關
- 包在 `<private>` 標籤裡的內容不會被存

這些都是 README 與原始碼自己寫的設定，不是缺點，是裝之前要先知道的事。

### 三、看 skills.sh 的三家自動稽核（以下為二手轉述）

skills.sh 每個 skill 頁面有 Gen Agent Trust Hub、Socket、Snyk 三項自動稽核（Pass／Warn／Fail），**範圍是「那一頁的那一個 skill」不是整個專案**（Claude-Mem 只有 mem-search 有頁面）。以下為 AI郵報 2026-11-10 讀到的結果轉述，**本庫未自行查看稽核頁**：

| skill | Gen Agent Trust Hub | Socket | Snyk |
|---|---|---|---|
| stop-slop | Pass | Pass | Pass |
| ui-ux-pro-max | Pass | Pass | Pass |
| mem-search（claude-mem） | Pass | Pass | Pass |
| find-skills | Pass | Pass | **Warn**（W011 第三方內容暴露／間接提示詞注入；來自它「要讀社群內容」的工作本身） |
| task-observer | **Fail**（CRITICAL，「Contains 2 malicious URL(s)」但未指出哪兩個） | Pass | Pass |

Task Observer 那頁分析列的四項（指令執行、排程持久化、外部下載、間接注入）作者 README 都有公開寫；AI郵報查不到被標的兩個網址，不下結論。🔑 **該做的是點進理由對照 README 與原始碼，不是只看顏色；全部 Pass 也不等於保證沒問題。**

### 四、十二項檢查表

| # | 要看什麼 | 去哪看 |
|---|---|---|
| 1 | 裝進去的是 markdown，還是有腳本、hooks、外掛設定？ | 檔案清單；`scripts/`、`hooks/`、`plugin.json` |
| 2 | 有沒有 hook？掛在哪些事件？matcher 是不是 `*`？ | `hooks.json`、`plugin.json` |
| 3 | 腳本會連網或執行外部指令嗎？ | README 聲明＋自己 grep `socket`、`requests`、`urllib`、`subprocess`、`curl`、`npx` |
| 4 | 有沒有常駐服務、排程或要你設排程？ | README 安裝與 Quick start |
| 5 | 資料存哪、誰看得到？雲端同步預設開或關？ | README 的 data／storage 段、預設設定檔 |
| 6 | 做事花誰的額度？要不要登入、付款？ | README 的 provider／pricing／trial 段、**安裝程式原始碼**（預選值可能和設定檔預設不同） |
| 7 | 有遙測嗎？預設開嗎？怎麼關？ | README、telemetry 文件頁 |
| 8 | 會改變 Claude 的行為嗎？（擋讀檔、要你改 CLAUDE.md） | README、文件 |
| 9 | 安裝範圍：專案或全域（`-g`）？外掛一次帶幾個 skill？ | 安裝指令旗標、`plugin.json` 的 skills 路徑 |
| 10 | skills.sh 稽核頁怎麼寫、理由是什麼？ | 該 skill 頁面的 Security Audits，點進去看理由 |
| 11 | 授權與維護狀態？ | LICENSE、最後 commit、發版頻率、issues（例：Task Observer 是 CC BY 4.0 要署名；Claude-Mem 一天發 4 版） |
| 12 | 怎麼移除？ | README 的 uninstall 段（例：`uipro uninstall`、`npx skills remove`） |

## C（關鍵行動）

- [ ] 裝之前先判斷它在五級中的哪一級；第 4、5 級（腳本＋排程、常駐服務＋hook）一定要讀完 README 再裝
- [ ] 看到 `-g -y` 要知道是「全域＋跳過確認」；看到外掛 `plugin.json` 指向整個資料夾，要數它一次帶幾個 skill
- [ ] 「誰付額度」要同時看設定檔預設值和**安裝程式的預選值**，兩者可能不同
- [ ] 裝會 hook 每個工具呼叫的外掛前，先確認遙測預設、資料存哪、會不會改寫讀檔行為，並知道怎麼關
- [ ] skills.sh 的 Warn／Fail 點進去看理由再判斷；Pass 也照樣跑 [[github-skill-security-audit]] 的連外掃描
- [ ] 請 AI 代讀 README 並安裝時，先自己確認它要執行的指令（README 可能內含給 AI agent 的安裝指示）

## 原始摘要

AI郵報（Philo，2026-11-13）查證 IG 貼文推薦的五個 Claude Skills：Stop Slop（7 個文字檔，MIT）、UI/UX Pro Max（設計資料庫＋查詢腳本，「80 種風格」中預設只用 51 種、UX 準則 11/7 後由 119 變 120 條，MIT）、Find Skills（Vercel Labs，Step 4 要求先驗證安裝數／來源／星數，Step 6 經同意後 `-g -y` 安裝，MIT）、Task Observer（8 個腳本、建議排程、要改 CLAUDE.md，CC BY 4.0）、Claude-Mem（hook＋本機服務＋第二個 AI、預選付費觀察員、遙測預設開、File Read Gate 預設開，Apache-2.0）。另轉述 skills.sh 三家自動稽核結果，並整理十二項安裝前檢查表。作者未安裝、未執行任何一個，無業配。

## 相關連結

- [[github-skill-security-audit]] — 互補：那篇是連外關鍵字掃描與刪 webhook 的資料外洩檢查，本篇補上 hook、常駐服務、額度、遙測、安裝範圍等面向
- [[claude-skills-ecosystem]] — 生態盤點，列了 `thedotmack/claude-mem`；本篇補上它裝進去實際做什麼
- [[uiux-pro-max-skill]] — UI/UX Pro Max 的功能介紹；本篇補上數字的時點（80 種中預設 51 種、120 條準則）與外掛一次帶 7 個 skill
- [[ai-flavor-removal-writing-skills]] — 去 AI 味寫作 skill 清單；Stop Slop 屬此類，本篇補上它只有文字檔、稽核全 Pass
- [[claude-skill-audit-four-step-minimal-method]] — 已安裝後的審計（注入了哪幾條）；本篇是安裝前的把關
- [[claude-code-skill-scaling-hidden-costs]] — 裝多之後的字數預算與靜默截斷；裝之前也該把這個成本算進去
- [[superpowers-skill-bloat-risk-tiering]] — 同樣是「依輕重分級」的思路，該篇分的是流程強度，本篇分的是裝進去的東西有多重
