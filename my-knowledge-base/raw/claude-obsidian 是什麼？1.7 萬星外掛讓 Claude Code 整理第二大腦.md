---
title: "claude-obsidian 是什麼？1.7 萬星外掛讓 Claude Code 整理第二大腦"
source: "https://www.aiposthub.com/claude-obsidian-ai-second-brain-claude-code-plugin-guide-20261212/"
author:
  - "[[Philo]]"
published: 2026-12-13
created: 2026-12-16
description: "claude-obsidian 是 GitHub 1.7 萬星、MIT 授權的免費開源外掛，依 Karpathy LLM Wiki 模式，讓 Claude Code 把 inbox 裡的文章、逐字稿整理成附來源的 Obsidian 連結筆記。本文整理安裝指令、五個核心流程、v3.1.0 更新、資料隱私、Windows 限制與適用對象。"
tags:
  - "clippings"
status: "inbox"
---
收藏夾裡躺著上百篇沒讀完的文章、會議逐字稿散落在三個資料夾、上個月查過的資料這個月又要重查一次。多數人的筆記軟體不缺內容，缺的是有人把它們讀過、連起來，並記得每個結論出自哪裡。claude-obsidian 想做的就是這件事：把資料丟進 inbox，讓 Claude Code 讀完後寫成彼此連結、附上來源的 Obsidian 筆記。

這個由 AgriciDaniel 維護的開源專案，截至 2026 年 12 月 12 日在 GitHub 累積約 1.71 萬星、1,671 次 fork，採 MIT 授權。它在 12 月 3 日發布 v3.1.0，強化寫入安全與對不可信內容的防護。近期 X 上「用 Claude 打造第二大腦資料夾工作流」的長文引發大量討論，原文沒有指定工具，而 claude-obsidian 是 GitHub 上累積星數較多的同類開源實作之一。

它適合每天大量閱讀的研究生、記者、分析師與內容創作者，也適合想把專案知識存成 Markdown 的工程團隊。工具本身免費，但你需要自己的 Claude Code 方案，而且 Claude 讀過的筆記內容會送到 Anthropic 的模型處理，敏感資料要先想清楚。

## claude-obsidian 是什麼：照 Karpathy LLM Wiki 模式打造的 Claude Code 外掛

claude-obsidian 的設計來自 Andrej Karpathy 提出的 LLM Wiki 模式，核心想法是讓 AI 維護一份人看得懂的維基，而不是一個看不見內部的黑盒子。每次你提問或加入新資料，維基都會長大一點，下一次對話就從既有筆記出發，不必從零開始。

它不是 Obsidian 社群外掛市集裡的外掛，而是 Claude Code 外掛，同時也是一組符合開放 Agent Skills 格式的技能包。README 寫明共有 15 個技能與 3 個代理，直接操作你的筆記資料夾，Obsidian 只負責把結果呈現成圖譜、Canvas 地圖與 Bases 表格。

![claude-obsidian 產生的 Obsidian 知識圖譜畫面](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai100-063-img1.png)

claude-obsidian 整理後的筆記在 Obsidian 圖譜檢視中彼此連結（圖片來源：AgriciDaniel/claude-obsidian 官方 GitHub）

整個筆記庫都是存在你電腦上的純 Markdown 檔案。README 強調沒有雲端資料庫、沒有綁定、沒有遙測，除了你正在對話的 AI 工具之外，沒有你的同意就不會有資料離開電腦。就算哪天不用了，這些筆記仍是一個普通的 Obsidian 筆記庫。

延伸閱讀： [obsidian-wiki 是什麼？照 Karpathy 做法讓 AI 代理幫你寫 Obsidian 第二大腦](https://www.aiposthub.com/obsidian-wiki-karpathy-llm-wiki-ai-agent-second-brain-20261210/)

## 五個核心流程：Capture、Connect、Ask、Save、Check

claude-obsidian 把日常使用拆成五個動作，每個動作對應一個斜線指令，也可以直接用白話告訴 Claude 你要做什麼。

| 流程 | 指令 | 做什麼 | 會不會改檔 |
| --- | --- | --- | --- |
| Capture 收錄 | 把檔案放進 inbox/ | 保留原始檔的未修改副本，以內容雜湊命名 | 只新增副本 |
| Connect 連結 | /claude-obsidian:wiki-ingest | 把收錄的資料寫成附來源的連結頁、索引與內容地圖 | 會，以交易方式寫入 |
| Ask 提問 | /claude-obsidian:wiki-query | 只根據筆記庫既有內容回答並附引用 | 不會，唯讀 |
| Save 儲存 | /claude-obsidian:save | 把值得保留的答案存成一則筆記 | 只在你要求時 |
| Check 檢查 | /claude-obsidian:wiki-lint | 找出死連結、孤立頁、缺少的中繼資料與空白段落 | 不會，只出報告 |

這套流程最大的差異在「來源追溯」。README 說明，筆記中每個重要主張都會連回支持它的來源，證據薄弱或互相矛盾的地方會保留下來，而不是被平滑帶過。對需要引用的研究工作來說，這是它和一般「聊天後存成筆記」工具最明顯的差別，但摘要是否忠於原文，仍要自己抽查。

另一個實用設計是提問與寫入分開。wiki-query 只讀不寫，你可以放心大量提問；只有你明確叫 save 時，答案才會變成新筆記。這能避免 AI 把每次對話的零碎內容都塞進筆記庫，讓它越來越亂。

### 另外 10 個進階技能

除了五個主流程，還有 7 個延伸技能與 3 個參考技能。延伸技能包括經你同意才執行的有限度網路研究 autoresearch、建立 Obsidian Canvas 白板的 canvas、本機 BM25 搜尋的 wiki-retrieve、把操作紀錄濃縮成摘要的 wiki-fold、透過官方 Obsidian 命令列讀取搜尋的 wiki-cli，以及規劃網頁轉 Markdown 的 defuddle。

wiki-mode 技能可以設定新筆記的歸檔方式，目前有 Generic、LYT、PARA 與 Zettelkasten 四種。切換模式只影響新筆記放在哪裡，不會搬動舊筆記。參考技能則負責正確的 Obsidian Markdown 語法、原生.base 表格，以及一個處理困難決策的結構化思考流程。

四種模式各有適合的人。預設的 Generic 把筆記分成來源、概念、實體與工作階段，適合剛開始的人；LYT 以內容地圖串起原子化筆記；PARA 依專案、領域、資源與封存分類，適合以工作專案為主的上班族；Zettelkasten 則使用穩定編號與高密度連結，適合長期累積研究卡片的人。

![claude-obsidian 在 Obsidian Canvas 中產生的知識地圖](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai100-063-img2.png)

claude-obsidian 也能把筆記排成 Obsidian Canvas 知識地圖（圖片來源：AgriciDaniel/claude-obsidian 官方 GitHub）

### 一個實際的使用情境

假設你正在追蹤台灣 AI 伺服器供應鏈，每週會讀十幾篇新聞、兩份法說會逐字稿。過去的做法可能是存進資料夾後就忘了；用 claude-obsidian 時，把這些文字檔丟進 inbox，執行收錄後，它會為公司、產品與概念建立各自的頁面，並在每段摘要旁連回原始檔。

一個月後你想問「哪幾家公司提過液冷產能」，用 wiki-query 提問，它只從筆記庫找答案並附上引用，不會憑空補充。覺得回答很有用，再用 save 存成一則新筆記；每週跑一次 wiki-lint，清掉死連結與孤立頁，筆記庫就能維持可用。

## 安裝教學：兩行指令裝進 Claude Code

README 列出的需求是 Claude Code、Python 3.11 以上版本，以及用來瀏覽結果的 Obsidian。安裝腳本需要 Bash，Git 只有在開發或建立檢查點時才需要。

| 步驟 | 指令或動作 | 說明 |
| --- | --- | --- |
| 1\. 加入市集 | claude plugin marketplace add AgriciDaniel/claude-obsidian | 把作者的外掛市集加入 Claude Code |
| 2\. 安裝外掛 | claude plugin install claude-obsidian@agricidaniel-claude-obsidian | 安裝外掛本體 |
| 3\. 開啟資料夾 | 在想當筆記庫的資料夾執行 claude | 外掛只會寫入明確指定的筆記庫 |
| 4\. 建立筆記庫 | /claude-obsidian:wiki | 先顯示預覽，確認後才建立 |
| 5\. 用 Obsidian 開啟 | Obsidian 選「Open folder as vault」 | 瀏覽逐漸長大的知識圖譜 |

已經有 Obsidian 筆記庫的人，可以用 /claude-obsidian:wiki 直接收編，不必搬動原本的筆記，官方安裝指南有專門章節說明。移除時執行 claude plugin uninstall 即可，README 保證移除外掛不會刪掉你的筆記庫，筆記、原始資料與 Obsidian 設定都會留著。

### 從舊版升級要注意外掛名稱

3.0.0 版曾把外掛名稱改成 agricidaniel-obsidian，導致所有指令前綴跟著變動，3.0.1 版又改回 claude-obsidian。如果你裝過 3.0.0，要先更新市集，再重新安裝 claude-obsidian 並重啟 Claude Code。從 2.x 升級則是一般更新，指令不會改變。

升級到 v3.1.0 後，官方要求重建一次搜尋索引，因為 BM25 索引的結構版本從 2 升到 3。另外 Save 與 Ingest 寫入 wiki/hot.md 的上限，從 32 KiB 降為 8 KiB。

延伸閱讀： [Anthropic Academy《Claude Code 101》與 Coursera 免費課程懶人包：終端機寫碼、Skills 封裝與 MCP 一次學完](https://www.aiposthub.com/anthropic-academy-claude-code-101-coursera-free-mcp-path-20261207/)

## 不只 Claude Code：Codex、Gemini CLI、Cursor 也能用

因為技能採開放 Agent Skills 格式，claude-obsidian 也能在其他 AI 工具中使用。Claude Code 拿到的是完整外掛，其他工具則透過一支設定腳本連結同一組技能，支援 Codex、OpenCode、Gemini CLI、Google Antigravity、ZCode、Cursor 與 Windsurf。

做法是先把專案 clone 下來，執行 scripts/setup-multi-agent.sh 並指定 --host，例如 codex。腳本預設只預覽不寫入，加上 --apply 才會真正連結技能。Cursor 與 Windsurf 需要指定工作區資料夾。v3.1.0 起 Gemini CLI 改與 Codex 共用 ~/.agents/skills/ 目錄，舊版留在 ~/.gemini/skills/ 的連結要手動清掉，避免同一組技能被載入兩次。

### Windows 使用者請走 WSL

README 寫明，在 Windows 上任何會寫入筆記庫的操作都要透過 WSL 執行。原生 Windows 只能檢查與預覽，遇到寫入會直接停下並顯示明確錯誤，而不是冒險寫壞檔案。Mac 與 Linux 使用者沒有這個限制，v3.1.0 的持續整合測試也同時涵蓋 Linux、macOS 與 Windows。

## 筆記會不會被 AI 改壞：交易式寫入與隱私

把整個知識庫交給 AI 寫入，最怕的就是改壞既有筆記。claude-obsidian 用類似資料庫交易的機制處理這個問題，README 把它拆成四個原則。

第一是先讀再寫，Claude 會讀取每一則要修改的筆記，並記錄 SHA-256 指紋。第二是一份計畫一次套用，多個輔助代理可以平行工作，但只能交回草稿，由 Claude 合併成單一計畫後一次寫入。第三是出錯可以復原，寫入過程有日誌備份，就算中途斷電，也能用 transaction recover 指令回滾。

第四個原則對 Obsidian 重度使用者特別重要：你的編輯優先。如果 Claude 規劃修改時你剛好在 Obsidian 改了同一則筆記，指紋就會對不上，寫入會因衝突而停止，不會覆蓋你的內容。三個代理也都是唯讀，只交回草稿與報告，真正寫入筆記庫的只有交易核心一處。

v3.1.0 進一步強化對不可信內容的防護。筆記中的文字會與模型指令分開，隱藏的控制字元會被清除，收錄時會封鎖私有網路位址，負責收錄與檢查的代理也不再能執行 shell 指令。對會收錄網路文章的人來說，這能降低文章內藏指令誘導 AI 亂改檔案的風險。

### 資料到底會不會離開電腦

筆記庫以普通檔案存在你的電腦，但在 Claude Code 中使用時，Claude 讀取的筆記會送到 Anthropic 的模型處理，這和你在 Claude Code 開啟任何檔案一樣。網路研究與遠端模型預設關閉，需要你針對任務同意才會啟用。公司機密、客戶個資與未公開財務資料，最好不要放進要讓 AI 讀取的筆記庫。

## 目前做不到什麼：PDF、網頁與 OCR 的限制

README 很坦白地列出目前的支援範圍。本機檔案會被收錄並保留以內容定址的副本；圖片只取中繼資料、雜湊、檔案大小與尺寸；PDF 與 EPUB 目前只有中繼資料、雜湊與大小，還沒有內建文字擷取。

網頁與 YouTube 會先準備成一份讓你核准的計畫，實際抓取需要另外的執行器。OCR 需要自己設定外部工具。這代表如果你的資料主要是掃描 PDF 或電子書，現階段要先自行轉成文字或 Markdown，再丟進 inbox，效果才會好。

| 資料類型 | 目前支援程度 | 建議做法 |
| --- | --- | --- |
| Markdown、純文字筆記 | 完整收錄與連結 | 直接丟進 inbox |
| 會議或影片逐字稿 | 以文字檔收錄 | 先用語音轉文字工具產出逐字稿 |
| PDF、EPUB | 只有中繼資料，無內建文字擷取 | 先轉成文字或 Markdown |
| 網頁、YouTube | 產生待核准計畫，需另外的執行器抓取 | 先存成 Markdown 再收錄 |
| 圖片、掃描檔 | 只有中繼資料，OCR 需外部工具 | 先做 OCR |

README 也說明它不是自動逐字稿錄音工具、不是雲端同步服務，也不是事實查核工具，更不能取代備份。另外，寫入鎖只協調願意配合的本機程式，其他裝置與外部編輯器不受它管理，用 iCloud 或其他同步服務跨裝置編輯時，備份更不能省。

## 適合誰、不適合誰：中文使用者的決策建議

claude-obsidian 最適合三種人。第一是研究生與研究人員，大量論文筆記需要回溯出處。第二是寫作者與內容創作者，想讓影片、文章與書中的想法彼此串連。第三是工程團隊，把專案知識存成 Markdown，希望 AI 能搜尋、引用並維持整潔。

它不適合完全不碰終端機的人，因為安裝與日常操作都在 Claude Code 指令列中進行。也不適合主要資料是掃描 PDF 的人，或是不能把資料送到雲端模型的機關與企業。如果你只想要一個會自動分類的筆記 App，Notion AI 或 Obsidian 內建搜尋可能更省事。

中文支援方面，筆記內容是純 Markdown，中文讀寫沒有問題，回答語言取決於你跟 Claude 對話的語言。v3.1.0 讓 BM25 搜尋支援阿拉伯文正規化，並修正 macOS 與 iCloud 上 Unicode 組合字元造成的連結問題，但更新紀錄沒有提到針對中文斷詞的調整，中文本機搜尋品質建議用 bench 指令以自己的問題實測。

費用方面，工具本身是 MIT 授權的免費開源軟體，沒有訂閱。README 頁尾附有作者在 Skool 經營的社群連結，其中包含付費的 Pro 社群，但使用外掛不需要加入。實際花費來自你的 Claude Code 方案或其他 AI 工具的用量，大量收錄長文會消耗較多額度。

延伸閱讀： [個人第二大腦自動化：ChatGPT＋n8n＋Obsidian Markdown 本地金庫串接教學！會議與閱讀筆記自動分類歸檔](https://www.aiposthub.com/obsidian-chatgpt-n8n-markdown-pkm-automation-guide-20261210/)

## 常見問題（FAQ）

### Q1：claude-obsidian 要錢嗎？

外掛本身採 MIT 授權，免費且沒有訂閱與追蹤。你需要使用自己的 Claude Code 方案，或其他已經在用的 AI 工具，費用來自那些工具的用量。README 附的 Skool 付費社群與外掛功能無關。

### Q2：claude-obsidian 一定要安裝 Obsidian 嗎？

不一定。筆記庫是純 Markdown，任何編輯器都能開。Obsidian 的好處是能用圖譜檢視、Canvas 地圖與 Bases 表格瀏覽結果，而且不需要安裝任何 Obsidian 社群外掛。

### Q3：claude-obsidian 會不會把我原本的 Obsidian 筆記弄亂？

官方設計上會避免這件事。收編既有筆記庫不會搬動筆記，每次修改都會先顯示計畫再套用，寫入中斷可以回滾。如果你正在編輯 Claude 要改的同一則筆記，寫入會停止而不會覆蓋。官方仍建議保留一般備份。

### Q4：用 claude-obsidian 整理筆記，資料會上傳到雲端嗎？

筆記庫存在你的電腦，但 Claude 讀取的筆記內容會送到 Anthropic 的模型處理，和在 Claude Code 中開啟任何檔案相同。網路研究與遠端模型預設關閉，需要你同意才會使用。

### Q5：claude-obsidian 可以在 Windows 上用嗎？

可以，但會寫入筆記庫的操作要透過 WSL 執行。原生 Windows 只能檢查與預覽，遇到寫入會停下並顯示錯誤。

### Q6：除了 Claude Code，claude-obsidian 還支援哪些 AI 工具？

透過設定腳本，可在 Codex、OpenCode、Gemini CLI、Google Antigravity、ZCode、Cursor 與 Windsurf 使用同一組技能。Claude Code 拿到的是完整外掛，其他工具則是連結技能。