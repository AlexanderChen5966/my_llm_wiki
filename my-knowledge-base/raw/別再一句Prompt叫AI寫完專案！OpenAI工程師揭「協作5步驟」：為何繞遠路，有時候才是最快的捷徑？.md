---
title: "別再一句Prompt叫AI寫完專案！OpenAI工程師揭「協作5步驟」：為何繞遠路，有時候才是最快的捷徑？"
source: "https://www.bnext.com.tw/article/93534/thariq-shihipar-ai-agent-5-step-workflow"
author:
  - "[[李先泰]]"
published: 2026-12-17
created: 2026-12-18
description: "Claude Code前工程師Shihipar說，讓AI Agent一次做完複雜專案，他通常會後悔。他的5步驟：先讓AI訪談你、看過原型，再拆小塊做。"
tags:
  - "clippings"
status: "inbox"
---
[![](https://pk-img.learnin.tw/prod/photos/2026-12/img-1797489195-55665.gif)](https://bnext.surveycake.biz/s/we8VP?utm_source=web_bn&utm_medium=logo_banner&utm_campaign=2026_AI%20TAIWAN&utm_content=182248&utm_term=channel_all)

2026.12.17 | [程式開發](https://www.bnext.com.tw/categories/developer)

Claude Code前工程師Shihipar說，讓AI Agent一次做完複雜專案，他通常會後悔。他的5步驟：先讓AI訪談你、看過原型，再拆小塊做。

[＃人工智慧](https://www.bnext.com.tw/tags/%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7) [＃AI](https://www.bnext.com.tw/tags/AI) [＃ai人工智慧](https://www.bnext.com.tw/tags/ai%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7) [＃提示詞（prompt）](https://www.bnext.com.tw/tags/%E6%8F%90%E7%A4%BA%E8%A9%9E%EF%BC%88prompt%EF%BC%89) [＃Claude Code](https://www.bnext.com.tw/tags/Claude%20Code)

---

> 複雜專案能不能丟一句話給AI Agent（能自行執行多步驟任務的AI代理），等它一次做完？

「就算模型做得到，我通常還是會後悔。」曾任Anthropic [Claude Code](https://claude.com/product/claude-code) 團隊工程師、現已 [加入OpenAI](https://fourweekmba.com/ai-claude-codes-thariq-shihipar-joins-openai-after-32-days/) 的Thariq Shihipar在X上 [寫道](https://x.com/trq212/status/2132202069406994826) ，即使手上已有一份規格，他也不建議讓AI一次做完整個專案，更別說只給一段提示詞。

Shihipar擔心的是，規格寫得太簡略，AI就會替使用者決定操作細節。以部門會議室預約網頁為例，同樣是「查詢空檔」，可以先選時段、列出所有空房；也可以先選會議室、再看這間房的空檔。兩種做法都能完成預約，但哪一種符合部門的使用習慣，光看功能名稱很難判斷。

Shihipar建議先寫一份規格草稿，再請AI針對還沒想清楚的地方提問。需求確認後，請AI做出可操作的原型，實際走一遍主要流程。等原型調整到符合需求，再把專案拆成幾項任務，交給AI逐一實作。

掌握最新AI、半導體、數位趨勢！訂閱《數位時代》日報及社群活動訊息

## 為什麼他不建議一次丟給AI做完？

Shihipar把規格看成一份仔細想過的提示詞，並用資訊理論裡的「熵」來解釋它為什麼需要寫得更詳細。熵用來衡量一件事有多難預測。以AI任務來說，如果同一句指令可以做出好幾種結果，而且哪一種都說得通，AI就很難猜到你要的是哪一種。

他舉了兩個例子：「找出資安漏洞」和「做一款主角換成青蛙的瑪利歐賽車」。兩個任務都能用一句話說明目標，但要查哪些地方、遊戲要怎麼玩，還得再交代。

以會議室預約網頁來說，如果部門允許行政同仁代訂，卻沒把這條規則寫進規格，AI可能會把網頁做成每個人只能替自己預約。 **等到大家開始試用，才發現連代訂這種日常需求都得回頭補做。**

## AI Agent協作5步驟：以會議室預約網頁為例

以下用「部門會議室預約網頁」示範，從訪談需求、試用原型，到分段實作。第1步的提示詞改寫自Shihipar先前分享的訪談指令，第2至5步則依照他的做法撰寫。想用在自己的專案，把［方括號］裡的內容換掉即可。

### 第1步：讓AI訪談你，把需求寫成規格

如果手上已有規格草稿，可以先交給AI讀，再請它針對還沒想清楚的地方追問。Shihipar在2025年12月28日（美國時間） [分享過一段訪談提示詞](https://x.com/trq212/status/2005315275026260309) ，請AI一路問到需求釐清，再把結果寫回規格檔。下方是依原文改寫的中文版，另加上用選擇題提問的指示。

```
請先讀［SPEC.md］。如果還沒有這份檔案，就直接開始訪談。
我想做的是［部門會議室預約網頁］。請針對使用對象、操作流程、例外狀況、介面偏好，以及可能需要取捨的地方提問。
優先問我還沒想清楚、但會影響做法的問題。適合用選擇題時，就列出選項讓我選。每次問一到三題。
等需求都釐清後，把我們確認的內容寫進［SPEC.md］。
```

Claude Code內建的`AskUserQuestion`工具能用選擇題呈現問題。Anthropic的 [Claude Code使用指南](https://code.claude.com/docs/en/best-practices) 也建議先讓Claude訪談你、寫好規格，再開新的工作階段，依照`SPEC.md`實作。

### 第2步：做一個能點的HTML原型，先試主要流程

請AI用假資料做一個HTML原型，讓你能實際查空檔、預約，再走一遍取消流程。試用時如果發現資訊不好找、操作順序不順，就在這一步調整。

```
根據［SPEC.md］做一個可以實際點選的HTML原型，存成［mockup.html］。
請做出［查詢空檔、預約、取消、查看我的預約］的流程。
先用假資料，讓我能從頭到尾試一遍，確認版面、配色和操作順序。
做完後，列出哪些地方是規格沒寫、由你自行決定的。
```

Shihipar在Anthropic任職時曾 [撰文介紹HTML的用法](https://claude.com/blog/using-claude-code-the-unreasonable-effectiveness-of-html) 。他認為，許多AI產出適合用HTML呈現，因為同一份文件可以做出版面，也能讓人實際操作。

KISSmetrics與Crazy Egg共同創辦人Hiten Shah也在留言中提到，愈早看到Agent打算做出什麼，就愈有機會在軟體定型前指出問題。他有不少重要的回饋，都是看到成品雛形後才想到的。Shihipar回覆表示同意。

### 第3步：把規格和原型交給AI Agent，分段實作

原型確認後，把`SPEC.md`和`mockup.html`一起交給AI Agent，請它先列出實作順序。以會議室預約網頁為例，可以先確認空檔查詢正常，再做預約表單。

```
這是規格［SPEC.md］，以及我確認過的原型［mockup.html］。
請先列出實作清單和順序。每個項目都要有明確的完成條件，讓我能單獨驗證。
等我確認清單後再開始寫程式。每次只做一項，完成後先停下來，告訴我怎麼驗證。
```

### 第4步：邊驗收邊調整，改了決定就更新規格

每完成一項，就用原型核對畫面和操作。如果試用後決定改規則，例如縮短單次預約時間，也要同步更新規格。這樣做到下一項功能時，AI才會依照最新的決定繼續做。

```
對照［mockup.html］，檢查剛完成的［預約表單］。列出畫面或操作和原型不一致的地方。
如果這一輪確認要修改規則，例如［單次預約上限從2小時改為1小時］，請同步更新［SPEC.md］，並指出改了哪個段落。
```

### 第5步：做偏太多，就帶著新規格重來

如果做出來的東西和你想要的差太多，Shihipar建議重新開始。重來前，先把這一輪確認的需求、原本沒想到的例外，以及試過才發現行不通的做法寫進新版規格。

```
這一輪做出來的結果和需求差太多，我打算重新開始。
請整理這次確認的決定、原規格漏掉的情況，以及試過後需要調整的做法，寫成新版規格［SPEC-v2.md］。
下一版請依新規格重新實作。
```

接著開一個新的工作階段，把`SPEC-v2.md`交給AI。還有需求沒問清楚，就先補做訪談。規則已經確定，就直接做新版原型。

## AI子代理適合用在什麼時候？

有人問，既然專案可以拆開做，是否也能派多個AI代理同時分工？Shihipar認為，光是拆解單一任務，在原本的對話裡就能完成，另外派子代理幫助有限。

如果幾項工作本身可以獨立進行，他認為可以先在一個工作階段把方向規劃好，再另外開兩個工作階段，各自實作不同的使用者角色。他在另一則回覆中把子代理和swarm（多個AI代理同時分工）稱為「反模式」，也就是看似合理、實際上容易出問題的做法。

## 需求還沒想清楚，也可以先做原型嗎？

X用戶@poteto（lauren）在留言中提出另一種做法。她會先做出一個能讓人試用、給回饋的版本，因為很多需求要等到動手做了，才會慢慢變清楚。

Shihipar回應，規格可能很快過時，他通常也不建議把規格檔放進程式碼庫。但如果專案的目標和做法很難用幾句話說清楚，他認為詳細的規格仍有用。另有網友提議先把專案拆成可測試的任務，他也認為可以先討論幾種做法，再決定規格要怎麼寫。

這5步主要用在複雜的新專案。像「把預約按鈕改成藍色」這種一句話就能交代清楚的小改動，直接請AI改就可以了。

> 延伸閱讀： [不必先寫完美Prompt！AI大神卡帕西教你「10分鐘碎念法」：對AI意識流輸出，比想清楚更有效！](https://www.bnext.com.tw/article/91600/karpathy-voice-prompting-method)

資料來源： [Thariq Shihipar X貼文](https://x.com/trq212/status/2132202069406994826) 、 [Thariq Shihipar X貼文（子代理補充）](https://x.com/trq212/status/2132210603976782300) 、 [Thariq Shihipar回覆@poteto](https://x.com/trq212/status/2132248324430610777) 、 [Thariq Shihipar回覆ThePrimeagen](https://x.com/trq212/status/2132229260370989078) 、 [Thariq Shihipar回覆Hiten Shah](https://x.com/trq212/status/2132206744244040066) 、 [Thariq Shihipar回覆swarm提問](https://x.com/trq212/status/2132203562897973462) 、 [@poteto X貼文](https://x.com/poteto/status/2132243920314872156) 、 [Hiten Shah X貼文](https://x.com/hnshah/status/2132206466723627384) 、 [Thariq Shihipar訪談提示詞X貼文](https://x.com/trq212/status/2005315275026260309) 、 [VelvetShark訪談提示詞整理](https://velvetshark.com/stop-prompting-claude-code-let-it-interview-you) 、 [Anthropic Claude Code Best Practices](https://code.claude.com/docs/en/best-practices) 、 [Using Claude Code: The unreasonable effectiveness of HTML](https://claude.com/blog/using-claude-code-the-unreasonable-effectiveness-of-html) 、 [《FourWeekMBA》](https://fourweekmba.com/ai-claude-codes-thariq-shihipar-joins-openai-after-32-days/)

本文初稿為AI編撰，整理．編輯/ 李先泰

[![](https://cdn.bnextmedia.com.tw/img/16x9.png "台中首發場！ 2027 AI 實戰工作術")](https://eventgo.bnextmedia.com.tw/event/detail/776476bff2170952df10e8cd1a681e0c?utm_source=web_bn&utm_medium=aa_event_er&utm_campaign=stage_1&utm_term=model_3 "台中首發場！ 2027 AI 實戰工作術")

[台中首發場！ 2027 AI 實戰工作術](https://eventgo.bnextmedia.com.tw/event/detail/776476bff2170952df10e8cd1a681e0c?utm_source=web_bn&utm_medium=aa_event_er&utm_campaign=stage_1&utm_term=model_3 "台中首發場！ 2027 AI 實戰工作術")

[

活動詳情

](https://eventgo.bnextmedia.com.tw/event/detail/776476bff2170952df10e8cd1a681e0c?utm_source=web_bn&utm_medium=aa_event_er&utm_campaign=stage_1&utm_term=model_3 "台中首發場！ 2027 AI 實戰工作術")

關鍵字： [＃人工智慧](https://www.bnext.com.tw/tags/%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7) [＃AI](https://www.bnext.com.tw/tags/AI) [＃ai人工智慧](https://www.bnext.com.tw/tags/ai%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7) [＃提示詞（prompt）](https://www.bnext.com.tw/tags/%E6%8F%90%E7%A4%BA%E8%A9%9E%EF%BC%88prompt%EF%BC%89) [＃Claude Code](https://www.bnext.com.tw/tags/Claude%20Code)

往下滑看下一篇文章

<video controls=""></video>

Current Time 03:40

Duration 05:15

台灣白天也能買美股了！哪些券商支援夜盤？為何複委託5大券商缺席？｜20261207

<iframe src="https://imasdk.googleapis.com/js/core/bridge3.803.0_zh_tw.html#compression_dictionary_version=%22m202612100101%22&#38;deid=%22%22&#38;dom_load_time=1797558745352&#38;eventfe_experiment_ids=%5B%5D&#38;fid=%22goog_1461262813%22&#38;genotype_experiment_data=%7B%22experimentStateProto%22%3A%22%5B%5B%5B45713128%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45848619%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45869267%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B957164676%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45816264%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45761044%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45803173%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45722344%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45879521%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45801847%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45784857%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45843251%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45685340%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45663239%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45676441%2Cnull%2Cnull%2C%5B%5D%5D%2C%5Bnull%2C45645574%2Cnull%2C%5B%5D%5D%2C%5B45688859%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45870731%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45870732%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45685601%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45916209%2Cnull%2Cnull%2C%5B%5D%5D%2C%5Bnull%2C45685602%2Cnull%2C%5Bnull%2C100%5D%5D%2C%5B45830425%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45820997%2Cnull%2Cnull%2C%5B%5D%5D%2C%5Bnull%2C45812678%2Cnull%2C%5B%5D%5D%2C%5B1009155880%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45756824%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45794243%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45747172%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B775241416%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B781107959%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B781107958%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B792614055%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B781107957%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45729602%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45753603%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45753604%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45877073%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45868504%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45867420%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45915211%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45900092%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45851551%2Cnull%2Cnull%2C%5B%5D%5D%2C%5Bnull%2Cnull%2C45886931%2C%5Bnull%2Cnull%2C%5C%22EgkIvMLxFRICCAASCQifx%2B4VEgIIABIJCMu48hUSAggA%5C%22%5D%5D%2C%5Bnull%2Cnull%2Cnull%2C%5B%5D%2Cnull%2Cnull%2Cnull%2C45823412%5D%5D%2C%5B%5B16%2C%5B%5B100%2C%5B%5B83323870%5D%2C%5B83323871%2C%5B%5B45830425%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B83324496%5D%2C%5B83324497%2C%5B%5B1009155880%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B1000%2C%5B%5B95332046%5D%5D%5D%2C%5Bnull%2C%5B%5B95332047%5D%5D%5D%2C%5B10%2C%5B%5B95338769%2C%5B%5Bnull%2C45645574%2Cnull%2C%5Bnull%2C1%5D%5D%5D%5D%2C%5B95338770%2C%5B%5Bnull%2C45645574%2Cnull%2C%5Bnull%2C2%5D%5D%5D%5D%5D%5D%2C%5B50%2C%5B%5B95351425%5D%2C%5B95351426%2C%5B%5B45676441%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5Bnull%2C%5B%5B95373378%2C%5B%5B792614055%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%2C%5B95373379%2C%5B%5B45747172%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B781107959%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B792614055%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B781107957%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B95378629%5D%2C%5B95378630%2C%5B%5B45729602%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%2C%5B95404887%2C%5B%5B45729602%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%2C%5B95411620%2C%5B%5B45729602%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45877073%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B95389581%5D%2C%5B95389582%2C%5B%5B635466687%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B95398837%5D%2C%5B95398838%2C%5B%5Bnull%2C960449109%2Cnull%2C%5Bnull%2C1%5D%5D%5D%5D%5D%5D%2C%5B50%2C%5B%5B95405338%5D%2C%5B95405339%2C%5B%5B45816264%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B95407374%5D%2C%5B95407375%2C%5B%5B45867420%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B100%2C%5B%5B95413214%5D%2C%5B95413215%2C%5B%5B45868504%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B50%2C%5B%5B95413599%5D%2C%5B95413600%2C%5B%5B45916209%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%5D%5D%2C%5B34%2C%5B%5B10%2C%5B%5B95404718%2C%5B%5Bnull%2Cnull%2Cnull%2C%5Bnull%2Cnull%2Cnull%2C%5B%5C%22CgUIsIW%2FLQ%3D%3D%5C%22%5D%5D%2Cnull%2Cnull%2Cnull%2C45823412%5D%5D%5D%2C%5B95404719%2C%5B%5Bnull%2Cnull%2Cnull%2C%5Bnull%2Cnull%2Cnull%2C%5B%5C%22CgUIsYW%2FLRIJCJ%2FH7hUSAggB%5C%22%5D%5D%2Cnull%2Cnull%2Cnull%2C45823412%5D%5D%5D%5D%2C%5B4%2Cnull%2C114%2Cnull%2Cnull%2Cnull%2Cnull%2C%5B%5C%2245851551%5C%22%5D%5D%5D%2C%5B50%2C%5B%5B95411686%2C%5B%5Bnull%2Cnull%2Cnull%2C%5Bnull%2Cnull%2Cnull%2C%5B%5C%22CgUI6Lu%2FLQ%3D%3D%5C%22%5D%5D%2Cnull%2Cnull%2Cnull%2C45823412%5D%5D%5D%2C%5B95411687%2C%5B%5Bnull%2Cnull%2Cnull%2C%5Bnull%2Cnull%2Cnull%2C%5B%5C%22CgUI6bu%2FLRIJCLzC8RUSAggB%5C%22%5D%5D%2Cnull%2Cnull%2Cnull%2C45823412%5D%5D%5D%5D%2C%5B4%2Cnull%2C114%2Cnull%2Cnull%2Cnull%2Cnull%2C%5B%5C%2245900092%5C%22%5D%5D%5D%2C%5Bnull%2C%5B%5B95412320%2C%5B%5Bnull%2Cnull%2Cnull%2C%5Bnull%2Cnull%2Cnull%2C%5B%5C%22CgUI4sC%2FLQ%3D%3D%5C%22%5D%5D%2Cnull%2Cnull%2Cnull%2C45823412%5D%5D%5D%2C%5B95412321%2C%5B%5Bnull%2Cnull%2Cnull%2C%5Bnull%2Cnull%2Cnull%2C%5B%5C%22CgUI48C%2FLRIJCMu48hUSAggB%5C%22%5D%5D%2Cnull%2Cnull%2Cnull%2C45823412%5D%5D%5D%5D%2C%5B4%2Cnull%2C114%2Cnull%2Cnull%2Cnull%2Cnull%2C%5B%5C%2245915211%5C%22%5D%5D%5D%5D%5D%2C%5B35%2C%5B%5Bnull%2C%5B%5B95404720%5D%2C%5B95404721%2C%5B%5B45851551%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%2C%5B4%2Cnull%2C114%2Cnull%2Cnull%2Cnull%2Cnull%2C%5B%5C%2245851551%5C%22%5D%5D%5D%2C%5Bnull%2C%5B%5B95411688%5D%2C%5B95411689%2C%5B%5B45900092%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%2C%5B4%2Cnull%2C114%2Cnull%2Cnull%2Cnull%2Cnull%2C%5B%5C%2245900092%5C%22%5D%5D%5D%2C%5Bnull%2C%5B%5B95412322%5D%2C%5B95412323%2C%5B%5B45915211%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%2C%5B4%2Cnull%2C114%2Cnull%2Cnull%2Cnull%2Cnull%2C%5B%5C%2245915211%5C%22%5D%5D%5D%5D%5D%5D%2Cnull%2Cnull%2C%5Bnull%2C1000%2C1%2C1000%5D%5D%22%7D&#38;imalib_experiments=%5B95331589%2C95332046%5D&#38;is_eap_loader=false&#38;managed_js_experiment_id=0&#38;page_correlator=1431041261339835&#38;pvsid=4145969886661524&#38;top_accessible_page_url=%22https%3A%2F%2Fwww.bnext.com.tw%2Farticle%2F93534%2Fthariq-shihipar-ai-agent-5-step-workflow%22" allowfullscreen="" allow="autoplay" title="Advertisement" width="315" height="177"></iframe>

開啟音效

<iframe frameborder="0" width="0" height="0" src="https://player.svc.litv.tv/v3/ex.html?id=ppn-Ym5leHRfd2Vi:60CD98306BA776E1F6.-0"></iframe>

tw\_bnext \[Dynamic Article\]-20261211-08:20

arrow\_forward\_ios

閱讀文章

<video title="Advertisement" src="https://redirector.googlevideo.com/videoplayback/id/61d1b19b8d270a88/itag/18/source/web_video_ads/requiressl/yes/cmo/secure_transport%3Dyes/ip/0.0.0.0/ipbits/0/expire/1797580797/sparams/ip,ipbits,expire,id,itag,source,requiressl/signature/78699A10722037AA567BD317D30CC1C2CD52D8BE.6A3CA34A1FB5C1E6D5275F01400B62A0A7D3BF25/key/ck2/file/file.mp4" controls=""></video><iframe src="https://imasdk.googleapis.com/js/core/bridge3.803.0_zh_tw.html#compression_dictionary_version=%22m202612100101%22&#38;deid=%22%22&#38;dom_load_time=1797558745352&#38;eventfe_experiment_ids=%5B%5D&#38;fid=%22goog_1461262815%22&#38;genotype_experiment_data=%7B%22experimentStateProto%22%3A%22%5B%5B%5B45713128%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45848619%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45869267%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B957164676%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45816264%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45761044%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45803173%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45722344%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45879521%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45801847%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45784857%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45843251%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45685340%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45663239%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45676441%2Cnull%2Cnull%2C%5B%5D%5D%2C%5Bnull%2C45645574%2Cnull%2C%5B%5D%5D%2C%5B45688859%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45870731%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45870732%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45685601%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45916209%2Cnull%2Cnull%2C%5B%5D%5D%2C%5Bnull%2C45685602%2Cnull%2C%5Bnull%2C100%5D%5D%2C%5B45830425%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45820997%2Cnull%2Cnull%2C%5B%5D%5D%2C%5Bnull%2C45812678%2Cnull%2C%5B%5D%5D%2C%5B1009155880%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45756824%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45794243%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45747172%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B775241416%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B781107959%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B781107958%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B792614055%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B781107957%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45729602%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45753603%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45753604%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45877073%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45868504%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45867420%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45915211%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45900092%2Cnull%2Cnull%2C%5B%5D%5D%2C%5B45851551%2Cnull%2Cnull%2C%5B%5D%5D%2C%5Bnull%2Cnull%2C45886931%2C%5Bnull%2Cnull%2C%5C%22EgkIvMLxFRICCAASCQifx%2B4VEgIIABIJCMu48hUSAggA%5C%22%5D%5D%2C%5Bnull%2Cnull%2Cnull%2C%5B%5D%2Cnull%2Cnull%2Cnull%2C45823412%5D%5D%2C%5B%5B16%2C%5B%5B100%2C%5B%5B83323870%5D%2C%5B83323871%2C%5B%5B45830425%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B83324496%5D%2C%5B83324497%2C%5B%5B1009155880%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B1000%2C%5B%5B95332046%5D%5D%5D%2C%5Bnull%2C%5B%5B95332047%5D%5D%5D%2C%5B10%2C%5B%5B95338769%2C%5B%5Bnull%2C45645574%2Cnull%2C%5Bnull%2C1%5D%5D%5D%5D%2C%5B95338770%2C%5B%5Bnull%2C45645574%2Cnull%2C%5Bnull%2C2%5D%5D%5D%5D%5D%5D%2C%5B50%2C%5B%5B95351425%5D%2C%5B95351426%2C%5B%5B45676441%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5Bnull%2C%5B%5B95373378%2C%5B%5B792614055%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%2C%5B95373379%2C%5B%5B45747172%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B781107959%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B792614055%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B781107957%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B95378629%5D%2C%5B95378630%2C%5B%5B45729602%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%2C%5B95404887%2C%5B%5B45729602%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%2C%5B95411620%2C%5B%5B45729602%2Cnull%2Cnull%2C%5B1%5D%5D%2C%5B45877073%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B95389581%5D%2C%5B95389582%2C%5B%5B635466687%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B95398837%5D%2C%5B95398838%2C%5B%5Bnull%2C960449109%2Cnull%2C%5Bnull%2C1%5D%5D%5D%5D%5D%5D%2C%5B50%2C%5B%5B95405338%5D%2C%5B95405339%2C%5B%5B45816264%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B10%2C%5B%5B95407374%5D%2C%5B95407375%2C%5B%5B45867420%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B100%2C%5B%5B95413214%5D%2C%5B95413215%2C%5B%5B45868504%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%2C%5B50%2C%5B%5B95413599%5D%2C%5B95413600%2C%5B%5B45916209%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%5D%5D%5D%2C%5B34%2C%5B%5B10%2C%5B%5B95404718%2C%5B%5Bnull%2Cnull%2Cnull%2C%5Bnull%2Cnull%2Cnull%2C%5B%5C%22CgUIsIW%2FLQ%3D%3D%5C%22%5D%5D%2Cnull%2Cnull%2Cnull%2C45823412%5D%5D%5D%2C%5B95404719%2C%5B%5Bnull%2Cnull%2Cnull%2C%5Bnull%2Cnull%2Cnull%2C%5B%5C%22CgUIsYW%2FLRIJCJ%2FH7hUSAggB%5C%22%5D%5D%2Cnull%2Cnull%2Cnull%2C45823412%5D%5D%5D%5D%2C%5B4%2Cnull%2C114%2Cnull%2Cnull%2Cnull%2Cnull%2C%5B%5C%2245851551%5C%22%5D%5D%5D%2C%5B50%2C%5B%5B95411686%2C%5B%5Bnull%2Cnull%2Cnull%2C%5Bnull%2Cnull%2Cnull%2C%5B%5C%22CgUI6Lu%2FLQ%3D%3D%5C%22%5D%5D%2Cnull%2Cnull%2Cnull%2C45823412%5D%5D%5D%2C%5B95411687%2C%5B%5Bnull%2Cnull%2Cnull%2C%5Bnull%2Cnull%2Cnull%2C%5B%5C%22CgUI6bu%2FLRIJCLzC8RUSAggB%5C%22%5D%5D%2Cnull%2Cnull%2Cnull%2C45823412%5D%5D%5D%5D%2C%5B4%2Cnull%2C114%2Cnull%2Cnull%2Cnull%2Cnull%2C%5B%5C%2245900092%5C%22%5D%5D%5D%2C%5Bnull%2C%5B%5B95412320%2C%5B%5Bnull%2Cnull%2Cnull%2C%5Bnull%2Cnull%2Cnull%2C%5B%5C%22CgUI4sC%2FLQ%3D%3D%5C%22%5D%5D%2Cnull%2Cnull%2Cnull%2C45823412%5D%5D%5D%2C%5B95412321%2C%5B%5Bnull%2Cnull%2Cnull%2C%5Bnull%2Cnull%2Cnull%2C%5B%5C%22CgUI48C%2FLRIJCMu48hUSAggB%5C%22%5D%5D%2Cnull%2Cnull%2Cnull%2C45823412%5D%5D%5D%5D%2C%5B4%2Cnull%2C114%2Cnull%2Cnull%2Cnull%2Cnull%2C%5B%5C%2245915211%5C%22%5D%5D%5D%5D%5D%2C%5B35%2C%5B%5Bnull%2C%5B%5B95404720%5D%2C%5B95404721%2C%5B%5B45851551%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%2C%5B4%2Cnull%2C114%2Cnull%2Cnull%2Cnull%2Cnull%2C%5B%5C%2245851551%5C%22%5D%5D%5D%2C%5Bnull%2C%5B%5B95411688%5D%2C%5B95411689%2C%5B%5B45900092%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%2C%5B4%2Cnull%2C114%2Cnull%2Cnull%2Cnull%2Cnull%2C%5B%5C%2245900092%5C%22%5D%5D%5D%2C%5Bnull%2C%5B%5B95412322%5D%2C%5B95412323%2C%5B%5B45915211%2Cnull%2Cnull%2C%5B1%5D%5D%5D%5D%5D%2C%5B4%2Cnull%2C114%2Cnull%2Cnull%2Cnull%2Cnull%2C%5B%5C%2245915211%5C%22%5D%5D%5D%5D%5D%5D%2Cnull%2Cnull%2C%5Bnull%2C1000%2C1%2C1000%5D%5D%22%7D&#38;imalib_experiments=%5B95331589%2C95332046%5D&#38;is_eap_loader=false&#38;managed_js_experiment_id=0&#38;page_correlator=1431041261339835&#38;pvsid=4145969886661524&#38;top_accessible_page_url=%22https%3A%2F%2Fwww.bnext.com.tw%2Farticle%2F93534%2Fthariq-shihipar-ai-agent-5-step-workflow%22" allowfullscreen="" allow="autoplay" title="Advertisement" width="300" height="168.75"></iframe>

pause

volume\_mute

AD

00:00

00:21

00:44

 <video controls=""><source src="https://gnetwork.gliastudios.com/gnetwork/bnext.com.tw/bnext.com.tw-1796977352.587929.mp4?verify=1797557657-skbEx7iEMXpZYVtk4DBWum9TZVNGiAE%2FaiwC8ZsA7wA%3D"> <source src="https://gnetwork.b-cdn.net/studio_backend/bnext.com.tw/bnext.com.tw-1796977352.587929.mp4?token=CK0FJFXusBpXUdnsfGGrdLJuj2ZWQMyRfgcAz7-fj4k&#38;expires=1797564857"></video>

即時熱門文章

[1 7-11獲利跟不上營收⋯力推「1個加盟主吃2～3家店」，統一超打什麼算盤？](https://www.bnext.com.tw/article/93531/uni-president-retail-7-eleven-franchise-ai-strategy) [2 統一接手家樂福3年，今年已賺近8億！為何下一步更看好超市生意？](https://www.bnext.com.tw/article/93488/wanjiafu-lejiakang-supermarket-loss-uni-president) [3 群創賣廠利益是本業3倍！董座卻說暫時不賣了，「騰籠換鳥」是哪招？](https://www.bnext.com.tw/article/93492/innolux-3481-factory-sale-profit-foplp) [4 國泰CUBE卡2027權益｜全聯、7-11改方案，想拿回饋怎麼刷？懶人包一次看](https://www.bnext.com.tw/article/93530/cathay-cube-card-2027-h1-benefits) [5 不只是問答！Google發布全新Gemini Agent，自動幫你打電話、比價與整理行程](https://www.bnext.com.tw/article/93502/google-gemini-agent-proactive-assistant) [6 友達半年賣廠763億元！純面板營收占比更要降至3成，彭双浪看見什麼危機？](https://www.bnext.com.tw/article/93506/auo-2409-factory-sale-panel-transformation)

![串聯資金與市場，中華電信 5G 加速器助攻新創突破成長瓶頸](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-d99037eb05f94445.jpg?w=900&output=webp)

2026.12.08 | [創新創業](https://www.bnext.com.tw/categories/entrepreneurship)

串聯資金與市場，中華電信 5G 加速器助攻新創突破成長瓶頸

第八屆中華電信 5G 加速器 Demo Day 登場，邀請本屆 6 家團隊分享創新成果，展現如何結合中華電信資源，拓展應用場景及市場商機。

---

分享

第八屆中華電信 5G 加速器 Demo Day 於日前盛大登場，本次活動以「海地星空 X 智能引擎」及「健康未來 X 娛樂新視界」為主軸，邀集六家新創團隊發表創新成果，涵蓋海地星空、智慧製造、智慧醫療及數位娛樂等領域，展現新創團隊運用 AI 與數位科技，解決不同產業場域的痛點，並將技術創新轉化為具市場價值的解決方案。

除了提供新創展示創新成果的舞台，中華電信也特別邀請創投夥伴參與本次 Demo Day，期盼結合創投的資金挹注及中華電信的商業資源，協助新創加速技術商品化與市場拓展。

中華電信行政長暨執行副總經理陳元凱於開場致詞時指出，中華電信很早就觀察到台灣雖擁有完善的通訊網路及資料中心等基礎建設，卻缺乏驅動創新應用發展的力量，因此於 2018 年成立台灣首個由電信業者發起的 CVC 加速器，迄今已累積輔導超過 80 家優質新創團隊。為了讓一屆比一屆更好，今年更增設「AI 特別獎」與「海地星空特別獎」，鼓勵新創投入 AI 應用及次世代通訊網路創新，進一步帶動台灣產業發展。

![中華電信-2](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-f8291230bb66ee69.jpg?w=2000&output=webp)

中華電信行政長暨執行副總經理陳元凱指出，中華電信今年更增設「AI 特別獎」與「海地星空特別獎」，鼓勵新創投入 AI 應用及次世代通訊網路創新。

圖／ 中華電信

## 海地星空X智能引擎：串聯海纜、光纖與衛星，驅動跨產業智慧應用

活動緊接著進入上半場「海地星空 x 智能引擎」議程，由立創光電、熙琈未來及睿思智慧三家新創，分別從衛星通訊、船舶智慧航行及企業流程自動化等場景切入，分享如何借助中華電信的通訊基礎建設及技術資源，突破既有產業限制，探索更多市場商機。

立創光電從衛星太陽能模組的設計與生產切入，並導入 AI 數位孿生技術，推出 One Click 全自動全檢平台，將原本需要 2 小時的檢測作業縮短至 6 分鐘。近年更發展 AIoT⁺ 平台，結合中華電信海地星空網路，讓船舶、礦場等不易聯網的場域，也能實現設備遠端監測、即時告警及智慧管理，藉此開創第二條成長曲線。

立創光電總經理程子桓表示，透過中華電信 5G 加速器輔導，團隊得以重新檢視業務發展方向，聚焦衛星、檢測等核心優勢，同時借助中華電信的衛星通訊資源，加速中高軌衛星直連應用的驗證，突破新創難以獨力完成跨場域驗證的瓶頸。

熙琈未來則將 AI 技術導入海洋場域，並推出 AQVARIX 船舶智慧航行輔助系統，整合雷達、攝影機及測深儀等既有設備的資訊，透過 AI 分析提供即時預警、主動防碰及航線修正功能。其中，系統內建的 MADIS 海洋數據模組，可蒐集風浪、海流及水深等資訊，為船長提供航行預警，同時累積可供授權的海洋數據，創造更多應用價值。

舉例來說，MADIS 海洋數據結合中華電信衛星通訊技術，便有機會應用於海上救援。熙琈未來執行長賴彥志說明，透過雙方合作，未來若發生海事事故，將可即時掌握人員落海位置及漂流動向，協助岸上救援單位迅速展開搜救行動，讓熙琈未來的服務從事故預防延伸至緊急救援。

睿思智慧則聚焦企業 AI 應用，過去企業想要透過 AI 實現工作流程自動化，不僅需要投入大量時間進行需求訪談及系統開發，也仰賴工程師與 AI 專家的協作，一旦業務需求改變，既有流程也不易調整。

為此，睿思智慧推出 NeuroSME Private Hub 平台，「使用者只需描述意圖，系統便能自動挑選、組合 AI Agent，生成工作流程，並支援地端部署、權限控管及人工審核機制。」睿思智慧執行長陳益祥表示，目前已累積超過 50 家組織或企業的導入經驗，例如，協助內政部進行人民團體申請案件的審查、工學社整合跨國營運資訊等，讓 AI 深入不同業務環節，提升作業與管理效率。

![中華電信-3](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-0b9ec470ab5df59f.jpg?w=2000&output=webp)

第八屆中華電信 5G 加速器 Demo Day 邀集六家新創團隊發表創新成果，涵蓋海地星空、智慧製造、智慧醫療及數位娛樂等領域。

圖／ 中華電信

## 健康未來 X 娛樂新視界：從精準醫療到智慧影音，創造 AI 應用新價值

下半場「健康未來 X 娛樂新視界」議程，則聚焦 AI 技術如何改善健康照護、提升醫療品質及創新數位娛樂體驗，由芮思維智生醫、精準智能生技及絕好聲創三家新創，分享各自在第一線觀察到的產業痛點，以及如何透過技術創新回應市場需求。

精準智能生技自行開發的 ECG-AI 心電圖 AI 雲端服務平台，透過 AI 演算法分析數據並自動生成報告，不僅將原本需要 40 分鐘的分析作業縮短至 4 分鐘，也降低人為判讀出錯的風險。目前可自動偵測心律不整、心肌梗塞等約 20 種常見心血管疾病及異常，有效減輕醫療人員負擔，提升臨床診斷效率。

精準智能生技營運長林麗郁期盼，未來能透過 5G 加速器深化與中華電信的合作，例如整合相關硬體設備，讓 AI 分析服務融入醫院既有作業流程，或結合中華電信遠距醫療平台，讓醫師能遠端掌握偏鄉民眾的心電圖資訊，提供診療服務，減少長輩往返醫院的奔波，提升偏鄉醫療可近性。

同樣聚焦於智慧醫療的芮思維智生醫，則從傳統呼吸照護的痛點出發，開發出 Respioneer 多模態呼吸監測裝置，可以 24 小時連續蒐集呼吸頻率、深度、呼吸音、血氧及姿勢等資訊，再透過 RespiroCore 智慧呼吸照護平台進行 AI 分析與異常預警，使醫療人員能夠及早介入、減輕照護負擔，或精準調控氧氣供給，提升治療效果。

芮思維智生醫執行長郭水泉指出，最初考量到 5G 技術的應用，而申請加入加速器，但在入選後，透過加速器內外部導師的輔導，發現與中華電信在商業模式及技術整合上，還有更多合作可能，期待未來在完成臨床驗證、累積更多數據後，可以進一步深化與中華電信的合作。

絕好聲創則看準企業對影音內容的需求正快速成長，推出整合式 AI 影音生成平台，將腳本撰寫、配音、影片生成、字幕製作到內容發布等流程自動化。企業只需上傳簡報、照片或文章，便能快速生成影片且支援多國語言，可應用於行銷、教育訓練等場景。此外，絕好聲創也透過 MCP 及 API 服務，將 AI 聲音技術延伸至智慧硬體及機器人等應用。

絕好聲創執行長晁旭光表示，經由與加入加速器後的交流及討論，發掘了許多潛在合作機會，例如：將 AI 影音生成服務導入中華電信集團旗下不同公司及服務平台，或透過 API 串接、地端部署等方式，提供 AI 聲音技術給中華電信企業客戶使用，期待未來這些合作構想能轉化為實際應用。

回顧過去 8 年，中華電信 5G 加速器始終秉持「以大帶小」的理念，整合技術、實證場域、資金媒合及商務資源，協助新創團隊加速拓展市場。未來也將持續深化集團資源與新創能量的鏈結，從單向賦能走向雙向共創，與新創攜手探索更多創新應用及商業模式，共同為台灣產業發展注入新動能。

![中華電信-4](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/img-mcp-9324fa7830ea86e2.jpg?w=2000&output=webp)

中華電信特別邀請創投夥伴參與本次 Demo Day，期盼結合創投的資金挹注及中華電信的商業資源，協助新創加速技術商品化與市場拓展。

圖／ 中華電信

即時熱門文章

[1 7-11獲利跟不上營收⋯力推「1個加盟主吃2～3家店」，統一超打什麼算盤？](https://www.bnext.com.tw/article/93531/uni-president-retail-7-eleven-franchise-ai-strategy) [2 統一接手家樂福3年，今年已賺近8億！為何下一步更看好超市生意？](https://www.bnext.com.tw/article/93488/wanjiafu-lejiakang-supermarket-loss-uni-president) [3 群創賣廠利益是本業3倍！董座卻說暫時不賣了，「騰籠換鳥」是哪招？](https://www.bnext.com.tw/article/93492/innolux-3481-factory-sale-profit-foplp) [4 國泰CUBE卡2027權益｜全聯、7-11改方案，想拿回饋怎麼刷？懶人包一次看](https://www.bnext.com.tw/article/93530/cathay-cube-card-2027-h1-benefits) [5 不只是問答！Google發布全新Gemini Agent，自動幫你打電話、比價與整理行程](https://www.bnext.com.tw/article/93502/google-gemini-agent-proactive-assistant) [6 友達半年賣廠763億元！純面板營收占比更要降至3成，彭双浪看見什麼危機？](https://www.bnext.com.tw/article/93506/auo-2409-factory-sale-panel-transformation)

[![造王者](https://image-cdn.learnin.tw/bnextmedia/image/album/2026-11/djap-1795674149.jpg?w=600&output=webp)](https://www.bnext.com.tw/magazine/view/130321)