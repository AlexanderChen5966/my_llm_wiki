---
title: Gemini Notebook 官方 MCP 接 Claude：Claude 分析完寫進筆記本，再讓 Gemini 挑毛病、做互動網站
date: 2026-12-15
tags: [ai/mcp, ai/claude, ai/workflow, type/how-to]
source: https://www.bnext.com.tw/article/93195/gemini-notebook-mcp-claude-setup（數位時代／一天一AI，韋惟珊，2026-11-25，作者實測）
source_2: https://www.aiposthub.com/gemini-notebook-interactive-sites-creation/（aiposthub／Philo，2026-11-19，互動網站功能）
type: article
status: processed
asset_value: 66
---

> **來源性質（兩篇合併，48＋18）**：主體是數位時代韋惟珊的**實測**設定教學（Claude 與 Gemini 皆用免費方案）；互動網站一節來自 aiposthub 對 Google 官方部落格、Workspace Updates 與說明中心的**二手整理**。兩者同為 Gemini Notebook（原 NotebookLM）功能，本篇也用到互動網站，故合併。
> ⏰ **時效**：MCP 與 Gemini Notebook API 為**公開預覽、API 暫時免費**（2026-11-25 快照）；互動網站 2026-11-16 起漸進推出。設定畫面名稱可能變動，以 Google／Anthropic 文件為準。
> 已排除：「一天一AI PRO」會員推銷、訂閱導流、文末與主題無關的加速器業配文、站內延伸閱讀。

## T（核心論點）

**Gemini Notebook 官方 MCP 讓 Claude 能直接建立／管理 Gemini Notebook 筆記本與來源，於是可以做一條跨模型的流程：先在 Claude 把分析討論到定稿 → 寫進筆記本 → 在 Gemini Notebook 轉成互動網站、語音摘要或簡報 → 在 Gemini 選取同一本筆記本，請它扮反對者挑毛病。** MCP 只管「筆記本與來源」這一段，產出與互審都在 Google 那側完成；Gemini 的意見是另一個檢查角度，採不採納仍由人判斷。

## B（適用場景）

**適用：**
- 想讓兩個 AI 交叉檢查同一份分析（避免單一模型附和自己的結論）
- Claude 做完評估，要交給主管一個能自己點的網站，或通勤時聽的語音版
- 已在用 NotebookLM／Gemini Notebook 當資料庫，想讓 Claude 直接往裡面補來源

**不適用 / 注意：**
- 🔴 **MCP 只能管筆記本與來源**（文字、網址、YouTube）；**不能透過 MCP 上傳 PDF**——請 Claude 先整理成文字再新增，或到 Gemini Notebook 手動上傳原檔
- 🔴 **Claude 免費方案只能新增一個自訂連接器**；已接其他自訂 MCP 可能要先移除
- 🔴 **OAuth 應用程式在測試模式時，授權約 7 天到期**，突然斷線就重新授權
- 需最新版 Claude 電腦版、**個人 Google 帳號**且至少登入過一次 Gemini Notebook；資料存進個人 Google 帳號
- Client Secret 只顯示一次，當下保存，**不要貼進 AI 對話**
- 「工作室」可用的功能依帳號開放情況而異

## R（操作步驟）

### 一、Google Cloud：建專案與 OAuth 憑證

1. [Google Cloud Console](https://console.cloud.google.com/) 用個人帳號建立新專案
2. 搜尋「Gemini Notebook API」→ 啟用
3. 「OAuth 同意畫面」選「外部」，填應用程式名稱與聯絡信箱，**把自己加入「測試使用者」**；「資料存取」加入 `https://www.googleapis.com/auth/notebook`
4. 「憑證」→ 建立「OAuth 用戶端 ID」，類型選「網頁應用程式」：
   - 已授權的 JavaScript 來源：`https://claude.ai`
   - 已授權的重新導向 URI：`https://claude.ai/api/mcp/auth_callback`
5. 複製 Client ID 與 Client Secret

### 二、Claude：新增自訂連接器並授權

6. Claude 電腦版 → 設定 → 外掛程式 → 瀏覽外掛程式 → 右上「新增自訂連接器」；網址填 `https://notebook.googleapis.com/mcp`，貼上 Client ID／Secret
7. 跳出 Google 登入，選個人帳號；看到「這個應用程式未經 Google 驗證」時，確認是自己建的應用、帳號正確、授權範圍符合預期，再按繼續／允許
8. 驗證：在對話輸入「請使用 Gemini Notebook 連接器，列出我所有的筆記本」，確認回傳清單

### 三、實際流程（作者以「評估該選哪個雲端服務」示範）

- **Claude 寫入**：「整理剛剛的分析評估，以最後確認的版本為準。用 Gemini Notebook 建立新筆記本『＿＿』，把結論、比較表和還沒確定的地方整理成一份來源加進去；評估時參考的網址也各自加成來源。完成後列出來源清單給我核對。」
- **Gemini Notebook 產出**：「把這份評估做成互動式網站，可以切換比較三個平台的特色、適用情境和價格。**沒有資料的地方標示待確認，不要自行補數字。**」右側「工作室」另可做語音摘要、影片摘要、簡報
- **Gemini 挑毛病**：在 Gemini 選單選取這本筆記本，問：「請根據這本筆記本，扮演會否決這份提案的財務主管：① 找出 3 個最可能被質疑的地方；② 舉一個可能讓方案失敗的反例；③ 列出哪些結論還缺證據、可以去哪裡補。回答時標明哪些資訊來自筆記本、哪些來自網路搜尋。」

### 四、互動網站（Interactive sites）功能細節（source_2，二手整理）

- **觸發**：Chat 面板輸入「make me a site」＋描述（例：可點擊的元素週期表、依地區篩選的季度業績儀表板、含核取方塊／負責人／截止日的專案追蹤器）。產出依筆記本來源生成；生成時不鎖畫面，完成後收在右側 Studio，可「在新分頁中開啟」全螢幕
- **條件**：網頁版、年滿 18 歲、需**筆記本編輯權限**才能生成或刪除；有生成次數上限；**刪除無法復原**，先下載備份
- **狀態保存**：勾選、備註、篩選條件會自動保存，下次打開恢復原狀
- 🔴 **共享網站上每個人的輸入彼此隔離**，連建立者也看不到別人的輸入——適合各自操作同一工具或自我測驗，**不是多人協作白板**
- 🔴 **分享連結要求檢視者擁有整本筆記本的存取權**（分享筆記本或設「知道連結者可檢視」）；不想開放完整來源時，改用「下載」把網站檔傳給對方。公開分享與管理存取需個人消費版帳號、且為擁有者或編輯者
- **推出**：2026-11-16 起向 Rapid／Scheduled Release 網域漸進開放（最長約 15 天），涵蓋 Workspace 商業／教育版、Workspace Individual、18 歲以上個人帳號；管理員沒有獨立開關，沿用「是否允許使用 Gemini Notebook」的政策；行動 App 之後推出

## C（關鍵行動）

- [ ] 下一次用 Claude 做比較型評估時，試一次「寫進 Gemini Notebook → Gemini 扮否決者」，看是否抓到 Claude 沒提的質疑點
- [ ] 互動網站提示詞固定加「沒資料標待確認、不要自行補數字」
- [ ] 若要分享互動網站給同事，先決定能否開放整本筆記本；不能就用下載檔
- [ ] 記得 OAuth 測試模式約 7 天到期；免費 Claude 方案留意只有一個自訂連接器名額

## 原始摘要

數位時代韋惟珊實測 Google 推出的 Gemini Notebook（原 NotebookLM）官方 MCP：在 Google Cloud 啟用 Gemini Notebook API、設定 OAuth（測試使用者＋notebook scope＋claude.ai 來源與 callback），再於 Claude 電腦版新增自訂連接器 `https://notebook.googleapis.com/mcp`。接好後 Claude 可建立／查看筆記本與新增來源（不能傳 PDF），再到 Gemini Notebook 做互動網站、語音與簡報，或在 Gemini 選取筆記本請它扮財務主管挑毛病；雙方免費方案皆可，API 公開預覽期暫時免費。aiposthub 另整理 Gemini Notebook「make me a site」互動網站功能：依來源生成、狀態保存、共享時每人輸入隔離、分享需整本筆記本權限。

## 相關連結

- [[notebooklm-gemini-claude-research-workflow]] — 三 AI 分工研究流水線（NotebookLM → Gemini → Claude）；本篇補上反方向「Claude 分析 → 寫回筆記本 → Gemini 挑毛病」的跨模型互審，且有官方 MCP 可直接串
- [[notebooklm-skill-research-pipeline]] — 用 skill 自動化 NotebookLM 研究流程（非官方路線）
- [[notebooklm-py-cli-tool]] — 非官方 Python CLI／notebooklm-mcp；本篇是 Google 官方 API＋MCP，可對照取捨
- [[gemini-study-notebooks]] — Gemini Notebook 的學習功能（診斷測驗、課程拆解）
- [[google-workspace-notebooklm-gemini-admin-workflow]] — NotebookLM／Gemini 在 Workspace 的行政工作流
- [[ai-sycophancy-risk-and-calibration]] — 單一模型容易附和；請另一個模型扮反對者是校準手段之一
- [[html-as-ai-output-interface]] — 把產出做成可互動網頁給人讀；互動網站是 Google 端的同一思路
- [[claude-connector-auth-and-long-task-tasks-elicitations]] — Claude 連接器的授權路徑；本篇是自訂連接器＋自建 OAuth 的實例
