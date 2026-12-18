---
title: "AI 寫 Rust 只會加 .clone()？BeautifulRust 與 Rust Skills 怎麼選"
source: "https://www.aiposthub.com/beautifulrust-rust-skills-claude-code-codex-idiomatic-rust-20261212/"
author:
  - "[[Philo]]"
published: 2026-12-14
created: 2026-12-15
description: "BeautifulRust 與 actionbook Rust Skills 是兩套教 Claude Code、Codex 寫出道地 Rust 的 Agent Skills。比較兩者的設計思路、安裝指令、clippy 設定、測試數據與授權狀況，幫 Rust 開發者判斷該裝哪一套。"
tags:
  - "clippings"
status: processed
---
把一段 Rust 程式丟給 AI 代理修，編譯器報出 E0382「值已被移動」，代理最常見的處理方式是在變數後面補一個 `.clone()`。程式確實能編譯了，但多餘的複製、到處都是的 `unwrap()` 和公開欄位，會在 code review 時一次爆出來。Rust 的所有權規則讓它成為寫碼代理最容易「修好但修錯」的語言之一。

BeautifulRust 和 actionbook 的 Rust Skills 是兩套專門處理這個問題的 Agent Skills，都能用一行指令裝進 Claude Code、Codex 等工具。筆者在 2026-12-12 以 GitHub API 查詢，morganlinton/BeautifulRust 有 2,297 顆星、MIT 授權，12 月 11 日仍有更新；actionbook/rust-skills 有 1,745 顆星，最後推送是 2026-08-23。12 月 10 日 X 上有一則整理 7 個 Rust 代理工具的貼文引發大量討論，這兩套都在名單裡。

兩套技能的思路不太一樣。BeautifulRust 偏向「風格與品質規範」，把幾份權威 Rust 指南濃縮給代理參考；Rust Skills 偏向「錯誤診斷與領域設計」，讓代理遇到編譯錯誤時先往上追問設計原因。選錯方向，等於讓代理背了一套你團隊用不到的規則。

## 為什麼 AI 寫 Rust 特別容易出問題

多數語言的程式碼只要邏輯對就能執行，Rust 還多了一層所有權和借用檢查。編譯器報錯時，最快讓錯誤消失的方法往往是複製資料、改用可變參照或包一層智慧指標，這些都能過編譯，卻可能讓程式變慢、設計變亂。

AI 代理的訓練資料中也混著大量不同年代、不同風格的 Rust 程式碼，所以它寫出的程式常常能跑，卻不符合 Rust 社群慣用的寫法。BeautifulRust 的 README 舉了一個實際對照：請代理寫一個語意化版本解析函式庫，沒裝技能時代理把欄位設成公開、錯誤沒寫文件、範例裡用 `unwrap()`；裝了技能後，欄位改為私有、補上 `# Errors` 文件說明失敗情況，範例也改成使用者可以安全照抄的寫法。

| 常見問題 | 代理的快速解法 | 比較道地的方向 |
| --- | --- | --- |
| E0382 值已被移動 | 加 `.clone()` | 重新思考誰該擁有資料，必要時共享 |
| 錯誤處理 | 到處 `unwrap()` | 依情況用 `Option`、`Result` 與錯誤型別 |
| API 設計 | 欄位全部公開 | 私有欄位加存取方法、用新型別表達語意 |
| 文件 | 只寫一行說明 | 補上 `# Errors`、`# Panics` 與可執行範例 |

延伸閱讀： [《rust-anything》是什麼？GitHub 爆紅的 AI 逐段程式碼遷移工具，自動把舊專案改寫成 Rust 並驗證行為一致](https://www.aiposthub.com/rust-anything-ai-agent-legacy-code-migration-20261209/)

## BeautifulRust 是什麼：三個技能加一份 clippy 設定

BeautifulRust 由 Morgan Linton 維護，包含三個標準 Agent Skills 和一份 lint 設定。rust-best-practices 會在代理撰寫或修改 Rust 時自動載入，引導它寫出道地、穩健、好維護的程式；rust-review 負責審查既有程式碼，產出依優先順序排列的報告；rust-port 可以把 C、C++、Python、Go 或 JavaScript 移植成 Rust，並先移植原本的測試，證明新舊行為一致。

它的規則整理自五份來源：Google Rust Style Guide、Rust 官方的 Rust API Guidelines、David Drysdale 的 Effective Rust、Rust Design Patterns，以及微軟的 Pragmatic Rust Guidelines。每份來源都附有濃縮摘要，代理需要時可以回頭查原始理由；來源意見不一致時，技能會選一邊並說明原因。

寫作技能本身約 500 行，涵蓋所有權與借用、型別與 API 設計、錯誤與 panic、常用慣例、並行與 async、unsafe 與 FFI、crate 與模組結構、文件、測試和效能。README 寫明技能中的每個程式碼範例都能在穩定版 Rust 上編譯。

lints 資料夾則是可以直接套用的 clippy 設定，會抓出測試以外的 `unwrap()`、沒有 `// SAFETY:` 註解的 unsafe 區塊、沒寫理由的 `#[allow]`、函式的 bool 參數、可能遺失資料的 `as` 轉型、缺少錯誤與 panic 文件，以及殘留的 `dbg!` 和 `todo!`。作者還準備了一個刻意違規的小 crate，證明表中每條 lint 真的會觸發。

## Rust Skills 是什麼：先問為什麼，再決定怎麼改

actionbook 的 Rust Skills 走的是另一條路。它的 README 用一個例子說明：交易系統出現 E0382，一般 AI 會建議加 `.clone()`；Rust Skills 會先判斷這是所有權問題，往上追問這筆資料為什麼需要，發現交易紀錄是不可變的稽核資料，應該共享而非複製，最後建議改用 `Arc<TradeRecord>`。

![actionbook/rust-skills 的 GitHub 專案卡片，標示 Rust 開發者 AI 輔助系統與 2k 顆星](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai100-053-img1.png)

Rust Skills 把自己定位成以問題為核心的知識索引，跟 BeautifulRust 的規則手冊走向不同（圖片來源：actionbook/rust-skills 官方 GitHub）

這套方法稱為三層框架。第一層是語言機制，處理編譯錯誤代碼這類症狀；第二層是設計選擇，例如該用哪種所有權模式；第三層是領域限制，例如金融系統要求資料不可變且可稽核。代理遇到錯誤代碼時從第一層往上追，遇到設計問題時雙向追，遇到特定領域的開發需求時則從第三層往下推。

| 層級 | 技能範圍 | 例子 |
| --- | --- | --- |
| 語言機制 | m01 到 m07 | 所有權、資源、可變性、零成本抽象、型別、錯誤處理、並行 |
| 設計選擇 | m09 到 m15 | 領域建模、效能、生態系選擇、生命週期、領域錯誤、反模式 |
| 領域限制 | domain 系列 | 金融科技、機器學習、雲原生、物聯網、Web、CLI、嵌入式 |

它還能根據專案的 Cargo.toml 動態產生各個 crate 的專屬技能，指令是 `/sync-crate-skills`，產生的技能放在 `~/.claude/skills/` 下並記錄 crate 版本。另有 `/rust-features`、`/crate-info`、`/docs` 等指令查詢 Rust 版本特性與 crate 資訊。README 的版本徽章標示 2.0.9，共有 31 個技能。

延伸閱讀： [fast-anything 是什麼？不必整個改寫成 Rust，讓 AI 只重寫最慢的 5% 函式](https://www.aiposthub.com/fast-anything-rust-hot-function-ai-port-guide-20261210/)

## 兩套怎麼選：功能與定位比較

| 比較項目 | BeautifulRust | actionbook Rust Skills |
| --- | --- | --- |
| GitHub 星數（2026-12-12） | 2,297 | 1,745 |
| 最近推送 | 2026-12-11 | 2026-08-23 |
| 授權 | MIT，GitHub 有偵測到授權檔 | README 寫 MIT，但 GitHub 未偵測到授權檔 |
| 核心思路 | 依五份權威指南寫出道地 Rust | 從錯誤往上追問設計與領域原因 |
| 主要內容 | 3 個技能加 clippy 設定 | 31 個技能、hooks、背景代理與指令 |
| 移植其他語言 | 有 rust-port | 未列為主要功能 |
| 依專案相依套件產生技能 | 未提供 | `/sync-crate-skills` |
| 支援工具 | Claude Code、Codex、Copilot、Cursor、Gemini CLI | 外掛模式限 Claude Code，技能模式可用於其他代理 |
| 中文文件 | 無 | 有簡體中文 README 與架構文件 |

簡單來說，想讓代理平常寫的 Rust 更符合社群慣例、並在 CI 裡用 clippy 守住規則，BeautifulRust 比較直接；經常卡在所有權錯誤、希望代理先理解業務脈絡再改設計，或做的是金融、嵌入式這類有明確領域限制的系統，Rust Skills 的三層框架比較對味。

兩者也不衝突，但同時安裝可能讓代理在同一個問題上讀到兩套建議。比較穩的做法是先選一套用兩週，觀察 code review 時被挑出的問題是否減少，再決定要不要加裝。

## 安裝步驟：一行 npx 或 Claude Code 外掛

兩套都支援 skills 命令列工具，需要 Node.js 22.20 以上：

```bash
npx skills add morganlinton/BeautifulRust
npx skills add actionbook/rust-skills
```

BeautifulRust 在 Claude Code 中建議以外掛安裝，方便日後一行更新。在對話中輸入 `/plugin marketplace add morganlinton/BeautifulRust`，再輸入 `/plugin install beautiful-rust@beautiful-rust`。Codex 使用者則執行 `codex plugin marketplace add morganlinton/BeautifulRust` 和 `codex plugin add beautiful-rust@beautiful-rust`，GitHub Copilot 可用 GitHub CLI 2.90 以上的 `gh skill install` 指令。

Rust Skills 的完整功能要用 Claude Code 外掛模式安裝，先執行 `/plugin marketplace add actionbook/rust-skills`，再執行 `/plugin install rust-skills@rust-skills`。只用技能模式時沒有 hooks，不會自動觸發三層追問，需要手動呼叫 `/rust-router` 或特定技能。

| 安裝目標 | BeautifulRust | Rust Skills |
| --- | --- | --- |
| 任何代理 | `npx skills add morganlinton/BeautifulRust` | `npx skills add actionbook/rust-skills` |
| Claude Code 外掛 | 市集名稱 beautiful-rust | 市集名稱 rust-skills |
| Codex | `codex plugin add beautiful-rust@beautiful-rust` | 依 repo 內.codex/INSTALL.md |
| 手動複製 | 複製 skills 下三個資料夾 | 複製 skills 資料夾到 `~/.claude/skills/` |

要注意的是，Rust Skills 的背景代理需要執行 agent-browser 的權限，README 建議在專案的 `.claude/settings.local.json` 加入允許規則。這代表代理會自動開瀏覽器抓網頁資料，公司環境使用前最好先讓資安同事看過設定。BeautifulRust 則提醒，Claude Code 不讀 `.agents/skills/` 這個共用路徑，手動安裝時要放到 `.claude/skills/`。

## 實際用法：寫程式、審查與移植三種情境

裝好 BeautifulRust 後，多數時候不用特別呼叫，代理一開始寫 Rust 就會自動載入 rust-best-practices。審查時可以直接說「審查 src/parser.rs」或「這個 PR 你會改什麼」，rust-review 會在有工具鏈時先跑 cargo fmt、clippy 和測試，再寫出分成必須修正、應該修正、可以考慮三級的報告，每項都附上檔案行號、違反的規則來源和最小修改方式，最後還會列出程式已經做得好的地方。

移植情境則交給 rust-port。它會把各語言的習慣對應到 Rust 寫法，例如把 NULL 與 None 改成 `Option`，錯誤碼與例外改成錯誤列舉，輸出參數改成回傳值，旗標整數與魔術字串改成型別化的列舉，而依插入順序輸出的字典會改用有序集合，避免 `HashMap` 悄悄打亂輸出順序。

Bevy 遊戲開發者要特別注意。Bevy 會自己呼叫系統函式並建立參數，有些一般 Rust 建議放在 Bevy 上反而是錯的，所以當 crate 相依 bevy 時，兩個技能會先讀一份針對 Bevy 0.20 的參考文件，避開這些慣例衝突，並列出能編譯卻會出錯的 ECS 問題。

Rust Skills 的用法比較像對話式診斷。外掛模式下，hooks 會偵測 400 多個關鍵字自動觸發三層分析；技能模式則要手動輸入 `/rust-router` 開始。遇到編譯錯誤時直接貼上錯誤訊息，並補一句這段資料在業務上的用途，代理才有足夠脈絡往上追問設計。

BeautifulRust 的 clippy 設定可以單獨使用。把 lints 資料夾的 clippy.toml 放在 Cargo.toml 旁邊，再把 lints.toml 中的 lints 區塊貼進 Cargo.toml，執行 `cargo clippy --all-targets --all-features -- -D warnings` 就會套用。標示為函式庫專用的規則，應用程式可以拿掉。

## 測試數據怎麼看：有幫助，但樣本很小

BeautifulRust 公開了兩組測試。第一組用三個任務：寫函式庫、寫 CLI、重構一個雜亂模組，裝技能時通過 30 項檢查中的 29 項，沒裝時是 24 項。第二組是 2026 年 10 月的跨代理測試，八個案例分別在 Claude Code 和 Codex CLI 上跑，並盲評結果。

| 代理 | 沒裝技能 | 裝了技能 |
| --- | --- | --- |
| Claude Code（Opus 5.5） | 72/85（85%） | 80/85（94%） |
| Codex CLI（預設模型） | 53/85（62%） | 76/85（89%） |

數字顯示技能對 Codex 的幫助比對 Claude 大，在程式碼審查任務上效果最明顯。作者也誠實列出反例：在 Bevy 遊戲引擎的新增功能任務上，Claude 裝了技能反而表現較差。README 註明每個設定只跑一次，評分者也是 Claude 模型，所以這些數字適合當方向參考，不宜直接當成品質保證。

Rust Skills 的 README 沒有公布類似的對照測試數據，repo 內附有觸發測試腳本，想評估效果的人可以自己跑。

## 授權與維護狀況：導入前要確認的兩件事

授權方面，BeautifulRust 的 GitHub 頁面偵測到 MIT 授權檔，README 也說明技能文字、摘要、橫幅與產生腳本都採 MIT。它引用的五份來源各有授權，例如 Effective Rust 線上版是 CC BY-NC-ND 4.0，因此 repo 內的摘要是作者改寫的濃縮版，而非原文。

Rust Skills 的情況比較需要留意。README 的徽章和授權段落都寫 MIT，但筆者 2026-12-12 查詢時，GitHub API 的授權欄位是空的，repo 根目錄也看不到 LICENSE 檔。個人使用影響不大，但公司要把它納入內部工具或修改後再散布，最好先向維護者確認授權，或等授權檔補上再導入。

維護頻率也不同。BeautifulRust 在 12 月仍持續更新，CHANGELOG 中的未發布項目還替官方 MCP 伺服器加上查詢 crate 相依套件、依工具鏈版本挑選相容 crate 版本的功能；Rust Skills 最後一次推送在 2026 年 8 月，之後的 Rust 新版本特性可能沒有反映在技能中。

## 台灣 Rust 開發者的使用建議

在區塊鏈、嵌入式、高效能後端與命令列工具這些常見的 Rust 應用場景裡，記憶體安全和效能都是團隊最在意的事。如果你的團隊剛開始讓 AI 代理參與 Rust 開發，可以先把 BeautifulRust 的 clippy 設定放進 CI，不論程式碼是人寫還是 AI 寫，都用同一套規則把關。

如果團隊有人從 Python 或 Go 轉 Rust，rust-port 的流程值得參考，它會先移植原本的測試，再設計 Rust 風格的 API，最後產出一份 PORTING.md 對照新舊介面與刻意的差異。Rust Skills 有簡體中文 README 與架構說明文件，讀中文比較習慣的人可以先從中文文件了解三層框架。

延伸閱讀： [2026 年底 GitHub 開源 MCP 與 Agent Skills 實戰懶人包：從 SKILL.md 規範到 Rust／Go 高速閘道一次打包](https://www.aiposthub.com/github-2026-mcp-agent-skills-open-source-stack-guide-20261206/)

## 常見問題（FAQ）

### Q1：BeautifulRust 怎麼安裝到 Claude Code？

在 Claude Code 對話中輸入 `/plugin marketplace add morganlinton/BeautifulRust`，再輸入 `/plugin install beautiful-rust@beautiful-rust`。也可以用 `npx skills add morganlinton/BeautifulRust`，需要 Node.js 22.20 以上。

### Q2：BeautifulRust 和 Rust Skills 可以同時裝嗎？

技術上可以，但兩套對同一個問題可能給出不同建議，代理也可能同時載入兩邊的技能。建議先選一套使用一段時間，觀察審查時的問題是否減少，再決定要不要加裝另一套。

### Q3：Rust Skills 是 MIT 授權嗎？

README 的徽章和授權段落寫的是 MIT，但 2026-12-12 查詢時 GitHub 沒有偵測到授權檔，根目錄也沒有 LICENSE 檔。個人使用通常沒問題，公司導入或改作散布前建議先向維護者確認。

### Q4：這些技能能讓 AI 不再亂用.clone() 嗎？

可以降低機率，但不能保證。BeautifulRust 的寫作技能有一章專門說明怎麼避免為了過編譯而複製資料；Rust Skills 則會從 E0382 往上追問資料該由誰擁有。最後仍要靠 clippy 和人工審查把關。

### Q5：Codex 或 Cursor 也能用嗎？

BeautifulRust 官方支援 Claude Code、Codex、GitHub Copilot、Cursor 和 Gemini CLI。Rust Skills 的完整功能限 Claude Code 外掛模式，技能模式可以用在其他支援 Agent Skills 的代理，但不會自動觸發。

### Q6：BeautifulRust 的 rust-port 能把 Python 專案轉成 Rust 嗎？

可以。rust-port 支援把 C、C++、Python、Go 或 JavaScript 移植成 Rust，流程是先讀原始程式與測試、先移植測試、再設計 Rust 風格的 API，最後用 cargo test 與 clippy 驗證，並產出 PORTING.md 說明差異。