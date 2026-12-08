---
title: "在外面用手機安全連回家裡的 Ollama 與 Open WebUI！免申請固定 IP 與開防火牆埠，Tailscale 零設定私有連線實戰教學"
source: "https://www.aiposthub.com/tailscale-remote-access-home-ollama-open-webui-phone-20261202/"
author:
  - "[[Philo]]"
published: 2026-12-02
created: 2026-12-03
description: "在家架好 Ollama 與 Open WebUI 卻只能在客廳用？教你透過免費 Tailscale 私有加密網路，免固定 IP、免開路由器埠，5 步驟讓手機與筆電安全直連家裡本地 AI，再一鍵開啟 HTTPS 語音輸入與 PWA 圖示。"
tags:
  - "clippings"
status: "inbox"
---
週末花了一整個下午，終於把家裡的 RTX 4090 桌機或 Mac Studio 裝好 **Ollama** 與 **Open WebUI** ，還灌好了最新開源大模型與私人知識庫。結果星期一早上搭高鐵南下出差、或是在咖啡廳想整理一份不想上傳到公有雲的機密會議記錄時，打開手機才突然意識到：那個介面漂亮、完全免費又無限制的本地 AI，被關在家裡的 `localhost:3000` 裡動彈不得。

如果你上網搜尋「怎麼從外面連回家裡的本地 AI」，很多舊教學會叫你去申請中華電信固定 IP、買網域設定 DDNS，再進家裡路由器打開 **Port Forwarding（連接埠轉發）** 。千萬別這麼做！對一般台灣家庭與個人開發者來說，把家用電腦的 Port 直接暴露在公網上風險極高——特別是 **Ollama 預設完全沒有密碼驗證機制** ，只要你的 11434 埠被公網掃描機器人抓到，短短幾小時內就會變成陌生人的免費算力提款機，甚至連帶暴露內網其他裝置的安全破口。

這也是為什麼到了 2026 年底，全球本地 AI 玩家幾乎一面倒改用 **Tailscale** 。這套基於現代開源協定 **WireGuard** 打造的點對點加密虛擬內網工具，不需要你動路由器任何一行設定、不需要固定 IP、就算家裡用的是社區網路或第四台大內網（CGNAT）也能直接穿透；個人免費方案就大方提供最多 **100 台裝置** 與 **3 位使用者** ，對台灣個人玩家與小家庭來說完全用不完。

這篇手把手實戰教學，將帶你比較四種常見遠端連回本地 AI 的方案優劣，接著用 5 個零門檻步驟完成「家裡 AI 主機 ＋ 手機 ＋ 外出筆電」的加密連線，更會教你如何用 `tailscale serve` 一鍵掛上免費 HTTPS 憑證（解鎖手機瀏覽器的語音輸入與 PWA App 體驗），以及防止主機睡死與權限隔離的進階避坑心法。

![在外面用手機安全連回家裡的 Ollama 與 Open WebUI！免申請固定 IP 與開防火牆埠，Tailscale 零設定私有連線實戰教學](https://storage.ghost.io/c/5e/61/5e6189f0-c5e0-49a0-97b4-5eddd3f43c77/content/images/2026/12/ai-news-x-30-20261202-b2-cover-25.jpg)

Tailscale Official GitHub 官方視覺與技術參考（來源：https://github.com/tailscale/tailscale）

![](https://www.youtube.com/watch?v=Gys4_I5fvTs)

官方影片參考：How to Set Up Ollama and Open WebUI for Remote Access: Your Personal Assistant on the Go!

## 為什麼千萬別直接開路由器 Port Forwarding？四種遠端連線方案比一比

**本節核心結論：把 Ollama 或 Open WebUI 直接透過路由器 Port Forwarding 暴露在公網，等於把家裡顯卡與私密對話紀錄赤裸裸攤在網路爬蟲面前；Tailscale 則讓你的服務「在公網完全隱形」，只有登入同一帳號的授權裝置才能存取。**

過去網路工程師想連回家裡伺服器，必須搞定三件麻煩事：第一，向 ISP 申請固定 IP 或設定 DDNS 追蹤浮動 IP；第二，登入中華電信小烏龜或自家路由器設定 Port Forwarding；第三，自己用 Nginx 或 Caddy 處理 SSL 憑證與密碼驗證，還得隨時擔心軟體爆出零時差漏洞被駭客入侵。

現代的 **Tailscale** 徹底改變了這個遊戲規則。安裝 Tailscale 後，你的家裡 AI 主機、iPhone、Android 手機與公司筆電會共同組成一個名為 **Tailnet** 的點對點加密私人網路，每台裝置都會分配到一組專屬的虛擬內網 IP（例如 `100.x.y.z`）。所有傳輸的對話與檔案都經過 WireGuard 端對端加密，Tailscale 官方伺服器只負責協助兩台裝置交換公鑰與「打洞（NAT Traversal）」，完全看不到你的對話內容；更重要的是，你的家裡路由器一個 Port 都沒開，外界駭客從公網掃描根本不知道你家裡有跑 AI 服務。

| 遠端連線方案 | 設定難度 | 費用門檻 | 是否需固定 IP／開路由器埠 | 安全性與隱私 | 台灣網路環境相容度 |
| --- | --- | --- | --- | --- | --- |
| **Tailscale（本篇推薦）** | 極低（5 分鐘安裝即用） | 個人版免費（上限 100 台裝置） | **完全不需要** | 極高（公網完全隱形，WireGuard 端對端加密） | 極佳（完美穿透中華浮動 IP、第四台 CGNAT 與 5G） |
| **路由器 Port Forwarding ＋ DDNS** | 中等 | 免費（或買網域費） | 需要開埠，CGNAT 環境無法用 | 低（直接暴露公網，極易遭掃描與濫用） | 普通（社區網路與第四台常被鎖在 CGNAT 後方） |
| **Cloudflare Tunnel** | 中等（需自有網域） | 免費版可用 | 不需要 | 中高（須額外搭配 Zero Trust 驗證，流量經 CF 節點） | 佳（適合需分享給沒裝 App 的外部朋友） |
| **自架原生 WireGuard VPN** | 高（需懂路由與金鑰管理） | 免費 | 至少一端需公網 IP 並開 UDP 埠 | 極高（完全自主掌控） | 普通（家裡無公網 IP 時須另租雲端 VPS 中繼） |

從對照表一目了然：如果你的目標是「讓自己的手機、平板、筆電，或是少數幾位家人安全連回家裡用免費本地 AI」， **Tailscale 幾乎是零缺點的唯一首選** ；只有在你需要把家裡的 AI 網頁公開分享給幾十位不方便安裝 App 的外部客戶時，才需要考慮 Cloudflare Tunnel 搭配登入驗證機制。

## 架設前黃金安全觀念：只暴露 Open WebUI，把 Ollama 鎖在主機內部

**本節核心結論：除非你的手機 App 需要直接呼叫 Ollama API，否則最安全的架構是讓 Ollama 維持只聽 `127.0.0.1`，僅透過 Tailscale 開放設有帳號密碼登入保護的 Open WebUI。**

在開始安裝之前，先建立一個非常重要的資安架構觀念。很多玩家照著網路教學，一上來就把家裡主機的 Ollama 環境變數改成 `OLLAMA_HOST=0.0.0.0:11434`，這會讓區域網路裡的所有裝置（包含家裡的智慧電視、連到客廳 Wi-Fi 的訪客手機）都能直接無密碼呼叫你的 Ollama 甚至刪除你下載好的模型。

最推薦的雙層防護架構如下： - **如果你主要用手機瀏覽器開 Open WebUI 聊天** ：讓 Ollama 繼續安靜地只監聽本機回環位址（`127.0.0.1:11434`，若是 Docker 跑 Open WebUI 則透過 `host.docker.internal` 溝通），只讓 Tailscale 轉發 **Open WebUI（預設 3000 或 8080 埠）** 。這樣一來，不只公網看不到，連家裡同一個 Wi-Fi 下的其他裝置也無法隨意動你的 Ollama，而且每次進 Open WebUI 都還有你設定的帳號密碼把關。 - **如果你同時想讓外出筆電的 VS Code／Cursor，或手機原生 App（如 Enchanted、ChatterUI）直接連 Ollama API** ：這時候才需要將 `OLLAMA_HOST` 綁定到 **主機專屬的 Tailscale IP** （例如 `OLLAMA_HOST=100.64.12.34:11434`），而不是 `0.0.0.0`！這樣就只有同一個 Tailnet 裡的授權裝置能連線，實體區域網路依然碰不到。

## 5 步驟實戰：免開埠讓手機與筆電安全直連家裡 Ollama 與 Open WebUI

**本節核心結論：只要依序完成「註冊 Tailscale → 家裡主機安裝 → 手機安裝登入 → 透過 MagicDNS 連線 → 綁定桌面捷徑」，全程免寫程式碼、免改路由器，10 分鐘內即可上線使用。**

### 步驟一：註冊免費 Tailscale 帳號並確認家裡 Open WebUI 正常運作

先在電腦瀏覽器前往 Tailscale 官網（`tailscale.com`），直接使用你的 Google、GitHub、Microsoft 或 Apple ID 登入註冊即可（建議開啟該帳號的雙重驗證 2FA，因為它就是你私人內網的最高鑰匙）。同時先確認你家裡的電腦打開 `http://localhost:3000`（或你設定的 8080 埠）已經可以順暢與 Open WebUI 對話，並確認 Open WebUI 後台已關閉「允許新用戶自由註冊（Enable New Sign Ups）」，避免日後若分享節點時被陌生人建帳號。

### 步驟二：在家裡的本地 AI 主機安裝 Tailscale

依據你家裡 AI 主機的作業系統進行安裝並登入剛剛的帳號： - **Windows 11** ：直接下載 Tailscale Windows 安裝檔執行，安裝完成後點選右下角系統匣的 Tailscale 圖示並登入。 - **macOS（Mac Studio／MacBook）** ：建議透過官網下載獨立版（Standalone）或 App Store 版本，安裝後於上方選單列登入並允許系統建立 VPN 設定檔。 - **Ubuntu Linux 伺服器** ：打開終端機執行官方一鍵安裝腳本並啟動：

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

終端機會印出一個認證網址，複製到瀏覽器登入授權後，這台主機就正式加入你的私人網路了。你可以在 Tailscale 管理後台（Admin Console）看到這台主機獲得了一組 `100.x.y.z` 的固定虛擬 IP，以及一個好記的機器名稱（例如 `home-ai-pc`）。

### 步驟三：在手機與外出筆電安裝 Tailscale App

到 iPhone 的 App Store 或 Android 的 Google Play 商店搜尋下載官方 **Tailscale** App，登入 **同一個帳號** ，系統會跳出「是否允許新增 VPN 設定」的提示，點選「允許」並把主畫面的開關打開成 **Connected** 狀態。

實務上你可以安心把手機上的 Tailscale 開關長期開著：Tailscale 預設只會攔截發往 `100.x.y.z` 私人網段的流量，你平常滑 Instagram、看 YouTube、上 LINE 或查地圖的網路流量完全不會繞回家裡，既不會拖慢手機網速，也不會明顯增加耗電量。

### 步驟四：關掉手機 Wi-Fi，用 4G／5G 實測連回家裡 Open WebUI

為了驗證是真的「從外部網路連回家」，請先暫時 **關掉手機的 Wi-Fi** ，改用行動網路（4G／5G）。接著打開手機的 Safari 或 Chrome 瀏覽器，在網址列輸入你家主機的 Tailscale IP 加上 Open WebUI 的埠號，例如：

```
http://100.88.12.34:3000
```

或是直接輸入簡短好記的 **MagicDNS** 主機名稱（在 Tailscale 後台 DNS 頁籤預設開啟）：

```
http://home-ai-pc:3000
```

幾秒鐘內，你應該就會在手機螢幕上看到熟悉的 Open WebUI 登入畫面！輸入你的帳號密碼，發送一句「你好，請幫我摘要今日重點」，看著家裡遠在數十公里外的顯卡開始飛速把文字串流回你的手機，整個過程完全免費且百分之百隱私。

### 步驟五：把 Open WebUI 釘選到手機主畫面（PWA 類原生 App 體驗）

每次都要開瀏覽器打網址太麻煩了。Open WebUI 原生支援 **PWA（漸進式網頁應用）** ： - **iPhone（Safari）** ：登入 Open WebUI 後，點擊底部中間的「分享」按鈕 → 選擇「加入主畫面」→ 命名為「我的本地 AI」。 - **Android（Chrome）** ：點擊右上角選單 → 選擇「安裝應用程式」或「加到主畫面」。

完成後，你的手機桌面上就會出現一個專屬圖示，點開後會以全螢幕無網址列的原生 App 樣貌啟動，體驗幾乎跟付費的 ChatGPT 官方 App 一模一樣！

## 進階升級！用 tailscale serve 一鍵開啟免費 HTTPS，解鎖語音輸入與相片辨識

**本節核心結論：現代手機瀏覽器規定非 `https://` 網址禁止呼叫麥克風與部分剪貼簿功能；透過內建的 `tailscale serve --bg 3000`，免買網域就能自動掛上合法 SSL 憑證，瞬間解鎖完整手機功能。**

完成上面 5 步驟後，如果你在手機上點選 Open WebUI 輸入框旁邊的「麥克風（語音輸入）」按鈕，可能會發現瀏覽器跳出錯誤或毫無反應。這不是 Open WebUI 故障，而是 Safari 與 Chrome 為了隱私安全，強制規定只有在 **`https://` 加密網址** 下才允許網頁存取麥克風。

過去要幫家裡內網加上一張合法的綠色鎖頭 SSL 憑證非常折騰，但 Tailscale 已經幫你把這件事濃縮成一行指令。請依序做兩個動作： 1. 登入 Tailscale 網頁管理後台 → 點選上方 **DNS** 頁籤 → 確認已開啟 **MagicDNS** ，並將下方的 **HTTPS Certificates** 開關打開。 2. 回到你家裡跑 Open WebUI 的主機終端機，執行以下這行指令（假設你的 Open WebUI 跑在 `3000` 埠；如果是預設 Docker 映像檔通常是 `3000` 或 `8080`）：

```bash
tailscale serve --bg 3000
```

執行後，Tailscale 會自動向 Let's Encrypt 幫你的私人網域申請一張專屬的免費 HTTPS 憑證，並把背景反向代理轉發設定好，畫面會顯示一組像 `https://home-ai-pc.tail12345.ts.net/` 的加密網址。

現在拿起手機，改用這組 **`https://`** 開頭的新網址登入並重新「加入主畫面」——不僅討厭的「不安全」警告消失了，不用再背 `:3000` 埠號，你還能在開車、散步或通勤時直接按住麥克風用語音跟家裡的本地 AI 對話，甚至直接拍一張紙本文件照片傳給家裡的多模態視覺模型幫你 OCR 整理成表格。

## 台灣網路實戰避坑：主機休眠喚醒、直連延遲檢查與家人共享設定

**本節核心結論：外網連不上家裡本地 AI，九成原因不是 Tailscale 故障，而是家裡電腦自動進入休眠；此外善用「節點分享（Share）」功能就能讓家人共用 AI 卻看不到你家其他電腦。**

實際把這套系統當成日常生產力工具跑上幾週後，台灣用戶最常碰到的四個實務狀況與解法如下：

| 常見實務狀況 | 發生原因 | 最直接的解決方案 |
| --- | --- | --- |
| **出門兩小時後突然連不上 Open WebUI** | 家裡的 Windows 桌機或 Mac 閒置過久自動進入睡眠（Sleep）斷網 | Windows 至電源設定將「睡眠」改為「永不」；Mac 則在「能源」開啟「螢幕關閉時防止自動進入睡眠」，僅關閉顯示器即可 |
| **外出用 5G 連線感覺延遲偏高、回話頓頓的** | 兩端網路皆為嚴格防火牆（Symmetric NAT），流量改走海外 DERP 中繼伺服器 | 在終端機執行 `tailscale status` 查看連線後面顯示 `direct`（點對點直連）還是 `relay`；通常換個基地台或在家用路由器開啟 UPnP 可恢復直連 |
| **想讓另一半或同事用家裡的 AI，但不想給他們我全部帳號權限** | 不該把自己的 Google／Tailscale 主帳號密碼直接交給別人登入 | 讓對方自己免費註冊 Tailscale 帳號，你在後台對 `home-ai-pc` 點選 **Share** 寄出邀請連結，對方就只能連這台機器且無法碰你其他設備 |
| **想在外面筆電的 Cursor／VS Code 呼叫家裡 Ollama 寫程式** | Open WebUI 網址跟 Ollama 原生 API 埠號（11434）不同 | 可將 Ollama 綁定至 Tailscale IP，或另開 `tailscale serve --bg --https=8443 11434`，即可在筆電端安全填入家裡 Ollama API 位址 |

最後補充一個節能與省電的小撇步：很多台灣玩家擔心為了隨時遠端連回家，讓裝著 RTX 4090 或 5090 的主機 24 小時開機太耗電。其實現代顯卡與處理器在「沒有跑模型、單純待機」狀態下，整機功耗往往只有 **40W 到 70W** （Apple Silicon Mac Studio 待機更只有驚人的 **10W 左右** ）。只要確認 Ollama 設定好閒置 5 分鐘自動從顯存卸載模型（預設 `OLLAMA_KEEP_ALIVE=5m`），電腦平常待機時顯卡風扇幾乎是停轉的，一個月待機電費甚至不到你訂閱一個月高階雲端 AI 會員費的零頭，卻能讓你隨時隨地享有完全私密、無字數上限、資料絕不外洩的專屬本地 AI 助理。

## 延伸閱讀

- [跑本地 AI 該準備多少 VRAM？最新大模型顯存計算公式（權重＋KV Cache＋Context 長度）與 8GB 到 48GB 顯卡實戰對照表](https://www.aiposthub.com/local-ai-vram-calculator-kv-cache-context-8gb-48gb-guide-20261202/)
- [Ubuntu Linux vs Windows 11 跑本地 AI 實測門檻對比！顯存佔用、Ollama／vLLM 推論速度與驅動穩定度避坑選系統指南](https://www.aiposthub.com/ubuntu-linux-vs-windows-11-local-ai-vram-vllm-guide-20261201/)
- [二手 RTX 3090／4090 跑本地 AI 滿載過熱降頻怎麼救？顯存（GDDR6X）導熱墊更換、散熱膏重塗與溫度監控避坑指南](https://www.aiposthub.com/used-rtx-3090-4090-local-ai-thermal-pad-repaste-guide-20261202/)

## 常見問題（FAQ）

### Q1：使用 Tailscale 連回家裡的 Ollama，對話內容會被 Tailscale 公司看到嗎？

不會。Tailscale 底層採用開源的 WireGuard 點對點加密協定，你的手機與家裡主機之間的對話、上傳文件與圖片都在兩端裝置直接加密與解密。Tailscale 官方伺服器只負責協助身分驗證與交換加密公鑰（控制平面），完全無法解密你的資料流量。

### Q2：我家裡是租屋處社區網路或第四台寬頻（沒有公網 IP），Tailscale 也能穿透嗎？

完全可以。這正是 Tailscale 最強大的地方——它內建先進的 NAT 穿透（Hole Punching）技術，即使家裡網路被層層包在電信商的 CGNAT 大內網後方、完全無法申請固定 IP 或設定路由器，依然能直接打洞建立加密連線；即便遇到極端嚴格的企業防火牆，也會自動無縫切換至加密中繼節點（DERP）確保不斷線。

### Q3：手機一直開著 Tailscale 會不會拖慢平常上網速度或害手機狂噴電？

不會。除非你主動開啟「Exit Node（出口節點）」功能，否則 Tailscale 預設採用「分離隧道（Split Tunneling）」模式，只有當你存取家裡的 `100.x.y.z` 或 `.ts.net` 網址時流量才會走加密通道。你平常看影片、滑社群與打遊戲的連線依然直接走電信商網路，對網速與電池續航幾乎沒有感覺得出來的影響。

### Q4：Tailscale 免費版有哪些限制？之後會不會突然收費？

Tailscale 的 Personal（個人免費方案）提供最多 3 位使用者、100 台連線裝置、MagicDNS、免費 HTTPS 憑證與基本 ACL 權限管理，對個人玩家、工程師與小家庭來說綽綽有餘。其商業模式是針對企業團隊、SSO 單一登入整合與大型組織權限稽核收費，一般個人遠端連回家用本地 AI 完全不需要付費升級。

### Q5：除了瀏覽器開 Open WebUI，有沒有適合搭配 Tailscale 使用的手機原生 AI App？

有的。如果你偏好原生 App 的流暢介面，iOS 用戶可以下載開源免費的 **Enchanted** 或 **Maid** ，Android 用戶則有 **ChatterUI** 等開源客戶端。只要把家裡主機的 Ollama 綁定在 Tailscale IP（或透過 `tailscale serve` 轉發 11434 埠），在手機 App 設定頁填入該加密網址，就能直接用原生介面順暢呼叫家裡的所有 Ollama 模型。