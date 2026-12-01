---
title: 微軟 TokenEconomizer 實測：Claude Code 每輪省 6%～15%，但省 token ≠ 省美元、haiku 別名可能讓它倒賠
date: 2026-12-01
tags: [ai/claude, ai/workflow, type/comparison]
source: https://cyberq.tw/2026/11/01/microsoft-tokeneconomizer-test-claude/（CyberQ／Chen Glenn〈實測微軟 TokenEconomizer：Claude Code 每輪省 6% 到 15%，但預設設定可能讓它倒賠〉，2026-11-01；實測日 2026-10-31）
official_refs:
  - https://github.com/microsoft/TokenEconomizer（經 CyberQ 引用，本條未另行核對）
  - https://arxiv.org/abs/2610.22732（論文，經 CyberQ 引用，未核對）
type: article
status: processed
asset_value: 64
---

> 來源與可信度：**CyberQ 自行實測**，方法嚴謹（隱藏測試＋起始版本可見測試評分、評分腳本先做雙向自測、`total_cost_usd` 與逐模型 token×牌價重算誤差為零、附加呼叫用 PATH 轉接程式逐次記錄）。**樣本：288 次正式工作階段**（Sonnet 5.5 四組×4 輪×12 題；Opus 5.5、Fable 5.1 各 A／D 兩組×2 輪×12 題），約 83 美元。🔴 **版本綁定**：Claude Code **2.1.314**（超出官方驗證範圍 2.1.300～2.1.310）、TokenEconomizer commit e428fc9（外掛 0.1.0）、NVIDIA DGX Spark（ARM64）。⚠️ 限制：單一自建 repo（約 700 行 Python）、短任務（每題約 20 秒、7 回合）、Opus／Fable 只 2 輪；無業配。

## T（核心論點）

> **省 token ≠ 省美元。** TokenEconomizer 在 Claude Code 上確實省錢、且不降低完成率（各組 48/48），但幅度比論文（18.4%～30.9%）小得多：預設設定省 **6.2%**、修正後全開省 **13.0%**。三個會讓你算錯的地方：① **提示詞快取稀釋**——工具定義多以快取讀取計價（Sonnet 5.5 只要基本輸入價的 5%），工具修剪讓每個請求少 29% token，帳單只少 6.2%；② **別名陷阱**——外掛附加呼叫用的 `haiku` 別名，在 2.1.314 實際跑的是 Sonnet 5.5（貴約 20 倍），只開 micro-skills 合計反而**多花 2.9%**；③ **效益依主模型差異大、不能用牌價換算**——同一套設定 Opus 5.5 只省 6.3%（換算估 13.7%，高估一倍）、Fable 5.1 省 14.8%。

任何宣稱「省 X% token」的工具，都要用自己的主模型、自己的 repo，以帳單美元（含工具自身的附加呼叫）重算一次。

## B（適用場景）

**適用：**
- 常在同一個 repo 反覆開 Claude Code 工作階段、帳號掛了大量連接器／MCP 的人（工具修剪效果最明顯）
- 評估任何「省 token」外掛或 proxy 時，當作量測方法範本（美元而非 token、附加呼叫另計、多輪、雙向自測評分）
- 用 `claude -p` 跑 headless 評測或自動化的人（別名與權限兩個坑都適用）

**不適用 / 注意：**
- 🔴 **修剪會讓工具從該 repo 消失**：本次 88 個工具被寫進 `.claude/settings.local.json` deny 清單，**含全部 70 個 MCP 連接器工具**；之後要用 Google Drive／Canva 得執行 `/tokeneconomizer:toolprune restore`（deny 清單會被加進 `.git/info/exclude`，不會誤提交）
- 🔴 **micro-skills 在不信任的 repo 有提示注入風險**：注入內容來自指令輸出與工作階段摘要，等於讓 repo 能往你的系統提示寫字；官方預設關閉也是這個理由
- 資料外送：裁判與轉向撰寫會送出最近動作摘要（指令、搜尋樣式、被編輯檔名、錯誤特徵，不含檔案內容），提案者送工作階段摘要；都經你自己的代理 CLI 送往原本的模型供應商，沒有第三方
- 短任務、強模型、文件齊全的 repo 能省的有限；迴圈防護在 Sonnet 的 192 次中只叫醒裁判一次、轉向零次，**效益在本實測沒被測到**
- 外掛讀的是各代理的內部 transcript 格式，代理升級後可能讀錯；升級後看 `te status` 與 `~/.tokeneconomizer/errors.log`
- 外掛自己的 `te status` 以有效 token 計附加開銷、不分模型單價，C 組顯示 15.6%、D 組 25.7%，**方向與帳單相反**——判斷附加開銷以美元為準

## R（操作步驟）

### 1. 三個機制（可各自開關）

| 機制 | 做什麼 | 預設 |
|---|---|---|
| 工具修剪 | 某工具在同一 repo 連續 5 個工作階段（或跨 2 個工作階段、10 個提示）沒用到，寫進該 repo 的 deny 清單 | 開 |
| 迴圈防護 | 代理重複失敗時請裁判判斷是否卡住，信心 ≥0.7 插一段轉向提示，每回合最多一次、不強制中止 | 開 |
| Micro-skills | 從過去失敗與摘要整理 repo 操作事實（如正確測試指令），多次確認後在工作階段開始時注入 | 關 |

附加呼叫（裁判、轉向、提案者）都走 `claude -p --model haiku`，費用算在你自己的方案；學習狀態存在本機 `~/.tokeneconomizer`。

### 2. 實測結果（Sonnet 5.5，每組 4 輪平均）

| 組別 | 合計／輪 | 相對無外掛 | 穩態（第 5～12 題） |
|---|---|---|---|
| A 無外掛 | $1.277 | 基準 | 基準 |
| B 預設（修剪＋迴圈防護） | $1.198 | **−6.2%** | −10.8% |
| C 全開（`haiku` 別名） | $1.314 | **+2.9%**（附加呼叫 $0.203） | −17.0% |
| D 全開＋`paid_model=claude-haiku-5-5` | $1.110 | **−13.0%**（附加呼叫 $0.018） | −22.4% |

- 學習期（前 4 題）各組幾乎沒差，外掛 hook 每請求還多帶約 330 token；差距是學到東西後才拉開
- 修剪後首請求提示詞約 24,300 → 17,300 token。⚠️ 省下的大多來自 18 個內建工具（Cron、Worktree、Workflow、SendMessage 等帶完整 schema）；70 個 MCP 工具因 Claude Code **延後載入**只列名稱，貢獻很小——換到不支援延後載入的代理，結果可能不同
- Micro-skills 學到的事實正確（`.venv` 直譯器＋`APP_ENV=test`＋先跑產生腳本），D 組穩態撞牆次數大降（`No module` 23→4、`settings not configured` 21→8）

### 3. 換主模型（D 組 vs A 組）

| 主模型 | 實測 | 用 Sonnet 數據×牌價換算 | 為什麼 |
|---|---|---|---|
| Sonnet 5.5 | −13.0% | 基準 | — |
| Opus 5.5（effort high） | **−6.3%** | −13.7% | 走得長、輸出 token 是 Sonnet 2.4 倍，花費在推理與輸出，修剪碰不到；micro-skills 幾乎沒減少撞牆 |
| Fable 5.1 | **−14.8%** | −12.9% | 回合最多、撞牆最多，micro-skills 最有效（每輪少 32 回合、輸出 −16%） |

### 4. 建議設定（CyberQ 結論）

- 只要穩定零風險：用預設值
- 常在同一個**信任的** repo 工作：開 micro-skills，**同時**指定完整 Haiku 模型 ID：
  ```
  /tokeneconomizer:config set microskills=on
  /tokeneconomizer:config set paid_model=claude-haiku-5-5
  ```
  或設環境變數 `TE_PAID_MODEL=claude-haiku-5-5`
- 開了之後驗證別名：`claude -p --model haiku --output-format json`，看 `modelUsage` 是不是真的 Haiku

### 5. headless 評測的坑

- `claude -p --permission-mode acceptEdits` 在 headless 下幾乎所有 Bash 都被拒，代理只能讀檔猜答案（CyberQ 第一批整批作廢）；要加 `--allowedTools Bash`，並**先檢查結果裡的 `permission_denials`**
- 附加呼叫用 `--no-session-persistence` 不會出現在工作階段紀錄，要另外攔截才能計費

## C（關鍵行動）

- [ ] 自己的 Claude Code 跑一次 `claude -p --model haiku --output-format json`，確認 `modelUsage` 對應的實際模型（影響所有用別名的外掛與腳本）
- [ ] 評估任何省 token 工具時，改用「每輪美元（含工具附加呼叫）」比較，不看工具自報的 token 百分比
- [ ] 若要試 TokenEconomizer：只在信任的 repo 開 micro-skills，並先確認哪些 MCP 工具在該 repo 需要保留
- [ ] 自己寫 `claude -p` 自動化時，把 `permission_denials` 檢查加進流程

## 原始摘要

CyberQ 在 Claude Code 2.1.314 上實測微軟研究院等開源的 TokenEconomizer（tool pruning、loop guard、micro-skills 三機制），以一個埋了三個環境地雷的 700 行 Python repo、12 題任務、四組對照跑 288 次工作階段。預設設定省 6.2%（穩態 10.8%），省下的錢幾乎全來自工具修剪；開 micro-skills 但沿用 `haiku` 別名時附加呼叫實際跑 Sonnet 5.5，合計多花 2.9%；改指定 `claude-haiku-5-5` 後省 13.0%（穩態 22.4%）。Opus 5.5 只省 6.3%、Fable 5.1 省 14.8%，與牌價換算差很多。結果比論文少，原因是任務短、迴圈防護未出手、Sonnet 少撞牆、快取稀釋修剪效益。另列修剪移除 MCP 工具、micro-skills 提示注入、資料外送與版本相容等風險。

## 相關連結

- [[claude-code-cost-optimization-7-tips]] — 主動精簡上下文的省錢技巧；本條是「外掛自動修剪工具＋注入 repo 事實」的實測，並提醒省 token 要換算成美元
- [[llm-cost-optimization-strategies]] — 四層成本策略（快取、路由…）；本條實證快取會稀釋 token 減量、附加呼叫的路由模型要指定完整 ID
- [[claude-code-harness-internals]] — 提示詞快取與工具定義的計價機制，解釋為何工具 schema 少 29% 只省 6.2%
- [[ai-instruction-compliance-six-principles]] — 指示檔與快取失效實測；本條的修剪預設等 repo 閒置超過快取存活時間才寫 deny 清單，也是為了不讓快取失效
- [[synthesis/synthesis-llm-cost-routing]] — 成本兩大槓桿（上下文體積 × 任務路由）；本條兩者都有：修剪＝上下文、`paid_model`＝路由
- [[claude-opus-5-5-release-notes]] — 「用完成一個驗收合格任務的成本自己量」；本條的 Opus 實測正是換算會高估的例子
