---
title: "Google Antigravity實測教學！讓試算表自動寄信，工作提醒、合約追蹤一次搞定"
source: "https://www.bnext.com.tw/article/93215/google-antigravity-workflow-automation-tutorial"
author:
  - "[[蘇柔瑋]]"
published: 2026-11-27
created: 2026-11-30
description: "本文透過6個步驟串接Google試算表、Apps Script與Gmail，打造電腦關機也能運作的自動提醒系統，附完整中文提示詞。"
tags:
  - "clippings"
status: "inbox"
---
[![](https://pk-img.learnin.tw/prod/photos/2026-11/img-1795680706-16434.gif)](https://bnext.surveycake.biz/s/we8VP?utm_source=web_bn&utm_medium=logo_banner&utm_campaign=2026_AI%20TAIWAN&utm_content=182246&utm_term=channel_all)

2026.11.27 | [職場/工作術](https://www.bnext.com.tw/categories/digitalskill)

本文透過6個步驟串接Google試算表、Apps Script與Gmail，打造電腦關機也能運作的自動提醒系統，附完整中文提示詞。

[＃人工智慧](https://www.bnext.com.tw/tags/%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7) [＃AI](https://www.bnext.com.tw/tags/AI) [＃AI工具](https://www.bnext.com.tw/tags/AI%E5%B7%A5%E5%85%B7) [＃提示詞（prompt）](https://www.bnext.com.tw/tags/%E6%8F%90%E7%A4%BA%E8%A9%9E%EF%BC%88prompt%EF%BC%89)

---

新人到職滿30天要安排訪談、滿90天要進行試用期考核，手上還有即將到期的合約、需要追蹤的專案進度。每天光是確認哪些事情該處理、哪些人該通知，就可能花掉不少時間。

如果能打造一套系統，每天自動檢查工作清單，時間一到就寄信提醒，甚至連電腦關機都能照常運作呢？

透過Google推出的AI代理工具Google Antigravity，即使沒有程式設計背景，也能用文字描述工作需求，讓AI協助規劃流程、撰寫程式，打造符合自身需求的自動化工具！

掌握最新AI、半導體、數位趨勢！訂閱《數位時代》日報及社群活動訊息

這次《數位時代》以新人到職管理為例，實測如何透過6個步驟，串接Google試算表、Google Apps Script與Gmail，建立一套自動提醒系統。文中也提供完整中文提示詞，只要替換工作需求，就能延伸應用至合約到期提醒、客戶追蹤、專案管理等日常工作。

> #### 本文目錄
> 
> [**Google Antigravity是什麼？不會寫程式也能使用嗎？**](#工具介紹)  
> [**Google Antigravity實測！打造新人到職自動提醒系統**](#實測成果)  
> [**Google Antigravity怎麼用？6步驟建立自動化工作流程**](#操作教學)  
> [**Google Antigravity自動化提示詞：人資、業務、專案管理範例直接套用**](#提示詞)  
> [**Google Antigravity工作自動化有哪些限制？4大注意事項**](#使用限制)  
> [**Google Antigravity常見問題FAQ**](#常見問題)

## Google Antigravity是什麼？不會寫程式也能使用嗎？

Google Antigravity是Google推出的AI代理工具（AI Agent），支援macOS、Windows與Linux。使用者可以透過自然語言描述需求，讓AI協助規劃工作流程、撰寫程式、修改檔案及執行測試。

即使沒有程式設計背景，也能透過文字指令建立工作所需的工具，例如：

- **人資管理：** 新人到職、試用期考核提醒。
- **業務管理：** 客戶追蹤、合約到期通知。
- **專案管理：** 工作截止日期、進度追蹤。
- **行銷管理：** 定期彙整資料、產出報表。
- **行政管理：** 例行事項提醒、文件整理。

使用者仍需確認AI提出的方案、檢查程式執行結果，並完成必要的授權與設定。

## Google Antigravity實測！打造新人到職自動提醒系統

這次實測的目標，是建立一套能自動計算新人到職後各階段的任務日期、每天檢查任務，並在指定日期寄送Email的提醒系統。

只要在Google試算表輸入新人姓名、到職日期及通知對象Email，系統就會依照以下設定執行：

| 到職時間 | 自動提醒事項 |
| --- | --- |
| 第7天 | 第1週適應關懷與環境確認 |
| 第30天 | 滿月訪談與工作進度回顧 |
| 第60天 | 試用期中表現檢核與回饋 |
| 第90天 | 試用期滿考核與轉正作業 |

提醒天數與通知內容都可以依照公司制度調整。

整套自動化工作流程會使用以下4個Google工具：

| 工具 | 功能 |
| --- | --- |
| Google Antigravity | 規劃工作流程、撰寫程式碼 |
| Google試算表 | 儲存新人資料、任務日期及通知紀錄 |
| Google Apps Script | 每天定時檢查資料、判斷是否需要發送提醒 |
| Gmail | 自動發送Email給指定通知對象 |

完成設定後，使用者只需要維護Google試算表中的資料，系統就會每天在指定時段自動檢查並發送提醒。

## Google Antigravity怎麼用？6步驟建立自動化工作流程

### 步驟1：下載Google Antigravity，建立新專案

前往 [Google Antigravity官方下載頁](https://antigravity.google/download) ，下載對應作業系統的安裝檔，完成安裝後使用Google帳號登入。

1. 選擇工作類型「Knowledge Work」。
2. 點選上方的「New Project」→ 點選「Add Folder」，選擇一個空白資料夾。
3. 點選「Create」，建立專案並準備輸入提示詞。

Google Antigravity提供免費使用額度，初次使用者可以先從免費方案開始體驗，再依照使用需求評估是否升級付費方案。

![#0 Google Antigravity實測](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/gibj-1795651957.png?w=2000&output=webp)

圖／ 數位時代

### 步驟2：輸入AI提示詞，規劃自動化工作流程

建立自動化工具時，建議分成兩個階段：先讓AI確認需求與規劃流程，再請AI撰寫程式碼，減少後續反覆修改的時間。

**提示詞一：規劃自動化工作流程**

> 我是一名人資工作者，不會寫程式，希望建立一套新人到職自動提醒系統。
> 
> 【工作需求】
> 
> 1. 使用Google試算表管理新人資料。
> 2. 輸入到職日期後，自動計算到職日加上7、30、60、90天的任務日期，使用台北時區。
> 3. 每天上午自動檢查是否有到期任務。
> 4. 有到期任務時，透過Gmail發送提醒。
> 5. 已發送過的提醒不得重複寄送。
> 6. 電腦關機後，系統仍能正常運作。
> 7. 優先使用Google Apps Script，不另外架設伺服器。
> 
> 請先向我確認需求，提出完整工作流程、所需工具、權限及可能的資安風險。
> 
> 等我確認後，再開始撰寫程式。未經我同意，不得存取無關資料或實際寄送郵件。

Google Antigravity也提供`/grill-me`指令，讓AI透過提問的方式釐清需求，可以在提示詞前加入這項指令，協助AI更完整地理解工作情境。

![#1 Google Antigravity實測](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/7ts9-1795651957.png?w=2000&output=webp)

圖／ 數位時代

確認AI提出的工作流程後，再輸入第二段提示詞。

**提示詞二：撰寫自動化程式碼**

> 請根據我們確認的工作流程，撰寫Google Apps Script程式。
> 
> 請將程式設計成兩種模式：
> 
> 1. 測試模式：只顯示今天應該發送哪些提醒，不實際寄信。
> 2. 正式模式：依照設定發送Email，並記錄通知結果。
> 
> 請提供完整程式碼，以及如何貼入Google Apps Script、設定執行權限及測試的詳細步驟。
> 
> 請加入以下功能：
> 
> - 錯誤處理機制。
> - 避免重複寄信。
> - 通知發送紀錄。
> - 檢查剩餘寄信額度。
> - 暫停及關閉自動提醒的方法。
> 
> 請優先使用MailApp寄信，並將試算表存取權限限制在目前文件。
> 
> 我是沒有程式設計背景的使用者，請用白話說明每一個操作步驟。未經我確認，不得實際寄送郵件。

AI完成程式碼後，通常也會提供相關設定及操作說明。由於每位使用者生成的程式可能不同，選單及函式名稱應以實際取得的版本為準。

![#2 Google Antigravity實測](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/782r-1795651958.png?w=2000&output=webp)

圖／ 數位時代

### 步驟3：建立Google試算表，設定Apps Script

接下來，將AI生成的程式碼貼入Google試算表內建的Apps Script編輯器。

1. 新增一份Google試算表，命名為「新人到職自動提醒系統」，點選上方選單「擴充功能」→「Apps Script」。

![#0 Google Antigravity實測](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/ajuy-1795652885.png?w=2000&output=webp)

圖／ 數位時代

2. 將Apps Script左上角的「未命名的專案」重新命名，並刪除編輯區內預設的`function myFunction()`程式碼，貼上Antigravity生成的完整程式碼。

![#1 Google Antigravity實測](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/a9sv-1795652886.png?w=2000&output=webp)

圖／ 數位時代

3. 修改程式碼最上方 CONFIG 區塊中的 DEFAULT\_RECIPIENT\_EMAIL 與 ERROR\_ALERT\_EMAIL，把範例信箱換成要使用的 HR 信箱（保留單引號 '...'），最後點擊上方的磁片圖示（儲存專案）（或按 Ctrl + S）。

![#2 Google Antigravity實測](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/v17i-1795652886.png?w=2000&output=webp)

圖／ 數位時代

實測版本中的兩個Email設定用途如下：

| 程式設定 | 用途 |
| --- | --- |
| `DEFAULT_RECIPIENT_EMAIL` | 通知對象留空時，使用的預設收件信箱 |
| `ERROR_ALERT_EMAIL` | 系統發生錯誤時，接收錯誤通知的信箱 |

4. 完成後，點選左側齒輪圖示「專案設定」，將時區設定為「(GMT+08:00)台北」，並確認Google試算表的時區也一致，避免任務日期及排程時間出現偏差。

![google Google Antigravity實測](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/xdqv-1795738573.png?w=2000&output=webp)

圖／ 數位時代

### 步驟4：初始化試算表，完成Google帳號授權

1. 回到Google試算表重新整理頁面，上方選單會新增「🔔新人提醒系統」，點選「🛠️ 1. 初始化試算表欄位（首次使用）」。

![#0 google Google Antigravity實測](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/n68d-1795739675.png?w=2000&output=webp)

圖／ 數位時代

若出現「Google尚未驗證這個應用程式」的警示，確認程式來源及內容無誤後，點選「進階」，依照畫面指示繼續操作。

2. 確認畫面中的試算表存取及電子郵件寄送兩項權限，勾選「全選」，再點選「繼續」。

![google Google Antigravity實測](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/2n52-1795740157.png?w=2000&output=webp)

圖／ 數位時代

3. 逐步確認程式要求的資料存取及寄信權限。完成授權後，回到Excel顯示初始化成功，沒出現可再次執行初始化功能。

![#2 google Google Antigravity實測](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/wi5u-1795739676.png?w=2000&output=webp)

圖／ 數位時代

**授權前應確認權限範圍。** 上述兩項權限皆為系統正常運作所需，若未全選，可能導致資料無法更新或提醒信無法寄出。若出現讀取Gmail收件匣、存取整個Google雲端硬碟等額外權限，應先確認用途再授權。

初始化完成後，系統會自動建立「新人名單」與「發送紀錄」兩張工作表。

| 欄位 | 內容 | 填寫方式 |
| --- | --- | --- |
| A～C | 新人姓名、部門、職稱 | 手動填寫 |
| D | 到職日期 | 手動填寫 |
| E | 在職狀態 | 下拉選單 |
| F | 通知對象Email | 手動填寫 |
| G～N | 各階段任務日期及發送狀態 | 系統自動處理 |
| O | 備註 | 自由填寫 |

未來只需維護新人基本資料，系統就會依照到職日期計算各階段的提醒時間。

### 步驟5：測試自動寄信功能，確認執行結果

正式啟用自動化之前，建議先使用虛構資料測試，避免將錯誤通知寄給其他同事。

1. **新增測試資料：** 在「新人名單」新增一筆虛構資料，到職日期填入7天前的日期，在職狀態選擇「在職」，通知對象Email填入自己的信箱。

![#0 google Google Antigravity實測](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/j7rm-1795741478.png?w=2000&output=webp)

圖／ 數位時代

2. **確認任務日期：** 檢查系統是否正確計算第7、30、60、90天的任務日期，並確認第7天的任務日期與執行測試的日期一致。

![#1 google Google Antigravity實測](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/byqc-1795741478.png?w=2000&output=webp)

圖／ 數位時代

3. **測試功能運作：** 點選「新人提醒系統」→「執行【測試模式】」，確認預計發送的提醒數量、通知對象、信件主旨及發送紀錄，此時不會實際寄信。

![#2 google Google Antigravity實測](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/sczc-1795741479.png?w=2000&output=webp)

圖／ 數位時代

4. **執行正式模式：** 確認名單中只有自己的信箱後，執行正式模式，檢查是否成功收到提醒信，以及再次執行時是否會重複寄信。

![#3 google Google Antigravity實測](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/i266-1795741479.png?w=2000&output=webp)

圖／ 數位時代

正式啟用前，建議確認以下7個項目：

| 測試項目 | 驗收標準 |
| --- | --- |
| 日期計算 | 各階段任務日期正確 |
| 提醒內容 | 姓名、日期及任務內容正確 |
| 通知對象 | 只寄給指定Email |
| 多筆資料 | 能處理同一天的多筆提醒 |
| 重複通知 | 再次執行時不會重複寄信 |
| 空白資料 | 跳過不完整資料並留下紀錄 |
| 發送紀錄 | 記錄執行時間、成功及失敗結果 |

若測試時出現錯誤，可將錯誤訊息貼回Antigravity，請AI協助修正程式並重新測試。確認功能正常後，記得刪除虛構資料及測試紀錄，再匯入正式名單。

### 步驟6：設定每日自動排程，電腦關機也能運作

完成測試後，最後一步是在Google Apps Script設定「觸發條件」，讓系統每天自動執行。如果沒有設定，程式只會在使用者手動操作時執行。

1. 開啟Apps Script，點選左側鬧鐘圖示「觸發條件」。
2. 點選右下角「新增觸發條件」。
3. 選擇要執行的功能，實測版本為`dailyScheduledRun`。
4. 活動來源選擇「時間驅動」。
5. 觸發條件類型選擇「日計時器」。
6. 執行時段選擇「上午8點到9點」。
7. 失敗通知設定選擇「每天通知我」，點選「儲存」。

![google Google Antigravity實測](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/hqsy-1795742242.png?w=2000&output=webp)

圖／ 數位時代

完成設定後，程式就會在Google雲端自動執行，即使個人電腦關機也不受影響。不過，Apps Script會在指定時段內執行，不保證每天上午8點整準時寄信。

### 如何補寄漏掉的提醒，或暫停自動通知？

實測版本預設只會發送當天到期的任務提醒。如果某天排程執行失敗，可能會漏掉通知。若希望系統補寄前幾天漏掉的通知，可以調整程式設定。

日後若遇到員工離職、暫停提醒等情況，也可以透過以下方式調整。

| 使用情境 | 調整方式 |
| --- | --- |
| 補寄過去3天的通知 | 將`INCLUDE_OVERDUE_DAYS`改為3 |
| 員工已離職 | 在職狀態改為「已離職」 |
| 暫停單一員工的通知 | 在職狀態改為「暫停提醒」 |
| 跳過特定階段提醒 | 在對應的發送狀態欄填入「略過」 |
| 關閉整套自動化系統 | 刪除Apps Script的觸發條件 |

此外，建議使用Google試算表的「保護範圍」功能，保護G～N欄的任務日期及發送狀態，避免同事誤刪資料，造成重複寄信。

## Google Antigravity自動化提示詞：3種工作情境範例直接套用

除了新人到職提醒，這套做法也能應用於合約到期、客戶追蹤及專案進度管理。只要將工作目標、資料來源及觸發條件替換成自己的需求，就能請AI規劃不同的自動化工具。

**Google Antigravity通用自動化提示詞**

> 我是一名沒有程式設計背景的使用者，希望利用AI建立一套自動化工作流程。
> 
> 【工作需求】
> 
> - 工作目標：＿＿＿＿
> - 資料來源：＿＿＿＿
> - 觸發條件：＿＿＿＿
> - 執行動作：＿＿＿＿
> - 通知對象：＿＿＿＿
> - 執行頻率：＿＿＿＿
> 
> 【系統需求】
> 
> 1. 優先使用現有的Google工具，不另外架設伺服器。
> 2. 設定完成後，即使電腦關機，系統仍能自動運作。
> 3. 提供測試模式及正式執行模式。
> 4. 記錄每次執行結果及錯誤訊息。
> 5. 避免重複執行相同任務。
> 6. 提供暫停及關閉自動化的方法。
> 
> 【安全規則】
> 
> 1. 只存取完成任務所需的資料。
> 2. 不得自行擴大資料存取範圍。
> 3. 不得將資料傳送至未經我同意的第三方服務。
> 4. 測試階段不得實際寄送郵件或通知其他人。
> 5. 涉及正式部署、對外通知或額外權限時，須先說明影響範圍並取得我的確認。
> 
> 請先提出完整工作流程、所需工具、可能產生的費用、權限需求及資安風險。
> 
> 等我確認方案後，再開始撰寫程式，並以沒有程式設計背景的使用者也能理解的方式，提供完整操作、測試及部署步驟。

### 3種自動化工作情境的提示詞設定

以下以人資、業務及專案管理3種工作情境為例，示範如何填寫通用版提示詞。

| 提示詞欄位 | 人資管理 | 業務管理 | 專案管理 |
| --- | --- | --- | --- |
| 工作目標 | 新人到職提醒 | 合約到期提醒 | 專案進度追蹤 |
| 資料來源 | 新人管理表 | 客戶合約表 | 專案進度表 |
| 觸發條件 | 到職滿30天 | 合約到期前30天 | 截止日前3天 |
| 執行動作 | 寄出考核提醒 | 寄出續約提醒 | 寄出進度提醒 |
| 通知對象 | 人資及主管 | 業務負責人 | 專案負責人 |
| 執行頻率 | 每天上午 | 每天上午 | 每個工作日上午 |

規劃自動化工作流程時，建議先從規則明確、重複頻率高的工作開始，例如固定日期提醒、定期彙整資料或寄送通知。這類任務較容易設定執行條件，也方便確認AI生成的程式是否符合需求。

如果要做的只是固定日期提醒這類單純任務，也可以不安裝Antigravity，直接在Google Apps Script編輯器內建的Gemini側邊欄，用中文描述需求、請它撰寫程式，做法可參考 [不必學Antigravity也能自動化！教你用Gemini寫Apps Script，搞定新人試用期提醒](https://www.bnext.com.tw/article/93231/apps-script-gemini-new-hire-reminder) 。等需求變複雜，例如要串接多個工具或修改多份檔案時，再改用Antigravity規劃完整流程。

## Google Antigravity工作自動化有哪些限制？4大注意事項

透過Google Antigravity搭配Apps Script，可以減少重複性工作，但正式導入企業前，仍需留意使用額度、程式正確性、個資安全及後續維護等問題。

### 1\. Google Apps Script有每日使用額度限制

Google Apps Script的寄信數量及程式執行時間均有限制，個人Google帳號與Google Workspace帳號的使用額度也有所不同（Google可能調整相關額度，試用帳號也可能受到額外限制）。

| 使用限制 | 個人Google帳號 | Google Workspace帳號 |
| --- | --- | --- |
| 每日Email收件人數 | 100人 | 1,500人 |
| 每日排程執行總時間 | 90分鐘 | 6小時 |
| 單次程式執行時間 | 6分鐘 | 6分鐘 |

### 2\. AI生成的程式碼可能出錯

程式可以正常執行，仍可能出現日期計算錯誤、通知內容不符需求、寄錯對象等問題。正式使用前，應以虛構資料測試不同情境，確認結果符合預期。

### 3\. 留意企業資料與個資安全

新人姓名、部門、到職日期與Email等資料涉及員工個資。開發與測試階段應使用虛構資料，正式導入前也應確認符合公司內部資安及個資管理規範，避免授予AI或程式不必要的資料存取權限。

### 4\. 自動化系統仍需要定期維護

Apps Script的排程會透過建立觸發條件的Google帳號執行。若負責人離職、帳號停用或權限遭撤銷，可能影響系統正常運作。

建議建立交接機制、保護發送狀態欄位，並定期檢查發送紀錄，確認自動提醒是否正常運作。

## Google Antigravity常見問題FAQ

### Q1：Google Antigravity可以免費使用嗎？

可以。Google Antigravity提供免費使用額度，付費方案則提供較高的使用額度或不同的資源配置。詳細限制可參考 [Google Antigravity官方方案說明](https://antigravity.google/docs/plans) 。

### Q2：不會寫程式也能使用Google Antigravity嗎？

可以。使用者能透過自然語言描述需求，請AI規劃工作流程及撰寫程式碼。不過，仍需要自行完成程式設定、授權、測試及部署等操作。

### Q3：Google Antigravity和Gemini有什麼不同？

Gemini主要提供對話、問答、內容生成及其他AI助理功能。Google Antigravity則以AI代理執行任務與開發工具為核心，能協助規劃專案、撰寫程式、操作檔案及執行測試。

### Q4：Google Antigravity設定的自動化工作，電腦關機後還能執行嗎？

視執行方式而定。透過Google Apps Script部署的自動化工作可以在Google雲端執行，不需要讓個人電腦持續開機。依賴Antigravity本機背景程序的任務，則需要相應的執行環境保持運作。

### Q5：公司的Google Workspace帳號可以使用Antigravity嗎？

需視公司帳號設定及管理員政策而定。Antigravity使用資格、試算表存取權限及自動寄信功能，都可能受到企業管理政策限制，建議先向公司IT部門確認。

### Q6：如何關閉Google Apps Script自動提醒？

開啟Google試算表，點選「擴充功能」→「Apps Script」→「觸發條件」，刪除對應的排程設定即可停止每日自動執行。

### Q7：使用Google Antigravity建立自動化系統，需要另外付費嗎？

基本的新人到職提醒系統可使用Antigravity免費額度、Google試算表及Google Apps Script建立。在相關免費使用額度與配額內，通常不需要額外付費或租用伺服器。

延伸閱讀：  
[Google Antigravity問世！Google擬用「指揮官模式」重新定義IDE，AI之星Cursor危險了？](https://www.bnext.com.tw/article/85145/google-antigravity)  
[買了Google AI Pro只會用Gemini聊天？這8種隱藏AI工具，幫你把訂閱費用好用滿](https://www.bnext.com.tw/article/93098/google-ai-pro-8-tools-features-tutorial)

參考資料： [Google Antigravity官方文件](https://antigravity.google/docs) 、 [Automations指令說明](https://antigravity.google/docs/commands/automation) 、 [Google Antigravity方案說明](https://antigravity.google/docs/plans) 、 [Google Apps Script使用配額](https://developers.google.com/apps-script/guides/services/quotas) 、 [Google Apps Script觸發條件](https://developers.google.com/apps-script/guides/triggers/installable)

本文初稿為AI編撰，整理・編輯／蘇柔瑋

[![](https://cdn.bnextmedia.com.tw/img/16x9.png "風格經濟學程 2026 搶先選修｜設計驅動的品牌策略學院")](https://eventgo.bnextmedia.com.tw/event/detail/e34173u694e29aef3348?utm_source=web_bn&utm_medium=aa_event_er&utm_campaign=stage_1&utm_term=model_5 "風格經濟學程 2026 搶先選修｜設計驅動的品牌策略學院")

[風格經濟學程 2026 搶先選修｜設計驅動的品牌策略學院](https://eventgo.bnextmedia.com.tw/event/detail/e34173u694e29aef3348?utm_source=web_bn&utm_medium=aa_event_er&utm_campaign=stage_1&utm_term=model_5 "風格經濟學程 2026 搶先選修｜設計驅動的品牌策略學院")

[

活動詳情

](https://eventgo.bnextmedia.com.tw/event/detail/e34173u694e29aef3348?utm_source=web_bn&utm_medium=aa_event_er&utm_campaign=stage_1&utm_term=model_5 "風格經濟學程 2026 搶先選修｜設計驅動的品牌策略學院")

關鍵字： [＃人工智慧](https://www.bnext.com.tw/tags/%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7) [＃AI](https://www.bnext.com.tw/tags/AI) [＃AI工具](https://www.bnext.com.tw/tags/AI%E5%B7%A5%E5%85%B7) [＃提示詞（prompt）](https://www.bnext.com.tw/tags/%E6%8F%90%E7%A4%BA%E8%A9%9E%EF%BC%88prompt%EF%BC%89)

往下滑看下一篇文章

即時熱門文章

[1 2026議員選舉結果｜台北市、新北市議員誰當選？各選區當選名單、得票數一次看](https://www.bnext.com.tw/article/93255/2026-taipei-new-taipei-city-councilor-election-results) [2 2026九合一選舉｜全台22縣市長當選名單、候選人得票數、得票率及投票率一次看](https://www.bnext.com.tw/article/93254/2026-taiwan-local-election-results) [3 2026桃園、台中市議員當選名單｜31個選區開票結果、政黨席次全整理](https://www.bnext.com.tw/article/93256/2026-taoyuan-taichung-city-councilor-election-results) [4 SpaceX獲准部署百萬顆衛星！低軌衛星概念股有哪些？一張表拆解4層台股供應鏈](https://www.bnext.com.tw/article/93249/leo-satellite-concept-stocks-spacex-starmind-taiwan) [5 買了Google AI Pro只會用Gemini聊天？這8種隱藏AI工具，幫你把訂閱費用好用滿](https://www.bnext.com.tw/article/93098/google-ai-pro-8-tools-features-tutorial) [6 2026台南、高雄市議員當選名單｜各選區開票結果、得票數、政黨席次完整整理](https://www.bnext.com.tw/article/93257/2026-tainan-kaohsiung-city-councilor-election-results)

![國泰世華挺中小商戶！打造「 TWQR 全數位流程」線上申辦、最快隔日啟用](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/vvbj-1794979955.jpg?w=1200&output=webp)

2026.11.20 | [金融科技](https://www.bnext.com.tw/categories/fintech)

國泰世華挺中小商戶！打造「 TWQR 全數位流程」線上申辦、最快隔日啟用

全面鎖定餐飲、汽機車維修保養、美甲美髮等 12 類日常消費場景，祭出新戶手續費回饋，雙軌升級商戶數位金流體驗。

---

分享

出門結帳，你習慣帶現金、刷卡，還是一支手機就搞定？近年台灣消費市場快速邁入「無現金時代」，非現金支付的浪潮持續擴大。根據金管會資料顯示，全台電支帳戶單月代理收付交易金額，自 2026 年 1 月的 230.19 億元攀 5 升至 8 月的 341.3 億元，不到 1 年內大幅成長 48%；同期申報使用者總數亦由 3869 萬人擴增至 4189 萬人。回顧 2025 年全年，非現金支付交易筆數已達 87.27 億筆、交易總額達 8.74 兆元。

隨著消費者付款習慣快速改變，實體商家的數位收款需求也持續攀升。然而，過去小型店家導入多元支付服務時，往往須分別向不同業者申請，流程繁瑣耗時，收銀檯上更得擺放多個收款立牌，後續更需逐一對帳，日常營運負擔沉重。

瞄準商戶數位金流服務需求，並協助商戶快捷導入數位支付，國泰世華銀行從商戶體驗出發，全新推出全數位體驗之「 TWQR 數位申辦平台」！主打「 24 小時線上申辦、隨到隨審」的快速審核機制，商戶無須臨櫃奔波，即可自行在線上完成一條龍申請，大幅節省申辦時間。此外，申請件送出後，將透過國泰世華銀行為商戶量身打造的「 TWQR 智慧速審機制」進行高效審核。商戶最快當日即可收到申請件核准結果，隔日就能啟用服務，享受前所未有的超速體驗！商戶快速導入 TWQR 收款後，不僅能讓消費者享有更便利的付款體驗，更能提升自身收款及對帳效率，讓日常營運更簡單、更智慧，將心力全面專注於產品與服務本身。

## 一個 QR Code 受理多元支付，TWQR 讓店家收款、對帳更從容

所謂的 TWQR（Taiwan QR Code），是由財金資訊公司串連銀行與電子支付機構兩大體系推動的共通支付標準，商戶只需與一家收單機構合作，即可透過單一 QR Code，受理消費者以各家銀行及電支 App 支付的款項。換言之，商戶只要一個 TWQR 立牌就能支援多種支付工具，攤位前不必再並排多張 QR Code，不僅能精準接住更多客源，也降低了導入多套支付工具的不便。對消費者而言，更不必費心確認店家支援哪一種支付方式，一掃就能完成結帳。

像是文博會這類實體展覽，一次匯集大量商戶與攤商，現場需要的就是機動靈活的收款方式。今年文博會展場上，使用國泰世華 TWQR 收款服務的文創店家曾先生便表示：「結帳時很常遇到零錢不足要找錢，現場容易手忙腳亂，甚至會有收錯錢的狀況。使用 TWQR 之後，客戶拿起手機掃碼就直接支付，加速了我們結帳的整體效率。」

除了省去店家找零的麻煩，在面對高單價商品時付款也更安全便利，如家具店家莊先生表示：「我們家具單價比較高，動輒就是 6 萬元以上，很少消費者會帶那麼多現金出門。現在有了 TWQR 收款方式，客戶手機掃碼直接支付，順利解決了大筆現金不便攜帶的痛點。」

![#1 國泰世華](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/fz8r-1794979955.jpg?w=2000&output=webp)

一個 TWQR 立牌就能整合多元支付，手機一掃，結帳就能完成。

圖／ 數位時代

## 國泰世華 TWQR 申辦平台挺商家，線上申辦、最快隔日啟用

TWQR 共通標準解決了跨行動支付平台互通問題後，對中小商戶而言，還有兩個現實考量會影響導入意願：手續費負擔、以及款項多久入帳；這兩點分別攸關每筆交易的利潤，以及店家的現金周轉。

為了回應商家的營運痛點，國泰世華「 TWQR 數位申辦平台」透過快速審核機制有效縮短核准時間，最快隔日就能啟用！不僅提供「最快一天撥款」的資金彈性，更讓商戶從申辦、審核到通過，皆可在線上享受一站式高效體驗；徹底免去傳統繁瑣的填單申請與漫長審核，讓商戶導入數位收款不再卡關。

**涵蓋 12 類日常消費場景，助攻商戶輕鬆跨入數位支付**  
目前，線上申辦服務開放 12 類營業項目，涵蓋餐飲、飲料、汽機車零件買賣、美甲美髮、寵物美容、家居裝潢及服飾配件等日常消費場景，協助更多店家和攤商快速導入 TWQR 收款服務，也為消費者提供更多元的支付選擇。

國泰世華表示，目前透過線上申辦的商戶以「餐飲業」為最大宗，其次為「汽機車買賣／維修保養」及「美甲／美髮業」，顯示便捷的數位申辦流程，有助降低中小型及微型商戶導入數位收款的門檻。尤其對過往較仰賴現金交易、缺乏專人處理繁瑣申辦作業的店家而言，現在透過簡單、快速的線上申辦流程，即可輕鬆加入數位支付行列，進一步擴大 TWQR 在日常消費場景的應用。

**雙管齊下！限時祭出每月最高 888 元手續費驚喜回饋**  
為進一步鼓勵更多店家跨出數位收款的第一步，國泰世華同步推出商戶手續費回饋活動。即日起至 2027 年 2 月 28 日止，首次申辦國泰世華 TWQR 收款服務的新商戶，申請核准後每月最高可享 888 元交易手續費回饋優惠！透過「數位申辦＋手續費優惠」雙管齊下，降低商戶導入數位收款的成本與門檻，讓更多店家都能輕鬆加入 TWQR 收款行列。（詳細活動辦法以國泰世華銀行官網公告為準）

![#0 國泰世華](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/wn12-1794979955.jpg?w=2000&output=webp)

國泰世華「 TWQR 商戶收款服務數位申辦平台」，線上隨時申辦、最快隔日啟用、最快一天撥款

圖／ 數位時代

## 加碼整合後台管理工具，持續完善商戶服務體驗

開通收款只是第一步。以前店家一旦同時受理多種支付工具，交易紀錄與撥款明細容易分散在不同支付系統，每日對帳仰賴人工逐筆核對，對忙碌的店家而言，是很高的營運成本。

為此，國泰世華進一步提供商戶「商店服務管理後台」！商家可透過後台系統快速查詢交易紀錄、交易帳款及相關金流資訊，顯著提升日常對帳與營運管理效率。

隨著電子支付日益普及，甚至逐步成為消費主流，如何幫助商戶降低營運與管理成本至關重要。國泰世華表示，未來將持續瞭解商戶管理需求，逐步優化商店服務管理後台功能，並整合支付、金流與商戶管理服務，簡化收款、對帳及營運管理流程，減少商戶跨系統操作與人工處理負擔，逐步完善數位支付與商戶服務體驗。

**讓數位浪潮順利抵達每一家店家的收銀台**  
非現金支付的浪潮從消費端湧起，TWQR 要補上的，就是讓這股浪潮順利抵達每一家店家的收銀台。從線上申辦、快速啟用到後台對帳，國泰世華把收款服務延伸到店家的日常經營，讓中小商戶以更低的門檻與成本，跟上數位支付的成長動能。

> 國泰世華銀行 TWQR 活動網頁： [https://campaign.cathay-cube.com.tw/twqr/](https://campaign.cathay-cube.com.tw/twqr/)  
> 【本文由國泰世華銀行邀稿】

即時熱門文章

[1 2026議員選舉結果｜台北市、新北市議員誰當選？各選區當選名單、得票數一次看](https://www.bnext.com.tw/article/93255/2026-taipei-new-taipei-city-councilor-election-results) [2 2026九合一選舉｜全台22縣市長當選名單、候選人得票數、得票率及投票率一次看](https://www.bnext.com.tw/article/93254/2026-taiwan-local-election-results) [3 2026桃園、台中市議員當選名單｜31個選區開票結果、政黨席次全整理](https://www.bnext.com.tw/article/93256/2026-taoyuan-taichung-city-councilor-election-results) [4 SpaceX獲准部署百萬顆衛星！低軌衛星概念股有哪些？一張表拆解4層台股供應鏈](https://www.bnext.com.tw/article/93249/leo-satellite-concept-stocks-spacex-starmind-taiwan) [5 買了Google AI Pro只會用Gemini聊天？這8種隱藏AI工具，幫你把訂閱費用好用滿](https://www.bnext.com.tw/article/93098/google-ai-pro-8-tools-features-tutorial) [6 2026台南、高雄市議員當選名單｜各選區開票結果、得票數、政黨席次完整整理](https://www.bnext.com.tw/article/93257/2026-tainan-kaohsiung-city-councilor-election-results)

[![造王者](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/djap-1795674149.jpg?w=600&output=webp)](https://www.bnext.com.tw/magazine/view/130321)