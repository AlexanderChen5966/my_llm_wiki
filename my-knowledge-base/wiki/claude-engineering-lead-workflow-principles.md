---
title: Felix Rieseberg 工作術：Claude 工程主管的 AI 協作原則
date: 2026-06-15
tags: [ai/claude, pkm/workflow]
source: https://www.koc.com.tw/archives/felix-rieseberg-workflow ；https://www.bnext.com.tw/article/92896/claude-ambition-altitude-depth-range（2026-12-09 補充資料）
type: article
status: processed
asset_value: 78
---

Felix Rieseberg（Claude Cowork & Claude Code Desktop 工程主管）揭露的私房工作術。核心論點：**問題不在工具，而在想像力的缺口（Imagination Gap）**——你能想像 Claude 做到什麼的上限，決定了你能得到的幫助有多大。

## T（核心論點）

**抽象層上移（往上提一層）**是最核心的思維轉換：遇到繁複任務時，不要繼續手動做、也不要半自動做，而是停下來問：
1. *Claude 能做這個嗎？*
2. *我能建立一個系統，讓我永遠不需要再做這個嗎？*

從「控制每一行程式碼」轉型到「相信結果、設計系統」。

## B（適用場景）

**適用：**
- 評估某項重複任務是否值得委託或自動化
- 選擇模型（Sonnet vs Opus）
- 決定何時切換到 live artifacts + connectors 工作模式

**不適用：**
- 探索未知領域的第一次嘗試（先用 Opus，不要過早系統化）

## R（詳細原則）

### 1. Imagination Gap（想像力缺口）

大多數人 Claude 用不好，不是 Claude 不夠強，而是**想像不到 Claude 能做到什麼**。解法不是學更多技巧，而是刻意練習「想更大」——在腦中把 Claude 的能力邊界推得更遠。

### 2. 抽象層上移（往上提一層）

```
舊思維：「這件事很繁瑣，我用 Claude 一步一步做」
新思維：「這件事很繁瑣 → 停。Claude 能整個接管嗎？ → 能的話建立系統，永遠不再手動做」
```

Felix 的 anti-to-do list：不是記「要做什麼」，而是記「不應該再由我親自做的事」。每次發現自己在手動做可自動化的事，就加進這個清單，然後建系統。

### 3. Reverse Interview Method（逆向訪談）

不是你問 Claude 問題，而是**讓 Claude 問你問題**。先說「我想做 X，在你開始之前，你需要了解什麼？請列出問題」。這能快速暴露你沒想到的盲點，比自己寫詳細 prompt 更省力。

### 4. 模型選擇原則

| 情境 | 選擇 | 原因 |
|------|------|------|
| 問題定義清楚，需要執行 | Sonnet | 快速、成本低 |
| 問題模糊、尚未定義好 | Opus | 更善於探索、釐清問題 |

**先用 Opus 釐清問題，再用 Sonnet 執行**——不要在問題還模糊時就用 Sonnet，因為它會直接執行你說的（可能是錯的方向）。

### 5. Live Artifacts + Connectors

與其讓 Claude 產出「靜態文件」，Felix 偏好 **live artifacts**：
- 連接 Gmail → 能讀你的 email、分析模式
- 連接 Spotify → 能看你的收聽習慣
- 連接 Notion → 能讀你的筆記庫

這讓 Claude 的輸出從「通用建議」變成「基於你真實資料的建議」，信噪比大幅提升。

### 6. 相信結果，不管過程

從「控制 Claude 怎麼寫每一行 code」轉型到「告訴 Claude 目標，讓它決定怎麼到達」。這需要：
- 清晰的驗收標準（怎樣算「成功」）
- 願意接受 Claude 的路徑和你預想的不同

## C（關鍵行動）

- [ ] 建立自己的 anti-to-do list：記錄「我不應該再手動做的事」
- [ ] 下次遇到繁瑣任務，先問「能往上提一層嗎？」再行動
- [ ] 試用 Reverse Interview Method：讓 Claude 先問你問題

## 補充資料

**2026-12-09 補充（來源：數位時代〈別讓AI只做雜事！Anthropic主管公開「野心提示詞」3招，如何徹底釋放Claude極限？〉，李先泰整理，2026-11-03，https://www.bnext.com.tw/article/92896/claude-ambition-altitude-depth-range）**

> 🔴 **二手整理**：轉述 Felix 2026-10-13 部落格〈How to be more ambitious: A tutorial for humans with models〉（https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/ ），**文末自註「本文初稿為 AI 編撰」**；本庫**未回 Felix 原文核對**，「廣度」那段提示詞是媒體依其方法自擬、非原文。文末業配與本主題無關，略過。

- **四個方向：速度／高度／深度／廣度**。速度＝把既有工作做快；**高度**即本條第 2 節「抽象層上移」——交代想要的結果而非任務（例：從逐一修當機改成「讓 App 保持不當機」），且要先改造流程（讓 Claude 自己抓當機報告、對應 git commit、給三平台電腦重現與驗證）；判準：「工作成果需要開會討論」就值得拉高度
- **深度（新）**：叫模型「扮演專家」通常只換用詞、做法沒變。前置提示詞：要「更深的版本而不是更大的版本」，改寫前先說出（1）頂尖專業者會做但我沒要求的事（2）他們會從哪份**最原始的材料**著手（3）具體方法與工具（4）除了你和我之外，什麼能證明結果是對的——再據此改寫我的提示詞
- **深度五技巧**：堅持業界頂尖工具（Markdown 表格→資料庫＋統計模型）；訂不合理目標並說它合理（10 秒→200 毫秒）；拿原始資料**反驗假設**（「請從原始資料重現『流失是 onboarding 問題』這個結論」）；產出新知識（建客戶模擬找最早流失訊號，並在沒看過的資料上驗證）；**找外部裁判**——2026-10 時他仍堅持不讓 AI 自評，最好是 AI 能自己執行、立刻拿到回饋的工具
- **廣度（新）**：先**把名詞換成動詞**（「季度簡報」→「30 分鐘內讓一群忙碌的人相信一個因果故事並在不確定中做決定」，出自《The Art of Innovation》），再組跨領域團隊（分析師、記者、編輯；上台加動態與音效設計師；紅隊找做空投資人、鑑識會計師）；🔴 要求的是**照該領域的做法查**，只模仿口吻只會讓對話變怪
- **限制**：三招都假設 AI 有能自行裝軟體的電腦、並透過 MCP 等接得到原始資料；只在對話框貼幾段文字做不到深度；較適合有明確最終目標的工作，創作類較不適用

**2026-12-15 補充（來源：數位時代〈AI能做的事，比你想的更多！3個提問方向，找出以前做不到的工作新解法〉，韋惟珊，一天一AI，2026-12-07，https://www.bnext.com.tw/article/93371/ai-workflow-new-solutions）**

> ⚠️ 二手整理、未附原始出處連結；作者只做了一個小測試（見下）。檔尾業配與付費服務推廣與本主題無關，略過。

- **把三位工程師的說法並列成三個交辦提問方向**（Rieseberg 那招即上一則的「高度」）：① **追著瓶頸問**（Addy Osmani）——報表 5 分鐘做好，但前面收資料、後面主管審核要半天，再加快也省不了多少；可問「如果要快 10 倍，流程哪一步會先卡住？哪些步驟能合併、取消或重新設計？」② **交代結果而非任務**（Rieseberg：逐一修當機 → 讓 App 不再當機）；可問「做完這件事，我真正希望改變什麼？有沒有更有效的解法？」③ **用大膽目標挑戰假設**（Lauren Tan，原文寫「SpaceXSI 工程師」，未核對）——提示詞可以「有點妄想」，例如快 100 倍；AI 說做不到時，追問哪些限制來自資料、工具或權限不足，哪些只是沿用舊習慣
- **作者唯一的實測**：「共用資料夾很亂，怎麼快速分類」改成「讓同事 30 秒內找到正確版本」後，AI 的提案從分類資料夾轉向文件索引、搜尋方式與版本管理
- **省下的時間補回以前省略的步驟**：可問「這份工作有哪些重要步驟常因時間或成本被省略？現在能多做的話建議補什麼？」（例：企畫多看跨產業案例、比較多種策略、執行前先找盲點）
- **目標放大，驗收標準要先訂**：別讓 AI 替自己打分數（同上一則的「外部裁判」），提供原始資料、說明怎樣算成功，再找真人試用或對照數字（例：找幾位同事實測 30 秒能否找到）；開始前可先請 AI 定義成功標準、需要的資料、驗證方法與哪些步驟要由人確認。作者也提醒：AI 一口氣產出 10 倍成果，可能只是多出 10 倍要善後的工作
- 「交代結果而非方法」的另一個實例見 [[claude-for-excel-formula-dashboard-outcome-prompting]]；主管交辦不清時的提問法見 [[ai-prompts-for-unclear-boss-instructions]]

## 相關連結

- [[loop-engineering-6-components]] — Loop Engineering：系統化自動化的具體方法
- [[claude-code-advanced-workflow]] — Boris Cherny 進階工作術（Anti-to-do list 的技術實作）
- [[agentic-engineering-mindset]] — Agentic Engineering 哲學（角色轉型）
- [[synthesis-agentic-engineering]] — 執行者→監督者的完整轉型框架
- [[claude-code-goal-command]] — /goal 指令（「相信結果」的技術實作）
