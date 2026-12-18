---
title: "Claude分析完，還能交給Gemini挑毛病！官方MCP設定教學，免費方案也能用"
source: "https://www.bnext.com.tw/article/93195/gemini-notebook-mcp-claude-setup"
author:
  - "[[韋惟珊]]"
published: 2026-11-25
created: 2026-11-25
description: "在Claude討論好的評估，送進Gemini Notebook，變成主管能自己點的網站、你通勤能聽的語音，也能請Gemini挑毛病，兩邊都是免費。"
tags:
  - "clippings"
status: processed
---
[![](https://pk-img.learnin.tw/prod/photos/2026-09/img-1790646651-30210.gif)](https://edm.bnext.com.tw/martech-trends/?utm_source=web_bn&utm_medium=logo_banner&utm_campaign=2026_martech&utm_content=175755&utm_term=channel_all)

2026.11.25 | [職場/工作術](https://www.bnext.com.tw/categories/digitalskill)

在Claude討論好的評估，送進Gemini Notebook，變成主管能自己點的網站、你通勤能聽的語音，也能請Gemini挑毛病，兩邊都是免費。

[＃人工智慧](https://www.bnext.com.tw/tags/%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7) [＃AI](https://www.bnext.com.tw/tags/AI) [＃ai人工智慧](https://www.bnext.com.tw/tags/ai%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7) [＃工作工具](https://www.bnext.com.tw/tags/%E5%B7%A5%E4%BD%9C%E5%B7%A5%E5%85%B7) [＃Claude](https://www.bnext.com.tw/tags/Claude) [＃一天一AI](https://www.bnext.com.tw/tags/%E4%B8%80%E5%A4%A9%E4%B8%80AI) [＃Gemini Notebook](https://www.bnext.com.tw/tags/Gemini%20Notebook)

---

早安呀！

有不少人問我，能不能讓兩個AI交替檢查答案？例如，先在Claude裡討論一份分析，再交給Gemini讀過，請它提出不同看法。

Google最近推出Gemini Notebook（原NotebookLM）官方MCP，讓這套工作流程成為可能。

掌握最新AI、半導體、數位趨勢！訂閱《數位時代》日報及社群活動訊息

我實測過，Claude和Gemini使用免費方案也能操作。Claude電腦版接上MCP後，可以直接建立Gemini Notebook筆記本，把確認過的內容和參考來源加進去；也能找到先前建立的筆記本，繼續補資料。

這個MCP目前主要負責管理筆記本和來源資料。資料加進去後，你可以到Gemini Notebook把它做成互動式網站、語音摘要或簡報，也能在Gemini裡選取這本筆記本，換個角度檢查內容。

這次我以「評估該選哪個雲端服務」為例，把設定步驟和實際用法整理成圖卡。

開始設定前，先確認三件事：

- 使用最新版Claude電腦版。
- 使用個人Google帳號，並至少登入過一次Gemini Notebook。
- Claude免費方案只能新增一個自訂連接器。如果已經接上其他自訂MCP，可能需要先移除其中一個。

試試看吧！

PS：想學更多AI搭配使用的技巧、看我實際操作？歡迎 [點此加入「一天一AI PRO」年度會員](https://1day1ai.bnextmedia.com.tw/membership?utm_source=1day1ai_daily&utm_medium=bnext&utm_campaign=20261125) ，可以免費參加直播課、觀看過去的回放影片。

## Gemini Notebook官方MCP能做什麼？

![這個官方MCP，負責把資料「搬過去」](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-e218c079cf6acc2b.jpg)

Claude可以透過MCP建立、查看和管理Gemini Notebook筆記本，也能新增、查看來源資料。來源可以是文字、網址或YouTube影片；目前不能透過MCP直接上傳PDF。若要加入PDF，可以請Claude先整理成文字再新增，或到Gemini Notebook手動上傳原始檔。

Gemini Notebook API與MCP目前仍在公開預覽期間，API暫時免費；Claude免費方案也能使用自訂MCP連接器，不必先訂閱Claude Pro或Google AI Pro。 [6](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

## 第一步：到Google Cloud建立專案和OAuth憑證

![設定第一段：到Google Cloud拿兩個連線憑證](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-df7d998517e893d9.jpg)

1. 前往 [Google Cloud Console](https://console.cloud.google.com/) ，用個人帳號登入並建立新專案，名稱可以自行設定。
2. 在上方搜尋「Gemini Notebook API」，進入後按「啟用」。
3. 到「OAuth同意畫面」選擇「外部」，填寫應用程式名稱、支援電子郵件和聯絡電子郵件，再把自己的Google帳號加入「測試使用者」。接著到「資料存取」，加入Notebook API所需的`https://www.googleapis.com/auth/notebook`權限。
4. 到「憑證」建立「OAuth用戶端ID」，應用程式類型選「網頁應用程式」，填入以下網址：
	- 「已授權的JavaScript來源」：`https://claude.ai`
	- 「已授權的重新導向URI」：`https://claude.ai/api/mcp/auth_callback`
5. 建立後複製用戶端ID（Client ID）和密鑰（Client Secret）。密鑰只會顯示一次，請當下複製保存，也不要貼進AI對話。

## 第二步：在Claude新增連接器並完成Google授權

![設定第二段：在Claude接上，完成Google授權](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-351cf734b949fed0.jpg)

6. 打開Claude電腦版，在設定中找到外掛程式，選擇「瀏覽外掛程式」，再從右上方選「新增自訂連接器」。名稱可自行設定，連接器網址填入`https://notebook.googleapis.com/mcp`，再輸入剛剛複製的用戶端ID和密鑰，按下儲存。
7. 跳出Google登入畫面後，選擇個人Google帳號。
8. 如果看到「這個應用程式未經Google驗證」警告，先確認這是自己建立的應用程式、登入帳號正確，且授權內容符合預期，再按「繼續」和「允許」。
9. 回到Claude對話，輸入：「請使用Gemini Notebook連接器，列出我所有的筆記本。」確認連接器有成功執行，並回傳筆記本清單。

如果Google OAuth應用程式仍在測試模式，授權可能在7天後到期；之後若突然無法連線，可以重新授權。 [8](https://developers.google.com/notebook/docs/authentication)

## 範例：把Claude確認過的分析加入Gemini Notebook

![範例情境：在Claude討論完的文件，請它把資料送進筆記本](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-09e2255115f15df9.jpg)

我先和Claude討論該選哪個雲端服務，請它蒐集資料並完成分析。確認內容後，再請它整理成筆記本來源：

> 整理剛剛的分析評估，以最後確認的版本為準。請用Gemini Notebook建立一個新筆記本，名稱叫「＿＿」。把結論、比較表和還沒確定的地方整理成一份來源加進去。評估時參考的網址，也請各自加成來源。完成後，列出筆記本裡的來源清單給我核對。

新增的資料會存進你的個人Google帳號。

## 用同一份資料製作互動式網站、語音摘要和簡報

![同一份資料，做成能點的網站、通勤能聽的語音](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-2ea4411a632a1cf1.jpg)

進入Gemini Notebook並打開這本筆記本，可以試試互動式網站功能。在對話框輸入：

> 把這份評估做成互動式網站，可以切換比較三個平台的特色、適用情境和價格。沒有資料的地方標示待確認，不要自行補數字。

右側「工作室」還能製作語音摘要、影片摘要和簡報，方便通勤時收聽，或在開會時使用。實際可用的功能會依帳號開放情況而異。 [9](https://support.google.com/gemininotebook/answer/18945748?hl=en)

## 讓Gemini換個角度檢查提案

![派出Gemini，換個角度挑毛病](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-19fcfcd9944a1f0c.jpg)

打開Gemini，從選單中的筆記本選取Claude剛建立的筆記本，就能接著討論。可以這樣問：

> 請根據這本筆記本，扮演會否決這份提案的財務主管：
> 
> 1. 找出3個最可能被質疑的地方。
> 2. 舉出一個可能讓方案失敗的反例。
> 3. 列出哪些結論還缺乏證據，以及可以去哪裡補資料。
> 
> 回答時，請標明哪些資訊來自筆記本，哪些來自網路搜尋。

Gemini提出的意見可以作為另一種檢查角度，採不採納仍由你判斷。

[訂閱《一天一AI》日報](https://account.bnextmedia.com.tw/guest/subscribe?new_ids=44&utm_source=web_bn&utm_medium=post&tr_medium=website&tr_site_name=1day1ai&tr_space=post) ，每天跟你分享超實用的AI小技巧！

> 延伸閱讀：
> 
> [請AI讀網頁、PDF，小心它被「惡意下指令」！6個防護重點一次看](https://www.bnext.com.tw/article/93186/ai-prompt-injection-security-tips)
> 
> [怎麼利用Gemini準備考試？6步驟打造AI學習教練，從考照到孩子期中考都適用](https://www.bnext.com.tw/article/93163/gemini-ai-study-coach-tutorial)

[![](https://cdn.bnextmedia.com.tw/img/16x9.png "12/15 顛覆職場新模式｜ 2026 AI實戰工作術（年末最終場）")](https://edm.managertoday.com.tw/AI_smartwork/?utm_source=web_bn&utm_medium=aa_event_er&utm_campaign=stage_1&utm_term=model_5 "12/15 顛覆職場新模式｜ 2026 AI實戰工作術（年末最終場）")

[12/15 顛覆職場新模式｜ 2026 AI實戰工作術（年末最終場）](https://edm.managertoday.com.tw/AI_smartwork/?utm_source=web_bn&utm_medium=aa_event_er&utm_campaign=stage_1&utm_term=model_5 "12/15 顛覆職場新模式｜ 2026 AI實戰工作術（年末最終場）")

[

活動詳情

](https://edm.managertoday.com.tw/AI_smartwork/?utm_source=web_bn&utm_medium=aa_event_er&utm_campaign=stage_1&utm_term=model_5 "12/15 顛覆職場新模式｜ 2026 AI實戰工作術（年末最終場）")

關鍵字： [＃人工智慧](https://www.bnext.com.tw/tags/%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7) [＃AI](https://www.bnext.com.tw/tags/AI) [＃ai人工智慧](https://www.bnext.com.tw/tags/ai%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7) [＃工作工具](https://www.bnext.com.tw/tags/%E5%B7%A5%E4%BD%9C%E5%B7%A5%E5%85%B7) [＃Claude](https://www.bnext.com.tw/tags/Claude) [＃一天一AI](https://www.bnext.com.tw/tags/%E4%B8%80%E5%A4%A9%E4%B8%80AI) [＃Gemini Notebook](https://www.bnext.com.tw/tags/Gemini%20Notebook)

往下滑看下一篇文章

tw\_bnext \[Dynamic Article\]-20261120-08:03

arrow\_forward\_ios

閱讀文章

00:00

00:09

00:44

 <video controls=""><source src="https://gnetwork.gliastudios.com/gnetwork/bnext.com.tw/bnext.com.tw-1795140021.439177.mp4?verify=1795575408-aXbwYi%2F3r2hU2ZyLqnWfRaaGQjhpzkqTveZWANLHFi4%3D"> <source src="https://gnetwork.b-cdn.net/studio_backend/bnext.com.tw/bnext.com.tw-1795140021.439177.mp4?token=7npCYPv7nQ78k1lco_38o7iNKoItWO4Gez5W5sBLOek&#38;expires=1795582608"></video><video title="Advertisement" src="https://rr4---sn-ipoxu-un5ez.googlevideo.com/videoplayback?expire=1795626427&#38;ei=O6UGa9v9HPqu2roPxbaEwQk&#38;ip=60.250.84.232&#38;id=9f77d4f4cfb76705&#38;itag=22&#38;source=youtube&#38;requiressl=yes&#38;xpc=Eghovf3BOnoBAQ==&#38;cps=583&#38;met=1795597627,&#38;mh=a5&#38;mm=18&#38;mn=sn-ipoxu-un5ez&#38;ms=aub&#38;mv=m&#38;mvi=4&#38;pl=21&#38;rms=aub,aub&#38;susc=gvp&#38;acao=yes&#38;ctier=L&#38;mime=video/mp4&#38;vprv=1&#38;rqh=1&#38;dur=20.131&#38;lmt=1794995835466730&#38;mt=1795597266&#38;cpn=9xQ01e0WzrMpxyca&#38;txp=5432534&#38;sparams=expire,ei,ip,id,itag,source,requiressl,xpc,susc,acao,ctier,mime,vprv,rqh,dur,lmt&#38;sig=AE0s2JYwRQIgezFU6goKtMeWko3VOVuVH0huoYOm0l0-sReMKVxfiV4CIQDHcmQWVmgXHbiOpGIF-QHOHLuyC2GMgYPHUnpMvU6Htg==&#38;lsparams=cps,met,mh,mm,mn,ms,mv,mvi,pl,rms&#38;lsig=APaTxxMwRQIgPYAJx08E2OY0RMJOkEe42qKOX3A5OTLSQzqjjz6-mBgCIQD96IQP1cl8Be-nTWjo0ulwkmjc2WWUC9LMP_aOF2GTbg==" controls=""></video><iframe src="https://imasdk.googleapis.com/js/core/bridge3.800.0_zh_tw.html#compression_dictionary_version=%22m202611100101%22&#38;deid=%22%22&#38;eventfe_experiment_ids=%5B%5D&#38;fid=%22goog_261987832%22&#38;genotype_experiment_data=%7B%22experimentStateProto%22%3A%22%5B%5B%5B45713128%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45848619%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45869267%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B957164676%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45816264%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45761044%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45803173%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45722344%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45879521%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45801847%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45784857%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45668885%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45843251%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45685340%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45663239%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45676441%2Cnull%2Cnull%2C%5B%5D%5D%2C%5Bnull%2C45645574%2Cnull%2C%5B%5D%5D%2C%5B45688859%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45870731%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45870732%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45685601%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5Bnull%2C45685602%2Cnull%2C%5Bnull%2C100%5D%5D%2C%5B45830425%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45820997%2Cnull%2Cnull%2C%5B%5D%5D%2C%5Bnull%2C45812678%2Cnull%2C%5B%5D%5D%2C%5B1009155880%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45756824%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45794243%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45747172%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B775241416%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B781107959%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B781107958%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B792614055%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B781107957%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45729602%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45753603%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45753604%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45877073%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45868504%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45867420%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45851551%2Cnull%2Cnull%2C%5B%5D%5D%2C%5Bnull%2Cnull%2C45886931%2C%5Bnull%2Cnull%2C%5C%22EgkIn8fuFRICCAA%3D%5C%22%5D%5D%2C%5Bnull%2Cnull%2Cnull%2C%5B%5D%2Cnull%2Cnull%2Cnull%2C45823412%5D%5D%2C%5B%5B16%2C%5B%5B100%2C%5B%5B83323870%5D%2C%5B83323871%2C%5B%5B45830425%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B83324496%5D%2C%5B83324497%2C%5B%5B1009155880%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B1000%2C%5B%5B95332046%5D%5D%5D%2C%5Bnull%2C%5B%5B95332047%5D%5D%5D%2C%5B10%2C%5B%5B95338769%2C%5B%5Bnull%2C45645574%2Cnull%2C%5Bnull%2C1%5D%5D%5D%5D%2C%5B95338770%2C%5B%5Bnull%2C45645574%2Cnull%2C%5Bnull%2C2%5D%5D%5D%5D%5D%5D%2C%5B50%2C%5B%5B95351425%5D%2C%5B95351426%2C%5B%5B45676441%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B1%2C%5B%5B95373378%2C%5B%5B792614055%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%2C%5B95373379%2C%5B%5B45747172%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B781107959%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B792614055%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B781107957%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B95378629%5D%2C%5B95378630%2C%5B%5B45729602%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%2C%5B95404887%2C%5B%5B45729602%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%2C%5B95411620%2C%5B%5B45729602%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45877073%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B95389581%5D%2C%5B95389582%2C%5B%5B635466687%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B50%2C%5B%5B95394237%5D%2C%5B95394238%2C%5B%5B45801847%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B100%2C%5B%5B95394594%5D%2C%5B95394595%2C%5B%5B45803173%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B95398837%5D%2C%5B95398838%2C%5B%5Bnull%2C960449109%2Cnull%2C%5Bnull%2C1%5D%5D%5D%5D%5D%5D%2C%5B500%2C%5B%5B95401453%5D%2C%5B95403043%2C%5B%5B45668885%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45843251%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B50%2C%5B%5B95405338%5D%2C%5B95405339%2C%5B%5B45816264%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B95407374%5D%2C%5B95407375%2C%5B%5B45867420%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B100%2C%5B%5B95407513%5D%2C%5B95407514%2C%5B%5B45868504%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B95407589%5D%2C%5B95407590%2C%5B%5B45869267%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B500%2C%5B%5B95408328%5D%2C%5B95408330%2C%5B%5B45870731%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45870732%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%5D%5D%2C%5B34%2C%5B%5B10%2C%5B%5B95404718%2C%5B%5Bnull%2Cnull%2Cnull%2C%5Bnull%2Cnull%2Cnull%2C%5B%5C%22CgUIsIW%2FLQ%3D%3D%5C%22%5D%5D%2Cnull%2Cnull%2Cnull%2C45823412%5D%5D%5D%2C%5B95404719%2C%5B%5Bnull%2Cnull%2Cnull%2C%5Bnull%2Cnull%2Cnull%2C%5B%5C%22CgUIsYW%2FLRIJCJ%2FH7hUSAggB%5C%22%5D%5D%2Cnull%2Cnull%2Cnull%2C45823412%5D%5D%5D%5D%2C%5B4%2Cnull%2C114%2Cnull%2Cnull%2Cnull%2Cnull%2C%5B%5C%2245851551%5C%22%5D%5D%5D%5D%5D%2C%5B35%2C%5B%5Bnull%2C%5B%5B95404720%5D%2C%5B95404721%2C%5B%5B45851551%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%2C%5B4%2Cnull%2C114%2Cnull%2Cnull%2Cnull%2Cnull%2C%5B%5C%2245851551%5C%22%5D%5D%5D%5D%5D%5D%2Cnull%2Cnull%2C%5Bnull%2C1000%2C1%2C1000%5D%5D%22%7D&#38;imalib_experiments=%5B95331589%2C83323870%2C95332046%2C95401453%2C95407590%2C95408328%2C95340252%2C95340254%5D&#38;is_eap_loader=false&#38;managed_js_experiment_id=0&#38;page_correlator=1423241156732296&#38;pvsid=1950927511504949&#38;top_accessible_page_url=%22https%3A%2F%2Fwww.bnext.com.tw%2Farticle%2F93195%2Fgemini-notebook-mcp-claude-setup%22" allowfullscreen="" allow="autoplay" title="Advertisement" width="300" height="168.75"></iframe>

pause

volume\_mute

AD

即時熱門文章

[1 00919第4季配息挑戰1.22元？除息日、發放日一次看，月領1萬要幾張？](https://www.bnext.com.tw/article/93167/00919-dividend-2026-q4) [2 張忠謀給黃仁勳的一課！40歲的台積電不再需要創辦人，輝達為何離不開他？](https://www.bnext.com.tw/article/93165/morris-chang-lesson-jensen-huang-tsmc-nvidia-governance) [3 AI時代，從Day One看見全球需求！亞馬遜跨境電商高峰會，開啟台灣品牌出海新航線](https://www.bnext.com.tw/article/92945/6zk8w3k5) [4 黃仁勳重返輝達CEO！市值蒸發逾兆美元後強勢回歸，承諾「以最謙卑態度」領導](https://www.bnext.com.tw/article/93178/jensen-huang-reinstated-nvidia-ceo) [5 Claude非營利優惠每人月付8美元起！台灣哪些組織能申請？資格、流程一次看](https://www.bnext.com.tw/article/93168/claude-nonprofit-discount-eligibility-application) [6 全台將增近70間購物中心！為何百貨業績衰退，靠吃飯、遛小孩的商場卻愈開愈多？](https://www.bnext.com.tw/article/93149/taiwan-shopping-mall-boom)

![不只給場域、更助攻海外！桃園如何助思納捷做大智慧能源管理版圖？](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-09/fxnp-1790139673.jpg?w=1200&output=webp)

2026.09.23 | [能源環保](https://www.bnext.com.tw/categories/energy)

不只給場域、更助攻海外！桃園如何助思納捷做大智慧能源管理版圖？

思納捷從桃園出發，持續打磨技術與解決方案，將成功經驗逐步擴張至全台，並在桃園天際線加速器協助下，進軍海外市場，寫下全球超過千家應用案例的好成績。

---

分享

隨著全球淨零轉型浪潮持續推進，企業不僅要許下減碳承諾，更得拿出可以被量測、驗證的實際成果，這也驅使企業加速導入智慧能源管理系統。早在 2017 年便投入此領域的思納捷，從桃園出發，透過工業園區與公共建築等在地場域的部署經驗，持續打磨技術與解決方案，隨後更在桃園市政府青年事務局「桃園天際線加速器」協助下，逐步將市場版圖延伸至海外。如今，思納捷全球累積超過 1,000 個應用實績，不僅成功將台灣智慧能源解方推向海外，更成為全球企業推動綠色轉型不可或缺的關鍵夥伴。

## 從桃園場域開始淬鍊：思納捷把「失敗經驗」變成難以複製的競爭力

思納捷總經理莊棨椉原先在資策會從事能源與物聯網相關研究，當時，他從歐美市場發展看見智慧能源管理的趨勢，於是，團隊從資策會獨立出來、成立思納捷，將過去累積的研發能量帶向市場。而技術落地第一站，就是從工業聚落密集的桃園開始，思納捷運用 IoT 技術管理工業園區的路燈、空氣品質、排水與交通等公共設施與環境，也進一步走進園區工廠，協助企業掌握與管理用電。

然而，從研究機構走向市場後，莊棨椉很快發現，「做得出來」與「真的能用」之間，還隔著一段不小的距離。許多從技術角度來看完全可行的做法，在進入真實場域後，反而出現各種從未想過的問題。

舉例來說，在幼獅工業園區部署智慧路燈時，思納捷原本採用 Mesh Wi-Fi 網狀網路，讓路燈彼此串聯、逐站傳遞訊號，沒想到實際上線後，路樹上的枝葉竟然擋住了訊號，造成通訊不穩定。為此，團隊重新調整架構，採用 NB-IoT 方式，讓每支路燈直接透過電信網路傳輸資料，降低環境遮蔽物對通訊的影響。

類似的「踩坑」經驗也發生在澎湖馬公港。思納捷與合作夥伴共同佈建智慧路燈，採用 PLC 電力線通訊技術，明明在實驗室與一般道路測試都沒有問題，到了港區卻完全無法傳輸訊號。團隊一路追查才發現，原來地下線路早已受到鹽害侵蝕，為此重新抽換線材，才讓系統得以正常運作。

## 串設備、整數據、AI 自主管理：思納捷打造 24 小時能源總管

「每一次踩坑，都讓團隊更清楚不同技術的適用邊界，也讓下一次部署少走一段彎路，」莊棨椉說，思納捷運用近十年來走進不同場域、解決各種意外狀況所累積的實戰經驗，形塑出 3 大產品特色。

**第一，是物聯網裝置串接能力。**  
目前思納捷已能串接超過 1,000 種設備，涵蓋電表、水表、空調、冰水主機等不同類型，支援數量為全台最多。無論企業使用何種廠牌的設備，都能快速介接至思納捷的平台，降低設備整合門檻。

**第二，是將數據與場域 Know-how 轉化為管理模組，讓企業可以「隨選即用」。**  
思納捷將多年累積的數據與經驗，轉化為超過 20 種應用模組，企業可以依需求持續擴充功能，一改過去可能要導入多套解決方案，才能管理不同設備的系統孤島問題。

舉例來說，某電子元件代理商在導入思納捷解決方案後，管理人員只要透過一支手機，就能掌握辦公大樓各樓層的設備運轉狀況，包括用電、用水、會議室、電動車充電樁到空調系統。不僅大幅提升管理效率，也能進一步掌握實際用電需求、降低能源耗用，並據此調降契約容量，每月節省約百萬元的電費成本。

**第三，是讓能源與設備管理從人工管理走向 AI 自主管理。**  
思納捷以自家大數據為基礎，結合 AI 提升系統自主判斷與調控能力，持續優化能源管理的成效。「我們的目標，就是打造 24 小時雲端 AI 總管，讓系統可以自己判斷和調整，讓設備隨時維持在最佳運轉狀態，避免造成不必要的能源浪費，」莊棨椉強調。

## 出海前先看懂市場：桃園天際線加速器降低新創試錯成本

隨著產品逐漸成熟，思納捷也開始把目光投向海外，而進駐桃園天際線加速器，則為團隊提供一個以更低成本探索海外市場、驗證發展方向的機會。

莊棨椉表示，透過加速器安排的韓國、新加坡等國際交流，思納捷得以接觸不同市場的潛在客戶、創投與投資者，了解當地產業環境與實際需求，也能與在地新創交流創業與市場拓展經驗；國際經驗的獲取與海外拓點，都是成本極高的決策，藉由這些機會，思納捷得以用較低成本，去了解國際市場的可能性與風險。

此外，加速器也會安排專業業師分享國際市場經驗，從不同角度刺激團隊思考，重新檢視既有商業模式與海外布局策略。例如，曾經有業師與莊棨椉逐項分析海外上市必須具備的條件，讓他重新盤點公司現階段的優勢與不足，也進一步思考什麼才是最適合思納捷的成長路徑。

「加速器讓我們有機會多看、多聽、多接觸。」莊棨椉說。這些交流的價值，不只是認識多少潛在客戶，而是讓團隊在真正投入大量人力與資金以前，先釐清當地究竟有沒有市場、客戶需求是否成熟，以及既有產品與商業模式能不能直接複製。過去許多只能透過資料或想像判斷的問題，如今都能透過實際走進市場、接觸第一線業者取得更多資訊，降低走錯路的風險與試錯成本。

對思納捷而言，加速器帶來最關鍵的幫助是，透過市場探索、業師輔導與資源媒合，讓團隊在真正投入之前，有更多機會看懂市場、驗證方向，再決定下一步怎麼走。對資源有限的新創而言，這種「先驗證、再投入」的過程，反而能降低海外布局的機會成本，讓每一步走得更精準。

展望下一階段，思納捷團隊將持續聚焦校園、園區、建築與工廠四大場域，持續深化應用，讓「24 小時能源與機電設備雲端 AI 總管」的概念在更多場景落地，同時，當既有台商客戶前往海外設廠、有智慧能源管理需求時，思納捷也會跟隨客戶腳步提供服務。莊棨椉認為，唯有先把技術與服務做深，建立可複製的成熟模式，未來才有機會將台灣累積的智慧能源管理經驗帶向更大的國際市場。

即時熱門文章

[1 00919第4季配息挑戰1.22元？除息日、發放日一次看，月領1萬要幾張？](https://www.bnext.com.tw/article/93167/00919-dividend-2026-q4) [2 張忠謀給黃仁勳的一課！40歲的台積電不再需要創辦人，輝達為何離不開他？](https://www.bnext.com.tw/article/93165/morris-chang-lesson-jensen-huang-tsmc-nvidia-governance) [3 AI時代，從Day One看見全球需求！亞馬遜跨境電商高峰會，開啟台灣品牌出海新航線](https://www.bnext.com.tw/article/92945/6zk8w3k5) [4 黃仁勳重返輝達CEO！市值蒸發逾兆美元後強勢回歸，承諾「以最謙卑態度」領導](https://www.bnext.com.tw/article/93178/jensen-huang-reinstated-nvidia-ceo) [5 Claude非營利優惠每人月付8美元起！台灣哪些組織能申請？資格、流程一次看](https://www.bnext.com.tw/article/93168/claude-nonprofit-discount-eligibility-application) [6 全台將增近70間購物中心！為何百貨業績衰退，靠吃飯、遛小孩的商場卻愈開愈多？](https://www.bnext.com.tw/article/93149/taiwan-shopping-mall-boom)

[![一次搞懂工業AI](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-09/b4gn-1790235909.jpg?w=600&output=webp)](https://www.bnext.com.tw/magazine/view/130276)