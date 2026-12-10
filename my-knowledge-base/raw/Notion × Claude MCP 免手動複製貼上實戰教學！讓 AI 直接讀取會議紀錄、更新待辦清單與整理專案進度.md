---
title: "Notion × Claude MCP 免手動複製貼上實戰教學！讓 AI 直接讀取會議紀錄、更新待辦清單與整理專案進度"
source: "https://www.aiposthub.com/notion-ai-claude-mcp-local-workflow-tutorial-20261209/"
author:
  - "[[Philo]]"
published: 2026-12-09
created: 2026-12-10
description: "還在把會議逐字稿手動複製給 AI、再一筆筆貼回 Notion 嗎？本文實戰教學如何在 Claude Desktop 與 Cursor 設定 Notion MCP 伺服器與 Integration Token，安全讀取資料庫、拆解待辦事項並透過確認機制防呆。"
tags:
  - "clippings"
status: "inbox"
---
每次開完一小時的跨部門週會，專案經理與工程師最煩躁的往往是會後那二十分鐘的「人工搬運」：先把逐字稿複製貼給 AI 總結，再把產出的待辦事項一條條手動建進 Notion 任務看板，最後還得自己對照負責人與截止日。

這種在瀏覽器與桌面視窗之間來回複製貼上的工作流，不僅浪費大量零碎時間，還極容易在轉貼過程中漏掉關鍵細節或填錯欄位屬性。其實，這套重複勞動早就不需要寫複雜爬蟲或購買昂貴的第三方平台串接方案。

透過 Anthropic 推動的開放標準 **Model Context Protocol（MCP）** ，你可以把 Notion 變成 Claude Desktop 或 Cursor 的「直接連線資料庫」。

只要設定好 Notion Integration Token 並授權指定頁面，AI 就能自己搜尋工作區、讀取最新會議紀錄，甚至直接把拆解好的 Action Items 寫回任務看板。

更關鍵的是，面對「AI 擅自改壞或誤刪重要筆記」的風險，MCP 架構支援權限隔離與 Elicitation 二次確認機制，讓你享受自動化效率的同時，把最後的寫入決定權牢牢握在手中。

![Notion × Claude MCP 免手動複製貼上實戰教學！讓 AI 直接讀取會議紀錄、更新待辦清單與整理專案進度](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/20261209-b2-cover-27.jpg)

Notion × Claude MCP 免手動複製貼上實戰教 官方視覺與技術參考（來源：https://www.notion.com/）。

## Notion Integration Token 申請與頁面最小權限授權步驟

**先說重點：串接 Notion MCP 的第一條安全鐵則，就是「絕對不要開放整個工作區的最高權限」；你只需要在 Notion 開發者後台建立一組內部整合憑證（Integration Token），並手動將它指派給特定幾個允許 AI 讀寫的資料庫頁面即可。**

很多人聽到要串接 API Token 就覺得是工程師才懂的領域，但 Notion 的後台設計相當直覺，整個過程不需要寫半行程式碼，只需要約三分鐘就能完成。關鍵在於理解 Notion 的權限模型：剛建立好的 Integration Token 預設是「什麼頁面都看不到」的盲盒狀態，必須由頁面擁有者在該頁面的右上角選單中明確點擊連線授權（Connections），MCP 伺服器才能讀取裡面的內容。

完成 Token 申請與安全隔離的具體設定步驟如下：

1. **建立內部整合（Internal Integration）** ：使用瀏覽器登入你的 Notion 帳號，前往官方開發者頁面（`https://www.notion.so/my-integrations`），點擊「New integration」。名稱可自訂為 `Claude-MCP-Assistant`，關聯工作區選擇你要操作的 Workspace，類型維持預設的 `Internal`。
2. **設定權限範圍並複製 Token** ：在權限設定（Capabilities）頁面中，勾選 `Read content`、`Update content` 與 `Insert content`（建議若無讀取成員清單需求，可維持精簡權限）。儲存後點擊「Show」並複製這串以 `ntn_`（或舊版 `secret_`）開頭的 Token 字串，妥善保存在本地密碼管理器中，切勿公開張貼或上傳至 GitHub。
3. **為指定頁面或資料庫開啟 Connections 授權** ：回到你的 Notion 應用程式，打開「會議紀錄資料庫」與「專案任務看板」這兩個目標頁面。點擊頁面右上角的 `...` 圖示，往下滑找到 **Connections（連結）** ，搜尋剛剛建立的 `Claude-MCP-Assistant` 並點擊確認授權。只要沒有被加入 Connections 的私人筆記或財務帳本，AI 連搜尋都搜尋不到。

| 權限設定項目 | 建議勾選狀態 | 實務用途與風險控管說明 |
| --- | --- | --- |
| Read content（讀取內容） | 必選 | 允許 Claude 搜尋資料庫屬性、讀取會議逐字稿全文 |
| Insert content（新增內容） | 必選 | 允許在任務看板自動建立新的 Action Items 卡片與段落 |
| Update content（更新內容） | 建議開啟 | 允許更新現有任務的狀態（如從 Todo 改為 In Progress）或補上摘要 |
| Read user information（使用者資訊） | 選用 | 若需自動指派任務負責人（Assignee）給團隊成員才須開啟 |

**適合誰與不適合誰：** 這套最小權限授權法非常適合已經在 Notion 管理團隊知識庫、會議紀要與個人任務清單的專案經理、新創團隊與自由工作者，能在零程式基礎下確保機密資料完全隔離。如果你公司使用的是嚴格禁止任何外部 API Token 存取的企業級管控帳號，那麼你需要先向公司 IT 管理員申請核准 Integration 權限，否則後台的建立按鈕將會處於鎖定狀態。

延伸閱讀： [Google Sheets＋NotebookLM＋Obsidian＋Notion AI 四強串接實戰！零幻覺研究彙整與團隊協作工作流](https://www.aiposthub.com/notebooklm-obsidian-notion-ai-knowledge-workflow-20261209/)

## 在 Claude Desktop 與 Cursor 設定 Notion MCP 伺服器

**先說重點：取得 Token 後，只要電腦裡有安裝 Node.js（提供 `npx` 指令），就能透過編輯一塊短短十幾行的 JSON 設定檔，在 Claude Desktop 或 Cursor 中立刻掛載官方或社群 Notion MCP 伺服器。**

MCP 伺服器的運作原理很簡單：它就像一個常駐在你電腦本地端的小型翻譯官，當你在 Claude Desktop 裡打字下指令時，Claude 會透過標準化協定呼叫這個本地小程式，由它帶著你的 `ntn_` Token 去向 Notion 官方 API 要資料或寫入更新。因為伺服器是直接透過 `npx` 在你自己的電腦上啟動，所有認證憑證都只留在你的本機設定檔裡，不會經過其他來路不明的中繼伺服器。

在 macOS 或 Windows 完成 Claude Desktop 與 Cursor 掛載的步驟如下：

1. **確認本機已安裝 Node.js 環境** ：打開終端機（Terminal 或 PowerShell），輸入 `node -v` 與 `npx -v`。只要能正常印出版本號（建議 Node.js v18 以上），就具備執行 MCP 伺服器的基礎條件；若尚未安裝，前往 Node.js 官網下載 LTS 長期支援版安裝即可。
2. **開啟 Claude Desktop 設定檔** ：在 Claude Desktop 中點擊上方選單 `Settings -> Developer -> Edit Config`，系統會自動幫你打開 `claude_desktop_config.json`（macOS 路徑通常位於 `~/Library/Application Support/Claude/claude_desktop_config.json`，Windows 位於 `%APPDATA%\Claude\claude_desktop_config.json`）。
3. **貼入 Notion MCP 設定區塊** ：在 `mcpServers` 物件中加入以下設定，並將 `ntn_你的真實Token` 替換為第一步複製的憑證：
```json
{
  "mcpServers": {
    "notion": {
      "command": "npx",
      "args": ["-y", "@notionhq/notion-mcp-server"],
      "env": {
        "NOTION_TOKEN": "ntn_你的真實Token"
      }
    }
  }
}
```
4. **完全重啟應用程式並驗證工具圖示** ：如果是 Cursor 使用者，則是在 `Cursor Settings -> MCP -> Add new global MCP server` 貼入相同邏輯的指令與環境變數。設定儲存後，必須「完全結束」Claude Desktop（確保沒有縮在系統列或 Dock 背景執行）再重新啟動。回到對話框時，若看到下方出現鐵鎚或外掛連線圖示，且清單內包含 Notion 的搜尋與建立頁面工具，即代表串接成功。

**適合誰與不適合誰：** 本機 `npx` 掛載方案適合每天都在用 Claude Desktop 整理資料或用 Cursor 寫程式的個人與小型開發團隊，設定一次就能永久在背景自動啟用。不適合完全無法在公司配發電腦安裝 Node.js、或內網防火牆封鎖 npm 套件下載與 Notion API 連線的封閉環境。

延伸閱讀： [破 6 萬星《modelcontextprotocol/servers》官方基準庫全解析！Filesystem、Git、Postgres 與 Memory 怎麼安全串接？](https://www.aiposthub.com/modelcontextprotocol-official-servers-60k-stars-guide-20261209/)

## 實戰自動化工作流：從會議逐字稿拆解 Action Items 到任務看板

**先說重點：串接完成後，千萬不要只對 AI 說「幫我整理今天的會議」；標準化的提示詞必須明確指定「目標來源頁面名稱」、「目標寫入資料庫名稱」與「欄位對應規則」，才能讓 AI 一次精準完成讀取、拆解與建卡三連擊。**

許多人剛接好 Notion MCP 時，常常因為下達過於模糊的指令，導致 AI 在工作區裡撈出一堆同名舊頁面，或是建立出來的待辦卡片漏填了截止日期與優先級標籤。要發揮 MCP 最大威力，關鍵在於把 Notion 資料庫的結構邏輯先教給 Claude，讓它像一位熟悉團隊規範的資深秘書一樣照表操課。

實際運行一次完整會後自動化整理的步驟如下：

1. **建立高精準度的跨頁整理提示詞** ：在 Claude Desktop 開啟新對話，直接輸入明確包含資料庫名稱與屬性欄位的指令，例如：「請使用 Notion 工具搜尋標題包含『2026-12-09 產品週會』的頁面並讀取全文。接著針對文中提到的所有具體待辦事項，逐條拆解為獨立任務，並寫入我的『專案任務看板』資料庫中。每張卡片請務必填寫 `任務名稱`、`負責人`、`截止日（YYYY-MM-DD）` 與 `狀態（預設設為 待處理）`。」
2. **觀察 AI 的多步驟工具調用順序** ：按下送出後，你會看到 Claude 先呼叫 `search` 工具定位會議紀錄與任務看板的 Database ID，接著呼叫 `retrieve_page` 或區塊讀取工具取得逐字稿內容，最後在腦中完成結構化拆解。
3. **檢查生成結構並允許寫入** ：在寫入任務看板前，介面會跳出每次寫入工具的參數預覽，你可以直接看到它準備建立哪幾張卡片、日期有沒有對齊今天星期幾，確認無誤後放行執行，整場會議的 5 到 10 項待辦任務便會在十幾秒內自動出現在你的 Notion 看板上。

| 自動化工作流場景 | AI 調用的 Notion MCP 動作 | 傳統手動複製貼上耗時 | 導入 MCP 後實務耗時與效益 |
| --- | --- | --- | --- |
| 會後逐字稿拆解建卡 | 搜尋頁面 → 讀取區塊 → 批次建立資料庫項目 | 約 15–25 分鐘 | 約 1–2 分鐘（僅需核對確認彈窗） |
| 跨專案週報進度彙整 | 查詢多個任務看板（篩選本週完成項目）→ 產生週報頁 | 約 30–45 分鐘 | 約 2–3 分鐘，且無漏列數據風險 |
| 技術規格書同步（Cursor） | 寫完程式碼 → 讀取對應 Notion 規格頁 → 更新 API 參數表 | 常忘記同步導致文件過期 | 寫完程式當下順手一句話同步更新 |

**適合誰與不適合誰：** 這套跨資料庫自動化指令流程，最適合每周有大量會議紀錄、需要把零散討論轉化成追蹤卡片的產品團隊、顧問業與遠端協作團隊。如果你平常在 Notion 裡完全沒有建立「資料庫（Database）」結構，全部只把待辦事項散落在純文字頁面的核取方塊裡，那麼 AI 寫入與追蹤進度的精準度會大打折扣，建議先花十分鐘把任務統一收攏進標準資料庫再串接。

## 安全護欄與防呆機制：善用 MCP Elicitation 避免誤刪或寫壞資料庫

**先說重點：讓 AI 直接擁有「寫入」與「修改」資料庫的權限雖然方便，但絕對不能開啟「全自動免確認放行」；務必搭配用戶端授權彈窗與 MCP Elicitation 確認機制，讓所有涉及修改、覆蓋或歸檔的操作都必須經過人類點擊同意。**

當團隊成員習慣讓 AI 自動整理 Notion 後，最容易發生的意外就是「手滑」或「語意誤判」：例如你本來只想叫 Claude「把已經完成的舊任務清出視圖」，AI 卻誤以為你要把整個專案頁面歸檔刪除；或是更新屬性時覆蓋掉了原本寫在頁面內文的詳細備註。在模型 Context Protocol 的規範設計中，透過使用者互動確認（包含用戶端工具授權確認以及支援架構中的 MCP Elicitation 參數詢問與二次確認機制），正是為了在關鍵節點踩下煞車。

建立零失誤防呆工作流的 3 個安全守則：

1. **對寫入操作維持「每次詢問（Ask before running）」** ：在 Claude Desktop 或 Cursor 首次執行 Notion 新增（Create）或更新（Update）工具時，系統會詢問你是要「Allow once（本次允許）」還是「Allow always（永遠允許）」。強烈建議僅對「搜尋（Search）」與「讀取（Read）」這類唯讀工具選擇永遠允許；凡是涉及新增、修改屬性或編輯區塊的工具，一律維持 **Allow once** 或人工確認。
2. **透過 System Prompt 加上防呆前置指令** ：在專案指令或對話開頭加上一條明確規則：「在對 Notion 執行任何更新現有頁面、修改狀態或歸檔操作前，必須先在對話框列出預計更動的頁面標題與前後對照表，等我回覆『確認執行』後才可呼叫寫入工具。」這能完美發揮確認把關的效果。
3. **利用 Notion 頁面歷史紀錄（Page History）作為最後防線** ：即便不小心放行了錯誤的文字覆蓋，Notion 付費版與免費版皆保留一定天數的頁面版本歷史（右上角時鐘圖示），遇到異常寫入時可於第一時間一鍵還原至上一個版本。

**適合誰與不適合誰：** 嚴格的二次確認機制適合所有把 Notion 當成核心知識庫與專案中樞的正式團隊，多花一秒鐘按確認鍵，就能換來百分之百的資料安全性。唯有在執行「專門新建的獨立測試沙盒資料庫」大量批次匯入測試時，才適合暫時放寬單次對話的寫入確認，測試完畢後務必立刻恢復嚴格確認模式。

## 常見問題（FAQ）

### Q1：使用 Notion MCP 串接 Claude Desktop，需要額外付費購買 Notion AI 嗎？

不需要。Notion MCP 是透過 Notion 官方開發者 API 與你的 Integration Token 進行資料讀寫，這項 API 存取權限在 Notion 免費版（Free Plan）與所有付費方案中皆有提供，完全不需要另外加購 Notion AI 訂閱方案。

### Q2：設定完 claude\_desktop\_config.json 並重啟後，為什麼還是看不到 Notion 工具？

最常見的原因有三個：第一是 JSON 格式寫錯（例如多了一個逗號或少了一個括號），建議先用線上 JSON 驗證工具檢查語法；第二是電腦還沒安裝 Node.js，導致背景執行 `npx` 指令失敗；第三則是沒有「完全退出」Claude Desktop，在 macOS 上必須按下 `Command + Q` 徹底關閉程式再重開，設定檔才會重新載入。

### Q3：為什麼 Claude 回報「找不到該頁面」或顯示權限不足？

這通常是漏掉了 Notion 頁面端的授權步驟。即使你已經在開發者後台產生了 Token，只要沒有親自打開目標頁面點擊右上角 `... -> Connections` 並連結你建立的 Integration，Notion API 就會基於隱私保護把該頁面完全隱藏起來。請確認父層頁面或目標資料庫都有正確綁定該連線。

### Q4：除了 Claude Desktop 之外，還有哪些工具支援這套 Notion MCP 設定？

只要是支援標準 Model Context Protocol（MCP）的用戶端都能通用同一組概念與 Token，例如寫程式常用的 AI 編輯器 **Cursor** 、 **Windsurf** 、VS Code 的 **Cline** 擴充套件，以及部分支援 MCP 掛載的開源本地聊天介面，都可以直接填入相同的 `npx` 啟動指令來串接 Notion。

### Q5：讓 AI 直接讀取 Notion 資料庫，會不會有資料庫太大導致 Token 爆量或超出上下文的問題？

會的，如果單一頁面包含上萬字逐字稿或上百筆資料庫項目，一次全部撈進對話確實會快速消耗額度並可能觸及上下文長度上限。建議在提示詞中明確加上篩選條件（例如「只搜尋最近 7 天內建立的會議紀錄」或「只讀取狀態為進行中的前 10 筆任務」），就能大幅減少無效資料載入。

## 資料來源

- Notion 官方開發者文件與 Integrations 設定指南：https://developers.notion.com/
- Model Context Protocol（MCP）官方文件與參考伺服器儲存庫：https://github.com/modelcontextprotocol/servers
- Notion 官方開源 MCP 伺服器（`@notionhq/notion-mcp-server`）：https://github.com/makenotion/notion-mcp-server