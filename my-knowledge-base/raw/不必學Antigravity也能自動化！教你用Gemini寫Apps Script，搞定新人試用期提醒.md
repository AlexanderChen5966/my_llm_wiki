---
title: "不必學Antigravity也能自動化！教你用Gemini寫Apps Script，搞定新人試用期提醒"
source: "https://www.bnext.com.tw/article/93231/apps-script-gemini-new-hire-reminder"
author:
  - "[[韋惟珊]]"
published: 2026-11-27
created: 2026-11-30
description: "「能不能用Antigravity做面試排程、新人前三個月的里程碑提醒？」其實用Apps Script裡的Gemini，就能做出到期自動寄信的提醒。"
tags:
  - "clippings"
status: "inbox"
---
[![](https://pk-img.learnin.tw/prod/photos/2026-11/img-1795680706-16434.gif)](https://bnext.surveycake.biz/s/we8VP?utm_source=web_bn&utm_medium=logo_banner&utm_campaign=2026_AI%20TAIWAN&utm_content=182246&utm_term=channel_all)

2026.11.27 | [職場/工作術](https://www.bnext.com.tw/categories/digitalskill)

「能不能用Antigravity做面試排程、新人前三個月的里程碑提醒？」其實用Apps Script裡的Gemini，就能做出到期自動寄信的提醒。

[＃人工智慧](https://www.bnext.com.tw/tags/%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7) [＃AI](https://www.bnext.com.tw/tags/AI) [＃ai人工智慧](https://www.bnext.com.tw/tags/ai%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7) [＃AI工具](https://www.bnext.com.tw/tags/AI%E5%B7%A5%E5%85%B7) [＃Gemini](https://www.bnext.com.tw/tags/Gemini) [＃一天一AI](https://www.bnext.com.tw/tags/%E4%B8%80%E5%A4%A9%E4%B8%80AI)

---

前幾天收到讀者Amy來信，問公司使用Gemini，想做一些流程自動化，是不是就得學Google Antigravity？她舉了兩個例子：面試排程提醒，以及新人到職後前三個月的里程碑追蹤。

Gemini最近不斷推出新模型，我原本也考慮分享Antigravity的用法。不過，定期檢查待辦、寄信提醒這類需求，也可以用Google Apps Script（簡稱GAS）處理。

Google已在Apps Script編輯器正式推出Gemini側邊欄。符合帳號資格、公司管理員也已啟用的使用者，可以在編輯器裡請Gemini生成、修改或除錯程式。即使不會寫程式，也能用中文說明需求，請它協助寫出每天檢查待辦、寄信提醒的程式碼。

掌握最新AI、半導體、數位趨勢！訂閱《數位時代》日報及社群活動訊息

這次我用「新人試用期里程碑追蹤」當範例，實測兩輪，把操作方式和踩過的坑整理給你。如果工作上也常遇到「到了某天要提醒誰」的任務，可以跟著試試。

PS：想學更多AI搭配使用技巧、看我實際操作？歡迎 [加入「一天一AI PRO」年度會員](https://1day1ai.bnextmedia.com.tw/membership?utm_source=1day1ai_daily&utm_medium=bnext&utm_campaign=20261126) ，可免費參加直播課、觀看過去的回放影片。也歡迎回信或 [點此連結](https://bnext.surveycake.biz/s/kyG4L) 跟我分享心得。

## Apps Script Gemini怎麼用？

Gemini側邊欄可以在Apps Script編輯器裡生成、修改和除錯程式，也能回答Apps Script相關問題。使用前要確認帳號符合資格：公司帳號須使用支援的Workspace方案或Gemini授權，並由管理員啟用；個人帳號則需要Google AI Pro或Ultra。

我用公司帳號測試時，將Google帳號語言切換成英文後，Apps Script編輯器右上角才出現Gemini星形圖示。Google說明指出，側邊欄僅支援英文或預設語言設定；部分非英文語言可以輸入提示詞，但不保證每種語言都能正常使用。因此，即使介面是英文，仍可以試著用中文描述需求。

[Google Apps Script Gemini側邊欄使用說明](https://developers.google.com/apps-script/guides/gemini)

## 新人試用期追蹤表要怎麼設計？

![把規則想清楚，整理出Google試算表](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-46093c142bba5e2d.jpg)

開始請Gemini寫程式前，先把試算表欄位和提醒規則整理好。

以新人試用期追蹤為例，每列放一位新人，欄位依序放姓名、部門、到職日、試用期結束日、新人信箱、主管信箱。後面五欄則填入各里程碑的「實際完成日」：完成後由HR填日期，空白代表尚未完成。

測試時，可以先新增一筆假資料，把新人和主管信箱都填成自己的Gmail地址，只要在帳號名稱後、`@`前加上不同的`+標記`，例如`yourname+newhire@gmail.com`和`yourname+manager@gmail.com`，信件仍會寄到同一個Gmail信箱，但可以從收件地址辨認對象。

## Gemini提示詞怎麼寫？

![我設計的提示詞（上）：先講清楚表格和里程碑](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-a5c83ff032132197.jpg)

先把試算表欄位和每個里程碑的期限、提醒對象說清楚：

> 這份試算表用來追蹤新人三個月試用期，每列是一位新人。A欄是姓名、B欄是部門、C欄是到職日、D欄是試用期結束日（由公式計算）、E欄是新人信箱、F欄是主管信箱。G到K欄是各里程碑的實際完成日，空白代表尚未完成。
> 
> 各里程碑期限與提醒對象如下：
> 
> - 第一週回饋（G欄）：到職日後7天，提醒新人和HR。
> - 30天面談（H欄）：到職日後30天，提醒主管。
> - 60天目標檢視（I欄）：到職日後60天，提醒主管和新人。
> - 考核表繳交（J欄）：試用期結束日前14天，提醒主管。
> - 結果通知（K欄）：試用期結束日前3天，提醒HR。
> 
> 請依照以上欄位和規則撰寫程式。

實際使用時，記得把範例欄位和期限改成符合自己公司的表格與規定。

## 怎麼請Gemini寫自動寄信程式？

![我設計的提示詞（下）：指定台北時間、最小權限、先測再排程](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-840030530fa0a32c.jpg)

接著，把下面這段接在前一段提示詞後面。這裡特別指定用MailApp寄信，以免程式要求存取整個Gmail信箱：

> 請撰寫一個程式，檢查期限在今天起3天內，或已經逾期，但完成日仍空白的項目，並寄出提醒信。
> 
> 日期一律以台北時間計算，並提醒我檢查Google試算表和Apps Script專案的時區設定。
> 
> 請使用MailApp寄送郵件，不要使用GmailApp。程式只需要讀取這份試算表和寄送郵件，不要讀取、修改或刪除其他資料。
> 
> 新人和主管各自只收到與自己相關的項目。同一個人有多件待辦時，請合併成一封信。HR（也就是我）收一封當天全部待辦的總表，總表新增「要提醒誰」欄，填寫新人、主管或HR，不要放信箱。
> 
> 信件以表格呈現，已逾期項目放在最上方並標紅色。沒有待辦時不要寄信。
> 
> 寫好後先不要設定排程。請告訴我，要在編輯器上方選哪個函式按「執行」，才能立刻寄出一次測試信。確認測試無誤後，再告訴我要選哪個函式設定每天早上8點時段自動執行。

## Apps Script寄信要開哪些權限？

![按下允許之前，先看它要了哪些權限](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-6e83fd47ca5418ce.jpg)

Gemini寫好程式後，先預覽修改內容，確認無誤再按Accept，接著儲存。執行前也要確認程式中的HR收件信箱是自己的。

第一次執行時，Apps Script會顯示授權畫面。我第一輪測試沒有在提示詞中限制權限，Google要求我授予讀取、撰寫、寄送及永久刪除所有Gmail郵件的權限，超出這個提醒工具需要的範圍。

後來我請Gemini改用MailApp寄信，授權畫面顯示的範圍縮小為寄送郵件，以及讀取目前試算表所需的權限。看到超出需求的授權，就先不要按允許，回頭檢查程式用到的服務，再請Gemini調整。

[Google Apps Script授權說明](https://developers.google.com/apps-script/guides/services/authorization)  
[MailApp寄信與授權範圍說明](https://developers.google.com/apps-script/reference/mail/mail-app)

## Apps Script怎麼設定每天自動寄信？

![信寄出來很正常，名單還是要自己對一次](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-98029f9cfaeb1603.jpg)

即使在提示詞裡指定台北時間，Gemini寫出的程式也不一定真的照著設定。第一輪測試時，我發現信件中的日期因為時區設定而算錯。

按下「執行」前，先自己列出今天應該提醒誰、哪些項目已逾期、哪些項目不該出現，再把收到的測試信逐筆核對。若日期有誤，請Gemini檢查程式的時區處理，也要確認Google試算表和Apps Script專案的時區。

測試信確認無誤後，再設定時間觸發條件。Apps Script的時間觸發條件可能在指定時間後的一小時內執行，因此「每天早上8點」不保證整點寄出；觸發條件也會依Apps Script專案設定的時區運作。要用台北時間排程，先將專案時區設為台北，再到左側鬧鐘圖示的「觸發條件」設定每天執行。日後不再需要時，也可以到同一頁刪除觸發條件。

如果之後想把提醒延伸到合約到期、客戶追蹤等其他工作，或需要串接更多工具，可以參考 [Google Antigravity自動化教學](https://www.bnext.com.tw/article/93215/google-antigravity-workflow-automation-tutorial) ，文中提供可直接替換需求的通用提示詞。

[訂閱《一天一AI》日報](https://account.bnextmedia.com.tw/guest/subscribe?new_ids=44&utm_source=web_bn&utm_medium=post&tr_medium=website&tr_site_name=1day1ai&tr_space=post) ，每天跟你分享超實用的AI小技巧！

> 延伸閱讀：
> 
> [Claude分析完，還能交給Gemini挑毛病！官方MCP設定教學，免費方案也能用](https://www.bnext.com.tw/article/93195/gemini-notebook-mcp-claude-setup)
> 
> [請AI讀網頁、PDF，小心它被「惡意下指令」！6個防護重點一次看](https://www.bnext.com.tw/article/93186/ai-prompt-injection-security-tips)

[![](https://cdn.bnextmedia.com.tw/img/16x9.png "12/15 顛覆職場新模式｜ 2026 AI實戰工作術（年末最終場）")](https://edm.managertoday.com.tw/AI_smartwork/?utm_source=web_bn&utm_medium=aa_event_er&utm_campaign=stage_1&utm_term=model_5 "12/15 顛覆職場新模式｜ 2026 AI實戰工作術（年末最終場）")

[12/15 顛覆職場新模式｜ 2026 AI實戰工作術（年末最終場）](https://edm.managertoday.com.tw/AI_smartwork/?utm_source=web_bn&utm_medium=aa_event_er&utm_campaign=stage_1&utm_term=model_5 "12/15 顛覆職場新模式｜ 2026 AI實戰工作術（年末最終場）")

[

活動詳情

](https://edm.managertoday.com.tw/AI_smartwork/?utm_source=web_bn&utm_medium=aa_event_er&utm_campaign=stage_1&utm_term=model_5 "12/15 顛覆職場新模式｜ 2026 AI實戰工作術（年末最終場）")

關鍵字： [＃人工智慧](https://www.bnext.com.tw/tags/%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7) [＃AI](https://www.bnext.com.tw/tags/AI) [＃ai人工智慧](https://www.bnext.com.tw/tags/ai%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7) [＃AI工具](https://www.bnext.com.tw/tags/AI%E5%B7%A5%E5%85%B7) [＃Gemini](https://www.bnext.com.tw/tags/Gemini) [＃一天一AI](https://www.bnext.com.tw/tags/%E4%B8%80%E5%A4%A9%E4%B8%80AI)

[![](https://edm.bnext.com.tw/epaper/banner/bn_add_line.png)](https://lin.ee/ptiP6Md)

<iframe allow="autoplay *; encrypted-media *; fullscreen *; clipboard-write" frameborder="0" height="175" sandbox="allow-forms allow-popups allow-same-origin allow-scripts allow-storage-access-by-user-activation allow-top-navigation-by-user-activation" src="https://embed.podcasts.apple.com/tw/podcast/%E6%95%B8%E4%BD%8D%E6%99%82%E4%BB%A3-business-next/id1555393924"></iframe>

往下滑看下一篇文章

tw\_bnext \[Dynamic Article\]-20261127-08:03

arrow\_forward\_ios

閱讀文章

<video title="Advertisement" src="https://rr1---sn-ipoxu-un5e7.googlevideo.com/videoplayback?expire=1796031086&#38;ei=7tEMa6O1BsGx2roPu_Lv8Ac&#38;ip=60.250.84.232&#38;id=0e120759ae9468ea&#38;itag=22&#38;source=youtube&#38;requiressl=yes&#38;xpc=Eghovf3BOnoBAQ==&#38;cps=233&#38;met=1796002286,&#38;mh=j9&#38;mm=18&#38;mn=sn-ipoxu-un5e7&#38;ms=aub&#38;mv=m&#38;mvi=1&#38;pcm2cms=yes&#38;pl=21&#38;rms=aub,aub&#38;susc=gvp&#38;acao=yes&#38;ctier=L&#38;mime=video/mp4&#38;vprv=1&#38;rqh=1&#38;dur=15.371&#38;lmt=1790115834971703&#38;mt=1796001955&#38;cpn=1E5E77TSyGh5aqPq&#38;txp=5432534&#38;sparams=expire,ei,ip,id,itag,source,requiressl,xpc,susc,acao,ctier,mime,vprv,rqh,dur,lmt&#38;sig=AE0s2JYwRQIgdlVsBwNo_525ZTllN9EDL0Ir2dD0f_Aor9DhsosJTfICIQDkRAdHNpxNv2-K77F_VdGdnwa5yyoXtMYMnZTa5T63CQ==&#38;lsparams=cps,met,mh,mm,mn,ms,mv,mvi,pcm2cms,pl,rms&#38;lsig=APaTxxMwRQIgDXkpjtYXLbl60Jy9tHOYWsu2lYGmFdb_SahVlSSD53cCIQCukZHuCmg9_yMlSh-OW2mOqTPrSBBLg2xOdIQsWYTWdw==" controls=""></video><iframe src="https://imasdk.googleapis.com/js/core/bridge3.800.0_zh_tw.html#compression_dictionary_version=%22m202611100101%22&#38;deid=%22%22&#38;eventfe_experiment_ids=%5B%5D&#38;fid=%22goog_620077623%22&#38;genotype_experiment_data=%7B%22experimentStateProto%22%3A%22%5B%5B%5B45713128%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45848619%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45869267%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B957164676%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45816264%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45761044%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45803173%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45722344%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45879521%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45801847%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45784857%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45668885%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45843251%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45685340%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45663239%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45676441%2Cnull%2Cnull%2C%5B%5D%5D%2C%5Bnull%2C45645574%2Cnull%2C%5B%5D%5D%2C%5B45688859%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45870731%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45870732%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45685601%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5Bnull%2C45685602%2Cnull%2C%5Bnull%2C100%5D%5D%2C%5B45830425%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45820997%2Cnull%2Cnull%2C%5B%5D%5D%2C%5Bnull%2C45812678%2Cnull%2C%5B%5D%5D%2C%5B1009155880%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45756824%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45794243%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45747172%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B775241416%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B781107959%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B781107958%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B792614055%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B781107957%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45729602%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45753603%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45753604%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45877073%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45868504%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45867420%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45851551%2Cnull%2Cnull%2C%5B%5D%5D%2C%5Bnull%2Cnull%2C45886931%2C%5Bnull%2Cnull%2C%5C%22EgkIn8fuFRICCAA%3D%5C%22%5D%5D%2C%5Bnull%2Cnull%2Cnull%2C%5B%5D%2Cnull%2Cnull%2Cnull%2C45823412%5D%5D%2C%5B%5B16%2C%5B%5B100%2C%5B%5B83323870%5D%2C%5B83323871%2C%5B%5B45830425%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B83324496%5D%2C%5B83324497%2C%5B%5B1009155880%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B1000%2C%5B%5B95332046%5D%5D%5D%2C%5Bnull%2C%5B%5B95332047%5D%5D%5D%2C%5B10%2C%5B%5B95338769%2C%5B%5Bnull%2C45645574%2Cnull%2C%5Bnull%2C1%5D%5D%5D%5D%2C%5B95338770%2C%5B%5Bnull%2C45645574%2Cnull%2C%5Bnull%2C2%5D%5D%5D%5D%5D%5D%2C%5B50%2C%5B%5B95351425%5D%2C%5B95351426%2C%5B%5B45676441%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B1%2C%5B%5B95373378%2C%5B%5B792614055%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%2C%5B95373379%2C%5B%5B45747172%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B781107959%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B792614055%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B781107957%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B95378629%5D%2C%5B95378630%2C%5B%5B45729602%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%2C%5B95404887%2C%5B%5B45729602%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%2C%5B95411620%2C%5B%5B45729602%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45877073%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B95389581%5D%2C%5B95389582%2C%5B%5B635466687%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B50%2C%5B%5B95394237%5D%2C%5B95394238%2C%5B%5B45801847%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B100%2C%5B%5B95394594%5D%2C%5B95394595%2C%5B%5B45803173%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B95398837%5D%2C%5B95398838%2C%5B%5Bnull%2C960449109%2Cnull%2C%5Bnull%2C1%5D%5D%5D%5D%5D%5D%2C%5B500%2C%5B%5B95401453%5D%2C%5B95403043%2C%5B%5B45668885%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45843251%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B50%2C%5B%5B95405338%5D%2C%5B95405339%2C%5B%5B45816264%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B95407374%5D%2C%5B95407375%2C%5B%5B45867420%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B100%2C%5B%5B95407513%5D%2C%5B95407514%2C%5B%5B45868504%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B95407589%5D%2C%5B95407590%2C%5B%5B45869267%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B500%2C%5B%5B95408328%5D%2C%5B95408330%2C%5B%5B45870731%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45870732%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%5D%5D%2C%5B34%2C%5B%5B10%2C%5B%5B95404718%2C%5B%5Bnull%2Cnull%2Cnull%2C%5Bnull%2Cnull%2Cnull%2C%5B%5C%22CgUIsIW%2FLQ%3D%3D%5C%22%5D%5D%2Cnull%2Cnull%2Cnull%2C45823412%5D%5D%5D%2C%5B95404719%2C%5B%5Bnull%2Cnull%2Cnull%2C%5Bnull%2Cnull%2Cnull%2C%5B%5C%22CgUIsYW%2FLRIJCJ%2FH7hUSAggB%5C%22%5D%5D%2Cnull%2Cnull%2Cnull%2C45823412%5D%5D%5D%5D%2C%5B4%2Cnull%2C114%2Cnull%2Cnull%2Cnull%2Cnull%2C%5B%5C%2245851551%5C%22%5D%5D%5D%5D%5D%2C%5B35%2C%5B%5Bnull%2C%5B%5B95404720%5D%2C%5B95404721%2C%5B%5B45851551%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%2C%5B4%2Cnull%2C114%2Cnull%2Cnull%2Cnull%2Cnull%2C%5B%5C%2245851551%5C%22%5D%5D%5D%5D%5D%5D%2Cnull%2Cnull%2C%5Bnull%2C1000%2C1%2C1000%5D%5D%22%7D&#38;imalib_experiments=%5B95331589%2C95332046%2C95401453%2C95408330%5D&#38;is_eap_loader=false&#38;managed_js_experiment_id=0&#38;page_correlator=816970548406092&#38;pvsid=782689294368304&#38;top_accessible_page_url=%22https%3A%2F%2Fwww.bnext.com.tw%2Farticle%2F93231%2Fapps-script-gemini-new-hire-reminder%22" allowfullscreen="" allow="autoplay" title="Advertisement" width="300" height="168.75"></iframe>

pause

volume\_mute

AD

00:00

00:19

00:44

 <video controls=""><source src="https://gnetwork.gliastudios.com/gnetwork/bnext.com.tw/bnext.com.tw-1795766755.943315.mp4?verify=1795999975-GfUbrOLZcXjN0FynWd8JIvFm1%2FbW2Rncp8LeuJHlDU4%3D"> <source src="https://gnetwork.b-cdn.net/studio_backend/bnext.com.tw/bnext.com.tw-1795766755.943315.mp4?token=lbVvPD6_NACU4RXfwfpUtGc5yC4lNlnGX9eVFndQl_c&#38;expires=1796007175"></video>

即時熱門文章

[1 2026議員選舉結果｜台北市、新北市議員誰當選？各選區當選名單、得票數一次看](https://www.bnext.com.tw/article/93255/2026-taipei-new-taipei-city-councilor-election-results) [2 2026九合一選舉｜全台22縣市長當選名單、候選人得票數、得票率及投票率一次看](https://www.bnext.com.tw/article/93254/2026-taiwan-local-election-results) [3 2026桃園、台中市議員當選名單｜31個選區開票結果、政黨席次全整理](https://www.bnext.com.tw/article/93256/2026-taoyuan-taichung-city-councilor-election-results) [4 SpaceX獲准部署百萬顆衛星！低軌衛星概念股有哪些？一張表拆解4層台股供應鏈](https://www.bnext.com.tw/article/93249/leo-satellite-concept-stocks-spacex-starmind-taiwan) [5 買了Google AI Pro只會用Gemini聊天？這8種隱藏AI工具，幫你把訂閱費用好用滿](https://www.bnext.com.tw/article/93098/google-ai-pro-8-tools-features-tutorial) [6 2026台南、高雄市議員當選名單｜各選區開票結果、得票數、政黨席次完整整理](https://www.bnext.com.tw/article/93257/2026-tainan-kaohsiung-city-councilor-election-results)

![和泰集團六大品牌首度聯手出題！2026 AI黑客松集結好手、提案創新高](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/bqpb-1795742826.jpg?w=1200&output=webp)

2026.11.27 |

和泰集團六大品牌首度聯手出題！2026 AI黑客松集結好手、提案創新高

---

分享

和泰集團今年將AI列為最重要的轉型主軸，並把旗下品牌的營運課題搬上黑客松賽場。「2026和泰AI黑客松」於11月21日在捷運展演廳舉行決賽暨頒獎典禮，本屆首度由集團旗下TOYOTA、LEXUS、HINO、iRent、yoxi、去趣六大品牌共同出題，吸引逾1,300人參與、收到554件提案，創下歷屆新高。

經過近半年賽程，15組團隊晉級決賽，角逐總額逾新台幣百萬元獎金，最終由「沒班可上比賽矇上」隊伍奪冠，抱回冠軍獎盃及獎金30萬元。

和泰汽車本部長韓志剛表示：「和泰希望透過創新讓移動更加美好，而創新不只來自企業內部，更需要年輕世代的觀點。」和泰自2022年起舉辦黑客松，今年更呼應集團「AI First 全域布局」，由六大品牌聯手以真實業務痛點出題，引導參賽者運用AI提出解方；合作夥伴Google Cloud亦提供雲端資源，協助將創意落地為實際作品。透過黑客松，和泰期盼持續與年輕世代共創，為智慧移動生態系注入更多創新動能。

## AI First全域布局，接軌MaaS移動生態圈

和泰集團今年將AI列為年度轉型主軸，希望讓服務從「被動回應」進化為「主動預測」，串聯起智慧移動生態圈，為消費者創造超越期待的使用體驗。

這項布局奠基於和泰長年推動的MaaS移動服務。如集團近年陸續推出旅遊規劃App「去趣」與「OpenHub」充電漫遊服務，讓消費者不僅能以單一會員帳號登入旗下各項移動服務，還能透過和泰Pay數位支付累積和泰Points點數回饋，從查詢旅遊資訊、安排行程到租車，所有需求皆能一次滿足，更讓一次次的出行串連出持續的服務關係，和泰也在移動之中不斷創造價值。

因此，黑客松同樣從MaaS起步。和泰自2022年起舉辦「和泰MaaS黑客松」，前兩屆累計吸引超過400組隊伍、近1,400位參賽者投入，已成為國內結合移動服務與數據應用的創新搖籃。

今年賽事更進一步呼應AI轉型策略，出題範圍從iRent、yoxi、去趣等MaaS服務，擴大納入TOYOTA、LEXUS、HINO三大車輛品牌，七道命題皆來自各品牌的實際營運場景，包括：TOYOTA提出運用AI協助車主由油車轉向電動車，以及再造下一代售後服務體驗兩道題目；LEXUS聚焦AI流失風險洞察與智慧溝通；HINO開放商用車聯網大數據，盼發展出商用車頭家的智慧夥伴；iRent、yoxi與去趣則分別以智能車況管家、高頻互動的AI出行夥伴，以及eSIM全旅程智能銷售與服務為題。

## Google Cloud資源加持，算力與業師雙軌培力

要讓創意走到可執行的方案，和泰本屆特別攜手Google Cloud作為合作夥伴，由Google Cloud提供AI專業學習資源，搭配業師依賽程階段給予輔導；晉級決賽的團隊另獲配雲端運算資源，得以深化技術應用、推進原型開發。

Google Cloud 台灣總經理陳志惟表示，看見本屆 15 強團隊的原型作品（Prototype）後深受感動。他強調，這不只是一場比賽，更是台灣邁向智慧移動（Smart Mobility）的重要實戰。「未來的移動生活不再局限於車輛本身，而是由數據、AI 與場景緊密串聯的生態系。和泰領先業界推動 AI First 轉型，與 Google Cloud 致力於透過 AI 解決現實問題的願景不謀而合。我們希望透過提供世界級的 AI 開發資源與雲端平台，成為台灣企業與新創人才最強大的推進器，攜手在智慧移動服務上共同開創下一個黃金十年。」

除了資源挹注，和泰也在賽程中安排AI實務應用分享會與AI創新體驗日，讓不同專業背景的參賽者彼此切磋，練習以AI拆解需求、構思解方。決賽階段再加開培力工作坊，邀集品牌端、AI技術與商業領域業師一對一面談，就實際營運情境、技術可行性與商業價值提供建議，協助各隊把提案與實作成果再往前推進。

![和泰集團](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/kqrb-1795742826.jpg?w=2000&output=webp)

培力工作坊邀集跨域業師一對一輔導，協助團隊優化提案與原型

圖／ 和泰集團

## 跨域評審選出冠軍，AI提案回應企業真實需求

不僅命題多元，決賽評審陣容也橫跨學術、科技產業與企業實務，由台灣大哥大資訊長蔡祈岩、人工智能科學家暨台灣師範大學尹相志老師、Google Cloud AI解決方案資深業務協理李浩賓，以及和泰汽車本部長韓志剛、部長孫建崴組成，分別就創新構想、技術應用與商業價值，評估各隊作品的完整度。

![和泰集團](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/yxz2-1795742827.jpg?w=2000&output=webp)

跨域評審團綜合評估提案可行性、AI應用與商業價值，選出本屆得獎團隊

圖／ 和泰集團

獲得本屆冠軍的「沒班可上比賽矇上」，針對 iRent 租還車照片品質與車況管理問題，運用 AI 影像辨識打造「Neurent Network 神租網路」，即時判讀照片品質與車況，並建立可追溯的「車輛存摺」；團隊更以 Prototype 實際驗證影像判讀能力，展現 AI 導入租車服務與營運管理的應用價值。

亞軍「三號車庫」則針對商用車隊油耗管理與駕駛節油誘因問題，結合 iTRAQ 車聯網數據與 AI 打造「HINO 阿伴」，透過油耗評分與節油分潤機制，搭配智慧儀表板及語音省油副駕，讓車隊與駕駛共享節油成果。

季軍「Jalan Bareng」則從外籍看護陪同長輩就醫的交通需求出發，打造「yoxi 陪出門」，結合 AI 跨語言行程理解、家庭授權代付與智慧接送管理，讓看護能自主安排交通，也讓家屬安心掌握必要的行程資訊。

![和泰集團](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/mcy4-1795742827.jpg?w=2000&output=webp)

活動圓滿落幕，與會貴賓與參賽者合影留念

圖／ 和泰集團

AI要走進企業，最難是找到值得解的問題。對此，和泰透過黑客松攤開營運現場的真實課題，讓外部團隊帶著新工具與新視角進場，促成第一線實務與創新思維相互激盪，也為產學雙方提供難得的實戰練兵場。透過創新，更預見和泰持續推動顧客服務與營運模式的革新，穩步邁向更智慧、更貼近人心的移動未來。

即時熱門文章

[1 2026議員選舉結果｜台北市、新北市議員誰當選？各選區當選名單、得票數一次看](https://www.bnext.com.tw/article/93255/2026-taipei-new-taipei-city-councilor-election-results) [2 2026九合一選舉｜全台22縣市長當選名單、候選人得票數、得票率及投票率一次看](https://www.bnext.com.tw/article/93254/2026-taiwan-local-election-results) [3 2026桃園、台中市議員當選名單｜31個選區開票結果、政黨席次全整理](https://www.bnext.com.tw/article/93256/2026-taoyuan-taichung-city-councilor-election-results) [4 SpaceX獲准部署百萬顆衛星！低軌衛星概念股有哪些？一張表拆解4層台股供應鏈](https://www.bnext.com.tw/article/93249/leo-satellite-concept-stocks-spacex-starmind-taiwan) [5 買了Google AI Pro只會用Gemini聊天？這8種隱藏AI工具，幫你把訂閱費用好用滿](https://www.bnext.com.tw/article/93098/google-ai-pro-8-tools-features-tutorial) [6 2026台南、高雄市議員當選名單｜各選區開票結果、得票數、政黨席次完整整理](https://www.bnext.com.tw/article/93257/2026-tainan-kaohsiung-city-councilor-election-results)

[![造王者](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/djap-1795674149.jpg?w=600&output=webp)](https://www.bnext.com.tw/magazine/view/130321)