---
title: "用 MCP、A2A 與 Antigravity 做家用網路安全代理：freeCodeCamp 教學步驟與限制"
source: "https://www.aiposthub.com/agentic-home-network-security-mcp-a2a-antigravity-tutorial-20261212/"
author:
  - "[[Philo]]"
published: 2026-12-14
created: 2026-12-14
description: "freeCodeCamp 12 月 8 日刊出家用網路安全代理教學，用 MCP、A2A、A2UI、Flutter 與 Serverpod 4 打造能盤點 Wi-Fi、藍牙裝置並由人確認隔離的雙代理系統。整理架構、安裝步驟、Gemini API 門檻，以及只能掃描自家網路的安全守則。"
tags:
  - "clippings"
status: "inbox"
---
打開路由器的管理頁面，連線裝置清單裡常常有一串看不懂的名稱：一組隨機的 MAC 位址、一台不記得何時連上的電視盒、某個叫不出名字的智慧插座。家裡的 Wi-Fi 裝置越來越多，真正知道每一台是什麼的人卻越來越少。

freeCodeCamp 在 2026 年 12 月 8 日刊出 Anna Muzykina 撰寫的教學，示範如何用 MCP、Agent2Agent（A2A）、A2UI、Flutter 與 Serverpod 4，在 Google Antigravity 這類代理式編輯器裡做出一套家用網路安全代理。它會盤點 Wi-Fi、藍牙與 BLE 裝置，由 AI 分流可疑設備，最後由人確認是否隔離。

這則教學在 X 上引發大量討論，對台灣想練習 MCP 與多代理架構的開發者特別實用，因為它有完整程式碼、明確步驟，題目也貼近生活。先說清楚前提：這套系統只能用在你自己擁有或管理的家用網路，作者也在文中特別強調這一點。

## 這個家用網路安全代理能做什麼

作者把成品稱為 Home Network Sentinel，是一個 Bento 格狀排版的儀表板，列出家中 Wi-Fi 網路上的裝置，以及附近的藍牙與 BLE 裝置。介面支援深色與淺色主題，上方有一個可展開的 AI COPILOT 區塊，用來顯示代理的分析結果與警示。

系統有兩種模式可以切換。LIVE LAN 模式掃描你自己的私人區網，DEMO LAB 模式則使用模擬資料，內建 Apple Watch Ultra、兩支 iPhone、訪客 Android 手機、MacBook Pro、客廳攝影機、Apple TV 與掃地機器人等示範裝置，其中幾台被設定成有漏洞的模擬設備。

![家用網路安全代理深色模式儀表板](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai100-095-img1.png)

Home Network Sentinel 深色模式儀表板，警示卡片附有隔離與確認按鈕（圖片來源：freeCodeCamp 教學原文）

| 功能 | 教學中的做法 |
| --- | --- |
| Wi-Fi 裝置盤點 | 偵測私人 /24 網段介面，讀取 arp -a 結果 |
| 裝置辨識 | 讀取 Bonjour 的 dns-sd 紀錄，辨識路由器、Mac、Windows 電腦與 iPhone |
| 藍牙配對裝置 | macOS 上用 system\_profiler 讀取已配對配件 |
| BLE 鄰近裝置 | 用輕量 CoreBluetooth 輔助程式被動偵測，並以訊號強度估算距離 |
| 可疑裝置分流 | 分流代理區分正常裝置與可疑節點 |
| 隔離裝置 | 必須由人在 AI COPILOT 卡片按下確認 |

藍牙與 BLE 掃描在原文中只描述了 macOS 的做法，Windows 使用者如果想做同樣功能，需要自己找替代方案。BLE 距離是用訊號強度推估，只能當作參考，不是精確的公尺數。

## 架構拆解：MCP、A2A 與 A2UI 各負責什麼

這篇教學同時用到三個協定，很容易混淆。MCP 是讓 AI 編輯器操作開發工具的介面，A2A 是代理之間交辦任務的協定，A2UI 則是代理把結果變成使用者介面的格式。三者分工不同，放在一起正好示範一個完整的代理應用從開發到執行的樣貌。

| 協定或元件 | 在這個專案中的角色 |
| --- | --- |
| MCP | Serverpod App Studio 內建 Dart 與 Serverpod 兩組 MCP 伺服器，共 24 個工具，讓編輯器代理能讀伺服器日誌、產生資料庫遷移、分析 Dart 型別並熱重啟預覽 |
| A2A v1.0 | 分流代理把可疑裝置清單以任務形式交給威脅分析代理，任務狀態包括提交、處理中、需要授權與完成 |
| A2UI v1.0 | 伺服器串流 JSON 訊息，Flutter 只渲染事先核准的原生元件，模型不會送出原始程式碼 |
| Genkit | Dart 後端呼叫 Gemini 模型的 SDK |
| PostgreSQL | 內嵌資料庫，儲存裝置與資安事件紀錄 |

代理部分分成兩個。SnifferTriageAgent 使用 gemini-4-hydrogen，備援是 gemini-3.5-flash-lite，負責讀取最新的裝置資料，把正常裝置和可疑的 Wi-Fi、BLE 節點分開。ThreatAnalysisAgent 使用 gemini-4-carbon，只接收被標記的裝置，評估風險後停在「需要授權」狀態，等人確認才寫入資安事件紀錄。

作者解釋了為什麼要拆成兩個代理：讓單一代理同時處理不可信的外部資料、又擁有完整權限，很容易被提示詞注入攻擊利用。分流代理只負責初步篩選，威脅分析代理只看被挑出來的節點，最後的隔離動作還要經過人類確認，三道關卡降低了誤判與被操控的風險。

延伸閱讀： [Eclipse 基金會推出開源 AI Registry Beta！集中管理 MCP 伺服器、Agent Skills 與 A2A 代理的跨廠商信任清單](https://www.aiposthub.com/eclipse-foundation-ai-registry-mcp-a2a-beta-20261209/)

## 開始前要準備什麼：硬體、軟體與費用門檻

這套教學的門檻比想像中低，因為 Serverpod App Studio 會幫你裝好 Flutter SDK、Dart 與資料庫，不需要另外安裝 Docker。作者表示照著做大約 10 分鐘就能看到可運作的畫面，這是作者自己的說法，實際時間會受網路與電腦效能影響，第一次安裝工具鏈時通常要多預留一些下載時間。

| 項目 | 需求 | 費用說明 |
| --- | --- | --- |
| 作業系統 | macOS 或 Windows | 原文未提到 Linux |
| Serverpod App Studio | 原文建議 0.4.1 以上版本 | 官網下載 |
| 代理式編輯器 | Google Antigravity、Claude Code 或 Cursor 擇一 | 依各家方案而定 |
| Gemini API 金鑰 | 從 Google AI Studio 建立 | 依 Google 的 API 計費與免費額度規定 |
| Serverpod Cloud | 選用，部署成網頁版才需要 | 需帳號，雲端版只能跑 DEMO LAB |

費用的主要變數是 Gemini API 與編輯器方案。每次掃描後都會呼叫兩個代理，如果你頻繁重新掃描，API 用量會累積，建議在 Google AI Studio 設定好用量提醒。原文沒有提供每次掃描的 API 成本估算，我們也沒有找到官方數字。

延伸閱讀： [Google Antigravity 週活躍開發者突破 500 萬大關！雲端遠端代理升級、Gemini 額度重置與 AI 寫碼工作流搶市戰](https://www.aiposthub.com/google-antigravity-5m-wau-remote-agents-20261208/)

## 照著做的步驟：從建立專案到接上雙代理

教學的流程是先讓 App Studio 建好專案骨架，再用四段提示詞請代理式編輯器逐步把功能做出來。這種寫法和傳統教學不同，讀者主要是學習怎麼下指令、怎麼檢查代理的產出，而不是逐行抄程式碼。

![](https://www.youtube.com/watch?v=V6AeFyEFedM)

Serverpod App Studio 入門操作示範，教學原文在開啟編輯器步驟也引用這支影片（來源：Serverpod 官方 YouTube）

| 步驟 | 動作 | 檢查點 |
| --- | --- | --- |
| 1 | 從 serverpod.dev/appstudio 下載並安裝 App Studio | 按下 Install 完成內建工具鏈安裝 |
| 2 | 新增專案 network\_security，編輯器選 Antigravity | 約一分鐘後看到預覽畫面 |
| 3 | 點 Open in Antigravity 開啟編輯器 | 在 Manage MCP Servers 看到 24 個工具已連線 |
| 4 | 第一段提示詞：建立介面、資料模型與掃描端點 | 核准計畫後熱重啟，看到 DEMO LAB 裝置 |
| 5 | 第二段提示詞：加入 LIVE LAN 掃描與模式切換 | 在自家網路切到 LIVE LAN 看到真實裝置 |
| 6 | 建立 Gemini API 金鑰並寫入 passwords.yaml | 檔案預設不進版本控制 |
| 7 | 第三段提示詞：建立 A2A 雙代理流程 | 執行 dart analyze、套用資料庫遷移 |
| 8 | 第四段提示詞：建立 A2UI 串流與原生卡片 | AI COPILOT 區塊出現分流與威脅分析結果 |

金鑰設定是最容易出錯的地方。原文的做法是把 geminiApiKey 加在 network\_security\_server/config/passwords.yaml 的 development 區塊，縮排要和既有的 database、redis 對齊，存檔後熱重啟。這個檔案預設被 git 忽略，千萬不要為了方便把它改成會被提交，否則金鑰會跟著程式碼一起公開。

如果你之前在電腦上裝過舊版 Serverpod 命令列工具，原文建議先執行停用指令，避免和 App Studio 內建的版本衝突。部署到 Serverpod Cloud 是選用步驟，雲端版本會自動退回 DEMO LAB 模式，因為雲端主機看不到你家的區網。

![Serverpod App Studio 左側伺服器日誌與右側 Home Network Sentinel 預覽](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai100-095-img2.png)

App Studio 執行中畫面：左側是伺服器日誌，右側預覽可見 LIVE LAN／DEMO LAB 切換與 AI COPILOT 區塊（圖片來源：freeCodeCamp 教學原文）

## 安全守則：只掃描自家網路，隔離前一定要人確認

作者在文中寫得很清楚：LIVE LAN 掃描只能在你擁有或管理的私人家用 Wi-Fi 上執行，絕對不要在公共網路、飯店、研討會或鄰居的網路上使用，並引用歐盟 GDPR 與德國刑法第 202a、202c 條說明理由。在台灣，未經授權入侵或干擾他人電腦與網路設備，同樣可能觸犯刑法第 36 章「妨害電腦使用罪」（第 358 條至第 363 條），不要心存僥倖。

實務上有幾個習慣值得養成。在公司、學校或咖啡廳展示這個專案時，一律切到 DEMO LAB；家中有室友或家人時，先告知你在做什麼；掃描結果裡有其他人的裝置名稱與 MAC 位址，屬於個人資料，不要截圖上傳到社群，錄製教學影片時也記得把這些欄位打上馬賽克。

| 情境 | 建議模式 | 原因 |
| --- | --- | --- |
| 自己家、自己管理的路由器 | LIVE LAN | 唯一適合真實掃描的環境 |
| 公司、學校、共享辦公室 | DEMO LAB | 你沒有網路管理權限 |
| 咖啡廳、飯店、公共 Wi-Fi | DEMO LAB | 掃描他人裝置可能違法 |
| 公開展示或錄影教學 | DEMO LAB | 避免暴露真實裝置資訊 |
| 部署到 Serverpod Cloud | 自動為 DEMO LAB | 雲端看不到家用區網 |

另一個要釐清的是「隔離」的實際效果。根據原文，隔離動作是透過 toggleQuarantine 更新資料庫中的裝置狀態，重啟後仍會保留；文中沒有說明這個狀態會自動同步到路由器去封鎖連線。如果你發現真正可疑的裝置，仍要登入路由器管理頁面手動封鎖，或更換 Wi-Fi 密碼。

也別忘了，AI 代理只是盤點與提醒的工具，家用網路的基本防護仍要先做好：更改路由器預設的管理密碼、定期更新韌體、把智慧家電放在獨立的訪客網路，並關閉用不到的遠端管理功能。這些設定做完，代理掃描出來的可疑清單才會短而有意義。

## 從這個專案能學到的三個代理設計觀念

第一是權限分層。分流代理只讀資料、不做決定，威脅分析代理只看被挑出的節點，真正改變狀態的隔離動作留給人類。這個結構可以直接套用到其他場景，例如客服代理先分類工單、專責代理再處理退款，最後由主管核准金額。

第二是介面由白名單元件組成。A2UI 讓模型只能從事先核准的元件目錄中挑選要顯示什麼，而不是自己產生任意程式碼。這降低了模型被誘導輸出惡意內容的風險，也讓介面風格保持一致，適合用在任何需要讓 AI 動態產生畫面的應用。

第三是模擬模式優先。DEMO LAB 讓開發、展示與雲端部署都不碰真實資料，只有在確定環境安全時才切到 LIVE LAN。很多團隊開發代理時直接連正式資料，出錯時代價很高，先做一套可信的模擬資料，是比較穩健的做法。

## 適合誰、不適合誰，以及專案現況

這篇教學最適合三種人：想實際練習 MCP 與 A2A 多代理架構的開發者、已經在用 Flutter 或 Serverpod 想看代理應用怎麼整合的工程師，以及想用一個具體題目學習代理式編輯器工作流程的學生。題目貼近生活，做出來的成品也容易向別人解釋，放進作品集時，面試官一看就懂你解決了什麼問題。

不適合的情況也很明確。如果你想要一套能直接取代路由器防火牆或企業級入侵偵測系統的產品，這個專案還差得遠，它是教學示範，不是經過資安驗證的工具。只用 Linux 的開發者，以及需要完整藍牙功能的 Windows 使用者，也要有自己補功能的心理準備。

GitHub 上的 Anna-Myzukina/network\_security 在 12 月 1 日建立，撰寫本文時只有個位數星數，GitHub 也沒有偵測到授權檔。沒有授權條款代表預設保留著作權，拿來學習沒有問題，但如果想把程式碼用在商業產品裡，應先聯絡作者確認。

延伸閱讀： [《modelcontextprotocol/python-sdk》官方實戰入門！如何用 Python 幫 Claude 與 Cursor 寫出第一個自訂 MCP 工具？](https://www.aiposthub.com/modelcontextprotocol-python-sdk-custom-mcp-guide-20261209/)

## 常見問題（FAQ）

### Q1：freeCodeCamp 這篇家用網路安全代理教學在做什麼？

它示範用 MCP、A2A v1.0、A2UI v1.0、Flutter 與 Serverpod 4，在 Antigravity 等代理式編輯器中做出能盤點家中 Wi-Fi、藍牙與 BLE 裝置，由 AI 分流可疑設備、最後由人確認隔離的雙代理系統。

### Q2：做這個專案需要付費嗎？

Serverpod App Studio 可從官網下載，主要費用來自 Gemini API 與你選用的代理式編輯器方案，部署到 Serverpod Cloud 則需要帳號。原文沒有提供每次掃描的 API 成本，建議在 Google AI Studio 設定用量提醒。

### Q3：Windows 可以做嗎？Linux 呢？

Serverpod App Studio 支援 macOS 與 Windows，但原文中的藍牙與 BLE 掃描只描述 macOS 的做法。原文沒有提到 Linux 支援。

### Q4：可以用它掃描公司或咖啡廳的網路嗎？

不可以。作者明確要求 LIVE LAN 只能用在自己擁有或管理的家用網路，在公司、學校、公共 Wi-Fi 或展示場合應使用 DEMO LAB 模擬模式。未經授權掃描或存取他人網路，在台灣也可能涉及刑法第 36 章「妨害電腦使用罪」的刑責。

### Q5：MCP 和 A2A 有什麼不同？

在這個專案中，MCP 讓編輯器裡的 AI 操作 Dart 與 Serverpod 開發工具，例如讀日誌與跑資料庫遷移；A2A 則是兩個執行期代理之間交辦任務的協定，讓分流代理把可疑裝置交給威脅分析代理。

### Q6：按下隔離後，裝置真的會被斷網嗎？

根據原文，隔離是把裝置狀態寫入資料庫並持續保留，文中沒有說明會自動在路由器上封鎖連線。發現可疑裝置時，仍應登入路由器手動封鎖或更換 Wi-Fi 密碼。