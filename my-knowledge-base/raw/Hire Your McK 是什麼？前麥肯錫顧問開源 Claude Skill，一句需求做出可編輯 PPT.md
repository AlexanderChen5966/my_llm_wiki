---
title: "Hire Your McK 是什麼？前麥肯錫顧問開源 Claude Skill，一句需求做出可編輯 PPT"
source: "https://www.aiposthub.com/hire-your-mck-claude-skill-consulting-deck-guide-20261212/"
author:
  - "[[Philo]]"
published: 2026-12-14
created: 2026-12-14
description: "Hire Your McK 是前麥肯錫顧問開源的 Claude Skill，MIT 授權、GitHub 破千星，從一句簡報需求產出原生可編輯圖表的 PowerPoint，以及每頁一張工作表的 Excel 資料來源表。整理 Claude Code 與 Claude.ai 安裝步驟、三個檢查點流程、五種模式與中文使用限制。"
tags:
  - "clippings"
status: "inbox"
---
主管丟來一句「下週董事會要一份簡報，講我們該不該做這個新市場」，接下來兩天你在找資料、湊圖表、改標題之間來回。AI 簡報工具能幫你排版，卻常常交出一份好看但邏輯鬆散、數字查不到出處的投影片，被主管問一句「這個數字哪來的」就卡住。

Hire Your McK 想解的就是這兩個痛點。它是一位前麥肯錫顧問開源的 Claude Skill，從你的研究資料或一句決策需求出發，產出兩個檔案：一份圖表可直接編輯的 PowerPoint，以及一份每頁一張工作表、逐筆記錄數值與出處的 Excel 來源表。

需要常做簡報的上班族、PM、顧問與研究人員最該留意。專案在 X 上引發大量討論，依 GitHub API 在 2026 年 12 月 12 日查詢，已有約 1,160 顆星、167 個 fork，採 MIT 授權。要先講清楚的是，README 明確聲明它與 McKinsey & Company 沒有隸屬或背書關係，「McKinsey-style」只是指一種投影片寫作風格。換句話說，這是作者個人的開源專案，不是麥肯錫官方工具，與麥肯錫公司無關。

## Hire Your McK 是什麼：先有答案，再做投影片

README 的定位很直接：多數 AI 簡報工具從版面開始，這個 skill 從顧問團隊的起點開始，也就是答案。它要求每份簡報有一個核心論點，執行摘要的每一點會變成一個章節，每張投影片都有一句「行動標題」，投影片的內容則負責證明這句標題。

作者把這個原則寫成可以檢查的規則。最重要的一條是：標題要說出含意，而不是複述圖表。以 README 的例子來說，「各規模企業的 AI 採用率」只是標籤，「1 至 4 人企業採用率 24.3%、250 人以上 43.6%」只是讀圖，合格的標題要寫成「小企業的 AI 採用率約只有大企業的一半，所以多數客戶還沒導入」。

這樣做的好處是，主管只讀每頁標題，就能看懂整份簡報的論證。對常被要求「重點先講」的台灣職場來說，這種寫法本身就值得學，就算你不用這個工具，也可以拿它的標題規則檢查自己的簡報。

| 專案項目 | 資料（2026-12-12 查詢 GitHub） |
| --- | --- |
| GitHub 星數 | 約 1,160 顆 |
| Fork 數 | 167 個 |
| 授權 | MIT |
| 建立日期 | 2026 年 11 月 6 日 |
| 最新版本 | v1.4.0，2026 年 11 月 27 日發布 |
| 最近一次推送 | 2026 年 11 月 30 日 |

## 兩個檔案：可編輯的簡報與逐頁來源表

Hire Your McK 交出的第一個檔案是 PowerPoint。README 強調圖表與文字框都是原生物件，不是貼上去的圖片，在 PowerPoint 裡改圖表資料，圖表就會重畫。這對需要反覆修改的簡報很關鍵，因為主管改一個數字，你不必回頭重新生成整份檔案。

第二個檔案是 `<簡報名>-sources.xlsx`，這是它和一般 AI 簡報工具最大的差別。skill 會逐頁研究資料，先看你提供的檔案，再上網搜尋，並把每個數字的來源整理進這份 Excel。找不到來源的數字，投影片上會顯示問號，並說明需要什麼資料。

![Hire Your McK 簡報上的數字可以對回來源工作表的那一列](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai100-100-img1-1.png)

投影片上的 5.9% 可以在來源表裡找到對應的那一列（圖片來源：brianlee0113/hire-your-mck GitHub）

| 工作表 | 內容 |
| --- | --- |
| Index | 每張投影片、標題，以及該頁有多少數字有來源 |
| p3、p4 等每頁一張 | 數值、單位、期間、來源、網址、原文摘錄、在來源中的位置、存取日期、在投影片上的位置 |
| Calculations | 所有計算出來的數字，以即時 Excel 公式連到來源儲存格，並列出假設 |
| Sources | 整份簡報用到的所有來源，含發布者、網址與日期 |

計算數字的處理特別細。像比例、差距、倍數這類算出來的數字，會列出輸入值，並寫成連到那些儲存格的 Excel 公式，你可以稽核，也可以改輸入值看結果。由多個輸入組成的估算，還會另做一張備用投影片，列出每個驅動因子的數值、依據與高低範圍，旁邊配一張龍捲風圖。

## 怎麼安裝：Claude Code 與 Claude.ai 兩條路

在 Claude Code 裡安裝只要一行指令：`claude plugin install hire-your-mck --marketplace brianlee0113/hire-your-mck`，裝完重新啟動 Claude Code 讓它載入 skill。也可以直接請 Claude Code「Install github.com/brianlee0113/hire-your-mck」。在對話中則可以用 `/plugin marketplace add brianlee0113/hire-your-mck`，再 `/plugin install hire-your-mck@hire-your-mck`。

Claude.ai 網頁版的做法是到 GitHub Releases 下載 `hire-your-mck.zip`，再上傳成 skill。README 寫的路徑是 Customize → Skills → Upload a skill；Anthropic 說明文件則指出，新版介面可從側邊欄的 Plugins 點 Add、選擇 Upload plugin，側邊欄仍看得到 Customize 的帳號則從 Customize → Skills 上傳。

最容易漏掉的一步是程式碼執行。這個 skill 要跑 Python 才能產生檔案，所以 Claude.ai 必須在 Settings → Capabilities 開啟程式碼執行與檔案建立功能。Anthropic 說明文件列出 Free、Pro、Max、Ultra、Team 與 Enterprise 方案都能使用 Skills；Team 與 Enterprise 由管理員在組織設定控管。

| 使用環境 | 安裝方式 | 注意事項 |
| --- | --- | --- |
| Claude Code | `claude plugin install hire-your-mck --marketplace brianlee0113/hire-your-mck` | 裝完重新啟動 |
| Claude Code 對話中 | `/plugin marketplace add`，再 `/plugin install` | 同上 |
| Claude.ai | 下載 `hire-your-mck.zip` 上傳為 skill | 需開啟程式碼執行 |
| 其他代理工具 | `npx skills add brianlee0113/hire-your-mck` | 作者說明以 Claude 開發與測試 |

相依套件是 python-pptx、openpyxl、jsonschema 與 pillow，第一次執行時若缺少會自動安裝。想自己修改的人也可以 clone 原始碼，用 `python tools/build_skill.py` 重新打包。

延伸閱讀： [Claude in Excel 與 PowerPoint 原生側邊欄實戰！跨工作表抓異常、套用母片品牌色自動產出簡報教學](https://www.aiposthub.com/claude-in-excel-powerpoint-native-sidebar-tutorial-20261210/)

## 使用流程：三個檢查點，故事線先核可才找資料

Hire Your McK 把流程設計成一次顧問專案。你扮演合夥人，skill 負責中間的工作，並在三個檢查點停下來問你，而且每個檢查點都是選擇題，不會丟給你一張空白頁。

第一個檢查點確認受眾、決策、可用素材與視覺風格。接著 skill 寫出核心論點、執行摘要、每頁行動標題與投影片類型。第二個檢查點請你核可故事線。核可之後才開始找資料、為每個數字找來源、計算其餘數字。第三個檢查點請你補足資料缺口，最後依規則做品質檢查並修正，交出簡報與來源表。

README 解釋了故事線先核可的原因：這是改故事成本最低的時刻，也是顧問團隊的工作順序。實務上，這能避免花了一小時找資料，才發現主管要的根本是另一個問題。

在 Claude Code 裡用 `/hire-your-mck` 開頭下指令，例如請它為「執行長要決定是否對小企業客戶推出 AI 方案」做一份簡報，並用公開資料建構。在 Claude.ai 沒有斜線指令，直接寫同樣的需求，skill 會自動接手。

README 首頁的所有投影片都來自同一個示範案例：一家虛構公司 Cobalt Ledger 要決定是否為小企業客戶推出 AI 服務，資料全部取自公開來源，包括美國人口普查局、聯準會、史丹佛商學院與企業新聞稿。第一次使用的人可以照這個題目試跑一次，對照 README 的成品，就能知道自己的設定有沒有問題。

如果你已經用 Claude 做過一份簡報，也可以把它交給編譯模式重做。README 展示了同一張投影片的前後對比：左邊是 Claude 自己做的版本，右邊是 skill 編譯後的版本，數字與結論相同，但改用圖表與一個大數字呈現，閱讀負擔明顯降低。原始分析仍是唯一依據，與原始算式矛盾的地方會被標出來交給你判斷，不會被悄悄改掉。

找不到數字時，skill 不會亂猜。它會問你要怎麼處理：採用它建議的數值與依據、上傳資料，或擴大搜尋。只有在最後手段時，投影片才會保留問號，並貼上「ILLUSTRATIVE — DATA NEEDED」的標記。

## 五種模式與自動檢查：從單頁到 30 頁以上深度簡報

README 列出五種用法。如果你沒有指定，skill 會依需求推薦，例如給執行長或董事會、背後有多個待解問題的決策，會建議深度簡報。

| 模式 | 你提供 | 你會拿到 |
| --- | --- | --- |
| 編譯／改版 | 已完成的分析：備忘錄、草稿簡報或 Claude 先前做的簡報 | 同樣數字與結論的新格式簡報，無法追溯的地方會被標出 |
| 完整簡報 | 研究資料、檔案或「上網搜尋」 | 每頁都填滿、每個數字有來源 |
| 深度簡報 | 要解決的決策與研究資料 | 七步驟問題解決流程，含你核可的議題樹，README 標示 30 到 60 頁 |
| 只做故事線 | 決策與幾行背景 | 每頁真實圖表但數值為問號，列出要找的資料 |
| 單頁 | 一個訊息或一頁的研究 | 一張完成的投影片 |

「只做故事線」在顧問業叫 ghost deck，很適合專案初期先和主管對齊方向，之後同一份規格補上資料就變成完整簡報。README 附了一份 44 頁的深度簡報範例規格。視覺上有 30 種以上投影片類型與七套主題，作者強調設計是自己做的，沒有使用任何公司的範本、顏色或字型。

每份簡報在渲染前都會經過檢查器。它會擋下標題裡的數字在投影片上找不到、側欄重複圖表內容、計算公式無法重算、估算沒有依據、標題超過 25 個英文單字，或標題說「四個做法」但頁面數量不符。渲染器還會用真實字型量測文字框，標出會溢出或必須縮到 12 點以下才放得下的文字。

![Hire Your McK 範例簡報的六張投影片](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai100-100-img2.png)

範例簡報中的六種投影片類型（圖片來源：brianlee0113/hire-your-mck GitHub）

這些規則的來源有三個：作者多年擔任麥肯錫顧問的經驗，衝突時以此為準；從 203 份公開麥肯錫簡報、共 3,257 頁統計出的規律，例如標題長度與投影片類型的出現頻率；以及 Minto 金字塔原理、Zelazny 圖表選擇與 MECE 等顧問常識。README 特別說明只用政府會議資料與研討會等公開簡報，專案只保存連結與抽象規則，不保存簡報本身。

延伸閱讀： [Presenton 是什麼？GitHub 破 1.2 萬星開源 AI 簡報生成器：支援 Ollama 本地模型與匯出可編輯 PPTX、PDF](https://www.aiposthub.com/presenton-12k-stars-open-source-ai-slides-20261208/)

## 適合誰、不適合誰：中文簡報與公司資料要先想清楚

最適合的是需要「有論證、有出處」簡報的人：要向主管或客戶提案的 PM、做產業研究的分析師、準備董事會報告的經營企劃，以及想學顧問式簡報寫法的學生。如果你已經有一份分析報告，編譯模式能把它轉成標準格式，又不會改動你的數字與結論。

中文使用要保守看待。README 沒有提到中文或其他語言的支援，範例全是英文，標題長度規則也是以英文字數計算。用繁體中文下需求時，標題長度檢查與字型量測的表現如何，官方尚未說明，建議先用單頁模式試一張，確認排版與字型都正常，再做整份簡報。

公司資料的處理也要先想好。這個 skill 會讀你上傳的檔案，也會上網搜尋，所有內容都經過 Claude 處理。涉及營收、客戶名單或未公開策略的資料，請先確認公司是否允許放進 Claude，Team 與 Enterprise 方案的管理員也可能已經限制 skill 的使用。

| 適合 | 不適合 |
| --- | --- |
| 需要每個數字都能追溯來源的提案與報告 | 只想快速做一份好看的活動海報式簡報 |
| 已有分析、想轉成顧問式結構 | 公司禁止把內部資料放進雲端 AI |
| 想先和主管對齊故事線再做內容 | 需要大量繁體中文排版且無法先測試 |
| 會用 Claude Code 或 Claude.ai 付費方案 | 沒有開啟程式碼執行權限的環境 |

最後是費用與更新。skill 本身免費、MIT 授權，但會消耗你 Claude 方案的用量，深度簡報因為要大量搜尋與計算，用量會明顯高於一般對話。更新方面，v1.4.0 的發布說明寫明 Claude Code 可以用 `claude plugin marketplace update hire-your-mck` 再更新外掛，Claude.ai 則要重新上傳新版 zip 取代舊版。

延伸閱讀： [GenOffice 是什麼？Genspark 免費開源 AI Office 改 Word、Excel、PPT](https://www.aiposthub.com/genoffice-open-source-ai-office-suite-word-excel-ppt-pdf-20261210/)

## 常見問題（FAQ）

### Q1：Hire Your McK 是什麼？是麥肯錫官方工具嗎？

Hire Your McK 是一位前麥肯錫顧問在 GitHub 開源的 Claude Skill，可以從研究資料或一句決策需求產出顧問風格的 PowerPoint 與 Excel 來源表。README 明確聲明它與 McKinsey & Company 沒有隸屬或背書關係。

### Q2：Hire Your McK 怎麼安裝到 Claude？

Claude Code 用 `claude plugin install hire-your-mck --marketplace brianlee0113/hire-your-mck` 安裝後重新啟動。Claude.ai 則下載 `hire-your-mck.zip` 上傳成 skill，並在 Settings → Capabilities 開啟程式碼執行。

### Q3：Hire Your McK 做出來的 PPT 可以編輯嗎？

可以。README 寫明圖表與文字框都是 PowerPoint 原生物件，修改圖表資料後圖表會重畫，不是貼上的圖片。另外附的 Excel 來源表也能讓你追溯並修改每個數字。

### Q4：Hire Your McK 要付費嗎？

專案本身採 MIT 授權免費使用，但執行時會消耗你 Claude 方案的用量。Anthropic 說明文件列出 Free、Pro、Max、Ultra、Team 與 Enterprise 方案都能使用 Skills，實際用量依簡報長度與搜尋量而定。

### Q5：Hire Your McK 支援繁體中文簡報嗎？

README 沒有提到中文支援，範例都是英文，標題規則也以英文字數計算。建議先用單頁模式以繁體中文測試一張，確認字型與排版正常再做整份簡報。

### Q6：找不到資料時，Hire Your McK 會自己編數字嗎？

依 README 說明不會。找不到來源時，它會請你選擇採用建議值與依據、上傳資料或擴大搜尋；最後才會在投影片保留問號與「資料待補」標記，提醒你這是示意數字。