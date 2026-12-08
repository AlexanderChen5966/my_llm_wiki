---
title: "Make.com 視覺化 AI 內容自動化教學：Google Sheets 新增列觸發 → Claude 生成文案 → Router 分流進 Notion"
source: "https://www.aiposthub.com/make-com-visual-ai-workflow-google-sheets-claude-notion-20261207/"
author:
  - "[[Philo]]"
published: 2026-12-07
created: 2026-12-08
description: "零程式碼打造自動內容產線！完整教學 Make.com 串接 Google Sheets 新增列觸發、原生 Claude／OpenAI 模組生成草稿，並利用 Router 路由器自動分流寫入 Notion 資料庫。"
tags:
  - "clippings"
status: "inbox"
---
每個禮拜一開完編輯會議，行銷企劃把 15 篇貼文與部落格主題填進 Google Sheets，接下來就得人工一筆一筆複製主題、貼進聊天視窗請 AI 寫草稿、調整語氣，最後再手動搬進 Notion 排程看板。

這段「複製、貼上、切視窗」的重複搬運，往往吃掉團隊一半以上的時間，讓人誤以為導入 AI 還是很累。

事實上，只要利用 **Make.com（前身為 Integromat）** 的視覺化氣泡工作流，你只要在 Google Sheets 填好標題與受眾，系統就會在背景自動呼叫 Claude 或 OpenAI 生成結構化文案，再依照狀態或平台類別，透過 Router 路由器精準分流寫入 Notion 資料庫或待審核清單。

對台灣的中小型行銷團隊、自媒體創作者與電商營運人員來說，Make.com 最大的魅力在於「完全不用自己架伺服器，拖曳氣泡就能看懂資料流向」，而且免費版每月就提供 1,000 次操作額度（Operations），足以支撐個人或小型團隊跑完一整個月的內容排程。

接下來我們直接從試算表欄位規劃開始，帶你一步步把這條「試算表 → Claude → Router → Notion」的自動內容產線接起來。

![Make.com 視覺化 AI 內容自動化教學：Google Sheets 新增列觸發 → Claude 生成文案 → Router 分流進 Notion](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai-news-30-20261207-cover-28.jpg)

Make.com Visual Automation 官方視覺與技術參考（來源：https://www.make.com/en）。

![](https://www.youtube.com/watch?v=MpmpC4C5fZs)

官方影片參考：Master Make.com in 2 Hours: Complete Beginner’s Guide for 2026

## 為什麼選 Make.com 做內容產線？與手動貼給 ChatGPT／Claude 差在哪？

直接開瀏覽器跟 Claude 或 ChatGPT 對話，適合一次性的深度發想或反覆修改單篇文章；但當你的需求是「批量產出固定格式、需要寫入專案管理系統、且有多位協作者共同維護」時，純聊天視窗就會出現嚴重的管理斷層。

Make.com 的價值在於把「提示詞工程」與「資料搬運」全部標準化。你不需要每個同事都背熟繁瑣的 Prompt，只要把最精準的指令鎖在 Make.com 模組裡，團隊成員唯一要做的事情，就是在熟悉的 Google Sheets 裡填好主題、目標受眾與發佈平台。

| 比較項目 | 手動開網頁問 Claude／ChatGPT | Make.com 視覺化 AI 自動化工作流 |
| --- | --- | --- |
| 單次處理方式 | 逐篇複製貼上，無法背景執行 | 試算表新增多列後，系統自動排隊逐筆處理 |
| 文案結構一致性 | 高度依賴操作者當下下的指令 | 由系統鎖定 System Prompt，格式與字數固定 |
| 跨平台寫入動作 | 需手動將生成結果貼回 Notion | 自動寫入 Notion 屬性欄位與內文區塊 |
| 條件分流能力 | 人工判斷要存去哪裡 | 透過 `Router` 依欄位自動分流至不同看板 |
| 適合使用場景 | 單篇深度創作、腦力激盪 | 週報摘要、電商商品文案、社群排程草稿 |

延伸閱讀： [Krea Bots 是什麼？把品牌規範交給 AI 團隊，記憶、點數與共享權限怎麼設](https://www.aiposthub.com/krea-bots-brand-team-memory-compute-guide/)

## Step 1：先設計對的 Google Sheets 欄位與 Watch Rows 觸發器

自動化工作流最怕源頭資料沒設計好，導致後面 AI 寫出來的東西空泛又沒辦法分流。在打開 Make.com 之前，請先在 Google Sheets 建立一張名為「內容排程總表」的工作表，並設定這五個核心欄位：

- **A 欄（topic）** ：文章或貼文主題（例如：`64GB Mac 跑本地 AI 實測心得`）。
- **B 欄（audience）** ：目標受眾與痛點（例如：`台灣軟體工程師，想省 API 費用`）。
- **C 欄（channel）** ：發佈通路，建議用下拉選單鎖定為 `Blog`、`Threads` 或 `EDM`，這是等一下 Router 分流的關鍵依據。
- **D 欄（tone）** ：語氣設定（例如：`專業實測、不吹捧、台灣慣用口語`）。
- **E 欄（status）** ：處理狀態（例如：`Ready` 或 `Draft`），確保只有標記為 `Ready` 的列才會被送去生成。

試算表建好後，登入 Make.com 建立一個新的 Scenario（場景），第一個氣泡選擇 **Google Sheets → Watch New Rows** （監聽新增列）。連接你的 Google 帳號並選取剛剛的工作表後，記得檢查兩個設定：

1. **Table contains headers（表格包含標題列）** ：務必選 `Yes`，這樣後面在映射變數時，你才會看到清楚的 `topic`、`audience` 名稱，而不是冰冷的 Column A、Column B。
2. **Limit（單次執行上限）** ：建議設為 `5` 或 `10`，避免一次匯入 100 筆資料時瞬間把 API 額度打爆或觸發速率限制。

## Step 2：串接原生 Anthropic Claude（或 OpenAI）模組與變數映射

觸發器設定完成後，在後方按下「＋」新增第二個氣泡，搜尋 **Anthropic Claude** 並選擇 **Create a Message** （若團隊習慣用 GPT 系列，也可選擇 `OpenAI (ChatGPT, Whisper, DALL-E) → Create a Completion`）。

在建立模型連線時，你需要到 Anthropic Console 申請一組 API Key 貼入 Make.com。模型版本建議選擇平衡速度與繁體中文文筆的 **Claude Sonnet** 系列（若只是整理短貼文或摘要，選用成本更低的 Haiku 系列就能大幅省錢）。

接著是最關鍵的 **Prompt 與變數映射** 。在 Make.com 裡，系統會把上一動 Google Sheets 抓到的欄位變成一個個彩色標籤（例如 `{{1.topic}}` 代表第 1 個模組抓到的主題欄位）。為了讓產出的文案更貼近台灣讀者，建議拆成兩段填寫：

- **System Prompt（系統指令）** ：定義寫作角色與規範。例如：「你是台灣資深科技編輯，擅長用簡短有力的繁體中文（台灣用語）寫作，禁止出現簡體字彙與誇張空洞的形容詞。請嚴格依照指定通路調整字數與排版。」
- **User Message（使用者提示詞）** ：點選欄位插入動態變數，組合成：「請根據以下條件撰寫草稿。主題：`{{1.topic}}`；目標受眾：`{{1.audience}}`；目標通路：`{{1.channel}}`；語氣要求：`{{1.tone}}`。請先給出 3 個吸睛標題選項，再接著寫出正文。」

別忘了把 **Max Tokens** 調高至 `2048` 或 `4096`（Make.com 預設有時偏低，若沒調高，長文章寫到一半會被硬生生截斷）。另外，建議先在 Google Sheets 填入一筆測試資料，點選左下角的 **Run once** 跑一次測試，確認 Claude 模組真的有順利吐出完整的繁體中文文案，再繼續往下接。

延伸閱讀： [Superhuman Docs Agents 怎麼用？留言交辦 AI、表格變動自動接手，免費與付費席次先分清](https://www.aiposthub.com/superhuman-docs-agents-triggers-permissions-guide/)

## Step 3：加入 Router 路由器分流，依通路或狀態寫入 Notion 資料庫

很多人的自動化只做到「Sheets → AI → Notion 全部塞進同一個表格」，結果部落格長文跟 Threads 短廢文全混在一起，編輯還是得手動整理。這時候 Make.com 內建的 **Flow Control → Router（路由器）** 就是整理產線的神器。

在 Claude 模組後方接上 `Router`，它可以讓你把一條資料流劈成好幾條平行的分支，並且在每一條虛線上點擊扳手圖示設定 **Filter（過濾條件）** 。我們可以設計兩條最實用的實務分支：

- **上方分支（長文進 Notion 編輯看板）** ：點擊過濾器設定條件為 `{{1.channel}}` Equal to `Blog`（且 `{{1.status}}` 等於 `Ready`）。後方接上 **Notion → Create a Database Item** 模組，把文章標題、受眾標籤寫入 Notion 資料庫屬性，並把 Claude 生成的正文直接寫入 Page Content（頁面內文），狀態預設標記為「AI 初稿待審」。
- **下方分支（短貼文進待審排程表或 Slack）** ：點擊過濾器設定條件為 `{{1.channel}}` Equal to `Threads`。後方同樣可接上 Notion 的另一個「社群短文資料庫」，或是接上 **Slack → Create a Message** 直接把 3 個短貼文版本推播到 `#social-review` 頻道，讓社群小編直接在手機上挑一篇複製發佈。

| 分流策略設計 | 過濾器判斷依據 | 下游對應動作 | 適用團隊場景 |
| --- | --- | --- | --- |
| 依「發佈通路」分流 | `{{1.channel}}` 等於 `Blog` 或 `Threads` | 分別寫入長文編輯看板與社群短文表 | 跨平台內容行銷團隊 |
| 依「緊急程度」分流 | `{{1.priority}}` 等於 `Urgent` | 緊急件同時加發 Slack／LINE 通知提醒 | 時事新聞或公關回應 |
| 依「字數長度」分流 | `length(Claude 輸出)` 大於 `1500` | 過長文章自動標記為「需人工精修」 | 嚴格控制篇幅的電子報 |

設定 Notion 模組時有個常見小地雷： **Notion 單一 Rich Text（富文本）區塊有 2,000 字元的長度限制** 。如果你的 Claude 產出一篇 2,500 字的長文，直接把整個變數塞進 Notion 的單一屬性欄位會報錯失敗。正確做法是在 Notion 模組的 **Content（頁面內文）** 欄位寫入長文，或者在前面先利用 Make.com 的文字函數分段，這樣就能穩定寫入不會中斷。

## 排程控管與費用實測：怎麼設定才不會燒光 Make 操作次數與 API 額度？

把整條 Scenario 接通並打開左下角的 **Scheduling（排程開關）** 前，記得調整輪詢頻率（Schedule setting）。免費版與入門版用戶最常犯的錯，是把檢查間隔設為「每 1 分鐘一次」，結果一整天下來就算試算表完全沒人新增資料，有些觸發器或輪詢檢查還是會消耗不必要的執行次數，甚至讓工作流長期空轉。

針對內容產線這種不需要即時秒回的任務，建議將執行頻率設為 **每 15 分鐘或每 1 小時一次** （或是只在上班時間週一至週五 09:00–18:00 執行）。以每週產出 20 篇內容計算，一個月只會用到約 80 篇 × 4 個模組 ＝ 320 次 Operations，連 Make.com 免費版的 1,000 次額度都用不到一半；至於 Claude API 費用，每篇約 2,000 字的生成成本通常不到新台幣 0.5 元，性價比極高。

此外，強烈建議在 Google Sheets 最後多加一欄 `notion_url` 或在完成後接一個 **Google Sheets → Update a Row** 模組，讓工作流寫完 Notion 後，順手回頭把該列的 `status` 改成 `Done`。這樣團隊成員只要打開試算表，就能一眼看清哪幾篇已經進 Notion 待審、哪幾篇還在排隊，徹底告別重複產出的混亂。

## 讓 AI 寫出來的文案不像機器人：台灣內容團隊的 3 個 Prompt 調校秘訣

很多團隊把 Make.com 流程接起來之後，興奮地打開 Notion 看成品，卻發現 AI 寫出來的文章充滿「在快速發展的數位浪潮中」、「令人讚嘆的解決方案」這類一眼就被看穿的翻譯腔。這不是 Make.com 的問題，而是 System Prompt 沒有設下足夠具體的寫作邊界。

想讓 Claude 或 OpenAI 產出直接能發佈的台灣繁體中文內容，建議在 Make.com 的指令區加入這三個實戰條件：

1. **提供 2 篇團隊過往爆款範文（Few-Shot Prompting）** ：不要只用形容詞要求「語氣活潑專業」，直接在 System Prompt 裡貼上兩段你們品牌過去表現最好的社群貼文或文章開頭，告訴模型「請模仿上述範例的斷句節奏與段落長度」。
2. **明確列出禁用詞彙黑名單** ：直接在指令裡規定「嚴禁出現空泛的時代感嘆句、嚴禁使用簡體中文慣用語（如視頻、軟件、賦能、抓手），所有專有名詞與數字前後請保留半形空白」。
3. **拆分成兩段式生成（先大綱後正文）** ：如果你發現單次呼叫 Claude 寫 2,000 字長文容易虎頭蛇尾，可以在 Make.com 裡串接兩個連續的 Claude 模組：第一個模組專門負責根據 `{{1.topic}}` 產出「受眾痛點分析與 5 個段落大綱」，第二個模組再把第一個模組的輸出當作參考依據擴寫成完整文章。雖然每篇文章會多消耗 1 次 Operation，但產出的邏輯深度與結構完整度會比單次生成高出一個檔次，編輯後續修改的時間也能再縮短一半。

實務上，許多台灣內容團隊還會在這條產線的最後多加一個「品牌詞彙校對」或「SEO 摘要生成」步驟。例如在寫入 Notion 之前，先請第二個 Claude 模組順手幫你產出 140 字以內的 Meta Description 與 5 個適合放在社群貼文的標籤（Hashtags），並直接對應填進 Notion 資料庫的專屬屬性欄位裡。這樣一來，編輯人員打開 Notion 頁面時，連網頁上架需要的 SEO 欄位都已經自動填妥，真正實現從試算表提案到待發佈完稿的無縫交接。如果你還需要跨平台發佈，也能在同一個 Router 分支裡再串上 WordPress 或社群排程工具的草稿建立模組，讓整個行銷團隊每週省下大量機械式複製貼上的時間。

## 常見問題（FAQ）

### Q1：Google Sheets 的 Watch New Rows 會不會重複抓取已經生成過的舊資料？

不會。Make.com 的 `Watch New Rows` 模組會在內部記錄最後一次處理到的列號（Row ID），下次執行時只會從新的列數開始往下抓；但要注意不要隨意在已經處理完的中間列插入新資料，一律從表格最底部新增，才不會漏抓。

### Q2：Make.com 支援免費的 ChatGPT 帳號嗎？還是必須另外儲值 API？

Make.com 串接 OpenAI 或 Anthropic Claude 都必須使用 **API Key** （開發者平台計費），不能直接用每月 20 美元的 ChatGPT Plus 或 Claude Pro 網頁版訂閱額度。不過 API 是按實際字數用量扣款，小型團隊每月儲值 5 至 10 美元通常就能跑很久。

### Q3：如果 Claude 某次剛好遇到 API 連線超時，Make.com 會把後面的資料弄丟嗎？

不會弄丟，但預設情況下該次執行會報錯暫停。建議在 Claude 模組上按右鍵選擇 **Add error handler（新增錯誤處理）** ，接上 `Break` 模組設定自動重試（例如 15 分鐘後重試 3 次），就能輕鬆撐過雲端 API 偶發的短暫塞車。

### Q4：除了 Google Sheets，可以把觸發源頭換成 Notion 或 Airtable 嗎？

完全可以。只要把第一個氣泡換成 `Notion → Watch Database Items` 或 `Airtable → Watch Records`，後面的 Claude 與 Router 模組只要重新對應欄位變數（Mapping）即可無痛沿用，整體邏輯完全相同。

### Q5：生成的文章如果寫到一半突然斷掉，通常是哪裡設定出問題？

九成以上是因為 Claude 或 OpenAI 模組裡的 **Max Tokens** 欄位留空或設得太小（例如預設 512 或 1024 tokens，在繁體中文環境下大約只能寫 400 到 700 個中文字）。只要將該數值調高到 `3000` 或 `4096`，就能完整輸出長篇草稿。

## 資料來源

- Make.com 官方平台與視覺化工作流介紹： [Make.com Official](https://www.make.com/en?ref=aiposthub.com)
- Make.com Router 路由器官方說明文件： [Make Help Center - Router](https://www.make.com/en/help/modules/router?ref=aiposthub.com)
- Anthropic Claude API 官方開發者文件： [Anthropic Documentation](https://docs.anthropic.com/?ref=aiposthub.com)