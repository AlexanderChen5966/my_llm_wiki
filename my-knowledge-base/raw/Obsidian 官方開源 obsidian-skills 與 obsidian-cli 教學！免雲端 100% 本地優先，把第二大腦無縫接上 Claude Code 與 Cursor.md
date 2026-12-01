---
title: "Obsidian 官方開源 obsidian-skills 與 obsidian-cli 教學！免雲端 100% 本地優先，把第二大腦無縫接上 Claude Code 與 Cursor"
source: "https://www.aiposthub.com/obsidian-skills-cli-official-ai-agent-guide-20261129/"
author:
  - "[[Philo]]"
published: 2026-11-29
created: 2026-11-30
description: "想讓 AI 幫你整理 Obsidian 筆記又怕隱私外洩？完整教學 Obsidian 官方開源 obsidian-skills 與桌面版 obsidian-cli，100% 本地優先安全串接 Claude Code、Cursor 與 Obsidian Bases 資料庫。"
tags:
  - "clippings"
status: "inbox"
---
花了三年在 Obsidian 裡累積上千篇讀書筆記、會議紀錄、專案規格與私人日記，卻在 AI 代理爆發的這一年陷入兩難：想讓 Claude Code 或 Cursor 幫你跨筆記找關聯、整理每日待辦、批次補齊 YAML 屬性，但一想到過去必須裝一堆來源不明的第三方外掛，或是把整座知識庫同步到雲端向量資料庫，心裡那道隱私警鈴就響個不停。

過去很長一段時間，讓 AI 代理操作本地 Markdown 筆記本其實暗藏不少風險。直接讓代理用終端機腳本亂改檔案，常常一不小心就把 Obsidian 特有的雙向連結（Wikilinks `[[...]]`）、Callout 區塊語法、Frontmatter 屬性或是標籤格式改到支離破碎；更麻煩的是，一旦筆記數量破千，代理光靠 `grep` 硬搜整個資料夾，既浪費 Token 又抓不到筆記之間的反向連結脈絡。

現在，這套「第二大腦接上 AI 代理」的拼圖終於由官方親自補齊。Obsidian 正式推出開源 AI 代理技能庫 **`obsidian-skills`** ，並搭配桌面版內建的 **`obsidian-cli`** 指令列介面，讓 Claude Code、Cursor、ChatGPT 等主流 AI 代理能以 **100% 本地優先（Local-First）** 的架構，直接讀懂 Obsidian 的專屬語法、安全讀寫筆記、維護雙向連結，甚至直接操作全新的 **Obsidian Bases** 結構化資料庫——全程不必把私人知識庫交給任何第三方雲端託管。

這篇文章將帶你搞懂 `obsidian-skills` 與 `obsidian-cli` 各自扮演的角色、一步步完成本機安裝與權限隔離設定，並分享四套台灣知識工作者與工程師今天就能上線的自動化筆記工作流。

![Obsidian 官方開源 obsidian-skills 與 obsidian-cli 教學！免雲端 100% 本地優先，把第二大腦無縫接上 Claude Code 與 Cursor](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/11/ai-news-x-30-20261129-cover-17.jpg)

Obsidian 官方 官方視覺與技術參考（來源：https://obsidian.md/）

![](https://www.youtube.com/watch?v=3G8hOHw-DIg)

官方影片參考：Build a Second Brain with Obsidian and Claude Code

## 為什麼需要官方 obsidian-skills 與 obsidian-cli？拆解雙引擎架構

很多人看到新名詞會疑惑：「Obsidian 筆記本來就是純文字 `.md` 檔，Claude Code 本來就能讀寫檔案，為什麼還要多裝一套官方工具？」關鍵差異在於「 **純文字檔操作** 」與「 **理解知識庫圖譜與原生結構** 」之間的鴻溝。

當你只讓 AI 代理把 Vault（筆記庫）當成普通資料夾來讀寫，代理不知道哪幾篇筆記互相引用、不知道檔案重命名時全庫的雙向連結必須同步更新、更不懂 Obsidian Bases 的屬性過濾與檢視語法。Obsidian 官方拆出兩套互補工具，正好精準解決這些痛點：

- **`obsidian-cli`（操作執行層）** ：直接內建於 Obsidian 桌面版的官方指令列介面。AI 代理不需自己拼湊脆弱的正規表達式去掃描硬碟，而是透過標準化的 CLI 指令向本地 Obsidian 引擎查詢筆記清單、全文搜尋、讀取反向連結（Backlinks）、建立符合模板的新筆記、安全更名並自動維護全庫雙向連結，以及讀寫 Obsidian Bases 資料庫欄位。
- **`obsidian-skills`（知識與規範層）** ：遵循開放代理技能標準（Agent Skills）的官方開源技能庫。裡面寫清楚了 Obsidian 特有的 Markdown 擴充語法（Wikilinks、Embeds、Callouts、Properties Frontmatter、Canvas、Bases 結構）與安全操作規範。當 Claude Code 或 Cursor 載入這套技能後，AI 會自動知道「什麼時候該呼叫哪個 `obsidian-cli` 指令」、「新增屬性時該遵守什麼格式」，大幅降低幻覺與格式破壞率。

兩者合體後，你的筆記資料從頭到尾都安穩躺在自己的電腦硬碟裡，只有當你主動下達任務、由代理挑選出的極少量片段才會送往你指定的模型進行推理，真正守住 Obsidian 一貫堅持的本地優先原則。

## 官方方案 vs 第三方外掛與雲端方案：差異一次看懂

在決定是否切換工作流之前，先用一張表比較目前市面上四種把 AI 接進 Obsidian 的常見做法：

| 比較項目 | 官方 `obsidian-skills` + `obsidian-cli` | 社區第三方 MCP 伺服器 | Obsidian 內建 AI 外掛（如 Copilot 等） | 把筆記同步到雲端知識庫（Notion / 雲端 RAG） |
| --- | --- | --- | --- | --- |
| **資料隱私與流向** | **100% 本地優先** ，僅按需傳送查詢片段 | 本地執行，但需審核開源維護者程式碼 | 本地外掛直連模型 API，依外掛實作而異 | 整庫上傳第三方伺服器，隱私控制權低 |
| **雙向連結與更名維護** | **原生支援** ，自動同步全庫 Wikilinks | 多數僅支援純檔案讀寫，更名易斷鏈 | 以對話問答為主，批次重構能力有限 | 脫離 Obsidian 原生 Markdown 生態 |
| **Obsidian Bases 支援** | **官方原生整合** ，可讀寫結構化欄位 | 支援度參差不齊，常落後新版格式 | 尚未全面原生支援結構化檢視操作 | 不支援 |
| **適用 AI 代理環境** | Claude Code、Cursor、Codex、支援 Skills/CLI 的代理 | 限支援 MCP 協定的客戶端 | 僅限在 Obsidian 視窗內部使用 | 限該雲端平台內建 AI |
| **維護穩定度** | **官方直接維護** ，緊跟桌面版更新 | 依社群熱度而定，改版易失效 | 外掛眾多，API 與設定較分散 | 仰賴平台商政策與收費變動 |

如果你平常工作已經高度依賴 Claude Code 或 Cursor 寫程式、寫企劃，官方這套組合最大的優勢就是「 **跨工作區無縫串聯** 」：你在程式專案裡修完一個棘手 Bug，只要在同一個終端機視窗補一句話，代理就能透過 `obsidian-cli` 直接把除錯心得、程式碼片段與關聯標籤寫進你的個人技術知識庫，連切換視窗都省了。

## 完整安裝與設定步驟：10 分鐘把 Obsidian 接上 Claude Code 與 Cursor

開始動手前，請確認你的 Obsidian 桌面版已經更新到支援內建 CLI 的最新版本（可至 [Obsidian 官方網站](https://obsidian.md/?ref=aiposthub.com) 下載確認），並先替自己的 Vault 做好備份。

### 步驟一：啟用桌面版 obsidian-cli 並註冊系統 PATH

1. 打開 Obsidian 桌面版，進入左下角 **設定（Settings）** 。
2. 在系統或進階選項中找到 **Command Line Interface（CLI）** ，將開關切換為啟用，並點擊「安裝指令列工具（Install CLI）」讓系統自動建立符號連結（macOS 通常連結至 `/usr/local/bin/obsidian` 或使用者目錄下的 bin 路徑；Windows 則會加入使用者環境變數 PATH）。
3. 打開終端機（Terminal 或 PowerShell），輸入以下指令驗證是否成功：
```bash
obsidian --version
obsidian help

# 列出目前電腦上已註冊的 Obsidian Vault
obsidian vaults list
```

只要終端機能正確印出你的筆記庫名稱與本機路徑，代表 `obsidian-cli` 已經就緒。

### 步驟二：安裝官方開源 obsidian-skills 到代理環境

接下來要把官方技能包放進 Claude Code 或 Cursor 的技能載入目錄，讓 AI 代理一啟動就具備操作 Obsidian 的專業知識：

```bash
# 以 Git 取得官方 obsidian-skills 技能庫（範例路徑請依官方倉庫說明調整）
git clone https://github.com/obsidianmd/obsidian-skills.git ~/.agent-skills/obsidian-skills

# 針對 Claude Code：將技能連結或複製到全域 skills 目錄
mkdir -p ~/.claude/skills
ln -s ~/.agent-skills/obsidian-skills ~/.claude/skills/obsidian

# 針對 Cursor：在專案或使用者規則目錄參照對應的 SKILL.md 檔案
```

設定完成後，重新啟動你的 Claude Code 或 Cursor 工作階段。你可以先下一個無害的唯讀測試指令：「請使用 obsidian 技能列出我目前 Vault 裡最近修改的 5 篇筆記，以及它們的標籤。」只要代理自動呼叫 `obsidian` CLI 指令並正確回傳清單，整套連線就打通了。

### 步驟三：必做的安全防線——Git 版本控制與權限隔離

讓 AI 代理具備「寫入與修改」筆記庫的能力之前， **千萬不要裸奔上線** 。強烈建議落實以下三道保險：

1. **替整個 Vault 初始化 Git 版本控制** ：在筆記庫資料夾跑一次 `git init` 並建立每日自動提交（或搭配 Obsidian Git 外掛）。萬一代理誤刪段落或批次改壞 Frontmatter，一行 `git checkout` 或 `git revert` 就能在三秒內時光倒流。
2. **在專案規範檔明確劃出禁區** ：在你的 `CLAUDE.md` 或 Cursor Rules 裡明文規定：「未經我明確確認，禁止刪除任何檔案、禁止修改 `00-Private/`（個人財務與隱私資料夾）底下的任何筆記，批次修改超過 5 篇檔案前必須先列出清單等我核准。」
3. **採「唯讀先行、寫入審批」模式** ：剛上手的第一週，只開放代理執行搜尋、摘要與建立草稿到 `99-Inbox/` 收件匣資料夾，確認它的格式與語氣完全符合你的習慣後，再逐步放寬編輯既有筆記的權限。

## 4 套台灣工作者立刻能用的本地 AI 筆記實戰工作流

打通連線之後，重點在於設計能天天省時間的固定流程。以下四個場景最容易看出成效：

### 1\. 會議與訪談逐字稿自動結構化入庫

把剛錄完的會議逐字稿貼給代理，下達指令：「請整理這份會議紀要，套用我 Vault 裡的會議模板建立新筆記，抽出 3 個決議事項與負責人，並用 `obsidian-cli` 找出過去半年提過同一個專案的舊筆記，在文末加上雙向連結。」過去要花 20 分鐘整理與回翻舊紀錄的工作，現在 30 秒搞定，且雙向連結完全不會拼錯檔名。

### 2\. Obsidian Bases 結構化資料庫批次維護

Obsidian 推出的 **Bases** 功能讓純文字 Markdown 筆記也能像資料庫一樣用表格與篩選檢視管理（例如讀書清單、投資追蹤、專案進度、客戶名單）。過去最煩人的就是補齊上百篇舊筆記的 YAML Frontmatter 屬性（如 `status`、`category`、`rating`、`due_date`）。現在只要請代理掃描特定資料夾，依據內文自動補齊缺失的屬性欄位，整個 Bases 儀表板立刻變得整齊乾淨。

### 3\. 寫程式與研究專案的「跨區除錯知識沉澱」

在 Cursor 或 Claude Code 裡修完一個複雜的部署問題或套件衝突後，不必中斷心流去開筆記軟體。直接在對話框補一句：「把剛剛這個 Docker 權限錯誤的原因與解法，寫成一篇短筆記存進我 Obsidian 的 `Tech-Notes/`，並關聯到既有的 `[[Docker 避坑清單]]`。」長期累積下來，你的個人技術庫會變成越用越聰明的專屬除錯字典。

### 4\. 每週回顧與「孤兒筆記」大掃除

筆記記久了，最容易累積一堆從沒連回主幹的孤兒筆記（Orphan Notes）。每週五下午，請代理透過 `obsidian-cli` 撈出本週新增但沒有任何雙向連結或標籤的筆記，幫你歸納成一份週報草稿，並建議每一篇該掛到哪一個主題索引頁（MOC, Map of Content）底下，你只需要動手核准即可。

## 團隊與進階玩家如何設計 Vault 目錄結構，讓 AI 代理檢索最準確？

許多人接上 `obsidian-skills` 後，發現代理有時候很快找到答案、有時候卻得繞好幾圈，關鍵往往不在模型本身，而是你的 Vault 目錄與命名規則夠不夠「代理友善（Agent-Friendly）」。只要花半小時整理出清晰的資料夾邊界，AI 代理的準確度與反應速度會立刻明顯提升：

- **劃分清楚的「可寫區」與「唯讀歸檔區」** ：把日常收件匣（如 `01-Inbox/`）與進行中專案（如 `02-Projects/`）開放給代理讀寫，把已完成歸檔的歷史紀錄（`04-Archive/`）設為唯讀參考，把私人財務、醫療與帳號資訊隔離在獨立資料夾並於規範檔中全面封鎖。
- **統一 YAML Frontmatter 欄位字典** ：先決定好全庫共用的 5 到 6 個核心屬性（例如 `type`、`status`、`project`、`tags`、`updated`），把這份欄位定義直接寫進 `obsidian-skills` 參考的專案規則中。代理日後建立任何新筆記都會嚴格照表填寫，你的 Obsidian Bases 檢視表再也不會出現 `Status`、`status`、`狀態` 三種欄位名稱混在一起的慘劇。
- **善用主題索引頁（MOC）作為代理導覽地圖** ：當筆記突破兩千篇時，讓代理直接盲搜全文既慢又耗 Token。替每個重要領域維護一篇精簡的主題索引頁，代理先讀索引頁就能秒懂你的知識樹狀結構，再精準點開需要的兩三篇長文細讀。

## 實務避坑指南：大型筆記庫與權限控管的 4 個關鍵細節

在實際導入超過千篇筆記的環境時，有幾個細節處理好，體驗會順暢非常多：

| 常見狀況 | 發生原因 | 實務解決對策 |
| --- | --- | --- |
| **Token 消耗過快、回應變慢** | 代理直接把數十篇長文全文讀進上下文視窗 | 要求代理優先用 `obsidian-cli` 做標題、標籤與摘要檢索，只讀取高度相關的 3–5 篇正文 |
| **批次修改把排版改亂** | 代理未遵循既有 Frontmatter 或中文全形標點習慣 | 在 Vault 根目錄放一份 `STYLE-GUIDE.md`，並在技能提示中要求寫入前先對照風格規範 |
| **同時開多個 Vault 寫錯庫** | 未在指令中鎖定目標 Vault 名稱 | 每次任務明確指定 `--vault "Work-Notes"` 參數，將工作庫與私人日記庫徹底分開 |
| **雲端同步衝突（Sync Conflict）** | 代理在背景快速改檔，與手機端同步時間重疊 | 大量批次整理前先暫停其他裝置編輯，完成後透過 Git diff 確認無誤再同步 |

特別提醒一點：雖然 `obsidian-skills` 與 `obsidian-cli` 做到 100% 本地讀取與管理，但只要你底層串接的是雲端大模型 API（例如 Claude、GPT 或 Gemini），被代理挑出來閱讀的那幾篇筆記片段，在推理當下仍會經由加密連線傳送給模型供應商。如果你的筆記包含高度機密的企業財務、醫療紀錄或未公開專利，建議搭配 Ollama 等純本地模型搭配代理執行，才能做到從儲存到推論的端到端完全離線。

把知識庫留在自己手裡，同時享受最前沿 AI 代理的整理與串聯威力，這正是 `obsidian-skills` 與 `obsidian-cli` 帶給重度筆記控的最大解放。與其繼續在雲端工具的訂閱費與資料鎖定之間妥協，不如今天花 10 分鐘把官方 CLI 裝起來，替自己的第二大腦配上一位真正懂 Markdown 圖譜的本地專屬助理。

## 延伸閱讀

- [Relay.app 是什麼？專為上班族打造的免寫程式 AI 代理自動化教學：內建「人工審核卡點」安心自動回信、整理會議與同步 Notion／Slack](https://www.aiposthub.com/relay-app-no-code-ai-agent-human-in-the-loop-workflow-guide-20261129/)
- [Baserow 是什麼？開源免費 Airtable 替代品＋AI 欄位免寫程式教學：打破筆數上限，團隊一鍵建立無程式碼 CRM、專案追蹤與內容資料庫](https://www.aiposthub.com/baserow-open-source-airtable-alternative-ai-field-no-code-guide-20261129/)
- [vLLM vs SGLang vs Ollama 怎麼選？2026 三大開源大模型推論引擎終極比較：單機開發、高併發吞吐與前綴快取實戰選型指南](https://www.aiposthub.com/vllm-vs-sglang-vs-ollama-local-llm-inference-comparison-20261128/)

## 常見問題（FAQ）

### Q1：使用 obsidian-skills 與 obsidian-cli 需要付費訂閱 Obsidian Sync 或 Catalyst 嗎？

不需要。Obsidian 桌面版核心功能、`obsidian-cli` 指令列介面與開源的 `obsidian-skills` 皆可免費使用。你唯一需要考量的成本，只有背後連接的 AI 代理本身（例如 Claude Code、Cursor 訂閱方案或自帶 API 費用，若改接本地 Ollama 模型則可完全免費）。

### Q2：安裝完之後，我的私人筆記會被自動上傳到雲端訓練模型嗎？

`obsidian-cli` 本身 100% 在你的本機電腦運作，不會把整個筆記庫上傳到任何伺服器。不過當你請雲端 AI 代理讀取某篇筆記進行摘要時，該篇筆記的文字會送往對應的模型 API 處理；建議將敏感資料夾列為代理禁區，並確認使用的付費方案已關閉資料訓練選項。

### Q3：如果我不寫程式，只是一般上班族，學得會這套工具嗎？

只要願意花 10 分鐘照著步驟在終端機貼上幾行安裝指令，後續日常使用完全不需要寫程式碼。你只要用自然語言告訴 Claude Code 或 Cursor「幫我找出上個月的專案筆記並整理重點」，代理就會在背景自動替你執行對應的 `obsidian-cli` 指令。

### Q4：已經裝了社群開發的 Obsidian MCP 伺服器，還需要換成官方方案嗎？

如果你的現有 MCP 工作流跑得很穩定，不急著立刻全換；但若你開始重度使用 Obsidian Bases 資料庫，或希望重命名筆記時能原生自動修復全庫雙向連結，官方維護的 `obsidian-cli` 搭配 `obsidian-skills` 在相容性與長期穩定度上會明顯優於第三方社群專案。

### Q5：如何防止 AI 代理在整理筆記時不小心刪掉重要內容？

最可靠的雙重防護是「Git 版本控制＋資料夾隔離」。先在你的 Vault 建立 Git 倉庫定期提交備份，接著在代理設定檔中明文禁止執行刪除動作，並規定所有 AI 生成內容先寫入專屬收件匣資料夾，確認內容正確後再由人工移入正式分類。