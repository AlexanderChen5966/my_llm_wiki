---
title: "OpenUI 是什麼？生成式 UI 開放標準一週增 6 千星，AI 直接串流出圖表與表單"
source: "https://www.aiposthub.com/openui-generative-ui-open-standard-guide-20261210/"
author:
  - "[[Philo]]"
published: 2026-12-10
created: 2026-12-11
description: "OpenUI 是 Thesys 開源的生成式 UI 框架，MIT 授權、GitHub 一週增加 6,157 星。它用串流優先的 OpenUI Lang 讓 AI 回覆直接變成圖表、表單與表格，支援 React、Vue、SwiftUI 與 Slack、Teams 訊息。整理原理、安裝步驟、token 用量與適用情境。"
tags:
  - "clippings"
status: "inbox"
---
請 AI 助理比較三家雲端方案的價格，多半會得到一大段文字，頂多加一張 Markdown 表格。想要可以排序的表格、能切換月繳年繳的價格卡，或是填完就能送出的報名表單，工程師還得自己把模型的文字回覆再轉成介面元件。

OpenUI 想把這一步省掉。它是一套開源的生成式 UI 框架，讓模型直接輸出一種精簡、能邊產生邊渲染的介面描述語言，前端收到後即時畫出圖表、表單、表格與版面。官方把它定位為「生成式 UI 的開放標準」，背後的開發商是 Thesys。

這個專案本週登上 GitHub Trending 週榜，一週增加約 6,157 顆星，截至 2026 年 12 月 10 日總計約 22,300 星、1,739 個 fork，採 MIT 授權。12 月 9 日發布的 `@openuidev/server` 0.8.0 版，新增透過官方閘道搜尋網頁與圖片的工具。

正在做 AI 客服、內部數據助理或 Slack 機器人的前端與全端工程師，最需要關心這個趨勢。產品經理也該了解，因為它會改變 AI 功能的設計方式：回答不再只能是一段文字，而是一個使用者可以直接點、直接填的畫面。

## OpenUI 是什麼：讓模型回覆變成可互動的介面

OpenUI 的核心是 OpenUI Lang，一種專為模型產生介面設計的精簡語言。你先定義允許模型使用的元件庫，OpenUI 依此自動產生系統提示詞，模型輸出 OpenUI Lang，前端渲染器在 token 陸續送達時就逐步畫出畫面，不必等整段回覆完成。

官方列出的運作流程分成五步：定義或沿用元件庫、由元件庫產生系統提示詞、把提示詞送給模型、把 OpenUI Lang 串流回客戶端、用渲染器逐步呈現。重點在第一步，模型只能使用你註冊過的元件，輸出範圍因此受到控制。

![工具呼叫迴圈與生成式 UI 的差異示意圖](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai100-24-img1.png)

左邊是傳統工具呼叫迴圈，每次互動都要經過模型；右邊是生成式 UI，模型只產生一次介面規格，之後的互動由渲染器直接處理（圖片來源：OpenUI 官方部落格）

這張官方示意圖說明了生成式 UI 的另一個好處。傳統做法裡，使用者每換一次篩選條件，資料都要變成 token 再經過模型一次；改成生成式 UI 後，模型只需要產生一次介面規格，之後使用者的互動由渲染器直接和資料庫溝通，不再消耗模型 token。

官方 README 也特別聲明，OpenUI 沒有任何官方加密貨幣、代幣或幣種，任何使用 OpenUI 名稱的資產都與專案無關。熱門開源專案常被冒名發幣，看到相關投資訊息時請直接略過。

## 支援哪些平台：網頁、手機到 Slack 訊息

OpenUI 的核心不綁定任何前端框架，官方提供 React、Vue、Svelte、Angular、SwiftUI 與 Jetpack Compose 的執行環境。React 版本另外附有內建元件庫與現成的聊天介面，是目前上手最快的路徑。

| 套件 | 適合誰 | 用途 |
| --- | --- | --- |
| `@openuidev/react-lang` | React 開發者 | 定義元件庫、產生提示詞、渲染串流輸出 |
| `@openuidev/react-ui` | 想最快做出完整聊天介面 | 預製聊天版面與兩套內建元件庫 |
| `@openuidev/vue-lang`、`svelte-lang`、`angular-lang` | 非 React 前端團隊 | 各框架的綁定與渲染 |
| `@openuidev/channels` | 聊天機器人開發者 | 把輸出轉成 Slack、Teams、Discord 等原生互動訊息 |
| `@openuidev/langchain` | LangChain、LangGraph 使用者 | 代理串流整合 |
| `openui-server`（Python） | Python 後端 | 伺服器工具的 Python 版，透過 PyPI 安裝 |

`@openuidev/channels` 是很多團隊會感興趣的部分。它會把同一份 OpenUI Lang 編譯成 Slack Block Kit、Teams Adaptive Cards、Discord Components V2、Telegram 豐富訊息與 WhatsApp 互動訊息，使用者點擊後訊息會原地更新，不必另外開網頁。

對台灣讀者來說，要注意官方清單目前沒有 LINE。若你的客服或內部通知主要走 LINE，暫時無法直接套用這個套件，可以先在網頁或 App 端導入，聊天平台部分再觀察後續支援。

延伸閱讀： [assistant-ui 是什麼？GitHub 破萬星開源 React AI 對話介面框架教學：10 分鐘打造支援串流、工具呼叫與人機協作的 ChatGPT 級前端](https://www.aiposthub.com/assistant-ui-react-ai-chat-framework-guide-20261129/)

## 為什麼不用 JSON：token 用量少約一半

很多生成式 UI 方案讓模型輸出 JSON 描述介面，但 JSON 的括號、引號與欄位名稱都會消耗 token，也不利於邊產生邊渲染。OpenUI 官方用 tiktoken 的 GPT-5 編碼器，在七種介面情境下比較 OpenUI Lang 與兩種 JSON 串流格式。

| 情境 | Vercel JSON-Render | Thesys C1 JSON | OpenUI Lang |
| --- | --- | --- | --- |
| 簡單表格 | 340 | 357 | 148 |
| 圖表含資料 | 520 | 516 | 231 |
| 聯絡表單 | 893 | 849 | 294 |
| 儀表板 | 2,247 | 2,261 | 1,226 |
| 價格頁 | 2,487 | 2,379 | 1,195 |
| 七種情境總計（含表中未列的設定面板與商品頁） | 10,180 | 9,948 | 4,800 |

總計來看，OpenUI Lang 比 Vercel JSON-Render 少 52.8%，比 Thesys 自家的 C1 JSON 少 51.7%；單一情境最多少 67%，出現在聯絡表單。token 少，代表模型費用更低，也代表畫面能更快開始出現。

官方在比較表中另外估算，以每秒 60 個 token 的速度計算，OpenUI 產生同樣介面約需 4.9 秒，Vercel json-render 與 Google A2UI 約 14.2 秒，CopilotKit OpenGenUI 約 20 秒。這些數字都是專案方自行測量，完整方法放在儲存庫的 benchmarks 資料夾，導入前可以用自己的元件與模型重跑一次。

## 怎麼開始：一行指令建立範例專案

官方最快的上手方式是用 CLI 建立專案。在終端機執行 `npx @openuidev/cli@latest create --name genui-chat-app`，會產生一個以 Next.js 為基礎、已整合串流、內建元件與 OpenUI Lang 的完整範例，不必自己從頭接線。

| 步驟 | 指令 | 說明 |
| --- | --- | --- |
| 1\. 建立專案 | `npx @openuidev/cli@latest create` | 不需要帳號或金鑰就能建立 |
| 2\. 選後端框架 | `--backend-framework` | 預設 LangGraph，也可選 Vercel AI SDK 或 Vercel Eve |
| 3\. 取得金鑰 | `npx @openuidev/cli@latest generate-api-key` | 登入 Thesys，把 OpenUI Cloud 金鑰寫入 `.env` |
| 4\. 啟動開發 | 互動流程最後自動啟動開發伺服器 | 開啟終端機顯示的本機網址，請它產生比較表或表單 |
| 5\. 選用部署 | `npx @openuidev/cli@latest deploy` | 部署成 Vercel 預覽網址 |

CLI 說明文件寫得很清楚，建立專案本身不需要帳號或 API 金鑰。在互動流程最後一步，它會請你按任意鍵登入 Thesys、把金鑰寫進 `.env`；按 Esc 可以略過，之後再用 `generate-api-key` 補上。若環境變數裡已經有 `THESYS_API_KEY`，就會跳過登入。

要留意的是，範例專案預設串接 Thesys 的雲端服務，OpenUI Cloud 的計價方式 README 沒有列出，請以官網為準。框架本身是 MIT 授權，元件庫、提示詞產生器與渲染器都可以搭配你自己的模型與後端使用，CLI 也支援用 `--no-telemetry` 或 `DO_NOT_TRACK=1` 關閉使用統計。

延伸閱讀： [GitHub 破 2.8 萬星！Vercel AI SDK 是什麼？Next.js 與 TypeScript 串接 OpenAI、Claude 與 Gemini 完整實戰](https://www.aiposthub.com/vercel-ai-sdk-28k-stars-nextjs-typescript-guide-20261208/)

不是網頁團隊也能接。iOS 與 macOS 的 SwiftUI 專案可以透過 Swift Package Manager 加入 OpenUI 套件，Android 的 Jetpack Compose 專案則用官方 Gradle 外掛，README 範例標示的版本都是 1.3.0。後端用 Python 的團隊，執行 `pip install openui-server` 就能取得與 JavaScript 版同步發布的伺服器工具。

元件的規格要事先寫清楚。官方建議用 Zod schema 定義每個元件的屬性與結構，模型輸出時只能使用這些欄位，前端拿到的資料型別也比較可預期。對已經有設計系統的公司，這一步等於把現有元件的使用規則翻譯給模型看。

## server 0.8.0 新增什麼：網頁與圖片搜尋工具

12 月 9 日發布的 `@openuidev/server` 0.8.0 只有一項次要更新，但對做 AI 助理的人很實用：新增 `openui.search`，透過 OpenUI 閘道提供網頁搜尋與圖片搜尋，另外附上 `search.tools()`，直接產生 `web_search` 與 `image_search` 兩個工具給你的代理使用。

這代表模型在產生介面前，可以先上網找資料或圖片，再把結果填進表格、卡片或圖庫元件。例如使用者詢問某款筆電的規格比較，代理可以先搜尋，再直接輸出一張含圖片的比較表，而不是只回一段文字摘要。

因為搜尋功能走的是 Thesys 的閘道，使用前要先確認公司對外部服務傳送查詢內容的規範。對資料敏感度高的內部系統，可以只使用框架的渲染與元件功能，搜尋改接自家已審核的資料來源。

![OpenUI 官方部落格的生成式 UI 分層示意圖](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai100-24-img2.png)

官方把生成式 UI 分成產生層與傳輸層：代理可以輸出靜態、宣告式或開放式介面，再透過自家前端或 MCP Apps 等宿主呈現（圖片來源：OpenUI 官方部落格）

## 三種常見情境：生成式 UI 能怎麼用

第一種是內部數據助理。業務主管在聊天框問「上個月各區域的訂單數」，傳統做法是模型回一段數字摘要；改用 OpenUI 後，模型可以輸出一張長條圖加上一張可排序的明細表，主管直接在畫面上切換區域或月份，後續互動不必每次再問模型。

第二種是客服與報名流程。使用者說想預約維修或報名課程，模型不必一問一答慢慢收集姓名、電話與時段，而是直接產生一張只含必要欄位的表單。因為元件由你事先定義，欄位驗證、送出按鈕與後端串接都在你的掌控中，模型只負責決定什麼時候該出現這張表單。

第三種是團隊聊天機器人。工程團隊在 Slack 或 Teams 裡問部署狀態，機器人回傳的是一張有按鈕的互動卡片，可以直接按下重新部署或查看紀錄，卡片也會隨點擊原地更新。這類情境過去要分別為各平台寫訊息格式，現在可以共用同一份 OpenUI Lang 輸出。

| 情境 | 適合的元件 | 導入時要注意 |
| --- | --- | --- |
| 內部數據助理 | 圖表、可排序表格 | 資料權限仍由後端控管，不要讓模型決定誰能看 |
| 客服與報名 | 表單、確認卡片 | 送出動作要有伺服器端驗證 |
| 團隊聊天機器人 | 互動訊息卡片 | 先確認各平台的權限與審核流程 |

三種情境有一個共同原則：讓模型負責「選擇要呈現哪個元件、填入哪些內容」，把資料權限、驗證與真正會改變系統狀態的動作留在你自己寫的程式裡。這樣即使模型判斷失誤，最壞的情況也只是畫面不夠理想，而不是送出錯誤資料。

## 和其他方案怎麼比、適合誰

README 把 OpenUI 與 Vercel 的 json-render、Google 的 A2UI、CopilotKit 的 OpenGenUI 做了比較。依官方整理，OpenUI 的 token 用量最低、內建資料抓取與聊天介面，支援網頁、iOS、Android、聊天平台與電子郵件；json-render 支援的輸出形式較多元，A2UI 則只能使用自訂元件。

| 面向 | OpenUI（官方整理） | 選擇時要想的問題 |
| --- | --- | --- |
| 授權 | MIT，可商用 | 公司是否接受依賴新創維護的框架 |
| 前端框架 | React、Vue、Svelte、Angular、SwiftUI、Compose | 現有技術棧是否在支援清單內 |
| 聊天平台 | Slack、Teams、Discord、Telegram、WhatsApp | 主要客群是否在 LINE 上 |
| 雲端依賴 | 範例預設串接 Thesys 服務 | 能否自行接模型與後端 |
| 與 A2UI 相容 | 提供 `@openuidev/a2ui` 客戶端 | 是否需要跨廠商協定 |

最適合 OpenUI 的，是已經有 AI 聊天功能、想把文字回覆升級成可互動介面的產品團隊，以及要做 Slack、Teams 內部機器人的工程師。前端已經用 React 的團隊上手最快，內建元件庫可以直接拿來做原型。

不適合的情境也很明確。只需要模型回答純文字的應用，導入生成式 UI 反而增加複雜度；介面設計規範極嚴格、每個畫面都要設計師逐一審核的產品，也不適合讓模型即時決定版面。比較穩妥的做法，是先從資料查詢結果的表格與圖表這類低風險元件開始。

給使用 Claude Code、Codex 或 Cursor 的開發者一個小提醒，官方另外維護 OpenUI 的代理技能，可以用 `npx skills add thesysdev/skills --skill openui` 安裝，讓寫程式代理協助設計元件庫、撰寫 OpenUI Lang 與除錯模型輸出。

延伸閱讀： [v0 by Vercel 免寫前端實戰：把截圖或手繪草稿一鍵轉成可直接上線的 React 元件](https://www.aiposthub.com/v0-by-vercel-nextjs-ui-component-guide/)

## 常見問題（FAQ）

### Q1：OpenUI 和 v0 這類 AI 生成前端工具有什麼不同？

v0 這類工具是在開發階段幫工程師產生元件程式碼；OpenUI 則是在產品執行時，讓模型依使用者的提問即時產生介面，而且只能使用你事先註冊的元件。兩者解決的是不同階段的問題。

### Q2：OpenUI 免費嗎？可以商用嗎？

框架採 MIT 授權，可免費使用與商用。範例專案預設串接 Thesys 的 OpenUI Cloud，該服務的計價 README 沒有列出，請以官網為準；你也可以自行搭配其他模型與後端。

### Q3：一定要用 React 嗎？

不一定。官方提供 React、Vue、Svelte、Angular、SwiftUI 與 Jetpack Compose 的執行環境，Python 後端也有 `openui-server`。不過內建元件庫與現成聊天介面目前以 React 最完整。

### Q4：可以用在 LINE 機器人嗎？

官方 `@openuidev/channels` 目前支援 Slack、Microsoft Teams、Discord、Telegram 與 WhatsApp，清單中沒有 LINE。以 LINE 為主要管道的台灣團隊，暫時需要自行轉換或等待後續支援。

### Q5：OpenUI 有發行代幣嗎？

沒有。官方 README 明確聲明 OpenUI 沒有任何官方加密貨幣、代幣或幣種，使用 OpenUI 名稱的資產都與專案無關，也未獲維護者背書。

### Q6：token 真的能省一半嗎？

官方用 GPT-5 編碼器測七種情境，OpenUI Lang 總計比兩種 JSON 格式少約 52%，單一情境最多少 67%。這是專案方自測數據，實際節省幅度會隨元件設計與模型而不同，建議用自己的案例重測。