---
title: "Claude又解鎖新功能！AI工具秒變桌面App、免費版也能用，實作教學與提示詞一次看"
source: "https://www.bnext.com.tw/article/93214/claude-install-as-app-tutorial"
author:
  - "[[陳祈安]]"
published: 2026-11-25
created: 2026-11-26
description: "Claude推出Install as app功能，免費版也能把AI做的互動工具裝成Mac、Windows桌面App。"
tags:
  - "clippings"
status: "inbox"
---
AI做出來的工具，現在可以直接安裝到電腦上！Anthropic於11月24日 [宣布推出「Install as app」功能](https://claude.com/resources/articles/install-as-app) ，使用者可以將Claude生成的互動工具（Artifacts）安裝成Mac或Windows桌面App，不必自己寫程式或打包軟體，也不用申請API Key，直接沿用Claude帳號就可以。

安裝後，App會有自己的圖示與獨立視窗，還能固定在Mac的Dock或Windows工作列。日後若想修改功能，只要回到Claude下指令，已安裝的App也會同步更新。

這項功能目前為Beta版，正陸續向所有方案開放，包含免費版。本文一次整理製作步驟、5個實用提示詞與權限設定重點。

掌握最新AI、半導體、數位趨勢！訂閱《數位時代》日報及社群活動訊息

> ### 文章目錄
> 
> [Claude Install as app是什麼？使用條件有哪些？](#install-as-app)  
> [如何用Claude製作自己的App？4步驟完整教學](#how-to-make-app)  
> [Claude自製App可以做什麼？5個實用提示詞](#prompts)  
> [Claude自製App安全嗎？哪些權限要特別注意？](#permissions)  
> [Claude Install as app常見問題FAQ](#faq)

## Claude Install as app是什麼？使用條件有哪些？

過去，使用者透過Claude的Artifacts功能製作記帳工具、互動圖表或小遊戲，通常需要在Claude或瀏覽器中開啟。現在則能將這些工具直接安裝到電腦上，像一般桌面App一樣使用。

App和原本的Artifact一樣，可以使用Claude及已設定的連接器，例如讀取Gmail、Google日曆的資料；若要發送桌面通知、在選單列顯示圖示或讀取電腦檔案，則須另外經過使用者授權。

支援方案、系統與版本等使用條件，整理如下：

| 項目 | 說明 |
| --- | --- |
| 支援方案 | Free、Pro、Max、Ultra、Team、Enterprise（Beta版，陸續開放中） |
| 支援系統 | Mac、Windows桌面版 |
| 版本要求 | Claude桌面版6.28899.0以上 |
| 是否需要寫程式 | 否 |
| 是否需要API Key | 否 |
| 是否需要連網及登入Claude | 是 |

Team及Enterprise用戶可能受到組織管理員的權限設定限制，若找不到「Install as app」選項或無法開啟所需權限，可請組織擁有者確認是否已啟用。另外，採HIPAA合規設定或混合部署的組織，目前無法使用此功能。

> 延伸閱讀： [Claude把圍棋作業變遊戲！不會寫程式，也能做出5關兒童陪練](https://www.bnext.com.tw/article/92988/claude-artifacts-go-practice-game-for-kids)

## 如何用Claude製作自己的App？4步驟完整教學

以下以製作一款個人工作待辦事項App為例。

### Step 1. 下載或更新Claude桌面版

前往 [Claude官方網站](https://claude.com/download) 下載Mac或Windows桌面版。如果已經安裝，可透過以下方式檢查更新：

- **Mac：** 點選上方選單「Claude」→「Check for Updates」。
- **Windows：** 點選☰選單內的「Help」→「Check for Updates」。

![Step1：下載或更新Claude桌面版](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-2f3e7b1a321b054b.png?w=2000&output=webp)

前往claude.com/download依電腦系統下載Mac或Windows桌面版，已安裝者先檢查更新。

圖／ 數位時代實測

### Step 2. 輸入提示詞，讓Claude製作App

開啟Claude對話視窗，直接描述想要製作的App、需要具備哪些功能，以及希望呈現的介面。

以下提示詞可直接複製使用：

```
幫我製作一個個人工作待辦事項App，以Artifact呈現，具備以下功能：新增、編輯及刪除任務；設定截止日期與優先順序；將任務依工作、個人生活分類；顯示今日待辦及逾期任務；儲存任務紀錄，重新開啟後仍可查看。介面使用繁體中文，設計簡潔，適合每天開啟使用。
```

Claude生成Artifact後，可先在預覽視窗測試功能。如果不符合需求，直接透過對話請Claude修改即可。

輸入提示詞範本，讓Claude以Artifact製作個人工作待辦事項App。

圖／ 數位時代實測

### Step 3. 點選Install as app，安裝至電腦

確認功能符合需求後，在Claude桌面版主視窗開啟該Artifact，依照以下步驟安裝：

1. 點選Artifact的標題選單，或Share（分享）選單。
2. 選擇「Install as app」。
3. 點選「Install」確認安裝。

![Step3：把Artifact安裝成App](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-11fef5dd7b4e37af.png?w=2000&output=webp)

### Step 4. 開啟App，測試功能與修改方式

安裝完成後，就可以從電腦直接開啟App。

- **Mac：** 在個人使用者的Applications（應用程式）資料夾中找到Claude Apps，也可透過Spotlight搜尋，若要常駐Dock，可在圖示上按右鍵，點選「選項」→「保留在Dock上」。
- **Windows：** 從開始功能表的Claude Apps資料夾或桌面捷徑開啟。
- **Claude桌面版內：** 在Artifact上選擇「Open installed app」，或從選單「File」→「Apps」選擇App後開啟（Windows的File位於☰選單內）。

![Step4：開啟App，測試功能與修改方式](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-c7363f195dcec0e6.png?w=2000&output=webp)

App以獨立視窗開啟，Dock會顯示圖示。

圖／ 數位時代實測

![Step4-2：在Claude桌面版內開啟App](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-e7049ec965b274c4.png?w=2000&output=webp)

如果日後想增加功能，例如新增每週任務完成率統計，只要回到Claude修改原本的Artifact，接著重新開啟桌面App後，就會同步更新，不需要重新安裝。

![Step4-3：回到Claude修改，App同步更新](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-3c4333b7ebaf4d99.png?w=2000&output=webp)

回到Claude輸入想新增的功能，Artifact更新後桌面App同步更新。

圖／ 數位時代實測

## Claude自製App可以做什麼？5個實用提示詞

除了待辦事項管理，也可以根據自己的工作與生活需求，製作不同的桌面工具。輸入時記得在提示詞中加上「 **以Artifact呈現** 」，較能確保Claude產出可安裝的App。

| 應用情境 | 提示詞範例 |
| --- | --- |
| 番茄鐘 | 以Artifact呈現，幫我製作一個番茄鐘App，工作25分鐘、休息5分鐘，時間到時發送桌面通知，並在選單列或系統匣顯示剩餘時間。 |
| 每日工作助理 | 以Artifact呈現，幫我製作一個每日工作儀表板，透過已連接的Gmail及Google日曆整理重要郵件、會議與待辦事項。 |
| 久坐提醒 | 以Artifact呈現，幫我製作一個久坐提醒App，每工作60分鐘發送桌面通知，提醒我起身伸展，並可自行調整提醒間隔或暫停提醒。 |
| 個人記帳 | 以Artifact呈現，幫我製作一個記帳App，可以記錄每日支出、依消費類別統計，並生成每月支出圖表。 |
| 英文學習 | 以Artifact呈現，幫我製作一個英文單字練習App，每天提供10個單字、例句與測驗，並記錄答錯的題目。 |

涉及電子郵件、行事曆或電腦檔案的功能，需要另外設定連接器或授予相關權限。生成App後，也應先測試各項功能及資料儲存是否正常。

若操作不順利，可先確認Claude產出的是Artifact而非程式檔，並在預覽視窗測試、直接在對話中描述問題請Claude修正；安裝後功能沒反應，則到App的「Permissions」確認權限是否已允許。

## Claude自製App安全嗎？哪些權限要特別注意？

Claude製作的App預設只能執行一般網頁工具的功能。若要進一步發送通知、設定快捷鍵，甚至操作電腦檔案，就必須取得使用者授權。

| 權限等級 | 可以做什麼 |
| --- | --- |
| 預設權限（Default） | 只能做瀏覽器裡做得到的事，例如計算、顯示圖表。 |
| App權限（App permissions） | 發送桌面通知、設定快捷鍵、將視窗置頂，以及在Mac選單列或Windows系統匣顯示圖示等。 |
| 完整電腦存取權限（Full computer access） | 執行電腦程式，讀取、修改或刪除本機檔案，不必逐次取得授權。 |

**請留意，Anthropic不會事先審核使用者製作的App，因此不要輕易授予完整電腦存取權限。** 如果只是使用計算機、記帳或學習工具，通常不需要開放這項權限。

此外，完整電腦存取權限只能授予自己製作的App；Team、Enterprise方案則可擴及同組織成員製作的App。

若想修改或撤銷權限，可在App開啟時，透過Mac上方選單或Windows視窗標題列的右鍵選單，進入「Permissions」設定。App更新後，Claude也會重新要求已允許的權限授權。

## Claude Install as app常見問題FAQ

### Q1：Claude製作的App可以分享給別人嗎？

可以。透過Artifact的分享功能將連結提供給其他人，對方取得存取權限後，即可使用Claude桌面版安裝。企業用戶可能受到組織分享政策限制。

不過，在個人方案中，對方無法替他人製作的App開啟完整電腦存取權限（Team、Enterprise方案則可開放給同組織成員製作的App）；若App來自組織外或無法確認製作者，App要求權限時也會顯示警告。

### Q2：使用自製App會消耗誰的Claude用量？

製作App及透過App呼叫Claude執行AI分析、生成文字等任務，都會計入使用者本身的Claude方案用量。

### Q3：為什麼我的Claude沒有Install as app選項？

目前功能仍在陸續開放。除了確認桌面版是否已更新，Team、Enterprise用戶還要確認組織已開啟此功能，也要注意部分Artifacts不支援安裝，例如Claude Docs、Slides、Sheets、舊版Artifacts及Cowork的Live Artifacts。

### Q4：Claude製作的App與一般桌面App有什麼差別？

Claude製作的App除了具備獨立視窗，也能在取得授權後與電腦系統互動，不只是瀏覽器捷徑。不過，它仍依賴Claude帳號及網路連線，現階段也不支援Linux、網頁版及手機版。

### Q5：Claude自製的App如何解除安裝？

在Claude桌面版選單點選「File」→「Apps」，選擇該App後點「Uninstall」即可。Mac版App會移至垃圾桶，Windows則會刪除捷徑；若曾固定在Dock、工作列或開始功能表，需另外移除。

解除安裝會一併撤銷已授予的權限，但不會刪除原本的Artifact，因此，若不小心誤刪App，使用者可回到該Claude對話中，重新安裝。

![Claude自製的App如何解除安裝？](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-391e8bca0cc3f1f6.png?w=2000&output=webp)

在Claude桌面版選單點選File→Apps，選擇App後點Uninstall。

圖／ 數位時代實測

### Q6：為什麼請Claude做App，卻變成Python程式檔？

實測發現，若提示詞沒有指定以Artifact呈現，Claude可能把「做一個App」理解為撰寫一般程式。尤其是需要搬動電腦檔案的工具，Claude可能判斷網頁無法安全存取本機檔案，改用Python等程式語言撰寫，產出需要在終端機執行的檔案，也就無法用Install as app安裝。

解決方式是在提示詞開頭註明「以Artifact呈現」，生成後再安裝成App；若功能涉及讀取或移動檔案，安裝後還需授予完整電腦存取權限。

> 延伸閱讀：  
> [用Claude一次整理出國行程！免費版製作旅遊網站，航班、地圖、記帳全都有](https://www.bnext.com.tw/article/93065/claude-travel-itinerary-website-tutorial)  
> [Claude推出Sheets試算表！3步驟教學：不用自己寫公式，一句提示就能比較報價](https://www.bnext.com.tw/article/93076/claude-sheets-tutorial-quote-comparison)

資料來源： [Anthropic官方公告](https://claude.com/resources/articles/install-as-app) 、 [Claude官方操作教學](https://support.claude.com/en/articles/18516354-install-an-artifact-as-an-app)