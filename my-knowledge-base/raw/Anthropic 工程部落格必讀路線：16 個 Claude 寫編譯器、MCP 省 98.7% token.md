---
title: "Anthropic 工程部落格必讀路線：16 個 Claude 寫編譯器、MCP 省 98.7% token"
source: "https://www.aiposthub.com/anthropic-engineering-blog-agent-reading-route-20261215/"
author:
  - "[[Philo]]"
published: 2026-12-15
created: 2026-12-17
description: "Anthropic 工程部落格 12 月在 X 被當成代理開發教科書轉發，但這波不是新文章：16 個 Claude 寫 C 編譯器與 MCP 程式碼執行省 98.7% token 出自 2026 年 2 月與 2025 年 11 月的舊文。查核原文條件，並把 14 篇排成 4 階段閱讀路線。"
tags:
  - "clippings"
status: "inbox"
---
12 月 13 日到 14 日，X 上有好幾則貼文把 Anthropic 工程部落格整理成「代理開發教科書」大量轉發，最常被引用的兩個數字，是 16 個 Claude 平行寫出一套 C 編譯器，以及 MCP 改用程式碼執行後省下 98.7% 的 token。

先講清楚，這不是新發表。Anthropic 工程部落格的列表頁標示共 30 篇文章，最新一篇是 2026 年 11 月 25 日的〈Migrating our Messages API to Rust〉；兩個爆紅數字分別出自 2026 年 2 月與 2025 年 11 月的舊文。這一波熱度，是既有文章被重新整理後的再發現。

舊文仍值得讀，因為它記錄的是 Anthropic 自己做 Claude Code、Managed Agents 時踩過的坑。把 context、工具、harness、評測與記憶這幾類文章按順序串起來，就是一條完整的代理工程學習路線，最適合每天用 Claude Code 的工程師，以及正在公司導入 AI 代理的技術主管。

## Anthropic 工程部落格是什麼：30 篇文章，最新一篇停在 11 月 25 日

Anthropic 工程部落格的網址是 anthropic.com/engineering，頁面對 Engineering 團隊的說明是負責打造讓 Claude 可靠、值得信任的基礎設施與系統。列表頁顯示 24 篇，按「See more」可以看到更早的文章，單篇文章的網址目前會導向 /research/ 路徑。

內容大致分成四類：代理設計與 context、工具與 MCP、長時間執行的 harness 與評測，以及 Anthropic 內部的基礎設施與事故檢討，例如版本控制系統的遷移、Claude Code 品質問題的說明。前三類是代理開發者的重點，第四類適合想了解大規模系統怎麼維運的人。

| 日期 | 文章 | 主題 |
| --- | --- | --- |
| 2026 年 11 月 25 日 | Migrating our Messages API to Rust | 用正式流量當驗證器，讓 Claude 協助遷移 API |
| 2026 年 11 月 6 日 | The components of agent memory | 代理記憶的組成與「dreaming」整理記憶 |
| 2026 年 4 月 8 日 | Scaling Managed Agents | 託管代理服務的介面設計 |
| 2026 年 3 月 25 日 | How we built Claude Code auto mode | 減少權限確認疲勞的自動模式 |
| 2026 年 3 月 24 日 | Harness design for long-running application development | 規劃、產生、評估三代理架構 |
| 2026 年 2 月 5 日 | Building a C compiler with a team of parallel Claudes | 16 個代理平行開發 C 編譯器 |
| 2026 年 1 月 9 日 | Demystifying evals for AI agents | 代理評測的結構與指標 |
| 2025 年 11 月 4 日 | Code execution with MCP | 把 MCP 伺服器包成程式 API |

表格只列和代理開發最相關的文章。列表頁 2026 年還有安全評測、BrowseComp 評測察覺、技術面試題設計等篇，有興趣可以自行延伸。

## 爆紅數字一：16 個 Claude 平行寫 C 編譯器，原文怎麼說

![Anthropic 平行 Claude 寫 C 編譯器文章主視覺](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai100-024-img1.jpg)

〈Building a C compiler with a team of parallel Claudes〉的官方主視覺（圖片來源：Anthropic 官方）。

這篇文章在 2026 年 2 月 5 日發表，作者是 Anthropic Safeguards 團隊的研究員 Nicholas Carlini。他把多個 Claude 在同一份程式碼上平行工作、不需人類即時介入的做法稱為「agent teams」，並讓 16 個代理從零開始用 Rust 寫一套能編譯 Linux 核心的 C 編譯器。

原文的數字是這樣：兩週內跑了將近 2,000 次 Claude Code 工作階段，Opus 4.6 消耗 20 億個輸入 token、產出 1.4 億個輸出 token，總成本略低於 2 萬美元，以約 32 元匯率粗估接近 64 萬台幣。成果是一套約 10 萬行、只依賴 Rust 標準函式庫的編譯器。

這套編譯器能編出可開機的 Linux 6.9，支援 x86、ARM 與 RISC-V，也能編譯 QEMU、FFmpeg、SQLite、Postgres 與 Redis，在包含 GCC torture 測試在內的多數編譯器測試套件上通過率約 99%，還能編譯並執行 Doom。原始碼公開在 GitHub 的 anthropics/claudes-c-compiler，採 CC0 授權。

![](https://www.youtube.com/watch?v=vNeIQS9GsZ8)

Asynchronous software development with a team of Claudes，原文附的平行代理示範影片（來源：Claude 官方 YouTube）

作者把限制寫得很清楚。它缺少 Linux 從真實模式開機需要的 16 位元 x86 編譯器，這段改呼叫 GCC；它也還沒有自己的組譯器與連結器，Claude 寫的版本仍有錯誤，示範影片用的是 GCC 的組譯器與連結器。就算打開所有最佳化，產出的程式碼效率仍不如關閉最佳化的 GCC，還不能直接取代正式編譯器。

這篇文章最有價值的是方法。每個代理在獨立的 Docker 容器裡工作，用在 current\_tasks 資料夾寫文字檔的方式「鎖」住任務，再透過 git 合併。作者大部分心力花在測試：測試輸出只印幾行、細節寫進記錄檔，錯誤訊息寫成方便 grep 的格式，並提供只跑 1% 或 10% 抽樣的快速模式。

編譯 Linux 核心時，16 個代理一度全卡在同一個錯誤上，互相覆蓋修改。解法是拿 GCC 當已知正確的對照組，隨機讓大部分檔案用 GCC 編、其餘用 Claude 的編譯器編，再逐步縮小範圍，讓每個代理各自修不同檔案的錯誤。這個思路可以直接套用到任何大型除錯工作。

平行化也讓分工成為可能。作者讓一個代理專門合併重複的程式碼，一個改善編譯器本身的效能，一個負責讓產出的機器碼更有效率，另一個從 Rust 開發者的角度檢討架構，還有一個專門寫文件。這種「同一份程式碼、不同職責」的配置，比單一代理什麼都做更容易收斂。

文章結尾也坦白說出不安。作者曾從事滲透測試，對程式設計師部署自己從沒親自驗證過的軟體感到擔憂，因為測試全過很容易讓人以為工作完成，實際上很少如此。想複製這套做法的團隊，至少要保留人工抽查與完整的提交紀錄。

## 爆紅數字二：MCP 程式碼執行省 98.7% token 的前提

![Anthropic Code execution with MCP 文章主視覺](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai100-024-img2.jpg)

〈Code execution with MCP〉的官方主視覺（圖片來源：Anthropic 官方）。

〈Code execution with MCP: Building more efficient agents〉在 2025 年 11 月 4 日發表，作者是 Adam Jones 與 Conor Kelly。文章點出兩個讓代理變慢變貴的問題：大部分 MCP 客戶端一開始就把所有工具定義塞進 context，而每次工具呼叫的中間結果也都要經過模型一次。

以文中的例子來說，要代理從 Google Drive 下載會議逐字稿再寫進 Salesforce，整份逐字稿會在 context 裡流過兩次，一場 2 小時的業務會議可能多出約 5 萬個 token。文件再大一點，甚至會超出 context 上限，整個流程直接中斷。

文章的解法是把 MCP 伺服器包成程式 API，用檔案樹排列，每個工具一個檔案。代理先列出 servers 資料夾，只讀這次任務需要的工具檔，再寫程式呼叫。文中的範例因此從 15 萬個 token 降到 2,000 個，也就是被大量轉發的 98.7%，這是單一範例的數字，不代表所有工作都能省這麼多。

這個做法還有其他好處：一份 1 萬列的試算表可以先在執行環境裡過濾，只把 5 列結果交給模型；迴圈與條件判斷用程式寫，不必一步步呼叫工具。文章也提醒代價：執行代理寫的程式需要安全的沙盒、資源限制與監控，這些維運成本要和省下的 token 一起評估。

對台灣企業更實用的是隱私這一段。改用程式碼執行後，中間結果預設留在執行環境裡，模型只看得到你明確印出或回傳的內容，像客戶名單這類資料可以在流程裡移動，卻不進入模型的 context。文章也提到，更敏感的工作可以由 harness 自動把個資換成代號再交給模型。

約三週後的〈Introducing advanced tool use on the Claude Developer Platform〉延續同一個問題，推出 Tool Search Tool、Programmatic Tool Calling 與 Tool Use Examples 三項功能。文中舉例，接上 5 個 MCP 伺服器、58 個工具，對話還沒開始就吃掉約 5.5 萬個 token，Anthropic 內部也看過優化前工具定義用掉 13.4 萬個 token 的情況。

## Anthropic 工程部落格必讀路線：14 篇文章分 4 階段讀

工程部落格沒有官方的閱讀順序，下表是本站依主題相依關係整理的路線。前一階段的觀念會在下一階段反覆出現，建議照順序讀，每讀完一篇，就在自己的專案上試一個小改動。

| 階段 | 文章與發表日 | 讀完能回答的問題 |
| --- | --- | --- |
| 1 打底 | Building effective agents（2024 年 12 月 19 日）、Writing effective tools for agents（2025 年 9 月 11 日）、Effective context engineering for AI agents（2025 年 9 月 29 日） | 什麼時候該用代理、工具說明怎麼寫、context 要放什麼 |
| 2 工具與擴充 | Agent Skills（2025 年 10 月 16 日）、Code execution with MCP（2025 年 11 月 4 日）、Advanced tool use（2025 年 11 月 24 日） | 工具很多時怎麼按需載入、怎麼把專業流程打包 |
| 3 長時間任務 | Effective harnesses for long-running agents（2025 年 11 月 26 日）、C 編譯器（2026 年 2 月 5 日）、Harness design for long-running apps（2026 年 3 月 24 日）、Managed Agents（2026 年 4 月 8 日） | 代理跨好幾個 context window 時怎麼交接進度 |
| 4 評測、安全與記憶 | Demystifying evals（2026 年 1 月 9 日）、Claude Code auto mode（2026 年 3 月 25 日）、Components of agent memory（2026 年 11 月 6 日）、Migrating our Messages API to Rust（2026 年 11 月 25 日） | 怎麼證明代理變好了、權限怎麼放、記憶怎麼整理 |

不必每個人都從第 1 階段讀起。下表依常見的工作情境，整理出建議的起點與可以先略過的文章：

| 你的狀況 | 建議起點 | 可以先跳過 |
| --- | --- | --- |
| 剛開始用 Claude Code 或其他寫程式代理 | 第 1 階段三篇 | Managed Agents 與 Rust 遷移 |
| 接了很多 MCP 伺服器，token 帳單變高 | 第 2 階段 | 第 1 階段的入門文 |
| 想讓代理整晚自己跑的工程師 | 第 3 階段，C 編譯器一文優先 | 記憶與 Rust 遷移 |
| 負責品質與上線的主管或產品經理 | 第 4 階段的評測與 auto mode | C 編譯器的技術細節 |

時間上，本站建議每個階段排一週，平日每天讀一篇、週末挑一個觀念在自己的專案試做。四個階段大約一個月，比一口氣讀完 14 篇更能留下可用的做法。

第 1 階段的重點是 context 工程。Anthropic 把它定義為在推論過程中挑選與維護最合適的一組 token，可以看成提示工程的延伸。進到第 2 階段，Agent Skills 一文說明技能是一個含 SKILL.md 的資料夾，代理按需讀取，2025 年 12 月 18 日的更新也提到 Agent Skills 已作為開放標準發布。

第 3 階段的 harness 文章最好連著讀。2025 年 11 月那篇用「初始化代理」先寫好 init.sh、進度檔與一份全部標成未完成的功能清單，以 claude.ai 的複製品為例就列了 200 多項功能；2026 年 3 月那篇再擴充成規劃、產生、評估三個代理，在長達數小時的自主開發中做出完整的全端應用。

第 4 階段的評測文介紹了程式、模型與人工三種評分者，以及 pass@k 與 pass^k 兩個指標：前者看 k 次裡至少成功一次，後者看 k 次全部成功。文中舉例，單次成功率 75% 的代理連跑 3 次全對的機率約 42%，面對客戶的代理更該看後者。

auto mode 一文提供了另一個值得記住的數字：使用者實際上會按下同意的權限確認高達 93%，確認視窗跳太多次，大家就不再細看。Rust 遷移文則把正式環境的 API 本身當驗證器，最後讓每次請求的 CPU 用量少約 70%，首個 token 的中位延遲縮短約 20%。

## 已經讀過單篇的人：站上相關解析怎麼接

這條路線裡有幾篇，站上已經做過完整解析，讀過的人可以直接跳過原文，把時間留給還沒讀的階段。第 1 階段的入門文與第 4 階段的記憶文分別在這兩篇：

延伸閱讀： [Anthropic《Building Effective Agents》官方工程聖經解析：Workflow vs Agent 怎麼選？5 大高可靠度設計模式](https://www.aiposthub.com/anthropic-building-effective-agents-engineering-guide-20261125/)

延伸閱讀： [Anthropic 拆解代理記憶：Dreaming 如何修正筆記，為什麼不是記愈多愈好？](https://www.aiposthub.com/anthropic-agent-memory-dreaming-wiki-evaluations/)

第 3 階段的 Managed Agents 一文偏向平台架構設計，想動手做的人，搭配 Anthropic 官方課程從 API 呼叫一路練到託管代理，會比只讀部落格更有感：

延伸閱讀： [Claude Platform 101 怎麼學？13 堂課從 API 呼叫做到 Managed Agents](https://www.aiposthub.com/claude-platform-101-api-agent-loop-managed-agents-course-20261212/)

## 讀完怎麼用：台灣團隊可以先做的 3 個練習

第一個練習是量工具成本。挑一個接了多個 MCP 伺服器的代理，記錄它在讀到使用者請求前，光工具定義就占了多少 token。數字若已經上萬，就值得照第 2 階段的文章改成按需載入，或先關掉這次任務用不到的伺服器。

第二個練習是先寫測試再放手。C 編譯器一文的經驗是，代理會解決你給它的問題，驗證器不準，它就會解錯問題。把團隊最常交給代理的一類任務寫成可自動判定的測試，輸出精簡、錯誤一行一筆，再讓代理在容器裡跑，比反覆改提示詞更有效。

第三個練習適合正在翻新舊系統的團隊。Rust 遷移文碰到的難題是，新版本在 4 月已通過約 98% 的測試，正式流量上卻只有約四分之一的請求結果一致，因為正式流量裡有大量測試沒涵蓋的情況。Anthropic 的做法是讓新版本在正式流量上比對結果、找出差異，再自動派代理修正，修正仍要經過工程師審查才上線，這個思路也適用於台灣常見的舊系統改寫專案。

動手前也要注意三個限制。全部文章都只有英文；Managed Agents、Tool Search Tool 等是 Claude 平台的功能，換成其他模型供應商不一定有對應功能；文中的成本與效能數字來自 Anthropic 自己的環境，套到你的專案前，要用自己的資料重新量一次。

## 常見問題（FAQ）

### Q1：Anthropic 工程部落格 12 月有新發表嗎？爆紅的是新文章嗎？

不是新文章。2026 年 12 月 15 日查詢時，工程部落格最新一篇是 11 月 25 日的 Rust 遷移文。X 上爆紅的 C 編譯器與 MCP 數字，分別出自 2026 年 2 月 5 日與 2025 年 11 月 4 日的文章，屬於舊文被重新整理轉發。

### Q2：16 個 Claude 寫 C 編譯器花了多少錢？能取代 GCC 嗎？

原文寫明約 2,000 次 Claude Code 工作階段的 API 成本略低於 2 萬美元，以約 32 元匯率粗估接近 64 萬台幣。它還不能取代 GCC，缺少 16 位元 x86 編譯器，也還沒有可靠的自有組譯器與連結器，產出的程式碼效率也比 GCC 差。

### Q3：MCP 程式碼執行真的能省 98.7% token 嗎？

98.7% 是文中單一範例的數字，從 15 萬個 token 降到 2,000 個，前提是代理接了大量工具，而且可以按需讀取工具定義。工具少的代理效果有限，另外還要承擔架設沙盒、限制資源與監控的成本，導入前要一起評估。

### Q4：Anthropic 工程部落格有中文版嗎？

目前只有英文版。讀的時候可以搭配瀏覽器翻譯，但建議保留 context、harness、eval、MCP 等原文術語，這些詞在 Claude Code 與 API 文件裡都直接使用，翻成中文反而不好對照。

### Q5：不用 Claude 的人，讀 Anthropic 工程部落格有用嗎？

有用。context 工程、工具說明的寫法、長時間任務的交接方式與評測指標，都是跨模型通用的觀念。只有 Tool Search Tool、Managed Agents 這類平台功能是 Claude 專屬，使用其他模型的團隊可以參考設計思路，自行實作。

### Q6：Anthropic 工程部落格要從哪一篇開始讀？

建議從 2024 年 12 月的〈Building effective agents〉開始，先分清楚何時用固定工作流、何時用代理，再讀 context 工程與工具撰寫兩篇。已經在用 Claude Code 的工程師，可以直接從第 2 階段的 MCP 程式碼執行讀起。