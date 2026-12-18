---
title: "Obsidian 串接 Ollama 本地模型教學：Smart Connections 外掛打造 100% 離線不連網的私人第二大腦"
source: "https://www.aiposthub.com/obsidian-smart-connections-ollama-offline-second-brain-20261213/"
author:
  - "[[Philo]]"
published: 2026-12-13
created: 2026-12-15
description: "想用 AI 整理個人筆記又怕資料上傳雲端外洩？本篇手把手教你用 Obsidian 串接 Ollama 本地模型與 Smart Connections 外掛，零月費打造 100% 離線私人第二大腦，從安裝、模型選擇到常見卡關排解一次看懂。"
tags:
  - "clippings"
status: "inbox"
---
週五晚上十點，你在公司加班寫年度考績自評，突然想起三個月前曾把專案檢討、客戶抱怨和主管建議全寫進 Obsidian 筆記裡。你打開 ChatGPT 想請 AI 幫忙歸納重點，手指卻在按下貼上的前一秒停住，因為筆記裡有客戶全名、報價底線與部門內部流程。

只要把文字貼進雲端對話框，資料就離開了你的電腦。對台灣許多在科技業、金融業或公部門工作的上班族來說，公司資安規範明文禁止將內部文件上傳外部 AI 服務，就算個人日記與理財筆記，也很少人願意交給第三方伺服器分析。

這正是 **Obsidian 串接 Ollama 本地模型** 近年在知識管理圈爆紅的原因。透過開源外掛 Smart Connections，你可以把整個筆記庫的語意搜尋與 AI 問答完全搬回自己的電腦裡執行，即使拔掉網路線也能正常運作。

整套方案不需要寫任何一行程式碼，也不用綁定月費 20 美元的雲端訂閱，只要電腦記憶體有 16GB 以上就能跑得動。從安裝 Ollama、挑選適合繁體中文的向量與對話模型，到排除設定時最常遇到的連線錯誤，接下來我們一步步帶你完成設定。

![Obsidian 串接 Ollama 本地模型教學：Smart Connections 外掛打造 100% 離線不連網的私人第二大腦](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai-news-30-20261213-cover-25.png)

官方視覺與產品參考（來源：https://github.com/brianpetro/obsidian-smart-connections）

## 為什麼需要 Obsidian 串接 Ollama？雲端 AI 無法解決的隱私痛點

很多人剛開始使用 Obsidian 時，習慣把待辦事項、會議紀錄、讀書心得與私人日記全部丟進同一個 Vault（筆記庫）。當筆記數量超過五百篇，光是靠資料夾分類或關鍵字搜尋，往往會漏掉半年前寫過卻忘記標題的關鍵靈感。

傳統的關鍵字搜尋只能比對「字面完全相同」的詞彙，如果你當時寫的是「客戶希望壓低維護費」，半年後卻搜尋「報價談判空間」，系統就會顯示找不到任何結果。這時候就需要「語意搜尋（Semantic Search）」與「檢索增強生成（RAG）」，讓 AI 理解句子背後的含義並主動幫你找出關聯筆記。

問題在於，市面上多數主打 AI 知識庫的雲端工具，都必須把你的整包筆記上傳到遠端伺服器建立索引。一旦服務商修改隱私條款、帳號被盜，或是公司 IT 部門封鎖特定網域，累積多年的第二大腦就面臨外洩或停擺的風險。

採用 **Obsidian 串接 Ollama** 的本地架構後，情況完全不同。所有筆記的向量轉換（Embedding）與對話推論都在本機的 CPU 或 GPU 上完成，資料從頭到尾不會經過任何外部網際網路。

| 比較項目 | 雲端 AI 筆記方案 | Obsidian + Smart Connections + Ollama |
| --- | --- | --- |
| 資料隱私性 | 筆記須上傳第三方伺服器 | 100% 留在本機硬碟，斷網可用 |
| 費用結構 | 每月約新台幣 600–700 元訂閱費 | 完全免費開源，僅消耗本機電力 |
| 硬體需求 | 無門檻，瀏覽器即可使用 | 建議 16GB RAM 以上（Mac 或獨顯 PC 更佳） |
| 繁體中文表現 | 依賴大型商用模型，理解力極佳 | 視選用的開源模型而定（如 Qwen3、Gemma） |
| 自訂彈性 | 受限於平台預設介面與上限 | 可自由替換向量模型與對話模型 |

延伸閱讀： [16GB 顯卡 vs 16GB Mac 統一記憶體跑本地 AI！用 ollama ps 檢查 100% GPU 載入與 Gemma 4 實測門檻](https://www.aiposthub.com/16gb-vram-vs-mac-unified-memory-ollama-ps-gpu-20261213/)

## 事前準備：硬體門檻檢查與 Ollama 安裝流程

在動手安裝外掛之前，先確認自己的電腦是否具備足夠的記憶體與硬碟空間。本地端跑 AI 最吃重的資源不是處理器速度，而是記憶體容量（RAM 或顯示卡 VRAM），因為模型必須整個載入記憶體才能順暢吐字。

如果你的電腦是 Apple Silicon（M1、M2、M3 或 M4 系列）的 Mac，只要具備 16GB 統一記憶體，就能同時負擔輕量級向量模型與 7B 至 9B 參數的對話模型。若是 Windows 桌機或筆電，建議配備至少 8GB 顯示記憶體（VRAM）的 NVIDIA 顯示卡，或擁有 16GB 到 32GB 的系統記憶體。

硬碟空間方面，一個向量模型大約佔用 300MB 至 600MB，一個日常對話模型約佔 4GB 至 6GB，因此預留 15GB 以上的可用空間會比較從容。確認環境沒問題後，請依照以下步驟安裝 Ollama：

1. 前往 [Ollama 官方網站](https://ollama.com/?ref=aiposthub.com) 下載對應作業系統（macOS、Windows 或 Linux）的安裝檔。
2. 執行安裝程式並完成啟動，macOS 畫面上方選單列或 Windows 右下角系統匣會出現一隻小羊駝圖示，代表背景服務已經啟動。
3. 打開終端機（macOS 開啟「終端機」，Windows 開啟 PowerShell 或命令提示字元），輸入 `ollama --version` 並按下 Enter，若能正常顯示版本號就代表安裝成功。

預設情況下，Ollama 會在電腦本機的 `11434` 連接埠（Port）待命。你可以把這個連接埠想像成電腦內部的專屬窗口，等一下 Obsidian 裡的 Smart Connections 外掛就是透過這個窗口，把筆記段落送給 Ollama 處理。

## 挑對模型是關鍵：向量模型與對話模型怎麼下載？

很多新手照著網路教學安裝完 Ollama，卻發現外掛搜尋出來的中文筆記牛頭不對馬嘴，最常見的原因就是選錯了模型。在 **Obsidian 串接 Ollama** 的架構中，我們其實需要「兩種」分工完全不同的模型。

第一種是「向量模型（Embedding Model）」，負責閱讀你的每一篇筆記，並把它轉換成電腦能比對距離的數學向量，用來做語意搜尋與相關筆記推薦。第二種是「對話模型（Chat / LLM Model）」，負責把找到的筆記內容消化整理，再用自然流暢的繁體中文回答你的問題。

針對台灣用戶最在意的繁體中文語意準確度，建議分別在終端機執行以下指令下載這兩款模型：

```bash
ollama pull bge-m3
ollama pull qwen3:8b
```

`bge-m3` 是目前開源界對多語言與中文語意理解最穩定的向量模型之一，如果你希望索引速度更快且筆記多以英文為主，也可以改用官方常見的 `nomic-embed-text`。對話模型選擇 `qwen3:8b`（或 `gemma3:4b`、`llama3.2`）則能在 16GB 記憶體環境下維持流暢的繁體中文對話品質。

下載完成後，請在終端機輸入 `ollama list` 確認清單中同時出現這兩個模型名稱。記得把終端機顯示的完整標籤名稱（包含冒號後面的 `:8b` 或 `:latest`）記下來，等一下填寫外掛設定時必須一字不差。

## Smart Connections 外掛安裝與本地連線設定

回到 Obsidian 介面，接下來要安裝核心主角 Smart Connections。這套由開發者 Brian Petro 維護的開源外掛，在 [Smart Connections GitHub 專案頁面](https://github.com/brianpetro/obsidian-smart-connections?ref=aiposthub.com) 上累積了數千顆星標，最大特色是把底層索引引擎獨立為 Smart Environment，完全支援本機端運行。

請在 Obsidian 視窗左下角點擊齒輪圖示進入「設定」，點選左側選單的「第三方外掛程式（Community plugins）」。如果你之前沒用過第三方外掛，必須先點擊「啟用第三方外掛程式」按鈕解除安全限制，接著點擊「瀏覽（Browse）」並搜尋 **Smart Connections** 。

找到外掛後點擊「安裝（Install）」，安裝完畢記得按下「啟用（Enable）」。此時你的右側邊欄應該會出現一個類似網絡連線的圖示，但先別急著開始聊天，我們必須先把引擎從預設的雲端模式切換到本地 Ollama。

進入 Obsidian 設定頁面，在左側最下方的「第三方外掛程式」列表中點選 **Smart Connections** ，依照以下三個區塊完成設定：

1. **設定本地向量模型（Embed Model）：** 找到 Smart Environment 或 Embedding Model 的設定區塊，將 Model Platform 切換為 **Ollama** ，並在模型名稱欄位填入剛剛下載的 `bge-m3`（或 `nomic-embed-text`）。
2. **設定本地對話模型（Smart Chat）：** 找到 Chat Model 設定區，把 Platform 改選為 **Ollama** 。接著在主機網址（Host / Base URL）確認為 `http://localhost:11434`，模型名稱則填入 `qwen3:8b`。
3. **檢查排除資料夾（Exclusions）：** 如果你的筆記庫裡有大量模板（Templates）、附件資料夾或每日自動匯入的純紀錄檔，建議在 Excluded folders 欄位先把它們排除，能大幅縮短第一次建立索引的時間。

設定儲存後，Smart Connections 就會開始在背景讀取你的 Markdown 筆記，並呼叫 Ollama 的向量模型逐一建立索引。這個步驟只在第一次設定時需要較長時間，筆記數量若在一千篇以內，通常幾分鐘內就會跑完，之後每次修改筆記都只會針對變動部分進行增量更新。

延伸閱讀： [xiaozhi-esp32-server 自架教學：Docker 把小智語音接到自己的伺服器與 Ollama](https://www.aiposthub.com/xiaozhi-esp32-server-docker-ollama-self-host-guide-20261212/)

## 實戰操作：關掉 Wi-Fi 測試語意搜尋與私人知識庫問答

為了驗證這套系統是否真的做到 100% 離線可用，建議你在索引進度條跑到 100% 之後，直接把電腦的 Wi-Fi 關掉或拔掉網路線來做實測。打開右側邊欄的 **Smart Connections** 視窗，你會立刻看到它根據你目前正在閱讀的筆記，自動列出最相關的五到十篇歷史筆記。

這個功能在寫報告或整理思緒時特別實用。很多時候你只是在寫一篇新的專案規劃，右側欄卻突然把半年前某次失敗案例的檢討筆記推到你眼前，提醒你別再踩同一個坑，這就是向量語意比對比傳統標籤更聰明的地方。

接著點開上方的 **Smart Chat** 分頁，試著在對話框用自然語言提問，例如：「幫我整理過去半年內所有跟客戶 A 報價有關的筆記，列出他們最在意的三個條件」。你也可以在輸入框裡輸入 `@` 或透過資料夾選單，指定 AI 只針對特定幾篇筆記回答問題。

如果發現 AI 回答時夾雜了簡體中文，這在開源模型上相當常見。你只需要在 Smart Chat 的系統提示詞（System Prompt）設定中，加上一句「請一律使用台灣繁體中文回答，並採用台灣常用科技與商業用語」，就能讓輸出語氣立刻貼近本地習慣。

## 常見卡關排解：連線失敗、CORS 錯誤與記憶體爆表怎麼辦？

實際在設定 **Obsidian 串接 Ollama** 時，台灣用戶最常碰到的錯誤不是步驟做錯，而是作業系統安全機制或背景服務衝突。以下整理三個最常見的故障情境與解法，遇到紅字報錯時可以直接對照處理。

### 問題一：顯示 Failed to fetch 或無法連線至 localhost:11434

Obsidian 本質上是基於 Electron 框架打造的桌面應用程式，有時會因為內部的跨來源資源共用（CORS）安全限制，被 Ollama 擋下連線請求。遇到這種情況，請確認 Ollama 是否允許來自 Obsidian 的請求。

在 macOS 上，你可以打開終端機執行 `launchctl setenv OLLAMA_ORIGINS "*"`，然後完全結束並重開 Ollama 應用程式。在 Windows 上，則是打開「編輯系統環境變數」，新增一筆使用者變數名稱為 `OLLAMA_ORIGINS`，值設為 `*`，接著重新啟動 Ollama 即可解決。

### 問題二：換成 127.0.0.1 還是連不上 Ollama

部分使用 VPN 或公司代理伺服器（Proxy）的電腦，系統可能會把 `localhost` 導向 IPv6 的位址，導致跟預設監聽 IPv4 的 Ollama 對不上。最簡單的解法是把 Smart Connections 設定裡的 Host 網址，從 `http://localhost:11434` 直接改成 `http://127.0.0.1:11434`，通常就能立刻恢復正常。

### 問題三：電腦風扇狂轉、筆記索引跑到一半當機

如果在建立向量索引或對話時覺得電腦卡頓，代表同時載入向量模型與對話模型已經超出你的實體記憶體負荷。這時請打開終端機輸入 `ollama ps` 檢查目前的載入狀態，看看模型是不是被迫切換到純 CPU 慢速運算。

解決辦法是換用參數量更小的模型，例如把 `qwen3:8b` 改為 `qwen3:4b` 或 `gemma3:4b`，或是進入 Ollama 設定調整模型閒置卸載時間，讓向量索引跑完後釋放記憶體，再來進行對話問答。

## 誰最適合這套完全離線的第二大腦？

把 **Obsidian 串接 Ollama** 並不是為了追求像雲端旗艦模型那樣的寫詩或複雜程式生成能力，它的真正價值在於「零妥協的資料主權」與「零邊際成本的日常檢索」。

當你的工作涉及機密合約、醫療紀錄、未公開的財務數據，或是單純想把私人日記交給一個永遠不會偷窺的助手整理時，這套免費開源的本地組合是目前門檻最低、也最可靠的選擇。

建議你今天就可以先建立一個只有幾十篇筆記的測試庫，照著上述步驟完成安裝並關掉 Wi-Fi 實測一次，或點擊上方的延伸閱讀了解 16GB 記憶體硬體門檻，一步步打造真正屬於自己的離線第二大腦。

## 常見問題（FAQ）

### Q1：Obsidian 串接 Ollama 需要付費訂閱任何方案嗎？

不需要。Obsidian 個人使用免費，Ollama 與 Smart Connections 外掛也都是免費開源軟體，下載本地模型同樣不收費。只要你的電腦硬體符合記憶體門檻，從安裝到日常問答完全不需要任何月費或 API 儲值費用。

### Q2：沒有獨立顯示卡（例如文書筆電）也能用 Smart Connections 跑本地模型嗎？

可以，但速度與模型大小會受限制。只要系統記憶體有 16GB，純靠 CPU 依然能執行 `bge-m3` 向量索引與 4B 參數的小型對話模型，只是等待 AI 吐字的時間會比有獨立顯卡或 Apple Silicon Mac 稍慢一些。

### Q3：如果之後換電腦，Smart Connections 建立好的索引要重新跑嗎？

Smart Connections 會把向量索引檔案直接儲存在你的 Obsidian Vault 資料夾內（通常位於 `.smart-env` 隱藏資料夾中）。只要你把整個筆記庫資料夾完整複製到新電腦，並且安裝相同的向量模型，就不需要全部重新運算。

### Q4：除了 Ollama，Smart Connections 還支援其他本地 AI 工具嗎？

支援。除了 Ollama 之外，Smart Connections 也相容 LM Studio 或任何提供 OpenAI 相容本地端點（Local OpenAI-compatible API）的推論引擎，設定邏輯同樣是填入本機端點網址與模型名稱即可。

### Q5：手機版 Obsidian 也能用 Obsidian 串接 Ollama 的離線模式嗎？

若要做到 100% 離線且不經外部網路，手機版受限於記憶體無法直接執行大型本地模型。但如果你在家中有開啟區域網路（例如透過 Tailscale 或內網 IP），可以將電腦端 Ollama 對內網開放，讓手機在同一個私人網路下安全連線檢索，無須經過任何第三方雲端伺服器。