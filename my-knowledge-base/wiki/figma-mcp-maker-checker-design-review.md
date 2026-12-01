---
title: Figma MCP 製作／檢查分離：讓唯讀的另一個 AI 用 Plugin API 實測值抓 token 違規
date: 2026-12-01
tags: [ai/mcp, ai/agent, ai/workflow]
source: https://codelove.tw/@tony/post/3rPlKq（小編精選技術文章翻譯，2026-10-19；原文 https://qiita.com/vivi-koh/items/fc957950ba9fd21c1d1b ，Sapeet 設計師）
type: article
status: processed
asset_value: 64
---

> 來源與可信度：codelove.tw 翻譯文，原作者為 Sapeet 設計師，有**親身實測數據**（31→10→2 處、fan-out 比較、每輪 tokens）。⚠️ **樣本小**：fan-out 拆分比較只做了**單一 frame、各一次**，作者自己聲明「請當作實例而非趨勢」；所有數據在 Opus 5.5 上線前測得（作者稱 5.5 上線後檢查誤判變少）。文末徵才廣告不納入。

## T（核心論點）

> **設計沒有 test，所以要讓 AI 互相檢查，就必須先在系統外部準備一個「確定性證據」來代替 test。**

自己做的 AI 自己「再確認一次」會打分太鬆——作者在反覆對照截圖、自認「應該沒問題」的清稿上，交給**不共享脈絡、唯讀**的另一個 agent 檢查，抓出 **31 處**沒綁變數的寫死色碼，之後又抓出 10 處、2 處。關鍵不是多一個 AI，而是把檢查範圍**限定在讀 Figma Plugin API 就能判黑白的項目**（`fills` 有沒有綁變數、`padding` 是否等於 token 值、是不是 instance）；UX 與美學這類讀了也分不出黑白的判斷，留給人。否則 AI 互評只會產出看似完整、實則空洞的「有秩序的廢話（organized nonsense）」。

## B（適用場景）

**適用：**
- 已用 Claude Code × Figma MCP 產生畫面，想把「交付實作前的清稿」（instance 替換、變數綁定、間距圓角對 token）也交給 AI 的設計師／前端
- 任何「生成很快、修正卻要好幾倍時間」的 AI 產出，想設計 maker／checker 分離的審查迴圈（原則可遷移到程式碼 review，與 ai-pair 的 developer／reviewer 分工同構）
- 有實作規格、style guide 或 design token 清單可當「正解」

**不適用 / 注意：**
- 🔴 **本庫使用者的公司 Figma 檔**：MCP 以 Professional／View 計，每月僅 6 次讀取、不能寫入——本流程需要大量 `use_figma` 讀寫，**在公司檔無法直接套用**；可取的是原則（製作／檢查分離、唯讀檢查端、兩圈不收斂交人）
- 成本：每輪檢查約 **8–13 萬 tokens／一個畫面**；發想階段不值得跑
- 檢查端**會誤判**（不知前因後果）：照單全收曾把半透明橫幅改成實心填色
- 沒有「正解」資料時，檢查端只能憑印象，等於回到 organized nonsense

## R（操作步驟）

### 組成：兩個角色、三條規則（不需任何 framework）

需要的只有：① Claude Code 接 Figma 官方 MCP（`generate_figma_design` 把 HTML prototype 轉 frame、`use_figma` 執行 Plugin API 讀寫 node）；② 「檢查交給不共享脈絡、只能讀取的子 agent」這個約定；③ 當「正解」的資料。

| 規則 | 內容 | 理由 |
|---|---|---|
| 1. 檢查端唯讀 | 禁止建立／修改／刪除／移動，只回報；每條指摘附「對象 node ID／實測值／期望值」，**只接受 Plugin API 實測值**，禁止憑截圖、禁止寫「可能違規」 | 讓指摘可被機械驗證 |
| 2. 不照單全收 | 由知道前因後果的製作端逐條裁定「修／駁回」，駁回要寫理由；**修之前先到其他正常位置讀同一屬性，確認真的是離群值** | 檢查端因無脈絡而公平，也因無脈絡而誤判 |
| 3. 兩圈不收斂交人 | 修完讓同一檢查端**只重查差異**；PASS 就結束，兩圈後仍有違規就停下，把剩餘清單交人 | 轉幾圈都消不掉的通常是需要判斷的問題 |

用 graph 語彙：職責是 node、交接條件是 edge，人也是終端 node 之一。

### 檢查端指示必備項（作者原文改寫）

- 檢查觀點：A 排版配置（與既有畫面資訊架構一致）／B token 遵循（色彩、文字樣式、**間距**、圓角、gap）／C 實作忠實度（以實作規格為正解）／D 視覺品質（裁切、重疊、溢出）
- 輸出格式：`[重要度] / node ID / 事實（實測值）/ 期望值 / 修正建議`，最後總判定 PASS／FAIL
- 正解：從實作程式萃取的規格＋claude.md 內的 design token 清單

整段固化成 Claude Code **Skill** 後，只要一句「請透過檢查與改善 loop 將這個 frame 清稿完成」。人只看裁定報告裡**被駁回的指摘與理由**。

### 評分標準要另外養（由 skill 定義「什麼叫合格」）

🔴 **不在檢查觀點內的東西，看得見也不會被判違規**：漏列「間距」那次，檢查端確實讀到 `padding 14,18,16,18` 並寫成「事實」，卻沒列違規——**47 張卡片偏離 token 照樣通過**。評分標準寫進 skill：變數綁定方式、元件用法、**過去踩過的失敗清單（每踩一次加一行）**。

### fan-out 並行檢查的實測（⚠️ 單一 frame、各一次）

| | 1 個檢查端（3 觀點合併） | 3 個檢查端（token／版面／元件各一） |
|---|---|---|
| 違規件數 | 21 | 130（拆開版逐屬性計數，件數本身不可比） |
| tokens | 18 萬 | 40 萬（2.2 倍） |
| 實際時間 | 10 分 | 8 分（並行，看最慢者） |

- **只有拆開版抓到**：tab 寬度寫死 160px 導致文字被截成省略號（右側明明空 882px）——合併版反而以「absoluteRenderBounds 都在 node 內」**看似完整地宣告合格**，即本地版 organized nonsense；另有按鈕卡進卡片 24px、內文偏 4px
- **合併版較好處**：自己駁回了評分基準裡兩條錯誤（規範寫圓角 12，實測與設計系統 kit 皆為 8）；拆開版的 token 檢查端因不看職責外的元件實值，只能把判斷丟回人。另有掉在觀點邊界的問題（6 個 frame 名稱亂掉）只有合併版抓到
- 兩版結論互相矛盾時（改名 vs 恢復成 instance）→ 裁定回到人類
- **目前折衷**：只在交付實作前最後一輪並行；平常 1 個檢查端

## C（關鍵行動）

- [ ] 自己的 maker／reviewer 流程（ai-pair、程式 review）檢查：reviewer 是否**唯讀**、指摘是否附「實測證據＋期望值」、是否有「修前先確認是離群值」與「兩圈不收斂交人」的停止條件
- [ ] 把「什麼算違規」寫進 skill 並維護失敗清單，不要只靠 reviewer prompt 臨場判斷
- [ ] 檢查範圍只放「讀了就能判黑白」的項目；美學／UX 判斷明確排除
- [ ] 個人 Figma 檔若要試：先用一個 frame、單一檢查端跑一輪，量 tokens 再決定是否常態化（公司檔受 MCP 額度限制不試）

## 原始摘要

作者用 Claude Code 透過 Figma 官方 MCP 把 HTML prototype 轉成 frame 並清稿，但「乍看正確、內容不符 token」用眼睛看不出來。於是借用 Loop Engineering（Boris Cherny、Steinberger、Addy Osmani，2026-06）→ Graph Engineering（Josh Simmons，2026-07）的思路，把「負責確認結果」的角色拆給另一個不共享脈絡的唯讀 AI，並以 Figma Plugin API 實測值取代設計界缺少的 test。三規則（唯讀只回報／製作端裁定不照單全收／兩圈不收斂交人）＋把評分標準寫進 skill。實測每輪 8–13 萬 tokens，故只在交付前清稿跑；fan-out 拆三個檢查端漏檢較少但 tokens 2.2 倍且裁定工作增加。結尾討論「是否還需要 Figma」，作者立場中立，仍因白板式協作與手動微調而保留 Figma。

## 相關連結

- [[claude-code-figma-mcp-write-setup]] — 動筆**前**的脈絡準備（CLAUDE.md／DESIGN.md、元件命名、Variables）；本篇是動筆**後**的獨立檢查迴圈，兩者前後接續；該篇的 self-healing loop 是自己截圖自檢，本篇正是指出自檢會打分太鬆
- [[ai-ui-acceptance-unslop-and-design-reference]] — 把參考與驗收拆成可檢查項；本篇進一步要求檢查證據必須是 API 實測值、並把檢查交給另一個唯讀 AI
- [[ai-era-quality-assurance-test-oracle]] — 🔑 原則同源：實作與評估標準不可在同一最佳化迴圈；本篇是把這個程式測試領域的原則搬到「沒有 test 的設計」並補上外部確定性證據
- [[graph-engineering-node-edge-state]] — Graph Engineering 的 node／edge／state 框架；本篇是設計領域的最小實作（無 framework）
- [[graph-engineering-feedback-loop-anchor-governance]] — 「Anchor 外部固定參照」防止迴音室；本篇的 Plugin API 實測值＋實作規格正是 Anchor
- [[llm-judge-confidence-cascade]] — 評審本身也會錯；對應本篇「檢查端會誤判、評分基準本身也可能錯」
