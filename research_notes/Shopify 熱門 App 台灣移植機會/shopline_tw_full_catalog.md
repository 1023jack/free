# SHOPLINE 台灣擴充功能商店（apps.shopline.tw）完整 App 目錄盤點（2026-11-30 直接抓取）

> **研究方法（給報告撰寫者）**
> - 資料日期：**2026-11-30**。本輪網路已允許 apps.shopline.tw 與 shopline.tw，因此**直接讀取站上頁面**，不是搜尋摘要。
> - 這個商店是 Next.js 伺服器端渲染的頁面。App 卡片的 HTML 帶有 `data-app-id / data-app-name / data-app-category / data-app-slug` 屬性；每個 App 詳情頁的 RSC payload（`self.__next_f.push`）裡有完整的 App JSON，欄位包括 `developer`、`business_name`、`plans[].price_snapshot`（TWD 月/年價）、`plan_type`、`categories`、`additional_fee`、`supported_storefront_themes`、`action_button_settings` 等。
> - 抓取範圍：`/sitemap.xml`（列出 112 個 App URL）；`/zh-hant/apps?page=1…5`（每頁 24 個，第 5 頁 16 個，共 112 個；`page=6` 是空的）；9 個分類頁（`?category_ids=…`，有分頁的也抓了）；價格篩選 `?pricing_mode=free` 與 `?pricing_mode=recurring`；首頁；`/collections/recommends`；112 個 App 詳情頁（抓取間隔 1 秒，符合 robots.txt 的 Crawl-delay: 1）；部分開發者頁；shopline.tw/cooperate 與 /selectedpartners。sitemap 和分頁清單的 slug **完全一致（112 = 112）**。
> - 抓取當下，前一輪筆記提到的 `support.shoplineapp.com` 仍然回 403，所以本輪沒有重新驗證 SHOPLINE 原生功能；文中引用原生功能時都會標注「依前一輪筆記」。
> - **本商店公開頁面沒有評分、評論數或安裝數**（詳情頁沒有這類區塊，前端程式碼的篩選參數也只有 `keyword`、`category_ids`、`page`、`themes`、`pricing_mode`，沒有依安裝數排序的參數）。只有首頁的「本月熱門擴充功能」「商家最愛」可以當成熱門程度的代理指標。
> - 價格欄的「〔後台資料另列：開通費／維護費〕」來自詳情頁 JSON 的 `additional_fee` 欄位。這個欄位**不會顯示在頁面文字上**，前端 JS 也沒有使用它。不過 RACCOON AI 詳情頁的文字明確寫「此擴充服務需要向 SHOPLINE 支付每月維護費或每年維護費」，所以研判這是 SHOPLINE 端另外收取的費用（見 Q6）。

---

## Q1. 有哪些分類（與子分類）？各分類有幾個 App？

### Takeaway
商店只有**一層、9 個分類**，沒有子分類。一個 App 最多可以掛 3 個分類（45 個掛 1 類、28 個掛 2 類、39 個掛 3 類），所以各分類數字加總（218）會大於 App 總數（112）。數量最多的是**市場推廣（43）**和**轉換優化（42）**，最少的是**尋找貨源與販售產品（3）**。另外有一個「支援網店版型」篩選，可選 9 種主題。

### Cited Findings
- 9 個分類與 ID 如下。數量由分類頁逐頁計數取得，和 112 個詳情頁 JSON 的 `categories` 欄位加總**完全一致**。括號內是「SHOPLINE 第一方＋集團 / 第三方」的拆分：
  - 市場推廣 Marketing `62cb9ee3abf3b100746dd514`：**43**（15 / 28）— [分類頁](https://apps.shopline.tw/zh-hant/apps?category_ids=62cb9ee3abf3b100746dd514)
  - 轉換優化 Conversion `…dd515`：**42**（7 / 35）— [分類頁](https://apps.shopline.tw/zh-hant/apps?category_ids=62cb9ee3abf3b100746dd515)
  - 客户服務 Customer Service `…dd516`：**32**（8 / 24）— [分類頁](https://apps.shopline.tw/zh-hant/apps?category_ids=62cb9ee3abf3b100746dd516)
  - 網店設計 Store Design `…dd513`：**23**（15 / 8；其中 10 個是語言包）— [分類頁](https://apps.shopline.tw/zh-hant/apps?category_ids=62cb9ee3abf3b100746dd513)
  - 商店管理 Store Management `…dd518`：**23**（9 / 14）— [分類頁](https://apps.shopline.tw/zh-hant/apps?category_ids=62cb9ee3abf3b100746dd518)
  - 商品銷售 Merchandising `…dd517`：**22**（7 / 15）— [分類頁](https://apps.shopline.tw/zh-hant/apps?category_ids=62cb9ee3abf3b100746dd517)
  - 庫存出貨管理 Fulfillment `…dd51b`：**16**（2 / 14）— [分類頁](https://apps.shopline.tw/zh-hant/apps?category_ids=62cb9ee3abf3b100746dd51b)
  - 貨運和配送 Shipping and Delivery `…dd519`：**14**（2 / 12）— [分類頁](https://apps.shopline.tw/zh-hant/apps?category_ids=62cb9ee3abf3b100746dd519)
  - 尋找貨源與販售產品 Sourcing and Selling Products `…dd51a`：**3**（1 / 2）— [分類頁](https://apps.shopline.tw/zh-hant/apps?category_ids=62cb9ee3abf3b100746dd51a)
- 列表頁的篩選器：「擴充功能類型」（上述 9 類）、「定價」（所有定價／免費／付費，參數值是 `all / free / recurring`）、「支援網店版型」（Ultra Chic、Kingsman、Varm、Sangria、Bianco、Philia、Dori Bien、Skya、Dusk）— [apps 列表頁](https://apps.shopline.tw/zh-hant/apps)
- 首頁的「熱門搜索」關鍵字是「數據」「訂單」，後面接 9 個分類鈕。**前一輪筆記把「數據」「訂單」誤判為分類，其實是熱門搜尋詞** — [首頁](https://apps.shopline.tw/zh-hant)
- 各分類的成員如下（† 表示 SHOPLINE 第一方或集團。一個 App 可能出現在多個分類）— 來源同上方各分類頁：

  - **網店設計（23）**：EasyList電商搬站服務、Insider One 客戶數據與體驗平台、Instagram 用戶口碑內容牆、Optimize99 ROAS優化神器、Polstar客製商家地圖、SHOPLINE 商店搬站管家｜忍者貓、Tagnology 評論口碑牆、dipp 電商全通路海量製圖、前台設計工具†、印尼語言包†、商品列表頁展示個別規格†、多款式商品圖片†、客製化信件寄件人服務†、德語語言包†、日語語言包†、法語語言包†、泰文語言包†、簡中語言包†、繁中語言包†、聯絡我們彈窗新增手機號碼†、越南文語言包†、韓文語言包†、馬來語語言包†
  - **市場推廣（43）**：Besparks CRM 電商整合行銷平台、BotBonnie 跨渠道對話式行銷平台、Eagleeye | CDP顧客數據平台、Eagleeye | GA4及GSC進階營運報表、Eagleeye | 消費數據趨動精準廣告投放、Eagleeye | 綜合廣告數據報表、Feversocial 發燒互動｜遊戲化會員經營x數據行銷、Gogolook Watchmen 商譽保護服務、Insider One 客戶數據與體驗平台、Instagram 用戶口碑內容牆、Justar CDMP 發票廣告受眾平台、Kolr、LINE POINTS 獎勵型廣告†、LINE 官方帳號 代理服務†、LINE 購物†、LINE 購物直播†、OOOPEN Lab 超開放實驗室｜遊戲化行銷工具、ORCA - 數據分析洞察及行銷自動化服務、Ocard CRM 顧客經營管家、Omnichat 全通路會員模組、PackAge+ 循環包裝、SHOPLINE x Justar Ads、SHOPLINE 廣告服務｜Criteo 廣告代操服務†、SHOPLINE 廣告服務｜Facebook 廣告代操服務†、SHOPLINE 廣告服務｜Google 廣告代操服務†、SHOPLINE 廣告服務｜LINE 廣告代操服務†、SHOPLINE 聊天小工具†、SOOCKER 好友推薦、ShopWith、Smart Push†、YouTube Shopping 頻道串接†、Zotabox：精準促銷，訂單更多、awoo GEO / SEO 解決方案、awoo 人工智慧行銷平台 (AMP)、iKala CDP 顧客數據平台、infFITS 智慧尺寸AI、take!智慧體驗行銷、企業＆團體帳號自動識別†、各國商標專利申請、廣告服務授權†、最強 OMO 行銷神器 - LINE Beacon†、漸強實驗室 - 全方位電商 AI 助理 (行銷|銷售|客服)、返多多 CashBack†
  - **轉換優化（42）**：Alta.DI 一站式顧客互動平台、AviviD.ai 猜你喜歡、Besparks CRM 電商整合行銷平台、CvChat、Eagleeye | CDP顧客數據平台、Eagleeye | GA4及GSC進階營運報表、Eagleeye | 消費數據趨動精準廣告投放、Eagleeye | 綜合廣告數據報表、Feversocial 發燒互動｜遊戲化會員經營x數據行銷、Insider One 客戶數據與體驗平台、Instagram 用戶口碑內容牆、Justar CDMP 發票廣告受眾平台、Kolr、LINE 購物†、LINE 購物直播†、OOOPEN Lab 超開放實驗室｜遊戲化行銷工具、ORCA - 數據分析洞察及行銷自動化服務、Ocard CRM 顧客經營管家、OmniSegment CDP 行銷雲、Omnichat 全通路會員模組、Optimize99 ROAS優化神器、Polstar客製商家地圖、RACCOON AI 聊天機器人、SHOPLINE x Justar Ads、SOOCKER 好友推薦、ShopWith、Smart Push†、Tagnology 評論口碑牆、Tracker、Zotabox：精準促銷，訂單更多、Zotasell：AI 加購與交叉銷售、awoo 人工智慧行銷平台 (AMP)、iKala CDP 顧客數據平台、infFITS 智慧尺寸AI、《OmniSegment 對話型 AI 商品推薦》、《OmniSegment 輕量化展示型 AI 商品推薦》、廣告服務授權†、最強 OMO 行銷神器 - LINE Beacon†、欣新網PowerAI智能廣告管家、漸強實驗室 - 全方位電商 AI 助理 (行銷|銷售|客服)、購買按鈕App (Buy Button App)†、返多多 CashBack†
  - **客户服務（32）**：Alta.DI 一站式顧客互動平台、Auto e-Coupon Delivery、Besparks CRM 電商整合行銷平台、BotBonnie 跨渠道對話式行銷平台、EVOX 全方位電商聯絡中心、EasyList電商搬站服務、FNITECH - Oracle NetSuite、Gogolook Watchmen 商譽保護服務、MantaGO、Ocard CRM 顧客經營管家、OmniSegment CDP 行銷雲、Omnichat 全通路會員模組、RACCOON AI 聊天機器人、SAP Business One、SAP S/4HANA Public Cloud、SHOPLINE 商店搬站管家｜忍者貓、SHOPLINE 聊天小工具†、Tracker、ezPretty 線上課程預約、iKala CDP 顧客數據平台、infFITS 智慧尺寸AI、企業＆團體帳號自動識別†、各國商標專利申請、多重管道登入†、客製化信件寄件人服務†、欣新網 PowerOrder 智慧訂單管理系統、欣新網PowerSecurity電商資安健檢、漸強實驗室 - 全方位電商 AI 助理 (行銷|銷售|客服)、聯絡我們彈窗新增手機號碼†、自訂訂單明細†、訂單狀態自動化 APP†、顧客資料授權登入†
  - **商品銷售（22）**：Alta.DI 一站式顧客互動平台、CvChat、EVOX 全方位電商聯絡中心、Eagleeye | 消費數據趨動精準廣告投放、Feversocial 發燒互動｜遊戲化會員經營x數據行銷、Kolr、LINE 購物†、LINE 購物直播†、Livebuy ￜ 智慧影音讓直播購物更簡單、Multichannel Connect†、OOOPEN Lab 超開放實驗室｜遊戲化行銷工具、OmniSegment CDP 行銷雲、Optimize99 ROAS優化神器、Oracle NetSuite 一站式商務整合方案、RACCOON AI 聊天機器人、SOOCKER 好友推薦、ShopWith、Zotasell：AI 加購與交叉銷售、商品列表頁展示個別規格†、多款式商品圖片†、最強 OMO 行銷神器 - LINE Beacon†、購買按鈕App (Buy Button App)†
  - **商店管理（23）**：Auto e-Coupon Delivery、AviviD.ai 猜你喜歡、Custom Shipping Labels†、EVOX 全方位電商聯絡中心、Eagleeye | GA4及GSC進階營運報表、Eagleeye | 綜合廣告數據報表、EasyList電商搬站服務、Gogolook Watchmen 商譽保護服務、HANDER：訂單/庫存/出貨小幫手｜商城整合服務、Multichannel Connect†、Open API†、SAP S/4HANA Public Cloud、SHOPLINE 商店搬站管家｜忍者貓、dipp 電商全通路海量製圖、各國商標專利申請、商店密碼保護†、商店移轉工具†、定期購†、數碼動量ERP系統、自動下架無庫存商品†、輔翼科技雲端ERP、進階密碼校驗†、顧客資料授權登入†
  - **貨運和配送（14）**：Auto e-Coupon Delivery、Boxful 電商物流、Bunny Work ERP：電商獲利從選對系統開始、ECsolution訂單管理系統、FNITECH - Oracle NetSuite、HANDER：訂單/庫存/出貨小幫手｜商城整合服務、OneShip†、OneWarehouse†、Oracle NetSuite 一站式商務整合方案、PackAge+ 循環包裝、SAP Business One、SAP S/4HANA Public Cloud、Tracker、欣新網 PowerOrder 智慧訂單管理系統
  - **尋找貨源與販售產品（3）**：AviviD.ai 猜你喜歡、Custom Shipping Labels†、Polstar客製商家地圖
  - **庫存出貨管理（16）**：A1商務應用雲、Bunny Work ERP：電商獲利從選對系統開始、ECsolution訂單管理系統、FNITECH - Oracle NetSuite、HANDER：訂單/庫存/出貨小幫手｜商城整合服務、OneWarehouse†、Oracle NetSuite 一站式商務整合方案、PackAge+ 循環包裝、Priority Pick 訂單出貨小幫手†、SAP Business One、WeP雲端進銷存、YOUNID悠立得 電商管理系統、文中ERP資料串接、欣新網 PowerOrder 智慧訂單管理系統、輔翼科技雲端ERP、雲端小幫手@莫筆克

### Inferences
- 「市場推廣、轉換優化、客户服務」三類合計 117 個分類標記，幾乎都是 CDP、LINE 對話式行銷、廣告代操、會員 CRM 等**行銷/數據型、以洽詢為主的企業方案**。真正「前台小工具型」的 App（Shopify 典型的長尾 App）很少。
- 「網店設計」23 個中有 15 個是第一方，其中 10 個是單純的語言包；第三方的前台設計 App 只有 8 個，而且大多是因為有 UGC 牆或 widget 才順便掛上這個分類。**主題/版面/頁面編輯類的第三方生態幾乎不存在。**

### Gaps
- 分類只有一層，沒有子分類，無法用子分類做更細的比對。「同類型商家推薦」區塊的頁籤（轉換優化、庫存出貨管理、網店設計）是首頁的推薦模組，不是子分類。

---

## Q2. 每一個 App 的完整清單（名稱、開發者、第一方/第三方、分類、價格、功能、URL）

### Takeaway
2026-11-30 公開列出的 App **共 112 個**。下表依商店預設排序列出（預設排序和首頁「最新上架擴充功能」的順序一致，研判是依上架/更新時間排序）。另外找到 **2 個沒有列在清單和 sitemap、但可以直接開啟的第一方 App**（台灣電子發票服務、多元預購活動頁模組(TW)）。

### Cited Findings
- 清單總數：sitemap 列出 112 個 `/apps/` URL；列表頁共 5 頁（24×4＋16）＝112 個；兩者的 slug 完全相同 — [sitemap.xml](https://apps.shopline.tw/sitemap.xml)；[列表第 1 頁](https://apps.shopline.tw/zh-hant/apps?page=1)～[第 5 頁](https://apps.shopline.tw/zh-hant/apps?page=5)
- 欄位說明：「列表標價」是卡片上顯示的價格標籤（前端邏輯：有免費方案顯示「免費」或「提供免費方案」；付費方案有試用顯示「免費試用」；有年價或月價就顯示 TW$；否則顯示「聯絡我們」）。「方案與價格」來自詳情頁 JSON 的 `plans[].price_snapshot` TWD 值，以及詳情頁上可見的方案文字。「洽業務」表示該方案在詳情頁顯示為「請洽 SHOPLINE 業務」。「歸屬」的判定依據是開發者帳號：EC Apps、SHOPLINE CST（公司名 SHOPLINE Limited）、TW Ad team（公司名 SHOPLINE，開發者頁標題就是「SHOPLINE 開發的應用」）、SHOPLINE COMMERCE PTE. LTD.、Social Commerce（SHOPLINE 聊天小工具）、Awesome Developer（公司名 SHOPLINE Limited）都歸為第一方；OneShip 與 Smart Push（自述「SHOPLINE 旗下」）歸為集團。功能欄是研究者依官方摘要與詳情頁內容整理的 — 各列連結即來源，另見 [EC Apps 開發者頁](https://apps.shopline.tw/zh-hant/developers/60f972c40949c5001dc4b339)、[TW Ad team 開發者頁](https://apps.shopline.tw/zh-hant/developers/65dc46680647e405c74ece7b)、[SHOPLINE CST 開發者頁](https://apps.shopline.tw/zh-hant/developers/625e5efc3b0d3c001da5c3db)

| # | App（顯示名稱） | 開發者（公司登記名） | 歸屬 | 類別 | 列表標價 | 方案與價格（詳情頁，NT$） | 功能（研究者摘要） | 連結 |
|---|---|---|---|---|---|---|---|---|
| 1 | Tagnology 評論口碑牆 | Tagnology | 第三方 | 轉換優化、網店設計 | TW$26880/年 | 成長方案：NT$26,880/年 或 NT$2,688/月；高階方案：NT$46,880/年 或 NT$4,688/月；客製化方案：客製/洽詢 | 商品評論/UGC：LINE 自動邀評、跨平台評價匯入（momo/PChome）、圖片評論、AI 評論匯總 | [tagnology-review](https://apps.shopline.tw/zh-hant/apps/tagnology-review) |
| 2 | 文中ERP資料串接 | 文中資訊（文中資訊股份有限公司） | 第三方 | 庫存出貨管理 | 聯絡我們 | 客製化方案：洽業務；文中ERP資料串接：客製/洽詢 〔後台資料另列：開通費 NT$3,000，維護費 NT$250/月 或 NT$3,000/年〕 | ERP 串接（文中 MERP/WERP）：訂單轉 ERP、庫存回寫、電子發票、黑貓託運單 | [winton](https://apps.shopline.tw/zh-hant/apps/winton) |
| 3 | OOOPEN Lab 超開放實驗室｜遊戲化行銷工具 | OOOPEN Lab（OOOPEN Lab 超開放實驗室（超開放股份有限公司）） | 第三方 | 市場推廣、商品銷售、轉換優化 | 免費試用 | 高效方案：NT$15,540/年 或 NT$4,179/月（14 天試用）；輕量方案：NT$1,049/月 | 遊戲化行銷/心理測驗/問卷/名單蒐集（AI 內容生成） | [ooopenlab](https://apps.shopline.tw/zh-hant/apps/ooopenlab) |
| 4 | Zotabox：精準促銷，訂單更多 | Zotabox | 第三方 | 市場推廣、轉換優化 | 免費 | Basic：免費 | 彈窗、排程促銷橫幅、懸浮按鈕、LINE 加好友領券；依訪客/頁面/時間分眾顯示 | [zotabox-promotion-conversion-tool](https://apps.shopline.tw/zh-hant/apps/zotabox-promotion-conversion-tool) |
| 5 | SHOPLINE x Justar Ads | 數聚國際股份有限公司 | 第三方 | 轉換優化、市場推廣 | 聯絡我們 | SHOPLINE x Justar：洽業務；Justar 年約方案：洽業務；Justar 季約方案：洽業務 | 廣告投放平台：雲端發票數據受眾、AI 素材生成、跨渠道廣告管理 | [SHOPLINE-Justar](https://apps.shopline.tw/zh-hant/apps/SHOPLINE-Justar) |
| 6 | Feversocial 發燒互動｜遊戲化會員經營x數據行銷 | Feversocial | 第三方 | 市場推廣、轉換優化、商品銷售 | 免費試用 | 敏捷啟動方案｜抽獎發券快速集客：NT$18,800/年 或 NT$6,800/月（14 天試用）；互動加溫方案｜用遊戲更懂你的顧客：NT$62,800/年 或 NT$16,800/月；忠誠引擎方案｜會員回購經營首選：NT$99,800/年 或 NT$26,800/月 | 遊戲化行銷（輪盤/拉霸/扭蛋/心理測驗/問卷）、自動發券/點數、訂單抽獎、官網 Popup | [marketing-gamification-tools](https://apps.shopline.tw/zh-hant/apps/marketing-gamification-tools) |
| 7 | A1商務應用雲 | A1商務應用雲 | 第三方 | 庫存出貨管理 | 聯絡我們 | 月租方案：洽業務 | 雲端進銷存 + 電商訂單整合 | [a1erp](https://apps.shopline.tw/zh-hant/apps/a1erp) |
| 8 | EasyList電商搬站服務 | Easylist（驛上創能企業社） | 第三方 | 網店設計、商店管理、客户服務 | 聯絡我們 | 輕量品牌搬站方案：洽業務；標準品牌搬站方案：洽業務；旗艦品牌搬站方案：洽業務；客製化服務方案：客製/洽詢。詳情頁說明（一次性）：輕量 NT$18,000（原價 21,000）；標準 NT$28,000（原價 33,000）；旗艦 NT$38,000 起（原價 46,000） | 搬站代辦服務（資料、SEO、會員轉移） | [website-migration](https://apps.shopline.tw/zh-hant/apps/website-migration) |
| 9 | SHOPLINE 商店搬站管家｜忍者貓 | 忍者貓創意有限公司 | 第三方 | 商店管理、網店設計、客户服務 | 聯絡我們 | 啟航方案｜輕鬆開店：洽業務；品牌方案｜標準搬遷：洽業務；新創方案｜小資起步：洽業務；客製化方案：客製/洽詢。詳情頁說明（一次性、含稅）：啟航 NT$8,800；新創 NT$12,800；品牌 NT$15,800 | 搬站代辦服務（商品/會員/301 轉址/SEO 設定/版面設計） | [ninja-cat-shopline-migration](https://apps.shopline.tw/zh-hant/apps/ninja-cat-shopline-migration) |
| 10 | Insider One 客戶數據與體驗平台 | Insider（Insider One） | 第三方 | 市場推廣、轉換優化、網店設計 | 聯絡我們 | 資料整合方案：洽業務 | CDP + 個人化行銷/AI 推薦彈窗（千人千面） | [insider-one-ai-omnichannelcdp](https://apps.shopline.tw/zh-hant/apps/insider-one-ai-omnichannelcdp) |
| 11 | 輔翼科技雲端ERP | 輔翼科技 | 第三方 | 商店管理、庫存出貨管理 | 聯絡我們 | 串接方案諮詢：客製/洽詢 | 雲端 ERP（POS、CRM、進銷存、財務會計、人事薪資、發票） | [FLAPS-ERP-POS-OMO](https://apps.shopline.tw/zh-hant/apps/FLAPS-ERP-POS-OMO) |
| 12 | 漸強實驗室 - 全方位電商 AI 助理 (行銷｜銷售｜客服) | Crescendo Lab | 第三方 | 市場推廣、轉換優化、客户服務 | TW$36000/年 | 成⻑⽅案｜跨渠道行銷，品牌成長加速器：NT$36,000/年；SL電商會員方案｜電商首選！：NT$122,400/年；OMO 行銷方案｜打造全通路互動體驗：NT$213,600/年；漸強-全方位電商AI助理 行銷｜銷售：洽業務 | LINE 對話式行銷 + AI 客服/銷售助理、LINE 會員綁定、顧客輪廓 | [Crescendo-lab](https://apps.shopline.tw/zh-hant/apps/Crescendo-lab) |
| 13 | 雲端小幫手@莫筆克 | MALLBiC | 第三方 | 庫存出貨管理 | 聯絡我們 | 基礎：洽業務；Basic：客製/洽詢 | 多通路訂單/庫存整合（蝦皮、Yahoo、露天、momo、LINE 購物、樂天等）+ 進銷存、出貨、自動評價 | [custom](https://apps.shopline.tw/zh-hant/apps/custom) |
| 14 | Bunny Work ERP：電商獲利從選對系統開始 | Bunny Work | 第三方 | 庫存出貨管理、貨運和配送 | TW$5280/月 | 入門方案：NT$5,280/月；成長方案：NT$13,800/月；客製化方案：客製/洽詢 | 電商 ERP/進銷存、缺貨預警、出貨掃描、營運儀表板 | [bunnywork](https://apps.shopline.tw/zh-hant/apps/bunnywork) |
| 15 | Instagram 用戶口碑內容牆 | Tagnology | 第三方 | 市場推廣、網店設計、轉換優化 | 免費試用 | 基本方案：NT$23,880/年 或 NT$2,388/月；成長方案：NT$32,880/年 或 NT$3,288/月；高階方案：NT$46,880/年 或 NT$4,688/月（14 天試用）；客製化方案：客製/洽詢 | IG UGC 內容牆 / 可購物貼文牆（商品頁/頁面嵌入） | [instagram-feed](https://apps.shopline.tw/zh-hant/apps/instagram-feed) |
| 16 | 韓文語言包 | EC Apps | SHOPLINE 第一方 | 網店設計 | TW$5000/年 | Basic：NT$5,000/年 | 前台語言包（韓文） | [korean-language](https://apps.shopline.tw/zh-hant/apps/korean-language) |
| 17 | Besparks CRM 電商整合行銷平台 | 火花數位股份有限公司（火花數位開發團隊） | 第三方 | 市場推廣、客户服務、轉換優化 | 免費試用 | Besparks CRM 入門方案：NT$24,999/年 或 NT$2,500/月；Besparks CRM 進階方案：NT$79,999/年 或 NT$6,999/月；O2O 大師方案：NT$109,999/年 或 NT$9,999/月；客製方案：客製/洽詢（詳情頁標示 14 天免費試用） 〔後台資料另列：維護費 NT$250/月 或 NT$3,000/年〕 | CRM：會員分群、行銷自動化、O2O | [besparks-crm](https://apps.shopline.tw/zh-hant/apps/besparks-crm) |
| 18 | 廣告服務授權 | SHOPLINE CST | SHOPLINE 第一方 | 市場推廣、轉換優化 | 免費 | Basic：免費 | SHOPLINE 廣告服務授權/合約簽署（行政用途） | [AD-Self-OP](https://apps.shopline.tw/zh-hant/apps/AD-Self-OP) |
| 19 | 企業＆團體帳號自動識別 | SHOPLINE CST | SHOPLINE 第一方 | 市場推廣、客户服務 | 免費試用 | Lite方案：洽業務（14 天試用）；Pro方案：洽業務 | 企業/學校信箱網域驗證 → 團體會員專屬優惠（員購/福委會型） | [member-register-auto](https://apps.shopline.tw/zh-hant/apps/member-register-auto) |
| 20 | 返多多 CashBack | EC Apps | SHOPLINE 第一方 | 市場推廣、轉換優化 | 聯絡我們 | 請洽 SHOPLINE 業務：洽業務 | 返利導購（街口、Pi 拍錢包、iPASS MONEY；CPS 成交計費） | [SHOPLINE-X-CASHBACK](https://apps.shopline.tw/zh-hant/apps/SHOPLINE-X-CASHBACK) |
| 21 | MantaGO | 以力科技 | 第三方 | 客户服務 | 免費試用 | 魟魚卵方案：NT$499/月（14 天試用）；奶嘴紅魚方案：NT$899/月；眼鏡紅魚方案：NT$2,499/月 | 全通路對話整合（LINE/FB/IG/WhatsApp）+ LINE 會員卡/點數 | [mantago](https://apps.shopline.tw/zh-hant/apps/mantago) |
| 22 | Zotasell：AI 加購與交叉銷售 | Zotabox（Zotasell） | 第三方 | 轉換優化、商品銷售 | 免費 | Basic：免費 | 加購/交叉銷售、組合、Buy X Get Y、BOGO、商品/訂單贈品（AI 推薦） | [zotasell-ai-smart-upsell](https://apps.shopline.tw/zh-hant/apps/zotasell-ai-smart-upsell) |
| 23 | Priority Pick 訂單出貨小幫手 | SHOPLINE CST（SHOPLINE Limited） | SHOPLINE 第一方 | 庫存出貨管理 | 免費試用 | 基本方案：洽業務（詳情頁標示 14 天免費試用） | 預購/代購訂單批量配貨、拆單、優先揀貨 | [bulk-fulfill-split-orders](https://apps.shopline.tw/zh-hant/apps/bulk-fulfill-split-orders) |
| 24 | ShopWith | Tagnology | 第三方 | 市場推廣、商品銷售、轉換優化 | TW$59800/年 | ShopWith 創作者店中店：NT$59,800/年；ShopWith 客製化方案：客製/洽詢 | 創作者店中店（網紅/店員/品牌大使個人店面導購） | [shopwith](https://apps.shopline.tw/zh-hant/apps/shopwith) |
| 25 | awoo GEO / SEO 解決方案 | awoo（awoo Intelligence） | 第三方 | 市場推廣 | 聯絡我們 | Basic：洽業務；SEO / GEO：客製/洽詢 | SEO / GEO（AI 搜尋優化）顧問與工具 | [awoo-geo-seo](https://apps.shopline.tw/zh-hant/apps/awoo-geo-seo) |
| 26 | Livebuy ￜ 智慧影音讓直播購物更簡單 | Livebuy | 第三方 | 商品銷售 | 免費試用 | 入門版：洽業務；進階版：洽業務；試用版：洽業務；商業版：客製/洽詢（詳情頁標示 14 天免費試用）。詳情頁說明：入門版 NT$1,299/月或 NT$9,200/年；進階版 NT$5,000/月或 NT$36,000/年 | 短影音/直播購物、影音嵌入商品頁、AI 字幕 | [livebuy](https://apps.shopline.tw/zh-hant/apps/livebuy) |
| 27 | 商店密碼保護 | SHOPLINE CST（SHOPLINE Limited） | SHOPLINE 第一方 | 商店管理 | 免費試用 | 基本：NT$1,188/年 或 NT$99/月（詳情頁標示 14 天免費試用） | 商店/頁面密碼保護（VIP 或網紅專屬賣場） | [password-protection](https://apps.shopline.tw/zh-hant/apps/password-protection) |
| 28 | ezPretty 線上課程預約 | 預約科技（預約科技行銷股份有限公司） | 第三方 | 客户服務 | 免費試用 | 入門版：NT$12,000/年（14 天試用） 〔後台資料另列：開通費 NT$3,000〕 | 線上課程/服務預約報名 | [ezpretty-booking](https://apps.shopline.tw/zh-hant/apps/ezpretty-booking) |
| 29 | HANDER：訂單/庫存/出貨小幫手｜商城整合服務 | 關貿網路 | 第三方 | 商店管理、貨運和配送、庫存出貨管理 | 免費試用 | 早鳥特惠專案：NT$45,600/年 或 NT$3,800/月（14 天試用）；基礎方案：NT$51,600/年 | 多平台 OMS：訂單/庫存/出貨整合（蝦皮、MOMO 等 20+ 平台） | [HANDER-OMS-Tradevan-service](https://apps.shopline.tw/zh-hant/apps/HANDER-OMS-Tradevan-service) |
| 30 | Optimize99 ROAS優化神器 | 耐德科技股份有限公司（Nineder idd） | 第三方 | 轉換優化、商品銷售、網店設計 | 免費試用 | Basic基本版：NT$9,999/年 或 NT$999/月；Plus升級版：NT$39,999/年 或 NT$3,999/月（14 天試用）；Pro專業版：NT$99,999/年 或 NT$9,999/月 | 商品頁 A/B 測試、行銷圖卡（KOL 專屬優惠）、倒數計時器/限時限量促單 | [optimize99](https://apps.shopline.tw/zh-hant/apps/optimize99) |
| 31 | Ocard CRM 顧客經營管家 | Ocard for Business（Ocard） | 第三方 | 轉換優化、客户服務、市場推廣 | TW$15000/年 | 入門方案：NT$15,000/年；跨店整合專案：客製/洽詢 〔後台資料另列：開通費 NT$3,000，維護費 NT$458/月 或 NT$5,500/年〕 | 會員集點/忠誠度 CRM（電子會員卡、分級、問卷、MGM） | [ocard-crm-system](https://apps.shopline.tw/zh-hant/apps/ocard-crm-system) |
| 32 | YOUNID悠立得 電商管理系統 | YOUNID（YOUNID悠立得） | 第三方 | 庫存出貨管理 | 聯絡我們 | eRP(S) 多平台電商版：洽業務；eRP(D) 批發+電商複合版：洽業務 | 電商進銷存（多平台版；批發+電商複合版） | [younid](https://apps.shopline.tw/zh-hant/apps/younid) |
| 33 | ECsolution訂單管理系統 | 便利網通（便利網通科技有限公司） | 第三方 | 庫存出貨管理、貨運和配送 | 聯絡我們 | 基本方案：洽業務；進階方案：洽業務；商務方案：客製/洽詢。詳情頁說明：基本＝設定費 NT$5,000＋NT$18,000/年；進階＝設定費 NT$5,000＋NT$35,000/年 | OMS + WMS 倉儲 + 物流轉運 | [ecsolution](https://apps.shopline.tw/zh-hant/apps/ecsolution) |
| 34 | WeP雲端進銷存 | 易品資訊（易品資訊股份有限公司） | 第三方 | 庫存出貨管理 | 聯絡我們 | 開通維護費：洽業務；WeP多通路專業版：客製/洽詢 〔後台資料另列：開通費 NT$5,000，維護費 NT$550/月 或 NT$5,500/年〕 | 雲端進銷存（多通路訂單 x 庫存） | [WeP](https://apps.shopline.tw/zh-hant/apps/WeP) |
| 35 | RACCOON AI 聊天機器人 | RACCOON AI (JTCG)（詹姆斯科技顧問股份有限公司） | 第三方 | 客户服務、商品銷售、轉換優化 | 聯絡我們 | RACCOON AI 聊天機器人：洽業務。詳情頁說明：須向 SHOPLINE 付維護費 NT$5,000/年或 NT$450/月；AI 方案費另由 JTCG 報價收款 | AI 聊天機器人（多語言客服 + 商品推薦） | [raccoonai-install-official](https://apps.shopline.tw/zh-hant/apps/raccoonai-install-official) |
| 36 | Open API | EC Apps | SHOPLINE 第一方 | 商店管理 | 聯絡我們 | Basic：洽業務 | SHOPLINE Open API 存取權 | [openapi](https://apps.shopline.tw/zh-hant/apps/openapi) |
| 37 | Justar CDMP 發票廣告受眾平台 | Reddoor（數聚國際股份有限公司 (Justar)） | 第三方 | 市場推廣、轉換優化 | 聯絡我們 | 試用方案：洽業務；白金卡：洽業務；企業卡(最熱門)：洽業務；企業卡 Plus：洽業務 | 發票數據受眾平台（消費輪廓、類似受眾）+ 廣告代操 | [cdmp](https://apps.shopline.tw/zh-hant/apps/cdmp) |
| 38 | awoo 人工智慧行銷平台 (AMP) | awoo（awoo Intelligence） | 第三方 | 市場推廣、轉換優化 | 聯絡我們 | SHOPLINE Only：洽業務；awoo 人工智慧行銷平台：客製/洽詢 | AI 商品標籤、站內搜尋優化、主題標籤頁（SEO）、關聯推薦、以圖產文 | [awoo-AMP](https://apps.shopline.tw/zh-hant/apps/awoo-AMP) |
| 39 | Boxful 電商物流 | Tech Team（香港商便利存有限公司台灣分公司） | 第三方 | 貨運和配送 | 聯絡我們 | 商務方案：客製/洽詢 〔後台資料另列：開通費 NT$3,000，維護費 NT$5,000/年〕 | 電商倉儲出貨（3PL/OMS，蝦皮/momo 統倉規範） | [boxful-fulfillment](https://apps.shopline.tw/zh-hant/apps/boxful-fulfillment) |
| 40 | infFITS 智慧尺寸AI | infFITS | 第三方 | 轉換優化、市場推廣、客户服務 | 免費試用 | 基本方案：NT$23,040/年 或 NT$2,400/月；進階方案：NT$57,600/年 或 NT$6,000/月；高級方案：洽業務（14 天試用）；獨家方案：客製/洽詢 | AI 尺寸推薦 + 尺寸表/試穿報告 | [inffits_oauth](https://apps.shopline.tw/zh-hant/apps/inffits_oauth) |
| 41 | iKala CDP 顧客數據平台 | iKala CDP（愛卡拉互動媒體股份有限公司） | 第三方 | 市場推廣、客户服務、轉換優化 | 免費試用 | 【輕量版】免費試用 14 天：洽業務；【輕量版】正式版：客製/洽詢（詳情頁標示 14 天免費試用） 〔後台資料另列：開通費 NT$4,999，維護費 NT$5,500/年〕 | CDP 顧客數據平台（AI） | [iKala-CDP](https://apps.shopline.tw/zh-hant/apps/iKala-CDP) |
| 42 | SOOCKER 好友推薦 | SOOCKER_SPL_APP（沂動行銷股份有限公司） | 第三方 | 轉換優化、市場推廣、商品銷售 | 聯絡我們 | 好友分潤開通費用：洽業務；SOOCKER LINE 好友分潤：客製/洽詢 〔後台資料另列：開通費 NT$3,000〕 | 好友推薦/分潤（referral + 微網紅導購，LINE POINTS/購物金回饋） | [LINE-marketing](https://apps.shopline.tw/zh-hant/apps/LINE-marketing) |
| 43 | Smart Push | Smart Push（SmartPush） | SHOPLINE 集團 | 市場推廣、轉換優化 | 免費 | Basic：免費 | Email（EDM）/簡訊行銷 | [SmartPush](https://apps.shopline.tw/zh-hant/apps/SmartPush) |
| 44 | SAP S/4HANA Public Cloud | 碩益科技（碩益科技股份有限公司） | 第三方 | 貨運和配送、商店管理、客户服務 | 聯絡我們 | 基本方案：洽業務 | ERP 整合（SAP S/4HANA Public Cloud） | [about-soetek-publiccloud](https://apps.shopline.tw/zh-hant/apps/about-soetek-publiccloud) |
| 45 | 數碼動量ERP系統 | 數碼動量 | 第三方 | 商店管理 | 聯絡我們 | 數碼系列ERP：洽業務 〔後台資料另列：開通費 NT$3,000，維護費 NT$3,000/年〕 | ERP（多平台訂單、揀貨、發票、POS、財務） | [hotzsoft-erp](https://apps.shopline.tw/zh-hant/apps/hotzsoft-erp) |
| 46 | FNITECH - Oracle NetSuite | 碩益科技（丰益科技股份有限公司） | 第三方 | 客户服務、庫存出貨管理、貨運和配送 | 聯絡我們 | Basic：洽業務 | ERP 整合（Oracle NetSuite） | [Fnitech-NetSuite-Oracle](https://apps.shopline.tw/zh-hant/apps/Fnitech-NetSuite-Oracle) |
| 47 | BotBonnie 跨渠道對話式行銷平台 | appier_demo（Appier） | 第三方 | 市場推廣、客户服務 | 聯絡我們 | Basic：洽業務 | 對話式行銷/聊天機器人（LINE、FB 等） | [appier-ec-integration](https://apps.shopline.tw/zh-hant/apps/appier-ec-integration) |
| 48 | SAP Business One | 碩益科技（碩益科技股份有限公司） | 第三方 | 客户服務、貨運和配送、庫存出貨管理 | 聯絡我們 | 基本方案：洽業務 | ERP 整合（SAP Business One） | [soetek-B1-BusinessOne](https://apps.shopline.tw/zh-hant/apps/soetek-B1-BusinessOne) |
| 49 | 越南文語言包 | EC Apps | SHOPLINE 第一方 | 網店設計 | 聯絡我們 | Basic：洽業務 | 前台語言包（越南文；說明寫年繳 $5,000） | [vietnamese-language](https://apps.shopline.tw/zh-hant/apps/vietnamese-language) |
| 50 | 法語語言包 | EC Apps | SHOPLINE 第一方 | 網店設計 | 聯絡我們 | Basic：洽業務 | 前台語言包（法文；年繳 $5,000） | [french-language](https://apps.shopline.tw/zh-hant/apps/french-language) |
| 51 | 馬來語語言包 | EC Apps | SHOPLINE 第一方 | 網店設計 | 聯絡我們 | Basic：洽業務 | 前台語言包（馬來文；年繳 $5,000） | [bahasa-language](https://apps.shopline.tw/zh-hant/apps/bahasa-language) |
| 52 | 簡中語言包 | EC Apps | SHOPLINE 第一方 | 網店設計 | 聯絡我們 | Basic：洽業務 | 前台語言包（簡中；年繳 $5,000） | [simplified-chinese-language](https://apps.shopline.tw/zh-hant/apps/simplified-chinese-language) |
| 53 | 泰文語言包 | EC Apps | SHOPLINE 第一方 | 網店設計 | 聯絡我們 | Basic：洽業務 | 前台語言包（泰文；年繳 $5,000） | [thai-language](https://apps.shopline.tw/zh-hant/apps/thai-language) |
| 54 | 繁中語言包 | EC Apps | SHOPLINE 第一方 | 網店設計 | 聯絡我們 | Basic：洽業務 | 前台語言包（繁中；年繳 $5,000） | [traditional-chinese-language](https://apps.shopline.tw/zh-hant/apps/traditional-chinese-language) |
| 55 | 印尼語言包 | EC Apps | SHOPLINE 第一方 | 網店設計 | 聯絡我們 | Basic：洽業務 | 前台語言包（印尼文；年繳 $5,000） | [bahasa-indonesia-language](https://apps.shopline.tw/zh-hant/apps/bahasa-indonesia-language) |
| 56 | 德語語言包 | EC Apps | SHOPLINE 第一方 | 網店設計 | 聯絡我們 | Basic：洽業務 | 前台語言包（德文；年繳 $5,000） | [deutsch-language](https://apps.shopline.tw/zh-hant/apps/deutsch-language) |
| 57 | 日語語言包 | EC Apps | SHOPLINE 第一方 | 網店設計 | 聯絡我們 | Basic：洽業務 | 前台語言包（日文；年繳 $5,000） | [japanese-language](https://apps.shopline.tw/zh-hant/apps/japanese-language) |
| 58 | Oracle NetSuite 一站式商務整合方案 | FindLife | 第三方 | 庫存出貨管理、貨運和配送、商品銷售 | 聯絡我們 | 入門方案：洽業務 | ERP 整合（Oracle NetSuite：訂單/庫存/客戶/商品同步） | [netsuite-integration](https://apps.shopline.tw/zh-hant/apps/netsuite-integration) |
| 59 | Multichannel Connect | SHOPLINE COMMERCE PTE. LTD.（SHOPLINE） | SHOPLINE 第一方 | 商品銷售、商店管理 | 聯絡我們 | 基本套餐：洽業務 | 市集同步：Shopee TW（商品互相複製、訂單扣庫存、共享庫存） | [multichannel-connect](https://apps.shopline.tw/zh-hant/apps/multichannel-connect) |
| 60 | Eagleeye ｜ CDP顧客數據平台 | Reddoor | 第三方 | 市場推廣、轉換優化 | 聯絡我們 | 進階方案(推薦)：洽業務；企業方案：洽業務；成長方案：客製/洽詢 〔後台資料另列：開通費 NT$5,000，維護費 NT$5,500/年〕 | CDP + 行銷自動化劇本 | [eagleeyecdp](https://apps.shopline.tw/zh-hant/apps/eagleeyecdp) |
| 61 | 自訂訂單明細 | SHOPLINE CST（SHOPLINE Limited） | SHOPLINE 第一方 | 客户服務 | 免費試用 | 基本：NT$3,500/年 或 NT$299/月（詳情頁標示 14 天免費試用） | 自訂訂單明細列印（揀貨單/出貨單/明細，50+ 欄位） | [customize-order-invoice](https://apps.shopline.tw/zh-hant/apps/customize-order-invoice) |
| 62 | 前台設計工具 | EC Apps | SHOPLINE 第一方 | 網店設計 | 聯絡我們 | Basic：洽業務 | 前台 HTML/CSS/JS 程式碼客製權限 | [layout-engine](https://apps.shopline.tw/zh-hant/apps/layout-engine) |
| 63 | Alta.DI 一站式顧客互動平台 | Data-DI Solutions | 第三方 | 客户服務、轉換優化、商品銷售 | 聯絡我們 | AI客服版：洽業務；進階行銷版：洽業務；企業旗艦版：洽業務 | AI 客服機器人 + 全通路行銷自動化 | [Alta-DI](https://apps.shopline.tw/zh-hant/apps/Alta-DI) |
| 64 | 商店移轉工具 | SHOPLINE CST（SHOPLINE Limited） | SHOPLINE 第一方 | 商店管理 | 免費 | Basic：免費 | 商品搬站匯入工具（xlsx/csv） | [migration-tool-app](https://apps.shopline.tw/zh-hant/apps/migration-tool-app) |
| 65 | 《OmniSegment 對話型 AI 商品推薦》 | beBit TECH | 第三方 | 轉換優化 | 聯絡我們 | 對話型 AI 商品推薦：洽業務。詳情頁說明：NT$10,000/月（含 5,000 則回覆，超額另計） | 對話型 AI 商品推薦（AI 店長） | [TalkPick-AI](https://apps.shopline.tw/zh-hant/apps/TalkPick-AI) |
| 66 | 商品列表頁展示個別規格 | EC Apps | SHOPLINE 第一方 | 網店設計、商品銷售 | 免費試用 | 基礎：NT$5,500/年 或 NT$495/月（詳情頁標示 14 天免費試用） | 商品列表頁顯示個別規格、列表頁直接加入購物車 | [ProductListPageDisplaysVariations](https://apps.shopline.tw/zh-hant/apps/ProductListPageDisplaysVariations) |
| 67 | 客製化信件寄件人服務 | EC Apps（SHOPLINE） | SHOPLINE 第一方 | 客户服務、網店設計 | 聯絡我們 | 基本：洽業務 | 系統信件自訂寄件人（企業網域） | [cutsom-email-sender](https://apps.shopline.tw/zh-hant/apps/cutsom-email-sender) |
| 68 | YouTube Shopping 頻道串接 | EC Apps（YouTube Shopping Account Linking） | SHOPLINE 第一方 | 市場推廣 | 免費 | Basic：免費 | YouTube Shopping 頻道串接（影片標記商品） | [youtube-account-linking](https://apps.shopline.tw/zh-hant/apps/youtube-account-linking) |
| 69 | Kolr | KOL Radar（Kolr） | 第三方 | 市場推廣、轉換優化、商品銷售 | 聯絡我們 | Free 方案 - 註冊享免費試用：洽業務；Premium Plan：洽業務；Advanced Plan：洽業務 | 網紅/KOL 搜尋與行銷平台 | [Kolr](https://apps.shopline.tw/zh-hant/apps/Kolr) |
| 70 | 欣新網 PowerOrder 智慧訂單管理系統 | 欣新網股份有限公司 | 第三方 | 庫存出貨管理、貨運和配送、客户服務 | 聯絡我們 | PowerOrder智慧訂單系統：洽業務 | 跨平台訂單 OMS + 倉儲物流 | [PowerOrder](https://apps.shopline.tw/zh-hant/apps/PowerOrder) |
| 71 | EVOX 全方位電商聯絡中心 | 易得雲端股份有限公司 | 第三方 | 客户服務、商店管理、商品銷售 | 聯絡我們 | 電商入門方案：洽業務 | 電商客服聯絡中心（電話/客戶紀錄整合） | [callcenter-EVOX](https://apps.shopline.tw/zh-hant/apps/callcenter-EVOX) |
| 72 | 欣新網PowerSecurity電商資安健檢 | 欣新網股份有限公司 | 第三方 | 客户服務 | 聯絡我們 | PowerSecurity方案：洽業務 | 電商資安健檢（快篩型檢測） | [PowerSecurity](https://apps.shopline.tw/zh-hant/apps/PowerSecurity) |
| 73 | 欣新網PowerAI智能廣告管家 | 欣新網股份有限公司 | 第三方 | 轉換優化 | 聯絡我們 | PowerAI智能廣告管家：洽業務 | 多渠道廣告管理/成效儀表板 | [PowerAI](https://apps.shopline.tw/zh-hant/apps/PowerAI) |
| 74 | 自動下架無庫存商品 | SHOPLINE CST | SHOPLINE 第一方 | 商店管理 | 免費 | Basic：免費 | 自動下架（隱藏）無庫存商品 | [65372b671f7b2e7931c2f2d5](https://apps.shopline.tw/zh-hant/apps/65372b671f7b2e7931c2f2d5) |
| 75 | PackAge+ 循環包裝 | PackAge Plus（配客嘉 PackAge+） | 第三方 | 貨運和配送、市場推廣、庫存出貨管理 | 聯絡我們 | 配客嘉永續循環包裝 - 尊榮版：洽業務 | 循環包裝（永續包材，全家店到店回收） | [Package-plus](https://apps.shopline.tw/zh-hant/apps/Package-plus) |
| 76 | 《OmniSegment 輕量化展示型 AI 商品推薦》 | beBit TECH | 第三方 | 轉換優化 | 聯絡我們 | 輕量化展示型 AI 商品推薦：洽業務 | AI 商品推薦（智慧彈窗/嵌入式） | [6694d5bd351f14bf8636626b](https://apps.shopline.tw/zh-hant/apps/6694d5bd351f14bf8636626b) |
| 77 | OneShip | OneShip | SHOPLINE 集團 | 貨運和配送 | 免費 | Basic：免費 | 物流整合平台（批量出貨、運費比價、運單追蹤、貨到付款） | [oneship](https://apps.shopline.tw/zh-hant/apps/oneship) |
| 78 | Eagleeye ｜ 消費數據趨動精準廣告投放 | Reddoor | 第三方 | 市場推廣、轉換優化、商品銷售 | 聯絡我們 | 依品牌營運目標需求作個別報價：洽業務 | 發票數據驅動廣告代操 | [6588ec9343dada6154f9350f](https://apps.shopline.tw/zh-hant/apps/6588ec9343dada6154f9350f) |
| 79 | Eagleeye ｜ 綜合廣告數據報表 | Reddoor | 第三方 | 商店管理、轉換優化、市場推廣 | 聯絡我們 | 綜合廣告數據報表：洽業務 | Google Ads + Meta Ads 綜合廣告報表 | [6576e7bb2ea433578de16302](https://apps.shopline.tw/zh-hant/apps/6576e7bb2ea433578de16302) |
| 80 | Eagleeye ｜ GA4及GSC進階營運報表 | Reddoor | 第三方 | 商店管理、轉換優化、市場推廣 | 聯絡我們 | GA4及GSC進階營運報表：洽業務 | GA4 + GSC 進階營運報表 | [65671b0333f06b0181cb6da2](https://apps.shopline.tw/zh-hant/apps/65671b0333f06b0181cb6da2) |
| 81 | SHOPLINE 聊天小工具 | Social Commerce | SHOPLINE 第一方 | 客户服務、市場推廣 | 免費 | Basic：免費 | 前台客服聊天 widget（FB/IG/LINE/WhatsApp/網店訊息 → 訊息中心） | [63a2b2930064c0001dd692f9](https://apps.shopline.tw/zh-hant/apps/63a2b2930064c0001dd692f9) |
| 82 | LINE 購物 | TW Ad team（SHOPLINE） | SHOPLINE 第一方 | 市場推廣、商品銷售、轉換優化 | 聯絡我們 | LINE購物：洽業務 | LINE 購物導購平台（LINE POINTS 回饋） | [lineshopping-service](https://apps.shopline.tw/zh-hant/apps/lineshopping-service) |
| 83 | LINE 購物直播 | TW Ad team（SHOPLINE） | SHOPLINE 第一方 | 轉換優化、商品銷售、市場推廣 | 聯絡我們 | LINE LIVE直播：洽業務 | LINE 官方帳號直播（LINE LIVE） | [linelive-service](https://apps.shopline.tw/zh-hant/apps/linelive-service) |
| 84 | Omnichat 全通路會員模組 | Omnichat | 第三方 | 轉換優化、客户服務、市場推廣 | 聯絡我們 | 會員模組：洽業務 | 全通路對話 + LINE/FB Messenger 會員卡（Social CDP） | [omnichat](https://apps.shopline.tw/zh-hant/apps/omnichat) |
| 85 | AviviD.ai 猜你喜歡 | 禾多移動 | 第三方 | 商店管理、轉換優化、尋找貨源與販售產品 | 免費 | Basic：免費 | AI 商品標籤 + 商品推薦（猜你喜歡） | [Likr-Digital-Sales-Manager](https://apps.shopline.tw/zh-hant/apps/Likr-Digital-Sales-Manager) |
| 86 | 最強 OMO 行銷神器 - LINE Beacon | TW Ad team（SHOPLINE） | SHOPLINE 第一方 | 市場推廣、商品銷售、轉換優化 | 聯絡我們 | LINE Beacon廣告：洽業務 | LINE Beacon 門市 50m 推播（OMO 廣告） | [LINE-BEACON-SERVICE](https://apps.shopline.tw/zh-hant/apps/LINE-BEACON-SERVICE) |
| 87 | LINE POINTS 獎勵型廣告 | TW Ad team（SHOPLINE） | SHOPLINE 第一方 | 市場推廣 | 聯絡我們 | LINE POINTS CPA廣告：洽業務 | LINE POINTS 獎勵型（CPA）廣告 | [LINE-CPA-SERVICE](https://apps.shopline.tw/zh-hant/apps/LINE-CPA-SERVICE) |
| 88 | SHOPLINE 廣告服務｜LINE 廣告代操服務 | TW Ad team（SHOPLINE） | SHOPLINE 第一方 | 市場推廣 | 聯絡我們 | LINE 廣告代操服務：洽業務 | LINE 廣告代操 | [line-ads-agent-service](https://apps.shopline.tw/zh-hant/apps/line-ads-agent-service) |
| 89 | LINE 官方帳號 代理服務 | TW Ad team（SHOPLINE） | SHOPLINE 第一方 | 市場推廣 | 聯絡我們 | LINE 官方帳號 代理經銷服務：洽業務 | LINE 官方帳號代理經銷（訊息加購優惠） | [LINE-OA-SERVICE](https://apps.shopline.tw/zh-hant/apps/LINE-OA-SERVICE) |
| 90 | SHOPLINE 廣告服務｜Facebook 廣告代操服務 | TW Ad team（SHOPLINE） | SHOPLINE 第一方 | 市場推廣 | 聯絡我們 | Facebook 廣告代操服務：洽業務 | Facebook/Meta 廣告代操 | [facebook-ads-agent-service](https://apps.shopline.tw/zh-hant/apps/facebook-ads-agent-service) |
| 91 | SHOPLINE 廣告服務｜Google 廣告代操服務 | TW Ad team（SHOPLINE） | SHOPLINE 第一方 | 市場推廣 | 聯絡我們 | Google 廣告代操服務：洽業務 | Google 廣告代操 | [google-ads-agent-service](https://apps.shopline.tw/zh-hant/apps/google-ads-agent-service) |
| 92 | SHOPLINE 廣告服務｜Criteo 廣告代操服務 | TW Ad team（SHOPLINE） | SHOPLINE 第一方 | 市場推廣 | 聯絡我們 | Criteo廣告代操方案：洽業務 | Criteo 再行銷廣告代操 | [criteo-ads-agent-service](https://apps.shopline.tw/zh-hant/apps/criteo-ads-agent-service) |
| 93 | take!智慧體驗行銷 | 拿拿科技行銷 | 第三方 | 市場推廣 | 聯絡我們 | 標準方案：洽業務 | 實體商場體驗行銷 → 網店會員導流 | [65efec7a75dcbb2a690ace02](https://apps.shopline.tw/zh-hant/apps/65efec7a75dcbb2a690ace02) |
| 94 | Tracker | Tracker | 第三方 | 貨運和配送、客户服務、轉換優化 | 免費 | Basic：免費 | 物流軌跡查詢（1000+ 物流商；消費者 App） | [6482fc2e36c4a1d7bdcdba48](https://apps.shopline.tw/zh-hant/apps/6482fc2e36c4a1d7bdcdba48) |
| 95 | 訂單狀態自動化 APP | SHOPLINE CST（SHOPLINE Limited） | SHOPLINE 第一方 | 客户服務 | 免費 | Basic：免費 | 訂單狀態自動化規則（付款/物流/配送條件） | [order-status-automation-app](https://apps.shopline.tw/zh-hant/apps/order-status-automation-app) |
| 96 | ORCA - 數據分析洞察及行銷自動化服務 | Wavenet | 第三方 | 市場推廣、轉換優化 | 免費試用 | 付費版：洽業務；免費版：洽業務（詳情頁標示 14 天免費試用） | 數據分析（LRFM 分群）+ 行銷自動化（CDP） | [6540998be450fd70967e17ce](https://apps.shopline.tw/zh-hant/apps/6540998be450fd70967e17ce) |
| 97 | OmniSegment CDP 行銷雲 | beBit TECH | 第三方 | 轉換優化、商品銷售、客户服務 | 聯絡我們 | Basic：洽業務 | CDP 行銷雲（顧客數據整合、個人化行銷） | [bebittechtest](https://apps.shopline.tw/zh-hant/apps/bebittechtest) |
| 98 | Polstar客製商家地圖 | Polstar（北宸科技 Polstar Technologies） | 第三方 | 網店設計、尋找貨源與販售產品、轉換優化 | 免費 | Basic：免費 | 客製門市/商家地圖（store locator） | [polstarmap](https://apps.shopline.tw/zh-hant/apps/polstarmap) |
| 99 | 各國商標專利申請 | 律聯國際智慧財產權事務所（RULEBOOK INTELLECTUAL PROPERTY OFFICE） | 第三方 | 市場推廣、客户服務、商店管理 | 聯絡我們 | 商標專利方案：洽業務 | 商標/專利申請代辦服務 | [rulebook-trademark-service](https://apps.shopline.tw/zh-hant/apps/rulebook-trademark-service) |
| 100 | dipp 電商全通路海量製圖 | dipp Inc. | 第三方 | 商店管理、網店設計 | 免費 | Basic：免費。說明內文：促銷專案 NT$8,800（6 個月）；季約 NT$20,000；年約 NT$45,000 | 電商圖片批量製作、AI 去背、尺寸 resize（安裝免費，服務 NT$8,800–45,000） | [dipp-ecommerce-solution](https://apps.shopline.tw/zh-hant/apps/dipp-ecommerce-solution) |
| 101 | CvChat | CvChat | 第三方 | 轉換優化、商品銷售 | 聯絡我們 | 客製化方案：洽業務 | 離站攔截 → 加 LINE OA + AI 機器人再行銷 | [CvChat](https://apps.shopline.tw/zh-hant/apps/CvChat) |
| 102 | 多款式商品圖片 | SHOPLINE CST（SHOPLINE Limited） | SHOPLINE 第一方 | 網店設計、商品銷售 | 免費試用 | Basic：NT$1,188/年 或 NT$99/月（詳情頁標示 14 天免費試用） | 商品多款式圖片（依規格切換圖片） | [multi-variation-image](https://apps.shopline.tw/zh-hant/apps/multi-variation-image) |
| 103 | Gogolook Watchmen 商譽保護服務 | Gogolook | 第三方 | 客户服務、商店管理、市場推廣 | 提供免費方案 | Basic：免費 | 商譽保護：Whoscall 認證號碼 + 偽冒/詐騙偵測 | [63044defd31abf001dd7cf73](https://apps.shopline.tw/zh-hant/apps/63044defd31abf001dd7cf73) |
| 104 | 定期購 | EC Apps | SHOPLINE 第一方 | 商店管理 | 聯絡我們 | Basic：洽業務 | 定期購（週期自動成立訂單） | [product-subscription](https://apps.shopline.tw/zh-hant/apps/product-subscription) |
| 105 | OneWarehouse | OneShip（Onewarehouse） | SHOPLINE 集團 | 庫存出貨管理、貨運和配送 | 免費 | Basic：免費 | 智慧倉儲物流（WMS/配送） | [OneWarehouse](https://apps.shopline.tw/zh-hant/apps/OneWarehouse) |
| 106 | Auto e-Coupon Delivery | Wavenex（Wavenex Limited） | 第三方 | 客户服務、貨運和配送、商店管理 | 免費試用 | Basic：洽業務（詳情頁標示 14 天免費試用） | 電子票券/e-Coupon 訂單發送與管理 | [Auto-e-Coupon-Delivery](https://apps.shopline.tw/zh-hant/apps/Auto-e-Coupon-Delivery) |
| 107 | 顧客資料授權登入 | EC Apps | SHOPLINE 第一方 | 客户服務、商店管理 | 聯絡我們 | Basic：洽業務 | 顧客資料授權登入（跨應用 SSO） | [61a89c42edd864001d8a71a7](https://apps.shopline.tw/zh-hant/apps/61a89c42edd864001d8a71a7) |
| 108 | 多重管道登入 | EC Apps | SHOPLINE 第一方 | 客户服務 | 聯絡我們 | Basic：洽業務 | 多重管道登入（外部 CRM Token 自動登入） | [61a89c54edd864001d8a71a9](https://apps.shopline.tw/zh-hant/apps/61a89c54edd864001d8a71a9) |
| 109 | 聯絡我們彈窗新增手機號碼 | EC Apps | SHOPLINE 第一方 | 網店設計、客户服務 | 免費 | Basic：免費 | 「聯絡我們」彈窗加手機號碼欄位 | [61837c9cd1b175001e346d19](https://apps.shopline.tw/zh-hant/apps/61837c9cd1b175001e346d19) |
| 110 | 進階密碼校驗 | EC Apps | SHOPLINE 第一方 | 商店管理 | 免費 | Basic：免費 | 顧客密碼複雜度規則 | [complex-password](https://apps.shopline.tw/zh-hant/apps/complex-password) |
| 111 | 購買按鈕App (Buy Button App) | EC Apps | SHOPLINE 第一方 | 轉換優化、商品銷售 | 提供免費方案 | Basic：免費 | 購買按鈕（嵌入部落格/外部網頁） | [buy-button](https://apps.shopline.tw/zh-hant/apps/buy-button) |
| 112 | Custom Shipping Labels | Awesome Developer（SHOPLINE Limited） | SHOPLINE 第一方 | 尋找貨源與販售產品、商店管理 | 免費 | Basic：免費 | 非串接物流的自訂出貨標籤列印 | [custom-shipping-label](https://apps.shopline.tw/zh-hant/apps/custom-shipping-label) |

- **未列入清單但可直接開啟的 App**（2026-11-30 實測，HTTP 200）：
  - SHOPLINE 台灣電子發票服務（slug `Einvoice`；EC Apps；商店管理；方案「Basic：請洽 SHOPLINE 業務」；網店訂單自動開立、手動開立/作廢、實體店開立、中獎通知）— [apps.shopline.tw/zh-hant/apps/Einvoice](https://apps.shopline.tw/zh-hant/apps/Einvoice)
  - 多元預購活動頁模組(TW)（slug `sales-boost-tw`；EC Apps / SHOPLINE；網店設計；免費；元件包括銷售組合、累積金額進度條、**活動倒數時間**、活動商品累積銷量、**顯示商品剩餘庫存**，適用於募資預購、飢餓行銷）。前一輪筆記裡的名稱是「SHOP Builder - 促購元件 APP (TW)」 — [apps.shopline.tw/zh-hant/apps/sales-boost-tw](https://apps.shopline.tw/zh-hant/apps/sales-boost-tw)

### Inferences
- 112 個清單項目裡，很多其實**不是軟體 App**，而是「服務上架」：SHOPLINE 自家的廣告代操/LINE 媒體服務 9 個、廣告服務授權 1 個、搬站代辦 2 個（EasyList、忍者貓）、商標專利代辦 1 個、Eagleeye 廣告代操 1 個、資安健檢 1 個等，約 15 個。另外還有平台功能拆出來單獨收費的項目（10 個語言包、Open API、前台設計工具、定期購、登入整合 2 個等，約 16 個）。扣掉這些之後，**真正由第三方開發、可安裝的軟體 App 大約只有 60 個**（第三方 66 個扣掉搬站、商標、廣告代操、資安健檢等約 5 個服務型項目）。
- 前一輪官方說法「近 200 個 Apps」和本次實測的 112 個落差很大。可能的原因是官方數字合併了台灣與香港、或包含未公開/私有 App（例如上面 2 個隱藏 App）。這一點無法證實。

### Gaps
- 隱藏 App 可能不只 2 個。本輪只檢查了前一輪筆記提到的 slug，沒有辦法列舉所有未公開的 App。
- 很多「聯絡我們」的 App 沒有公開價格，實際售價要詢價才知道。

---

## Q3. 總數、免費 vs 付費、SHOPLINE 自製數量

### Takeaway
**112 個 App：免費 18 個（16%）、付費 94 個（84%，含「聯絡我們」）**。依開發者歸屬，**SHOPLINE 第一方 43 個＋集團 3 個＝46 個（41%）**，第三方 66 個（59%，52 個開發者帳號）。最明顯的特徵是**60% 的 App（67 個）卡片只顯示「聯絡我們」**，只有 19 個 App 在方案資料中有公開的 NT$ 價格。

### Cited Findings
- 商店自己的價格篩選結果：`pricing_mode=free` 有 **18** 個，`pricing_mode=recurring`（付費）有 **94** 個，合計 112 — [免費篩選](https://apps.shopline.tw/zh-hant/apps?pricing_mode=free)；[付費篩選](https://apps.shopline.tw/zh-hant/apps?pricing_mode=recurring)
- 卡片價格標籤分布：聯絡我們 67、免費試用 19、免費 18、TW$ 標價 6（Tagnology 評論口碑牆 TW$26880/年、漸強實驗室 TW$36000/年、Bunny Work TW$5280/月、韓文語言包 TW$5000/年、ShopWith TW$59800/年、Ocard TW$15000/年）、提供免費方案 2（Gogolook Watchmen、購買按鈕 App；這 2 個在篩選器中算付費）— [列表頁](https://apps.shopline.tw/zh-hant/apps)
- 18 個免費 App：
  - 第一方 9 個：廣告服務授權、商店移轉工具、YouTube Shopping 頻道串接、自動下架無庫存商品、SHOPLINE 聊天小工具、訂單狀態自動化 APP、聯絡我們彈窗新增手機號碼、進階密碼校驗、Custom Shipping Labels
  - 集團 3 個：Smart Push、OneShip、OneWarehouse
  - 第三方 6 個：Zotabox、Zotasell、AviviD.ai 猜你喜歡、Tracker、Polstar 客製商家地圖、dipp（dipp 安裝免費，但說明寫實際服務 NT$8,800–45,000）
  — [免費篩選](https://apps.shopline.tw/zh-hant/apps?pricing_mode=free)
- 第一方 43 個的組成：
  - EC Apps 22 個：10 個語言包、Open API、前台設計工具、商品列表頁展示個別規格、客製化信件寄件人服務、YouTube Shopping、定期購、顧客資料授權登入、多重管道登入、聯絡我們彈窗新增手機號碼、進階密碼校驗、購買按鈕、返多多 CashBack
  - SHOPLINE CST 9 個：廣告服務授權、企業＆團體帳號自動識別、Priority Pick、商店密碼保護、自訂訂單明細、商店移轉工具、自動下架無庫存商品、訂單狀態自動化、多款式商品圖片
  - TW Ad team 9 個：LINE 購物、LINE 購物直播、LINE Beacon、LINE POINTS 獎勵型廣告、LINE／Facebook／Google／Criteo 廣告代操、LINE 官方帳號代理
  - 其他 3 個：SHOPLINE COMMERCE PTE. LTD. 的 Multichannel Connect、Social Commerce 的 SHOPLINE 聊天小工具、Awesome Developer 的 Custom Shipping Labels
  — [EC Apps 開發者頁](https://apps.shopline.tw/zh-hant/developers/60f972c40949c5001dc4b339)；[TW Ad team（頁面標題「SHOPLINE 開發的應用」）](https://apps.shopline.tw/zh-hant/developers/65dc46680647e405c74ece7b)；[SHOPLINE COMMERCE 開發者頁](https://apps.shopline.tw/zh-hant/developers/62456bfaa8124a001da537e6)
- 集團 3 個：OneShip、OneWarehouse（開發者帳號 OneShip）、Smart Push。Smart Push 詳情頁自述「SmartPush 是 SHOPLINE 旗下首推的 EDM 及簡訊行銷工具」 — [OneShip 開發者頁](https://apps.shopline.tw/zh-hant/developers/60fa7b5572dfc8001db77ada)；[Smart Push](https://apps.shopline.tw/zh-hant/apps/SmartPush)
- 有多個 App 的第三方開發者：Reddoor/數聚國際（Justar）5 個（Eagleeye 系列 4 個＋Justar CDMP；另有 SHOPLINE x Justar Ads 用另一個帳號）、Tagnology 3 個、碩益/丰益科技 3 個（SAP×2、NetSuite）、beBit TECH 3 個（OmniSegment 系列）、欣新網 3 個（PowerOrder/PowerSecurity/PowerAI）、Zotabox 2 個、awoo 2 個 — 見 Q2 表格各列連結
- 公開 NT$ 價格的第三方 App（入門價）：MantaGO NT$499/月；Optimize99 NT$999/月（NT$9,999/年）；OOOPEN Lab NT$1,049/月；ezPretty NT$12,000/年＋開通 NT$3,000；Ocard NT$15,000/年；Feversocial NT$18,800/年；infFITS NT$23,040/年；Instagram 用戶口碑內容牆 NT$23,880/年；Besparks NT$24,999/年；Tagnology 評論口碑牆 NT$26,880/年；漸強 NT$36,000/年；HANDER NT$45,600/年；Bunny Work NT$5,280/月；ShopWith NT$59,800/年。最高方案有漸強 OMO 行銷方案 NT$213,600/年、Besparks O2O NT$109,999/年、Feversocial 忠誠引擎 NT$99,800/年、Optimize99 Pro NT$99,999/年 — 見 Q2 表格各列連結
- 有標示「N 天免費試用」的 App 共 19 個（第三方 13、第一方 6），試用期一律是 14 天 — 見 Q2 表格

### Inferences
- 第三方付費 App 公開入門價換算成月費，中位數大約 NT$2,400–2,500/月（14 個樣本，算法：有月價取月價，否則年價/12），大多是年約。這比較像 B2B SaaS 的定價，而不是自助型 App 的定價。
- 「聯絡我們」佔 60%，加上很多方案標示「請洽 SHOPLINE 業務」，代表**大多數交易經過 SHOPLINE 業務或開發者的人工銷售**，不是自助一鍵訂閱。2024 年宣傳的「一鍵訂閱」實際只涵蓋少數有公開價格的 App（推論）。

### Gaps
- 沒有安裝數、評分，無法依熱門程度排序全部 App。
- 「聯絡我們」類 App 的實際成交價格無法取得。

---

## Q4. Shopify 常見 App 類型在 SHOPLINE 台灣商店的有無（缺口比對）

### Takeaway
SHOPLINE 台灣商店在 **CDP/數據、LINE 對話式行銷與 AI 客服、ERP/進銷存/OMS、廣告（代操）、會員 CRM** 這幾類很擁擠。但 Shopify 上最熱門的一批**自助型、低價、前台轉換小工具**大多完全沒有，或只有 1 個高價企業方案。**完全沒有任何 App 的類型**：願望清單、貨到通知（back-in-stock）、退換貨、商品客製化選項、年齡驗證、Cookie 同意、配送日期選擇、B2B 批發價/報價、機器翻譯/多幣別、通用表單、社會證明（最近購買通知）、訂單詐欺偵測。**只有 1–2 個高價或第一方方案的類型**：商品評論、頁面編輯器、站內搜尋/篩選、SEO 工具、訂閱制、尺寸表、倒數計時。

### Cited Findings
以 2026-11-30 的 112 個公開 App＋2 個隱藏 App 為範圍。「原生功能」欄引用前一輪筆記（[shopline_tw_app_store.md](./shopline_tw_app_store.md)，來源是 support.shoplineapp.com 等），本輪沒有重新驗證。

| Shopify 類型 | 商店中有無 | SHOPLINE 台灣商店中的對應 App（價格） | 原生功能（依前一輪筆記） | 觀察 |
|---|---|---|---|---|
| 商品評論 / UGC | 有，但只有高價方案 | [Tagnology 評論口碑牆](https://apps.shopline.tw/zh-hant/apps/tagnology-review)（NT$26,880–46,880/年；LINE 邀評、momo/PChome 評價匯入、圖片評論、AI 匯總）；[Instagram 用戶口碑內容牆](https://apps.shopline.tw/zh-hant/apps/instagram-feed)（NT$23,880–46,880/年）；[ShopWith](https://apps.shopline.tw/zh-hant/apps/shopwith)（NT$59,800/年） | 有原生商品評價（可批量匯入） | 沒有免費或低價的照片/影片評論 App（類似 Judge.me、Loox 的定位）；UGC 只有 Tagnology 一家 |
| 加購 / 交叉銷售 / 組合 | 有 | [Zotasell](https://apps.shopline.tw/zh-hant/apps/zotasell-ai-smart-upsell)（免費：組合、Buy X Get Y、BOGO、贈品、購後頁推薦）；AI 推薦：[AviviD 猜你喜歡](https://apps.shopline.tw/zh-hant/apps/Likr-Digital-Sales-Manager)（免費）、[OmniSegment 輕量化 AI 推薦](https://apps.shopline.tw/zh-hant/apps/6694d5bd351f14bf8636626b)、[TalkPick 對話型 AI 推薦](https://apps.shopline.tw/zh-hant/apps/TalkPick-AI)（NT$10,000/月）、[awoo AMP](https://apps.shopline.tw/zh-hant/apps/awoo-AMP)、[Insider One](https://apps.shopline.tw/zh-hant/apps/insider-one-ai-omnichannelcdp) | 原生有加購品、任選優惠、購物車加價購 | **數量階梯折扣**（volume/tiered pricing）沒有專門的 App |
| 贈品 | 有 | Zotasell（商品贈品、訂單滿額贈品） | 原生有贈品活動 | — |
| 彈窗 / 名單蒐集 | 有 | [Zotabox](https://apps.shopline.tw/zh-hant/apps/zotabox-promotion-conversion-tool)（免費：彈窗、排程橫幅、懸浮按鈕、LINE 加好友領券）；[CvChat](https://apps.shopline.tw/zh-hant/apps/CvChat)（離站攔截導入 LINE OA）；[OOOPEN Lab](https://apps.shopline.tw/zh-hant/apps/ooopenlab)（測驗、名單蒐集）；[Feversocial](https://apps.shopline.tw/zh-hant/apps/marketing-gamification-tools)（官網 Popup） | — | 以導入 LINE 好友為主；沒有以 Email 名單為核心的 capture 工具（類似 Privy、Klaviyo forms） |
| 倒數計時 / 緊迫感 / 社會證明 | 部分 | [Optimize99](https://apps.shopline.tw/zh-hant/apps/optimize99) 方案含「倒數計時器」「限時限量衝動外掛」（NT$9,999/年起）；隱藏 App [多元預購活動頁模組(TW)](https://apps.shopline.tw/zh-hant/apps/sales-boost-tw)（免費：活動倒數、累積銷量、剩餘庫存） | — | **最近購買通知、即時瀏覽人數**這類社會證明：0 個（全站搜尋「最近購買」「社會證明」都沒有結果） |
| 會員 / 忠誠度 / 推薦 | 有，很擁擠 | [Ocard](https://apps.shopline.tw/zh-hant/apps/ocard-crm-system)（NT$15,000/年）、[Omnichat 會員模組](https://apps.shopline.tw/zh-hant/apps/omnichat)、[MantaGO](https://apps.shopline.tw/zh-hant/apps/mantago)（NT$499/月起）、[Besparks CRM](https://apps.shopline.tw/zh-hant/apps/besparks-crm)、[Feversocial 忠誠引擎](https://apps.shopline.tw/zh-hant/apps/marketing-gamification-tools)、[漸強](https://apps.shopline.tw/zh-hant/apps/Crescendo-lab)；推薦：[SOOCKER 好友推薦](https://apps.shopline.tw/zh-hant/apps/LINE-marketing) | 原生有 5 級會員、點數、購物金 | 都是 LINE 會員卡/CRM 形態，自助型的點數+推薦 App（類似 Smile.io）沒有 |
| 願望清單 | **無** | 0 個（全站關鍵字「願望/收藏清單/wishlist」都沒有結果） | 前一輪未查證 | 缺口；但要先確認原生是否已有「追蹤清單」功能 |
| 貨到通知 back-in-stock | **無** | 0 個（「貨到通知/到貨通知/補貨通知」都沒有結果） | 前一輪未查證 | 缺口；同樣要先確認原生功能 |
| 預購 | 第一方 | [Priority Pick](https://apps.shopline.tw/zh-hant/apps/bulk-fulfill-split-orders)（預購/代購訂單配貨、拆單）；隱藏的多元預購活動頁模組 | 原生有預購商品 | 沒有第三方預購 App |
| 聯盟 / 網紅 | 有 | [ShopWith](https://apps.shopline.tw/zh-hant/apps/shopwith)、[Kolr](https://apps.shopline.tw/zh-hant/apps/Kolr)、[SOOCKER](https://apps.shopline.tw/zh-hant/apps/LINE-marketing)、[返多多 CashBack](https://apps.shopline.tw/zh-hant/apps/SHOPLINE-X-CASHBACK)（CPS）、[LINE 購物](https://apps.shopline.tw/zh-hant/apps/lineshopping-service) | 原生有網紅分潤、團購、獨立分潤賣場 | 原生功能加上多家廠商，已經偏飽和 |
| 線上客服 / 聊天機器人 | 有，很擁擠 | [SHOPLINE 聊天小工具](https://apps.shopline.tw/zh-hant/apps/63a2b2930064c0001dd692f9)（免費）、[RACCOON AI](https://apps.shopline.tw/zh-hant/apps/raccoonai-install-official)、[BotBonnie](https://apps.shopline.tw/zh-hant/apps/appier-ec-integration)、[Alta.DI](https://apps.shopline.tw/zh-hant/apps/Alta-DI)、[CvChat](https://apps.shopline.tw/zh-hant/apps/CvChat)、MantaGO、Omnichat、漸強、[EVOX 聯絡中心](https://apps.shopline.tw/zh-hant/apps/callcenter-EVOX) | 原生有訊息中心 | 飽和 |
| Email / 簡訊 / LINE 行銷 | 有，很擁擠 | [Smart Push](https://apps.shopline.tw/zh-hant/apps/SmartPush)（免費，集團）、漸強、BotBonnie、Besparks、[ORCA](https://apps.shopline.tw/zh-hant/apps/6540998be450fd70967e17ce)（Email/SMS MA）、CDP 類（Insider、[iKala](https://apps.shopline.tw/zh-hant/apps/iKala-CDP)、[Eagleeye CDP](https://apps.shopline.tw/zh-hant/apps/eagleeyecdp)、[OmniSegment](https://apps.shopline.tw/zh-hant/apps/bebittechtest)） | 原生廣播中心可發 Email、SMS、LINE | 飽和 |
| 頁面編輯器 / Landing page | 幾乎沒有第三方 | 第一方 [前台設計工具](https://apps.shopline.tw/zh-hant/apps/layout-engine)（HTML/CSS/JS 權限，洽詢）；隱藏的多元預購活動頁模組 | 原生有 SHOP Builder | **第三方拖拉式頁面編輯器：0 個** |
| 商品選項 / 客製化 | **無** | 0 個（只有展示類的[多款式商品圖片](https://apps.shopline.tw/zh-hant/apps/multi-variation-image)、[列表頁展示個別規格](https://apps.shopline.tw/zh-hant/apps/ProductListPageDisplaysVariations)） | — | 刻字、上傳檔案、自訂欄位、條件選項類 App 都沒有 |
| 尺寸表 / 尺寸推薦 | 1 個 | [infFITS 智慧尺寸AI](https://apps.shopline.tw/zh-hant/apps/inffits_oauth)（NT$23,040/年起；AI 尺寸推薦＋尺寸表） | — | 只有高價 AI 方案，沒有簡單尺寸表 App |
| 商品篩選 / 站內搜尋 | 部分 | [awoo AMP](https://apps.shopline.tw/zh-hant/apps/awoo-AMP) 含「站內搜尋優化」（洽詢，企業級） | — | 沒有專門的搜尋/篩選 App（類似 Searchanise、Boost） |
| SEO / 圖片優化 | 部分（以服務為主） | [awoo GEO/SEO](https://apps.shopline.tw/zh-hant/apps/awoo-geo-seo)（顧問＋工具，洽詢）；[Eagleeye GA4/GSC 報表](https://apps.shopline.tw/zh-hant/apps/65671b0333f06b0181cb6da2)；[dipp](https://apps.shopline.tw/zh-hant/apps/dipp-ecommerce-solution)（圖片製作、AI 去背，不是壓縮）；搬站服務含 SEO 轉移 | 前一輪：SHOPLINE 以代操服務提供 SEO | 自助型 SEO 健檢、meta/alt/schema、圖片壓縮 App：0 個 |
| 翻譯 / 多幣別 | 部分（第一方手動） | 10 個第一方語言包（每個年繳 NT$5,000；只提供手動填寫欄位） | — | **機器翻譯 App：0 個；匯率/幣別切換 App：0 個** |
| 訂閱制 | 第一方 | [定期購](https://apps.shopline.tw/zh-hant/apps/product-subscription)（EC Apps，洽詢） | 原生付費模組 | 沒有第三方訂閱 App |
| B2B / 批發 | **幾乎無** | 第一方 [企業＆團體帳號自動識別](https://apps.shopline.tw/zh-hant/apps/member-register-auto)（企業信箱驗證，提供專屬優惠）；[YOUNID](https://apps.shopline.tw/zh-hant/apps/younid)「批發+電商複合版」ERP | — | 批發價目表、詢價/報價、MOQ、月結付款類 App：0 個 |
| 物流 / 追蹤 / 配送日期 | 物流很擁擠，配送日期沒有 | [OneShip](https://apps.shopline.tw/zh-hant/apps/oneship)、[OneWarehouse](https://apps.shopline.tw/zh-hant/apps/OneWarehouse)、[Tracker](https://apps.shopline.tw/zh-hant/apps/6482fc2e36c4a1d7bdcdba48)（免費物流查詢）、[Custom Shipping Labels](https://apps.shopline.tw/zh-hant/apps/custom-shipping-label)、[Boxful](https://apps.shopline.tw/zh-hant/apps/boxful-fulfillment)、[PackAge+](https://apps.shopline.tw/zh-hant/apps/Package-plus)、[ECsolution](https://apps.shopline.tw/zh-hant/apps/ecsolution)、[PowerOrder](https://apps.shopline.tw/zh-hant/apps/PowerOrder) | 原生有超取、宅配 | **指定到貨日/時段選擇：0 個**；品牌化追蹤頁也沒有（Tracker 是消費者 App） |
| 退換貨 | **無** | 0 個（「退貨/退換」只在 ERP 功能或「降低退換貨」的宣傳文字中出現） | — | 明確缺口 |
| 發票 / 揀貨單 / 出貨單列印 | 第一方 | [自訂訂單明細](https://apps.shopline.tw/zh-hant/apps/customize-order-invoice)（NT$3,500/年）；Custom Shipping Labels（免費）；隱藏的[台灣電子發票服務](https://apps.shopline.tw/zh-hant/apps/Einvoice)；ERP 類也能開發票 | 原生有電子發票 | 第一方已經涵蓋 |
| 庫存 / ERP | 有，很擁擠（約 15 個） | 文中、A1、輔翼、雲端小幫手、Bunny Work、YOUNID、ECsolution、WeP、數碼動量、SAP S/4HANA、SAP B1、NetSuite×2、HANDER、PowerOrder | — | 飽和 |
| 多通路 / 市集同步 | 有 | 第一方 [Multichannel Connect](https://apps.shopline.tw/zh-hant/apps/multichannel-connect)（**只支援 Shopee TW**）；OMS 類：[雲端小幫手](https://apps.shopline.tw/zh-hant/apps/custom)（蝦皮、Yahoo、露天、momo、LINE 購物、樂天等）、[HANDER](https://apps.shopline.tw/zh-hant/apps/HANDER-OMS-Tradevan-service)（蝦皮、MOMO 自動抓單）、Boxful | — | 沒有 Google Shopping、Meta 商品目錄的 feed App（GMC 只出現在 YouTube Shopping 前置條件） |
| 會計 / 利潤分析 | 部分 | 含財會的 ERP（文中自動產生傳票、輔翼財務會計、數碼動量財務）；[Bunny Work](https://apps.shopline.tw/zh-hant/apps/bunnywork) 營運儀表板；Eagleeye [廣告綜合報表](https://apps.shopline.tw/zh-hant/apps/6576e7bb2ea433578de16302) | 原生有數據分析中心 (Pro) | 輕量的訂單利潤/毛利（含廣告成本）App（類似 BeProfit）：0 個 |
| 表單 | 部分 | OOOPEN Lab、Feversocial（測驗、問卷） | — | 通用表單建立器（聯絡表單、自訂註冊欄位）：0 個 |
| 年齡驗證 | **無** | 0 個 | — | 缺口（酒類、電子菸法規情境要另外評估） |
| Cookie 同意 | **無** | 0 個（「cookie」只出現在 CDP 說明中） | — | 缺口 |
| 詐欺 / 安全 | 部分（角度不同） | [Gogolook Watchmen](https://apps.shopline.tw/zh-hant/apps/63044defd31abf001dd7cf73)（Whoscall 認證號碼、偽冒偵測，有免費方案）；[PowerSecurity](https://apps.shopline.tw/zh-hant/apps/PowerSecurity)（資安健檢服務）；[進階密碼校驗](https://apps.shopline.tw/zh-hant/apps/complex-password) | — | 訂單詐欺風險評分（類似 Signifyd、NoFraud）：0 個 |
| AI 工具 | 有，很多 | 漸強 AI 助理、RACCOON AI、Alta.DI、TalkPick、OmniSegment AI 推薦、AviviD、awoo AMP（AI 標籤、以圖產文）、awoo GEO、[Justar Ads](https://apps.shopline.tw/zh-hant/apps/SHOPLINE-Justar)（AI 素材）、[PowerAI](https://apps.shopline.tw/zh-hant/apps/PowerAI)、infFITS、Zotasell AI、CvChat AI、dipp AI 去背、iKala AI CDP、Kolr AI、OOOPEN Lab AI 內容 | 前一輪：官方 MCP（2026-06） | AI 集中在客服和推薦；**獨立的 AI 商品文案/上架、AI 商品圖/模特圖、AI 翻譯 App 沒有** |

其他 Shopify 也有、在本商店找到的類型：
- 門市地圖（store locator）：[Polstar 客製商家地圖](https://apps.shopline.tw/zh-hant/apps/polstarmap)（免費）
- 預約：[ezPretty](https://apps.shopline.tw/zh-hant/apps/ezpretty-booking)（NT$12,000/年＋開通 NT$3,000）
- 電子票券：[Auto e-Coupon Delivery](https://apps.shopline.tw/zh-hant/apps/Auto-e-Coupon-Delivery)
- A/B 測試：[Optimize99](https://apps.shopline.tw/zh-hant/apps/optimize99)
- 影音/直播購物：[Livebuy](https://apps.shopline.tw/zh-hant/apps/livebuy)、[LINE 購物直播](https://apps.shopline.tw/zh-hant/apps/linelive-service)
- 購買按鈕：[Buy Button](https://apps.shopline.tw/zh-hant/apps/buy-button)
- 密碼保護：[商店密碼保護](https://apps.shopline.tw/zh-hant/apps/password-protection)（NT$99/月）
- 隱藏缺貨商品：[自動下架無庫存商品](https://apps.shopline.tw/zh-hant/apps/65372b671f7b2e7931c2f2d5)（免費）
- 搬站：[商店移轉工具](https://apps.shopline.tw/zh-hant/apps/migration-tool-app)（免費）、EasyList、忍者貓

### Inferences
- **最明確的空白**是 Shopify 上大量安裝、單價低、可以自助安裝的「前台轉換/售後小工具」：願望清單、貨到通知、退換貨入口、商品客製選項、配送日期、社會證明通知、Cookie/年齡驗證、通用表單、機器翻譯/多幣別、B2B 批發價。台灣站這些類型都是 0 個。
- 但要注意：其中幾類 SHOPLINE 可能已有原生功能（例如願望清單/追蹤清單、貨到通知、多幣別顯示），本輪無法到 support.shoplineapp.com 驗證。**在把它們列為機會之前，需要先查證原生功能**。
- **「有但只有高價企業方案」的類型**（評論、尺寸、UGC、站內搜尋、SEO、A/B 測試）也是機會：可以做低價、自助的版本，切入中小型商家。
- 擁擠或由原生/第一方佔據的類型（CDP、LINE CRM/客服、ERP/OMS、廣告、會員、聯盟、物流、發票），新進者很難切入。

### Gaps
- 原生功能（願望清單、貨到通知、多幣別、退換貨申請流程）是否存在，本輪無法驗證，因為 support.shoplineapp.com 回 403。
- 沒有安裝數，無法量化各類型的實際需求強度。

---

## Q5. 首頁的「熱門」「精選」「最新」等清單

### Takeaway
首頁有 6 個 App 區塊：精選合作夥伴（9 個，和 `/collections/recommends` 相同）、數據賦能解決方案（2 個）、本月熱門擴充功能（10 個）、商家最愛（3 個）、最新上架擴充功能（12 個）、同類型商家推薦（分頁籤，各 12 個）。熱門和商家最愛以**免費的第一方工具**為主。精選夥伴則全部是**洽詢或年費制的第三方行銷/CRM/數據方案**。

### Cited Findings
- **SHOPLINE 精選合作夥伴（9）**：OmniSegment CDP 行銷雲、Instagram 用戶口碑內容牆、Feversocial 發燒互動、awoo 人工智慧行銷平台 (AMP)、Omnichat 全通路會員模組、OOOPEN Lab、infFITS 智慧尺寸AI、漸強實驗室、Ocard CRM。這 9 個和「SHOPLINE 精選擴充功能」集合頁完全相同 — [首頁](https://apps.shopline.tw/zh-hant)；[collections/recommends](https://apps.shopline.tw/zh-hant/collections/recommends)
- **數據賦能解決方案（spotlight，2）**：OmniSegment CDP 行銷雲、awoo AMP。標語是「從數據到行動！助力零售品牌實現數據變現」 — [首頁](https://apps.shopline.tw/zh-hant)
- **本月熱門擴充功能（10，依顯示順序）**：進階密碼校驗（免費，第一方）、SHOPLINE 聊天小工具（免費，第一方）、訂單狀態自動化 APP（免費，第一方）、Zotabox（免費）、雲端小幫手@莫筆克（聯絡我們）、Smart Push（免費，集團）、OneShip（免費，集團）、Open API（聯絡我們，第一方）、Tagnology 評論口碑牆（TW$26880/年）、OOOPEN Lab（免費試用）。這 10 個在列表頁頂部也會顯示 — [首頁](https://apps.shopline.tw/zh-hant)；[列表頁](https://apps.shopline.tw/zh-hant/apps)
- **商家最愛（3，標語「最受 SHOPLINE 品牌喜愛的擴充功能都在這！」）**：訂單狀態自動化 APP、購買按鈕App (Buy Button App)、SHOPLINE 聊天小工具（3 個都是第一方） — [首頁](https://apps.shopline.tw/zh-hant)
- **最新上架擴充功能（12）**：Tagnology 評論口碑牆、文中ERP資料串接、OOOPEN Lab、Zotabox、SHOPLINE x Justar Ads、Feversocial、A1商務應用雲、EasyList 電商搬站服務、SHOPLINE 商店搬站管家｜忍者貓、Insider One、輔翼科技雲端ERP、漸強實驗室（和列表頁預設排序的前 12 個相同） — [首頁](https://apps.shopline.tw/zh-hant)
- **同類型商家推薦**：頁籤為轉換優化／庫存出貨管理／網店設計。預設的「轉換優化」頁籤顯示 Tagnology、OOOPEN Lab、Zotabox、Justar Ads、Feversocial、Insider One、漸強、Instagram 用戶口碑內容牆、Besparks CRM、廣告服務授權、返多多 CashBack、Zotasell — [首頁](https://apps.shopline.tw/zh-hant)
- **成功案例（2）**：「告別行銷燒錢戰！SHOPLINE 攜手 Tagnology、Bello Store 打造零售電商超強轉換引擎」、「遊戲助攻衝出 6 成轉換率！康鮮 NISORO 靠互動式行銷打造雙贏顧客體驗」 — [首頁](https://apps.shopline.tw/zh-hant)
- 詳情頁 JSON 的 `s3_updated_at` 欄位顯示，最近更新的是 Tagnology 評論口碑牆（2026-11-22）、文中ERP（2026-11-16）、OOOPEN Lab（2026-11-10），和「最新上架」的順序一致 — [Tagnology 評論口碑牆](https://apps.shopline.tw/zh-hant/apps/tagnology-review)

### Inferences
- 「熱門」和「商家最愛」以免費第一方工具為主，前一輪「多數商家只裝免費 App」的推論在本輪得到加強。第三方能進熱門榜的，只有免費的 Zotabox，以及 Tagnology、OOOPEN Lab、雲端小幫手。
- 精選與 spotlight 版位全部給洽詢/年費制的大型夥伴（CDP、CRM、AI），代表 SHOPLINE 把版位當成**夥伴行銷資源**，而不是依安裝量排名（推論）。
- 最新上架以 ERP、搬站服務、廣告、CDP 為主，顯示 2026 年新進夥伴仍偏 B2B 服務型。

### Gaps
- 「本月熱門」的計算方式（安裝數、瀏覽數或人工挑選）沒有公開。

---

## Q6. shopline.tw 上的開發者/合作夥伴資訊（上架、分潤、審核）與安裝/計費機制

### Takeaway
shopline.tw/cooperate 只提供合作類型說明和聯絡表單（partnerstw@shopline.com），**沒有公開分潤比例、審核流程或上架費**。不過從商店資料可以看出兩件事：（1）安裝流程走 developers.shoplineapp.com 的 OAuth（Doorkeeper）；（2）SHOPLINE 對部分第三方 App **另外向商家收取開通費/維護費**（RACCOON AI 頁面有明文說明），這是目前唯一能看到的平台抽成證據。

### Cited Findings
- 合作類型共 4 種：策略合作夥伴；代理商與聯盟夥伴（「優渥的獎金制度」，代理商有金/銀/銅級認證標章）；**開發者合作夥伴**（「將您的服務開發成應用程式上架到 SHOPLINE 擴充功能商店，讓 SHOPLINE 商家看到您的服務優勢，成為你的客戶！」）；技術合作夥伴（客製化需求、系統串接、網頁設計）。四大優勢是客戶轉介、拓展服務範疇、三贏創造收入、專人輔導（產品介紹、技術文件、培訓課程與工作坊、專人諮詢）。頁面寫「全球超過 700,000 商家已使用 SHOPLINE」。聯絡窗口是 SHOPLINE 商務夥伴事業部 partnerstw@shopline.com，表單欄位包括合作夥伴類型與合作概念 — [shopline.tw/cooperate](https://shopline.tw/cooperate)
- 該頁**沒有**分潤比例、審核標準、上架費、SLA 或計費 API 的任何文字 — [shopline.tw/cooperate](https://shopline.tw/cooperate)
- 精選夥伴頁的分類是：金流 & 物流、數位行銷、行銷科技、代理商夥伴、聯盟行銷夥伴、其他（夥伴名單以圖片呈現，沒有取得文字） — [shopline.tw/selectedpartners](https://shopline.tw/selectedpartners)
- 安裝流程：前端程式碼會組出 `https://developers.shoplineapp.com/oauth/authorize?client_id={doorkeeper_uid}&response_type=code&redirect_uri=urn:ietf:wg:oauth:2.0:oob`，並附加 `version_type=LIVE`、`merchant_id`、`is_free_trialable=true` 等參數。也就是說，每個 App 都是 developers.shoplineapp.com 上的 OAuth client — [apps.shopline.tw 前端 JS（列表頁載入的 chunk）](https://apps.shopline.tw/zh-hant/apps)
- 安裝按鈕類型（`action_button_settings.link_to`）：external 50 個（導向開發者網站；第三方 44 個）、admin 18 個（導向 SHOPLINE 後台）、extension 12 個（後台內嵌擴充功能）、未設定 32 個。「聯絡我們」的聯絡方式（`installation_contact_type`）：INTERCOM（SHOPLINE 線上客服）48 個、URL 28 個、EMAIL 27 個、未設定 9 個 — 依 112 個詳情頁 JSON 統計，例：[winton](https://apps.shopline.tw/zh-hant/apps/winton)
- 前台擴充：20 個 App 宣告支援網店版型（9 種主題），代表它們會在前台注入元件，例如 Tagnology、Zotabox、Zotasell、Insider One、Instagram 牆、聊天小工具、infFITS、Livebuy、Optimize99、Polstar、Tracker 等。另有 3 個 App 宣告 app widget 頁面類型（page／products／one-page-stores）：Instagram 用戶口碑內容牆、Livebuy、infFITS — 例：[instagram-feed](https://apps.shopline.tw/zh-hant/apps/instagram-feed)
- **SHOPLINE 端收費的證據**：RACCOON AI 詳情頁寫「此擴充服務需要向 SHOPLINE 支付每月維護費或每年維護費，且此費用不包含 RACCOON AI 的方案費，RACCOON AI 方案費將由 JTCG 業務與您報價及收款／年維護費：NT$5,000/年／月維護費：NT$450/月」 — [RACCOON AI 聊天機器人](https://apps.shopline.tw/zh-hant/apps/raccoonai-install-official)
- 詳情頁 JSON 的 `additional_fee`（頁面不顯示）列出 10 個第三方 App 的開通費/維護費：文中ERP（開通 NT$3,000；維護 NT$250/月或 NT$3,000/年）、Besparks（維護 NT$250/月或 NT$3,000/年）、ezPretty（開通 NT$3,000）、Ocard（開通 NT$3,000；維護 NT$458/月或 NT$5,500/年）、WeP（開通 NT$5,000；維護 NT$550/月或 NT$5,500/年；方案名稱就叫「開通維護費」）、Boxful（開通 NT$3,000；維護 NT$5,000/年）、iKala CDP（開通 NT$4,999；維護 NT$5,500/年）、SOOCKER（開通 NT$3,000；方案名稱「好友分潤開通費用」）、數碼動量ERP（開通 NT$3,000；維護 NT$3,000/年）、Eagleeye CDP（開通 NT$5,000；維護 NT$5,500/年） — 例：[Ocard](https://apps.shopline.tw/zh-hant/apps/ocard-crm-system)、[WeP](https://apps.shopline.tw/zh-hant/apps/WeP)
- 反例：LINE 購物頁寫「SHOPLINE 為 LINE 購物合作夥伴，協助代收付，且不另收開店費、系統維護費」 — [LINE 購物](https://apps.shopline.tw/zh-hant/apps/lineshopping-service)
- 有些方案名稱直接寫「SHOPLINE Only／此方案僅供 SHOPLINE 人員選擇」（awoo AMP），也就是 SHOPLINE 內部人員可以代商家開通方案 — [awoo AMP](https://apps.shopline.tw/zh-hant/apps/awoo-AMP)

### Inferences
- 平台變現模式看起來是：（a）SHOPLINE 對部分第三方 App 向商家收取**固定的開通費（約 NT$3,000–5,000）與年維護費（約 NT$3,000–5,500）**，開發者自己的方案費另外收；（b）部分 App 由 SHOPLINE 業務代為報價、收款（「請洽 SHOPLINE 業務」）。這和 Shopify 依 App 營收抽成的模式不同。前一輪筆記提到 Omnichat「SHOPLINE 端另收 Apps Store 安裝費」，以及鼎新 A1「一次性 NT$5,000＋年維護 NT$5,500」，都和這個模式吻合。
- 新開發者要上架，只能透過 partnerstw@shopline.com 和業務洽談，沒有自助式 Partner Portal（台灣版）。上架門檻、分潤和審核標準都要直接洽 SHOPLINE。

### Gaps
- 開發者端的分潤比例（如果有）、審核流程與時程、是否強制使用 SHOPLINE 計費：公開頁面都沒有資料。
- `additional_fee` 是不是一律由 SHOPLINE 收取、是否套用到所有第三方 App，只有 RACCOON AI 一例有明文說明，其他 App 是推論。
