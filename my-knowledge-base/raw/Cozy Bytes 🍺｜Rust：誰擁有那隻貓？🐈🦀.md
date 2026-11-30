---
title: "Cozy Bytes 🍺｜Rust：誰擁有那隻貓？🐈🦀"
source: "https://codelove.tw/@tony/post/qenRGx"
author:
published:
created: 2026-11-26
description: "Hoi hoi! 😸週五快樂！來學一點點 Rust 吧！😸🍻沒有複雜的架構。沒有巨大的圖表。只有一隻貓、一隻螃蟹，還有一點點所有權。拿杯啤酒吧！🍺---## 🐈 Ownership::這是我的貓！Rust 有三條簡單的所有權規則：- 每個值都有一個擁有者。- 同一時間只..."
tags:
  - "clippings"
status: "inbox"
---
[小編精選 - 技術文章翻譯](https://codelove.tw/@tony) · [11月23日](https://codelove.tw/@tony/post/qenRGx "2026-11-23 08:02:56")

Hoi hoi! 😸

週五快樂！來學一點點 Rust 吧！😸🍻

沒有複雜的架構。沒有巨大的圖表。只有一隻貓、一隻螃蟹，還有一點點所有權。

拿杯啤酒吧！🍺

---

## 🐈 Ownership::這是我的貓！

Rust 有三條簡單的所有權規則：

- 每個值都有一個擁有者。
- 同一時間只能有一個擁有者。
- 當擁有者離開作用域時，這個值會被釋放。

我們來領養一隻貓吧！

```rust
let a = String::from("cat");
let b = a;

println!("{b}");
```

## 📦 Move::等等……我的貓去哪了？！

如果我們再試著使用 `a` 會怎樣？

```rust
println!("{a}"); // ❌ 編譯錯誤！
```

什麼？！我的貓去哪了？！🙀

所有權已經從 `a` 移動到 `b` 了。

抱歉，`a`。那已經不是你的貓了。😿

Rust 記得。Rust 從不遺忘。🦀

> 小提醒：這種行為適用於像 String 這類非 `Copy` 型別。像 `i32` 這種簡單型別會實作 Copy，所以 `let b = a;` 會複製值，而 `a` 之後仍然可以使用。😸

---

## 🤝 Borrowing::我可以摸你的貓嗎？

如果我們只是想借用一個值，而不取得所有權呢？

我們可以使用參考（`&`）。

```rust
let a = String::from("cat");
let b = &a;

println!("{b}");
println!("{a}");
```

哇！兩個都可以！😸

`a` 仍然擁有這個值。`b` 只是借用它而已。

你可以摸我的貓，但不能把牠帶回家。😼

---

## ✏️ MutableBorrowing::貓正在繁殖！

共享參考（`&`）不允許我們修改被借用的 `String`。

但可變參考（`&mut`）可以！

```rust
let mut a = String::from("cat");

let b = &mut a;
b.push_str(" and another cat");

println!("{a}");
```

輸出 👇

```
cat and another cat
```

不妙。

貓正在繁殖。🐈🐈

---

## 🦀 BorrowChecker::一次只能一個人！

多個人可以同時摸同一隻貓。

```rust
let cat = String::from("cat");

let a = &cat;
let b = &cat;

println!("{a} {b}"); // ✅
```

大家都很開心。貓也得到了額外的關注。😸

但如果兩個人想同時幫同一隻貓梳毛呢？

```rust
let mut cat = String::from("cat");

let a = &mut cat;
let b = &mut cat; // ❌ 編譯錯誤！

a.push_str(" is fluffy");
b.push_str(" is SUPER fluffy");
```

Rust：絕對不行。🦀💢

所以規則是：

- `&` —— 很多人都可以借用這隻貓來讀取。
- `&mut` —— 只能有一個人借用這隻貓來修改，而且不能有其他仍在作用中的借用。

想幫貓梳毛？那就等其他人都借完再說！

螃蟹只是想保護我們的貓而已。🐈💚

---

## 🍪 Summary::一次一個小位元組

- `Ownership` -> 這是我的貓。
- `Move` -> 現在是你的貓了。
- `&` -> 你可以摸我的貓。
- `&mut` -> 你可以幫我的貓梳毛，但一次只能一個人。
- `BorrowChecker` -> 保護我們貓咪的暴躁螃蟹。🦀

今天的 Cozy Bytes 就到這裡！

Rust 有時候看起來很可怕，但我們不用一次把所有東西都學完。

一次一個小位元組。😸💚

週五快樂！🍻

---

原文出處： [https://dev.to/\_yourbrainbuffer\_/cozy-bytes-rustwho-owns-the-cat-13ch](https://dev.to/_yourbrainbuffer_/cozy-bytes-rustwho-owns-the-cat-13ch)

---

## 小編精選 - 技術文章翻譯

精選技術文章翻譯，幫助開發者持續吸收新知。

[0留言](https://codelove.tw/@tony/post/qenRGx) [69瀏覽](https://codelove.tw/@tony/post/qenRGx)

---

**共有 0 則留言**

[登入之後發表留言](https://codelove.tw/login?to=http://codelove.tw/@tony/post/qenRGx)

---

> [!secondary] Secondary
> 文字內容提供幾種功能：  
> 1) --- 會變成分隔線（上一行必須是空白）  
> 2) # 會變成一級標題  
> 3) ## 會變成二級標題  
> 4) ### 會變成三級標題  
> 5) \*\*粗體文字\*\*會顯示 **粗體文字**  
> 6) \`\`\`當第一行與最後一行會顯示程式碼  
> 7) 請搜尋 Markdown 語法，了解各種格式

[小編精選 - 技術文章翻譯](https://codelove.tw/@tony)

---

精選技術文章翻譯，幫助開發者持續吸收新知。

熱門文章

---

🔥 [Google Gemini CLI 教學：如何安裝與使用（附圖片）](https://codelove.tw/@tony/post/qvpDJ3)

🔥 [【Claude Code】應加入 Agent 的 20 個 Skills｜skills.sh 活用指南](https://codelove.tw/@tony/post/am270q)

🔥 [🧠 我試用了 100 個 Claude Skills。這些是最好的。](https://codelove.tw/@tony/post/x216vq)

🔥 [GPT-6.2 Astra vs GPT-6 Astra：費率降了，任務結果怎麼取捨？](https://codelove.tw/@boluoji123/post/amZEMq)

🔥 [2026 年程式圈很熱門的 10 個技能](https://codelove.tw/@tony/post/a9yLpa)

##### 🏆 本月排行榜

🥇

[boluoji](https://codelove.tw/@boluoji123)

📝62 💬3 ❤️9

1,759

🥈

[我愛JS](https://codelove.tw/@JsLover0018)

📝4 💬2 ❤️6

181

🥉

[站長阿川](https://codelove.tw/@howtomakeaturn)

📝5 💬3 ❤️3

146

評分標準：發文×10 + 留言×3 + 獲讚×5 + 點讚×1 + 瀏覽數÷10

本數據每小時更新一次

> [!dark] Dark
> [川川電商事務所｜專做電商的工程師團隊。Shopify 客製化・全客製電商 ➡️ 了解更多](https://chuanchuan.tw/)

<iframe sandbox="allow-forms allow-popups allow-popups-to-escape-sandbox allow-same-origin allow-scripts allow-top-navigation-by-user-activation" frameborder="0" src="https://googleads.g.doubleclick.net/pagead/ads?client=ca-pub-1009112352200321&#38;output=html&#38;adk=1812271804&#38;adf=3025194257&#38;abgtt=6&#38;lmt=1795684263&#38;plaf=7%3A2&#38;plat=1%3A16777216%2C3%3A128%2C4%3A128%2C9%3A32%2C16%3A8388608%2C17%3A32%2C24%3A32%2C25%3A32%2C30%3A1081344%2C32%3A32%2C41%3A32%2C42%3A32%2C43%3A32%2C44%3A32&#38;format=0x0&#38;url=https%3A%2F%2Fcodelove.tw%2F%40tony%2Fpost%2FqenRGx&#38;pra=5&#38;aiof=14&#38;asro=0&#38;aimartd=4&#38;aieuf=1&#38;aicrs=1&#38;uach=WyJtYWNPUyIsIjI3LjIuMCIsImFybSIsIiIsIjE1OC4wLjgxMjcuMzciLG51bGwsMCxudWxsLCI2NCIsW1siQ2hyb21pdW0iLCIxNTguMC44MTI3LjM3Il0sWyJOb3QuQS9CcmFuZCIsIjI0LjAuMC4wIl0sWyJHb29nbGUgQ2hyb21lIiwiMTU4LjAuODEyNy4zNyJdXSwwXQ..&#38;dt=1795684262963&#38;bpp=2&#38;bdt=101&#38;idt=46&#38;shv=r20261118&#38;mjsv=m202611110101&#38;ptt=9&#38;saldr=aa&#38;abxe=1&#38;cookie=ID%3Db934e6665c1b4184%3AT%3D1789457068%3ART%3D1795684167%3AS%3DALNI_MY9HFNaAMzOc50bDWLpTMau_opL7w&#38;gpic=UID%3D000015717d63c1dd%3AT%3D1789457068%3ART%3D1795684167%3AS%3DALNI_MZ0CzPil6jV5KhaXFobHcQlbYl26Q&#38;eo_id_str=ID%3Dec30b0affb026999%3AT%3D1789457068%3ART%3D1795684167%3AS%3DAA-AfjZ033CkCoxpw7LBLBwCqnCB&#38;nras=1&#38;correlator=5313076485760&#38;frm=20&#38;pv=2&#38;u_tz=480&#38;u_his=1&#38;u_h=1080&#38;u_w=1920&#38;u_ah=1050&#38;u_aw=1920&#38;u_cd=24&#38;u_sd=1&#38;dmc=32&#38;adx=-12245933&#38;ady=-12245933&#38;biw=1680&#38;bih=913&#38;scr_x=0&#38;scr_y=0&#38;eid=42533294&#38;oid=2&#38;pvsid=1272895397402789&#38;tmod=1643410847&#38;uas=0&#38;nvt=1&#38;fsapi=1&#38;ref=https%3A%2F%2Fcodelove.tw%2F%3Fsort%3Dlatest%26page%3D2&#38;fc=1920&#38;brdim=0%2C0%2C0%2C0%2C1920%2C30%2C0%2C0%2C1680%2C913&#38;vis=2&#38;rsz=%7C%7Cs%7C&#38;abl=NS&#38;fu=32768&#38;bc=31&#38;bz=0&#38;ifi=1&#38;uci=a!1&#38;fsb=1&#38;dtd=67" title="Advertisement" aria-label="Advertisement"></iframe>