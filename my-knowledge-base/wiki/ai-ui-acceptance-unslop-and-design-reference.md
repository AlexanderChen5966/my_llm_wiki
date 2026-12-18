---
title: AI 做 UI 的給參考與驗收：unslop 九項去模板感、元件名或行為寫清楚、狀態表與互動驗收
date: 2026-11-19
tags: [ai/prompt-engineering, dev/testing, type/how-to]
source: https://www.aiposthub.com/ai-ui-unslop-four-x-posts-names-numbers-checklist/（aiposthub／Philo〈AI 做的介面怎麼去 AI 味？unslop、元件名字與轉場數字整理〉，2026-11-10；系列主文，含 9 次實驗）
source_2: https://www.aiposthub.com/agents-md-interface-copy/（aiposthub／Philo〈AGENTS.md 怎麼減少介面廢話？一句英文指令、兩種頁面的測試與取捨〉，2026-11-11）
source_3: https://www.aiposthub.com/ai-design-reference-validation/（aiposthub／Philo〈AI 設計參考怎麼給？從靜態截圖、動態影片到互動狀態的驗收清單〉，2026-11-11）
source_4: https://www.aiposthub.com/fable-52-ui-component-inventory/（aiposthub／Philo〈Fable 5.2 設計展示怎麼看？31 張卡片、元件清單與互動驗收〉，2026-11-12）
source_5: https://tools.wingzero.tw/articles/4075（wingzero／赤紅翼零〈Recent：做網站沒靈感？這座設計資料庫把近期好作品都整理好了〉，2026-09-21；補充資料）
source_6: https://www.aiposthub.com/transitions-dev-ui-skeleton-agent-design/（aiposthub／Philo〈Transitions.dev 骨架動畫教學：讓 AI 生成介面有清楚節奏，也保留可用性〉，2026-10-14；補充資料）
source_7: https://www.aiposthub.com/ai-creative-scrolltide-guide/（aiposthub／Philo〈Scrolltide 教學：把動態首頁參考變成 AI 看得懂的設計需求〉，2026-10-25；補充資料，作者未實作、有推介關係）
source_8: https://www.aiposthub.com/frontend-design-skill-checklist/（aiposthub／Philo〈frontend-design 官方技能怎麼用？把五種模板感改成可檢查的設計需求〉，2026-11-11；補充資料）
source_9: https://www.aiposthub.com/silencio-3d-website-attribution/（aiposthub／Philo〈SILENCIO 立體捲動網站案例：看到 AI 展示影片，先查作品年代與原始作者〉，2026-11-11；補充資料，主體在 [[opus-5-5-video-case-libraries]]）
source_10: https://www.aiposthub.com/ui-component-names-behavior/（aiposthub／Philo〈UI 元件名稱教學：下拉選單、抽屜、載入與手勢，怎麼寫成 AI 看得懂的需求？〉，2026-11-11；補充資料）
source_11: https://www.aiposthub.com/five-web-effects-ai-prompts/（aiposthub／Philo〈五種網頁效果名稱教學：毛玻璃、視差、輪播、跑馬燈與新粗野主義〉，2026-11-12；補充資料）
source_12: https://www.aiposthub.com/uiverse-galaxy-components/（aiposthub／Philo〈Uiverse Galaxy 元件庫教學：網站與 GitHub 快照怎麼選，複製前要看哪些授權〉，2026-11-11；補充資料）
official_refs:
  - https://github.com/heydamir/unslop
  - https://component.gallery/
  - https://transitions.dev/
  - https://agents.md/
type: article
status: processed
asset_value: 126
---

aiposthub 同一作者一週內的四篇系列文，都在回答「AI 做 UI 時，參考要怎麼給、交付要怎麼驗」：主文整理 X 上四則貼文（Damir Sokolovsky 的 unslop、Andrew Gao 的元件名字、Jonathan Wilke 推薦的 transitions.dev），另三篇分別處理介面文案、設計參考素材、元件展示影片。

> ⚠️ **來源性質**：四篇皆 **aiposthub 單一來源**（同站互為延伸閱讀，不構成交叉佐證）。貼文內容與 unslop SKILL.md 經 aiposthub 中文意譯，本庫**未回 GitHub／X 原文核對**。aiposthub 自做的三組實驗（元件名 9 次、文案指令 20 份、元件清單 10 份）都是**單一需求、單一模型（Opus 5.5）、小樣本、判準自訂**，作者自己標明不能推論到其他 AI。Damir 的前後對照是作者自己的示範、Andrew Gao 的「十倍」是他的說法，**都沒有獨立評測**；X 觀看數與 GitHub 星數（unslop 1.2 萬多星，資料時間 2026-11-09～10）只代表關注度。

## T（核心論點）

> **AI 做的介面「一眼假」，問題不在模型做不出來，而在你只給了「做得好看」——參考與驗收都要拆成可檢查的項目：要借用什麼、元件叫什麼或行為是什麼、每個狀態該發生什麼、改名後還成不成立。**

四個可操作的抓手：

1. **去模板感用清單，不用形容詞**：unslop 把改法拆成九項（間距、顏色、圖示、文案、字體、版面、細節、視覺、動態），最後做 🔑 **換名測試**——把產品名換成別家的，畫面還說得通，就是模板
2. **說出元件名字，或把行為寫清楚**：實驗中只說「跳出視窗」3 分、指名元件或白話寫行為都是 4 分——**名字不是唯一辦法，精確才是**
3. **寫出毫秒、像素與曲線**，不要寫「順一點」
4. **截圖只是一個時間點**：參考對齊視覺之後，要用狀態表（展開／收合／選中／過長／載入／失敗）與「做了什麼之後應該發生什麼」補齊互動

## B（適用場景）

**適用：**
- 用 Claude Code／Codex 等 agent 做前端原型、儀表板、落地頁，想避開紫色漸層、emoji 圖示、驚嘆號文案這類模板感
- 寫給 AI 的 UI 需求單、AGENTS.md／CLAUDE.md 的介面規則
- 看到「某模型會設計了」的展示影片時，判斷能不能當證據、怎麼轉成自己的需求清單

**不適用 / 注意：**
- 🔴 **減字會刪掉必要資訊**：加「少寫次要說明」指令後，五份設定頁**全部**刪掉不可復原提醒，只有三份在確認框保留後果——規則要明寫保留錯誤原因、權限、費用、不可逆後果
- 🔴 **元件展示 ≠ 能用**：畫面上有某元件，不代表接得上資料、處理得了失敗
- unslop 是 CC BY 4.0（可商用、要署名）；生成主視覺另接付費圖像服務（會先問）；作者另賣設計服務。transitions.dev 免費版可商用但不能轉包成競品，另有付費方案
- 🔴 unslop 影片與 SKILL.md 不完全一致：影片把產品名 EmberAI 改成 Ember，SKILL.md 卻寫明不改產品名；影片 10/27 發、repo 10/29 才建
- 安裝任何第三方 skill 前先讀它的 SKILL.md 與腳本（aiposthub 建議）

## R（操作步驟）

### 1. unslop：九項依序做，一項做完整個畫面再做下一項

安裝（README）：`git clone https://github.com/heydamir/unslop` 後 `cp -r unslop/skills/unslop ~/.claude/skills/`；用法 `/unslop this dashboard`、`/unslop the hero of <網址>`（Codex 用 `$unslop`）；README 稱支援 Claude Code、Codex、Google Antigravity，處理 Next.js／React／Vue／Svelte／Tailwind／純 HTML，只有網址或只有截圖也行（截圖先重建成靜態 HTML）。

流程：先看畫面（能跑就截圖）→ 依 `references/signs.md` 審查列出每個徵兆 → 決定改多少（徵兆少就只改那幾項、沿用品牌；沒問題就說沒有）→ 🔑 **寫五行方向（產品、性格、世界、重點時刻、招牌細節）後停下來等你回答**；性格不能寫 clean、modern、sleek、minimal、premium 這類形容所有模板的字 → 依序做九項 → 跑檢查表 → 回報。

| 項目 | 檢查重點（aiposthub 意譯 SKILL.md） |
|---|---|
| 1 間距 | 全用 4 的倍數；同類同尺寸；群組內 < 群組間；導覽列每列 32–36、列距 2–4；側欄 16、卡片 20–24、頁邊 24–32 |
| 2 顏色 | 一組帶色調的中性色階；文字三層；**只一個強調色且少用**，強調色上字對比 4.5:1；拿掉色相漸層、漸層文字、彩色光暈與陰影、霓虹邊框；邊線用文字色 6–10% 透明度 |
| 3 圖示 | emoji 全換成同一套線條圖示（沒有就用 lucide）、16 或 18px、線寬 1.5；沒資訊量的圖示拿掉；類別色用小色點 |
| 4 文案 | 標題說「為誰做什麼」；不用驚嘆號、不用「Welcome back 👋」；標籤要短；變化寫跟什麼比（+12% vs last month）；不用 supercharge／seamless／unlock／magic；查不到的宣稱（10,000+ teams、10x faster）拿掉；範例資料要像真的；PRO、New ✨ 徽章非必要就拿掉 |
| 5 字體 | 介面一組字體最多再配一個；字重 400／500（偶爾 600）；句首大寫、不用全大寫加寬字距；數字 tabular-nums；不用斜體強調 |
| 6 版面 | 保留原區塊與順序；app 維持真實比例（側欄 240–280）；落地頁首屏一個主要動作 |
| 7 細節 | 圓角成套（內＝外－內距，≥4；控制項 8–10、卡片 12–16、面板 14–20）；快捷鍵做成小按鍵框；計數用安靜小字；圖表放在安靜格線上、一張圖一個強調色；focus 框鍵盤看得到 |
| 8 視覺 | 拿掉填版面的裝飾（色球、星雲、發光格線、全像腦袋）；首屏視覺要說明產品的某件真事 |
| 9 動態 | 拿掉沒理由的循環動畫（非即時狀態的 pulse／ping、飄浮、視差）；不用 `transition-all`、彈簧、hover 放大；只轉 color／background／border／opacity／transform；**整個畫面一條曲線、少數幾個時長** |
| 換名測試 | 換成別家產品名還說得通 → 在文案、視覺、**招牌細節**（只有這產品會有、一致使用的小細節，例：監控工具的即時狀態點）上推更明確 |

五條「不要做」：不改產品名；不改產品是什麼與區塊順序；**不用新裝飾取代舊裝飾、不拿一種流行換另一種**（玻璃、顆粒、霓虹、bento 格）；不發明功能、宣稱或資料；不要每個產品都套同一外觀。

### 2. 元件：叫得出名字，或把四件事寫清楚

中文「彈窗」在 Component Gallery 至少對到四種（aiposthub 整理的對照）：

| 元件 | 定義（Gallery，意譯） |
|---|---|
| Modal（Dialog） | 疊在內容上，**要先處理它才能回到下面** |
| Popover | 從某元素彈出、**點擊觸發**、可放可互動元素 |
| Tooltip | 滑過觸發、只顯示說明 |
| Toast（Snackbar） | 像推播通知的提醒，不擋操作 |

**實驗**（2026-11-08，Opus 5.5、claude.ai 無痕新對話、團隊待辦單頁四功能、三種寫法各 3 次、Playwright 540×960 操作判分）：A「跳出視窗」中位數 3、B 指名元件 4、C 白話寫行為 4。唯一差別在「點頭像」：**A 三次都做成全頁遮罩的置中對話窗**，B／C 六次都是頭像旁的小面板。🔴 預訂門檻是 B 要比 A 多 2 分才算證明，**實際只差 1 分、未達門檻**；A 版的 CSS 類別也叫 tooltip／toast／dialog——模型本來就懂這些名字，只是沒被告知要哪一個。

寫法：知道名字就寫名字；不知道就寫清楚 **疊在哪、用什麼觸發（點或滑過）、要不要先處理才能回去、會不會擋其他操作**。

**元件清單實驗**（Fable 5.2 篇，另組 Opus 5.5、拆帳 App 元件展示頁各 5 份，29 種標準評分）：沒給名稱清單中位數 **12／29**，給 31 條名稱清單 **27／29**。🔴 B 組本來就拿到更多具體需求，不代表模型學會新能力，也**不是 Fable 5.2 vs Opus 5.5 的比較**；判準（Dialog 要有標題與確認／取消、Accordion 至少三列）放寬會改變分數。

### 3. 動態：寫出毫秒、像素、曲線

transitions.dev 免費版 CSS 數值（2026-11-09 讀取，**官方範例值、非業界標準**）：

| 轉場 | 動作 | 開／關（ms） |
|---|---|---|
| Modal | scale 0.96＋透明 → 100%＋淡入 | 250／150 |
| Dropdown | 97% → 100%，可設展開原點 | 250／150 |
| Toast | 下方 16px、模糊 2px、97% → 定位清晰淡入 | 350／250 |

規律：**開比關慢**；三組同一條曲線 `cubic-bezier(0.22, 1, 0.36, 1)`；都附 `prefers-reduced-motion` 關轉場。給 AI 的寫法範例（aiposthub 自組）：「彈窗開啟從 96% 放大並淡入 250 毫秒、關閉 150 毫秒；通知從下方升 16 像素加 2 像素模糊，開 350、關 250；曲線 cubic-bezier(0.22, 1, 0.36, 1)；系統開啟減少動態時關掉轉場。」🔴 只做了並排展示，**沒測使用者偏好**——給數字的目的是可重現、可調，不是證明更好看。更多動作的時長與緩動查表見 [[motion-reference-easing-dictionary]]。

### 4. 文案：AGENTS.md 一句規則＋刪改表

Zihua 貼文的原句：`Avoid unnecessary secondary labels and descriptions. Let the layout do the explaining.` aiposthub 建議再補一段自家限制（範例，非逐字翻譯）：

> 介面文案使用使用者熟悉的名稱。刪除不幫助操作的介紹、口號與重複提示，保留完成任務必須知道的錯誤原因、修改方式、權限及費用。每個按鈕說明按下後會發生的事。

測試（2026-11-08，Opus 5.5，設定頁與產品介紹頁各有無指令 × 5 次；🔴 **指令加在提示詞前，未測 agent 實際讀 AGENTS.md**；字數＝中文字＋英文單字×2）：設定頁中位數 130 → 52、介紹頁 553 → 245。副作用見 B 段（不可復原提醒被刪）。設定頁以操作為主、介紹頁要講清產品與條件——**不能用同一個字數目標管兩種頁**。

驗收：請 AI 同時交**刪改表**（原句、保留／刪除理由、對應情境）；用三情境走一次（第一次進來、輸入錯誤、完成操作）；按鈕與成功訊息用同一個動作名稱（「儲存設定」→「已儲存」）。

### 5. 設計參考：先說要借什麼，再補狀態

- 寫明要借用哪一部分（字體層級、側欄密度、展開方式），不要只說「做得像這張」——否則 AI 分不出必要內容與範例品牌的裝飾
- 參考影片要留出處；看到「某模型做的」先找原作與作者說明，再決定能不能當能力證據（Dom 的「Fable 5.2 真的會設計」是作者自述、無可重跑提示詞）
- 影片看得出方向與速度，看不出**觸發條件**（同樣的卡片放大可能是點擊、滑過或捲動）→ 補一句：「點卡片後圖片在 600 毫秒內展開成詳情頁，按返回反向收回原卡片，動畫途中可取消」（時間為示範值）
- 比較提示方式時固定內容、尺寸、通過條件；**先對照幾何位置與操作，再評美感**

狀態表（以側欄為例）：

| 狀態 | 需求要補的內容 |
|---|---|
| 展開與收合 | 寬度、文字是否隱藏、焦點留在哪 |
| 選中項目 | 怎麼表示目前位置 |
| 長標題與很多項目 | 換行、省略或捲動規則 |
| 載入與失敗 | 等待提示、重試入口、保留哪些內容 |

元件互動驗收（正常／等待／失敗）：

| 元件 | 畫面之外要檢查 |
|---|---|
| 金額輸入 | 空值、小數、負數、上限 |
| 檔案上傳 | 失敗能否重試、進度是否對應真實傳輸 |
| 確認對話框 | 取消是否保留資料、鍵盤焦點 |
| 倒數計時 | 歸零後狀態、重新整理是否改變結果 |

AI 說完成後先測：最主要操作 → 空資料 → 長文字 → 取消流程。

## C（關鍵行動）

- [ ] 下一個 AI 做的頁面：先列「要出現哪些元件」清單（叫不出名字就寫四件事：疊在哪／怎麼觸發／要不要先處理／擋不擋操作）
- [ ] 驗收時對畫面跑一次 unslop 九項清單＋換名測試；只改審出的項目、不拿新流行換舊流行
- [ ] 動效需求一律寫毫秒、像素、曲線與 reduced-motion
- [ ] 若在 AGENTS.md／CLAUDE.md 加減字規則，同時寫明「保留錯誤原因、權限、費用、不可逆後果」，並要求交刪改表
- [ ] 用截圖或影片當參考時，旁邊列出要借的部分＋觸發＋狀態＋通過條件，做成一張工作單照著驗
- [ ] 想驗證本條實驗結論：拿自己的一個畫面、同一份清單做前後比較（作者建議）

## 原始摘要

- **〈AI 做的介面怎麼去 AI 味？〉（2026-11-10，系列主文）**：四則 X 貼文表（Damir 10/27 影片 200 萬+、10/30 unslop 約 64 萬；Andrew Gao 2/28 約 183 萬＋3/2 長串六建議：給截圖〔Behance／Dribbble／Mobbin〕、先提幾個方案、禁用 Inter／Roboto／shadcn〔有爭議〕／漸層／emoji、鼓勵大膽、接 Figma MCP、選有視覺的 agent；Jonathan Wilke 9/12 約 30.8 萬）；Damir 影片改動逐格對照表（aiposthub 自行整理，作者未列）、落地頁改造；unslop 安裝、流程、九項清單、五條不要做；Component Gallery 四元件；9 次實驗；transitions.dev 數字；換名測試；限制清單。
- **〈AGENTS.md 怎麼減少介面廢話？〉（2026-11-11）**：Zihua 貼文一句英文規則；自家補充範例；20 份測試結果與副作用；刪改表與三情境驗收。站內延伸閱讀未收。
- **〈AI 設計參考怎麼給？〉（2026-11-11）**：Adrien Ninet 設計參考清單、Fayaz 介面展示（皆創作者展示、非本站實測）；先寫要借什麼；側欄狀態表；影片要補觸發條件；FAQ（不一定要影片、尊重素材權利、先測主要操作）。
- **〈Fable 5.2 設計展示怎麼看？〉（2026-11-12）**：Dom 11/10 拆帳 App 元件展示 24 秒影片；31 張卡片去重 29 種、25 張在 shadcn/ui 有同類（相似≠抄襲）、6 張沒有（數字加減、語音播放、倒數、星等、步驟清單）；Opus 5.5 名稱清單實驗 12 vs 27；四元件互動驗收表。

## 補充資料

**2026-11-19 補充（來源：wingzero〈Recent：做網站沒靈感？這座設計資料庫把近期好作品都整理好了〉，https://tools.wingzero.tw/articles/4075 ，2026-09-21）**：工具介紹文、未實測。

- **給參考時的找圖來源**：Recent（https://recent.design/ ）人工策展、品質優先，2026 年重啟後正式接替 Godly；分 Web／Interface／Branding／Typography／Motion／Illustration・3D 等類，網站區可依 AI、SaaS、Ecommerce 等產業篩
- 另收 **OG Images** 與 **App Store Screenshots**（依 App 類型分），可補本條「給截圖」來源（Behance／Dribbble／Mobbin）沒涵蓋的上架頁與分享圖
- 用法與本條 T 一致：先挑幾個喜歡的版面／字體／配色／動態案例，**拆成具體的設計方向**再交給 AI，而不是只說「做一個漂亮的 SaaS 網站」

**2026-12-01 補充（來源：aiposthub〈Transitions.dev 骨架動畫教學：讓 AI 生成介面有清楚節奏，也保留可用性〉，Philo，2026-10-14，https://www.aiposthub.com/transitions-dev-ui-skeleton-agent-design/）**——依 Jakub Antalik 的 X 貼文與 repo 說明（github.com/Jakubantalik/transitions.dev）整理，**作者未實測生成成果**，本條未回一手核對；補第 3 節 transitions.dev 之外的新功能：
- **UI 骨架生成 Skill**（repo 的 `skills/transitions-ui-generation`；安裝 `npx skills add Jakubantalik/transitions.dev`）：從元素結構畫出**虛線輪廓再揭露正式介面**，營造「AI 正在建立畫面」；兩種模式 `skeleton`（只骨架＋揭露）與 `skeleton-texts`（另加代理工作訊息、程式內容、階段提示）；宣稱不依賴額外套件、可配合不同框架
- 🔴 **先分「展示用」還是「等待用」**：展示動畫不能當成實際生成速度的證明；`skeleton-texts` 的階段文字要對應真實工作（沒有驗證紀錄就別寫「資料驗證完成」）
- 當**真實載入畫面**時的驗收（作者建議，非 Skill 內建）：動畫跟著**資料狀態**結束、不靠固定秒數；失敗要有錯誤說明與重試入口；重試前清掉舊狀態避免與上一輪疊在一起；無法估時就別顯示精確倒數——對應本條狀態表的「載入與失敗」列
- 🔴 `prefers-reduced-motion`：一般轉場片段有處理，**不能推定骨架生成範例與修改後程式也處理了**；減少動態時正式內容仍要出現（不能停在起點）；另驗**窄螢幕**（帶文字模式易因長字串／程式碼出現水平捲軸）、揭露過程不讓版面跳動
- 交付時保留**無動畫版本**；骨架節奏要和既有轉場同一組速度與幅度（用樣式變數集中管理），先只動一個元件
- 授權補充：免費與 Pro 素材條件不同（部分需登入）；程式部分 MIT，轉場與 Skill 可用於不限數量的個人／商業專案，不得重新散佈成競爭的轉場庫——與 B 段既有描述一致

**2026-12-01 補充（來源：aiposthub〈Scrolltide 教學：把動態首頁參考變成 AI 看得懂的設計需求〉，Philo，2026-10-25，https://www.aiposthub.com/ai-creative-scrolltide-guide/）**——🔴 **作者未實作**（文中範本明言「不是已完成的網站測試」）；**有推介關係**：Scrolltide 官網社群連結指向分享清單的 Himanshu 帳號，作者自己點出。只補第 5 節沒有的部分：
- **依問題選資源類型**（Scrolltide 分模板／元件／Shader／頁面區段／UI 畫面，2026-10-25）：整頁不會排 → 模板（保留真實內容）；缺一段展示 → 區段或元件（保留導覽與其他章節）；排版正常只調氣氛 → 背景效果（保留文字對比與操作區）。Free 標示只代表該項目，取得條件與重用範圍另看
- **先把首頁縮成一個訊息＋一個動作**，挑參考前填內容表：目標訪客／首頁主標／主圖（已取得使用權）／主要動作／支持資訊——這張表決定動態不能遮住什麼。🔴 **別讓 AI 生成不存在的客戶評價、品牌合作或交付數字**，進了漂亮模板更容易被當成事實
- 動態規則要寫「觸發條件＋開始／結束狀態」（停在哪、標題是否仍可見、能否往回捲），並限定「只採參考中的圖片進場關係，不複製品牌、文案與作品」；已有網站加「只改首頁主視覺，保留導覽、網址與其他章節」
- **首頁五情境驗收**（通過條件／失敗先改什麼）：第一次打開（讀得到服務與下一步）、**手機直向**（文字完整、按鈕沒被擠出）、**往下捲再回來**（內容沒消失或卡住）、**偏好減少動態**（資訊完整、無大幅持續移動）、**鍵盤操作**（找得到並能啟動主要連結）；捲動不能是讀到價格／聯絡方式的唯一途徑

**2026-12-16 補充（來源：aiposthub〈frontend-design 官方技能怎麼用？把五種模板感改成可檢查的設計需求〉，Philo，2026-11-11，https://www.aiposthub.com/frontend-design-skill-checklist/）**——解讀 Anthropic 官方 anthropics/skills 的 frontend-design SKILL.md（作者讀的是 2026-11-11 版本），非實測，本庫未回官方文件核對：
- 官方流程：先懂**主題、讀者、用途**（玩具網站和金融分析工作台的資訊密度、語氣、互動都不同）→ 設計計畫（把顏色、字體、版面、原則寫成一套小規則）→ 對照需求，確認不是在重複預設外觀 → 製作 → 自我檢查；客戶已指定視覺方向時以需求為準
- 🔑 **五種模板感特徵與檢查問句**：暖米色＋強對比襯線字＋陶土色（符合品牌與內容嗎？）／近黑底＋鮮綠或鮮紅（讀者任務需要這麼強的反差嗎？）／細線＋密集報紙欄位（手機閱讀與層級清楚嗎？）／同樣圓角陰影漸層的卡片（不同資訊被切成同樣重量了嗎？）／全大寫標籤＋裝飾性中點與箭頭（這些標記幫人理解了嗎？）
- 不是禁令：問題在「不分主題地出現」，清到零不等於變好，既有品牌就是米色也不必換——與 [[impeccable-style-ai-coding-guide]] craft-floor「定番非禁令」同一立場；也和 unslop 換名測試互補（一個查特徵，一個查是否屬於這個產品）
- 交給 AI：先給真實內容與主要動作（例：「讓店家查今日訂單與處理退款」），要兩個有差異的方向並說明各自怎麼幫這個任務；用**局部修改**（保留資料與既有互動、確認計畫後再改），才看得出改善來自哪裡；驗收照走手機、鍵盤焦點、空資料、錯誤提示
- 收尾問法：請 AI 解釋最醒目的顏色、字體、版面各在幫誰完成什麼，說不出理由的就是下一輪修改點（官方技能在清單中的位置見 [[anthropic-official-17-skills]]，其他驗收工具見 [[ai-design-skills-anti-template]]）

**2026-12-16 補充（來源：aiposthub〈SILENCIO 立體捲動網站案例：看到 AI 展示影片，先查作品年代與原始作者〉，Philo，2026-11-11，https://www.aiposthub.com/silencio-3d-website-attribution/）**——主體（歸因查核）在 [[opus-5-5-video-case-libraries]]，這裡只補第 5 節沒寫的一點：借動態網站參考時，**先拆故事再寫需求**——使用者在逛什麼、捲動時為什麼換場、最後一個畫面怎麼變成聯絡入口，看清每個互動對品牌目的的作用；接著用自己的內容寫一個小場景（例：三項服務各對應一個物件），整理成需求清單，再請 AI 做最小原型測閱讀、捲動與手機操作。

**2026-12-16 補充（來源：aiposthub〈UI 元件名稱教學：下拉選單、抽屜、載入與手勢，怎麼寫成 AI 看得懂的需求？〉，Philo，2026-11-11，https://www.aiposthub.com/ui-component-names-behavior/ ；〈五種網頁效果名稱教學：毛玻璃、視差、輪播、跑馬燈與新粗野主義〉，Philo，2026-11-12，https://www.aiposthub.com/five-web-effects-ai-prompts/）**——同系列兩篇教學文，作者整理、**未實測**（提示詞範本作者明言未替所有網站測試）；共同立場：**名稱只是共同詞彙，後面要接行為條件才能驗收**。補第 2 節「彈窗四種」以外的歧義：
- **「下拉選單」至少三種**：Select（從固定選項選一個值，選完欄位顯示結果）／Dropdown menu（執行分享、刪除等動作，點後清單關閉）／Combobox（輸入文字篩選，選中後填入欄位）——把搜尋需求交給純選單會少一個輸入入口
- **「加個 loading」至少三種**：Spinner（旋轉等待）／Skeleton（內容輪廓）／進度條（已完成多少）；🔴 **系統不知道完成比例就別顯示像真實進度的百分比**（與 transitions.dev 補充「無法估時別顯示精確倒數」一致）。Drawer 通常從邊緣進入、Sheet 常指覆蓋部分畫面的面板；手機底部面板要直接寫「從底部開啟、能否拖曳、背景可否操作」；長按手勢要指定是貼物件選單還是底部動作表
- 🔑 **每個互動補五項：名稱、觸發、位置、關閉、鍵盤**（範例：「點頭像後在頭像右下方開啟 Dropdown menu，列帳號設定與登出；點其他位置或按 Escape 關閉；不遮整頁；鍵盤可選擇」）；Accordion 一次開一項或多項、名稱本身不決定。專案固定一套名稱，別名以行為規格消歧；已有元件先沿用
- **五種效果名稱各要補的條件**：毛玻璃 Glassmorphism（文字對比、模糊範圍、背景內容；NN/g：玻璃感不代表每種背景上字都清楚）／視差 Parallax（哪一層移動、距離、手機處理；寫明移動的是背景圖，免得正文也追著捲）／輪播 Carousel（自動或手動、上下張、暫停）／跑馬燈 Marquee（方向、速度、停止、減少動態版本；🔴 MDN 不建議舊 `<marquee>` 元素，要用現代 CSS 動畫）／新粗野主義 Neobrutalism（套用範圍、字體色彩範圍；粗框不能取代操作回饋）
- 提示詞寫法「**區塊＋效果＋保留內容＋操作條件**」，一次只套一種效果、明寫「文字不改」並在交件時比對文字；自行移動的內容要給使用者控制（W3C APG 輪播模式：旋轉控制、鍵盤操作、可存取名稱，不能只留沒說明的小圓點）；驗收用手機寬度看文字裁切、控制鈕可點、停止動畫後資訊完整，毛玻璃要換不同背景測（風格表另見 [[ai-web-design-system-guide]]）

**2026-12-16 補充（來源：aiposthub〈Uiverse Galaxy 元件庫教學：網站與 GitHub 快照怎麼選，複製前要看哪些授權〉，Philo，2026-11-11，https://www.aiposthub.com/uiverse-galaxy-components/）**——教學文、未實測；補第 5 節「先說要借什麼」在**接入現成元件**時的做法：
- Uiverse 網站（uiverse.io）適合挑效果，GitHub Galaxy 倉庫（uiverse-io/galaxy）適合讀程式與版本紀錄；🔴 **兩者不一定同步**，倉庫內容以自己的 commit 時間為準，比較時找同一個元件對照程式與作者
- 複製前檢查：HTML／CSS 還是框架語法、是否依賴字體／圖片／外部套件；讀 README 與授權、**保留原作者**；元件夾帶的品牌、圖片、字型各依其條件；整庫放進產品前另看再散布條件
- 交給 AI：「**只借用這個互動與結構，顏色和字體沿用目前專案**」；請 AI 列出新增的選擇器與依賴，確認全域 CSS 只作用在目標元件、沒被既有規則蓋掉
- 驗收：手機（只在滑鼠移入才顯示文字的按鈕，手機看不到）、鍵盤、減少動態；換成**繁體中文長按鈕名稱**測尺寸與換行；一次只接一個元件（按鈕、開關或載入狀態擇一），測完再擴充

## 相關連結

- [[emil-design-engineer-skills]] — 設計工程師把隱性判斷（ease-out vs ease-in、半透明陰影 vs 實線邊框）做成 Skills，與 unslop 同為「把設計判斷寫成 AI 可遵循的規則」
- [[motion-reference-easing-dictionary]] — 782 種動態的動作／時長／緩動查表；要把動效寫成毫秒與曲線時，可與本條 transitions.dev 三組範例值並查
- [[taste-skill-anti-slop-frontend]] — 另一套反 slop 前端 Skill（三旋鈕＋風格變體）；unslop 則是「審查 → 方向 → 九項依序改」的流程型
- [[impeccable-style-ai-coding-guide]] — Impeccable v4.x 實驗的「改名後是否成立」＝本條換名測試；其「避開 AI 味本身會成為下一波 AI 味」對應 unslop「不拿一種流行換另一種」
- [[claude-code-design-skills-overview]] — 設計 Skill 精選（含 Hallmark 審美校準等線索）
- [[arc-ui-mcp-claude-code-component-workflow]] — 先查現成元件名稱與用途再安裝；與本條「說出元件名字」同一方向
- [[claude-code-ui-design-tools-10-repos-fact-check]] — UI 設計工具查核，同樣強調真實內容＋手機＋鍵盤驗收
- [[design-md-for-ai-ui]] — 用 DESIGN.md 描述視覺規格；本條的文案與動態規則可寫進同類檔案
- [[agents-md-guide]] — AGENTS.md 本體；本條介面文案規則的放置處
- [[ai-flavor-removal-writing-skills]] — 文字版的去 AI 味，與 UI 模板感是同一類問題
- [[agent-eval-regression-testing]] — 「做對一次不代表下次」：本條各實驗每組只跑 3～5 次，結論同樣只適用那幾次
- 📎 2026-11-19：[[ai-design-skills-anti-template]] — 驗收工具補充：Hallmark 三層檢查與八種寬度、Huashu Design 設計體檢、Jakub Krehel `interface-review`／`break`
- 📎 2026-12-01：[[figma-mcp-maker-checker-design-review]] — Figma 清稿的製作／檢查分離：檢查端唯讀、證據限 Plugin API 實測值、評分標準寫進 skill、兩圈不收斂交人
