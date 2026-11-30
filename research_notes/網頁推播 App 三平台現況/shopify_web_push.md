# Shopify App Store 網頁推播（Web Push）類別現況：規模、競爭、變現與關鍵功能（2026-11-30 直接讀取 apps.shopify.com）

> **方法說明（請先讀）**
> - 所有 Shopify 數字都是 **2026-11-30（UTC）直接從 apps.shopify.com 讀取**的。共約 81 次 HTTP 請求，間隔 1.2–1.5 秒。
> - **讀取頁面：**
>   - Shopify 類別 sitemap
>   - Web push 葉類別第 1–3 頁（共 54 款）
>   - 14 組關鍵字搜尋（`sort_by=popular`，另有 2 組為預設相關度排序）
>   - 33 個 App 商店頁（含 3 個已下架頁）
>   - 12 個「最新評論排序」評論頁
> - **抓取技巧：**搜尋頁要加 `Turbo-Frame: search_page` 標頭才會回傳 app 卡片，否則只拿到骨架頁。
> - **卡片欄位：**每張 app 卡片都顯示精確評論數、星等、價格標籤和 Built for Shopify（BFS）徽章。
> - **其他來源：**
>   - 並購、基準數據和 iOS 資訊來自 WebSearch 搜尋摘要。
>   - 本 session 的網路只允許 apps.shopify.com。docs.pushowl.com、brevo.com 等廠商網站直接開啟會失敗，因此這些數字標為「搜尋摘要轉述、未開原文核對」。
> - **定義：**web push 指瀏覽器推播，也就是 W3C Push API 加 service worker，由購物者按瀏覽器「允許通知」訂閱。以下內容已區分：
>   - 原生 App 推播（Tapcart、Vajro 等品牌 App）
>   - SMS
>   - WhatsApp／LINE
>   - 站內彈窗或通知列
> - **原始檔與腳本：**
>   - 原始 HTML：`/tmp/claude-0/-home-user-free/47684845-0277-515f-9706-10030a99f619/scratchpad/webpush_shopify_raw/`
>   - 解析腳本：`.../scratchpad/webpush_scripts/`（`parse_cards.py`、`parse_app.py`、`app_text.py`、`review_dates.py`、`leaf.jsonl`）
> - **比較基準：**前份報告 `shopify_direct_verification.md` 用「各類別前 5 名 app 評論數總和」排序 36 個類別。例如貨到通知 16,252、願望清單 2,738、專用 SMS 3,209、利潤分析 1,993。

---

## Q1. 推播 App 位於哪個類別？有幾款？前 ~10 名 web push App 的評論、星等、價格、BFS、開發者、語言

### Takeaway
- **類別位置：**Shopify 的推播 App 在 **Marketing and conversion › Marketing › Web push** 葉類別，2026-11-30 共 **54 款**。這個類別很雜：
  - 真正專做 web push 的只有約 26 款
  - 另有 10 款手機 App／PWA 建置工具，以及 SMS、WhatsApp、CRM 工具
- **最大玩家不在這個類別：**評論最多的 web push App **Brevo PushOwl（2,331 則）**，主類別設在 **Email marketing** 和 SMS marketing。
- **核心 web push App 的評論數斷層明顯：**PushOwl 2,331 之後依序是 Hextom 293、Cartly 252、Firepush 200、Uppush 177、AAA Web Push + Bars 108。之後都是不到 30 則評論的長尾。
- **繁中支援很少：**前段 App 中只有 Firepush、Uppush、QeApps PWA 列出繁體中文介面。

### Cited Findings

**類別結構與規模（2026-11-30）**
- **類別位置：**Web push 是 Marketing and conversion › Marketing 底下 4 個葉類別之一，另外 3 個是 abandoned cart、email marketing、SMS marketing。類別 sitemap 中唯一含 push 的 URL 就是這一個 — [類別 sitemap](https://apps.shopify.com/sitemap_categories_en.xml)；[Web push 類別](https://apps.shopify.com/categories/marketing-and-conversion-marketing-web-push/all)
- **頁首數量：**類別頁頁首顯示「**54 apps**」，第 1、2、3 頁分別為 24、24、6 款 — [第 1 頁](https://apps.shopify.com/categories/marketing-and-conversion-marketing-web-push/all)；[第 2 頁](https://apps.shopify.com/categories/marketing-and-conversion-marketing-web-push/all?page=2)；[第 3 頁](https://apps.shopify.com/categories/marketing-and-conversion-marketing-web-push/all?page=3)
- **全類別評論與徽章統計：**54 款 app 合計只有 **1,522 則評論**。
  - 21 款是 0 則，39 款 ≤5 則，只有 5 款 ≥100 則。
  - 只有 4 款有 BFS 徽章：Ampify PWA、MageNative、Hulk Mobile App Builder、Firepush — 同上三頁
- **價格標籤分布（54 款）：**
  - 「Free plan available」28 款，另加日文、德文標籤各 1 款
  - 「Free」11 款
  - 「Free to install」3 款
  - 「Free trial available」8 款
  - 只有 2 款是純付費標籤：AppMe「From $99/month」、日本 つなポケ「月額$500」
  - 也就是 **44/54 款有 0 元入門方案** — 同上三頁
- **54 款依類型分組（作者依 app 名稱與說明分類，屬判斷）：**

| 類型 | 款數 | 評論合計 | 0 評論款數 | 代表 app（評論數） |
|---|---|---|---|---|
| 專做 web push | 26 | 362 | 14 | Firepush 200、Web Push Notifications + Bars 108、PushBot 25、PushEngage 11、Aimtell 7、PushAlert 4、PushEagle 2、PUSHCODE（日本）1… |
| 多通路行銷／CRM（含 web push） | 10 | 551 | 4 | Hextom 293、Cartly 252、NVECTA 2、ContactPigeon 2… |
| 手機 App／PWA 建置工具 | 10 | 523 | 2 | MageNative 334、Hulk 74、Ampify PWA 39、AppOkart 39… |
| SMS／WhatsApp | 3 | 76 | 0 | Branded SMS Pakistan 59、bitCRM WhatsApp 15 |
| 其他站內工具 | 5 | 10 | 1 | CP24 Wishlist 5、K: Favicon Tab Animations 3… |

  （資料來源同上三頁；分類腳本與 `leaf.jsonl` 在 scratchpad）

**排序與搜尋**
- **類別頁不是依評論排序：**類別頁第 1 名是 Ampify PWA（39 則），而不是評論最多的 app。前份報告也指出類別頁會忽略 `sort_by` — [Web push 類別](https://apps.shopify.com/categories/marketing-and-conversion-marketing-web-push/all)
- **搜尋「web push」（Most popular）前 5 名：**Firepush 200、Web Push Notifications + Bars 108、PushBot 25、Hextom 293、Cartly 252 — [search "web push" popular](https://apps.shopify.com/search?q=web+push&sort_by=popular)
- **搜尋「push notifications」（Most popular）：**依序為
  1. Web Push Notifications + Bars 108
  2. **Brevo PushOwl 2,331**
  3. Shop 10,742（Shopify 自家 App，屬原生 App 推播，不算 web push）
  4. Shopify Inbox 5,855
  5. Judge.me 51,003（與推播無關）
  — [search "push notifications" popular](https://apps.shopify.com/search?q=push+notifications&sort_by=popular)
- **預設相關度排序：**「push notifications」第 1 名是 PushOwl，「web push」第 1 名是 PushBot — [push notifications (relevance)](https://apps.shopify.com/search?q=push+notifications)；[web push (relevance)](https://apps.shopify.com/search?q=web+push)

**前 ~10 名 web push App**

篩選條件：web push 是商店頁標題、主要說明或計價單位中的核心通路，依評論數排序。2026-11-30 讀取各商店頁。

| # | App（商店頁） | 評論數 | 星等 | 卡片價格標籤 | 免費方案 | BFS | 開發者 | 介面語言（是否含中文） | Shopify 類別（主／次） | 上架日 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | [Brevo PushOwl: Email,Push,SMS](https://apps.shopify.com/pushowl) | **2,331** | 4.8（95% 五星、2% 一星） | Free plan available | 有（Basic Bundle） | 否 | Brevo PushOwl（標示 Based in United States；地址為印度 Bengaluru） | 英、法、西、德、葡（巴西）、義：**無中文** | Email marketing／SMS marketing（**不在 Web push 類別**） | 2017-07-31 |
| 2 | [Hextom: WhatsApp, SMS & Push](https://apps.shopify.com/web-push-notification) | 293 | 4.7 | Free to install | 有（每月 1,000 則 web push） | 否 | Hextom | 英：無中文 | Abandoned cart／Web push | 2018-09-26 |
| 3 | [Cartly Abandoned Cart Recovery](https://apps.shopify.com/care-cart) | 252 | 4.8 | Free plan available | 有（推播不限量） | 否 | Care Cart（杜拜） | 英：無中文 | Abandoned cart／Web push | 2017-10-04 |
| 4 | [Firepush ‑ SMS & Web Push](https://apps.shopify.com/firepush) | 200 | 4.8 | Free plan available | 有（500 則推播） | **是** | Firepush Ltd | 15 種語言，**含簡中、繁中** | Web push／SMS marketing | 2016-02-17 |
| 5 | [Uppush Abandoned Cart Recovery](https://apps.shopify.com/pushup-notification-marketing) | 177 | 4.9 | Free plan available | 有（500 次推播曝光加 100 封 email） | **是** | Uppush（標示 Based in US；地址為越南河內） | 17 種語言，**含繁中、簡中** | Email marketing／Abandoned cart（不在 Web push 類別） | 2023-06-22 |
| 6 | [Web Push Notifications + Bars](https://apps.shopify.com/announcement-header-bar) | 108 | 4.7 | Free | 完全免費（未列方案） | 否 | AAAeCommerce Inc | 英 | Banners／Web push | 2016-12-13 |
| 7 | [PushBot: Web Push Notification](https://apps.shopify.com/pushbot) | 25 | 4.8 | Free plan available | 有 | 否 | ADEX360 LTD（英國） | 英 | Web push | 2023-04-11 |
| 8 | [PWA ‑ Android & IOS & Web Push](https://apps.shopify.com/pwa-by-qe) | 16 | 4.4 | Free to install | 有（每月上限 50 次點擊或 500 次瀏覽） | **是** | QeApps | 9 種語言，**含簡中、繁中** | Mobile app builder（PWA） | 2021-06-15 |
| 9 | [PushEngage Push Notifications](https://apps.shopify.com/pushengage-1) | 11 | 3.6 | Free plan available | 有（200 位訂閱者） | 否 | Push Engage LLC（美國） | 英 | Web push | 2019-11-22 |
| 10 | [Meeri Abandoned Cart Recovery](https://apps.shopify.com/meeripush-push-notifications) | 11 | 4.7 | Free to install | 有（100 封 email 加 300 則推播） | 否 | MEERI TECH L.L.C-FZ | 英 | Abandoned cart | 2024-02-23 |
| 11 | [Aimtell Web Push Notifications](https://apps.shopify.com/aimtell) | 7 | 4.6 | Free trial available | **無**（$49/月起） | 否 | Aimtell（美國） | 英 | Web push | 2016-02-09 |
| 12 | [PushAlert ‑ Push Notifications](https://apps.shopify.com/pushalert-web-push-notifications) | 4 | 5.0 | Free plan available | 有 | 否 | PushAlert（印度 Jaipur） | 英 | Web push | 2017-05-08 |
| 13 | [Subscribers Web Push](https://apps.shopify.com/subscribers-com) | 4 | 4.7 | Free plan available | 有（200 位訂閱者） | 否 | Subscribers（美國） | 英 | Analytics（不在 Web push 類別） | 2019-05-22 |

- **另一款 PWA：**葉類別中的「[PWA ‑ iOS & Android Mobile App](https://apps.shopify.com/pwa-ios-android-mobile-app)」有 16 則評論、4.3 星、Free plan available，未開商店頁 — [Web push 類別](https://apps.shopify.com/categories/marketing-and-conversion-marketing-web-push/all)
- **含 web push 但主力是其他通路的多通路工具（不列入上表）：**
  - **Omnisend**：3,254 則、4.7 星，主類別 Email marketing。Standard 方案（$16/月起，含 500 位聯絡人）寫明「**Send unlimited web push notifications**」，說明也寫「plus SMS, newsletters, and web push」— [Omnisend](https://apps.shopify.com/omnisend)
  - **Amplified**：559 則、4.4 星，主類別 Abandoned cart。付費方案（$29/月起）寫明「Unlimited Emails, SMS, Push Notification」— [Amplified](https://apps.shopify.com/amplified)
  - **AiTrillion**：312 則、4.9 星，主類別 Loyalty and rewards。說明寫「Email, SMS, Web push & WhatsApp marketing」，語言含繁中與簡中 — [AiT](https://apps.shopify.com/aitrillion)
  - **Wisepops**：70 則、4.9 星，主類別 Pop-ups。寫明支援「Popups, Web Push, Notification Feed, Embeds」— [Wisepops](https://apps.shopify.com/pop-up-builder-wisepops)
  - **Grid & Pixel**：200 則、BFS。只在功能標籤列出「Push notifications」，說明未強調 web push — [Grid & Pixel](https://apps.shopify.com/gridandpixel)
- **Klaviyo 沒有 web push：**Klaviyo（3,489 則）在 Shopify 頁面寫的是「email, SMS, WhatsApp, **mobile push** & pop-ups」，也就是原生 App 推播。商店頁完全沒提到瀏覽器 web push — [Klaviyo](https://apps.shopify.com/klaviyo-email-marketing)
- **原生 App 推播工具會混進「push notifications」搜尋結果，需排除：**
  - Tapcart 340 則（[search p3](https://apps.shopify.com/search?q=push+notifications&page=3&sort_by=popular)）
  - Superfans（Vajro）904 則、Shopney 779 則、OneMobile 365 則（[search p2](https://apps.shopify.com/search?q=push+notifications&page=2&sort_by=popular)）

### Inferences
- **Shopify 的「Web push」葉類別不能代表市場規模。**最大玩家 PushOwl 和第 5 名 Uppush 都把主類別設在 Email marketing，而葉類別裡又混入 MageNative 等手機 App 建置工具。研究 web push 要合併類別頁與關鍵字搜尋才準確。
- **這是「一大加長尾」的結構。**PushOwl 一家的評論數是第 2 到第 13 名總和（約 1,100 則）的 2 倍以上。
- **新進者幾乎都卡在 0–30 則評論。**代表沒有差異化的純 web push 工具很難在 Shopify 取得聲量。
- **中文介面是空白區。**主要玩家幾乎沒有繁中介面，只有 Firepush、Uppush、QeApps 有。對台灣開發商來說，在地語言本身就是差異點。不過這在 Shopify 上意義有限，在 SHOPLINE、CYBERBIZ 上更重要（推論）。

### Gaps
- Shopify 不公開安裝數，評論數只是替代指標。
- `sort_by=popular` 的演算法未公開。
- 54 款的分類是作者依名稱與說明判斷，個別 app 歸類可能有爭議，例如 indigitall 同時做 App 推播。
- 葉類別中多數 0 評論 app 未開商店頁，所以不知道它們的上架日與方案。

---

## Q2. Web push 前 5 名評論總和，以及在前份報告類別排名中的位置

### Takeaway
- **主口徑（web push 為核心通路）前 5 名合計 3,253 則：**PushOwl 2,331 + Hextom 293 + Cartly 252 + Firepush 200 + Uppush 177。
- **排名：**約在前份 36 類中的 **第 32 名**。略高於專用 SMS（3,209），低於退換貨（3,690），只有貨到通知（16,252）的 **20%**，約是願望清單（2,738）的 1.19 倍。
- **集中度極高：**PushOwl 佔 **72%**。
- **扣掉 PushOwl 只剩 1,030 則，墊底：**PushOwl 已在前份報告的 Email marketing 前 5 名被計算過，而且如今以 email 為主。扣掉它後排在 36 類之末，低於利潤分析的 1,993。

### Cited Findings
- **評論數來源：**PushOwl 2,331、Hextom 293、Cartly 252、Firepush 200、Uppush 177、Web Push Notifications + Bars 108、PushBot 25、Amplified 559、MageNative 334，皆為 2026-11-30 讀取 — [PushOwl](https://apps.shopify.com/pushowl)；[Hextom](https://apps.shopify.com/web-push-notification)；[Cartly](https://apps.shopify.com/care-cart)；[Firepush](https://apps.shopify.com/firepush)；[Uppush](https://apps.shopify.com/pushup-notification-marketing)；[AAA](https://apps.shopify.com/announcement-header-bar)；[PushBot](https://apps.shopify.com/pushbot)；[Amplified](https://apps.shopify.com/amplified)；[Web push 類別](https://apps.shopify.com/categories/marketing-and-conversion-marketing-web-push/all)
- **不同口徑的前 5 名總和**（作者計算；前份報告的比較數字見 `shopify_direct_verification.md` Q3 表）：

| 口徑 | 前 5 名 | 合計 | 在前份 36 類中的位置 |
|---|---|---|---|
| **A. 主口徑：web push 為核心通路** | PushOwl 2,331、Hextom 293、Cartly 252、Firepush 200、Uppush 177 | **3,253** | 約第 32 名（介於 #31 退換貨 3,690 和 #32 專用 SMS 3,209 之間） |
| B. 嚴格口徑：標題含 Push | PushOwl 2,331、Hextom 293、Firepush 200、Web Push + Bars 108、PushBot 25 | 2,957 | 約第 33 名（介於 SMS 3,209 和 Referral 2,863 之間） |
| C. 寬口徑：加入 email 為主、附帶 push 的 Amplified | PushOwl 2,331、Amplified 559、Hextom 293、Cartly 252、Firepush 200 | 3,635 | 約第 32 名 |
| D. 扣除 PushOwl（避免和 Email marketing 類重複計算） | Hextom 293、Cartly 252、Firepush 200、Uppush 177、Web Push + Bars 108 | 1,030 | 墊底（低於 #36 利潤分析 1,993） |
| E. Shopify「Web push」葉類別原始前 5 名（不篩選） | MageNative 334、Hextom 293、Cartly 252、Firepush 200、Web Push + Bars 108 | 1,187 | 墊底 |

- **PushOwl 佔主口徑 71.7%**（2,331 / 3,253）。前份報告 36 類中，第 1 名佔比最高的是 Judge.me 的 70% — 作者計算；[前份報告比較表](https://apps.shopify.com/categories/marketing-and-conversion-social-trust-product-reviews/all)（Judge.me 70% 出自 `shopify_direct_verification.md`）
- **重複計算注意：**前份報告的 Email marketing 前 5 名（15,666）已含 Brevo PushOwl 2,331 — 見 `shopify_direct_verification.md` 第 9 類；[Email marketing 類別](https://apps.shopify.com/categories/marketing-and-conversion-marketing-email-marketing/all)
- **與前份報告部分數字對照：**
  - 貨到通知 16,252（第 8）
  - 專用 SMS 3,209（第 32）
  - 推薦 2,863（第 33）
  - 願望清單 2,738（第 34）
  - 尺寸表 2,549（第 35）
  - 利潤分析 1,993（第 36）
  — `shopify_direct_verification.md` Q3；[Stock alerts](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-stock-alerts/all)；[Wishlists](https://apps.shopify.com/categories/marketing-and-conversion-customer-loyalty-wishlists/all)
- **類別 app 數比較：**Web push 葉類別 54 款，遠少於 Email marketing 377 款、SMS marketing 142 款、Stock alerts 294 款、Wishlists 235 款 — [Web push 類別](https://apps.shopify.com/categories/marketing-and-conversion-marketing-web-push/all)；其他數字出自 `shopify_direct_verification.md`

### Inferences
- **規模上屬於尾段利基類別。**以「前 5 名評論總和」衡量，web push 大約和專用 SMS、願望清單同級，遠低於貨到通知與 email。
- **獨立 web push 類別更小。**PushOwl 本身已轉型為 email 為主的套件（見 Q4），扣除後的獨立類別只有約 1,000 則評論。
- **web push 在 Shopify 上多半被當作附加通路。**它常被包進 email／SMS 套件（PushOwl、Omnisend、Amplified）或棄單挽回工具（Hextom、Cartly、Uppush、Meeri），單獨收費的空間有限。
- **相對空白也意味著被大平台吸收的風險。**Omnisend 已把無限量 web push 放進 $16 方案，這對一款只做 web push 的台灣 App 是重要警訊（推論）。

### Gaps
- 評論數不等於安裝數或營收。PushOwl 的評論數還可能受過 Shopify 移除評論影響（見 Q4），各口徑只是相對指標。

---

## Q3. 前 3–5 名 App 的方案計價（計量單位）與核心功能

### Takeaway
- **兩種計量模式：**
  - Shopify 原生系 App 幾乎都**按「每月推播發送數或曝光數」計價**，訂閱者不限量：PushOwl、Firepush、Hextom、Uppush、PushBot、PushEagle。
  - 從通用 web push SaaS 移植過來的 App **按「訂閱者數」計價**：Aimtell、PushEngage、Subscribers。
- **價位帶：**免費方案約 500–1,000 則／月；入門付費 **$12.99–$19／月，約 3,000–10,000 則**；中階 $49–$79／月約 25,000 則；大量約每千則 $1–1.5。
- **核心功能清單高度一致：**棄單挽回、貨到通知、降價提醒、出貨通知、歡迎推播、限時特賣、分眾、A/B、富媒體圖片推播、AI 文案、多通路整合（SMS、WhatsApp、email）。
- **功能分級：**PushOwl 用功能分級推升級——棄單自動化要 $19，瀏覽放棄與限時特賣要 $79。

### Cited Findings

**PushOwl（Brevo PushOwl）**
- **方案（按每月推播數計價，訂閱者不限）：**
  - **Basic Bundle 免費**：Web Push 500 則／月、Email 500 封起、訂閱者 ∞。含 Newsletter、Pop-ups、**Back in Stock、Price Drop、Welcome**。
  - **Plus Bundle $19／月**（年繳 $180）：Web Push 10k／月、Email 1,000 封起。加上 Custom Email Pop-ups、**Abandoned Cart Recovery Automation**、**Hero Image 推播**、**Product Shipping Updates**。
  - **Power Bundle $79／月**（年繳 $852）：Web Push 25k／月。加上 **Flash Sale Campaigns**、**Browse Abandonment Automation**、**Custom Automation & Segmentation**、**Smart Delivery**（較高送達率）、專屬客戶經理。
  — [PushOwl](https://apps.shopify.com/pushowl)
- **功能標籤：**Push notifications、Abandoned cart、Browse abandonment、Welcome、Price drop、Back-in-stock、Win-back、AI generation、Localization、Segmentation、A/B testing、Geolocation、APIs and webhooks。說明寫「checkout alerts, back in stock reminders, flash sale campaigns, price drop alerts」— [PushOwl](https://apps.shopify.com/pushowl)

**Firepush**
- **方案（按推播數計價，訂閱者不限）：**Free（500 web pushes，可試用全部功能）；Basic $13／月（10,000 則）；Pro $49／月（25,000 則）。各付費方案功能相同 — [Firepush](https://apps.shopify.com/firepush)
- **Web push 功能標籤：**Cart recovery、Back in stock、Flash sales、Order updates、Price alerts、Promotions、Welcome messages、Retargeting、Opt-in、List cleanup、Segments、Conversion/Engagement tracking。另有 SMS 的 A/B testing — [Firepush](https://apps.shopify.com/firepush)

**Hextom: WhatsApp, SMS & Push**
- **方案（按推播數計價）：**
  - 免費：每月 1,000 則 web push、10 則 WhatsApp，含貨到通知與降價自動化。
  - Business $15／月：10,000 則以上，20,000 則 $30、30,000 則 $45。加上 SMS、棄單／棄結帳挽回、**瀏覽放棄（abandoned browser）**、排程。
  - Enterprise $50／月：50,000 則以上，100,000 則 $100、150,000 則 $150。加上唯一折扣碼。
  — [Hextom](https://apps.shopify.com/web-push-notification)
- **特色：**用「smart balancing algorithm」自動選擇最佳通路並避免重複發送；可自訂訂閱彈窗。功能標籤含 Custom events、Product announcements、Import/export、Manage preferences、A/B testing — [Hextom](https://apps.shopify.com/web-push-notification)

**Uppush**
- **方案（按推播曝光計價，用量制）：**
  - FREE：500 次 web push 曝光、100 封 email、訂閱者不限，含棄單、降價、貨到通知、轉盤彈窗。
  - PRO $12.99／月：含 3,000 則 web push 與 3,000 封 email，可加購到 500 萬。超量每千則 **web push $0.15**、email $0.35。加上棄結帳、瀏覽放棄、品牌標示移除。
  — [Uppush](https://apps.shopify.com/pushup-notification-marketing)

**Cartly**
- **方案：**Free 推播不限量、棄單 email 100 封；Pro $14.99／月（年繳 $129）email 不限。web push 是附加通路，計價重點在 email — [Cartly](https://apps.shopify.com/care-cart)

**長尾 App**
- **PushBot（按曝光數計價）：**
  - Free：無限訂閱者，可發活動與排程。
  - Business $15：10,000 次曝光，加上棄單自動化、出貨與歡迎推播。
  - Enterprise $109：50,000 次曝光，加上進階分眾、Flash Sale、Checkout Recovery、**AI 推播文案生成**、AI Delivery。
  — [PushBot](https://apps.shopify.com/pushbot)
- **PushEngage（按活躍訂閱者計價）：**
  - Free：200 位訂閱者、30 個活動、6 個分眾、Shopify Flow 動作、推播內帶 Shopify 折扣碼、AI 活動生成。
  - Automation $19／月：加上 WhatsApp、無限推播 A/B、庫存與降價提醒。
  - Enterprise $199：訂閱者不限。
  說明寫「AI draft campaigns in 9 languages」，並同時做 App 推播 — [PushEngage](https://apps.shopify.com/pushengage-1)
- **Aimtell（按訂閱者計價、曝光不限）：**$49（1 萬）、$99（5 萬）、$199（10 萬以上）、$499 Enterprise（每千位訂閱者 $1）。標示「Desktop + Mobile Support」— [Aimtell](https://apps.shopify.com/aimtell)
- **Subscribers（按訂閱者計價）：**Free 200 位，只支援 Chrome／Firefox；Growth $19（5,000 位），加上降價、貨到、Welcome Drip；Elite $29，加上**提示框自訂 CSS**、A/B、「**Push to Safari**」— [Subscribers](https://apps.shopify.com/subscribers-com)
- **PushAlert（推播不限量，按功能分級）：**Free；$12 加棄單；$39 加降價、出貨通知、A/B；$69 加貨到通知、多語系 — [PushAlert](https://apps.shopify.com/pushalert-web-push-notifications)
- **PushEagle（2026-06-30 上架）：**免費 10,000 次曝光／月；Business $15，30,000 次 — [PushEagle](https://apps.shopify.com/push-eagle)
- **2024–2026 新進者的定價：**PingLane Free／$10／$22；PulseNotify Free／$9.99／$19.99；relaybell Free 到 $69（6 階）；QPushly Free／$19；Synt $29／$79／$199（無免費方案）— [PingLane](https://apps.shopify.com/pinglane)；[PulseNotify](https://apps.shopify.com/pulsenotify)；[relaybell](https://apps.shopify.com/relaybell)；[QPushly](https://apps.shopify.com/qpushly)；[Synt](https://apps.shopify.com/synt-messaging)

**Shopify 官方的 Web push 功能分類**

Shopify 在 web push app 頁面用一套固定的功能分類，可直接當作產品功能清單參考：
- **Notification types**：Cart recovery、Back in stock、Custom events、Flash sales、Order updates、Price alerts、Product announcements、Promotions、Reminders、Welcome messages
- **Subscriber management**：Auto-notifications、Import and export、Manage preferences、Subscriber list、Opt-in、List cleanup、Segments、A/B testing、Conversion tracking、Engagement tracking

— [Hextom](https://apps.shopify.com/web-push-notification)；[Firepush](https://apps.shopify.com/firepush)

**iOS 支援**
- 商店頁幾乎都沒有明說 iOS。只有 Subscribers 把 Safari 放在最高方案，Aimtell 寫「Desktop + Mobile」，PWA 類 App 則以 iOS、Android 為賣點 — [Subscribers](https://apps.shopify.com/subscribers-com)；[Aimtell](https://apps.shopify.com/aimtell)；[QeApps PWA](https://apps.shopify.com/pwa-by-qe)
- PushOwl 說明文件稱支援 iOS 的 Chrome 與 Safari web push，並在後台 Opt-ins 提供「iOS install prompt」，引導訪客加入主畫面（搜尋摘要轉述，未開原文）— [PushOwl docs: Web push on iOS](https://docs.pushowl.com/en/articles/7222014-web-push-notifications-on-ios)

### Inferences
- **計量方式的選擇：**「按發送數計價、訂閱者不限」是 Shopify 商家已習慣的模式，入門價約 $13–19，對應 1 萬則。台灣 App 若採訂閱者計價，在 Shopify 上反而少見。不過要注意 SHOPLINE、CYBERBIZ 商家的付費習慣可能不同（推論，需其他研究者資料）。
- **最低必備功能組合：**
  - 棄單挽回（含棄結帳）
  - 貨到通知、降價提醒
  - 出貨／訂單狀態通知
  - 歡迎推播
  - 限時特賣與排程
  - 分眾
  - 富媒體圖片
  - 可自訂的訂閱提示框
  - 成效歸因
- **差異化方向：**瀏覽放棄、AI 文案、智慧通路分配（避免同一人重複收到 SMS 和推播）、iOS 加入主畫面引導、Shopify Flow 觸發、推播內嵌折扣碼。
- **台灣可對應的多通路組合（推論）：**主流 App 都把 web push 和另一個通路綁在一起（SMS、WhatsApp 或 email）。台灣的對應組合很可能是「web push + LINE」。

### Gaps
- 商店頁看不到各 App 的實際付費轉換率、ARPU 或付費客戶數。
- PushOwl 的 iOS 訂閱佔比與 iOS 提示框實際效果，商店頁未揭露，文件也無法直接開啟。

---

## Q4. 所有權與市場變化（並購、下架、改名、停止經營），以及類別是成長還是萎縮

### Takeaway
- **PushOwl 被收購並轉型：**PushOwl 在 **2021-09** 被 Sendinblue（現名 Brevo）收購。Sendinblue 一次收購三家公司，合計約 4,700 萬美元。如今 PushOwl 以「**Brevo PushOwl: Email,Push,SMS**」上架，主類別改為 Email marketing，從推播優先轉成 email 優先。
- **已下架或不可用：**OneSignal、PushPushGo、Kaypush（Klaviyo 整合型）的 Shopify App 都顯示「目前無法在 Shopify App Store 取得」。
- **評論速度：**
  - **只有 PushOwl（約 40 則／月）和 Uppush（約 6 則／月）有實質新評論。**
  - Firepush 最新一則評論停在 **2022-06-11**，Web Push + Bars 停在 2023-09-05，Hextom、Cartly 約每月 1 則。
  - 2026 年仍有一批新進者（PingLane、PushEagle、PulseNotify、QPushly、relaybell），但都是 0–2 則評論。
- **整體判斷：**獨立 web push 類別停滯，價值正被併入 email／多通路套件。

### Cited Findings

**PushOwl 收購與改名**
- **收購：**Sendinblue 在 2021-09-21 宣布收購 Chatra、Metrilo、PushOwl，三家合計逾 4,700 萬美元（德文新聞稿寫 4,000 萬歐元）。PushOwl 創辦人 Shashank Kumar 加入 Sendinblue 領導團隊（搜尋摘要）— [tech.eu](https://tech.eu/2021/09/21/sendinblue-acquires-chatra-metrilo-and-pushowl-for-47-million/)；[Brevo blog](https://www.brevo.com/blog/sendinblue-acquires-metrilo-chatra-pushowl/)；[Sendinblue 德文新聞稿 PDF](https://www.brevo.com/de/wp-content/uploads/sites/3/2021/09/Sendinblue_press_release_three_acquisitions.pdf)
- **PushOwl 單獨價格（未證實）：**Entrackr 引述消息來源，稱 PushOwl 單獨作價逾 2,000 萬美元，為現金加股票（搜尋摘要）— [Entrackr](https://entrackr.com/?p=110565)
- **改名與轉型：**
  - 目前商店頁標題為「Brevo PushOwl: Email,Push,SMS」，開發者為「Brevo PushOwl」。說明寫「complete email marketing, web push notifications, email automation, & SMS marketing suite - powered by Brevo」。
  - 主類別為 Email marketing（次類別 SMS marketing），**不在 Web push 類別**。
  — [PushOwl](https://apps.shopify.com/pushowl)
- **舊名稱線索：**搜尋引擎索引中，PushOwl 評論頁的舊標題是「PushOwl: Web Push & Email , 2,897 reviews」和「Reviews (2,941)」，另有一筆「Reviews (1,828)」，快照日期不明 — [索引頁 page=178](https://apps.shopify.com/pushowl/reviews?page=178)；[索引頁 page=284](https://apps.shopify.com/pushowl/reviews?page=284)；[apps.shopify.com/reviews/1936514](https://apps.shopify.com/reviews/1936514)
- **近期評論內容：**最新評論多在談「把既有 Brevo 帳號連到 Shopify／PushOwl」的同步問題，例如 2026-10-20、2026-10-09、2026-10-03 的評論 — [PushOwl](https://apps.shopify.com/pushowl)

**已下架或不可用的 App**
- **OneSignal：**`apps.shopify.com/onesignal` 顯示「OneSignal Push Notifications」（開發者 OneSignal），頁面標示目前無法取得 — [OneSignal listing](https://apps.shopify.com/onesignal)
- **PushPushGo：**`apps.shopify.com/pushpushgo` 顯示「PushPushGo Web Notifications」（PushPushGo Sp. z o.o.），目前無法取得 — [PushPushGo listing](https://apps.shopify.com/pushpushgo)
- **Kaypush：**`apps.shopify.com/kaypush` 顯示「Kaypush」（Kaytools），目前無法取得。搜尋摘要描述它是和 Klaviyo 整合的 web push App — [Kaypush listing](https://apps.shopify.com/kaypush)
- **未找到的知名品牌：**Gravitec、Webpushr、iZooto、VWO Engage（PushCrew）、Truepush、WonderPush 用猜測的 handle 都回 404，名稱搜尋也沒有出現。這只證明目前不在架上，不代表曾經上架 — [search "gravitec"](https://apps.shopify.com/search?q=gravitec&sort_by=popular)；[search "webpushr"](https://apps.shopify.com/search?q=webpushr&sort_by=popular)；[search "izooto"](https://apps.shopify.com/search?q=izooto&sort_by=popular)

**Klaviyo**
- Klaviyo 的 Shopify 頁面只寫 mobile push。Klaviyo 社群在 2024-11 仍有商家詢問是否支援瀏覽器推播；2022-12 官方回覆除 iOS（App）推播外尚不支援推播（搜尋摘要）— [Klaviyo listing](https://apps.shopify.com/klaviyo-email-marketing)；[Klaviyo community](https://community.klaviyo.com/marketing-30/feature-request-browser-push-notifications-687)

**評論速度（最新評論排序，2026-11-30 讀取）**

| App | 抽樣 | 期間 | 推估速度 |
|---|---|---|---|
| PushOwl | 第 1–10 頁，共 100 則 | 2026-09-13 → 2026-11-27（75 天） | ≈ **1.3 則／天，約 40 則／月**；2026-10-09 單日 7 則 |
| Uppush | 10 則 | 2026-10-03 → 2026-11-19 | ≈ 6 則／月 |
| Hextom | 10 則 | 2026-04-10 → 2026-11-21 | ≈ 1.3 則／月 |
| Cartly | 10 則 | 2026-01-31 → 2026-11-25 | ≈ 1 則／月 |
| PushBot | 10 則 | 2024-06 → 2026-10-07 | 約每季 1 則 |
| PushEngage | — | — | 混有開發者 2026-09-01 的回覆日期；最新評論約 2026-08-11 |
| Firepush | 最新排序第 1 頁 | 最新一則 **2022-06-11** | 2022 年後無新評論；第 1–2 頁皆為 2020–2022 年 |
| Web Push Notifications + Bars | 最新排序第 1 頁 | 最新一則 2023-09-05 | 之後無新評論 |

  — [PushOwl newest](https://apps.shopify.com/pushowl/reviews?sort_by=newest&page=1)（另見 [p10](https://apps.shopify.com/pushowl/reviews?sort_by=newest&page=10)）；[Uppush](https://apps.shopify.com/pushup-notification-marketing/reviews?sort_by=newest&page=1)；[Hextom](https://apps.shopify.com/web-push-notification/reviews?sort_by=newest&page=1)；[Cartly](https://apps.shopify.com/care-cart/reviews?sort_by=newest&page=1)；[PushBot](https://apps.shopify.com/pushbot/reviews?sort_by=newest&page=1)；[PushEngage](https://apps.shopify.com/pushengage-1/reviews?sort_by=newest&page=1)；[Firepush](https://apps.shopify.com/firepush/reviews?sort_by=newest&page=1)；[AAA](https://apps.shopify.com/announcement-header-bar/reviews?sort_by=newest&page=1)
- **Firepush 的歷史評論數：**搜尋摘要中，Firepush 曾在不明日期顯示 148 則與 161 則評論，現為 200 則。這和「2022 年後無新評論」一致 — [Firepush](https://apps.shopify.com/firepush)

**新進者（上架日取自商店頁）**

| App | 上架日 | 評論數 |
|---|---|---|
| Synt | 2024-02-21 | 0 |
| Meeri | 2024-02-23 | 11 |
| BrowserBell | 2024-08-09 | 0 |
| PingLane | 2026-05-07 | 1 |
| PushEagle | 2026-06-30 | 2 |
| PulseNotify（Devsinc） | 2026-09-30 | 0 |
| QPushly | 2026-10-26 | 0 |
| relaybell | 2026-11-18 | 0 |

  — [Synt](https://apps.shopify.com/synt-messaging)；[Meeri](https://apps.shopify.com/meeripush-push-notifications)；[BrowserBell](https://apps.shopify.com/browserbell)；[PingLane](https://apps.shopify.com/pinglane)；[PushEagle](https://apps.shopify.com/push-eagle)；[PulseNotify](https://apps.shopify.com/pulsenotify)；[QPushly](https://apps.shopify.com/qpushly)；[relaybell](https://apps.shopify.com/relaybell)

**亞洲業者**
- Web push 類別中有兩款日本 App：PUSHCODE（Web プッシュ通知サービス，1 則）、つなポケ（月額 $500，0 則）。在中文介面方面，Firepush、Uppush、QeApps PWA、AiTrillion 有列繁體中文 — [Web push 類別 p2](https://apps.shopify.com/categories/marketing-and-conversion-marketing-web-push/all?page=2)；[p3](https://apps.shopify.com/categories/marketing-and-conversion-marketing-web-push/all?page=3)；[Firepush](https://apps.shopify.com/firepush)；[Uppush](https://apps.shopify.com/pushup-notification-marketing)

### Inferences
- **市場持續整合到 email／多通路平台。**
  - 最大的 web push 品牌被 email 公司收購後，改以 email 為主並移出 Web push 類別。
  - Omnisend 把無限 web push 包進 $16 方案。
  - OneSignal、PushPushGo 等通用推播 SaaS 退出 Shopify 上架。
  - 這些都顯示 web push 正從獨立產品變成附屬功能。
- **PushOwl 的高評論速度不代表 web push 需求在成長。**它可能反映 Brevo 推 email 帳號整合，以及客服主動邀評（評論多提到客服人員名字、使用時間很短）。這是推論。
- **PushOwl 評論數可能曾經下降。**索引中的舊標題（2,897、2,941 則）高於現在的 2,331 則，可能是 Shopify 移除部分評論（例如已關店商家的評論）。原因與日期無法驗證，因此本筆記不把它當成萎縮證據。
- **獨立 web push App 吸引力不足。**Firepush 在 2022 年後沒有新評論，卻仍保有 BFS 徽章，可能是維持運作但未再徵求評論。2026 年新進者眾多卻無人起量，代表進入門檻低但需求有限。

### Gaps
- PushOwl 收購的確切金額沒有官方拆分。
- Firepush 現況（是否被收購、是否仍積極開發）找不到公開資料；搜尋未發現收購或關閉的報導。
- 無法取得各 App 的歷史安裝數；Wayback 等外部網站在本 session 無法連線，所以只能用評論日期推估成長或萎縮。
- PushOwl 評論數下降的原因與時間不明。

---

## Q5. 廠商公布的基準數據：訂閱率（opt-in）、點擊率（CTR）、營收歸因、iOS（Safari 16.4 之後）

### Takeaway
- **PushOwl 自家基準：**平均訂閱率 **2.7%**（範圍 2.3–5%），點擊率 **3.68%**（範圍 2.3–4%）。
  - 原生瀏覽器提示框的訂閱率（**6.6%**）遠高於自訂預提示框（**1.57%**）。
  - 個案中棄單推播 CTR 約 7–8%。
- **iOS：**自 iOS／iPadOS 16.4 起，必須先「加入主畫面」成為 web app 才能訂閱。各家廠商都在做加入主畫面的引導提示，但**找不到可信的 iOS 電商 web push 訂閱率數據**。
- **可信度：**以上數字都是廠商自行公布、方法不透明，只能當方向參考。

### Cited Findings

**PushOwl 自家基準（說明文件，搜尋摘要轉述）**
- 商家平均訂閱率 2.7%（範圍 2.3%–5%）。
- 瀏覽器原生提示框平均 6.6%，自訂提示框 1.57%。
- web push 活動 CTR 3.68%（範圍 2.3%–4%）。

（搜尋摘要轉述；docs.pushowl.com 在本 session 無法直接開啟核對）— [PushOwl: Web push notification benchmarks](https://docs.pushowl.com/en/articles/6361107-web-push-notification-benchmarks)

**PushOwl 個案（廠商行銷資料）**
- **Only Natural Pet：**PushOwl 個案頁列出棄單提醒 CTR 7%、瀏覽放棄推播的 AOV 129 美元；頁面標題稱「186 × PushOwl ROI」。有第三方彙整站引用為 11.5% CTR，兩者不一致（搜尋摘要）— [PushOwl case study: Only Natural Pet](https://pushowl.com/case-study/only-natural-pet)
- **Maniology：**據第三方彙整，棄單提醒 CTR 7.8%、AOV 44 美元（搜尋摘要，未見原文）— [Cuspera（PushOwl 彙整）](https://cuspera.com/products/pushowl-x-4373)
- **棄單點擊者轉換率：**PushOwl 宣稱點擊棄單推播的訂閱者，轉換率是商店平均的 2 倍，未附方法（搜尋摘要）— [PushOwl abandoned cart use case](https://www.pushowl.com/use-cases/shopify-abandoned-cart-recovery)

**其他廠商的數字（定義不同，不可直接比較）**
- **Gravitec：**宣稱提示位置良好的網站，訂閱率通常為 10–15%（搜尋摘要）— [Gravitec blog](https://gravitec.net/blog/?p=426)
- **Pushwoosh：**電商「App 推播」CTR 為 iOS 3.05%、Android 3.78%，屬原生 App 推播，不是 web push（搜尋摘要）— [Pushwoosh](https://www.pushwoosh.com/blog/push-notifications-e-commerce)
- **App 推播與 web push 的訂閱率對比：**一家推播廠商稱，忠實客戶對 App 推播的訂閱率通常為 40–60%，web push 提示為 5–15%（搜尋摘要，屬廠商說法）— [MobiLoud](https://www.mobiloud.com/blog/push-notification-opt-in-rate)

**iOS 16.4 之後**
- **WebKit 官方：**iOS／iPadOS 16.4 起，web push 只支援「加入主畫面的 web app」，Safari 分頁內不能訂閱 — [WebKit: Web Push for Web Apps on iOS and iPadOS](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)
- **OneSignal 文件：**
  - iOS 16.4 以上要先從主畫面圖示開啟，再點訂閱按鈕，才會出現權限提示。
  - iOS 26／iPadOS 26 起，加入主畫面的網站預設以 web app 開啟。
  （搜尋摘要）— [OneSignal: Web push for iOS](https://documentation.onesignal.com/docs/web-push-for-ios)
- **PushOwl 的 iOS 引導：**後台 Opt-ins 有「iOS install prompt」，引導加入主畫面（搜尋摘要）— [PushOwl docs: Web push on iOS](https://docs.pushowl.com/en/articles/7222014-web-push-notifications-on-ios)
- **找不到 iOS 實際數據：**搜尋沒有找到任何廠商公布 iOS「加入主畫面」轉換率或 iOS 訂閱佔比的可靠數據。有一份文章提到「eCommerce iOS 44%」，但那是 App 推播的跨 App 平均，不適用 web push — [MobiLoud](https://mobiloud.com/blog/web-vs-native-app-push-notifications-for-ecommerce)

### Inferences
- **營收模型的關鍵在訂閱率。**以 PushOwl 的 2.7% 訂閱率估算，每 1 萬名訪客約累積 270 名訂閱者；CTR 約 3–4%，棄單推播可到約 7%。台灣做營收模型時，可用這個漏斗粗估單店推播能帶來的流量與營收。這是推論，數字來自廠商。
- **原生提示框效果最好。**原生提示框的訂閱率比自訂預提示框高約 4 倍。台灣 App 的提示框設計應優先研究原生提示的觸發時機，例如加入購物車後（推論）。
- **iOS 是結構性弱點。**加入主畫面的門檻高，所以在 iPhone 佔比高的市場，web push 可觸及的人數會被大幅壓縮。台灣 iPhone 市佔偏高，這點需要其他研究者補台灣裝置佔比資料（推論）。

### Gaps
- PushOwl 基準的樣本數、期間、計算方式不明，原文無法在本 session 開啟。
- 沒有找到 Firepush、Hextom、Uppush 公布的基準數據。
- 沒有找到 iOS 16.4 之後電商 web push 的 iOS 訂閱率，或 iOS 佔訂閱者比例的可靠數據。
- 營收歸因（每位訂閱者貢獻營收、推播佔總營收比例）沒有可信的公開數字，只有廠商個案與匿名見證。
