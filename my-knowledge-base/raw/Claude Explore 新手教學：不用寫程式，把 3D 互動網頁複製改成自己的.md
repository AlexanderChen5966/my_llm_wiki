---
title: "Claude Explore 新手教學：不用寫程式，把 3D 互動網頁複製改成自己的"
source: "https://gwarket.com/articles/claude-explore/"
author:
  - "[[Aaron Huang]]"
published: 2026-12-10
created: 2026-12-16
description: "Claude Explore 是 Claude 2026-12-09 推出的作品展示頁。我們點開 12 個互動作品（含會拆成立體的登山地圖、3D 街景），實測按「建立您自己的版本」複製、用一句中文請 Claude 改成自己的，附各方案能做到哪和用之前要檢查的事。"
tags:
  - "clippings"
status: "inbox"
---
你打開 Claude，發現左側欄多了一個「探索」。點進去是一整頁會動的作品：按一下就拆成立體的登山地圖、3D 的舊金山纜車、數字會長成大樓的試算表、會打開的立體生日卡。你想知道這些是誰做的、自己不會寫程式能不能也弄一個，還有要不要為了它多付錢。

Claude Explore 是 Claude 在 2026-12-09 推出的 artifact 展示頁，目前是 beta，網頁版和桌面版才有，手機 app 沒有。它有兩塊：Anthropic 挑過的公開精選，誰都能看；公司內部頁，只有 Team 和 Enterprise 方案有。這些作品都是 artifact，也就是請 Claude 用對話做出來的互動網頁。看到喜歡的，按「建立您自己的版本」就會複製一份到你的帳號，再用中文請 Claude 改成你要的樣子，不用寫程式，免費版也能做。想讓陌生人看到你的作品，個人方案只有 Ultra 能把個人檔案設成公開；公開精選本身則由 Anthropic 挑選。 [Claude 公告](https://claude.com/resources/articles/explore-artifacts) 、 [使用 Explore 說明](https://support.claude.com/en/articles/18944521-use-explore-to-find-and-make-your-own-artifacts)

資料截至 2026-12-10，下面的畫面是我們用 Max 方案帳號在台灣實際操作的結果。如果你要找的是 Claude Code 裡幫忙讀程式碼的 Explore subagent，那是另一個東西，放在最後的常見問題。

## Claude Explore 裡有什麼

artifact 是你請 Claude 做出來的互動頁面、小工具或文件，平常只存在你自己的對話裡。Explore 把別人做好、願意分享的 artifact 集中在一頁，讓你不用從空白的對話框開始想。

- **公開精選** ：beta 期間由 Anthropic 一個個挑選，先放員工和受邀創作者的作品。沒登入也能看，網址是 `claude.ai/explore`，登入後在左側欄點「探索」。 [Claude 公告](https://claude.com/resources/articles/explore-artifacts) 、 [使用 Explore 說明](https://support.claude.com/en/articles/18944521-use-explore-to-find-and-make-your-own-artifacts)
- **公司內部頁** ：同事分享給全公司、群組或用連結分享的 artifact，依擁有者的設定出現在這裡，只有同公司的人看得到；作者也能在「Share」自己開關「Show on Explore」。Team 方案預設開啟，而且預設是全部出現，Enterprise 要由擁有者打開。 [管理 Explore 說明](https://support.claude.com/en/articles/18944548-manage-explore-on-team-and-enterprise-plans)
- **個人檔案** ：創作者的公開頁，展示他的作品。作品放進個人檔案不等於進公開精選，beta 期間精選一律由 Anthropic 挑，個人檔案裡的作品只是有機會被選上。 [使用 Explore 說明](https://support.claude.com/en/articles/18944521-use-explore-to-find-and-make-your-own-artifacts)

例如，你負責整理部門每個月的收支，月會上要給主管看。與其自己描述「我想要一個會動的收支圖」，不如先在 Explore 找一個長得接近的作品，複製下來，再請 Claude 換成你們部門的項目。這篇後面就用這個情況實際走一遍。

## 會動的作品：點開就能玩

讀再多不如自己點一次。2026-12-10 公開精選裡有 20 個作品，我們全部看過，挑出效果最特別的 12 個分成兩組。下面的連結會直接打開作品本身，不用先裝什麼。

![Claude Explore 公開精選裡會動的作品：Exploded View 按一下地圖拆成立體等高線、San Francisco Cable Cars in 3D 拖曳看 3D 街景分 8 站導覽、Kerr Black Hole 會旋轉的黑洞、Deep Time 雨水河流岩層即時模擬、Koi Pond in the Rain 下著雨的錦鯉池、The Grand Markup 夜裡一整棟公寓的剖面](https://gwarket.com/content/images/articles/claude-explore/claude-explore-gallery-3d-zh.png)

Claude Explore 公開精選裡會動的作品：Exploded View 按一下地圖拆成立體等高線、San Francisco Cable Cars in 3D 拖曳看 3D 街景分 8 站導覽、Kerr Black Hole 會旋轉的黑洞、Deep Time 雨水河流岩層即時模擬、Koi Pond in the Rain 下著雨的錦鯉池、The Grand Markup 夜裡一整棟公寓的剖面

| 作品 | 點開後可以怎麼玩 |
| --- | --- |
| [Exploded View](https://claude.ai/artifact/CBxLSFEFnojedyQW5L458v) | 一張登山路線的平面地圖，按下方「Take it apart」就拆成一層層立體等高線，可以拖曳轉動 |
| [San Francisco Cable Cars in 3D](https://claude.ai/artifact/EK419Htg3LQpG5iAgeusoR) | 3D 的舊金山街景，拖曳換角度，分 8 站講纜車怎麼動 |
| [Kerr Black Hole](https://claude.ai/artifact/TB7hdJp5NKHBG3hfWLGetB) | 一個會旋轉的黑洞，畫面上每一點都是沿著黑洞重力倒推回去的光線 |
| [Deep Time](https://claude.ai/artifact/SpmmXzh6hLTm9xt6kUgeeh) | 一塊地形即時模擬雨水、河流和岩層，點一下地面就會下雨 |
| [Koi Pond in the Rain](https://claude.ai/artifact/59URTeykCLz2iKzs26uR2L) | 下著雨的錦鯉池，有睡蓮和錦鯉 |
| [The Grand Markup](https://claude.ai/artifact/WgPzNowvy1DGy3jeXhzNMD) | 夜裡一整棟公寓的剖面，每個房間的擺設都畫出來了 |

## 拿來用、拿來玩的作品

另一組比較接近日常會用到的東西：報表、卡片、貼紙、小遊戲。

![Claude Explore 公開精選裡拿來用、拿來玩的作品：Sheet City 試算表的數字長成大樓、Signable E-Card 立體生日卡、Sticker Pack 像素貼紙、Six Apps, One Cube 每一面都是小程式的魔術方塊、Dustline Rally 像素風拉力賽車、Living Cutaways 15 個建築和機器的剖面](https://gwarket.com/content/images/articles/claude-explore/claude-explore-gallery-use-zh.png)

Claude Explore 公開精選裡拿來用、拿來玩的作品：Sheet City 試算表的數字長成大樓、Signable E-Card 立體生日卡、Sticker Pack 像素貼紙、Six Apps, One Cube 每一面都是小程式的魔術方塊、Dustline Rally 像素風拉力賽車、Living Cutaways 15 個建築和機器的剖面

| 作品 | 點開會看到什麼 | 適合拿來改成 |
| --- | --- | --- |
| [Sheet City](https://claude.ai/artifact/VZ6Un8f7RzJArq7wqMrE72) | 一張真的能輸入數字的試算表，數字會長成一棟棟大樓 | 月會收支、業績這類要給主管一眼看懂的數字 |
| [Signable E-Card](https://claude.ai/artifact/LtfjLCCNdyZCXapJaUf131) | 一張立體生日卡，按「Open the card」會打開；要大家一起簽名，得先複製成自己的版本 | 同事生日、歡送、慶功 |
| [Sticker Pack](https://claude.ai/artifact/1xVGyvoE7LC9N3m1VGaUF4) | 一組像素貼紙，撕下來貼到右邊的格子上 | 班級、社團的打卡板或心情板 |
| [Six Apps, One Cube](https://claude.ai/artifact/287yYEVG3FekMqofmJkUki) | 一顆魔術方塊，每一面都是一個小程式，可以在上面打字，也能拖曳轉動 | 想看 artifact 能把幾個小工具塞進同一頁 |
| [Dustline Rally](https://claude.ai/artifact/LBxDPoTQBmTgztAWUWUQBp) | 像素風的拉力賽車，7 個國家、21 個賽段、6 台車 | 自己的小遊戲 |
| [Living Cutaways](https://claude.ai/artifact/5RZXVxgjK2FK4gPWy7R3FH) | 15 個建築和機器的剖面圖，可以放大、點一個人跟著他走 | 公司導覽、流程說明這類要一層層看的圖 |
| **怎麼選** | 想改成工作用的，從 Sheet City 開始 | 想先玩，從上一組的 Exploded View 開始 |

看完會覺得這些很難做，但你不用從零開始。看到喜歡的，按「建立您自己的版本」複製一份，再用一句中文跟 Claude 說要改哪裡。我們實際用 Sheet City 試過，不到半分鐘就改好，做法在後面的「實測：請 Claude 把副本的項目名稱改成中文」。

在公開精選裡直接看別人的作品時，不能叫 Claude 修改，也不能存檔。要改，一定要先複製一份到自己的帳號。

## 實測：按一下就變立體的 Exploded View

我們點開 Exploded View，一開始是一張平面的登山路線圖，右邊有距離、爬升、時間和一條日照滑桿。按下方的「Take it apart」，地圖就拆成一層層立體等高線，旁邊的資訊卡也跟著浮起來，按「Put it back together」再合回去。

![Exploded View 按下「Take it apart」前後：左邊是平面的登山路線地圖和距離 4.6 km、爬升 1 120 m、時間 3 h 45 min 資訊卡，右邊拆成一層層立體等高線](https://gwarket.com/content/images/articles/claude-explore/claude-explore-exploded-before-after-zh.png)

Exploded View 按下「Take it apart」前後：左邊是平面的登山路線地圖和距離 4.6 km、爬升 1 120 m、時間 3 h 45 min 資訊卡，右邊拆成一層層立體等高線

這種「按一下換個角度看」的效果，換到工作上就是同一份資料用兩種方式呈現。例如月會報表平常是表格，按一下變成長條圖，主管要看細節再切回來。

我們照這個效果做了一個小示範，放在下面：按「變立體」，6 個月的收入和支出長條圖會站起來，可以用滑鼠或手指拖著轉，表格裡的數字也能改。示範最下面那段話，我們 12 月 10 日原封不動貼進 claude.ai 的新對話。Claude 大約一、兩分鐘就做出一個能切換立體、能拖曳轉動的收支圖 artifact，配色和版面跟我們的不一樣，還多了總收入、儲蓄率等幾張小卡。

```
動手試：按一下，把月報表變立體（這個示範需要開啟 JavaScript）
```

### 動手試：按一下，把月報表變立體

這是我們照 Exploded View 的效果做的小示範。下面是一個部門 6 個月的收入和支出（單位：萬元），按「變立體」看看，也可以改數字。

收入支出

1 月

52

38

2 月

48

41

3 月

61

44

4 月

57

49

5 月

66

47

6 月

72

50

按「變立體」，長條圖會站起來。

改數字看看

| 項目 | 1 月 | 2 月 | 3 月 | 4 月 | 5 月 | 6 月 |
| --- | --- | --- | --- | --- | --- | --- |
| 收入 |  |  |  |  |  |  |
| 支出 |  |  |  |  |  |  |

#### 想做自己的版本，把這段貼給 Claude

在 claude.ai 開一個新對話貼上這段，Claude 會做出一個類似的 artifact（我們測的時候配色和版面跟這裡不一樣）。做好後在同一個對話裡直接說要改哪些項目就行。

> 幫我做一個 artifact：上面是可以輸入 6 個月收入和支出的表格，下面是長條圖。加一個按鈕，按下去長條圖會變成可以用滑鼠拖曳旋轉的立體長條圖，再按一次變回平面。介面用繁體中文。

## 作品頁的「翻譯成中文(台灣)」按鈕：會變簡體字

作品頁右上角的工具列有一個「翻譯成中文(台灣)」按鈕，是 claude.ai 自己的按鈕，不是瀏覽器的翻譯。我們在 Exploded View 按下去，畫面上大部分英文換成了中文，但出現的是簡體字，而且有幾處翻錯：山頂（Summit）變成「峰会」、分鐘（min）變成「最小」、航點 A 變成「一种」。按右上角「顯示原文」就切回英文。

![Exploded View 按「翻譯成中文(台灣)」之後的畫面：資訊卡顯示旅游策划师、公里、最小、冬季、夏季，航點顯示查曼娜卢内亚、福克拉奈拉、雷尔苏尔、皮兹卢内亚，山頂高度標成峰会，航點 A 標成一种](https://gwarket.com/content/images/articles/claude-explore/claude-explore-translate-zh-tw-result-zh.png)

Exploded View 按「翻譯成中文(台灣)」之後的畫面：資訊卡顯示旅游策划师、公里、最小、冬季、夏季，航點顯示查曼娜卢内亚、福克拉奈拉、雷尔苏尔、皮兹卢内亚，山頂高度標成峰会，航點 A 標成一种

想看懂一個作品在做什麼，這個按鈕夠用。如果要拿作品來改成自己的版本，不要靠這個按鈕，複製之後直接請 Claude 把文字改成繁體中文，結果會比較準。

## 怎麼把別人的 artifact 複製成自己的

在作品卡片上按「建立您自己的版本」（英文介面叫 Make your own），會先跳出這個確認視窗，提醒你「使用您的副本前，請先確認您信任此成品」，並寫明副本會連結回原作品。按下確認，作品就複製到你的帳號裡。

![Claude Explore 建立個人副本的確認視窗：要建立「Sheet City」的個人副本嗎？使用您的副本前，請先確認您信任此成品。原作者 @felix，副本會連結回原始 Artifact，按鈕為「取消」與「建立您自己的版本」](https://gwarket.com/content/images/articles/claude-explore/claude-explore-make-your-own-confirm-zh.png)

Claude Explore 建立個人副本的確認視窗：要建立「Sheet City」的個人副本嗎？使用您的副本前，請先確認您信任此成品。原作者 @felix，副本會連結回原始 Artifact，按鈕為「取消」與「建立您自己的版本」

我們挑了公開精選裡的「Sheet City」：一張真的可以輸入數字的試算表，數字會長成一棟棟大樓，左邊的項目名稱是 Income、Costs、Staff、Rent 這些收支項目，剛好接近月會報表的情況。實際步驟如下。

**第 1 步：在作品上按「建立您自己的版本」。** 精選作品的卡片上有「開啟」和「建立您自己的版本」兩個按鈕，要找的是後面那個。

**第 2 步：確認你信任這個作品。** 確認視窗裡寫著原作者，按「建立您自己的版本」繼續，按「取消」就什麼都不會發生。

**第 3 步：副本出現在你的帳號裡。** 按下去後，頁面換成「Sheet City (Copy)」，右下角提示「您目前正在檢視您的副本」，左側欄的最近項目也多了這一筆。打開分享視窗，權限是「僅限您」，別人看不到。

**第 4 步：按右上角「對話」，請 Claude 改。** 旁邊會開一個對話框，跟平常聊天一樣打字就好。

## 實測：請 Claude 把副本的項目名稱改成中文

我們在副本的對話框請 Claude 把左邊四個英文項目名稱改成中文，不到半分鐘就改好，變成收入、支出、人事、房租。

![請 Claude 修改後的 Sheet City 副本：左側項目名稱變成收入、支出、人事、房租，中文字用系統字型顯示，其他英文項目名稱維持原樣](https://gwarket.com/content/images/articles/claude-explore/claude-explore-copy-edited-zh.png)

請 Claude 修改後的 Sheet City 副本：左側項目名稱變成收入、支出、人事、房租，中文字用系統字型顯示，其他英文項目名稱維持原樣

我們輸入的是這一句：

```
把左側列名改成繁體中文（Income→收入、Costs→支出、Staff→人事、Rent→房租），其他不變。
```

Claude 的回覆說四個名稱已換、數字和公式沒動，還主動提了兩件事：第 14 列的「Rent per month」不在指定的四個裡，所以保留英文；這頁用的字型多半不含中文字，這四個中文字會改用系統字型顯示，看起來會跟英文字有點不一樣。實際畫面也是這樣。

換成你的月會報表，下一句可以是「把左邊的項目換成我們部門的六個收支項目，數字先填 0」。要給主管看之前，記得把對話裡提到的英文殘留和字型問題一起處理掉。做好的 artifact 也可以裝成電腦上的小程式來用，權限怎麼給可以看 [Claude Install as app 的三層權限說明](https://gwarket.com/articles/claude-install-as-app/) 。

## 各方案在 Claude Explore 能做到哪

| 你的情況 | 看公開精選 | 複製成自己的版本 | 公開展示自己的作品 | 公司內部頁 |
| --- | --- | --- | --- | --- |
| 沒有 Claude 帳號 | 可以，但不能叫 Claude 修改、看不到作品存的資料 | 不行，要先註冊 | 不行 | 沒有 |
| Free | 可以 | 可以 | 不行，新做的 artifact 也不能用連結分享，只能自己看 | 沒有 |
| Pro、Max | 可以 | 可以 | 不行，個人檔案不能公開，只能傳連結或用 email 邀請（我們用 Max 確認過） | 沒有 |
| Ultra | 可以 | 可以 | 可以放在公開的個人檔案；要先選使用者名稱，名稱之後不能改。進不進公開精選由 Anthropic 決定 | 沒有 |
| Team | 要看擁有者有沒有開放公開精選 | 可以，但要有建立 artifact 的權限 | 不行，Team 的個人檔案不能公開 | 預設開啟 |
| Enterprise | 同 Team | 同 Team | 不行 | 預設關閉，擁有者打開才有 |
| **怎麼選** | 只想找點子、複製來改：現在的方案就夠，不用升級 |  | 想要一個陌生人看得到的作品頁才需要 Ultra | 想在公司內部互相分享工具：Team 或 Enterprise |

表格裡的方案規則來自 [公告](https://claude.com/resources/articles/explore-artifacts) 、 [使用說明](https://support.claude.com/en/articles/18944521-use-explore-to-find-and-make-your-own-artifacts) 與 [分享說明](https://support.claude.com/en/articles/9547008-share-artifacts) 。各方案每月多少錢、用量差多少，可以看 [ChatGPT、Claude、Gemini 訂閱比較](https://gwarket.com/articles/ai-subscription-comparison/) ；還在用免費版的話， [Claude 免費版限制對照表](https://gwarket.com/articles/claude-free-plan-limits/) 列了哪些功能要升級才有。

地區方面，公開精選和公開個人檔案在歐盟與英國不開放，其他地區說明頁只寫在部分地區會受限或不開放，沒有列國家清單。我們 2026-12-10 在台灣用 Max 帳號登入，公開精選可以正常瀏覽。 [Claude 公告](https://claude.com/resources/articles/explore-artifacts) 、 [使用 Explore 說明](https://support.claude.com/en/articles/18944521-use-explore-to-find-and-make-your-own-artifacts)

## 複製之後，哪些東西不會跟過來

副本是原作品檔案的一份私人複本，但不是全部都會帶過來： [使用 Explore 說明](https://support.claude.com/en/articles/18944521-use-explore-to-find-and-make-your-own-artifacts)

- **作品裡存的資料** ：從公開精選複製的，不會帶原作品存的資料；只有從自己公司內部頁複製，才會帶你本來就看得到的那些。
- **留言** ：不會複製。
- **某些類型的作品** ：Claude 另外有 Docs、Sheets、Whiteboards、Data、Motion 這幾種特殊的 artifact 類型，它們只能在同一個公司帳號裡複製，從公開精選或別的組織都不能複製。Sheet City 是一般的互動網頁，不屬於這幾類，我們複製時沒有遇到這個限制。
- **原作品的功能** ：在公開精選頁上直接看別人的作品時，不能叫 Claude、不能用連接的服務、不能下載、不能存檔或留言。要真的用，就要先複製一份。

例如，你在公司內部頁看到同事做的報銷整理工具，複製時會帶著你本來就看得到的那份資料；同一個工具如果是從公開精選複製，就是一個空的版本，資料要自己填。

## 用別人的 artifact 之前，先看這兩件事

Explore 上的作品是別人做的，Anthropic 沒有逐一驗證它們會做什麼。在副本裡輸入公司資料或連接 Google Drive、Gmail 這類帳號之前，先確認你信任它。分享說明把別人的 artifact 比成陌生人寄來的檔案，這個比喻很實用。 [使用 Explore 說明](https://support.claude.com/en/articles/18944521-use-explore-to-find-and-make-your-own-artifacts) 、 [分享說明](https://support.claude.com/en/articles/9547008-share-artifacts)

- **它要連什麼** ：作品如果要你連接帳號，先想清楚它為什麼需要。一個收支圖不需要讀你的信箱。
- **它會把資料送去哪** ：拿不準的話，可以在副本的對話裡請 Claude 說明這個 artifact 會連到哪些外部網址，看完再決定要不要放真實數字。

例如，月會報表先用假數字試做，確認畫面沒問題、也沒有要求連接任何帳號，再換成真的金額。

## 想把自己的作品放上 Claude Explore

個人方案只有 Ultra 能把個人檔案設成公開，在自己的檔案頁展示作品；要進公開精選，目前只能等 Anthropic 挑。之後如果從 Ultra 降回 Pro 或 Max，使用者名稱和公開檔案會保留，但不能再新增或更新作品；降到 Free，加進去的作品會從檔案上消失。我們用 Max 帳號點 Explore 右上角的「建立個人資料」，跳出的是升級視窗，標題寫「使用 Ultra 方案建立您的 Claude 個人檔案」，並寫明低於 Ultra 方案的方案不包含此功能。公司方案走的是另一條路，放在本節後半。 [使用 Explore 說明](https://support.claude.com/en/articles/18944521-use-explore-to-find-and-make-your-own-artifacts) 、 [個人檔案說明](https://support.claude.com/en/articles/18519800)

![Max 帳號點「建立個人資料」後出現的視窗：使用 Ultra 方案建立您的 Claude 個人檔案，低於 Ultra 方案的方案不包含此功能，列出每週 10 倍 Pro 使用量、已驗證帳戶不受 5 小時使用量限制，按鈕為「升級至 Ultra 方案」與「暫時不要」](https://gwarket.com/content/images/articles/claude-explore/claude-explore-profile-ultra-zh.png)

Max 帳號點「建立個人資料」後出現的視窗：使用 Ultra 方案建立您的 Claude 個人檔案，低於 Ultra 方案的方案不包含此功能，列出每週 10 倍 Pro 使用量、已驗證帳戶不受 5 小時使用量限制，按鈕為「升級至 Ultra 方案」與「暫時不要」

Max 的 artifact 分享視窗裡也沒有放上 Explore 的選項，一般存取權只有「僅限受邀者」和「知道連結的任何人」。也就是說，Pro 和 Max 想讓別人用你的作品，目前只能把連結傳出去，或用 email 邀請特定的人。

**Team、Enterprise** ：只有分享給整個公司、某個群組或用公開連結的 artifact，才會出現在公司內部頁；分享給群組的只有該群組看得到，只分享給特定同事的不會出現。作者可以在「Share」裡自己打開或關掉「Show on Explore」。要特別注意 Team 方案：擁有者的預設設定是「All artifacts」，你以前分享給全公司的作品會直接出現在 Explore 上，而且不會通知你；作品被設為精選也不會通知。不想被看到，就到那件作品的「Share」把「Show on Explore」關掉。管理者可以把作品移出 Explore 或設為精選，擁有者也能鎖住某件作品，讓作者不能自己再把它放回 Explore。 [管理 Explore 說明](https://support.claude.com/en/articles/18944548-manage-explore-on-team-and-enterprise-plans)

例如，你做好的月會報表如果是在公司的 Team 帳號做的、也分享給了全公司，它會出現在內部頁，別的部門助理就能在內部頁找到它、複製一份改成他們的項目，不用每個人各做一次。

## 常見問題

### Claude Explore 要付費嗎？

看和複製不用另外付費。沒登入也能看公開精選，免費版也能把作品複製成自己的版本再請 Claude 修改，只是免費版新做的 artifact 不能用連結分享給別人。想要公開的個人檔案才需要 Ultra，公司內部頁則是 Team 和 Enterprise 才有。

### 手機 app 可以用 Claude Explore 嗎？

目前不行。Explore 只在網頁版和桌面版提供，手機 app 也不能改 artifact 的分享設定。要用的話，在電腦上開 `claude.ai/explore`。 [使用 Explore 說明](https://support.claude.com/en/articles/18944521-use-explore-to-find-and-make-your-own-artifacts) 、 [分享說明](https://support.claude.com/en/articles/9547008-share-artifacts)

### Explore 上的作品 Google 搜得到嗎？

Anthropic 說明頁寫，他們會要求搜尋引擎不要收錄 claude.ai 上的 Claude 個人檔案和 Explore 作品。想讓更多人看到，要自己把連結分享出去。 [使用 Explore 說明](https://support.claude.com/en/articles/18944521-use-explore-to-find-and-make-your-own-artifacts)

### Claude Explore 和 Claude Code 的 Explore subagent 一樣嗎？

不一樣。那是寫程式工具 Claude Code 裡的內建小幫手（subagent），專門在大型程式專案裡搜尋、讀程式碼，不能用 Edit、Write 這類編輯工具，跟這裡的互動作品無關。subagent 和 Skill、Tool 的差別，可以看 [Claude 如何區分 Prompt、Skill、Tool 與 Subagent](https://gwarket.com/articles/prompt-skill-tool-subagent/) 。它能用哪些工具，寫在 Claude Code 的 subagent 文件裡。 [Claude Code 文件](https://code.claude.com/docs/en/sub-agents)

## 這篇怎麼寫的

團隊實測：2026-12-10，在台灣用 Claude 網頁版（Max 方案，Chrome）瀏覽公開精選的 20 個作品並開啟文中 12 個，在 Exploded View 按了「Take it apart」和「翻譯成中文(台灣)」，在 Signable E-Card 按了「Open the card」；複製「Sheet City」並請 Claude 把項目名稱改成中文，也點了「建立個人資料」和副本的分享選單；另外把文中小示範附的那段提示詞貼進新對話（Opus 5.5），看 Claude 能不能做出會變立體的收支圖。截圖是當天的真實畫面，作品介紹依作品頁上的文字與我們看到的畫面。 官方資料：Claude 的 Explore 公告（2026-12-09）、說明中心的使用 Explore、管理 Explore、分享 artifact、個人檔案四篇，以及 Claude Code 的 subagent 文件，資料截至 2026-12-10。 沒測的：每個作品的所有玩法（例如在生日卡上簽名、賽車遊戲本身）、在副本裡請 Claude 說明會連到哪些外部網址、Ultra 的公開個人檔案、Team 與 Enterprise 的公司內部頁和管理設定、Claude 桌面版、沒登入時的畫面、小示範附的英文版提示詞。Explore 還在 beta，按鈕名稱和方案規則可能會變。