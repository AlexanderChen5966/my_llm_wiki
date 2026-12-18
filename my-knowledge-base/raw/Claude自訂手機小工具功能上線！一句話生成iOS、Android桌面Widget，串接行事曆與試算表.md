---
title: "Claude自訂手機小工具功能上線！一句話生成iOS、Android桌面Widget，串接行事曆與試算表"
source: "https://www.bnext.com.tw/article/93503/claude-custom-phone-widgets-ios-android"
author:
  - "[[李先泰]]"
published: 2026-12-15
created: 2026-12-15
description: "Anthropic推Beta新功能，一句話即可請Claude打造iOS與Android主畫面小工具，可串接App資料並定時更新。"
tags:
  - "clippings"
status: "inbox"
---
Anthropic在12月14日推出新功能，使用者只要在對話中用一句話描述想看的內容與樣式，Claude就能做出手機主畫面小工具（widget），支援iPhone、iPad與Android，還能抓取已連接App的資料，例如下一場會議的重點、產品上線前剩下的待辦事項。

這項功能以beta形式開放給Pro、Max與Ultra付費方案用戶，做好之後就能和其他App的小工具一起擺上主畫面，想修改也只要再跟Claude說一聲。

## 說一句話就生成：看官方怎麼示範

Anthropic公布了幾組示範與對應的提示詞，使用者可以直接拿來用，不過生成的小工具樣式不一定完全相同：

掌握最新AI、半導體、數位趨勢！訂閱《數位時代》日報及社群活動訊息

- **會議準備** ：輸入「幫我做一個主畫面小工具，顯示我的下一場會議、需要知道的重點，以及加入會議的按鈕」，小工具就會倒數會議開始時間，並列出備忘重點與開會地點。
- **上線倒數** ：指定團隊的上線日期與剩下的工作，例如QA測試、定價頁與媒體資料包，小工具會顯示倒數天數與待辦清單。
- **店鋪訂單** ：在Android上，小工具可以捲動瀏覽店鋪試算表裡的訂單，還能直接在小工具裡打字，問Claude哪樣商品賣得最好。

## 背後怎麼運作？更新頻率與用量要留意

有些小工具需要存取App或其他資訊，Claude通常會先徵求使用者同意。每個小工具只能使用一個已連接Claude的App（官方稱為連接器），或是使用者核准的網站；小工具本身也能呼叫Claude，例如從會議資料裡挑出開會前需要知道的重點。

即使關掉Claude App，小工具仍會持續更新，通常每15到60分鐘刷新一次。但若連續7天沒有打開App，來自Claude與連接器的更新就會暫停，直到再次開啟為止。

**值得注意的是，建立小工具會計入方案的用量上限，小工具向Claude發出的請求也算在內，即使App沒開也一樣** 。超過上限後，若使用者有開啟用量額度（usage credits），就會改從額度扣除。

Android版還能配合桌布風格。

## 還有哪些限制？怎麼加到主畫面

小工具仍在beta階段，Anthropic坦言Claude不一定第一次就做對。小工具也還不能分享給別人，大部分健康與金融類連接器不支援；根據Claude說明中心，無痕對話中無法建立小工具，特大尺寸則需要搭配iOS 27的iPhone。

裝置方面，iPhone與iPad須升級到iOS或iPadOS 26.4以上，Android手機則需Android 12以上，並把Claude App更新到最新版。在iPhone上加入小工具的步驟如下：

1. 在Claude對話中請它做一個主畫面小工具，做好後先打開Claude App一次。
2. 長按主畫面，點選「編輯」，再點「加入小工具」，選擇Claude。
3. 滑到「Widgets」，選擇想要的尺寸，點「加入小工具」。
4. 點「選擇」，挑出剛做好的小工具。

若在加入小工具的清單裡找不到Claude，Claude說明中心指出，原因可能是App開啟了Face ID或Touch ID鎖定，iOS會隱藏這類App的小工具，長按Claude圖示關閉該設定即可。

> 延伸閱讀： [Claude又解鎖新功能！AI工具秒變桌面App、免費版也能用，實作教學與提示詞一次看](https://www.bnext.com.tw/article/93214/claude-install-as-app-tutorial)

資料來源： [Anthropic官方介紹](https://claude.com/resources/articles/make-widgets) 、 [Claude說明中心（iOS小工具）](https://support.claude.com/en/articles/18999074)

本文初稿為AI編撰，整理．編輯/ 李先泰