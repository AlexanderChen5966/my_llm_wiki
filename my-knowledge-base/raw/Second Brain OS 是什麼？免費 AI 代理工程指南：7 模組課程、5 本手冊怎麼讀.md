---
title: "Second Brain OS 是什麼？免費 AI 代理工程指南：7 模組課程、5 本手冊怎麼讀"
source: "https://www.aiposthub.com/second-brain-os-free-ai-agent-engineering-guide-20261215/"
author:
  - "[[Philo]]"
published: 2026-12-16
created: 2026-12-17
description: "Second Brain OS 是 GitHub 上採 MIT 授權的免費 AI 代理工程指南，包含 7 模組 21 課、5 本專題手冊、第二大腦實作與 114 筆資源。MIT CSAIL 在 X 分享後爆紅，但它並非 MIT 出品。整理內容組成、依程度的學習路線、安裝步驟與 Claude Code 付費門檻。"
tags:
  - "clippings"
status: "inbox"
---
想學 AI 代理工程的人，常卡在資料太散：context 的寫法在一篇工程部落格，評測方法在另一份白皮書，能照著做的範例又藏在某個 GitHub repo。Second Brain OS 把這些整理成一條能照順序讀的路線，而且全是免費的 Markdown 文件。

這份指南在 2026 年 12 月 14 日經 MIT CSAIL 的 X 帳號分享推薦，隨即在 X 上引發大量討論。要先講清楚，它是 X 帳號 @undefinedKi 的個人專案，MIT CSAIL 只是轉發推薦，內容並非 MIT 出品，也沒有經過 MIT 審訂。

內容分成四塊：7 個模組的代理課程、5 本專題手冊、一個讓代理幫你維護知識庫的「第二大腦」實作，以及 114 筆經過篩選的資源。已經在用 Claude Code、想把代理從玩具做到能上線的工程師最用得上，只想學好聊天提示詞的上班族，挑入門頁讀就夠。

## Second Brain OS 是什麼：個人維護的開源指南，MIT 授權、免註冊

Second Brain OS 的原始碼放在 GitHub 的 undefined-ui/second-brain-os，網頁版在 secondbrainos.dev，首頁標示「made by @undefinedKi」。依 GitHub API 在 2026 年 12 月 15 日的資料，這個 repo 有 1,689 顆星、286 個 fork，採 MIT 授權，2026 年 9 月 7 日建立。

專案原本以第二大腦為重心，作者在 11 月 2 日的 commit 把定位改成「給 AI 工程師的指南與資源」，第二大腦退為其中一個實作專案。最後一次推送是 11 月 3 日，GitHub 上 50 個 commit 都來自作者帳號，比較像一位工程師把學習筆記整理成書，和多人維護的教材性質不同。

README 也交代了內容的來歷：代理課程以 Google 的代理白皮書為基礎，第二大腦專案則實作 Andrej Karpathy 在 2026 年 4 月 4 日發表的 LLM wiki 做法，並補上原始 gist 刻意沒定義的部分。讀的時候可以把它當成附出處的導讀，碰到關鍵說法再回頭查原始文件。

| 區塊 | 規模 | 內容重點 | 適合誰 |
| --- | --- | --- | --- |
| 代理課程 | 7 個模組，每模組 3 課 | context、loop、gate、harness、evals 與上線 | 想有系統學代理工程的人 |
| 專題手冊 | 5 本，共 44 頁 | 知識圖譜、Jev 決策模型、harness、loop、evals | 代理已上線、某一層出問題的人 |
| 第二大腦專案 | 10 個章節 | 用純 Markdown 讓代理整理個人知識庫 | 想找專案練手或整理筆記的人 |
| 工具包 | 課程外掛，另有 18 個 skills、72 個 slash commands、6 個 subagents | 對應課程練習與第二大腦維護 | Claude Code 使用者 |
| 資源清單 | 114 筆 | 每筆附選入理由，網站可篩選 | 想追工具與論文的人 |

README 寫明不需要註冊、不用安裝就能閱讀。網站把每一頁、每個名詞和工具畫成一張可拖曳的 3D 關係圖，點一個節點就能看它連到哪些頁面。網站需要 JavaScript，瀏覽器跑不動時，直接讀 GitHub 的 docs 資料夾也是同一份內容。

## 7 模組代理課程：從單一提示一路做到上線

課程的主軸是作者說的「模型周圍的五層」：context、loop、gate、harness、evals，前面加上講整體地圖的第 0 模組，最後是講上線維運的第 6 模組。每個模組 3 課，模組 1 到 5 的第三課都是在你自己的專案裡動手做的練習頁；第 0 模組的第三課討論何時該改用固定工作流，第 6 模組則以一天的行動計畫收尾。

| 模組 | 程度 | 學什麼 | 第三課做什麼 |
| --- | --- | --- | --- |
| 0 地圖 | 初階 | 代理的定義、五層架構、什麼情況改用固定流程 | 判斷手上的任務該用代理或工作流 |
| 1 Context | 初階 | 模型怎麼讀 context，system prompt、工具、歷史、結尾四個位置各放什麼 | 稽核並重整一個真實代理的 context |
| 2 Loop | 中階 | 迴圈四要素：目標、外部檢查、停止規則、預算 | 先過濾、短迴圈、再退回的上線模式 |
| 3 Gate | 中階 | 在昂貴模型前面放便宜的分類器 | 標註幾百筆例子，先訓練一個基準 |
| 4 Harness | 進階 | 圍住代理的四道環：隔離、引導、感測、權限 | 一步步加固一個寫程式代理 |
| 5 Evals | 進階 | 軌跡上的行為檢查、端到端評分、LLM 評審與黃金測試集 | 一個下午做出最小評測組 |
| 6 Production | 進階 | 從原型到上線，監看行為、成本與風險 | 把整門課壓成一天的行動計畫 |

最值得先讀的是第 6 模組的〈The Day-One Plan〉，它把整門課濃縮成一個工作天能做完的五件事。作者寫明每件事都不需要新的基礎設施，也都能在下一次讓代理無人看管執行之前完成。

第一件事是把每次都不變的角色、規則與輸出格式集中成一段逐字相同的 system prompt，行為會更穩定，也能吃到 prompt caching 的折扣。第二件事是替代理設回合上限與金額上限，碰到任一條就明確結束並保存紀錄。

第三件事是挑出系統最常做的一個判斷，人工標註 200 筆真實例子，讓這個判斷的準確率可以量測。第四件事是讓代理用一個不能刪除、不能付款、沒有管理權限的帳號執行。第五件事是把最近 5 次出錯寫成測試案例，之後每次改提示詞都先跑一遍。

這五步對台灣團隊的參考價值在於成本低。代理一旦出事，若沒有上限、權限與測試紀錄，很難說清是哪一步錯了；先把這三樣補齊，之後要換模型或改流程，才有數據可以比較前後差異。

## 5 本手冊與第二大腦專案：哪一層出問題就翻哪一本

5 本手冊各深挖一層，定位是查閱用的參考書，每本最後都安排 3 個循序的實作，README 的說法是每本都以一個晚上做得完的實作收尾。例如 Agent harnesses 手冊有一個用大約 70 行 Python 寫出代理迴圈的練習，Eval engineering 手冊最後教你用 GitHub Actions 替每個 pull request 把關。

第二本 Jev engineering 需要特別說明。Jev 是 TypeSafe 推出、回傳結構化決策而非一段文字的決策模型，指南寫明它在 2026 年 9 月仍是候補名單制的搶先體驗，手冊依 9 月 21 日的公開資訊撰寫。手冊也安排了不必等到帳號就能先跑的實作，拿不到存取權的讀者可以只讀觀念。

![Obsidian 官方橫幅圖](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai100-022-img1-1.png)

這是 Obsidian 的官方橫幅，不是 Second Brain OS 的畫面；放在這裡是因為第二大腦的 Setup 章節以 Obsidian 當瀏覽與關係圖工具，但指南說它不是必要條件，資料本身仍是一般 Markdown 檔（圖片來源：Obsidian 官方）。

第二大腦專案是整份指南最容易上手的實作。做法是把你收集的文章、影片逐字稿、PDF 與聊天紀錄丟進 raw 資料夾，由代理整理成 wiki 資料夾裡一頁一個概念、彼此連結的頁面，之後直接問這個知識庫，答案會引用你自己的頁面。

指南替這個專案定了三條規則：新資料沒有連到其他頁面就不算整理完成；新舊說法衝突時兩邊都保留，並註明日期與來源；在真的需要之前不架向量資料庫。第三條對個人使用者很實際，少一套基礎設施，也少一筆雲端費用。

時間預期也寫得很直白。指南的 FAQ 說，第 2 到第 4 週會看到第一次實質回報，大約第 6 個月才會到使用者口中「這才是重點」的狀態。想三天就見效的人，要先調整期待。

README 也列出其他第二大腦實作供比較，其中兩個站上介紹過，想看不同設計取捨可以對照讀：

延伸閱讀： [obsidian-wiki 是什麼？照 Karpathy 做法讓 AI 代理幫你寫 Obsidian 第二大腦](https://www.aiposthub.com/obsidian-wiki-karpathy-llm-wiki-ai-agent-second-brain-20261210/)

延伸閱讀： [claude-obsidian 是什麼？1.7 萬星外掛讓 Claude Code 整理第二大腦](https://www.aiposthub.com/claude-obsidian-ai-second-brain-claude-code-plugin-guide-20261212/)

## Second Brain OS 學習路線：依程度挑讀法，130 頁不必全讀

README 把所有頁面依閱讀順序分成三級：初階 30 頁、中階 47 頁、進階 53 頁，合計 130 頁。代理課程貫穿三個等級，第二大腦專案落在初階到中階，手冊集中在進階。依你的起點挑一條路線，會比從頭讀到尾有效率。

| 你的狀況 | 建議順序 | 可以先跳過 | 時間粗估 |
| --- | --- | --- | --- |
| 用過 ChatGPT，沒做過代理 | 〈What an agent is〉，接著模組 0、1，再讀第二大腦 Concepts 與 Setup | 5 本手冊 | 約 2 週，每週 3 到 4 小時 |
| 每天用 Claude Code 的工程師 | 模組 0 快速掃過，模組 2 到 5 每週一個，最後做 Day-One Plan | 第二大腦的匯入章節 | 約 4 週 |
| 代理已上線、某一層出狀況 | 直接翻對應手冊，再讀模組 6 | 初階頁面 | 每本的實作以一晚為單位 |
| 想整理筆記的非工程師 | 第二大腦 Concepts、Setup、Ingestion、Retrieval | 模組 3 到 5 與手冊 | Setup 一晚，之後每週維護 |

表格的時間是本站依頁數與指南說法粗估。指南只寫明 Setup 九個步驟約一個晚上、每本手冊的實作約一個晚上、最小評測組約一個下午，實際速度取決於英文閱讀量，以及你要不要在自己的專案上做練習。

先備條件有三項。第一是英文閱讀，全站目前沒有中文版；第二是基本終端機操作，會用 git clone、cd、cp 就夠；第三是能跑 Claude Code 的帳號。初階頁面寫明不需要代理經驗，手冊實作則多半要寫 Python。

讀完模組 4 想再補 harness 的實作，站上介紹過另一門取材角度不同的開源免費課，可以交叉對照：

延伸閱讀： [Harness Engineering 是什麼？GitHub 破 2.6 萬星免費入門課懶人包：2026 AI 工程師必修的代理工具調度、沙盒與評測工程實戰](https://www.aiposthub.com/learn-harness-engineering-26k-stars-ai-agent-course-guide-20261126/)

## 安裝與上手：先讀網頁，再裝課程外掛與第二大腦範本

![Claude Code 官方橫幅圖](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai100-022-img2.jpg)

這是 Anthropic 的 Claude Code 官方橫幅，不是 Second Brain OS 的畫面；放在這裡是因為課程外掛、第二大腦範本與 18 個 skills 都以 Claude Code 為執行環境（圖片來源：Anthropic 官方）。

只想讀內容，打開 secondbrainos.dev 或 GitHub 的 docs 資料夾即可。要在自己的專案練習，才需要裝課程外掛；這個 repo 本身就是一個 Claude Code 外掛市集，加入一次之後安裝需要的外掛：

```bash
claude plugin marketplace add undefined-ui/second-brain-os
claude plugin install agents-course@second-brain-os
```

外掛裡每個工具對應一個模組的練習頁。context-audit 量測 context 的四個位置，goal-test 把任務寫成可測試的完成條件，gate-check 找出不需要大模型的判斷，harness-audit 列出代理出錯時的影響範圍並排出補強順序。

evals-bootstrap 把真實失敗轉成測試案例，loop-critic 則是在乾淨 context 裡檢查迴圈結果的子代理。這些技能都是一般的 SKILL.md 檔，外掛說明寫到，複製到 ~/.claude/skills/ 或其他支援 Agent Skills 格式的工具也能用。

第二大腦的起手式是把範本資料夾複製到家目錄，把 skills、commands、agents 與 scripts 放進對應位置，最後在資料夾裡啟動 Claude Code：

```bash
git clone https://github.com/undefined-ui/second-brain-os.git
cp -r second-brain-os/vault-template ~/brain
mkdir -p ~/brain/.claude
cp -r second-brain-os/skills   ~/brain/.claude/skills
cp -r second-brain-os/commands ~/brain/.claude/commands
cp -r second-brain-os/agents   ~/brain/.claude/agents
cp -r second-brain-os/scripts  ~/brain/scripts
rm ~/brain/.claude/*/README.md ~/brain/scripts/README.md
cd ~/brain && claude
```

接著照 Setup 章節的 9 頁依序設定，指南估計打字約 20 分鐘，另外要留時間給第 4 步：讓代理訪談你，寫出每次都會讀的 CLAUDE.md。Windows 使用者遇到 python3 指令時，改打 python 即可。

| 項目 | 需要什麼 | 費用與限制 |
| --- | --- | --- |
| 閱讀指南 | 瀏覽器 | 免費，不需註冊 |
| 課程外掛與第二大腦 | Claude Code | Anthropic 官方文件寫明需 Pro、Max、Ultra、Team、Enterprise 或 Console 帳號，免費版 Claude.ai 不含 |
| 瀏覽筆記 | Obsidian、Logseq、Foam 或一般編輯器 | 指南說 Obsidian 不是必要條件 |
| 手冊實作 | Python、git，部分用到 GitHub Actions | 依模型呼叫量計費 |
| Jev 手冊 | TypeSafe 帳號 | 2026 年 9 月仍需排候補名單 |

執行成本指南沒給固定數字，FAQ 的說法是完全看用量：每天整理幾篇文章花費很小，一次匯入上千筆舊資料就不便宜，所以回填章節堅持分批進行，每批先看清楚成本再繼續。

## 適合誰、不適合誰：台灣讀者動手前的 4 個提醒

第一個門檻是語言。全站只有英文，術語密度又高，用瀏覽器翻譯能讀懂大意，但 gate、harness 這類詞翻成中文反而難懂，建議保留原文對照，之後讀官方文件也比較好接軌。

第二是工具綁定。課程外掛與第二大腦範本都為 Claude Code 而寫，習慣 Codex 或 Cursor 的讀者照樣能讀觀念。指南 FAQ 表示知識庫只是 Markdown 檔，技能是多家代理都讀得懂的 SKILL.md 格式，換工具時主要得改 CLAUDE.md 的檔名與寫法。

第三是時效。README 的「本月新增」清單標示 2026 年 11 月 1 日查核，其他資源清單的星數還是 9 月的數字，repo 最後更新也停在 11 月 3 日。AI 工具一個月就可能改版，清單當作起點即可，真的要採用某個工具前，回到原始頁面確認版本。

第四是權威性與隱私。它是個人專案，論點雖然附來源，仍不等同經過審查的大學教材。第二大腦會匯入聊天紀錄與郵件這類敏感資料，指南也專門寫了隱私章節，公司資料放進去之前，先確認公司的資安規範。

最適合的讀者，是已經會用 Claude Code、想補齊評測與權限觀念的工程師，以及想用代理整理大量閱讀筆記的研究者。只想學提示詞技巧的人，讀模組 0 和 1 就夠，其餘頁面的投入時間偏高。

## 常見問題（FAQ）

### Q1：Second Brain OS 是 MIT 出的免費課程嗎？

不是。它是 X 帳號 @undefinedKi 的個人開源專案，原始碼放在 GitHub 的 undefined-ui/second-brain-os。MIT CSAIL 在 2026 年 12 月 14 日於 X 分享推薦後才廣為流傳，內容並非 MIT 製作，也沒有經過 MIT 審訂。

### Q2：Second Brain OS 要錢嗎？需要註冊帳號嗎？

指南本身採 MIT 授權，網頁與 GitHub 都能免註冊閱讀。要做課程練習與第二大腦專案則需要 Claude Code，依 Anthropic 官方安裝文件，免費的 Claude.ai 方案不含 Claude Code，至少要 Pro 等付費方案或依 token 計費的 Console 帳號。

### Q3：完全不會寫程式，可以學 Second Brain OS 嗎？

可以從初階 30 頁讀起，README 標明初階不需要代理經驗。第二大腦的 Setup 章節也提供桌面版 Claude 的 Code 分頁做法，不熟命令列也能開始；中階之後的手冊實作多半要寫 Python，沒有程式基礎會比較吃力。

### Q4：一定要用 Obsidian 和 Claude Code 嗎？

Obsidian 不是必要的，指南 FAQ 說知識庫只是一個裝 Markdown 檔的資料夾，Logseq、Foam 或一般編輯器都能用。代理也能換成其他可以讀寫資料夾的工具，只是課程外掛與範本都為 Claude Code 寫成，換工具要自己調整設定檔。

### Q5：Second Brain OS 有中文版嗎？

2026 年 12 月 15 日查詢時，網站與 GitHub 都只有英文版。台灣讀者可以搭配瀏覽器翻譯，但建議保留 context、loop、gate、harness、evals 等原文術語，對照官方文件時比較不會混淆。

### Q6：讀完 Second Brain OS 大概要多久？

全站 130 頁，指南沒有給總時數。以本站粗估，只讀代理課程 21 課、每週一個模組，約需 7 週；想先求有感，可以照〈The Day-One Plan〉用一個工作天把五項設定做完。