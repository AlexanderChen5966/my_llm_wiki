---
title: "Claude Code Templates 破 3.4 萬星！1,980+ Skills、Agents 與 MCP 單行安裝工具解析"
source: "https://www.aiposthub.com/davila7-claude-code-templates-34k-stars/"
author:
  - "[[Philo]]"
published: 2026-11-23
created: 2026-12-01
description: "davila7/claude-code-templates 在 GitHub 突破 3.4 萬星，整合超過 1,980 個 Claude Code 技能、子代理、Hook 與 MCP 元件，支援單行 npx 安裝與合併既有設定。"
tags:
  - "clippings"
status: processed
---
每次開啟新專案準備用 Claude Code 寫程式，你是不是也常常重複同一個動作：翻找舊專案的 `SKILL.md`、複製子代理提示詞、重新貼上 MCP 伺服器的 JSON 設定，甚至一不小心就把既有的設定檔整份蓋掉？

由開發者 `davila7` 維護的開源專案 **Claude Code Templates** （`davila7/claude-code-templates`）在 GitHub 已經累積 34,114 顆星，採用 MIT 授權。它將社群與官方常用的配置拆成超過 1,980 個模組化元件，並搭配 `aitmpl.com` 網頁目錄與單行 `npx` 指令，讓開發者像裝 npm 套件一樣管理自己的 AI 寫碼環境。

![Claude Code Templates 官方元件目錄介面截圖，展示各類 Skills、Agents 與 MCP 擴充元件](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/11/davila7-claude-code-templates-34k-stars-official.png)

Claude Code Templates 彙整超過 1,980 個開源元件並支援單行 CLI 合併安裝。（圖／davila7/claude-code-templates GitHub） 圖片來源： [GitHub / davila7/claude-code-templates](https://github.com/davila7/claude-code-templates?ref=aiposthub.com) 。

## Claude Code Templates 是什麼？為什麼能衝上 3.4 萬星？

Claude Code 的客製化能力建立在許多小型檔案之上，包含技能（Skills）、子代理（Subagents）、Slash 指令、Hooks、MCP 伺服器與全域設定。Claude Code Templates 做的事情，就是把這套配置標準化為可搜尋、可預覽且可組合的開源註冊表。

在官網 `aitmpl.com` 上，你可以先預覽每個元件究竟會寫入哪些檔案，甚至把多個元件勾選組合成一條安裝指令。執行 CLI 安裝時，工具會自動把檔案放到對應路徑，並將設定「合併（Merge）」進現有的配置中，避免直接覆蓋掉你原本調校好的規則。

延伸閱讀： [Google 開源 stitch-skills 與 modern-web-guidance：用 SKILL.md 終結 AI 寫出過時前端碼的痛點](https://www.aiposthub.com/stitch-skills-modern-web-guidance-agent-skill-md/)

## 1,980+ 開源元件全覽：從技能、Hooks 到自主迴圈

根據專案最新的公開統計，這個元件庫已經涵蓋 11 種不同類型的 Claude Code 擴充元件，從單純的提示詞規範到自動化工作迴圈一應俱全：

| 元件類型 | 收錄數量 | 核心用途與實戰範例 |
| --- | --- | --- |
| **Skills（技能）** | 918 | 採漸進式揭露的可重用能力，例如 PDF 處理、前端設計、程式碼審查 |
| **Agents（子代理）** | 422 | 專注單一領域的子代理，例如資安稽核員、前端開發者、資料庫架構師 |
| **Commands（指令）** | 288 | 自訂 Slash 指令，例如 `/generate-tests`、`/security-audit` |
| **MCPs（外部整合）** | 119 | 串接 GitHub、PostgreSQL、Stripe、Supabase、Sentry 等外部服務 |
| **Settings（設定）** | 80 | 逾時控制（Timeouts）、權限白名單與狀態列顯示設定 |
| **Hooks（觸發器）** | 63 | 事件自動化防護，例如強制 Conventional Commits 或阻擋直接 Push |
| **Mods（介面模組）** | 50 | 改變 Claude Code 自身行為與介面，例如機密遮罩（Secret Redactor） |
| **Loops（自主迴圈）** | 18 | 具備目標、間隔與停止條件的自主流程，如文件掃描或建置修復迴圈 |
| **Templates（專案範本）** | 14 | 針對特定語言與框架的完整專案起始設定包 |
| **Sandboxes / Plugins** | 11 / 1 | 涵蓋 E2B、Cloudflare、Docker 沙盒參考範本與 `aitmpl` 市集外掛包 |

延伸閱讀： [Anthropic 官方 2.3 萬星 Claude 免費互動課程懶人包：從提示工程、Tool Use 到提示詞評測一次上手](https://www.aiposthub.com/anthropic-courses-23k-stars-claude-tutorials/)

## 單行指令實戰：搜尋、組合安裝與本地儀表板

使用這套工具不需要預先全域安裝任何常駐服務，直接透過 Node.js 的 `npx` 就能搜尋與套用元件。例如想在終端機搜尋程式碼審查相關元件，或一次安裝一組前端開發技術棧，只要執行以下指令：

```bash
# 搜尋特定關鍵字元件
npx claude-code-templates@latest --search "code review"

# 單一技能安裝
npx claude-code-templates@latest --skill creative-design/frontend-design

# 一次組合安裝子代理、自訂指令與 MCP（加上 --yes 可略過確認）
npx claude-code-templates@latest \
  --agent development-team/frontend-developer \
  --command testing/generate-tests \
  --mcp integration/github-integration \
  --yes
```

除了安裝元件，這個 CLI 還內建三個非常實用的本地診斷與監控工具，且儀表板預設只監聽 `127.0.0.1` 本機迴路，確保你的對話紀錄不會暴露到區網：

- `--analytics`：在 `localhost:3333` 啟動即時工作階段監控與用量統計儀表板。
- `--chats`：在 `localhost:9876` 開啟支援手機版面的對話紀錄搜尋與瀏覽器（遠端伺服器開發者可透過 `ssh -L 9876:localhost:9876` 轉發使用）。
- `--health-check`：一鍵診斷本機 Claude Code 安裝狀態與當前專案配置是否異常。

## 進階元件實戰：用 Hooks、Mods 與 Loops 打造自動防護網

除了最常見的技能（Skills）與子代理（Agents），`claude-code-templates` 真正讓資深工程團隊買單的，是把許多難以手寫除錯的自動化防呆機制打包成單行指令：

```bash
# 套用機密遮罩模組（需 Claude Code 2.1.287+）
npx claude-code-templates@latest --mod security/secret-redactor

# 安裝 Git 規範檢查 Hook 與超時設定
npx claude-code-templates@latest --hook git/conventional-commits --setting mcp/mcp-timeouts

# 部署文件掃描自主迴圈（會一併安裝相依元件）
npx claude-code-templates@latest --loop engineering/docs-sweep-loop
```

以 `--mod security/secret-redactor` 為例，它能在 Claude Code 讀取或輸出環境變數與金鑰時自動進行遮罩處理，降低機密資訊外洩的風險；而 `--loop` 類元件則能自動拉齊整套工作流程所需的技能與指令，讓代理依照設定好的間隔與停止條件自主巡檢專案。

對台灣多數中小型開發團隊而言，這代表過去需要資深架構師花好幾天撰寫的團隊規範（例如強制提交格式、阻擋直接推送主分支、自動化測試生成），現在只要在專案初始化文件裡貼上幾條 `npx` 指令就能完成標準化。

## 版本升級注意：1.31.0 移除的舊參數與替代方案

如果你以前曾看過網路教學文章介紹這套工具，操作時要留意參數版本的更替。從 CLI `1.31.0` 版起，官方已經移除了 `--plugins`、`--skills-manager`、`--command-stats`、`--hook-stats`、`--mcp-stats`、`--agents`、`--studio`、`--sandbox`、`--create-agent` 等 17 個舊版旗標。

現在若想盤點本機每個範圍（Scope）到底安裝了哪些元件，建議直接安裝 `--mod ui/stack-viewer`，之後在 Claude Code 內輸入 `/stack` 指令即可一目了然。此外，部分 `--mod` 與 `--plugin` 元件需要搭配較新版本的 Claude Code（如 2.1.287+ 或 2.1.288+）才能完整支援。

在評估導入第三方模板時，也建議先在 `aitmpl.com` 點進元件頁面逐一檢視實際寫入的檔案內容，確認 Hook 腳本與 MCP 權限符合公司資安規範後再套用至正式專案中。

## 實戰搭配策略：台灣開發者如何挑選第一批元件？

面對超過 1,980 個開源元件，新手最容易犯的錯誤就是一次裝進幾十個技能與子代理，結果反而讓 Claude Code 的系統提示詞過於龐雜，消耗大量 Context Window 卻沒提升寫碼品質。

比較聰明的做法是採「最小必要組合」，依照你手上的專案類型精準挑選三類核心元件：

- **前端與全端網頁專案** ：優先安裝前端設計與介面規範類的 `--skill`（例如 `creative-design/frontend-design`），搭配專案測試生成指令 `--command testing/generate-tests`，讓 AI 產出的畫面與測試覆蓋率從第一天就維持一致水準。
- **後端 API 與資料庫開發** ：重點放在對應資料庫的 `--mcp` 整合（如 PostgreSQL 或 Supabase）與程式碼審查子代理 `--agent development-tools/code-reviewer`，讓代理能直接驗證 Schema 變更並抓出潛在 SQL 效能問題。
- **多人協作與資安敏感專案** ：務必優先導入 `--hook git/conventional-commits` 統一提交格式，並搭配 `--mod security/secret-redactor` 防止對話過程意外將 `.env` 機密金鑰送進上下文，最後再用 `--setting mcp/mcp-timeouts` 避免外部 MCP 伺服器卡死整個工作階段。

此外，別忘了善用內建的 `--health-check` 指令定期檢查專案設定是否衝突，並透過 `--analytics` 觀察哪些技能與指令真正有被高頻呼叫。把不常用的元件果斷移除，才能讓 Claude Code 維持最快、最精準的反應速度。

## 為什麼這套元件庫能成為團隊標準化利器？

過去工程團隊導入 AI 寫碼工具時，最常面臨「每個人本地端的提示詞與規則各寫各的，導致 AI 產出的程式碼風格南轅北轍」的窘境。有人習慣讓代理先寫測試，有人則完全沒設防呆規則，最後 Code Review 的負擔反而變重。

透過 `claude-code-templates` 的組合安裝機制，技術主管可以把團隊認可的測試規範、Git 提交檢查 Hook、MCP 資料庫連線超時設定與資安遮罩模組，通通打包成一條標準化指令寫進專案 README。

新進工程師報到第一天，只要跑完這條 `npx` 指令，他的 Claude Code 就會自動繼承與資深工程師完全一致的技能樹與防護網，不再需要手動複製零散的設定檔。

更重要的是，這套生態系由社群持續更新維護，涵蓋從 Vercel、Neon 到 NVIDIA 新創計畫支持的開源架構，遇到新的模型能力或 Claude Code 新版外掛規格時，通常很快就能在目錄中找到對應的更新範本。

對想要快速建立 AI 工程規範、卻又不想從零維護龐大設定檔的個人開發者與技術主管來說，`claude-code-templates` 省下的不只是複製貼上的時間，更是讓 AI 寫碼流程變得可重複驗證、可跨專案複製的關鍵工具。

延伸閱讀： [OpenAI Cookbook 7.7 萬星官方實戰食譜庫：RAG、Function Calling 與微調程式碼範例免費拿](https://www.aiposthub.com/openai-cookbook-77k-stars-api-patterns/)

## 常見問題（FAQ）

### Q1：使用 npx claude-code-templates 安裝元件會覆蓋我原本的設定嗎？

不會。官方特別設計了設定合併邏輯，執行 CLI 安裝時會將新元件寫入對應目錄，並與你既有的設定檔合併，不會粗暴覆蓋原本的客製化內容。

### Q2：元件的安裝來源安全嗎？會不會有隱私外洩風險？

所有元件皆開源公開於 GitHub，且在 `aitmpl.com` 網頁上可直接預覽該元件會寫入的完整檔案內容再決定是否安裝；內建的 `--analytics` 與 `--chats` 本地儀表板也僅綁定 `127.0.0.1` 運行。

### Q3：如果團隊成員想共用同一套 Claude Code 規範，該怎麼做？

可以把挑選好的 `--skill`、`--agent`、`--hook` 與 `--mcp` 旗標寫進專案的文件或初始化腳本中，讓每位成員拉下程式碼後執行同一條 `npx claude-code-templates@latest` 指令即可同步環境。

### Q4：為什麼某些舊教學裡的 --skills-manager 或 --studio 指令執行失敗？

這些旗標已於 `1.31.0` 版本正式移除。目前執行舊參數時，終端機應會提示對應的替代方案，若要檢視已安裝元件清單，建議改裝 `--mod ui/stack-viewer`。