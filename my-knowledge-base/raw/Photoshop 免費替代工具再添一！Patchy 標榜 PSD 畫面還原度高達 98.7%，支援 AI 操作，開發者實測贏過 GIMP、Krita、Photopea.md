---
title: "Photoshop 免費替代工具再添一！Patchy 標榜 PSD 畫面還原度高達 98.7%，支援 AI 操作，開發者實測贏過 GIMP、Krita、Photopea"
source: "https://www.kocpc.com.tw/archives/705116"
author:
  - "[[Rocky]]"
published: 2026-11-30
created: 2026-11-30
description: "現在市面上真的是越來越多 Photoshop 免費替代工具，除了之前我們介紹過的 ImageFlow.dev，最近又發現到這款標榜 PSD 畫面還原度高達 98.7% 的「Patchy」，主打的超高 PSD 相容性，圖層、文字、遮罩、圖層樣式都還能繼續編輯，甚至介面跟快捷鍵也刻意做得跟 Photoshop 很像，用過 Photoshop 的人幾乎不用重新學。更重要的是，它也有提供繁體中文介面，不用擔心看不懂的問題。此外，它還能讓 Claude Code、Codex 這類 AI 助理直接操作 Patchy 修圖。不只是 Mac、Windows、Linux 桌面版，也提供瀏覽器線上版，免安裝直接用（不過功能有閹割）。"
tags:
  - "clippings"
status: "inbox"
---
現在市面上真的是越來越多 Photoshop 免費替代工具，除了之前我們介紹過的 [ImageFlow.dev](https://www.kocpc.com.tw/archives/671577) ，最近又發現到這款標榜 PSD 畫面還原度高達 98.7% 的「Patchy」，主打的超高 PSD 相容性，圖層、文字、遮罩、圖層樣式都還能繼續編輯，甚至介面跟快捷鍵也刻意做得跟 Photoshop 很像，用過 Photoshop 的人幾乎不用重新學。更重要的是，它也有提供繁體中文介面，不用擔心看不懂的問題。

此外，它還能讓 Claude Code、Codex 這類 AI 助理直接操作 Patchy 修圖。不只是 Mac、Windows、Linux 桌面版，也提供瀏覽器線上版，免安裝直接用（不過功能有閹割）。

![Photoshop 免費替代工具再添一！Patchy 標榜 PSD 畫面還原度高達 98.7%，支援 AI 操作，開發者實測贏過 GIMP、Krita、Photopea - 電腦王阿達](https://www.kocpc.com.tw/wp-content/uploads/2026/11/20261130122508_0_09334c.jpg "Photoshop 免費替代工具再添一！Patchy 標榜 PSD 畫面還原度高達 98.7%，支援 AI 操作，開發者實測贏過 GIMP、Krita、Photopea - 電腦王阿達")

## Patchy 免費開源的 Photoshop 替代品，PSD 圖層、文字、智慧物件都能直接編輯，還能讓 AI 幫你操作修圖

Patchy 是開發者 Seth A. Robinson 在 GitHub 上開源的影像編輯器，採用 MIT 授權，永久免費、不用訂閱，支援 Windows 10／11、macOS 12 以上（只支援 Apple 晶片）、Linux，還有免安裝的網頁版。

更新速度也很快，6 月才推出 0.9 版，9 月 27 日推出 1.0 正式版，到 11 月 30 日已經更新到 1.44 版，幾乎每一兩天就有新版本。

功能大致可以分成幾類：

- 分層 Photoshop 檔案：支援 PSD 與 PSB，可以編輯文字、群組、遮罩、剪裁遮色片、混合模式與圖層樣式
- 非破壞性編輯：調整圖層、嵌入與連結的智慧物件、可重新編輯的智慧濾鏡
- 其他軟體的分層檔案：可以匯入 Affinity，開啟 Krita、GIMP、Paint.NET 檔案，也支援 OpenRaster、分層 TIFF 和 Aseprite，圖層都會保留
- 繪圖與修圖：壓力感應筆刷、混色筆刷、修復、仿製、修補、紅眼、移除物件、液化，還有拖一個框就能自動選出物件的「物件選取」
- 文字與向量：直排文字、路徑文字、段落設定、文字變形、鋼筆路徑、形狀圖層、向量遮罩，桌面版還能用 OCR 把圖片裡的文字變成可編輯的文字圖層
- PDF：桌面版可以把 PDF 頁面匯入成可編輯的文字、向量和圖片，也能匯出單頁或多頁 PDF
- 照片與印刷：16 位元與 32 位元（HDR）編輯、Camera Raw、HEIC／HEIF、AVIF、JPEG XL，也能做 CMYK 印刷預覽和匯出
- 像素美術與遊戲素材：在固定調色盤下繪圖、索引色匯出、無縫貼圖、精靈圖表、動態 GIF／WebP／PNG
- 網頁輸出：「轉存為網頁用」可以並排比較 JPEG、WebP、AVIF、PNG 等格式的實際檔案大小

Windows 版還能載入舊版 Photoshop 的.8bf 外掛濾鏡，32 位元和 64 位元外掛都能用。

作者表示，他在 10 月 6 日用自己的 Testy v2 測試，拿開源專案 psd-tools 的 309 個測試檔來開，Patchy 全部都能開，感知渲染相符度為 98.7%，309 個檔案中有 300 個跟 Photoshop 的像素差異在 10% 以內，文字分數則是 97.4%，兩項分數都是六款受測軟體中最高的。

[前往 Patchy](https://github.com/SethRobinson/Patchy)

下圖是 [Patchy 網頁版](https://rtsoft.com/patchy/) 的畫面，雖然瀏覽器打開就能用，但解析度我覺得沒有很好，字看起來都糊糊的且偏小，建議用桌面版比較好：  
![Photoshop 免費替代工具再添一！Patchy 標榜 PSD 畫面還原度高達 98.7%，支援 AI 操作，開發者實測贏過 GIMP、Krita、Photopea - 電腦王阿達](https://www.kocpc.com.tw/wp-content/uploads/2026/11/20261130121332_0_36373e.jpg "Photoshop 免費替代工具再添一！Patchy 標榜 PSD 畫面還原度高達 98.7%，支援 AI 操作，開發者實測贏過 GIMP、Krita、Photopea - 電腦王阿達")

我用的是 Mac 桌面版，預設是英文，可以進到設定介面改成繁體中文，並支援深色和淺色主題：  
![Photoshop 免費替代工具再添一！Patchy 標榜 PSD 畫面還原度高達 98.7%，支援 AI 操作，開發者實測贏過 GIMP、Krita、Photopea - 電腦王阿達](https://www.kocpc.com.tw/wp-content/uploads/2026/11/20261130121449_0_881fb5.jpg "Photoshop 免費替代工具再添一！Patchy 標榜 PSD 畫面還原度高達 98.7%，支援 AI 操作，開發者實測贏過 GIMP、Krita、Photopea - 電腦王阿達")

我拿一個測試用的 PSD 檔來開，左邊是工具列，右邊是顏色、圖層、色版和路徑面板，上方是工具選項列，整體配置跟 Photoshop 幾乎一模一樣：  
![Photoshop 免費替代工具再添一！Patchy 標榜 PSD 畫面還原度高達 98.7%，支援 AI 操作，開發者實測贏過 GIMP、Krita、Photopea - 電腦王阿達](https://www.kocpc.com.tw/wp-content/uploads/2026/11/20261130121611_0_558499.jpg "Photoshop 免費替代工具再添一！Patchy 標榜 PSD 畫面還原度高達 98.7%，支援 AI 操作，開發者實測贏過 GIMP、Krita、Photopea - 電腦王阿達")

圖層面板裡每個圖層都保留下來，也能調整混合模式、不透明度和填滿。按下圖層面板下方的 fx 按鈕，就能叫出斜角和浮雕、筆畫、內陰影、外光暈、陰影等圖層樣式。

過程中我還測試 Photoshop 的快捷鍵，如：移動工具（V）、筆刷工具（B）、文字工具（T）、裁切工具（C），以及橡皮擦（E），Patchy 都完全一樣。

圖層樣式的設定視窗也跟 Photoshop 很像，混合模式、角度、距離、尺寸、輪廓這些參數都有。比較特別的是陰影裡多了一個 Patchy 自己才有的「連續（長陰影）」選項，可以直接做出長陰影效果：  
![Photoshop 免費替代工具再添一！Patchy 標榜 PSD 畫面還原度高達 98.7%，支援 AI 操作，開發者實測贏過 GIMP、Krita、Photopea - 電腦王阿達](https://www.kocpc.com.tw/wp-content/uploads/2026/11/20261130121825_0_5e9d4c.jpg "Photoshop 免費替代工具再添一！Patchy 標榜 PSD 畫面還原度高達 98.7%，支援 AI 操作，開發者實測贏過 GIMP、Krita、Photopea - 電腦王阿達")

我嘗試幫圓形圖層加上陰影，果然套用後圖層底下會多一個「圖層樣式」項目，之後隨時都能點開來改：  

濾鏡選單也蠻豐富的，除了模糊、銳利化、扭曲、雜訊這些基本濾鏡，還有濾鏡收藏館、Camera Raw 濾鏡、液化、透視平面，另外也整合了 G’MIC（將近 400 個濾鏡）和 GEGL（超過 100 個濾鏡）這兩套開源濾鏡庫，不過只有桌面版才有：  
![Photoshop 免費替代工具再添一！Patchy 標榜 PSD 畫面還原度高達 98.7%，支援 AI 操作，開發者實測贏過 GIMP、Krita、Photopea - 電腦王阿達](https://www.kocpc.com.tw/wp-content/uploads/2026/11/20261130122055_0_a083d7.jpg "Photoshop 免費替代工具再添一！Patchy 標榜 PSD 畫面還原度高達 98.7%，支援 AI 操作，開發者實測贏過 GIMP、Krita、Photopea - 電腦王阿達")

G’MIC 濾鏡庫裡分成藝術、黑白、色彩、變形、光線與陰影等十幾個類別，每個濾鏡都能調參數並即時預覽：  
![Photoshop 免費替代工具再添一！Patchy 標榜 PSD 畫面還原度高達 98.7%，支援 AI 操作，開發者實測贏過 GIMP、Krita、Photopea - 電腦王阿達](https://www.kocpc.com.tw/wp-content/uploads/2026/11/20261130122129_0_6875f7.jpg "Photoshop 免費替代工具再添一！Patchy 標榜 PSD 畫面還原度高達 98.7%，支援 AI 操作，開發者實測贏過 GIMP、Krita、Photopea - 電腦王阿達")

再來是 AI 控制。它沒有在介面裡塞一個 AI 輸入框，而是提供一個本機 MCP 連接器，讓 Claude Code、Codex、Cursor 或其他支援 MCP 的 AI 助理，直接操作 Patchy 的修圖工具。

設定方式也不難，在「說明」選單裡點「設定 AI 控制」，按下「複製設定提示」，再貼給你的 AI 助理，它就會自己完成設定：  
![Photoshop 免費替代工具再添一！Patchy 標榜 PSD 畫面還原度高達 98.7%，支援 AI 操作，開發者實測贏過 GIMP、Krita、Photopea - 電腦王阿達](https://www.kocpc.com.tw/wp-content/uploads/2026/11/20261130122220_0_1e0db5.jpg "Photoshop 免費替代工具再添一！Patchy 標榜 PSD 畫面還原度高達 98.7%，支援 AI 操作，開發者實測贏過 GIMP、Krita、Photopea - 電腦王阿達")

設定完成後，視窗下方還有幾個範例提示可以直接複製來試，包括：

- 修正我開啟文件中的臉部
- 在我觀看時建立像素藝術
- 在背景製作圖示
- 將參考影像變成作品
- 從我開啟的文件轉存各種尺寸
- 在背景製作聯繫表
- 檢閱我開啟的文件