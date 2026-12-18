---
title: "讓ChatGPT、Claude變嚴格家教！Jane Street開源「蘇格拉底指令」，3步驟貼上就能用"
source: "https://www.bnext.com.tw/article/93554/jane-street-socratic-tutor-ai-learning-skill"
author:
  - "[[李先泰]]"
published: 2026-12-17
created: 2026-12-18
description: "Jane Street開源Socratic Tutor把AI變成只問不講家教，靠反詰與降等逼出真理解，3步驟改造ChatGPT與Claude一次看。"
tags:
  - "clippings"
status: "inbox"
---
美國創投Menlo Ventures合夥人Deedy Das（本名Debarghya Das）於2026年12月17日在X分享美國量化交易公司Jane Street開源的「socratic-tutor」Skill（ [Deedy Das的X貼文](https://x.com/deedydas/status/2133234052027342865) ），截至12月17日下午已累積逾26.5萬次瀏覽、4,029個讚與7,114次收藏。

他在留言區透露，自己每周花4小時用這套工具自學，主題橫跨資本結構、AI推論工程與經濟學、密碼學協議、AI Agent寫程式最佳實踐、總體經濟學與敘事結構，並形容效果遠勝99%的老師。

同樣想弄懂「AI推論成本怎麼算」，一般人的做法是請AI寫一篇千字懶人包，讀起來很順，關掉視窗卻往往忘得一乾二淨。但若套用Jane Street這套「蘇格拉底家教（Socratic Tutor）」工具後，AI第一句不但不給答案，反而會先出題考你。

掌握最新AI、半導體、數位趨勢！訂閱《數位時代》日報及社群活動訊息

## 為什麼叫AI「不要給答案」，反而學得更快？

這套做法的核心，是刻意製造「認知阻力」，對抗看摘要產生的理解錯覺。 **AI天生是補全機器，你越快拿到漂亮結論，大腦越沒有機會自己走完推論過程。**

查看 [Jane Street的GitHub開源頁面](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor) 就會發現，`socratic-tutor`只是一份寫給AI讀取的說明檔（`SKILL.md`），裡面透過四條嚴格規則，把原本喜歡討好使用者的聊天機器人改造成鐵面家教：

- **先拆技能再摸底** ：把學習主題拆成4到10個子技能，先出3到5題由淺入深測試，畫出0到5級文字進度地圖（0代表完全沒概念，5代表能教會別人且能處理邊界案例）。
- **每次只問一題且禁止拍馬屁** ：檔案明文規定不准說「嘗試得很好（Great try!）」之類的恭維語。答錯時AI不會直接給正解，而是改問更窄的引導題逼你自己發現矛盾；連續答錯2到3次才會簡短解釋，並立刻換角度重考。
- **答對反而被反詰** ：就算你答對了，AI偶爾也會刻意扮演「惡魔辯護人（Devil's advocate）」唱反調，追問「你確定嗎？如果遇到某個例外怎麼辦」，測試你能不能在壓力下捍衛答案。
- **通過兩次才升等，複習失手直接降級** ：每個子技能必須在2次以上獨立檢核過關（至少1次不能是剛講完就立刻背誦）才會升等。學到後面還會無預警突擊複習前面章節，一旦答錯就降級重練。

## 一般人跟工程師怎麼裝？3步驟帶你把AI改造成嚴格家教

> **重點框** ：這套模式會刻意放慢對話節奏，只適合有時間深蹲的學習場景，趕時間查資料時請另開一般對話。此外，官方原文為英文，繁體中文使用者務必在指令最上方補上一句語言要求。

### 第1步：取得官方原始指令檔

打開 [SKILL.md原始檔頁面](https://raw.githubusercontent.com/janestreet/agent_skills/master/socratic-tutor/SKILL.md) ，全選並複製整份純文字內容（檔案大小約5KB）。不需要安裝任何外掛，也不用申請開發者帳號。

### 第2步：貼入AI工具系統指令

![Step2〉貼入系統指令並加上中文要求](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-12/img-mcp-66e2e6ae243ee50c.png?w=900&output=webp)

若你是平時只用網頁或手機App的一般使用者，打開 [ChatGPT](https://chatgpt.com/) 的自訂指令（Custom Instructions）或Projects、 [Claude](https://claude.ai/) 的Projects，或 [Gemini](https://gemini.google.com/) 的Gems，將剛剛複製的英文原文貼進指令設定欄位。建議在最上方加上以下三行中文微調指令，確保互動與口吻貼近台灣讀者：

```
請全程使用台灣繁體中文與我互動，維持原有的0到5級進度條格式。
請嚴格遵守下方所有提問與評等規則，不要因為切換語言而放寬標準或提前給答案。
以下是你要遵守的教學規範：
```

如果你是 [Claude Code](https://claude.com/product/claude-code) 或 [Cursor](https://cursor.com/) 等AI寫程式工具用戶，則可將檔案存成`skills/socratic-tutor/SKILL.md`。這份檔案頂部設有「意圖守門員（Guard）」，平時問「什麼是X」仍會直接回答，只有當你明確說出「教我」「考我」「帶我精通」時，才會啟動蘇格拉底測驗迴圈。

### 第3步：輸入主題啟動摸底測驗

![Step3-1〉輸入主題啟動摸底測驗](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-12/img-mcp-45e7834721b0e77b.png?w=900&output=webp)

設定完成後，在對話框貼入以下範本即可開始（可將括號內的主題換成「AI推論成本經濟學」「企業資本結構」或「ETF折溢價機制」）：

```
請用蘇格拉底家教模式教我「[填入你想徹底搞懂的主題]」，先從摸底診斷開始。
```

我們實際在Claude專案貼入上述指令，並輸入主題「ETF折溢價機制」測試。Claude沒有直接解釋名詞，而是先把主題拆成7個子單元，涵蓋市價與淨值、計算定義、初級市場申購買回、套利收斂與失靈情境等面向，接著一次只出一題，連續跑完5題摸底測驗。

作答過程中，AI對前4題都只簡短回覆「收到」，完全沒有給任何評價或提示。5題結束後，系統印出0到5級文字進度地圖，將整體程度標為40%，並以我們在申購買回機制答得較模糊為由，直接指定該單元為1級起點（滿分5級）。

![Step3-2〉取得0到5級技能進度地圖](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-12/img-mcp-6245290a870e32d3.png?w=900&output=webp)

進入正式練習後，當我們刻意給出「券商拿現金跟投信換新單位」的不完整說法，Claude沒有說「很好」拍馬屁，而是直接點出「這種做法確實存在，但它只是其中一種，而且你的描述裡有個環節還沒交代清楚」，隨即縮窄問題，反問成分股成交價差該由券商、投信還是原投資人吸收。

## 進度怎麼存、卡關怎麼辦？5個內建指令一次看

這份教學框架內建五組隨時可用的隱藏口令，不用死背英文，在對話中直接輸入英文指令（或對應中文要求）就能即時控制節奏：

- **`show progress`** ：隨時叫出最新的0到5級技能進度地圖。
- **`harder`／`easier`** ：覺得題目太簡單或太吃力時，即時調整考題難度。
- **`just tell me`** ：單題逃生門，只破例直接講解當前這一題的答案，不會破壞整體嚴格家教模式。
- **`save state`** ：結束當次練習前輸入這句，AI會整理出一塊濃縮進度文字，記錄主題、各子技能等級、已學範圍與常見迷思。
- **`resume from:`**：下次重開新對話時，輸入這句並貼上先前存下的進度文字塊，就能無縫接著練，這也是Deedy Das能維持每周4小時長期學習的關鍵操作。

## 使用前必知的3個限制

**值得注意的是，蘇格拉底家教模式並沒有替AI消除錯誤的能力，它只改變了互動方式。**

正式投入每周數小時練習前，以下三個限制建議先放在心上：

1. **刻意拖慢節奏，不適合趕工查資料** ：只要你需要的是「立刻查出某個參數怎麼設」或「十分鐘內寫完簡報大綱」，這套模式只會讓你煩躁，請切換回一般對話視窗。
2. **無法根除AI幻覺，冷門領域恐強化錯誤** ：如果主題屬於極冷門領域或新近實務，AI本身的出題前提就可能出錯；經過一輪輪反問後，錯誤觀念反而會更深地刻進腦中，重要知識仍須對照一手文件或權威教材核對。
3. **本質只是一份約5KB純文字檔，沒有自動記憶** ：它並不是獨立軟體或資料庫，關掉對話視窗就會忘光進度；如果你忘了在結束前輸入`save state`，下一次就得重新摸底。

想真正把跨領域知識變成自己的東西，靠的從來不是多讀幾份懶人包。下一次想啃硬核主題時，先關掉快速摘要的習慣，再套上這份框架，讓AI考倒你一次！

> 延伸閱讀： [裝別人寫的Skill安全嗎？同一份Skill能在Claude、ChatGPT、Gemini通用嗎？](https://www.bnext.com.tw/article/91857/third-party-skill-security-cross-platform)

資料來源： [Deedy Das X貼文](https://x.com/deedydas/status/2133234052027342865) 、 [Jane Street agent\_skills GitHub](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor)

本文初稿為AI編撰，整理．編輯/ 李先泰