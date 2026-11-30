# 先攻三塊空白：Shopify 熱門功能移植台灣

最值得照搬的，不是 Shopify 上最熱門的功能本身，而是「在 Shopify 很熱門、但 SHOPLINE 和 CYBERBIZ 既沒有第三方 App、平台也沒有內建」的那幾類。依 2026 年 11 月 30 日直接盤點三個市集的結果，第一順位是三款：**商品頁客製選項加尺寸表**（Shopify 上該類前五名 App 合計 15,385 則商家評論，兩個台灣市集都是 0 款）、**用 LINE 發送的到貨通知、預購與願望清單**（Shopify 合計約 16,746 則，兩個台灣平台各自只內建一半），以及**平價、商家自己就能操作的搜尋引擎優化與 AI 搜尋優化工具**（18,333 則，台灣目前只有月費 2 萬元起的企業方案和代操服務，也就是由廠商代為執行的人工服務）。商品評價是 Shopify 上需求最大的類別（72,807 則），但兩個平台都已內建基本評價，SHOPLINE 上也有 Tagnology 以年費 NT$26,880 起經營，新 App 必須做得明顯更好，所以列為第二波，和配合台灣「七天鑑賞期」的退換貨自助入口一起做。這兩個台灣市集本質上比較像「企業方案目錄」，而不是自助式 App 商店：SHOPLINE 公開的 112 款中有 46 款是官方或集團自製、60% 只寫「聯絡我們」；CYBERBIZ 的 222 筆裡將近一半是代操服務，真正能經商家授權讀寫商店資料的 App 只有 41 款。LINE 會員經營、AI 客服、顧客資料整合、進銷存、廣告代操這些類別已經擠滿，反而是免費起步、明碼標價、月費幾百元的小工具幾乎沒人做。收費建議沿用 Shopify 的主流做法（各類別前五名 App 有 74% 提供免費方案），採「永久免費方案＋每月 NT$290–1,490 的固定級距＋年繳折扣」，不要按成交額抽成；但上架前要先和 SHOPLINE 談妥它另向商家收取的開通費與維護費，否則低價 App 會被這筆費用壓垮。技術上兩個平台都能把 App 的按鈕或區塊插進消費者看到的商店頁面（CYBERBIZ 也有，只是沒有公開文件），但都要先簽夥伴合約才拿得到；兩個市集也都不公開安裝數，本文的需求判斷以 Shopify 上的評論數作為間接指標。

## Shopify 評論數畫出需求地圖：評價一家獨大，商品頁與通知類緊追在後

Shopify 不公布安裝數，所以本文用「每個功能類別裡，評論數最多的前五名 App 的評論合計」來間接估計需求（這裡的評論是商家給 App 的評分留言）。所有數字都在 2026 年 11 月 30 日直接從 apps.shopify.com 讀取。評論數不等於安裝數：會在 App 內主動邀請評分的開發者會被高估，Shopify 自家 App 則常被低估，但拿來比較類別之間的相對熱度已經足夠 ([Shopify 商品評價分類](https://apps.shopify.com/categories/marketing-and-conversion-social-trust-product-reviews/all))。

| 排名 | 功能類別 | 前五名 App 評論合計 | 類別龍頭（評論數） | 龍頭占前五名比例 |
|---|---|---|---|---|
| 1 | [商品評價](https://apps.shopify.com/categories/marketing-and-conversion-social-trust-product-reviews/all) | **72,807** | Judge.me（50,993） | 70% |
| 3 | [彈窗名單收集](https://apps.shopify.com/categories/store-design-notifications-pop-ups/all) | 19,724 | Pop Convert（8,700） | 44% |
| 4 | [組合與數量折扣](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-product-bundles/all) | 18,907 | Kaching Bundles（6,960） | 37% |
| 5 | [頁面編輯器](https://apps.shopify.com/categories/store-design-storefronts-page-builder/all) | 18,765 | PageFly（5,937） | 32% |
| 6 | [SEO（搜尋引擎最佳化，讓商品更容易被 Google 搜到）](https://apps.shopify.com/categories/store-design-site-optimization-seo/all) | 18,333 | Booster SEO（5,491） | 30% |
| 7 | [訂閱制](https://apps.shopify.com/categories/selling-products-payments-subscriptions/all) | 17,981 | Appstle（9,401） | 52% |
| 8 | [到貨通知](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-stock-alerts/all) | 16,252 | Kbite（4,507） | 28% |
| 9 | [電子報](https://apps.shopify.com/categories/marketing-and-conversion-marketing-email-marketing/all) | 15,666 | Shopify Messaging（4,980） | 32% |
| 10 | [商品客製選項](https://apps.shopify.com/categories/selling-products-custom-products-product-variants/all) | 15,385 | Globo（5,365） | 35% |
| 11 | [預購](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-pre-orders/all) | 13,898 | Notify Me!（4,076） | 29% |
| 12 | [物流追蹤](https://apps.shopify.com/categories/orders-and-shipping-orders-order-tracking/all) | 11,536 | 17TRACK（4,642） | 40% |
| 14 | [會員點數](https://apps.shopify.com/categories/marketing-and-conversion-customer-loyalty-loyalty-and-rewards/all) | 11,457 | Smile（4,715） | 41% |
| 31 | [退換貨](https://apps.shopify.com/categories/orders-and-shipping-returns-and-warranty-returns-and-exchanges/all) | 3,690 | AfterShip Returns（1,550） | 42% |
| 34 | [願望清單](https://apps.shopify.com/search?q=wishlist&sort_by=popular) | 2,738 | Swym（1,477） | 54% |
| 35 | [尺寸表](https://apps.shopify.com/search?q=size+chart&sort_by=popular) | 2,549 | Kiwi（1,246） | 49% |

商品評價遙遙領先，Judge.me 一家就有 **50,993 則評論、占前五名合計的 70%**，是典型一家獨大的類別 ([Judge.me](https://apps.shopify.com/judgeme))。排第二的「多通路銷售」（43,389 則，表中略去）看似熱門，其實主要靠 TikTok、Meta、Google 這些通路自家的 App 撐起來，扣掉之後只剩 9,188 則，第三方很難複製 ([Shopify 多通路分類](https://apps.shopify.com/categories/sales-channels-selling-online-marketplaces/all))。真正的主力是 1.5 萬到 2 萬則的第二梯隊：彈窗名單收集、組合折扣、頁面編輯器、SEO、訂閱制、到貨通知、電子報與商品客製選項。其中到貨通知（龍頭只占 28%）、SEO（30%）、頁面編輯器（32%）沒有絕對霸主，新進者比較容易切入。退換貨、願望清單、尺寸表在 Shopify 上排在尾段，但這些功能常被打包進其他 App 一起賣，數字偏低不代表沒有需求。

成功 App 的長相非常一致。在本次統計的各類別前五名（共 176 款不重複的 App）中，**130 款（74%）提供免費方案**，114 款（65%）拿到 BFS 標章（Built for Shopify，Shopify 官方依效能與設計審核的品質認證），第一個付費級距多半落在每月 5–30 美元。例如到貨通知龍頭 Kbite 是免費、5、9、19 美元四級，商品客製選項龍頭 Globo 是免費、9.9、19.9 美元三級 ([Kbite](https://apps.shopify.com/cartbite)；[Globo Product Options](https://apps.shopify.com/product-options-pro))。另一個值得注意的現象是「平台內建」不等於「App 沒市場」：Shopify 自家的組合 App 只有 2.9 顆星、562 則評論，自家訂閱 App 3.8 顆星、934 則評論，第三方的 Kaching Bundles 卻有 6,960 則、Appstle 訂閱有 9,401 則 ([Shopify App Store 首頁](https://apps.shopify.com/))。內建功能如果陽春，仍然有人願意付費買更好的版本，只是門檻比完全空白的類別高。

至於繁體中文版的 Shopify App Store，加上 `?locale=zh-TW` 只是把介面翻成中文，熱門清單和分類排序都跟英文版一模一樣，沒有台灣專區 ([Shopify 繁中首頁](https://apps.shopify.com/?locale=zh-TW))。專為台灣做的 App 規模都很小，龍頭「Ako Taiwan CVS Pickup Einvoice」（超商取貨加電子發票）只有 **157 則評論**，月費 29–49 美元，顯示 Shopify 上的台灣商家通常是「全球通用 App 加一個在地物流與發票 App」的組合 ([Ako](https://apps.shopify.com/taiwan-shipping))。更關鍵的是，好幾個類別的龍頭不支援繁體中文：Loox、Klaviyo、Pop Convert、Appstle 完全沒有中文，Globo 商品選項、Booster SEO、Kaching、BOGOS、Smile 只有簡體中文 ([Globo](https://apps.shopify.com/product-options-pro)；[Booster SEO](https://apps.shopify.com/booster-apps-seo-optimizer))。繁中介面、以 LINE 為通知管道、新台幣定價，本身就是在地版的差異點。

## 台灣兩大市集是企業方案目錄，自助型小工具幾乎空白

SHOPLINE 台灣擴充功能商店在 2026 年 11 月 30 日公開列出 **112 款** App，網站地圖和分頁清單完全一致 ([SHOPLINE 網站地圖](https://apps.shopline.tw/sitemap.xml))。其中 **46 款（41%）是 SHOPLINE 自製或集團產品**，包括 10 個語言包和 9 個 LINE 與廣告代操服務；再扣掉搬站、商標代辦等服務型項目，真正由第三方開發、可以安裝的軟體大約只有 60 款。收費方面，免費 18 款、付費 94 款，而 **67 款（60%）在卡片上只寫「聯絡我們」**；有公開價格的第三方 App 換算成月費，中位數約 NT$2,400–2,500，多半要簽年約 ([SHOPLINE 免費篩選](https://apps.shopline.tw/zh-hant/apps?pricing_mode=free)；[付費篩選](https://apps.shopline.tw/zh-hant/apps?pricing_mode=recurring))。商店沒有評分、評論數或安裝數，首頁「本月熱門擴充功能」以免費的官方工具為主（聊天小工具、訂單狀態自動化、OneShip 物流），第三方只有免費的 Zotabox 和少數幾家擠進去 ([SHOPLINE 擴充功能商店首頁](https://apps.shopline.tw/zh-hant))。

CYBERBIZ App Market 則是透過官方網頁背後使用的同一支資料接口全量取得，共 **222 筆**。數量看起來比 SHOPLINE 多，組成卻更偏服務：軟體或平台 108 筆、代操或顧問等服務 105 筆、廣告流量 9 筆。**只有 41 筆是 OAuth 型 App**（OAuth 是一種授權流程：商家在平台上按「同意」，App 就能在限定範圍內讀寫商店資料，不必拿到商家帳密），其餘 179 筆只是把按鈕導到廠商官網的介紹頁，而且 **116 筆（52%）只能洽詢或填表** ([CYBERBIZ App 清單資料](https://api-appstore.cyberbiz.io/api/applications?per_page=100&page=1))。數量也被少數廠商撐大：Feversocial 一家就把互動遊戲拆成 19 個模組分別上架，台北數位有 10 筆、圖靈數位 9 筆。

兩邊擁擠的地方高度重疊。SHOPLINE 的「市場推廣」「轉換優化」兩類各有 40 多款，幾乎都是 CDP（顧客資料平台，把網站、門市、LINE 的會員資料整併後做分群行銷）、LINE 對話式行銷、AI 客服、會員 CRM（顧客關係管理系統）與廣告代操；ERP（進銷存、會計等後台管理系統）與多通路訂單整合也有約 15 款 ([SHOPLINE 市場推廣分類](https://apps.shopline.tw/zh-hant/apps?category_ids=62cb9ee3abf3b100746dd514))。CYBERBIZ 依研究員人工歸類的功能，則是廣告投放 31 筆、LINE 經營與會員 20 筆、數據報表 20 筆、互動遊戲 19 筆、代營運 18 筆、網紅與聯盟行銷 18 筆、SEO 17 筆 ([CYBERBIZ App 清單資料](https://api-appstore.cyberbiz.io/api/applications?per_page=100&page=1))。CYBERBIZ 自己也在把熱門類別收回來自己經營：2025 年 10 月推出 AI 客服 CHAT BOX、全通路管理 CHANNEL BRIDGE 和跨境物流 EXPRESS ([工商時報](https://www.ctee.com.tw/news/20251017701820-430502))。

下表把 Shopify 熱門類別逐一對照兩邊現況。「原生」指平台方案本身內建的功能。SHOPLINE 的原生功能（標＊者）出自第一輪研究的搜尋摘要，本輪因官方說明中心擋住讀取而未能重新查證，可信度較低；CYBERBIZ 的原生功能出自本輪直接讀取的官方方案比較表。表中的「11 選 2」是 CYBERBIZ plus 系列方案（專業版+、進階版+、高手版+）的「精選自由配」：11 項進階功能只能免費挑 2 項，企業版才全部內含 ([CYBERBIZ 方案比較](https://www.cyberbiz.io/pricing/compare/))。

| Shopify 熱門類別（前五名評論合計） | SHOPLINE 現況 | CYBERBIZ 現況 | 判斷 |
|---|---|---|---|
| 商品評價（72,807） | 原生基本評價＊；第三方只有 Tagnology，年費 NT$26,880–46,880 | 原生「商品評價留言」，但前台星等顯示與匯出限企業版；222 筆中沒有評價 App | 原生有，缺平價強化版：**第二波** |
| 彈窗名單收集（19,724） | Zotabox（免費）等 4 款，以引導加 LINE 好友為主 | Zotabox、ChiChat、Zeals | 已有免費選手：不做 |
| 組合與數量折扣（18,907） | 原生任選優惠、加購品、贈品＊；Zotasell 免費 | 原生任選折扣（可多層級）、加價購、組合品（11 選 2） | 原生強：不做 |
| 頁面編輯器（18,765） | 原生 SHOP Builder（限部分版型）＊；第三方 0 款 | 原生拖拉編輯加自訂程式碼；只有設計代工服務 | 開發重：觀察 |
| SEO（18,333） | 只有 awoo，洽詢制企業方案 | 17 筆，多為代操；工具型多是導流介紹頁 | 缺自助軟體：**第一波** |
| 訂閱制（17,981） | 官方「定期購」 | 原生定期訂購（11 選 2） | 原生且牽涉金流：不做 |
| 到貨通知＋預購（合併 16,746） | 到貨通知 0 款（原生與否未查證）；預購為原生＊加官方工具 | 到貨通知原生；預購 0 款、方案表也沒列 | 兩邊各缺一半：**第一波** |
| 電子報（15,666） | 原生廣播中心＊加集團 Smart Push（免費） | 原生行銷自動化加飛信等 | 擁擠：不做 |
| 商品客製選項（15,385） | 0 款 | 0 款；原生只有色票 | 雙邊空白：**第一波** |
| 物流追蹤頁（11,536） | Tracker（消費者用 App）、OneShip | 原生貨態自動更新；沒有品牌化追蹤頁 | 併入通知包 |
| 會員點數（11,457） | 原生 5 級會員與點數＊，加 Ocard、Omnichat、MantaGO 等 | 原生點數與無限分級，加 Ocard 等 | 擁擠：不做 |
| 線上客服（10,878） | 官方聊天小工具加 8 家第三方 | 8 家第三方加官方 CHAT BOX | 擁擠：不做 |
| B2B 批發，即賣給經銷商與企業客戶（4,399） | 0 款 | 原生會員專屬價（11 選 2）、代客下單 | 觀察 |
| 退換貨（3,690） | 0 款 | 原生後台自動退款；沒有自助入口 | 台灣法規加分：**第二波** |
| 願望清單（2,738） | 0 款 | 0 款、方案表也沒列 | 併入通知包 |
| 尺寸表（2,549） | 只有 infFITS AI，年費 NT$23,040 起 | 只有 infFITS AI，洽詢 | 併入商品頁工具包 |

表內 SHOPLINE 資料見 [Tagnology 評論口碑牆](https://apps.shopline.tw/zh-hant/apps/tagnology-review)、[infFITS](https://apps.shopline.tw/zh-hant/apps/inffits_oauth)、[Zotasell](https://apps.shopline.tw/zh-hant/apps/zotasell-ai-smart-upsell)、[awoo GEO/SEO](https://apps.shopline.tw/zh-hant/apps/awoo-geo-seo)、[定期購](https://apps.shopline.tw/zh-hant/apps/product-subscription) 與[商品評價說明](https://support.shoplineapp.com/hc/en-us/articles/360036254251-How-to-Set-Up-and-Manage-Product-Reviews)；CYBERBIZ 資料見[方案比較表](https://www.cyberbiz.io/pricing/compare/)與[到貨通知說明](https://help.cyberbiz.io/ec/products/engagement/setup-back-in-stock-notifications/)。

這張表的重點是三種空白。第一種是「兩邊都沒有」的真空白：商品客製選項（刻字、上傳圖檔、自訂文字欄位、依選項加價）和願望清單。第二種是「一邊內建、另一邊沒有」：CYBERBIZ 內建到貨通知但沒有預購工具，SHOPLINE 內建預購但市集裡沒有任何到貨通知 App。第三種是「有需求，但只有企業級方案或人工服務」：SEO、尺寸表、評價強化，台灣現有的選擇是月費兩萬元起的 awoo、年費兩萬多元的 infFITS 和 Tagnology，Shopify 上對應的龍頭卻都免費起跳 ([CYBERBIZ 上的 awoo](https://appmarket.cyberbiz.io/application/9d4401f4-c7ef-4c2c-a6b1-5b643b47271c)；[SHOPLINE 上的 infFITS](https://apps.shopline.tw/zh-hant/apps/inffits_oauth))。要特別提醒的是，SHOPLINE 是否已內建到貨通知與願望清單，本輪無法查證，動工前必須先向官方確認。

## 在地化決定產品長相：LINE 取代簡訊，超商、發票與七天鑑賞期是基本配備

Shopify App 的通知幾乎都靠 Email 和簡訊，台灣版要改成 LINE 優先。LINE 在台灣每月活躍用戶約 2,200 萬人、滲透率約 93%，官方帳號有 340 萬個 ([數位時代](https://www.bnext.com.tw/article/91351/line-taiwan-make-every-conversation-become-the-deal.))。LINE 官方帳號（LINE OA）自 2026 年 11 月 1 日起調漲，中用量方案月費 NT$1,000、含 3,000 則訊息，高用量方案 NT$1,400、含 6,000 則，超額每則 NT$0.15–0.20，一對一聊天與自動回覆則不計費 ([LINE Biz-Solutions](https://tw.linebiz.com/column/LINEOA-2026-Price-Plan/))；相較之下，簡訊每則約 NT$0.7 起 ([三竹資訊](https://www.mitake.com.tw/product_2.aspx?t=sms))，中文超過 70 字還要算兩則 ([Labspace 簡訊計費說明](https://sms.labspace.com.tw/guides/sms-pricing-guide))。LINE 漲價會讓商家想減少群發、改用「特定事件觸發的單則訊息」，而到貨通知、預購出貨提醒正是這類訊息，這是 LINE 版通知包最有說服力的賣點。已有開發者在 Shopify 上推出針對台灣、附「LINE 包裹送達通知」的物流 App（2026 年 11 月 17 日上架），代表業者已經把 LINE 當成台灣的預設通知管道 ([簡單物流](https://apps.shopify.com/easy-logistics-tw))。本節的台灣市場數字多來自第一輪研究的搜尋摘要，研究員未能逐頁讀取原文，正式引用前宜再核對。

物流與發票方面，超商取貨的使用率達 75.2%，高於宅配的 54.7% ([自由財經](https://ec.ltn.com.tw/article/breakingnews/5504591))，每筆訂單也都必須開立電子發票。這兩項在 SHOPLINE 和 CYBERBIZ 都是平台內建，本身不是 App 的機會，但任何碰到訂單的 App 都必須跟它們配合。受影響最直接的是退換貨：消保法第 19 條規定網購享有七天無理由解約權，退貨運費由賣家負擔，生鮮、客製化商品等例外必須事先揭露 ([興望法律](https://bhlaw.com.tw/consumer-protection-act-article-19-7-day-cooling-off-period-returns-exceptions-online-vs-physical-stores/))。所以台灣版的退換貨入口不能照搬 Shopify 的美國寄件標籤，而要處理超商退貨物流與發票作廢、折讓；商品客製選項 App 則可以順手幫商家在商品頁自動標示「客製商品不適用七天鑑賞期」，這是全球版不會有的在地功能。

評價的在地版本也不一樣。蝦皮在 2026 年 12 月 11 日再度調高賣家費用，持續把品牌推向經營自己的官網 ([蝦皮賣家中心](https://seller.shopee.tw/edu/article/28804))，但台灣買家累積的評價大多留在蝦皮上，EasyStore 已經提供把蝦皮評價匯入官網的功能 ([EasyStore](https://support.easystore.co/zh-tw/article/44cq6j2m55qu6lo854mp44cr55si5zob6kmv57sa5yqf6io9-4dp8hw/))；資策會 MIC 的調查也顯示 **30.7%** 的消費者想要 AI 評論摘要 ([工商時報](https://www.ctee.com.tw/news/20260630701646-430503))。缺貨則是到貨通知最直接的理由：BOXFUL 白皮書指出 **29.5%** 的消費者曾因缺貨而流失 ([PCDIY](http://www.pcdiy.com.tw/detail/29640))。

商家對兩個平台最常見的抱怨之一，是可以自己調整的地方太少。有 PTT 賣家形容 SHOPLINE「每個賣家版面都 87% 相似」，評測網站也指出它的 SEO 設定有限 ([PTT e-seller](https://pttcareers.com/e-seller/1NtPAmt5)；[HostsWP](https://hostswp.com/shopline-review-pros-cons/))。同時 AI 搜尋正在變成新的流量入口：SHOPLINE 自稱 2026 上半年旗下全球商家來自 AI 管道的流量年增 15 倍、訂單年增 35 倍，並在 6 月推出官方 MCP（讓 ChatGPT、Claude 等 AI 助理直接呼叫平台功能的標準接口）([工商時報](https://www.ctee.com.tw/news/20261018700442-430502))。這些是公司自行公布的數字，但方向很清楚：GEO（讓 AI 搜尋與聊天機器人更容易讀懂、引用商店內容的優化）會成為 SEO 工具的新賣點。

最後是資安。CYBERBIZ 在 2026 年 10 月 31 日發現訂單資料遭異常存取，到 11 月 8 日已有 6 家上市櫃公司發布重大訊息 ([工商時報](https://www.ctee.com.tw/news/20261109701978-430503))，個資法修正案也已在 2025 年 10 月三讀通過、加重外洩通報義務 ([中央社](https://www.cna.com.tw/news/aipl/202510170211.aspx))。新 App 應該只申請必要的資料權限、不保存用不到的個資，並把這點寫進上架說明；平台在這次事件後審核第三方 App 也可能變嚴（推論）。至於多語翻譯與 Cookie 同意橫幅，Shopify 上分別有 7,028 與 7,226 則評論，但主要服務跨境銷售與歐盟法規，台灣內需有限，不列入優先。

## 技術上做得到，但前台入口要簽約才拿得到

Shopify 的熱門 App 大多需要兩種能力：在後台讀寫訂單與商品資料，靠的是 API（應用程式介面，讓兩套系統互相讀寫資料的接口）；以及前台嵌入，也就是把 App 的按鈕、區塊或彈窗插進消費者看到的商店頁面。兩個台灣平台這兩種能力都有，但入口都不公開。

SHOPLINE 上的每個 App 都是在 developers.shoplineapp.com 註冊的 OAuth 應用程式，安裝時走標準授權流程。112 款中有 **20 款宣告支援特定網店版型**，代表它們會在前台注入元件（例如 Tagnology、Zotabox、infFITS、Livebuy），另有 12 款以「後台內嵌」方式運作 ([SHOPLINE 商店列表頁](https://apps.shopline.tw/zh-hant/apps)；[Instagram 用戶口碑內容牆](https://apps.shopline.tw/zh-hant/apps/instagram-feed))。開發文件放在需要密碼的開發者中心（Developer Center），要先聯絡 SHOPLINE 的 App 合作團隊才能取得 ([SHOPLINE Developer Center](https://shopline-developers.readme.io/docs/get-started))。一個重要的不確定因素是方案門檻：漸強實驗室的串接說明指出，SHOPLINE 商家要有包含 Open API（SHOPLINE 對外開放的資料接口）的高階方案才能串接 ([漸強實驗室說明](https://crescendolab.zendesk.com/hc/zh-tw/articles/36619431030809))；從擴充功能商店安裝的 App 是否也受這個限制，公開資料看不出來，必須直接問清楚，因為它決定了 App 能賣給多少商家。

CYBERBIZ 這邊要更正一個常見的誤解：它**確實有前台注入機制**，只是沒有公開文件、只開放給簽約夥伴。夥伴後台的 App 設定有 `js-event` 和 `theme-section` 兩種類型，開發者上傳一支 JavaScript 程式檔（在網頁上執行的程式），平台就會把它載入商店前台，功能上相當於 Shopify 的前台腳本加佈景主題區塊 ([CYBERBIZ 夥伴後台程式碼](https://appmarket.cyberbiz.io/_next/static/chunks/pages/partner/applications/settings/%5BappId%5D-b24279f981ea9e8e.js))。至少 10 款 OAuth App 描述了前台元件，包括 Zotabox 的彈窗與倒數計時、ORCA 在商品頁下方的推薦區、infFITS 的全站浮動入口，infFITS 還明寫「不需要修改佈景主題或程式碼」([infFITS 智慧選物](https://appmarket.cyberbiz.io/application/28a2169a-7e92-45a8-b718-3c5e4f3e4cae)；[ORCA](https://appmarket.cyberbiz.io/application/3de6f1a2-f2ba-46c6-bc23-39b4c9d2e186))。後端 API 的規格相對清楚：社群維護的 SDK（軟體開發套件）整理出 v1 共 181 個路徑、73 種 Webhook（事件通知：訂單成立、庫存歸零時，平台主動把資料推給 App），限制是每秒 5 個請求、每頁最多 50 筆 ([cyberbiz-sdk Webhook 文件](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/webhooks.md)；[CYBERBIZ API 串接指南](https://help.cyberbiz.io/ec/app-market/api-and-webhook-integration-guide/))。方案門檻同樣存在：市集 App 只開放給 plus 系列與企業版，App 頁面還提示「部分應用程式僅支援有 API 的版本」，而 API 在 plus 方案正是 11 選 2 的選配項之一，會跟定期訂購、多語系搶名額 ([CYBERBIZ App 頁](https://appmarket.cyberbiz.io/application/d33112fa-abb6-4acb-8a80-5b06fb2e62bc)；[方案比較](https://www.cyberbiz.io/pricing/compare/))。

下表整理每個候選 App 需要的能力和兩邊的可行性（標＊者為第一輪資料）：

| 候選 App | 需要的平台能力 | SHOPLINE | CYBERBIZ | 動工前必須確認 |
|---|---|---|---|---|
| 商品頁工具包 | 商品頁元件、把選項內容寫進訂單 | 已有 20 款前台 App 先例 | `theme-section` 可插入商品頁區塊 | 購物車能否帶自訂欄位進訂單 |
| LINE 補貨通知包 | 庫存事件、前台按鈕、LINE 推播 | Open API 依授權範圍提供 Webhook＊ | 有缺貨等庫存相關 Webhook | 商家需自備 LINE 官方帳號的發訊接口 |
| 自助 SEO／GEO | 讀寫商品 SEO 欄位、輸出商品資料檔（feed，提供給 Google 購物等通路的商品清單） | 需取得 Open API 權限 | 商品與部落格 SEO 欄位可讀寫、有商品資料檔接口 | 結構化資料（讓搜尋引擎讀懂價格、評價的標記）需要前台注入 |
| 評價升級版 | 前台評價元件、訂單完成後邀請評價 | 原生評價可用試算表批次匯入＊ | 公開規格沒有評價讀寫接口 | 需自建評價資料庫 |
| 退換貨入口 | 退貨事件、物流、發票折讓 | 未知 | 有退貨申請 Webhook 與退貨接口 | 超商退貨物流與發票串接 |

這張表也說明了組合折扣為什麼不在名單上。Shopify 的折扣類 App 能透過官方的結帳擴充機制直接改價格，但兩個台灣平台都沒有公開類似的結帳改價入口，第三方只能用 API 去建立平台原生的折扣活動 ([cyberbiz-sdk v1 規格](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/cyberbiz-openapi-v1.yaml))，等於只是在原生功能外面多包一層介面，價值有限。

上架與收費規則同樣不透明。SHOPLINE 的合作頁只有聯絡表單（partnerstw@shopline.com），沒有公開分潤比例、審核標準或上架費 ([SHOPLINE 合作夥伴](https://shopline.tw/cooperate))；2024 年推出的「一鍵訂閱」讓部分 App 能在商店內完成安裝、付款與自動續訂，官方說上架時間最快一週 ([SHOPLINE Partner Summit 2024](https://shopline.tw/news/shopline-partner-summit-2024))。要特別注意的是，SHOPLINE 會向商家另收第三方 App 的費用：RACCOON AI 頁面明寫商家須向 SHOPLINE 支付年維護費 NT$5,000 或月維護費 NT$450，另有至少 10 款 App 的後台資料列出**開通費 NT$3,000–5,000、年維護費 NT$3,000–5,500** ([RACCOON AI](https://apps.shopline.tw/zh-hant/apps/raccoonai-install-official)；[Ocard](https://apps.shopline.tw/zh-hant/apps/ocard-crm-system))。這對年費數萬元的企業方案影響不大，卻會讓一款月費 NT$290 的小工具，第一年總成本膨脹到原價的約 2.7 到 3.4 倍。CYBERBIZ 的流程是填表、資格審核、洽談、簽約、技術對接，收益寫的是「API 分潤、專案分潤或聯合行銷補助」，夥伴還分免費與付費級別，同樣沒有公開比例 ([CYBERBIZ 合作夥伴](https://www.cyberbiz.io/partners/))；公開資料看不到平台代收款的機制，現有夥伴大多在平台外自行收費。

## 優先順序：三款先做、兩款第二波，擁擠區別碰

綜合需求、缺口、在地化、競爭與技術可行性，建議順序如下：

| 順序 | App 構想 | 主要依據 | 先上哪個平台 | 建議收費（每月） |
|---|---|---|---|---|
| 1 | 商品頁工具包：客製選項＋尺寸表＋商品頁分頁 | Shopify 15,385＋2,549 則；兩個市集 0 款 | SHOPLINE，再上 CYBERBIZ | 免費（5 個商品）／NT$290／NT$590 |
| 2 | LINE 補貨通知包：到貨通知＋預購＋願望清單＋出貨提醒 | Shopify 16,746＋2,738 則；兩邊各缺一半 | CYBERBIZ（主打預購、願望清單），SHOPLINE 查證後主打到貨通知 | 免費（每月 100 則）／NT$390／NT$890；LINE 訊息費由商家帳號支付 |
| 3 | 自助 SEO／GEO 健檢與 AI 商品資料優化 | Shopify 18,333＋5,713 則；台灣只有企業方案與代操 | CYBERBIZ，再上 SHOPLINE | 免費健檢／NT$590／NT$1,490 |
| 4 | 評價升級版：照片影音評價＋LINE 邀評＋蝦皮評價匯入＋AI 摘要 | Shopify 72,807 則；兩邊只有原生基本版與高價方案 | CYBERBIZ 與 SHOPLINE 並行 | 免費／NT$490／NT$990 |
| 5 | 退換貨自助入口：七天鑑賞期＋超商退貨物流＋發票折讓 | Shopify 3,690 則，但台灣法定需求 | SHOPLINE | 免費（每月 10 件）／NT$790（100 件） |

**第一順位：商品頁工具包。** 這是唯一同時符合「Shopify 需求前十、兩個市集都是 0 款、CYBERBIZ 原生也只有色票」的類別，而且不在任何現有台灣廠商的守備範圍。建議把刻字、上傳圖檔、文字欄位、條件式選項、依選項加價，連同簡易尺寸表與商品頁分頁打包成一款；尺寸表補的是 infFITS（SHOPLINE 九家精選合作夥伴之一，年費兩萬多元）底下沒人照顧的入門市場 ([SHOPLINE 精選擴充功能](https://apps.shopline.tw/zh-hant/collections/recommends))。先上 SHOPLINE 有兩個理由：它在 ECPRO 偵測的 1,294 個台灣電商網站中占 23.3%，約為 CYBERBIZ（13.3%）的 1.7 倍（此為搜尋摘要數字）([ECPRO 電商博士](https://ecpro.tw/reports/tw-ecommerce-platform-2026))；而且 SHOPLINE 商家已經在為官方的商品頁小工具付費，例如「多款式商品圖片」每月 NT$99、「商品列表頁展示個別規格」每月 NT$495 ([多款式商品圖片](https://apps.shopline.tw/zh-hant/apps/multi-variation-image)；[商品列表頁展示個別規格](https://apps.shopline.tw/zh-hant/apps/ProductListPageDisplaysVariations))，這正好是定價的參考區間，也和 Globo 的 9.9 美元起跳同一級距。最大的技術風險是選項內容能不能跟著購物車寫進訂單，必須在簽約前確認；另一個風險是 SHOPLINE 自己就在賣商品頁工具，日後可能自建，所以要靠跨平台與 LINE 整合拉開差距。

**第二順位：LINE 補貨通知包。** Shopify 上到貨通知加預購合計約 16,746 則評論，龍頭只占 28%，是沒有霸主的類別；台灣這邊兩個平台剛好互補地各缺一半。CYBERBIZ 內建到貨通知，但每位會員對同一商品只能收一次通知，也沒有預購工具與願望清單 ([CYBERBIZ 到貨通知說明](https://help.cyberbiz.io/ec/products/engagement/setup-back-in-stock-notifications/))。SHOPLINE 內建預購，還有官方的預購配貨工具和一個隱藏的「多元預購活動頁模組」，代表平台知道預購需求很大，但市集裡沒有任何到貨通知或願望清單 App ([Priority Pick](https://apps.shopline.tw/zh-hant/apps/bulk-fulfill-split-orders)；[多元預購活動頁模組](https://apps.shopline.tw/zh-hant/apps/sales-boost-tw))。建議先上 CYBERBIZ，主打預購活動、願望清單降價提醒與 LINE 發送，因為它的庫存事件通知在社群整理的 API 規格中已經很清楚；同時向 SHOPLINE 查證原生是否已有到貨通知，確認沒有就以到貨通知為主打上架。物流追蹤頁可以併進同一款，變成「缺貨、到貨、出貨、到店」一路接續的 LINE 通知。收費依每月通知量分級，Shopify 的 Kbite 是免費到 19 美元四級，可作參考；LINE 訊息費由商家自己的官方帳號支付，App 不賺訊息差價，免得 LINE 一漲價就被商家連帶怪罪。

**第三順位：自助 SEO／GEO 工具。** Shopify 的 SEO 類有 18,333 則評論、圖片優化另有 5,713 則，龍頭 Booster SEO 是免費、39、69 美元三級，而且不支援繁體中文 ([Booster SEO](https://apps.shopify.com/booster-apps-seo-optimizer))。台灣這邊，CYBERBIZ 的 17 筆 SEO 項目幾乎都是代操或導到廠商官網的介紹頁，awoo 方案月費 NT$22,000 起，Welly 的免費健檢則是代操服務的入口 ([awoo](https://appmarket.cyberbiz.io/application/9d4401f4-c7ef-4c2c-a6b1-5b643b47271c)；[Welly SEO](https://appmarket.cyberbiz.io/application/a3325640-c27f-4dd0-956b-d26269e5a068))；SHOPLINE 只有洽詢制的 awoo ([awoo GEO/SEO](https://apps.shopline.tw/zh-hant/apps/awoo-geo-seo))。需求明確，卻沒有「商家自己按幾下就能改好」的軟體。這款主要在後端運作，對前台注入的依賴最低，而 CYBERBIZ 的 API 已能讀寫商品 SEO 欄位、輸出商品資料檔，所以先上 CYBERBIZ ([cyberbiz-sdk v1 規格](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/cyberbiz-openapi-v1.yaml)；[cyberbiz-sdk v2 規格](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/cyberbiz-openapi-v2.yaml))。功能上以批次產生商品標題與描述、圖片替代文字、重複內容檢查為基本盤，再加上讓 AI 助理讀得懂的商品結構化資料；NT$590 起的月費不到 awoo 起價的三十分之一，定位清楚。

**第四順位：評價升級版。** 這是 Shopify 上需求最大的類別，在台灣也看得到付費意願：Tagnology 評論口碑牆不但擠進 SHOPLINE 首頁「本月熱門」，還是首頁兩則成功案例之一 ([SHOPLINE 擴充功能商店首頁](https://apps.shopline.tw/zh-hant))。排在第二波，是因為兩個平台都已內建基本評價，而 Tagnology 也已經做了 LINE 邀評、momo 與 PChome 評價匯入、圖片評論和 AI 匯總 ([Tagnology 評論口碑牆](https://apps.shopline.tw/zh-hant/apps/tagnology-review))。新 App 必須在價格和自助程度上明顯勝出：學 Judge.me 用免費方案加單一低價封頂（Judge.me 最高每月 15 美元），把 Tagnology 每月 NT$2,688 起的價格壓到約五分之一，再補上蝦皮評價匯入，以及 CYBERBIZ 只有企業版才有的「前台顯示評論星等」([Judge.me](https://apps.shopify.com/judgeme)；[CYBERBIZ 方案比較](https://www.cyberbiz.io/pricing/compare/))。CYBERBIZ 的公開規格沒有評價讀寫接口，評價必須存在自己的資料庫、再用前台元件顯示，開發量比前三款大，這也是它排在後面的原因之一。

**第五順位：退換貨自助入口。** 退換貨在 Shopify 上只有 3,690 則評論，但台灣的七天鑑賞期讓退貨成為每家網店的日常，SHOPLINE 市集裡又完全沒有相關 App。CYBERBIZ 已有原生的退貨申請事件與自動退款 ([cyberbiz-sdk Webhook 文件](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/webhooks.md)；[CYBERBIZ 方案比較](https://www.cyberbiz.io/pricing/compare/))，所以這款先做 SHOPLINE。它必須串接超商退貨物流與發票折讓，是五款中開發最重的一款，適合等前面幾款建立起夥伴關係之後再做；收費可按每月處理件數計價，這也是 Shopify 退貨 App 的常見做法。

**暫緩與不做的類別。** 頁面編輯器在 Shopify 需求很高，CYBERBIZ 上也有十幾筆設計代工服務證明商家有需要，但兩邊都內建拖拉編輯，軟體開發量大，建議等前幾款站穩後再評估「AI 自動產生活動頁」的版本；B2B 批發在 SHOPLINE 是空白，但 Shopify 上需求只有 4,399 則，先觀察。LINE 會員與點數、AI 客服、CDP、ERP 與多通路整合、電子報與簡訊、網紅聯盟、彈窗、訂閱制和組合折扣都不建議碰：前幾類在兩個市集各有數家到十多家台灣廠商，還有平台自營產品；後幾類不是已有免費的 Zotabox，就是平台原生已經涵蓋，而且第三方掌控不了結帳價格。

**收費方式的共同原則。** 五款都建議用同一套結構：不限時間的永久免費方案（限制商品數或通知量）、二到三個固定月費級距、年繳付十個月（約八三折），以及 14 天試用（SHOPLINE 上有試用期的 19 款 App 一律是 14 天）。理由有三。第一，Shopify 各類別前五名 App 有 74% 提供免費方案，SHOPLINE「本月熱門」也以免費 App 為主，台灣商家習慣先裝免費工具。第二，商家已經付了平台年費（CYBERBIZ 專業版+ 到高手版+ 為 NT$28,350–68,040，SHOPLINE 為 NT$40,000–88,000，後者為第一輪搜尋摘要數字），再加上 1–2%（CYBERBIZ 企業版為 5%）的成交抽成，App 若再按比例抽成只會引起反感 ([CYBERBIZ 方案](https://www.cyberbiz.io/pricing/)；[SoftPick 開店平台費用總覽](https://softpick.com.tw/guide/ecommerce-platform-pricing-2026))。第三，兩個市集都有一半以上的 App 只能「洽詢」，明碼標價本身就是差異。上架談判時，應把 SHOPLINE 的開通費與維護費列為第一個議題，爭取低價 App 免收或改為內含；CYBERBIZ 沒有公開的代收機制，初期要自建帳務。

## 結論

這次比對最大的發現是：在台灣做 Shopify 式的 App，真正的對手不是其他 App 開發商，而是平台本身。一方面，平台內建功能已經覆蓋評價、組合、點數、訂閱、物流、發票這些 Shopify 上的大類別，第三方只能補內建沒做到或做得陽春的部分；另一方面，前台注入權限、Open API 門檻、帳務與額外費用都握在平台手上，而且全部要靠商務洽談才拿得到。因此第一步不是寫程式，而是先花一個月和兩個平台的夥伴團隊問清三件事：SHOPLINE 是否已內建到貨通知與願望清單、購物車能否把自訂欄位帶進訂單、從市集安裝的 App 是否受方案門檻限制以及費用怎麼分。這三個答案會直接決定前三款的上架順序與定價。

第二個發現關於定位。兩個市集的第三方廠商幾乎都在賣年費數萬元、要業務報價的企業方案，Shopify 上那種「免費安裝、月費幾百元、老闆自己就能設定好」的小工具在台灣幾乎是空的，而全球龍頭又多半不支援繁體中文。這個缺口適合用「一套共用核心、兩個平台各接一層薄薄的串接」來做：同一份商品頁工具或通知引擎，日後也能延伸到其他台灣開店平台，或使用 Shopify 的台灣商家，後者已經證明願意為在地功能每月付 29–49 美元 ([Ako](https://apps.shopify.com/taiwan-shipping))。最後要提醒，台灣兩個市集都沒有公開安裝數與評分，本文的需求排序完全建立在 Shopify 的評論數上；第一款上線後，應盡快用實際的安裝數與付費轉換率修正後續順序。
