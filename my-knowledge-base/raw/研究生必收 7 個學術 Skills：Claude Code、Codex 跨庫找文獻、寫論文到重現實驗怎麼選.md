---
title: "研究生必收 7 個學術 Skills：Claude Code、Codex 跨庫找文獻、寫論文到重現實驗怎麼選"
source: "https://www.aiposthub.com/claude-code-codex-academic-skills-paper-search-roundup-20261215/"
author:
  - "[[Philo]]"
published: 2026-12-16
created: 2026-12-17
description: "整理 7 個能裝進 Claude Code、Codex 的開源學術 Skills：paper-search-pro 一次搜五個文獻資料庫並產出 BibTeX，PaperSpine 從資料寫出附證據的論文草稿，labrat 讓代理重現 ML 論文。附星數、安裝門檻、繁中支援與適合誰。"
tags:
  - "clippings"
status: "inbox"
---
期末報告和寒假論文進度一起壓上來時，最耗時的常是找文獻：同一組關鍵字要在 PubMed、arXiv、Semantic Scholar 各查一次，再逐篇整理進書目軟體。把學術 Skills 裝進 Claude Code 或 Codex，代理就能照固定步驟搜尋、篩選，最後匯出 BibTeX。

這類技能包最近在 X 上討論度很高，但名字相近的專案不少。我們回頭用 GitHub API 逐一核對，挑出 7 個今天就能下載的專案，星數、授權與更新日期都以 2026 年 12 月 15 日查到的數字為準。

7 個專案的分工差很多：有的專攻跨資料庫找文獻，有的把研究拆成八個階段並設人工把關點，也有專門讓 AI 重現機器學習論文的。先看懂每個工具卡在研究流程的哪一段，才不會裝了一堆用不到的指令。

這些 Skills 都不會替你判斷研究結論對不對。它們真正能幫上忙的地方，是把搜尋條件、引用來源和實驗設定都留下紀錄，讓你和指導教授事後查得到每一步怎麼來。

## 7 個學術 Skills 一覽：星數、授權與最近更新

7 個專案都放在 GitHub，本身不收費。下表的星數與日期來自 GitHub API，「最近動態」寫的是最新版本或主分支最後一次提交。

| 專案 | GitHub 星數 | 授權 | 主要用途 | 最近動態 |
| --- | --- | --- | --- | --- |
| paper-search-pro | 299 | Apache-2.0 | 跨五個開放資料庫找文獻，輸出單一 HTML 報告 | v2.5.0 於 2026-09-30 發布，最後提交 11-03 |
| agent-research-skills | 502 | GitHub 未標示 | 31 個技能，從文獻搜尋寫到 Beamer 簡報 | v1.0.0 於 2026-02-22 發布，2 月 27 日後未再提交 |
| ai-research-skills | 740 | MIT | 17 個技能對應八個研究階段 | 12-14 仍有提交，同步 research-hub v1.11.0 |
| qinyan-academic-skills | 1,103 | MIT | 18 類、187 個技能 | 最後提交 2026-07-20 |
| codex-claude-academic-skills | 6,703 | MIT | 論文寫作、學術 Word／PPT、科研計算 3 個技能 | 11 筆提交全在 2026-05-14 當天，之後未再更新 |
| PaperSpine | 6,589 | MIT | 從研究問題或資料產出附證據的論文草稿 | v6.0.0-beta.2 於 11-14 發布，仍是預覽版 |
| labrat | 505 | MIT | 重現 ML 論文、在同一 epoch 比較實驗 | v2.2.0 於 11-28 發布 |

星數最高的 codex-claude-academic-skills，所有提交都集中在 5 月 14 日建立當天，之後就沒再更新，代表星數反映的是關注度，跟有沒有人維護是兩回事。要長期依賴的話，ai-research-skills 和 labrat 這兩個近一個月仍有更新的專案比較讓人放心。

agent-research-skills 在 GitHub 上沒有標示授權，法律上等於沒有明確允許修改或再散布。自己試用問題不大，但要改寫後放進實驗室共用，最好先向作者確認。

## paper-search-pro：一次搜五個資料庫，還會寫 WOS 與知網檢索式

paper-search-pro 會同時查 OpenAlex、Semantic Scholar、CrossRef、PubMed 和 arXiv 五個開放來源。

用中文提問時會加查中國社會科學院主導的 NSSD 與中華醫學會的 yiigle；AI 主題則加查 OpenReview，補上 ICLR、NeurIPS、ICML 的錄用資訊。

判斷哪些論文相關，交給代理自己的模型來做，每一輪最多開 5 個平行子代理分類。因為代理本身就是語言模型，不需要另外申請 OpenAI 或其他模型的 API key。

Web of Science、Scopus、Embase、知網和萬方這類要付費登入的資料庫，它不會去爬。它的做法是替每個平台寫一份可以直接貼上的專業檢索式，並標出哪些地方還要人工檢查；README 也明說這只是初稿，不能直接當定稿交出去。

搜尋深度分成四級，預設是 Standard。在提問裡寫「系統性回顧」這類字眼，會自動換到對應等級。

| 等級 | 執行時間 | 篩選論文數 | 適合情境 |
| --- | --- | --- | --- |
| Quick | 5–8 分鐘 | 20–60 篇 | 寫 proposal 前先摸清楚主題 |
| Standard | 10–17 分鐘 | 60–180 篇 | 課堂報告、論文章節的背景文獻 |
| Deep | 30–45 分鐘 | 180–400 篇 | 寫綜述、需要完整涵蓋 |
| Audit | 2–3 小時 | 400–1000 篇以上 | 系統性回顧，附 PRISMA-S 16 項揭露紀錄 |

![paper-search-pro 官方範例報告的 Findings 分頁，論文依相關程度分層，並標出 JCR 分區與被引次數](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai100-065-img1-1.png)

paper-search-pro 官方範例報告的 Findings 分頁，論文依相關程度分層並標出 JCR 分區（圖片來源：paper-search-pro 官方 GitHub）

每次搜尋會在目前資料夾產生一組檔案：瀏覽器直接開的 report.html、給 Zotero 和 Mendeley 匯入的 papers.bib、給 EndNote 的 papers.ris、試算表用的 papers.csv，以及約 300 字的摘要。每篇論文也會標上中科院、JCR、SJR 三種期刊分區。

安裝方式是把專案 git clone 到代理的 skills 資料夾，例如 Claude Code 的 `~/.claude/skills/paper-search-pro`，Codex 則是 `~/.codex/skills/paper-search-pro`。

下載後用 pip 安裝 `scripts/requirements.txt`。需要 Python 3.10 以上。

資料來源的設定都免費，README 估計約 15 分鐘：OpenAlex 和 Semantic Scholar 要申請 key，PubMed 要 NCBI 帳號，arXiv 不用註冊，CrossRef 只要填 email。某個來源額度用完時，搜尋會自動改用另一個來源繼續跑。

台灣使用者要注意，它的中文來源都是中國大陸的資料庫，README 沒有提到華藝或臺灣博碩士論文知識加值系統。中文提問時報告介面會切成中文，README 則只有英文與簡體中文版。英文期刊論文查得很完整，國內文獻還是得自己補查。

## 全流程技能包：agent-research-skills、ai-research-skills、沁言怎麼分

agent-research-skills 有 31 個 Claude Code 技能，分成 Phase 0 到 6：研究發想、方法設計、實驗流程、寫作、圖表與引用、LaTeX 編譯、審查潤稿。

比較實用的是 ICML、ICLR、NeurIPS、AAAI、ACL 的會議模板檢查、用 NeurIPS 審查表模擬三位審稿人，以及把論文轉成 Beamer 簡報。

它用 `npx skills add lingzhi227/agent-research-skills -g -a claude-code` 安裝，一定要加 `-g` 全域安裝，因為腳本寫死了 `~/.claude/skills/` 路徑。

Semantic Scholar key 是選配，存進 `~/keys.md` 可以提高搜尋額度。2 月之後就沒再更新，適合會自己改腳本的人。

ai-research-skills 把 17 個技能對應到八個研究階段，從找文獻、找研究缺口、定研究問題，一路到投稿與回覆審稿意見。每個階段交給下一階段的是固定格式的 YAML 檔，格式不對時下游技能會拒收，避免錯誤一路傳下去。

![ai-research-skills 官方流程圖，把 17 個技能對應到從找文獻到投稿的八個研究階段](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai100-065-img2.png)

ai-research-skills 把 17 個技能對應到八個研究階段，下方列出跨階段共用的工具（圖片來源：ai-research-skills 官方 GitHub）

它的特色是人工把關點：唯讀或可復原的步驟自動往下跑，但寫入外部系統、刪除技能、接受語意判斷和正式發布，都要人來決定。Claude Code 用兩行指令就能裝好 12 個技能的 research-workspace：

```bash
claude plugin marketplace add WenyuChiou/ai-research-skills
claude plugin install research-workspace@ai-research-skills
```

需要寫稿、管 Zotero 或把工作分給 Codex 時，再另外加裝對應外掛；Zotero 外掛要先在桌面版開啟本機 API。它有繁體中文 README，也能接 Obsidian 和 NotebookLM。

作者在限制說明裡寫明，這套技能由一位研究生組裝測試，偏重水資源與代理人模型領域，還沒在社會科學、ML 或臨床寫作驗證過。

沁言學術 qinyan-academic-skills 走的是大而全路線：18 類共 187 個技能，涵蓋生物資訊、藥物發現、臨床醫學、材料科學、金融資料等。招牌是 5 個 Nature 風格技能，分別負責寫作、潤稿、投稿前審查、出圖和統計報告；README 也聲明它和 Nature 出版集團沒有關係。

它用一支 install.sh 安裝，可以只裝一類或一個技能，也能用 `--tool codex` 裝給 Codex。

安裝程式支援 Claude Code、Cursor、Codex、Gemini CLI、OpenClaw 和 OpenCode。腳本需要 Bash、Git 和 curl，Windows 要在 WSL 或 Git Bash 裡跑。

```bash
curl -fsSL https://raw.githubusercontent.com/LeonChaoX/qinyan-academic-skills/main/install.sh \
  | bash -s -- --skill qinyan-nature-writing
```

其中的 qinyan-paper-search 是透過沁言平台的 API 搜尋 Google Scholar、PubMed、arXiv 和萬方，要先到平台申請 `QINYAN_API_KEY`，README 沒寫收費方式。這套也有繁體中文 README。

## 寫論文與做簡報：codex-claude-academic-skills 與 PaperSpine

codex-claude-academic-skills 只有 3 個技能，README 寫明是為中國科研工作者設計。research-writing-skill 負責寫論文各章節和回覆審稿意見，規則寫明不編造資料、DOI 與實驗結果，並把資訊分成原文、使用者確認、推論和建議四類。

office-academic-skill 能把 PDF 論文整理成 Word 文獻閱讀報告，或做組會、開題、口試用的 PPT，產出的是可以再編輯的.docx 和.pptx。

scientific-toolkit-skill 則處理 MATLAB 和 Python 的模擬、訊號處理與論文配圖，README 寫明是以光電資訊科學與工程領域為主。

安裝是把三個資料夾複製到 `~/.claude/skills/` 或 `~/.codex/skills/`。要注意 README 的安裝指令還留著「你的用户名」佔位字，資料夾名稱也寫成 claude-academic-skills，實際要改成 `zLanqing/codex-claude-academic-skills`。

這套技能預設用中文寫作，但 README 和規則都是簡體。台灣研究生要用的話，記得在提示裡指定繁體中文與台灣學術用語，不然產出的報告和投影片會是簡體字。

PaperSpine 想做的是從研究問題、資料或一份草稿出發，產出一篇可以編輯、每個主張都查得到證據的論文。它分成研究設計、仿寫、出圖、審查、交付 5 個階段技能，可以一次跑完全流程，也能單獨呼叫，例如只用 `$paper-spine-followwriting` 參考範本論文改寫結果段落。

這裡的仿寫是借用參考論文的結構和寫法，結論仍要來自你自己的分析。README 的示範用 NOAA 42 個大西洋颶風季的公開資料，從分析、出圖一路寫成論文，並附上論文原始檔與分析程式碼。

安裝方式比較特別：先下載 ZIP，用官方提供的 SHA-256 核對檔案，再用 `python -B edition_manager.py install` 安裝，需要 Python 3.12 以上。

預設裝進 Codex 的技能資料夾，其他代理要用 `--skills-root` 指定路徑；另外的網頁工作台只支援 Windows x64 並需要 Codex CLI。

目前最新的 v6.0.0-beta.2 在 GitHub 上標為預覽版，README 有簡體、日文、韓文等版本，沒有繁體中文。正式交出論文前，記得先確認系所與期刊對生成式 AI 的使用規範。

## labrat：讓代理照 ML 研究員的習慣重現論文

labrat 鎖定跑機器學習實驗的人，有 11 個技能：找文獻、重現論文、設計消融實驗、啟動訓練前的檢查清單、除錯、在同一個 epoch 比較兩組實驗、檢查資料集偏差、核對論文數字和程式碼是否一致、寫論文、準備審稿回覆，以及初始設定。

作者 Fatih Cagatay Akyon 說這些規則來自他 2,200 多次 Claude Code 與 Codex 工作階段，每條防護都對應一次真實失誤。README 舉的例子包括：代理沒比對設定檔就重跑 50 小時的訓練，浪費三天；記錯路徑執行 `rm -rf`，刪掉本機的模型檢查點。

Claude Code 用兩行指令就能安裝：

```bash
claude plugin marketplace add fcakyon/labrat
claude plugin install labrat@labrat
```

Codex 則改用 `codex plugin marketplace add fcakyon/labrat` 與 `codex plugin add labrat@labrat`。Cursor 和 Antigravity CLI 也有對應指令，Claude.ai 與 Claude Desktop 則要付費方案才能裝。

每個工具都拿到同樣的 11 個技能，但對照實際檔案檢查每個結論的研究同儕 hook，以及通知功能，只在 Claude Code 能用。找論文的技能另外需要 Paper Search CLI，要先裝 uv 和 Python 3.10 以上。從 phd-skills 外掛轉過來的使用者，要先移除舊外掛再裝。

## 安裝門檻一覽：Python 版本、API key 與作業系統

7 個專案都不收授權費，真正的花費在 Claude Code 或 Codex 的方案用量。paper-search-pro 的 Audit 等級一次要跑 2 到 3 小時，跑越久，消耗的代理用量也越多。

| 專案 | 安裝方式 | 執行需求 | 要申請的帳號或 key |
| --- | --- | --- | --- |
| paper-search-pro | git clone 到 skills 資料夾，再用 pip 裝套件 | Python 3.10 以上 | OpenAlex、Semantic Scholar key，NCBI 帳號，皆免費 |
| agent-research-skills | npx skills add，必須全域安裝 | Python 3；解析 PDF 要 PyMuPDF | Semantic Scholar key 選配 |
| ai-research-skills | claude plugin 指令 | 進階流程要 pip 裝 research-hub-pipeline | Zotero 外掛要開本機 API |
| qinyan-academic-skills | curl 下載 install.sh | Bash、Git、curl；Windows 用 WSL 或 Git Bash | 沁言論文搜尋要 QINYAN\_API\_KEY |
| codex-claude-academic-skills | 手動複製資料夾 | 依技能需要 Python 或 MATLAB | README 未要求 |
| PaperSpine | 下載 ZIP，核對 SHA-256 後用管理程式安裝 | Python 3.12 以上；網頁工作台限 Windows x64 | README 未要求 |
| labrat | claude 或 codex plugin 指令 | 找論文要 Paper Search CLI、Python 3.10 以上 | README 未要求 |

用 `curl … | bash` 安裝等於直接執行別人的腳本。沁言的 README 自己也提醒，環境要求比較嚴格的話，先打開 install.sh 看過再執行；學校或實驗室的共用電腦，最好先問過管理者。

## 台灣研究生怎麼挑：誰適合、誰先別裝

挑選的關鍵是你卡在哪一段。下表依常見情境整理，同一個人可以組合兩三個一起用，例如先用 paper-search-pro 找文獻，再交給 ai-research-skills 整理研究缺口。

| 你的情境 | 先試哪一個 | 原因 |
| --- | --- | --- |
| 要寫系統性回顧或醫護公衛論文 | paper-search-pro | Audit 等級附 PRISMA-S 紀錄，會查 PubMed 並用 MeSH 詞彙 |
| 想看繁體中文說明、要完整流程 | ai-research-skills | 有繁中 README，關鍵步驟停下來等人確認 |
| 生醫、化學、材料等特定領域 | qinyan-academic-skills | 187 個技能可以只裝需要的那一類 |
| 投 AI 會議、用 LaTeX 排版 | agent-research-skills | 內建多個 AI 會議模板與模擬審稿 |
| 要做口試 PPT 或文獻閱讀報告 | codex-claude-academic-skills | 直接產出可編輯的 Word 和 PowerPoint |
| 手上有資料、想從分析寫到論文 | PaperSpine | 每個主張都附上資料與程式碼出處 |
| 每天跑模型訓練與比較實驗 | labrat | 啟動前檢查、同 epoch 比較，減少白跑 |

先別裝的人也很明確。還沒有 Claude Code 或 Codex 方案、不想碰終端機的人，這 7 個專案都會卡在安裝那一步。主要查國內中文文獻的人，也還是得回到華藝和臺灣博碩士論文系統。

系所或指導教授限制 AI 參與寫作的話，可以只用找文獻與整理書目的部分，把寫作類技能留著不裝。

## 站上已寫過的學術工具

有幾個熱門的學術技能包，站上已經單篇介紹過，這次不重寫。想比較的話，可以從這張表直接跳過去。

| 工具 | 特色 | 站內介紹 |
| --- | --- | --- |
| Academic Research Skills | 6 萬星論文技能包，能查假引用 | [Academic Research Skills 怎麼用？6 萬星 Claude Code 論文技能包查假引用](https://www.aiposthub.com/academic-research-skills-claude-code-paper-guide-20261210/) |
| scientific-agent-skills | 科研與生物資訊專用 | [scientific-agent-skills 是什麼？開源科研與生信專用 Agent 技能包，讓 AI 寫碼代理直接操作實驗評估與資料庫](https://www.aiposthub.com/tyche-mkr-scientific-agent-skills-bioinformatics-pipeline-20261207/) |
| AlterLab-Academic-Skills | 文獻比對與實驗腳本 | [AlterLab-Academic-Skills 是什麼？研究生與工程師必收開源論文研究技能庫，自動化文獻比對與實驗腳本](https://www.aiposthub.com/alterlab-academic-skills-literature-review-agent-workflows-20261207/) |
| DeepPaperNote | 單篇論文精讀成 Obsidian 筆記 | [DeepPaperNote 是什麼？論文精讀 skill 一句話產出附圖 Obsidian 筆記](https://www.aiposthub.com/deeppapernote-paper-reading-skill-obsidian-notes-guide-20261212/) |
| ScienceMadeReadable | 兩億筆論文資料搜尋與引用查核 | [ScienceMadeReadable 論文搜尋解析：兩億筆資料如何接上 AI，引用怎麼查](https://www.aiposthub.com/sciencemadereadable-paper-search-citation-verification/) |

## 常見問題（FAQ）

### Q1：這 7 個學術 Skills 要付費嗎？

專案本身都在 GitHub 免費下載，費用來自 Claude Code 或 Codex 的方案用量。另外，沁言的論文搜尋技能要申請平台 API key，README 沒寫價格；labrat 若裝在 Claude.ai 或 Claude Desktop，需要付費方案。

### Q2：只有 Codex、沒有 Claude Code，可以用哪些？

paper-search-pro、qinyan-academic-skills、codex-claude-academic-skills、PaperSpine 和 labrat 都寫了 Codex 的安裝方式，PaperSpine 預設就裝進 Codex。

ai-research-skills 要手動把 SKILL.md 放進 Codex 的技能資料夾；agent-research-skills 的腳本寫死 Claude Code 路徑，最適合 Claude Code。

### Q3：paper-search-pro 能查華藝或臺灣博碩士論文嗎？

README 沒有列出這兩個資料庫。它的中文來源是 NSSD 和 yiigle，也只為知網、萬方等平台產生檢索式。台灣的學位論文與國內期刊，目前仍要自己到華藝和臺灣博碩士論文系統查。

### Q4：AI 找來的文獻會不會是編造的？

paper-search-pro 的論文都從 OpenAlex、PubMed 等資料庫 API 抓回，附有可查的書目資料，跟讓聊天機器人憑記憶列書單不一樣。不過分類和摘要仍是模型寫的，引用進論文前還是要打開原文確認內容。

### Q5：Windows 電腦能裝嗎？

多數可以，但條件不同。qinyan-academic-skills 的安裝腳本要在 WSL 或 Git Bash 裡跑；ai-research-skills 在 cmd.exe 要一行一行貼指令；PaperSpine 的網頁工作台目前只支援 Windows x64，並需要 Codex CLI。

### Q6：只想先裝一個，選哪個？

主要時間花在找文獻，就先裝 paper-search-pro，跑一次 Standard 等級看報告合不合用。想要繁體中文說明和有人工把關的完整流程，選 ai-research-skills；跑 ML 實驗的人則直接裝 labrat。