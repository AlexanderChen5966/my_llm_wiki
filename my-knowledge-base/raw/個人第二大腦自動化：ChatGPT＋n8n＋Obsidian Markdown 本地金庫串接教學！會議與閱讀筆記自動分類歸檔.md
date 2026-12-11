---
title: "個人第二大腦自動化：ChatGPT＋n8n＋Obsidian Markdown 本地金庫串接教學！會議與閱讀筆記自動分類歸檔"
source: "https://www.aiposthub.com/obsidian-chatgpt-n8n-markdown-pkm-automation-guide-20261210/"
author:
  - "[[Philo]]"
published: 2026-12-10
created: 2026-12-11
description: "還在把 ChatGPT 摘要手動複製貼上到 Obsidian 嗎？本文提供一套兼顧隱私與本地檔案掌控權的「第二大腦自動化工作流」：結合 ChatGPT 結構化摘要、n8n 自動補齊 YAML Frontmatter 標籤與雙向連結，直接寫入 Obsidian 本機 Markdown 金庫，讓會議紀錄與網頁靈感自動歸檔。"
tags:
  - "clippings"
status: "inbox"
---
每天下班前，你的電腦桌面是不是也散落著三份還沒整理的會議逐字稿、十幾個捨不得關掉的網頁分頁，以及複製到一半就忘記存檔的 ChatGPT 對話紀錄？

許多知識工作者選擇 Obsidian 作為「第二大腦」，看中的就是所有筆記都是純文字 Markdown 檔案、完全掌握在自己硬碟裡、不用擔心某天雲端平台倒閉或漲價把資料鎖死。

但真實的使用痛點往往也很現實：每天光是要把外部閱讀靈感、開會錄音摘要整理成一致的標題、YAML 屬性標籤與內部連結，就耗掉二十分鐘，最後資料夾裡還是堆滿了 `未命名筆記 17.md`。

其實，這套繁瑣的整理工作完全可以交給自動化管線在背景默默完成，同時又不犧牲你對本地檔案的完全掌控權。

透過 **ChatGPT（負責深度摘要與結構化分類）＋ n8n（負責流程串接與格式組裝）＋ Obsidian 本地 Markdown 金庫（負責最終儲存與知識圖譜串聯）** ，你可以打造出一條零手動複製貼上的自動歸檔管線。

不論是手機上隨手丟進 Telegram／LINE 的網頁連結，還是開完會產出的逐字稿，十分鐘內就會變成格式完美、標籤齊全、乖乖躺在正確資料夾裡的 Obsidian 筆記。

![個人第二大腦自動化：ChatGPT＋n8n＋Obsidian Markdown 本地金庫串接教學！會議與閱讀筆記自動分類歸檔](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai-news-50-20261210-cover-46.jpg)

個人第二大腦自動化：ChatGPT＋n8n＋Obsidian 官方視覺與技術參考（來源：https://obsidian.md/）。

## 為什麼選 Obsidian 搭配 n8n，而不是把所有筆記都交給雲端 AI 工具？

市面上的全雲端 AI 筆記工具雖然開箱即用，但對於長期累積個人知識資產、或工作中常接觸機密專案的台灣使用者來說，本地端 Markdown 架構有三個無法取代的優勢：

1. **資產永遠屬於你自己（Local-First）** ：就算五年後你不再使用任何自動化工具或換了電腦，Obsidian 金庫裡的 `.md` 檔案依然能用任何純文字編輯器直接打開閱讀，不會被特定 SaaS 廠商綁架。
2. **AI 只是「整理員」，不是「房東」** ：在這套架構中，ChatGPT 只在資料進來的當下負責清洗、摘要與萃取重點，最終知識庫的結構、資料夾層級與雙向連結完全由你自己定義。
3. **極度低廉的長期成本** ：如果你本機或家裡 NAS 已經跑著 Docker 版 n8n，整條自動化歸檔管線的軟體授權費是零元，唯一花費只有幾分錢台幣的 API Token 費用。

| 知識管理架構 | 全雲端 AI 筆記 SaaS | 手動複製貼上到 Obsidian | ChatGPT + n8n + Obsidian 自動化金庫 |
| --- | --- | --- | --- |
| **資料所有權** | 儲存在廠商雲端資料庫 | 100% 儲存在本機硬碟 | 100% 儲存在本機硬碟（Markdown 純文字） |
| **整理耗時** | 低（自動生成，但格式受限） | 高（每次需手動排版與加標籤） | **極低** （觸發後背景自動產出標準筆記） |
| **YAML 屬性與標籤一致性** | 中 | 低（人為常忘記填寫或打錯標籤） | **極高** （透過 JSON Schema 強制鎖定分類） |
| **跨裝置寫入難度** | 簡單 | 需等回到電腦前才能整理 | **簡單** （手機傳訊即可寫入本地或同步資料夾） |

延伸閱讀： [Google Sheets＋NotebookLM＋Obsidian＋Notion AI 四強串接實戰！零幻覺研究彙整與團隊協作工作流](https://www.aiposthub.com/notebooklm-obsidian-notion-ai-knowledge-workflow-20261209/)

## 整體架構圖解：從「外部靈感進件」到「本地金庫寫入」

要讓雲端或 Docker 裡的 n8n 把檔案安全寫進你電腦上的 Obsidian 金庫，關鍵在於解決「寫入通道」問題。整條管線拆解成四個步驟：

1. **進件觸發器（Trigger）** ： - **會議紀錄情境** ：將會議錄音轉成文字（或從 Google Drive 特定資料夾新增一份 `.txt` 逐字稿）時自動觸發。 - **閱讀靈感情境** ：在手機上把文章網址或語音想法傳給專屬的 Telegram Bot 或 LINE 官方帳號，觸發 n8n Webhook。
2. **內容抓取與前處理** ：如果進來的是網址，n8n 先透過 HTTP Request 或 Jina Reader / Crawl4AI 等節點把網頁正文抓成乾淨的純文字；如果是會議逐字稿，直接讀取文字內容。
3. **ChatGPT 結構化萃取（Structured Output）** ：將正文送給 OpenAI API，利用 JSON Schema 強制要求模型吐出五個固定欄位：`title`（精簡檔名）、`category`（對應金庫資料夾，如 `會議紀錄`、`技術筆記`、`產業觀察`）、`tags`（從預設標籤庫挑選）、`summary`（三行核心結論）與 `action_items`（待辦事項清單）。
4. **組裝 Markdown 並寫入 Obsidian 金庫** ：n8n 的 Code 節點把這五個欄位組裝成標準的 YAML Frontmatter 與正文模板，再透過以下三種方式之一寫入你的金庫： - **方法 A（本機 Docker 掛載，最推薦）** ：如果 n8n 跑在你的 Mac／Windows／NAS 本機 Docker 上，直接在 `docker-compose.yml` 把 Obsidian 金庫資料夾掛載進容器的 `/obsidian-vault` 路徑，n8n 用內建的 **Read/Write Files from Disk** 節點一秒寫入。 - **方法 B（雲端同步資料夾中繼）** ：如果 n8n 跑在外部 VPS，把寫入目標指向與電腦同步的 Dropbox、Google Drive 或 Syncthing 資料夾（如 `Inbox/`），本機開著 Obsidian 就會自動同步出現新筆記。 - **方法 C（Obsidian Local REST API 外掛）** ：在 Obsidian 社群外掛安裝 Local REST API 搭配 Cloudflare Tunnel，讓遠端 n8n 直接透過 HTTPS API 把筆記寫進開啟中的 Obsidian。

## 手把手設定教學：n8n 節點與 Markdown 模板實戰

實際在 n8n 裡串接這條流程只需要五個節點，最關鍵的是第三步「ChatGPT 提示詞與 Schema」以及第四步「組裝完美 Markdown 檔案」。

### 步驟一：限制 ChatGPT 只能從你的固定標籤庫挑選分類

很多自動分類筆記最後失敗的原因，是 AI 每次都發明新標籤（今天叫 `#AI`、明天叫 `#人工智慧`、後天叫 `#GenerativeAI`），久了標籤庫就爆掉。

在呼叫 ChatGPT（OpenAI Chat Model 節點）時，務必附上明確的系統指令與 JSON 輸出規範，強制要求它「只能從以下清單挑選標籤，最多選 3 個：`[半導體供應鏈, AI工作流, 產品設計, 團隊管理, 投資筆記]`」，並且要求「檔名不可包含 `/ \ : * ? " < > |` 等作業系統非法字元」。

### 步驟二：用 n8n Code 節點組裝 YAML Frontmatter 與 Obsidian 雙向連結

收到 ChatGPT 回傳的 JSON 資料後，加一個 JavaScript Code 節點，把內容組裝成 Obsidian 最喜歡的格式，甚至可以順手加上 `[[今日日期]]` 的雙向連結，讓你打開 Daily Note 時就能在 Backlinks（反向連結）看到今天所有自動歸檔進來的資料：

```javascript
const data = $input.first().json;
const today = new Date().toISOString().split('T')[0];

// 清理檔名中的非法字元，避免寫入失敗
const safeTitle = data.title.replace(/[\\/:*?"<>|]/g, '-').trim();

// 轉換標籤陣列為 YAML 格式
const yamlTags = data.tags.map(t => `  - ${t}`).join('\n');

// 轉換待辦事項為 Markdown Checkboxes
const todoList = (data.action_items && data.action_items.length > 0)
  ? data.action_items.map(item => `- [ ] ${item}`).join('\n')
  : '- [ ] 無明確待辦事項';

const markdownContent = `---
title: "${safeTitle}"
date: ${today}
category: ${data.category}
source: "${data.source_url || '內部會議'}"
tags:
${yamlTags}
status: inbox
---

# ${safeTitle}

關聯日報：[[${today}]]

## 核心摘要
${data.summary}

## 關鍵重點與細節
${data.key_points.map(p => `- ${p}`).join('\n')}

## 後續行動（Action Items）
${todoList}
`;

return [{
  json: {
    fileName: `${today}-${safeTitle}.md`,
    folder: data.category,
    markdownContent
  }
}];
```

### 步驟三：用 Read/Write Files from Disk 節點寫入資料夾

最後一個節點選擇 `Write File to Disk`（若使用本機或 NAS 掛載），將 File Path 設為 `/obsidian-vault/00-Inbox/{{ $json.folder }}/{{ $json.fileName }}`，把組裝好的 `markdownContent` 轉成 Binary Data 寫入硬碟即可。建議所有自動產出的筆記都先統一放進 `00-Inbox` 緩衝區，加上 `status: inbox` 屬性，週末花五分鐘用 Obsidian Dataview 檢視確認後再移入永久知識區，避免未經審查的雜訊污染核心筆記。

延伸閱讀： [Notion × Claude MCP 免手動複製貼上實戰教學！讓 AI 直接讀取會議紀錄、更新待辦清單與整理專案進度](https://www.aiposthub.com/notion-ai-claude-mcp-local-workflow-tutorial-20261209/)

## 進階防護：如何避免機密會議紀錄外流與檔案覆蓋？

當這套第二大腦自動化跑順之後，很快會遇到兩個實務問題：隱私邊界與重複覆蓋。

| 潛在風險情境 | 具體問題描述 | 建議的實務解法 |
| --- | --- | --- |
| **同日產出同名筆記被覆蓋** | 同一天開了兩場「產品週會」，第二份檔案直接把第一份蓋掉 | 在檔名加入時間戳記（如 `20261210-1430-產品週會.md`），或在寫入前先檢查檔案是否存在 |
| **公司機密會議不適合送雲端 API** | 涉及財報數字、客戶個資或未公開合約的逐字稿 | 在 n8n 前端加上關鍵字或資料夾分流：一般公開文章走 OpenAI API，機密資料夾改呼叫本機 Ollama（如 `qwen` 或 `llama` 本地模型） |
| **網頁防爬蟲導致抓不到內文** | 丟入需要登入或擋爬蟲的網頁，AI 只讀到「請開啟 JavaScript」 | 在組裝節點前加入長度檢查（例如抓回來的字數小於 200 字就中斷寫入，改發錯誤通知提醒自己手動處理） |
| **自動生成的雙向連結過於發散** | AI 亂加不存在的 `[[雙向連結]]`，把圖譜弄得一團亂 | 僅針對「日期 `[[YYYY-MM-DD]]`」與「已知的核心專案清單」建立雙向連結，其餘概念統一放在 `tags` 屬性管理 |

## 搭配 Obsidian Dataview：讓自動歸檔的筆記自己長出儀表板

筆記自動飛進資料夾後，最後一步是讓它「真正被看見」。只要你在 Obsidian 安裝免費社群外掛 **Dataview** ，就可以在首頁或每週回顧筆記裡貼上一段簡短的查詢語法，自動把本週所有透過 n8n 寫入、且 `status` 還是 `inbox` 的待整理筆記與待辦事項全部撈出來：

```
TABLE category AS 分類, tags AS 標籤, date AS 建立日期
FROM "00-Inbox"
WHERE status = "inbox"
SORT date DESC
```

這樣一來，你平常工作時完全不需要打開 Obsidian 切換視窗排版：在捷運上看到好文章就順手轉發給 Telegram Bot，開完會把逐字稿丟進指定資料夾，等到星期五下午泡杯咖啡打開 Obsidian 的 Inbox 儀表板，所有分類整齊、重點條列清楚的筆記已經等著你檢閱了。

## 進階玩法：把語音備忘錄與電子報也接進同一條管線

當純文字網址與會議逐字稿都能自動歸檔後，很多使用者會發現自己還有兩個靈感來源常常流失：通勤走路時錄的手機語音備忘錄，以及每天信箱裡塞爆的英文產業電子報。其實這兩者完全不用另外重寫一套系統，只要在原本的 n8n 入口前面多加兩個分流節點就能搞定：

1. **語音備忘錄自動轉文字歸檔** ：在手機捷徑（iOS Shortcuts）設定一鍵錄音並透過 Webhook 上傳音訊檔到 n8n，先經過語音轉文字節點（如 Whisper API 或地端轉錄服務）變成逐字稿，接著直接匯入同一條 ChatGPT 摘要與 Markdown 組裝管線，三分鐘後你的靈感就已經變成一篇結構完整的筆記躺在 Obsidian 裡。
2. **長篇電子報自動精煉與雙語摘要** ：在 Gmail 設定篩選規則，將特定訂閱電子報自動加上 `To-Obsidian` 標籤，由 n8n 定時抓取信件正文。透過 ChatGPT 翻譯並萃取核心數據與觀點，省去每天花半小時在信箱裡爬長文的負擔，還能透過 Obsidian 的全域搜尋隨時把半年前看過的產業數據調出來引用。

建立第二大腦最忌諱一開始就把規則設計得過於龐雜，導致系統三天兩頭維護出錯。建議從最單純的「Telegram 丟網址 ＋ 每日會議逐字稿」這兩個入口開始跑順兩週，確認標籤分類與資料夾結構都符合你的閱讀習慣後，再慢慢把語音筆記、電子報或閱讀畫線同步工具接進來，才能真正打造出用得長久、越用越聰明的個人知識系統。

同時也別忘了「定期回顧與淘汰機制」。自動化工具雖然能幫你把筆記整齊存進硬碟，但如果只進不出，半年後你的 `00-Inbox` 還是會變成另一座數位垃圾山。建議每週五固定花十分鐘打開 Dataview 儀表板，把真正有長期參考價值的筆記加上 `[[專案索引]]` 移入永久知識庫，把過時的臨時資訊直接封存或刪除，讓整個金庫維持高訊噪比。

## 常見問題（FAQ）

### Q1：我沒有租用外部雲端 VPS，只在自己的 MacBook 上跑 n8n 跟 Obsidian 可以嗎？

完全可以。你可以直接在 MacBook 上安裝 Docker Desktop 或 OrbStack，用一行指令把 n8n 跑在本地端，並把你的 Obsidian 金庫路徑掛載進去。缺點是只有當你開著筆電且 Docker 運作時，自動化才會執行；如果你想要 24 小時在手機上隨時丟靈感都能馬上歸檔，建議把 n8n 裝在家裡的 NAS（如 Synology / QNAP）或一台低價 VPS 搭配同步資料夾。

### Q2：用 iCloud Drive 同步 Obsidian 金庫，n8n 寫入會不會造成衝突檔案？

如果你把 n8n 跑在 Linux VPS 上，Linux 無法直接原生掛載蘋果的 iCloud Drive。若你主要在 Mac 與 iPhone 上使用 Obsidian 並依賴 iCloud 同步，最穩定的架構是：在 Mac 上安裝「Folder Actions」或輕量腳本，讓外部 n8n 先把生成的 `.md` 檔存進 Google Drive 或透過 REST API 傳送，再由開機中的 Mac 自動搬移到 iCloud 的 Obsidian 資料夾；或者改用 Obsidian 官方 Sync／Syncthing 就能跨平台無痛同步。

### Q3：如果一段兩小時的會議逐字稿有五萬字，直接丟給 ChatGPT API 會超過上下文或很貴嗎？

以目前的長上下文模型（如 GPT-4o mini / GPT-5 mini 或類似輕量級 API）來說，五萬中文字大約落在 3 萬到 4 萬個 Token 左右，遠低於 128K–1M 的上限，單次處理成本往往不到台幣 1 到 2 元。不過為了避免細節遺漏，建議長會議逐字稿可以先按時間或發言段落切塊，摘要出各段重點後再合併寫入同一份 Markdown 筆記。

### Q4：除了 ChatGPT，這套流程可以換成 Claude 或 Google Gemini 嗎？

可以。在 n8n 中，AI 節點是模組化設計的，你只要把 OpenAI Chat Model 節點換成 Anthropic（Claude）或 Google Gemini 節點，後面的 Code 節點組裝邏輯與寫入硬碟節點完全不需要修改就能直接沿用。甚至在處理極長的 PDF 報告或影片逐字稿時，換成支援超長上下文的 Gemini 模型往往更順手。

### Q5：已經累積了上千篇舊筆記，這套自動化也能幫忙補標籤跟摘要嗎？

可以，只要把觸發器從「新進件」改成「手動觸發 ＋ Read Files from Disk 批次讀取舊資料夾」，就能讓 n8n 逐一讀取還沒加上 YAML Frontmatter 的舊筆記，交給 AI 補齊 `tags` 與 `summary` 後寫回原檔。但在執行大規模批次改寫舊金庫之前， **務必先完整備份整個 Obsidian 資料夾（或先做一次 Git Commit）** ，確認測試十篇沒問題再全量跑完。