# SHOPLINE 台灣的網頁推播（Web Push）現況：App 商店與原生功能（查核日 2026-11-30）

> **研究方法與限制（給報告撰寫者）**
> - 「網頁推播 / web push」在本筆記的定義：顧客在瀏覽器跳出的「允許通知」提示中同意後，透過 Push API 加上 service worker 收到的通知，分頁關閉後也收得到。以下都**不算** web push：LINE 官方帳號推播（台灣也常叫「推播」）、品牌 App 的原生推播（SHOPLINE Shopper App / App 推播）、簡訊或 Email、站內彈窗（popup）。
> - 直接抓取的來源：apps.shopline.tw 與 shopline.tw，日期 2026-11-30。原始檔在 `/tmp/claude-0/-home-user-free/47684845-0277-515f-9706-10030a99f619/scratchpad/webpush_shopline_raw/`。另外重新掃描了前一輪抓下的 112 個 App 詳情頁原始 HTML 與 JSON（`.../scratchpad/shopline_raw/detail/`、`apps_detail.json`）。
> - **前一輪的關鍵字掃描漏掉一個 App**：OmniSegment CDP（slug `bebittechtest`）、Insider One、take! 等 App 的描述在 JSON 裡只是 RSC 參照（例如 `"$32"`），全文只出現在 HTML 裡。所以只掃 JSON 的話，會漏掉 OmniSegment 寫的「網頁推播」。本輪直接掃 HTML，已補上。
> - 無法連線的網站：help.shopline.com、au.shopline.com、shopline-developers.readme.io、cio.com.tw、smartpushedm.com、smartpushteam.zendesk.com、各商店網域（*.shoplineapp.com），連線時 DNS 解析失敗，因為不在本 session 允許的網域內。support.shoplineapp.com 依前一輪紀錄回 403。這些網站的內容**只能透過 WebSearch 摘要取得**，文中都標成「（搜尋摘要）」，可信度比直接抓取低。
> - **重要背景：SHOPLINE 有兩套不同的開店系統。** (a) 台灣、香港、東南亞商家用的「shoplineapp.com」系統，對應 apps.shopline.tw 與 support.shoplineapp.com。(b) SHOPLINE 全球版「myshopline.com」，主題架構叫 OS 2.1 / OS 3.0，對應 apps.shopline.com、help.shopline.com、developer.shopline.com。SmartPush 的收費 FAQ 標題就把兩者並列為「shoplineapp.com/myshopline.com」（[SmartPush FAQ（搜尋摘要）](https://smartpushteam.zendesk.com/hc/en-001/articles/9160449048343)）。help.shopline.com 上的 WEBPUSH 文章屬於 (b)，**不能直接當成台灣系統有這項功能**。

---

## Q1. Smart Push 是誰做的？它做什麼（web push、app push 還是別的）？價格、功能、上架時間、使用數據、官網與案例？

### Takeaway
**Smart Push 不是推播工具。** 它是 SHOPLINE 集團自營的 **EDM（電子報）＋簡訊行銷工具**，名字裡的 "Push" 會讓人誤會。在台灣 App 商店它標示「免費」（Basic 方案 NT$0，每月 1,000 封免費郵件，超過後依封數計費）。商店頁、SHOPLINE 台灣定價頁、新聞稿都**完全沒有提到 web push 或 App 推播**。SHOPLINE 集團真正的 web push 產品是全球版（myshopline）上另一個叫「WEBPUSH」的 App，**已在 2026-07-22 停止服務**，詳見 Q4。

### Cited Findings
**台灣商店頁（直接抓取，2026-11-30）**
- 名稱「Smart Push」。摘要：「強大且易用的電子報及簡訊行銷工具」。描述原文：「SmartPush 是 SHOPLINE 旗下首推的 EDM 及簡訊行銷工具…提供豐富的郵件模板、智慧編輯器，直通 SHOPLINE 用戶數據，即時更新成效；超高送達率…」以及「每月送您 1000 封永久免費郵件額度」— [Smart Push 商店頁](https://apps.shopline.tw/zh-hant/apps/SmartPush)
- SEO 標題寫的是「Smart Push智慧電子報營銷」，英文是 "smart push email marketing tool" — [Smart Push 商店頁](https://apps.shopline.tw/zh-hant/apps/SmartPush)（JSON `seo_title_translations`）
- 方案只有一個：「Basic」，`plan_type` 為 free，TWD 月費與年費都是 0，`pricing_mode: free`，列表標價「免費」 — [Smart Push 商店頁](https://apps.shopline.tw/zh-hant/apps/SmartPush)
- 分類：市場推廣、轉換優化。支援版型：kingsman_v2、ultra_chic、varm。沒有任何客戶案例（`success_stories` 是空的） — 同上
- 開發者帳號叫「Smart Push」，`business_name` 是 SmartPush。安裝與客服信箱都是 `smartpush@shopline.com`。安裝按鈕連到外部網址 `https://app.smartpushedm.com/bff/ec1`。FAQ 在 `https://smartpushteam.zendesk.com/hc/zh-tw`。隱私權政策與使用條款放在 `cdn.myshopline.com`，也就是 SHOPLINE 全球版的 CDN — 同上（JSON 欄位 `installation_contact_endpoint`、`action_button_settings`、`faq_link_translations`、`privacy_policy_url`、`app_term_and_conditions`）
- 時間線索：App 物件 `_id` 是 `61162030bc1390001da5cede`，開發者帳號 `_id` 是 `61161f294cba0e001f2b58be`。MongoDB ObjectId 前 4 bytes 是建立時間，換算後兩者都是 **2021-08-13（UTC）**。Basic 方案的 `created_at` 是 2023-07-13，`s3_updated_at` 是 2025-11-05 — 同上（研究者換算 ObjectId）
- 熱門度：前一輪抓取時，Smart Push 在首頁「本月熱門擴充功能」10 個中排第 6 — [前一輪目錄筆記引用的首頁](https://apps.shopline.tw/zh-hant)

**SHOPLINE 台灣官網**
- 方案比較表把 SmartPush 列為「EDM 自動化行銷 ( 限時優惠價 )，按封數計費」 — [SHOPLINE 方案費用](https://shopline.tw/about/pricing)
- 2023-06-08 新聞稿〈SHOPLINE 擴充功能商店上線〉寫道：「SHOPLINE 全新 EDM 行銷工具『SmartPush』幫助商家透過生成式 AI 發想信件主旨、郵件內容…具備『顧客分眾』的優勢…可運用獨家的信件銷售數據報表，查看開信率、點擊率，更可分析銷售額」。成效數據：「SHOPLINE 內部數據顯示啟用 SmartPush 的商家，開信率最高可達 50%」（這是 SHOPLINE 自己的說法，無法獨立驗證） — [SHOPLINE 新聞稿 2023/06/08](https://shopline.tw/news/shopline-app-store)

**其他平台與實體（搜尋摘要）**
- SmartPush 收費 FAQ（同時適用 shoplineapp.com 與 myshopline.com）：免費方案 US$0/月，聯絡人上限 500，每月 1,000 封 Email，簡訊額度約 US$1（約 40 則）。Enterprise 方案商家每月可得 10,000 封 — [Is SmartPush Free? What Are the Charges?（搜尋摘要）](https://smartpushteam.zendesk.com/hc/en-001/articles/9160449048343)
- SHOPLINE 全球版 App 商店的 SmartPush 頁顯示開發者為「By SHOPLINE」，評分 4.8／76 位使用者 — [apps.shopline.com SmartPush（搜尋摘要）](https://apps.shopline.com/detail/smartpush)
- Shopify App Store 上也有「SmartPush: Email, SMS, Pop‑up」，開發者是 **STARLING LABS LIMITED**，有免費方案，摘要中出現 US$19/月 的付費級距，英文頁評分 4.4（11 則評論） — [Shopify：SmartPush（搜尋摘要）](https://apps.shopify.com/smartpush)
- STARLING LABS LIMITED 也是 Apple App Store 上「SHOPLINE」App 與「SHOPLINE POS」的賣家；SHOPLINE App 的著作權列名 SHOPLINE Limited，POS 頁有香港地址和 shopline.com 網域信箱 — [App Store：SHOPLINE（搜尋摘要）](https://apps.apple.com/us/app/shopline/id1287891869)；[App Store：SHOPLINE POS（搜尋摘要）](https://apps.apple.com/de/app/shopline-pos/id1457672040)
- SmartPush 與 Shopper App 的整合是「在 App 內顯示 SmartPush 彈窗」，**不是讓 SmartPush 發 App 推播** — [Integrating Shopper App（搜尋摘要）](https://smartpushteam.zendesk.com/hc/en-001/articles/27620384985879)
- SHOPLINE 官方部落格有一篇〈Smart Push and Web Push: Multi-Channel Communication Best Practices〉，把 Smart Push（Email/SMS）和 Web Push 當成兩個**不同的**工具介紹 — [SHOPLINE blog（搜尋摘要）](https://www.shopline.com/blog/multi-channel-communication-smart-push-web-push-e-commerce-businesses)

### Inferences
- **製作者**：SmartPush 是 SHOPLINE 集團的自營產品。證據有三：自稱「SHOPLINE 旗下」、使用 @shopline.com 信箱、法務文件放在 myshopline CDN。對外上架時（例如 Shopify）用的是 STARLING LABS LIMITED 這個實體。這家公司同時是 SHOPLINE 與 SHOPLINE POS App 的發行商，研判是 SHOPLINE 集團在香港的關係企業，不過搜尋結果**沒有直接寫明兩者的股權關係**。產品研判源自 SHOPLINE 全球版（myshopline），後來上架到台灣系統。
- **定位**：在台灣，它和 web push 新產品**沒有直接競爭**，但會搶同一筆「再行銷預算」（Email/SMS）。另外，因為名字有 "Push"，商家搜尋「push」時會先看到它。
- 台灣商店頁**沒有寫**棄單挽回、貨到通知、降價通知、iOS 等任何推播情境。

### Gaps
- SmartPush 在台灣的實際簡訊單價、超過 1,000 封後的郵件價格（台幣）：定價頁只寫「按封數計費」，FAQ 是美元而且只能讀到搜尋摘要。
- 台灣使用 SmartPush 的商家數：商店頁沒有安裝數；搜尋到的「76 位使用者」是全球版商店的數字。
- 官網 smartpushedm.com 與 zendesk 無法連線，沒能看到完整功能清單（例如是否有自動化流程、WhatsApp）。

---

## Q2. 其他提到「推播 / push / 通知」的 SHOPLINE App：是 web push、LINE 推播，還是 App 推播？

### Takeaway
112 個公開 App 裡，**只有一個在商店頁明確寫到「網頁推播」：OmniSegment CDP 行銷雲（beBit TECH 微拓科技）**，而且它是 CDP 裡的多個渠道之一，價格要洽業務，不是獨立的 web push App。其他寫「推播」的 App 全部是 **LINE 推播、Email/SMS、站內 Popup，或 App 推播**。

### Cited Findings（逐一判定，依據為商店頁原文，抓取日 2026-11-30）
| App（開發者） | 商店頁原文證據 | 判定 | 價格（商店頁） |
|---|---|---|---|
| **OmniSegment CDP 行銷雲**（beBit TECH 微拓科技） | 「OmniSegment CDP 後台提供多元管道的行銷推送，**包含網頁推播**、電子郵件、SMS、Line、Messenger 等」；英文版 "marketing push through various channels, including **web push**, email, SMS, Line, Messenger" — [商店頁](https://apps.shopline.tw/zh-hant/apps/bebittechtest) | **✅ 有 web push**（CDP 內含渠道之一） | Basic：洽業務（沒有公開價格） |
| Smart Push（SHOPLINE 集團） | 「SHOPLINE 旗下首推的 EDM 及簡訊行銷工具」 — [商店頁](https://apps.shopline.tw/zh-hant/apps/SmartPush) | ❌ Email / SMS | 免費 |
| Besparks CRM（火花數位） | 入門方案條列：「串接LINE 通訊渠道／聯絡人上限10,000人／**SHOPLINE 智慧分群推播**／基礎聊天機器人／LINE 多頁圖文選單／LINE圖文訊息／網站彈窗插件」；商店頁另一段：「LINE 会员标签与客户购买行为难以整合推播」 — [商店頁](https://apps.shopline.tw/zh-hant/apps/besparks-crm) | ❌ LINE OA 推播（另有站內彈窗） | NT$2,500/月起（年 NT$24,999），14 天試用 |
| Eagleeye｜CDP顧客數據平台（Reddoor） | 方案條列：「**行銷推播渠道：SMS/Email/LINE**」；描述：「發送個人化推播訊息精準觸擊」 — [商店頁](https://apps.shopline.tw/zh-hant/apps/eagleeyecdp) | ❌ SMS / Email / LINE | 依前一輪目錄 |
| Feversocial 發燒互動 | 方案條列：「**官網 Popup 推播** 10 萬 PV／月」「官網 Popup 推播 50 萬 PV／月」 — [商店頁](https://apps.shopline.tw/zh-hant/apps/marketing-gamification-tools) | ❌ 站內彈窗 | NT$6,800/月起 |
| Insider One（Insider） | 「**LINE & App Push**：透過 AI 觸發個人化訊息」；方案「Data Integration：此方案包含顧客資料整合以及前端行為追蹤」 — [商店頁](https://apps.shopline.tw/zh-hant/apps/insider-one-ai-omnichannelcdp) | ❌ 商店頁寫的是 LINE 與 App 推播（沒寫 web push） | 洽業務 |
| 漸強實驗室 Crescendo Lab | 「LINE、通知型訊息、及簡訊的自動通知推播」 — [商店頁](https://apps.shopline.tw/zh-hant/apps/Crescendo-lab) | ❌ LINE／LINE 通知型訊息／SMS | NT$36,000/年起 |
| Ocard CRM | 「24 小時自動觸發推播，個性化的推播訊息」；渠道：「支援串接 LINE 官方帳號、whatsapp」「Ocard App 曝光」 — [商店頁](https://apps.shopline.tw/zh-hant/apps/ocard-crm-system) | ❌ LINE／WhatsApp／Ocard 自家 App | NT$15,000/年 |
| take! 智慧體驗行銷（拿拿科技行銷） | 「透過 **LINE 推播**鼓勵消費者試用後購買」 — [商店頁](https://apps.shopline.tw/zh-hant/apps/65efec7a75dcbb2a690ace02) | ❌ LINE | 洽業務 |
| 最強 OMO 行銷神器 - LINE Beacon（SHOPLINE） | 「Beacon 發送優惠兌換率高，可即時推送門市限定折扣」 — [商店頁](https://apps.shopline.tw/zh-hant/apps/LINE-BEACON-SERVICE) | ❌ LINE Beacon | 洽業務 |
| Tracker | "consumers will receive logistics trajectory email or SMS notifications…and they can also download Tracker" — [商店頁](https://apps.shopline.tw/zh-hant/apps/6482fc2e36c4a1d7bdcdba48) | ❌ Email / SMS / Tracker 自家 App | — |
| Livebuy | 進階方案：「前 1000 則可用於**訂閱通知**的免費訊息 (首次訂閱)」 — [商店頁](https://apps.shopline.tw/zh-hant/apps/livebuy) | ⚠️ 沒寫是哪個渠道；商店頁沒有提到瀏覽器或 web push | NT$5,000/月（進階版） |
| ORCA（潮網） | 「運用 EDM、SMS等行銷工具」；方案「Email發送功能、SMS發送功能」 — [商店頁](https://apps.shopline.tw/zh-hant/apps/6540998be450fd70967e17ce) | ❌ Email / SMS | — |
| Alta.DI | Growth 方案：「可透過**站內行銷彈窗**、站外行銷（EDM/SMS/再行銷）」 — [商店頁](https://apps.shopline.tw/zh-hant/apps/Alta-DI) | ❌ 彈窗／EDM／SMS | — |
| Omnichat | 「LINE 官方帳號、Facebook Messenger 等渠道…自動行銷旅程」 — [商店頁](https://apps.shopline.tw/zh-hant/apps/omnichat) | ❌ LINE / Messenger | — |
| SHOPLINE 廣告服務｜Facebook 廣告代操 | 「Messenger 訂單通知」 — [商店頁](https://apps.shopline.tw/zh-hant/apps/facebook-ads-agent-service) | ❌ Messenger | 洽業務 |
| Auto e-Coupon Delivery | "will send notifications to the admin" — [商店頁](https://apps.shopline.tw/zh-hant/apps/Auto-e-Coupon-Delivery) | ❌ 通知商家後台 | — |

- beBit TECH 在 **2024-03-26** 發表 OmniSegment 的「網頁推播（Web push）」功能，訴求是轉換佔「總流量 80% 以上」的匿名流量。特色有：可設定被拒絕後隔多久重新邀請訂閱（兩段式 opt-in）、對瀏覽商品頁或加入購物車的訪客發出訂閱邀請、訪客登入後把匿名資料合併進會員檔 — [CIO Taiwan 2024-03-26（搜尋摘要）](https://www.cio.com.tw/bebittech-launches-web-push-feature-new-marketing-experience-with-anonymous-traffic-conversion-for-brand/)
- OmniSegment 商店頁列出 SHOPLINE 客戶案例：「許許兒：會員分級推播，許許兒有效提升 74% 營收成長！」「早安健康嚴選商城：精準訊息推播，保健電商開信率提升 4 倍！」。從「開信率」來看，這裡的「推播」至少有一部分是 Email，**不能拿來當 web push 成效** — [OmniSegment 商店頁](https://apps.shopline.tw/zh-hant/apps/bebittechtest)

### Inferences
- 在 SHOPLINE 台灣，「推播」幾乎都是指 **LINE**（Besparks、漸強、take!、Ocard、LINE Beacon、Omnichat）。這一點和題目的提醒一致。
- 唯一的 web push 供應者 OmniSegment 是**企業級 CDP**，要洽業務，主要賣分群與 MA。web push 只是附加渠道，所以商店上**沒有任何自助安裝、低價、專門做 web push 的 App**。這是一個明確的空白。
- Insider 的全球產品其實有 web push，但它在 SHOPLINE 商店頁沒有提到 web push，只寫「LINE & App Push」。研判 Insider 在台灣 SHOPLINE 的主打不是 web push，不過無法確定它在 SHOPLINE 商店上能不能開 web push。

### Gaps
- OmniSegment 的 web push 在 SHOPLINE（shoplineapp）商店上怎麼實作（service worker 放在哪個網域？）、有沒有實際啟用的 SHOPLINE 商家、加購價格：商店頁和新聞摘要都沒寫，cio.com.tw 也無法連線。
- Livebuy「訂閱通知」用的是什麼渠道：搜尋找不到說明，help.livebuy.tv 無法連線。

---

## Q3. 在全部 112 個 App（加上隱藏 App）裡，還有沒有其他通知相關 App（瀏覽器通知、OneSignal、iZooto、Webpushr、PushEngage、PushOwl 等）？

### Takeaway
**沒有。** 112 個 App 的詳情頁 HTML 裡，用 web push、網頁推播、瀏覽器通知、OneSignal、iZooto、Webpushr、PushEngage、PushOwl、service worker、PWA 等字串掃描，**唯一命中的是 OmniSegment**。用 webpush、pushowl 等 slug 直接開網址，全部 404。商店站內搜尋另外找到 7 個沒列在 sitemap 的隱藏 App，其中跟通知有關的只有第一方的「**貨到通知**」（免費），而它用的是 Email，不是推播。

### Cited Findings
- 重新掃描前一輪抓的 112 個詳情頁 HTML（正則：`web ?push|網頁推播|瀏覽器推播|瀏覽器通知|onesignal|izooto|webpushr|pushengage|pushowl|網站推播|桌面通知|推播通知`），**只有 `bebittechtest.html`（OmniSegment）命中** — 來源為前一輪抓的 [各 App 詳情頁](https://apps.shopline.tw/zh-hant/apps)；清單依 [sitemap.xml](https://apps.shopline.tw/sitemap.xml)
- 直接開 `/zh-hant/apps/webpush`、`web-push`、`WebPush`、`pushowl`、`PushOwl`、`push-notification`，全部回 **404**（2026-11-30） — [apps.shopline.tw](https://apps.shopline.tw/zh-hant/apps/pushowl)
- 站內搜尋 `?keyword=` 是模糊比對：搜 push、推播、通知、notification、webpush、瀏覽器、訂閱，每次都會回傳一批不相關的 App（例如 custom、complex-password、openapi 每次都出現），結果裡沒有任何 web push App。搜尋結果中有 **7 個不在 112 清單的隱藏 App**：貨到通知、Smart OMO 會員導購工具、進階目錄、合作夥伴成效中心、AI 智慧商品推薦 PLUS、合併訂單、台灣電子發票服務（Einvoice） — [關鍵字搜尋：推播](https://apps.shopline.tw/zh-hant/apps?keyword=%E6%8E%A8%E6%92%AD)
- 隱藏 App「**貨到通知**」（開發者 EC Apps，SHOPLINE 第一方，客户服務類，標示「免費」）：「顧客可訂閱已售完的商品，在商品補貨後將會通知顧客前來購買」 — [貨到通知](https://apps.shopline.tw/zh-hant/apps/623152a067bc04001e426b3e)。官網功能頁說明這個通知是寄信：「消費者遇到商品售完時可以預先訂閱通知，當有現貨時**系統將自動寄信通知**他們前來購買」 — [SHOPLINE 網店功能介紹](https://shopline.tw/online-store/features)
- PushOwl（目前屬於 Brevo）有上架在 **SHOPLINE 全球版**商店 apps.shopline.com（摘要說是免費），但台灣商店沒有 — [apps.shopline.com/detail/pushowl（搜尋摘要）](https://apps.shopline.com/detail/pushowl)；台灣 slug 404 見上

### Inferences
- **前一輪目錄筆記寫「貨到通知 back-in-stock：0 個」需要修正**：其實有一個隱藏的第一方免費 App，而且官網把「貨到自動通知顧客」列為原生功能（見 Q4），只是渠道是 Email。所以如果要做 web push 的貨到通知，賣點應該是「換成推播渠道」，而不是「補上缺少的功能」。
- PushOwl 這類全球 web push 大廠進了 SHOPLINE 全球版，卻沒進台灣版，這也呼應「兩套系統、兩個 App 生態」的判斷。

### Gaps
- 還有沒有其他既不在 sitemap、也搜不到的隱藏 App，無法窮舉。

---

## Q4. SHOPLINE 原生功能：有沒有內建 web push？品牌 App 推播多少錢？有沒有關於「網頁推播」的說明或部落格文章？

### Takeaway
**SHOPLINE 台灣（shoplineapp）原生沒有 web push。** 廣播中心可以發的渠道是 Email、簡訊、FB Messenger、LINE。棄單提醒走 LINE，貨到通知走 Email。官方的「推播」解法是**品牌 App（Shopper App）**：NT$70,000/年＋開通費 NT$10,000，每月 40 則免費 App 推播。SHOPLINE 集團確實做過 web push 產品「WEBPUSH」，但那是在**全球版（myshopline）**，而且 **2026-07-22 已停止服務**，官方建議改用 PushOwl。台灣官網的定價、模組、功能、FAQ 頁面都找不到「網頁推播 / 瀏覽器通知」。

### Cited Findings
**台灣原生：廣播中心與自動化**
- 「自動化與再行銷模組」**NT$10,000/年**（原價 NT$15,000/年）的內容：「智慧 RFIM 價值模型」「**廣播中心 ( 可發送 Email、簡訊、FB 及 LINE 行銷訊息 )**」「精準再行銷篩選器」「廣播中心發送成效分析」「**未完成購物車結帳 LINE 提醒**」「**貨到自動通知顧客**」「追蹤清單功能」 — [SHOPLINE 功能模組](https://shopline.tw/about/pricing/module)
- 功能頁的描述：「透過廣播中心，你可以在後台直接發送『 Messenger / LINE / Email / 簡訊 』的訊息…推播個人化訊息」（這裡的「推播」指的是這些渠道） — [SHOPLINE 網店功能介紹](https://shopline.tw/online-store/features)
- 「全通路領航員」方案（**NT$88,000/年**，另收開通費 NT$5,000，每月系統流量維護費 1.5% GMV）內含廣播中心與智慧 RFIM — [SHOPLINE 方案費用](https://shopline.tw/about/pricing)
- 研究者 2026-11-30 檢查：定價、功能模組、網店功能、FAQ、新聞稿、訂單管理這些頁面，搜尋「推播 / push / 通知 / PWA / 瀏覽器」，**只找到 App 推播、廣播中心、Email/SMS 通知，沒有 web push** — [方案費用](https://shopline.tw/about/pricing)、[功能模組](https://shopline.tw/about/pricing/module)、[網店功能](https://shopline.tw/online-store/features)、[FAQ](https://shopline.tw/faq/features)

**台灣原生：品牌 App（Shopper App）**
- 「品牌會員購物 App」**NT$70,000/年**（原價 NT$78,000/年）。功能包含「iOS / Android 雙系統 App 行動購物商城」「App 推播通知」「App 下載 / 瀏覽 / 推播 / 員工推薦等指標數據」。附註：「另須收取一次性開通費 NT$10,000」「可享首兩次免費發布額度…若超過免費發布額度，將按發布次數收取費用 NT$5,000 /次」 — [SHOPLINE 功能模組](https://shopline.tw/about/pricing/module)；方案表標示「可加購 $70,000 / 年 + 設定費 $10,000」 — [方案費用](https://shopline.tw/about/pricing)
- 「Shopper App 提供**每月免費 40 則 App 推播通知**，可即時或於預設日期設定推播通知」「App 推播宣傳活動…轉換率達 7%」（官方說法）。案例：Desire Shop「業績增長將近 70%」「透過 App 新註冊會員佔總註冊會員的 45%」；康鮮 NISORO「訂單數量成長 3 倍」 — [SHOPLINE 品牌會員購物 App](https://shopline.tw/shopper-app)
- 2023-06-08 新聞稿把「品牌專屬 APP『Shopper APP』」列為 2023 上半年的新功能 — [SHOPLINE 新聞稿](https://shopline.tw/news/shopline-app-store)
- 台灣說明中心有〈App 推播使用入門｜Shopper App〉和〈How to Create a Push Notification〉兩篇（只看到搜尋結果標題，403 打不開） — [support.shoplineapp.com 4872610877209（搜尋結果）](https://support.shoplineapp.com/hc/zh-tw/articles/4872610877209-App-%E6%8E%A8%E6%92%AD%E4%BD%BF%E7%94%A8%E5%85%A5%E9%96%80-Shopper-App)；[4877119831193（搜尋結果）](https://support.shoplineapp.com/hc/en-us/articles/4877119831193-How-to-Create-a-Push-Notification)
- 全球版說明中心寫道：Shopper App 推播在「Apps > Shopper App > Push Notification」設定，支援 **5 種自動推播情境**，預設全部關閉 — [Setting Up Push Notifications（搜尋摘要）](https://help.shopline.com/hc/en-001/articles/25315634881049)。Shopper App 也能和 Klaviyo、Bloomreach 串接發推播 — [Klaviyo 集成（搜尋摘要）](https://help.shopline.com/hc/zh-cn/articles/33453393690009)；[Bloomreach（搜尋摘要）](https://help.shopline.com/hc/en-001/articles/33612990250905)

**SHOPLINE 集團的 web push 產品：WEBPUSH（全球版，已停止）**
- 說明文章標題已改為〈Guide to Web Push (Service Discontinued)〉。內容：Web Push App「officially discontinued on **July 22, 2026**」「all push notification features and related backend services have been permanently shut down」，後台已無法登入，建議改用 **PushOwl**（"Go to the SHOPLINE App Store and install PushOwl"），並說明可以向舊訂閱者發「重新訂閱邀請」 — [help.shopline.com 7211569815193（搜尋摘要）](https://help.shopline.com/hc/en-001/articles/7211569815193-Guide-to-Web-Push-Service-Discontinued)；簡中版〈WEBPUSH 使用帮助文档(服务已终止)〉 — [zh-cn（搜尋摘要）](https://help.shopline.com/hc/zh-cn/articles/7211569815193-WEBPUSH-%E4%BD%BF%E7%94%A8%E5%B8%AE%E5%8A%A9%E6%96%87%E6%A1%A3-%E6%9C%8D%E5%8A%A1%E5%B7%B2%E7%BB%88%E6%AD%A2)
- 停止前的功能（舊版說明與部落格，搜尋摘要）：活動推播（標題、圖片、連結，可立即或排程發送）、依標籤分群、自動化推播（**棄單召回、貨到通知、降價通知**）、首次訂閱的 3 則連續歡迎推播、成效儀表板（推播數、點擊、訂閱數、轉換率）。支援 **macOS、Windows、Android** 瀏覽器（摘要沒有提到 iOS）。簡中版說它「不需要取得客戶的手機號碼或電子郵件」 — [SHOPLINE WEBPUSH: An Advanced Push Notification Tool（au.shopline.com，搜尋摘要）](https://au.shopline.com/blog/shopline-webpush-advanced-push-notification-tool)；[Guide to Web Push（搜尋摘要）](https://help.shopline.com/hc/en-001/articles/7211569815193-Guide-to-Web-Push)
- 同一系統的其他說明也證實這是全球版：Wishlist／到貨提醒文章寫的是 OS 3.0 / OS 2.1 主題的 App Block 設定 — [Wishlist: Back-in-Stock（搜尋摘要）](https://help.shopline.com/hc/en-001/articles/16897042769049-Wishlist-Back-in-stock-campaign)

### Inferences
- 台灣 SHOPLINE 官方的「推播」路線是 **LINE（廣播中心、棄單提醒）加上付費品牌 App**。品牌 App 第一年至少 NT$80,000，之後每年 NT$70,000，只適合中大型品牌。所以 web push 可以定位成**「不必做 App 的平價推播渠道」**，對象是買不起或不想做 Shopper App 的中小商家。
- **需要提醒報告撰寫者的風險訊號**：SHOPLINE 集團自己在全球版做了 web push，並在 2026-07-22 收掉，改推第三方 PushOwl。收掉的原因沒有公開資料。可能是使用率不高，也可能只是策略上把非核心工具交給生態夥伴。不管哪一種，都說明 SHOPLINE 不太可能在短期內為台灣版自建 web push。但也可能表示 web push 在 SHOPLINE 商家中的需求有限。
- WEBPUSH 停止時的訂閱者遷移方式是「發重新訂閱邀請」，表示訂閱無法直接搬家（因為訂閱綁在 origin 和 service worker 上）。新進者要從零累積訂閱名單。

### Gaps
- SHOPLINE 台灣系統過去有沒有上架過 WEBPUSH：目前商店沒有，slug 也是 404，但無法查證歷史紀錄。
- WEBPUSH 停止前的價格、商家數：搜尋找不到。
- Shopper App 在台灣支援哪些自動推播情境（全球版說明寫 5 種）、超過 40 則之後怎麼收費：support.shoplineapp.com 403，台灣頁面沒有寫。
- support.shoplineapp.com 上有沒有任何提到「網頁推播」的文章：無法直接搜尋該站。WebSearch 只找到 Shopper App 推播文章，沒找到網頁推播文章。

---

## Q5. 第三方在技術上能不能幫 SHOPLINE 台灣商店加上 web push？（service worker / manifest 能不能放在商店網域）

### Takeaway
**台灣系統（shoplineapp）目前沒有找到公開證據，顯示 App 或商家能在商店網域放 service worker 檔或 manifest。** App 能用的前台介入方式，看得到的只有「App Widget」（嵌入頁面或商品頁區塊）。相對地，**全球版（myshopline）有明確的途徑**：Theme App Extension 的 App Embed Block、Script Tag API、可以在主題的 public/assets 目錄放 `sw.js`（依第三方文件）。而且 SHOPLINE 自己做過 WEBPUSH、PushOwl 也已上架。OmniSegment 宣稱在 SHOPLINE 台灣提供網頁推播，所以研判有某種做法，可能是自訂程式碼加上供應商網域或彈窗訂閱，**但沒有找到實作細節**。這是進場前**必須先做 PoC 驗證的第一大技術風險**。

### Cited Findings
- 規格前提：service worker 必須先註冊才能控制頁面，作用範圍（scope）由 script 所在的目錄決定，也就是必須和商店頁面**同源**才能涵蓋整個商店 — [web.dev：Service workers（搜尋摘要）](https://web.dev/learn/pwa/service-workers?hl=zh-tw)
- **台灣系統的 App 介入點**：商店 JSON 有 `app_widget_supported_themes_for_merchant`、`all_app_widget_supported_pages` 欄位。112 個 App 中只有 3 個使用 App Widget（infFITS、Instagram 用戶口碑內容牆、Livebuy），可用頁面只有 `page`、`products`、`one-page-stores` — [前一輪抓取的 apps_detail.json；例：Livebuy](https://apps.shopline.tw/zh-hant/apps/livebuy)
- **台灣系統的 OAuth 權限**：Eagleeye CDP 安裝連結的 scope 清單包括 `themes`、`storefront/oauth_applications`、`storefront_tokens`、`metafields`、`app_metafields`、`event_trackers`，以及 **`push_notifications`**。清單裡**沒有**類似 Shopify `script_tags` 或檔案上傳的權限名稱。`push_notifications` 的用途沒有公開說明（研判和 Shopper App 推播有關，未證實） — [Eagleeye CDP 商店頁（安裝連結）](https://apps.shopline.tw/zh-hant/apps/eagleeyecdp)
- 台灣系統的開發者文件（readme.io）提醒，購物車與結帳頁改版「may impact existing **storefront app extensions**」（表示有前台擴充機制，但文件內容無法連線讀取） — [shopline-developers.readme.io（搜尋摘要）](https://shopline-developers.readme.io/docs/important-reminder-potential-breaking-change)
- **全球版（myshopline）的對照**：App Embed Block 會被注入在 `</head>` 與 `</body>` 之前，官方建議新 App 使用 theme app extensions — [developer.shopline.com Theme app extension（搜尋摘要）](https://developer.shopline.com/docs/online-store-3-0-themes/integrate-apps-with-themes/theme-app-extension/overview)。OS 1.0 主題可以用 Script Tag API — [Script Tag APIs（搜尋摘要）](https://developer.shopline.com/docs/themes-2-0/integrate-apps-with-themes/other-integration-methods/script-tag-ap-is)。第三方文件教 SHOPLINE 商家上傳 SW：「OS 3.0: Create a new sw.js file in the public directory；OS 2.1: Create a new sw.js file in the assets directory」 — [sitepower-docs：shopline upload sw（第三方，搜尋摘要）](https://sitepower-docs.pages.dev/en/shopline-upload-sw)
- 全球版說明中心有「自定义代码」App，可以加入追蹤程式碼，並選擇套用在 PC 或行動版 — [help.shopline.com 900004299406（搜尋摘要）](https://help.shopline.com/hc/zh-cn/articles/900004299406)
- 研究者沒能直接檢查台灣商店前台，因為 *.shoplineapp.com 與商家自有網域在本 session 都無法連線，所以**沒有驗證**台灣商店根目錄能不能放 `/sw.js`、`/manifest.json`，或平台本身有沒有提供 manifest。shopline.tw 是官網，不是商店前台，探測結果不能當證據

### Inferences
- 要在台灣 SHOPLINE 做 web push，技術上有三條路，**都要先驗證**：
  1. **最佳**：和 SHOPLINE 合作，由平台在商店網域提供 service worker 的掛載點（像全球版 WEBPUSH 那樣由平台處理）。這需要商務 BD，也可能受 SHOPLINE 收掉自家 WEBPUSH 的策略影響。
  2. **次佳**：透過 App Widget 或商家的「自訂程式碼／追蹤代碼」載入 SDK，把 service worker 放在**供應商子網域**，用彈窗視窗完成訂閱（OneSignal 舊式 subdomain 模式的做法）。缺點：通知來源顯示的是供應商網域，訂閱率較低，而且 iOS 的 web push 需要把 PWA 加到主畫面，這條路基本上做不到。
  3. 如果台灣主題允許上傳任意檔案，或允許自訂路徑（尚未證實），才能做到同源 SW。
- OmniSegment 已經宣稱提供 web push，可以把它的 SHOPLINE 客戶前台當成技術偵察對象，看它註冊在哪個網域的 service worker。
- 對「同時做 SHOPLINE＋CYBERBIZ」的計畫來說，**SHOPLINE 台灣的技術可行性還沒確認**。這是商業評估之前必須先過的門檻。

### Gaps
- 台灣 SHOPLINE 主題能不能上傳根目錄檔案、App 能不能注入全站 script、`push_notifications` scope 代表什麼：需要 support.shoplineapp.com、shopline-developers.readme.io 的文件，或實際用一個測試商店驗證，本輪都無法連線。
- OmniSegment 在 SHOPLINE 商店上的 web push 實作方式（同源還是子網域）：沒有資料。
- SHOPLINE 台灣前台是否原生支援 PWA 或 manifest（攸關 iOS web push）：搜尋找不到。
