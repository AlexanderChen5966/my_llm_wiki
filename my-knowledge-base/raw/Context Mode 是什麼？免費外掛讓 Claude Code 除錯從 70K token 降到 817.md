---
title: "Context Mode 是什麼？免費外掛讓 Claude Code 除錯從 70K token 降到 817"
source: "https://www.aiposthub.com/context-mode-claude-code-context-saving-plugin-20261210/"
author:
  - "[[Philo]]"
published: 2026-12-10
created: 2026-12-11
description: "Context Mode 是一款免費本機外掛，把 Claude Code、Codex 等 11 種寫程式代理的工具輸出留在本機沙箱與 SQLite 索引，只把需要的片段送進上下文。官方基準顯示 10KB 以上輸出中位數節省 99.4% 位元組。本文整理安裝步驟、原理、隱私、ELv2 授權限制與付費 Gateway 差異。"
tags:
  - "clippings"
status: "inbox"
---
用 Claude Code 除錯一個下午，你可能會看到它跑了測試、讀了一個大檔案、又抓了一頁官方文件，然後上下文就被壓縮了。壓縮之後，代理只剩一段摘要，前面查到的檔名、錯誤行號、你交代過的細節，常常就這樣消失。

問題出在工具輸出。代理每執行一次指令、讀一次檔案，完整結果都會塞進上下文視窗，一份 160KB 的 git log 或一頁 265KB 的文件，很快就吃掉大半空間。開源專案 Context Mode 的做法是在中間攔一道：大型輸出改在本機沙箱執行，完整內容存進本機 SQLite 索引，只把代理需要的那一小段送回去。

這個外掛在 2026 年 12 月 10 日查詢時有 35,649 顆 GitHub 星，同一天發布 v2.2.12。官方 2026 年 11 月 1 日的基準測試中，一整場腳本化除錯從 281,261 位元組降到 3,266 位元組，以每 token 約 4 位元組粗估，大約是 70K 降到 817 個 token。重度使用 Claude Code、Codex 而常撞到上下文上限或用量上限的工程師，是最直接的受益者。

## Context Mode 解決什麼問題：工具輸出才是上下文殺手

寫程式代理的上下文裡，真正佔空間的通常是工具結果，你的提問只佔一小部分。`gh issue list` 拉 40 個 issue、`vitest` 跑一千多個測試、Terraform 規劃 72 個資源，每一次的原始輸出都可能是幾十到幾百 KB，代理卻通常只需要其中幾行。

Context Mode 把這些輸出改道。它用 hook 在工具執行前檢查，遇到大型讀檔、curl、WebFetch 或會產生大量輸出的指令，就改由外掛的 `ctx_execute` 在沙箱裡跑。完整結果進本機索引，代理拿到的是腳本印出的答案，或是用搜尋取回的相關片段。

![Context Mode 單次工具呼叫流程圖：代理、Hook、ctx MCP 伺服器、沙箱與 SQLite FTS5](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai100-18-img1.png)

一次工具呼叫的流程：Hook 攔下大型讀取，交給 MCP 伺服器在沙箱執行，代理只收到小回覆（圖片來源：Context Mode 官方 GitHub）

官方把這個模式稱為 Code Mode：代理不直接讀整份資料，而是寫一段短程式在沙箱裡處理資料，只有程式印出來的結果進入上下文。README 示範讓代理分析 5,000 筆 JSON，資料本身 1,039,898 位元組，代理最後只收到 254 位元組的答案。

另一個痛點是上下文壓縮後的失憶。Context Mode 會把每次提示、編輯、指令與錯誤記進本機日誌；宿主壓縮上下文時，它保留一份最多 2,048 位元組的狀態快照，壓縮後代理呼叫 `ctx_resume` 就能讀回，還能用 `ctx_search` 依關鍵字找回先前任何輸出。

## 官方基準數字怎麼看：99.4% 是什麼口徑

README 的主要數字有明確口徑，引用時要講清楚。官方只統計原始輸出 10KB 以上的 36 列測試，每列跑 5 次取中位數，以外掛送進上下文的位元組數對比原始位元組數。在這個條件下，中位數節省 99.4%。測試環境是 macOS arm64、2.0.0-next.23 版，日期為 2026 年 11 月 1 日。

| 任務 | 原始輸出 | 進入上下文 | 節省 |
| --- | --- | --- | --- |
| 讀 Chrome DevTools 頁面快照 | 136,514 B | 463 B | 99.7% |
| 列出 25 個 PR 與檢查結果 | 195,471 B | 776 B | 99.6% |
| 跑 1,106 個 Vitest 測試 | 62,909 B | 429 B | 99.3% |
| 讀 300 筆 git 提交與檔案統計 | 164,385 B | 268 B | 99.8% |
| 抓取 265KB 文件頁 | 271,731 B | 439 B | 99.8% |
| 一整場除錯（8 次輸出、3 次搜尋） | 281,261 B | 3,266 B | 98.8% |

標題裡的「70K 降到 817」就是最後一列，官方明寫 token 數是以每 token 約 4 位元組估算。實際換算會隨內容語言與模型的分詞方式改變，中文內容的比例就和英文程式碼不同，所以把它當成量級參考比較合適，不要直接拿去算帳單。

![Context Mode 官方基準長條圖：各類別 10KB 以上輸出的位元組節省中位數](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai100-18-img2.png)

官方依類別統計的節省中位數，搜尋類回覆因為要帶回比對文字，節省幅度較低（圖片來源：Context Mode 官方 GitHub）

也要看沒那麼亮眼的部分。官方分類中，用 `ctx_search` 從索引取回資料的「檢索」類別只省 77.2%，因為搜尋結果本來就要帶回比對到的文字；原始輸出不到 10KB 的情況，例如 Context7 查文件的 6,917 位元組，也被排除在主數字之外。小輸出的任務，外掛能省的空間本來就有限。

這些數字全部來自專案作者自己的基準。官方提供了完整的測試檔、輸入檔雜湊值與重跑指令，在 bench 資料夾執行 `node run.mjs` 就能離線重跑，想導入團隊前，最好用自己專案的實際工作流程跑一次再下結論。

延伸閱讀： [LLM API 帳單防爆與省錢 70% 實戰指南！模型分級路由、Prompt Caching、Batch API 與預算硬上限設定全攻略](https://www.aiposthub.com/llm-api-cost-optimization-routing-budget-alerts-20261130/)

## 實際用起來是什麼樣子：官方四個示範提示

README 提供四個可以直接貼進代理的示範提示，官方在 2026 年 11 月 2 日用 Claude Code 2.1.312 搭配 claude-haiku-5-5 各跑一次，並核對答案與原始資料相符。這組數字比前面的基準表更貼近日常使用，因為代理要自己判斷該怎麼呼叫工具。

| 示範任務 | 原始輸出 | 進入上下文 | 節省 |
| --- | --- | --- | --- |
| 讀 React 官方 useEffect 文件，找出聊天室連線範例與相依陣列規則 | 601,984 B | 20,860 B | 96.5% |
| 抓 5,000 筆 JSON，找最長標題並計數含特定字詞的筆數 | 1,039,898 B | 393 B | 99.96% |
| 分析 1,999 行 Linux 系統日誌，統計登入失敗與前三名來源主機 | 216,485 B | 566 B | 99.7% |
| 抓 Hacker News 首頁前 10 則的標題、分數與網域 | 35,087 B | 1,501 B | 95.7% |

這四個例子剛好說明外掛的強項與限制。答案只有兩個數字的 JSON 分析能省到幾乎全部；要帶回整段程式碼範例的文件查詢，就得把相關段落送進上下文，節省幅度掉到 96.5%。換句話說，你要的答案越精簡，它越能幫你省。

Context Mode 不是新面孔。2026 年 2 月 28 日，作者以「把 Claude Code 上下文消耗降低 98% 的 MCP 伺服器」為題發到 Hacker News，拿下 570 多分與 107 則留言；README 也記錄它在 4 月到 10 月間有 14 天登上 GitHub Trending。npm 統計顯示，11 月 10 日到 12 月 9 日這 30 天下載量為 263,411 次。

## 安裝教學：Claude Code、Codex 與其他 9 種代理

Context Mode 目前支援 11 種寫程式代理：Claude Code、Codex、Gemini CLI、Qwen Code、Pi、OMP、OpenCode、Copilot CLI、Kiro、VS Code（Copilot）與 ZCode。前置條件是 Node.js 24.15.0 以上；Windows 使用者還要裝 Git for Windows，因為 shell 工具在 Git Bash 裡執行。

| 代理 | 安裝指令 | 更新指令 |
| --- | --- | --- |
| Claude Code | `claude plugin marketplace add mksglu/context-mode` 後執行 `claude plugin install context-mode@context-mode` | `claude plugin update context-mode@context-mode` |
| Codex | `codex plugin marketplace add mksglu/context-mode`、`codex plugin add context-mode@context-mode`，再用 npm 全域安裝並執行 `context-mode setup --agents codex` | `codex plugin marketplace upgrade context-mode` |
| Gemini CLI | `gemini extensions install https://github.com/mksglu/context-mode` | `gemini extensions update context-mode` |
| Copilot CLI、Kiro、VS Code | `npm i -g context-mode` 後執行 `context-mode setup --agents 代理名稱` | `context-mode upgrade` |
| 任何代理通用 | `npm i -g context-mode` 後執行 `context-mode setup` | `context-mode upgrade` |

以 Claude Code 為例，裝完重新啟動，在對話裡輸入 `/ctx-doctor`，每一項檢查會顯示 PASS 或對應的修復指令。接著丟一個會產生大量輸出的任務，例如請它分析一份上千行的系統日誌，做完後輸入 `/ctx-stats`，就能看到這一輪有多少位元組被擋在上下文外。

`context-mode setup` 同時也是修復工具。它會先列出計畫並備份原有設定，再套用變更，中途失敗會自動還原。要移除時，執行 `context-mode setup --remove` 再 `npm rm -g context-mode`；Claude Code 使用者則用 `claude plugin marketplace remove context-mode`。

一個實用的小細節：Hook 只攔截超過 16,384 位元組的整檔讀取與單檔 dump。如果你或代理用行號範圍讀檔，指令會照常執行，不會被改道。這代表它對日常小改動幾乎沒有干擾，真正介入的是那些會灌爆上下文的大動作。

## 隱私與安全：資料留在本機，但沙箱不是防護罩

Context Mode 強調零遙測。每個專案的索引是 `~/.context-mode` 底下的一個 `context.db`，使用紀錄、事件與錯誤報告都留在你的電腦上，可以用 `ctx_purge` 依工作階段、來源或專案刪除。官方列出外掛只有四種網路呼叫，都由你或代理主動觸發。

這四種分別是：代理要求 `ctx_index` 抓網頁、執行 doctor 時查 npm 版本、執行升級或送出除錯報告，以及你自己執行的安裝指令。抓網頁時會擋掉私有與鏈路本地位址，並在每次重新導向時再檢查一次，降低被誘導連到內網服務的風險。

但「沙箱」這個詞要讀清楚。官方明白寫著，`ctx_execute` 跑的程式碼是以你的使用者身分在本機執行，能存取你的檔案、網路與環境變數。這裡的沙箱指的是「輸出留在沙箱、不進上下文」，並不是隔離執行環境，所以代理原本的權限確認提示一定要保持開啟。

好消息是，Claude Code 裡設定的 Bash 禁止與詢問規則，同樣會套用到 `ctx_execute` 與 `ctx_batch` 執行的 shell 指令，即使指令寫在 Python 之類其他語言的程式碼裡也會比對。官方也坦承限制：程式在執行時才拼接或解碼出來的指令，不在比對範圍內。

延伸閱讀： [Strands Stash 是什麼？把 AI 記憶和工具結果存成檔案，Claude Code、Codex 怎麼接？](https://www.aiposthub.com/strands-stash-open-agent-context-files-local-guide/)

## 授權要看清楚：ELv2 是原始碼公開，不是開源授權

Context Mode 的程式碼放在 GitHub 上公開，但授權是 Elastic License 2.0（ELv2），屬於「原始碼可取得」授權，並不是 OSI 認可的開源授權。GitHub 授權欄位顯示為 NOASSERTION，npm 上則標示為 Elastic-2.0，兩邊說的是同一件事。

ELv2 允許你免費使用、複製、修改與分享程式碼，在公司內部使用也不用付費。它保留給授權方的是三件事：不能把這套軟體當成託管或代管服務提供給他人，讓對方取得其大部分功能；不能移除或繞過授權金鑰相關功能；不能刪改授權、著作權與其他聲明。

對一般工程師與公司內部團隊來說，日常使用幾乎不受影響。真正要小心的是兩種情境：一是你的公司打算把它包裝成對外的 SaaS 服務；二是公司法務規定只能採用 OSI 開源授權。這兩種情況都應該先找法務確認，不要因為「在 GitHub 上、免費」就當成 MIT 授權看待。

| 項目 | Context Mode 外掛 | Context Mode Gateway |
| --- | --- | --- |
| 執行位置 | 你的電腦 | 官方託管服務，請求會經過其伺服器 |
| 範圍 | 單一專案的本機 `context.db` | 跨工作階段、跨代理 |
| 費用 | 免費 | Free 方案每月 10,000 次請求；Standard 每月 500 美元，全隊共用 1,000 萬次請求 |
| 授權與帳號 | ELv2，免帳號 | 需另外註冊帳號與訂閱 |
| 主要功能 | 沙箱、索引、搜尋、壓縮後恢復 | 跨工作階段回憶、記憶、技能、指令防火牆、成本分析 |

付費的 Gateway 是完全獨立的產品。以約 32 元匯率粗估，Standard 方案每月約新台幣 16,000 元，定位是團隊方案；Gateway 只轉送到 Anthropic 與 OpenAI，模型費用仍由你自己的帳號支付。官方另外公布，在 Claude Code 搭配 Claude Opus 5.5、200K 上下文的長工作階段中，開啟 Gateway 的回憶功能後平均每場成本下降 37.6%，但這只是 3 組對照的平均，同樣屬於官方自測數據。

延伸閱讀： [deja-vu 是什麼？解決 Claude Code 與 Cursor 對話失憶症，開源 MCP 跨回合持久記憶層實戰指南](https://www.aiposthub.com/deja-vu-mcp-cross-session-memory-coding-agents-20261208/)

## 適合誰、不適合誰：裝之前先想清楚的決策點

最該試的是三種人：每天讓 Claude Code 或 Codex 跑測試、看日誌、查 GitHub issue 的工程師；常在長工作階段中被上下文壓縮打斷思路的人；以及用 API 計費、想壓低每次請求輸入量的團隊。這些情境的共同點是大量的工具輸出，正好是外掛最能發揮的地方。

不太需要的是另一群人。如果你主要用代理寫小函式、改單一檔案，很少讀大檔或抓長文件，外掛能擋下的輸出本來就不多。公司只允許 OSI 授權，或打算把它包成對外服務，則要先過授權這一關。Node.js 24.15.0 的版本要求，對還停在舊版 Node 的環境也是一個門檻。

台灣使用者沒有特別的地區限制，外掛完全在本機執行，處理中文專案也沒有問題；目前官方文件與指令輸出只有英文。對訂閱制的 Claude Code 用戶來說，省下的是上下文空間與用量額度；對 API 計費用戶來說，則可能直接反映在帳單上，但實際省多少要用自己的工作流程量。

專案的更新節奏也是觀察重點。GitHub Releases 顯示，v2.2.8 到 v2.2.12 是在 12 月 7 日到 10 日之間連續發布，12 月 10 日的 v2.2.12 主要修正 Codex、Gemini 無法啟動時的提示，以及 Pi 的安裝逾時問題。更新頻繁代表維護積極，也代表升級後最好跑一次 `/ctx-doctor` 確認狀態。

## 常見問題（FAQ）

### Q1：Context Mode 是開源軟體嗎？

原始碼公開在 GitHub，但授權是 Elastic License 2.0，屬於原始碼可取得授權，不是 OSI 認可的開源授權。個人與公司內部使用免費，限制在於不能把它包裝成對外的託管服務，也不能移除授權相關功能與聲明。

### Q2：真的能省 99% 的 token 嗎？

官方數字是 10KB 以上原始輸出的 36 列測試中，位元組節省中位數 99.4%，token 數則以每 token 約 4 位元組粗估。搜尋類任務只省約 77%，小輸出任務能省的更少，實際效果要用自己的工作流程測。

### Q3：會把我的程式碼或資料傳到雲端嗎？

免費外掛的索引與紀錄都存在本機 `~/.context-mode`，官方聲明零遙測，只有抓網頁、檢查版本、升級與安裝這四類由使用者觸發的網路呼叫。付費 Gateway 則不同，請求會經過官方伺服器。

### Q4：Claude Code 要怎麼安裝與更新？

先執行 `claude plugin marketplace add mksglu/context-mode`，再執行 `claude plugin install context-mode@context-mode`，重開後輸入 `/ctx-doctor` 檢查。更新用 `claude plugin update context-mode@context-mode`，前置條件是 Node.js 24.15.0 以上。

### Q5：裝了之後代理執行指令會比較危險嗎？

外掛的沙箱只負責把輸出擋在上下文外，程式碼仍以你的使用者身分在本機執行，並不是隔離環境。Claude Code 的 Bash 禁止與詢問規則仍會套用，但請務必保留代理原本的權限確認提示。

### Q6：免費外掛和付費 Gateway 該怎麼選？

一個人在一台電腦上處理單一專案，免費外掛就夠用。需要跨工作階段、跨代理的記憶與回憶，或要統一管理團隊的指令規則與成本報表，才需要考慮 Gateway，它有每月 10,000 次請求的免費方案可以先試。