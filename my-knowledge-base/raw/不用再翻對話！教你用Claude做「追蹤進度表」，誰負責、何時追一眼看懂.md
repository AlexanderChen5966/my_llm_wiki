---
title: "不用再翻對話！教你用Claude做「追蹤進度表」，誰負責、何時追一眼看懂"
source: "https://www.bnext.com.tw/article/93431/claude-artifact-desktop-app-guide"
author:
  - "[[韋惟珊]]"
published: 2026-12-10
created: 2026-12-10
description: "Claude Artifact現在能安裝成桌面App。本文示範用Claude製作小組跟進提醒表，並整理測試、安裝、分享權限與共用資料的設定方式。"
tags:
  - "clippings"
status: "inbox"
---
[![](https://pk-img.learnin.tw/prod/photos/2026-11/img-1795680706-16434.gif)](https://bnext.surveycake.biz/s/we8VP?utm_source=web_bn&utm_medium=logo_banner&utm_campaign=2026_AI%20TAIWAN&utm_content=182247&utm_term=channel_all)

2026.12.10 | [職場/工作術](https://www.bnext.com.tw/categories/digitalskill)

Claude Artifact現在能安裝成桌面App。本文示範用Claude製作小組跟進提醒表，並整理測試、安裝、分享權限與共用資料的設定方式。

[＃人工智慧](https://www.bnext.com.tw/tags/%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7) [＃AI](https://www.bnext.com.tw/tags/AI) [＃ai人工智慧](https://www.bnext.com.tw/tags/ai%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7) [＃AI工具](https://www.bnext.com.tw/tags/AI%E5%B7%A5%E5%85%B7) [＃Claude](https://www.bnext.com.tw/tags/Claude) [＃一天一AI](https://www.bnext.com.tw/tags/%E4%B8%80%E5%A4%A9%E4%B8%80AI)

---

早安呀！

每天一開電腦，你會先點開哪些東西？我通常會先看信箱、行事曆，還有一張記著「今天有哪些事要跟進」的表。

這張表不只我在看。誰在做什麼、進度到哪裡，小組常常得在群組裡互問一輪：

掌握最新AI、半導體、數位趨勢！訂閱《數位時代》日報及社群活動訊息

「上次送出去的文案，主管確認了嗎？」  
「設計稿什麼時候會好？」  
「客戶那邊有回覆了嗎？」

這些事不一定要今天完成，卻不能忘記。尤其是已經交給別人、正在等回覆的事，一忙起來，很容易忘了再確認。

我一直想請 AI 把這張表做成小工具。但做好之後，它總是留在某段對話裡。就算把連結分享給同事，大家每次要用，還是得先翻找。

最近， [Claude 推出「安裝為應用程式」（Install as app）測試版](https://www.bnext.com.tw/article/93214/claude-install-as-app-tutorial) 。用 Claude 做好的互動小工具（Artifact），現在可以直接安裝到電腦上，擁有自己的圖示和視窗。

這次我試著做了一張「跟進提醒表」。打開就能看到幾件事已經逾期、幾件今天要處理。事情完成後可以打勾；如果對方還沒回覆，也能把下次跟進日期往後延。

再加上負責人欄位和共享資料功能，就能做成小組共用的工具。分享給同事後，大家可以各自安裝成 App，也能查看同一份清單：誰負責什麼、哪些事還在等、什麼時候要再跟進，都能一眼掌握。有人更新一筆，其他同事也看得到。

不一定要導入完整的專案管理系統，也可以從小組每天都在做的一件事開始，請 AI 做出符合工作習慣的小工具。

想再省事一點，也可以在 Claude 連上信箱後，請它讀取信件，整理出還在等回覆、需要確認，或答應之後要處理的事情。確認內容後，再把它們加進這份清單。

實際要怎麼做？分享給同事時要注意什麼？我整理在下文。

你們小組最常在群組裡互問的是哪件事？ [點此連結](https://bnext.surveycake.biz/s/kyG4L) 跟我分享，我都會看。

## 用 Claude 做小組跟進提醒表，集中追蹤待回覆事項

![Claude 做的小工具，現在能安裝成桌面 App](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-12/img-mcp-55fec823727b3e1e.jpg)

Claude 最近推出「安裝為應用程式」測試版。請它製作的進度追蹤表、提醒清單、小計算機，都能安裝成 App，不必再打開 Claude、翻找對話。分享給同事後，他們也能各自安裝。

所有方案都能安裝，但必須使用 Claude 桌面版；網頁版和手機版不能安裝。App 請 Claude 執行的工作會計入方案用量。如果想讓小組一起新增、修改同一份資料，則需要使用支援資料儲存的 Claude 帳號，包括 Pro、Max、Ultra、Team 和 Enterprise。

如果想更進一步了解，也可以參考《數位時代》這篇實測： [〈AI工具秒變桌面App！Install as app教學，提示詞範本一次收〉](https://www.bnext.com.tw/article/93214/claude-install-as-app-tutorial)

## 把這段描述貼給 Claude，就能開始製作

![把這段描述貼給 Claude，就能開始製作](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-12/img-mcp-a59e2c4814ff1a66.jpg)

> 幫我做一個「小組跟進提醒表」小工具，之後我要把它安裝成電腦上的 App，每天打開查看，也要能分享給小組同事一起使用。大家看到的是同一份清單，任何人新增的事項都能讓其他人看到。
> 
> 我們要跟進的事情包括：等主管確認文案、等同事交設計稿、等客戶回覆合約。每筆事項都要有對象、要追蹤的事、負責人、下次跟進日期和狀態（等待中／已完成）。
> 
> 打開時，今天到期和已經逾期的事項排在最上面，並用顏色標示。可以新增、修改事項，也能勾選完成。資料要保留，關掉再打開時還在。有事項今天到期時，請跳出一則通知提醒我。
> 
> 介面使用繁體中文，簡單、好操作即可。不需要讀取電腦裡的檔案，也不用執行任何外部程式。

## 先在對話裡試用，再按「安裝為應用程式」

![先在對話裡試用，再按「安裝為應用程式」](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-12/img-mcp-8da592bdaea7a196.jpg)

Claude 做好後，先在對話裡試用：新增三筆事項、勾選完成一筆，確認排序是否正確。接著，把一筆今天到期的事項延後到明天，看看它會不會移到「之後」的分類。關掉再打開，也要確認資料是否保留。

如果操作不順手，可以直接請 Claude 修改，例如「按鈕做大一點」或「已完成的事項預設收起來」。調整到順手後，按右上角「分享」，再選「安裝為應用程式」，確認後就能安裝到電腦上。

我這次做出來的版本會在開啟 App 時檢查到期事項，App 圖示也會顯示今天要跟進幾件事。想省下每天自己開啟 App 的步驟，也可以試著請 Claude 設定開機時自動開啟。

## 分享給同事，至少設定為「編輯者」

![分享給同事，至少設定為「編輯者」](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-12/img-mcp-542e288fb61ac16b.jpg)

在小工具中按「分享」，加入同事的姓名或 email。權限至少要設為「編輯者」，只有檢視權限的人不能新增事項，也不能勾選完成。

同事收到連結後，要用 Claude 桌面版開啟並安裝。如果製作工具時使用了共享儲存空間，大家看到的就是同一份清單：你新增的事項，同事看得到；同事勾選完成的事項，你也看得到。

正式使用前，可以先請一位同事測試：你新增一筆事項，請他把日期延後，再確認自己這邊是否同步更新。確認雙方都能更新同一份資料後，再分享給整個小組。

## 安裝時不用先選權限，App 需要時會再詢問

![安裝時不用先選權限，App 需要時會再詢問](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-12/img-mcp-3fa5470ab268200c.jpg)

前面設定的分享權限，決定同事能不能操作清單；接下來要談的權限，則決定 App 能對你的電腦做什麼。兩者並不相同。

按下安裝時，畫面只會詢問是否要安裝。安裝後，App 預設只能做瀏覽器裡能完成的事，對清單、表格這類工具來說已經足夠。

如果想讓 App 跳出通知，就要開啟「App 權限」。例如按下「開啟到期通知」後，App 會再詢問是否允許顯示通知。

至於「完整電腦權限」，代表 App 可以執行程式，也能讀取、修改或刪除你的檔案，而且不會每次操作都再次詢問。

## 小工具可以繼續修改，不必重新安裝

![小工具可以繼續修改，不必重新安裝](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-12/img-mcp-d81810a72f0d21d4.jpg)

用了幾天後，如果發現還需要多一個欄位，或想讓「延後」功能直接提供下週一等選項，可以回到 Claude 修改原本的小工具。

修改後再次開啟 App，底部會出現「此應用程式有新版本」的提示，按下「重新載入」就會更新。功能不必一開始就全部想好，可以先做出小組用得到的版本，再依照實際使用情況慢慢調整。

[訂閱《一天一AI》日報](https://account.bnextmedia.com.tw/guest/subscribe?new_ids=44&utm_source=web_bn&utm_medium=post&tr_medium=website&tr_site_name=1day1ai&tr_space=post) ，每天跟你分享實用的 AI 小技巧！

> 延伸閱讀：  
> [Antigravity 怎麼用？讓 AI 整理整個資料夾，報價單、會議紀錄都能做成總覽](https://www.bnext.com.tw/article/93387/google-antigravity-knowledge-work-guide)
> 
> [AI 可以幫忙做什麼？3 個提問方向，重新設計工作流程](https://www.bnext.com.tw/article/93371/ai-workflow-new-solutions)

[![](https://cdn.bnextmedia.com.tw/img/16x9.png "12/15 顛覆職場新模式｜ 2026 AI實戰工作術（年末最終場）")](https://edm.managertoday.com.tw/AI_smartwork/?utm_source=web_bn&utm_medium=aa_event_er&utm_campaign=stage_1&utm_term=model_5 "12/15 顛覆職場新模式｜ 2026 AI實戰工作術（年末最終場）")

[12/15 顛覆職場新模式｜ 2026 AI實戰工作術（年末最終場）](https://edm.managertoday.com.tw/AI_smartwork/?utm_source=web_bn&utm_medium=aa_event_er&utm_campaign=stage_1&utm_term=model_5 "12/15 顛覆職場新模式｜ 2026 AI實戰工作術（年末最終場）")

[

活動詳情

](https://edm.managertoday.com.tw/AI_smartwork/?utm_source=web_bn&utm_medium=aa_event_er&utm_campaign=stage_1&utm_term=model_5 "12/15 顛覆職場新模式｜ 2026 AI實戰工作術（年末最終場）")

關鍵字： [＃人工智慧](https://www.bnext.com.tw/tags/%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7) [＃AI](https://www.bnext.com.tw/tags/AI) [＃ai人工智慧](https://www.bnext.com.tw/tags/ai%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7) [＃AI工具](https://www.bnext.com.tw/tags/AI%E5%B7%A5%E5%85%B7) [＃Claude](https://www.bnext.com.tw/tags/Claude) [＃一天一AI](https://www.bnext.com.tw/tags/%E4%B8%80%E5%A4%A9%E4%B8%80AI)

往下滑看下一篇文章

即時熱門文章

[1 跟三星大不同！張忠謀留下的另類董事會有何特色？獨掌大權的魏哲家將面臨哪些治理考驗？](https://www.bnext.com.tw/article/93379/bn374-tsmc-66-69) [2 曾想關門大吉！金寶如何一路做到代工業「東南亞王」？林百里、梁次震的「台大幫」創業傳奇](https://www.bnext.com.tw/article/93381/kinpo-2312-what-does-it-do-story) [3 想學AI別急著花錢！政府幫上班族出8成學費，近萬元課程自付不到2千元](https://www.bnext.com.tw/article/93404/ojt-training-subsidy-100k-ai-courses-2027) [4 掰了敦南、信義兩大店，誠品書店為何越做越好？明年公館再開3千坪新店！](https://www.bnext.com.tw/article/93397/eslite-gongguan-store-2027-nangang-osaka-fukuoka) [5 後量子密碼概念股有哪些？5大環節拆解，力旺、普鴻等11檔概念股一次看](https://www.bnext.com.tw/article/93373/post-quantum-cryptography-pqc-concept-stocks-taiwan) [6 Gemini 4 Live Translate上線！Google翻譯搭配任何耳機，就能聽懂70多種語言：教學一次看](https://www.bnext.com.tw/article/93396/gemini-4-live-translate-google-translate-headphones)

![花三年打開實證場域大門！水力凈綠能科技借力桃園青創資源，讓冷卻水塔散熱效率成為企業的綠色資產](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/ea3q-1793672925.jpg?w=1200&output=webp)

2026.11.03 | [服務創新](https://www.bnext.com.tw/categories/service)

花三年打開實證場域大門！水力凈綠能科技借力桃園青創資源，讓冷卻水塔散熱效率成為企業的綠色資產

從除垢技術走向節能減碳服務，水力凈透過桃園市政府青創輔導、產業鏈結與場域實證，累積技術成果與應用經驗，建立企業市場信任，為商業化奠定基礎。

---

分享

「如果客戶只需要除水垢，我會建議他不要買我的東西。」水力凈綠能科技共同創辦人暨執行長宋富璘的一句話，道出這家新創與傳統除垢業者最大的不同。對於仰賴大型空調與冷卻系統的企業而言，水垢不只是清潔問題。當它附著於管線與熱交換設備，散熱效率便可能下降，連帶增加電費與維護成本。也因此，水力凈從水垢處理技術出發，結合了物聯網（IoT）監測與第三方驗證，將散熱改善轉化為可量化的節能減碳服務。

## 不只解決水垢，更要替企業省下電費與維護成本

說起水力凈的技術起點，竟來自一次意外發現。宋富璘回憶，團隊最初投入飲用水相關技術，卻發現經過處理的水，竟讓電熱水壺內原本附著的水垢逐漸脫落，因而開始思考能否應用於工業冷卻水塔。「傳統方式就是很化學，它會傷害環境，因為化學具有腐蝕性，也會侵害冷卻系統。」宋富璘指出，化學清洗雖能暫時改善結垢，但水垢可能反覆生成，企業仍須承擔設備耗損與維護成本。

水力凈因此研發「WSB水垢炸彈」，運用特殊液體與封裝技術，藉由循環水流動產生共振作用。宋富璘解釋，依據團隊提出的技術原理，這項技術能抑制新水垢形成，並促使既有水垢脫落，減少化學藥劑使用。根據團隊內部估算，技術導入有機會讓大型熱交換散熱片等設備零件的使用壽命延長約40%。對企業而言，除了改善結垢問題，更重要的是降低設備維護成本，並提升冷卻系統的運轉效率。

為了量化技術導入後的改善成效，水力凈也導入IoT感測器，每分鐘蒐集冷卻水塔運轉數據，透過出水溫度與環境濕球溫度之間的「趨近溫度」等指標，評估散熱表現。宋富璘指出，依團隊採用的估算方式，趨近溫度每下降1°C，冰水主機可能有約3%至4%的節能減碳效益，實際幅度仍須依設備條件計算。這些數據還能進一步產出節能減碳報告，並透過空調技師及SGS相關第三方驗證，提供企業評估設備改善與規劃減碳措施的依據。

## 從桃園青創輔導到智慧桃園提案，花三年跨越市場信任門檻

然而，有技術、有數據，並不代表企業就願意立即採用。「其實一路以來都很艱辛，不是馬上就導入了，真的不是這樣。」宋富璘坦言，水力凈為了進入公部門相關場域，歷經多次溝通、測試與審查，前後投入約三年。這段過程中，桃園市政府提供的創業資源，成為團隊尋找實證機會的重要助力。透過桃園市政府青年事務局相關活動，以及育成、加速器的輔導，水力凈獲得參與展會、媒體曝光及產業交流的機會，逐步建立與公部門及企業接觸的管道。

「新創要面對企業是不容易的。」宋富璘特別肯定加速器的產業鏈結能力。對B2B技術團隊而言，找到願意了解、測試新方案的單位，本身就是商業化的重要一步。

水力凈先從初步除垢測試著手，讓相關單位實際觀察改善情況。隨後，團隊參與桃園市政府「智慧桃園」相關提案並獲選，進一步提出整合IoT監測、散熱效率分析與數位管理的完整方案。「因為除水垢你們也看到了，那是不是可以透過智慧化的方式，讓你們得到節能減碳以及智慧化管理的成效？」宋富璘回憶，這是當時向相關單位提出的構想。經過約半年的評估與協調，團隊才取得進一步導入的機會。

目前，水力凈已累積三處公部門相關場域的驗證經驗。宋富璘表示，三處場域均已完成節能減碳報告與相關第三方驗證，其中一處驗證場域的冷卻水塔，更量測到趨近溫度下降1.2°C的成果。對水力凈而言，桃園市政府提供的場域實證機會，不僅讓團隊得以在不同使用環境中檢驗技術，也累積了節能數據、設備管理及服務導入經驗。「如果官方都認同這個項目，是不是市場就比較認同了？」宋富璘坦言，這是團隊積極投入公部門實證的重要考量。如今，這些實際案例已成為水力凈向企業展示技術效益、爭取合作機會的重要基礎。

## 從實證走向企業市場，先以20家客戶建立服務模式

隨著實證成果逐步累積，水力凈也開始積極拓展企業市場。目前團隊以五年租賃的方式，提供整合WSB設備、IoT監測與節能減碳報告的完整服務，並持續與企業洽談合作。宋富璘透露，已有約6至7家企業進入報價及合作條件協商階段，但他並不急著追求客戶數量，而是將2027年的目標設定為服務20家企業。

「你一次接100家跟接20家，量體不同，產生的問題也不同。」他認為，現階段最重要的是建立從現場勘查、設備安裝到數據監測、報告產出的完整服務流程，確保每個環節都能穩定運作，再逐步擴大客戶規模，並評估東南亞、中東及美國等海外市場的發展機會。從除垢技術走向節能減碳服務，水力凈逐步累積實證成果與市場經驗。桃園市政府提供的青創輔導、產業鏈結及場域驗證機會，則成為團隊拓展企業市場的重要助力。

即時熱門文章

[1 跟三星大不同！張忠謀留下的另類董事會有何特色？獨掌大權的魏哲家將面臨哪些治理考驗？](https://www.bnext.com.tw/article/93379/bn374-tsmc-66-69) [2 曾想關門大吉！金寶如何一路做到代工業「東南亞王」？林百里、梁次震的「台大幫」創業傳奇](https://www.bnext.com.tw/article/93381/kinpo-2312-what-does-it-do-story) [3 想學AI別急著花錢！政府幫上班族出8成學費，近萬元課程自付不到2千元](https://www.bnext.com.tw/article/93404/ojt-training-subsidy-100k-ai-courses-2027) [4 掰了敦南、信義兩大店，誠品書店為何越做越好？明年公館再開3千坪新店！](https://www.bnext.com.tw/article/93397/eslite-gongguan-store-2027-nangang-osaka-fukuoka) [5 後量子密碼概念股有哪些？5大環節拆解，力旺、普鴻等11檔概念股一次看](https://www.bnext.com.tw/article/93373/post-quantum-cryptography-pqc-concept-stocks-taiwan) [6 Gemini 4 Live Translate上線！Google翻譯搭配任何耳機，就能聽懂70多種語言：教學一次看](https://www.bnext.com.tw/article/93396/gemini-4-live-translate-google-translate-headphones)

[![造王者](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/djap-1795674149.jpg?w=600&output=webp)](https://www.bnext.com.tw/magazine/view/130321)