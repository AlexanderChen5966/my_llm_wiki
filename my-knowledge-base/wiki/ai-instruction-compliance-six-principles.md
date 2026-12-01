---
title: 讓 Claude Code／Codex／Antigravity CLI 遵守指示的 6 原則：三家 CLI 實測（指示位置、快取、SKILL）
date: 2026-12-01
tags: [ai/prompt-engineering, ai/claude, ai/agent]
source: https://codelove.tw/@tony/post/x0nRDa（小編精選技術文章翻譯，2026-10-19；原文 https://qiita.com/songchong/items/351a939e2e1b673c2929 ，IT 連攜地圖編輯部）
source_2: https://codelove.tw/@tony/post/3KK503（同系列〈別再每次都把資料貼給 AI！善用檔案、SKILL 與 AGENTS.md，Token 計費最高可減少 6 成？實測 6 種方法〉，2026-10-26；原文 https://qiita.com/songchong/items/235bed0f8c72f268477e ；補充資料）
type: article
status: processed
asset_value: 60
---

> 來源與可信度：IT 連攜地圖編輯部**親自實驗**，測試時間 **2026-10-18～19**，版本 **Claude Code 2.1.302／Codex 0.163.0／Antigravity CLI 1.4.2**。⚠️ **樣本小**：多數條件每組只跑 **3 次**（中段指示實驗為 9／36 次）；所有讀檔行為、快取比例、token 數都**與上述工具版本綁定**，升版後需重測。研究數據（IFScale 68%、63.8%）為二手引用。文末導流自家 13 篇 guide 不納入。

## T（核心論點）

> **AI 不聽指示，常常不是指示寫得不好，而是寫錯了地方：指示檔名錯、夾在資料中間、數量太多、改動破壞快取、或只活在對話裡。**

本篇最有實證價值的三點（本庫既有條目未涵蓋）：
1. 🔴 **指示夾在長資料中段幾乎不會被遵守**：約 4 萬字資料的 25%／50%／75% 位置插入指示，Claude Fable 5.1 **0/9**、Haiku 5.5 **8/36**——模型不是漏看，而是明說「判定為文件本文的一部分，因此未套用」。放在資料前或後則差異不大
2. **三家 CLI 讀指示檔的規則不同**（Codex 只讀 `AGENTS.md` 前 32 KiB；Claude Code 有 `CLAUDE.md` 就不讀 `AGENTS.md`）
3. **改指示檔開頭＝每次重付快取**：在指示檔寫入會變的日期，Claude Code 每次有 10,774 tokens 脫離快取

## B（適用場景）

**適用：**
- 同時用 Claude Code、Codex、Antigravity（Gemini）CLI，想用一份共用指示檔
- 讓 AI 讀長規格／長文件再執行任務，發現規則中途失效
- token 用量異常、想知道哪些操作會讓 prompt cache 失效

**不適用 / 注意：**
- 數字全部是 2026-10 某版本、少次數的實測，**拿來當方向，不要當常數**
- 本庫的 `~/.agents` 多 agent 共用架構已用 symlink／`@AGENTS.md`，原則 1 多半已滿足；最值得對照的是原則 2、4

## R（6 原則與實測）

### 原則 1：每次都要遵守的指示寫在 `AGENTS.md`

| 指示檔 | Claude Code 2.1.302 | Codex 0.163.0 | Antigravity CLI 1.4.2 |
|---|---|---|---|
| `CLAUDE.md` | ◎ 3/3 | 0/3 | 0/3 |
| `AGENTS.md` | △ 只在沒有 `CLAUDE.md` 時讀 | ◎ 3/3 | ◎ 3/3 |
| `GEMINI.md` | 0/3 | 0/3 | ◎ 3/3（與 `AGENTS.md` 同時都讀） |
| `AGENT.md`（無 S） | 0/3 | 0/3 | 1/6 |

- 檔名一定要有 S；Claude Code 端在 `CLAUDE.md` 只寫一行 `@AGENTS.md`
- 🔴 **Codex 只讀前 32 KiB**（中日文約 3 bytes／字 ≈ 1 萬 900 字），之後的指示不會被讀到
- 可讀大小：Claude Code 550KB 實測可全文讀（文件稱可達 4 MiB）；Antigravity 文件稱單檔 24,000 bytes

### 原則 2：指示與命令不要寫在提示詞中間

三家官方建議略異（Anthropic：長資料放問題上方；Google：問題放最後；OpenAI：指示放資料前後兩側），但**都沒有建議放中間**。實測見 T 層第 1 點；放外面時前後差異不大（Fable 5.1、Gemini 4 Argon、Gemini 3.8 Flash Low 各順序都 8/8；只有 Haiku 5.5 無工具時資料放後 7.8 vs 放前 6.7，加工具或 CLAUDE.md 後差距 < 0.5）。

### 原則 3：指示少而具體

- 二手研究：一次 500 條簡單指示，最佳模型遵守率 68%（IFScale 2025）；system／user 衝突時遵守 system 僅 63.8%；GPT-4.1 指南稱衝突時偏向後面的指示
- 抽象詞改具體步驟：「請仔細確認」→「實作後執行 `npm test`，確認結束碼為 0 再結束」
- 指示檔精簡（Claude Code 文件建議 < 200 行），偶用流程移到 SKILL

### 原則 4：不要改指示檔開頭（保住 prompt cache）

20KB 指示檔、連送 5 次「請回答 ok」：

| | 跨對話（第 2～5 次） | 同一對話（第 3～5 回合） |
|---|---|---|
| Claude Code | **99.99%** | 99.7% |
| Codex | 0～64.7% | 97.4% |
| Antigravity CLI | 0% | 88.4% |

破壞快取的三種操作（Claude Code 實測）：① 指示檔寫入每次會變的日期 → 每次 **10,774 tokens** 脫離快取（寫開頭或結尾結果都一樣）；② 對話中途改寫指示檔；③ 中途換模型（換 Sonnet 5.5 → 12,764 tokens 重寫）。另：新增 1 個 MCP 伺服器 → 3,786 tokens 重寫；只調換順序 → 0（圖說數據，各 3 次）。

📎 重貼 vs 參照的費用差、快取最小量與保留時間（訂閱版 1 小時 vs API 5 分鐘），見下方「補充資料」2026-12-01。

### 原則 5：長對話先整理重點再開新對話

- Fable 5.1 插 20 回合無關內容（約 3 萬 tokens）仍守住最初 8 項指示；但空資料夾說一句 ok，每次送出就有 13,084～18,920 tokens（Claude Code 18,920／Antigravity 14,709／Codex 13,084）
- 對策：常駐指示移進指示檔（Claude Code compact 後會從磁碟重讀專案根指示檔）；請 AI 整理已決事項貼到新對話開頭（開頭相同仍吃 99.99% 快取）；`/compact` 時指定保留重點或在 `CLAUDE.md` 寫 Compact Instructions；無關工作拆到其他對話或 subagent

### 原則 6：長資料用檔案，偶用流程用 SKILL

| 放哪 | 何時送達 |
|---|---|
| 指示檔 | 第一回合起每次全文送達 |
| SKILL | 起初只送名稱與說明（Claude Code 只 +28 tokens），用到才讀本文 |
| 檔案 | 讀取前不送；讀過後成為對話一部分 |
| 貼進對話 | 從貼上起每次送達 |

- ⚠️ **改成檔案不一定省 token**：2,893 字資料改用檔案傳，光是讀檔工具呼叫就讓 2 回合多約 2 萬 tokens。檔案的真正好處是讓 AI 把長輸出寫進檔案、不撐大對話
- Claude Code 的 MCP 工具延後載入：加 150 個工具只 +2,482 tokens；Anthropic 文件指出可用工具超過 30～50 個時選工具能力下降

📎 檔案／SKILL／AGENTS.md 各自的輸入費用實測（檔案與 SKILL 持平或更貴），見下方「補充資料」2026-12-01。

## C（關鍵行動）

- [ ] 給 AI 長文件時，把指示放在資料**前或後**，絕不夾在中間；交給 subagent 的 prompt 也照此檢查
- [ ] 檢查 `AGENTS.md`／`CLAUDE.md` 有沒有「更新時間」等每次會變的內容（會讓每次重付快取）
- [ ] 共用 `AGENTS.md` 若要給 Codex 讀，確認大小 < 32 KiB，重要規則放前面
- [ ] 規則失效時先問「放對地方了嗎」，再對照 [[steering-claude-seven-carriers]] 換載體

## 原始摘要

IT 連攜地圖編輯部 2026-10-18～19 實測 Claude Code、Codex、Antigravity CLI，歸納 6 原則：① 共用指示寫 `AGENTS.md`（注意檔名、Codex 32 KiB 上限、Claude Code 用 `@AGENTS.md`）；② 指示別夾在資料中間（中段 0/9、8/36）；③ 指示少而具體；④ 別改指示檔開頭以保住 prompt cache（Claude Code 跨對話 99.99%，寫入日期每次 10,774 tokens 失效）；⑤ 長對話先整理再開新對話；⑥ 長資料用檔案、偶用流程用 SKILL（SKILL 未用只 +28 tokens）。文末附三產品差異一覽表與自家 guide 導流。

## 補充資料

**2026-12-01 補充（來源：同系列〈別再每次都把資料貼給 AI！善用檔案、SKILL 與 AGENTS.md，Token 計費最高可減少 6 成？實測 6 種方法〉，https://codelove.tw/@tony/post/3KK503 ，2026-10-26）**：⚠️ 版本與前篇不同——本篇 **Claude Code 2.1.310（訂閱版）／Antigravity CLI 1.4.6**（前篇 2.1.302／1.4.2）；**每種方式只跑 1 次**、**只算輸入費用**（輸出波動大不列入；Antigravity 不回傳快取寫入數）。資料為白皮書短文 2,893 字（10 輪）／長文 39,875 字（5 輪），每輪只請改一處。

- 🔑 **費用差最大的是「有沒有重貼」**：每輪重貼（1a）vs 第一輪貼上、之後用標題參照（1b）——Claude Code **+136%**、Antigravity 的 Claude 短文 +83%、Gemini 長文 **+173%**；不重貼可省 58%（Claude Code）～63%（Gemini 長文）
- **AGENTS.md／CLAUDE.md 與 1b 幾乎同價（-5%～+6%）；外部檔案與 SKILL 持平或更貴**：代理每輪來回讀寫檔案，檔案方式的單輪輸入是 1b 的 1.3～3.4 倍（Claude Code 短文：檔案 +26%、SKILL +38%、檔案＋SKILL +114%）。放哪裡應看資訊用多久、用到哪（全域規則→指示檔、特定流程→SKILL、摘要後要回看的長資料→檔案、一次性資料→對話貼一次），不是為了省錢——呼應原則 6「改成檔案不一定省 token」
- **快取最小量**：官方 Sonnet 5.5 為 512 token、Gemini 3.8 Flash 隱式快取 4,096 token；但實測 **Gemini 單次輸入 17,459 token 以下 20 次全未命中、19,492 以上 19 次全命中**。所以 Gemini 短對話出現「重貼反而便宜 41%」的反轉（重貼讓輸入變大才吃到快取），屬偶然，不代表重貼較好；是否命中以 usage 的快取讀取數為準
- **快取保留時間**：官方 Claude Code **訂閱版 1 小時、API 金鑰／雲端經由 5 分鐘**；實測 Claude Code 58 分仍命中、61 分起失效，Antigravity 的 Claude 6 分、Gemini 12 分即失效。超過就整段歷史重付，長時間中斷前先 `/compact` 或整理後開新對話（原則 5）
- ⚠️ 與原則 4 並列的說法：本篇引官方說明「`CLAUDE.md` 只在對話開始讀一次，中途修改**不會讓快取失效，但新內容也不會進到目前對話**，要 `/clear`、`/compact` 或新對話才讀入」；前篇實測列「對話中途改寫指示檔」為破壞快取操作之一。兩篇條件不同（版本、是否寫入會變的內容），未核對，結論都是**改了指示檔就開新對話**

## 相關連結

- [[claude-code-agents-md-loading-rules]] — Claude Code 讀 `AGENTS.md` 的判定規則與兩個靜默失效；本篇補上 Codex／Antigravity 的讀取差異與 32 KiB 上限（本篇實測版本 2.1.302 與該條 2.1.277 後規則一致）
- [[steering-claude-seven-carriers]] — 官方的「指令放錯載體會失效」；本篇是跨三家 CLI 的實測版，並多了「夾在資料中間」與快取成本兩個維度
- [[agents-md-guide]] — `AGENTS.md` 該寫什麼（隱性知識密度）；本篇談的是寫在哪、多長、改了會付出什麼快取代價
- [[claude-md-guide]] — 200 行建議的來源歸屬查證
- [[context-rot-seven-problems-new-chat-handoff]] — 原則 5「長對話先整理再開新對話」的徵兆與交接做法
- [[context-engineering-stacking]] — Lost in the Middle 與 context 堆疊；本篇給了「指示被當成資料」的實測
- [[claude-code-context-management]] — Claude Code context 成本整體策略
- [[skill-decision-what-to-automate]] — 原則 6 什麼該做成 Skill
- [[microsoft-tokeneconomizer-claude-code-benchmark]] — 改 `.claude/settings.local.json` 也牽動快取：TokenEconomizer 預設等 repo 閒置超過快取存活時間才寫工具 deny 清單；另有 micro-skills 自動注入 repo 事實（不信任的 repo 有提示注入風險）
