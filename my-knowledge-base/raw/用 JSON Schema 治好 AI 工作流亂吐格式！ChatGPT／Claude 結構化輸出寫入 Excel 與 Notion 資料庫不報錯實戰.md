---
title: "用 JSON Schema 治好 AI 工作流亂吐格式！ChatGPT／Claude 結構化輸出寫入 Excel 與 Notion 資料庫不報錯實戰"
source: "https://www.aiposthub.com/json-schema-structured-outputs-excel-notion-workflow-20261210/"
author:
  - "[[Philo]]"
published: 2026-12-10
created: 2026-12-11
description: "在自動化串接中，LLM 回傳多一個引號就會讓整條流程報錯中斷。本文示範如何利用 OpenAI 與 Anthropic 的 JSON Schema 嚴格結構化輸出，搭配欄位驗證與 Notion／Excel 寫入設定，讓 AI 工作流穩定度大幅提升。"
tags:
  - "clippings"
status: "inbox"
---
週五下午五點，你好不容易串好一條自動整理客訴信件寫進 Notion 資料庫的自動化流程，剛準備關電腦下班，系統突然跳出一連串紅字報錯：`JSONDecodeError: Expecting value: line 1 column 1`。

點開執行紀錄一看，原來 ChatGPT 雖然乖乖整理好了內容，卻在 JSON 前面多回了一句客氣話「好的，以下是為您整理的結果：」，還貼心地用 Markdown 的三個反引號包起來。

就為了這多出來的十幾個字元，你的程式解析失敗、Excel 欄位寫入錯位，整批五十封待處理的訂單資料全部卡在半路。

許多人在寫 Prompt 時習慣用全大寫英文吼叫「MUST RETURN PURE JSON ONLY, NO MARKDOWN」，甚至加上「做不到就扣錢」，結果跑一百次還是有三五次會失控。

其實問題根本不在提示詞不夠兇，而是你把「格式保證」交給了機率生成的文字模型，而不是透過 API 原生的 **JSON Schema 結構化輸出（Structured Outputs）** 在底層解碼階段強制鎖死格式。

這篇文章帶你從零搞懂 JSON Schema 在自動化工作流中的真實威力，並附上可直接複製使用的 Schema 範本與 Excel／Notion 寫入避坑清單。

![用 JSON Schema 治好 AI 工作流亂吐格式！ChatGPT／Claude 結構化輸出寫入 Excel 與 Notion 資料庫不報錯實戰](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai-news-50-20261210-cover-45.jpg)

用 JSON Schema 治好 AI 工作流亂吐格式！Ch 官方視覺與技術參考（來源：https://platform.openai.com/docs/guides/structured-outputs）。

## 為什麼 Prompt 寫「只准回傳純 JSON」還是會一直報錯？

在沒有啟用原生結構化輸出之前，無論你把 System Prompt 寫得多嚴謹，傳統「JSON Mode」或純文字提示詞都存在三個致命漏洞：

1. **只保證「語法合法」，不保證「欄位齊全」** ：早期的 JSON Mode 頂多保證模型吐出來的字元可以通過 `JSON.parse()`，但完全不管裡面的 Key 叫什麼名字。今天欄位叫 `customer_name`，明天模型心情好可能自己改成 `clientName`，或是把數字 `1500` 吐成字串 `"NT$ 1,500"`，下游的 Excel 或 Notion 欄位照樣報錯。
2. **多餘的寒暄與 Markdown 包裹** ：未鎖定 Schema 時，模型在長對話或遇到模糊輸入時，極容易在 JSON 外圍加上 ` ```json ` 標記或解釋性文字，導致許多沒有先做正則表達式清洗的自動化節點直接崩潰。
3. **遺漏必填欄位或隨意自創分類標籤** ：當你要 AI 把文章分類成「財報、開源、硬體」三選一時，沒有嚴格 `enum` 約束的模型偶爾會自己發明「產業動態」或「其他類」，寫進 Notion 的 Select（單選）欄位時就會直接觸發 API 錯誤。

原生 **Structured Outputs（結構化輸出）** 解決這個問題的方式非常徹底：它不是靠「勸說」模型遵守格式，而是在推論引擎生成每一個 Token 的當下（Constrained Decoding），直接把不符合你這份 JSON Schema 語法的 Token 機率降為零。換句話說，模型在物理層面上就 **吐不出** 違法結構。

| 輸出控制方式 | 語法合法性保證 | 欄位名稱與型別保證 | 枚舉值（Enum）強制鎖定 | 適用場景建議 |
| --- | --- | --- | --- | --- |
| **純 Prompt 叮嚀** | 低（常夾帶廢話或 Markdown 符號） | 無（欄位名稱易漂移） | 無（常自創分類選項） | 僅限人工閱讀的聊天對話，嚴禁直接接資料庫 |
| **傳統 JSON Mode** | 高（保證可被 `JSON.parse`） | 中（須依賴範例提示，仍可能缺欄位） | 低 | 結構極度簡單且容許彈性欄位的草稿生成 |
| **JSON Schema 嚴格模式（Structured Outputs）** | **100% 保證** | **100% 保證（型別、必填與巢狀結構全鎖死）** | **100% 保證（只能從清單挑一）** | 寫入 Notion、Excel、Google Sheets、SQL 與企業 API |

延伸閱讀： [免寫程式用 ChatGPT／Claude 生出 Google Apps Script！每日定時抓 API 數據更新試算表完整教學](https://www.aiposthub.com/google-apps-script-ai-automation-daily-sync-20261209/)

## 一份不報錯的 JSON Schema 該長什麼樣子？四個核心規則

要把 ChatGPT（OpenAI API）或 Claude（Anthropic API）的結構化輸出接進工作流，並不需要背誦整份 JSON Schema 規範。你只需要掌握這四個寫死在 Schema 裡的黃金規則：

1. **頂層與每個物件都必須加上 `additionalProperties: false`** ：這是 OpenAI 與多數嚴格模式檢查器的強制要求，目的是明確告訴模型「除了我定義的欄位之外，絕對不准擅自新增任何未定義的 Key」。
2. **把所有欄位都放進 `required` 陣列** ：在嚴格模式下，所有在 `properties` 裡宣告的欄位都必須列入 `required`。如果你希望某個欄位在抓不到資料時可以留空，正確寫法不是把它移出 `required`，而是把它的 `type` 設為聯合型別 `["string", "null"]` 或 `["number", "null"]`。
3. **善用 `enum` 鎖死 Notion 標籤與狀態欄** ：只要目標系統（如 Notion 單選／多選屬性、Excel 固定狀態分類）只接受固定幾個選項，就一定要在 Schema 裡寫明 `"enum": ["高優先", "中優先", "低優先"]`，徹底杜絕大小寫或用詞不一致的問題。
4. **把欄位的業務邏輯寫進 `description`** ：模型雖然格式被鎖死了，但依然需要知道每個欄位該填什麼內容。把「日期一律轉為 YYYY-MM-DD 格式」、「金額只留純數字不含幣別符號」寫在對應欄位的 `description` 中，準確率會比寫在長篇 System Prompt 裡高得多。

下面這份範本可以直接拿來用在「每日發票與報帳信件自動解析寫入 Excel／Notion」流程中：

```json
{
  "name": "expense_extraction",
  "strict": true,
  "schema": {
    "type": "object",
    "properties": {
      "vendor_name": {
        "type": "string",
        "description": "開立發票或收據的廠商名稱，去除公司全銜中的贅字"
      },
      "invoice_date": {
        "type": ["string", "null"],
        "description": "交易日期，嚴格轉換為 YYYY-MM-DD 格式；若信中找不到則填 null"
      },
      "amount_twd": {
        "type": "number",
        "description": "新台幣總金額，僅填寫純數字，不可含逗號或貨幣符號"
      },
      "category": {
        "type": "string",
        "enum": ["雲端算力", "軟體訂閱", "硬體採購", "差旅交通", "其他雜支"],
        "description": "依據消費內容從五個固定分類中擇一歸類"
      },
      "requires_manual_review": {
        "type": "boolean",
        "description": "若金額超過 10000 或日期模糊不清則為 true，否則為 false"
      },
      "line_items": {
        "type": "array",
        "description": "明細項目清單",
        "items": {
          "type": "object",
          "properties": {
            "item_name": { "type": "string" },
            "quantity": { "type": "integer" }
          },
          "required": ["item_name", "quantity"],
          "additionalProperties": false
        }
      }
    },
    "required": [
      "vendor_name",
      "invoice_date",
      "amount_twd",
      "category",
      "requires_manual_review",
      "line_items"
    ],
    "additionalProperties": false
  }
}
```

## ChatGPT 與 Claude 在實務串接上的差異對照

雖然現在兩大主流模型都已經完整支援結構化輸出，但在 API 參數寫法與工作流節點設定上仍有細節差異，寫錯參數就會退回成不穩定的純文字模式：

| 平台／工具 | 啟用結構化輸出的正確設定位置 | 實務注意事項 |
| --- | --- | --- |
| **OpenAI API（GPT 系列）** | 在 `response_format` 傳入 `type: "json_schema"` 並設定 `strict: true` | 必須確保所有物件皆有 `additionalProperties: false` 且全部欄位在 `required` 內，首次請求該 Schema 會多出約 1–2 秒編譯快取時間，之後即為毫秒級。 |
| **Anthropic API（Claude 系列）** | 透過 `output_config` / `tool_use`（工具定義 `input_schema` 搭配強制 `tool_choice`）或原生 Structured Outputs 參數 | 若使用工具強制呼叫（Forced Tool Calling），建議同時將 `strict: true` 打開，並在收到回傳後直接讀取 `tool_use.input` 物件，不需再做字串解析。 |
| **n8n 工作流** | 在 AI Agent 或 Basic LLM Chain 節點下方掛載 **Structured Output Parser** | 建議把「Auto-Fix Format」開關一併打開當作第二道保險，若模型偶發超時或截斷，會自動修復語法而不讓整條流程中斷。 |
| **Google Apps Script（寫入 Sheets）** | 呼叫 API 後直接用 `JSON.parse(data)` 並搭配 `Array.isArray()` 檢查 | 即使上游保證格式正確，寫入試算表 `sheet.appendRow()` 前仍應檢查欄位數量是否對齊表頭，避免 `null` 值造成欄位左移。 |

延伸閱讀： [Excel Power Query × Copilot 免寫程式清理十萬列報表教學！自動合併多檔 CSV、修正格式與建立每週更新管線](https://www.aiposthub.com/excel-power-query-copilot-no-code-data-cleaning-20261208/)

## 寫入 Excel 與 Notion 資料庫最常踩的 4 個地雷

就算 AI 吐出了 100% 合法的 JSON，當資料準備寫進 Excel、Google Sheets 或 Notion API 時，還是常常在最後一哩路報錯。這四個地雷務必提前避開：

### 地雷一：Notion 對「空字串 ""」與「null」的極度敏感

當你把 JSON 裡的 `invoice_date` 送進 Notion 的 Date 屬性時，如果該筆資料沒有日期而你傳了空字串 `""`，Notion API 會直接回傳 `400 Validation Error` 拒絕整筆寫入。正確作法是在寫入節點中加上條件判斷：只有當欄位不為 `null` 且非空字串時，才送出 `date: { start: value }` 物件；若為 `null`，則直接省略該屬性或傳送 `date: null`。

### 地雷二：Rich Text 超過 2,000 字元上限

Notion 單一 Text 區塊或 Rich Text 屬性有嚴格的 **2,000 字元長度限制** 。如果你的 JSON Schema 裡有一個 `summary` 欄位，AI 有時候興致來了寫出 2,400 字的摘要，Notion 就會直接拒收。解法很簡單：在 Schema 的 `description` 註明「限制 300 字以內」，同時在程式或 n8n 表達式加上 `.slice(0, 1900)` 截斷保護，確保永遠不會撞牆。

### 地雷三：Excel／Google Sheets 的日期與前導零被自動吃掉

台灣企業的統一編號、手機號碼（如 `0912345678`）或產品料號常帶有前導零（Leading Zero）。如果在 JSON Schema 中誤設為 `"type": "integer"`，數字 `0912345678` 寫進試算表就會瞬間變成 `912345678`；同樣地，廠商名稱如果是 `"1-2"` 或 `"3/4"`，直接寫入 Excel 常會被自動轉成日期「1月2日」。因此凡是編號、電話與代碼，在 Schema 中一律要鎖定為 `"type": "string"`，並在寫入試算表時視需要加上單引號前綴或指定儲存格為純文字格式。

### 地雷四：把「推理思考」跟「最終格式」混在同一個欄位

當你讓模型直接照著僵硬的 JSON Schema 填表時，如果沒有給模型思考空間，分類或計算複雜帳目的準確率反而會下降。最佳實踐是在 Schema 的 **第一個欄位** 刻意設計一個 `"reasoning_step": { "type": "string", "description": "先簡述判斷依據與計算過程，再填寫後續欄位" }`。因為語言模型是從左到右依序生成的，把思考欄位放在最前面，等於讓模型先完成「思維鏈（Chain of Thought）」推理，再精準填寫後面的 `category` 與 `amount_twd`，這樣既能拿到滿分準確率，又不會破壞 JSON 結構。

## 上線前必做的三階段防呆驗證流程

要讓一條串接 LLM 的辦公自動化流程真正做到「跑一個月零報錯」，不能只靠模型端控制，建議在流程中加上這三道低成本防線：

1. **測試集邊界壓力測試** ：在正式接上公司信箱或 ERP 前，刻意餵給流程 5 份「極端爛資料」（例如完全空白的信件、亂碼附件、多國貨幣混雜的帳單、超過五千字的長文），觀察結構化輸出是否都能正確填入 `null` 與 `requires_manual_review: true`。
2. **下游寫入前加上二次型別檢查（Zod / Pydantic）** ：如果是用 Python 或 TypeScript 自寫腳本，接到 AI 回傳的 JSON 後，不要直接往資料庫塞，花五秒鐘經過 Pydantic 或 Zod 驗證一次數值範圍（例如金額不可為負數、日期不可晚於明年），把異常資料導向「人工待審區」而不是直接弄髒正式報表。
3. **建立失敗重試與死信通知（Dead-Letter Alert）** ：萬一遇到上游 API 限流（429）或網路瞬斷，務必在 n8n 或腳本中開啟指數退避重試（例如間隔 5 秒、15 秒重試 3 次）；若 3 次仍失敗，自動把原始資料與錯誤訊息發送一則通知到你的 Slack 或 LINE 群組，確保沒有任何一筆客戶訂單或發票悄無聲息地漏掉。

## 常見實戰場景：除了報帳發票，還有哪些工作流最適合用 Schema 鎖死？

只要牽涉到「非結構化文字進入，結構化欄位輸出」，JSON Schema 都能立刻把人工核對的時間壓到最低。在企業與個人日常中，還有三個高投資報酬率的應用場景：

- **業務開發與客服進件自動派單** ：把客戶寄來的長篇抱怨信或詢價信丟進結構化輸出模型，強制拆出 `urgency_level`（緊急／一般）、`product_line`（產品線 `enum` 鎖死）、`customer_email` 與 `suggested_owner`（對應負責業務），直接寫入企業工單系統並觸發通知，不會再發生因分類寫錯字而漏派單的狀況。
- **競品價格與法規異動監控** ：定時抓取競品官網或政府公告的純文字內容，透過 Schema 強制萃取出 `effective_date`（生效日）、`price_change_pct`（調幅百分比數字）與 `impact_summary`（百字內摘要），每天早上自動追加一行寫進 Google Sheets 追蹤表，方便主管直接拉圖表比對歷史趨勢。
- **履歷初篩與面試評分表生成** ：當人資收到數十份格式五花八門的 PDF 履歷時，先轉成純文字，再用定義好 `years_of_experience`（純數字）、`core_skills`（字串陣列）與 `match_score`（1 到 5 分整數）的 Schema 進行統一萃取，一鍵匯入 Notion 招募看板，徹底告別逐份手動建檔的苦差事。

## 常見問題（FAQ）

### Q1：啟用 JSON Schema 嚴格模式後，Token 費用會變貴嗎？

Schema 本身會被轉換並計入系統上下文中，因此第一次請求會多出幾百個 Input Token（通常視 Schema 複雜度而定），但在啟用 Prompt Caching 後成本微乎其微。更重要的是，嚴格模式省下了過去因格式錯誤而反覆重試、或是模型吐出一堆客套廢話所浪費的 Output Token，整體帳單反而更省且更穩定。

### Q2：我用的是免費版 ChatGPT 網頁版，不是 API，也可以用 JSON Schema 嗎？

網頁版介面沒有提供開發者級別的 `response_format` 硬性約束參數，因此無法 100% 物理鎖死格式。不過在網頁版中，你依然可以把寫好的 JSON Schema 貼進對話框或 Custom GPT 指令裡，明確要求它「嚴格依照此 Schema 填寫並放進單一程式碼區塊方便複製」，準確率還是會比口頭描述高出許多。

### Q3：地端跑 Ollama 本地小模型（例如 8B 或 14B）也能用 JSON Schema 結構化輸出嗎？

可以，Ollama 原生支援 `format` 參數直接傳入 JSON Schema 物件（底層透過 llama.cpp 的 GBNF 語法約束實現）。對於 7B–14B 這類小參數模型來說，啟用原生 JSON Schema 約束的效果甚至比雲端大模型更明顯，能大幅減少小模型胡言亂語或忘記閉合括號的機率。

### Q4：如果 Notion 資料庫有很多「關聯（Relation）」欄位，AI 也能直接填寫嗎？

Notion 的 Relation 欄位不接受文章標題字串，它必須傳入目標頁面的 **32 碼 Page UUID** 。AI 模型本身不可能憑空猜出你 Notion 資料庫裡的 UUID，因此正確作法是讓 AI 在 JSON Schema 裡先用 `enum` 輸出標準化的專案名稱，接著在 n8n 或程式中用一張對照表（Lookup Table）把專案名稱轉成對應的 Notion Page ID 後再送出寫入請求。

### Q5：Schema 寫太複雜（例如巢狀五層以上）會不會讓模型當掉或報錯？

會。各家 API 對 JSON Schema 嚴格模式都有嵌套深度與總屬性數量的上限（例如部分模型限制物件屬性總數不超過 100 個、巢狀不超過 5 層）。在辦公自動化實務中，建議把輸出結構保持扁平（最多兩層：主表資訊 ＋ 一層明細陣列），不僅 API 編譯速度快，寫入 Excel 或關聯式資料庫時也最容易對應欄位。