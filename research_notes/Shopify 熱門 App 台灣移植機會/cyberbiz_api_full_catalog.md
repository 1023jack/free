# CYBERBIZ App Market 完整目錄（API 全量資料解析，2026-11-30）

> 資料來源：協調者於 2026-11-30 經使用者同意，從 `api-appstore.cyberbiz.io` 下載以下資料。本研究只在本機解析，沒有再發出任何網路請求：`GET /api/applications?per_page=100&page=1..3`（共 222 筆）、`GET /api/applications/{uuid}`（222 筆詳情，含 partner 與 categories）、`GET /api/categories`、`GET /api/categories/{slot}/applications`（6 個分類，共 156 個分類位置）。
> 這支 API 是 appmarket.cyberbiz.io 前端用來顯示分類頁、搜尋頁與 App 詳情頁的同一個後端。下文引用的 App 描述原文都出自詳情 JSON，也就是公開 App 頁實際顯示的內容。
> 本檔不修改 `cyberbiz_app_market.md` 與 `cyberbiz_full_catalog.md`，結論如有衝突，以本檔為準。

## Q1. 哪些 App 真的在架（公開可見）？判定規則與數量

### Takeaway
**222 筆全部是公開在架 App**，API 看不到草稿或下架項目。其中 **151 筆可從 6 個分類頁瀏覽**；另外 **71 筆沒有任何分類**，只能從搜尋、首頁區塊、開發商頁或直接連結找到。`published_at` 欄位**不能**用來判斷是否可見：有 163 筆是 null，包括 34 筆本研究先前已確認在架的 App。

### Cited Findings
- 清單端點的分頁資訊為 `total: 222, last_page: 3, per_page: 100` — [applications 清單](https://api-appstore.cyberbiz.io/api/applications?per_page=100&page=1)
- 前端 bundle 顯示，搜尋頁就是呼叫 `/applications?q=&page=&per_page=&category=`，所以這 222 筆就是公開搜尋的母體 — [appmarket _app bundle](https://appmarket.cyberbiz.io/_next/static/chunks/pages/_app-9dbafee020be8522.js)
- 判定依據：
  - (1) 上一輪從公開頁面確認在架的 56 款，**56/56 都在這 222 筆裡**。
  - (2) 上一輪在 WP 首頁排行榜找到 5 個 UUID，它們的公開 App 頁回傳空 OG（推定已刪除）；另有 2 個假 UUID。這 7 個**都不在** 222 筆內。
  - 因此可以推定 API 只會回傳仍可公開顯示的 App — [applications 清單](https://api-appstore.cyberbiz.io/api/applications?per_page=100&page=1)；[appmarket 首頁](https://appmarket.cyberbiz.io/)
- 分類端點：行銷導流 marketing 61、會員互動 customer_engagement 38、跨境商務 global_commerce 19、商店設計 store_design 15、數據整合 data_integration 13、商店營運 operations 10，合計 156 個位置、151 個不重複 App。5 款同時屬於兩個分類：電商工廠、OmniSegment CDP、Super 8、欣新網 PowerAI、SOOCKER 好友推薦。詳情 JSON 的 `categories` 與分類端點結果有 217/222 筆一致 — [categories/marketing/applications](https://api-appstore.cyberbiz.io/api/categories/marketing/applications)
- 71 筆無分類的 App 中，有 9 筆是上一輪已從公開頁面確認可見的：infFITS AI 找尺寸、藍猴 LINE POINTS、將能數位行銷、Rule Check、Justar CDMP、ChiChat、TD 圖靈數位｜即時分析報告、Macaca、PackAge+。其中 Macaca 還出現在 Next.js 首頁「新進應用程式」區塊 — [appmarket /zh-TW](https://appmarket.cyberbiz.io/zh-TW)
- 71 筆無分類的組成：referral 61、oauth 9、ec_plugin 1；服務 40、軟體 27、媒體 4。建立年份多為 2023 年（45 筆）；**60 筆最後更新停在 2024 年** — [applications 清單](https://api-appstore.cyberbiz.io/api/applications?per_page=100&page=1)
- 全體 222 筆的最後更新年份：2024 年 158 筆、2025 年 50 筆、2026 年 14 筆。建立年份：2023 年 141、2024 年 58、2025 年 15、2026 年 8 — [applications 清單](https://api-appstore.cyberbiz.io/api/applications?per_page=100&page=1)
- 明顯過時或殘留的 listing：「WellySEO 自然流量提升專案【2023限時體驗方案】」、「TenMax GA3 智能備份方案」（GA3 已停用）、「鼎新數據服務平台-UAT」（名稱帶 UAT，看起來是測試串接）、「CYBERBIZ OPENPOINT」（描述與短描述都是空白） — 見 Q2 表格各 App URL

### Inferences
- 「在架」與「可瀏覽」要分開看：222 筆都可透過搜尋或連結取得；只有 151 筆會出現在分類頁。沒有分類的 71 筆以 2023–2024 年上架、之後沒再更新的服務型 listing 為主，實際曝光很低。
- 官方說法「超過100款」（市集首頁）和「200+ 款」（官網 solution 頁）都可以用 222 這個數字解釋，但 222 筆裡將近一半是服務或代操，不是軟體 App（見 Q3）。

### Gaps
- 沒有逐一驗證另外 166 筆的公開 App 頁（依指示不再連網）。「222 筆皆在架」是根據 56/56 吻合、7 個失效 UUID 全部缺席所做的推定。
- API 沒有安裝數、評分或排序權重欄位，無法得知各 App 的實際使用量。

## Q2. 全部 222 款 App 清單

### Takeaway
222 筆來自 118 個開發商帳號。CYBERBIZ 自製 6 筆；以 CYBERBIZ 帳號代上架的第三方 3 筆；其餘 213 筆是第三方。依 type 分：**oauth 41 筆**（有 OAuth 安裝授權流程，是真正與商店資料串接的 App）、**referral 179 筆**（176 筆設有 `referral_url`，按鈕導到夥伴自家網站或表單）、old_app 1 筆、ec_plugin 1 筆。價格不是結構化欄位，下表的「計價」是從描述原文擷取。

### Cited Findings
- 欄位說明：
  - **自製判定**：partner 為 CYBERBIZ（@cyberbiz.io）且開發者信箱也是 cyberbiz.io，算「CYBERBIZ 自製」：AUTOMATION、Meta Ads、CHANNEL BRIDGE、GA4、OPENPOINT，以及電商工廠（op01@cyberbiz.io，標題寫「CYBERBIZ 自營」）。partner 為 CYBERBIZ、但開發者信箱屬於他人的，算「代上架第三方」：Affiliates.One（old_app，support@upstartdna.com）、iChannels（ec_plugin，service@ichannels.com.tw）、一起夢想（service@510.org.tw）。
  - **種類**：本研究依名稱與描述人工判定為軟體／平台、服務（代操、顧問、設計、製作、法律、物流服務）或媒體／流量（廣告聯播、流量採購）。
  - **方案代碼**（中文名取自 App Market 前端 i18n）：TW+/G 是 `enterprise master_plus advance_plus boss_plus global_business global_advanced`，即企業版、高手 plus、進階 plus、專業 plus、Global Business、Global Advanced；TW+ 是去掉 Global 方案；ALL 是全部方案。
  - ★ 表示上一輪已從公開頁面確認可見的 56 款之一。
  - 來源：[applications 清單](https://api-appstore.cyberbiz.io/api/applications?per_page=100&page=1)；[categories](https://api-appstore.cyberbiz.io/api/categories)；方案中文名見 [App 頁 SSR i18n（market_navbar.cover）](https://appmarket.cyberbiz.io/application/d33112fa-abb6-4acb-8a80-5b06fb2e62bc)
- App 詳情頁按鈕字串：oauth 型是「安裝應用程式」；referral 型是「點我了解更多」；另有提示「部分應用程式僅支援有 API 的版本」 — [App 頁 SSR i18n（marketApplicationInfo）](https://appmarket.cyberbiz.io/application/d33112fa-abb6-4acb-8a80-5b06fb2e62bc)

| # | App 名稱 | 開發商（partner） | 自製/第三方 | 分類（API） | type | 種類 | 功能標籤 | 方案 | 計價（描述原文擷取） | 一句話功能 | URL |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | CYBERBIZ-AUTOMATION★ | CYBERBIZ | CYBERBIZ 自製 | 會員互動 | oauth | 軟體/平台 | CDP/行銷自動化/EDM | TW+ | 未標示 | CYB商家專屬行銷自動化工具，輕鬆完成品牌會員再行銷、提升訂單轉換率 | [d33112fa](https://appmarket.cyberbiz.io/application/d33112fa-abb6-4acb-8a80-5b06fb2e62bc) |
| 2 | 電商工廠 | 電商工廠 | CYBERBIZ 自製 | 商店營運、商店設計 | referral | 服務 | 代營運/顧問/教育 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | CYBERBIZ 自營 ｜ 架站神隊友 | [149c79ce](https://appmarket.cyberbiz.io/application/149c79ce-be42-4ad4-aaf2-b48899ed4d33) |
| 3 | CYBERBIZ CHANNEL BRIDGE★ | CYBERBIZ | CYBERBIZ 自製 | 商店營運 | oauth | 軟體/平台 | 多通路/導購平台 | TW+/G+Pro | 免費：「目前可免費使用；未來可能依功能提供收費方案」 | CYBERBIZ CHANNEL BRIDGE | [eb67e6a5](https://appmarket.cyberbiz.io/application/eb67e6a5-d38f-4a86-a1a4-8d5727dae0db) |
| 4 | CYBERBIZ Meta Ads★ | CYBERBIZ | CYBERBIZ 自製 | 行銷導流 | oauth | 軟體/平台 | 廣告投放/受眾 | ALL | 洽詢/申請：洽詢／填表（未列價格） | 一站式廣告工具，整合 EC 資料優化投放，助商家獲取最佳廣告成效。 | [ab5e83ff](https://appmarket.cyberbiz.io/application/ab5e83ff-11e1-4e94-baaf-4a608ba481dd) |
| 5 | Google Analytics 4★ | CYBERBIZ | CYBERBIZ 自製 | 行銷導流 | oauth | 軟體/平台 | 數據分析/報表 | ALL | 未標示 | 通過整合 GA4，輕鬆追蹤消費者行為和轉換 | [ce45a9e8](https://appmarket.cyberbiz.io/application/ce45a9e8-847d-4bed-8588-ad95a1a20a9a) |
| 6 | CYBERBIZ OPENPOINT | CYBERBIZ | CYBERBIZ 自製 | （無分類） | oauth | 軟體/平台 | 會員點數/忠誠度 | TW+/G | 未標示 | （空白） | [f3a164ce](https://appmarket.cyberbiz.io/application/f3a164ce-c71f-4ed1-9197-f9501c41f523) |
| 7 | Affiliates.One 聯盟網★ | CYBERBIZ | CYBERBIZ 帳號代上架（第三方） | 行銷導流 | old_app | 軟體/平台 | 推薦/聯盟/網紅 | TW+ | 洽詢/申請：申請門檻：月營業額 NT$150,000 以上、合作至少一年 | 亞洲領先聯盟行銷平台，擁有專業聯盟服務，協助1500+家品牌成功導 | [8ede06af](https://appmarket.cyberbiz.io/application/8ede06af-3093-4376-afa0-e5992070298f) |
| 8 | iChannels 聯盟行銷平台 | CYBERBIZ | CYBERBIZ 帳號代上架（第三方） | （無分類） | ec_plugin | 軟體/平台 | 推薦/聯盟/網紅 | TW+ | 成效計費：聯盟分潤（品牌設定分潤條件／保證 ROAS） | 全國最大的聯盟行銷平台,已替電商品牌創造百億營收 | [85c77c88](https://appmarket.cyberbiz.io/application/85c77c88-b706-4012-b05f-ab0679883613) |
| 9 | 一起夢想｜支持微型社福（公益） | CYBERBIZ | CYBERBIZ 帳號代上架（第三方） | 會員互動 | oauth | 軟體/平台 | 預約/其他工具 | TW+/G | 免費：「完全免費」（電子發票捐贈） | 一鍵設定電子發票捐贈，讓所有的微型社福都無後顧之憂。 | [b1acf945](https://appmarket.cyberbiz.io/application/b1acf945-ed0d-4d87-87a8-d8d4a7420690) |
| 10 | Alta-DI：AI 顧客互動平台 | Data-DI | 第三方 | （無分類） | referral | 軟體/平台 | AI 客服/對話 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | AI 智能客服+全通路自動行銷，提升顧客體驗及銷售轉化 | [dcbef661](https://appmarket.cyberbiz.io/application/dcbef661-f3da-460c-83b4-2d763fccb2df) |
| 11 | MantaGO | MantaGO | 第三方 | 會員互動 | oauth | 軟體/平台 | AI 客服/對話 | TW+/G | 免費方案：免費入門方案＋輕量訂閱方案 | MantaGO AI Platform ｜ 介面清晰  客戶對話管理 | [b10a4a32](https://appmarket.cyberbiz.io/application/b10a4a32-3789-4117-b5fa-29e4defbffe9) |
| 12 | Raccoon AI★ | Raccoon | 第三方 | 會員互動 | oauth | 軟體/平台 | AI 客服/對話 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 全新生成式 AI 智能對話，加深互動體驗、提升轉換商機 | [96f3cba5](https://appmarket.cyberbiz.io/application/96f3cba5-0b1d-4e9a-ba74-682cd3aee142) |
| 13 | Zeals 商務式對話行銷服務 | Zeals | 第三方 | （無分類） | referral | 軟體/平台 | AI 客服/對話 | TW+/G | 成效計費：零導入費，100% 成果報酬 | 網站流量變現，智慧偵測離站訪客，即時觸及並展開對話，引導用戶轉換。 | [981faa5d](https://appmarket.cyberbiz.io/application/981faa5d-70eb-4852-8fea-8840c3a562ba) |
| 14 | infFITS 智慧選物 AI★ | infFITS「AI找尺寸」智能尺寸AI | 第三方 | 商店設計 | oauth | 軟體/平台 | AI 推薦/導購/搜尋 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 智慧導購，依顧客喜好精準推薦商品，提升轉換並累積顧客洞察。 | [28a2169a](https://appmarket.cyberbiz.io/application/28a2169a-7e92-45a8-b718-3c5e4f3e4cae) |
| 15 | infFITS「AI找尺寸」智能尺寸AI★ | infFITS「AI找尺寸」智能尺寸AI | 第三方 | （無分類） | oauth | 軟體/平台 | AI 推薦/導購/搜尋 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 服飾電商加速選購服務，優化客服，導向購買，抓住潛在客，提升客單價！ | [e730bc8a](https://appmarket.cyberbiz.io/application/e730bc8a-d6a2-4aef-b9ca-654876a84171) |
| 16 | Rosetta.AI 導流導購服務 | Rosetta.ai | 第三方 | （無分類） | referral | 軟體/平台 | AI 推薦/導購/搜尋 | TW+/G | 未標示 | 為品牌創造消費者都會回流的購物旅程，實現行銷自動化！ | [b0c86b33](https://appmarket.cyberbiz.io/application/b0c86b33-1601-427b-b9f8-b853453938fa) |
| 17 | awoo AI Marketing Platform | awoo | 第三方 | 行銷導流 | referral | 軟體/平台 | AI 推薦/導購/搜尋 | TW+/G | 明列價格：專案價月費 $22,000 元起 | awoo AI獨家商品標籤，無需Cookie，強化網站體質、廣告策略 | [9d4401f4](https://appmarket.cyberbiz.io/application/9d4401f4-c7ef-4c2c-a6b1-5b643b47271c) |
| 18 | OmniSegment_對話型 AI 商品推薦 | beBit TECH | 第三方 | 行銷導流 | referral | 軟體/平台 | AI 推薦/導購/搜尋 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 專屬智慧AI店長：透過對話梳理消費者需求，精準推薦商品 | [f63a7870](https://appmarket.cyberbiz.io/application/f63a7870-9745-4baa-81cf-f1799da4c8b9) |
| 19 | Eagleeye CDP顧客數據平台★ | Eagleeye | 第三方 | 數據整合 | oauth | 軟體/平台 | CDP/行銷自動化/EDM | TW+/G | 未標示 | 一站式整合全通路資料，運用行銷自動劇本，精準觸及客群，創造營收動能！ | [fac140c7](https://appmarket.cyberbiz.io/application/fac140c7-7c38-4f79-b060-a7519e99682e) |
| 20 | 飛信資訊 | Feixin | 第三方 | 行銷導流 | oauth | 軟體/平台 | CDP/行銷自動化/EDM | TW+/G | 未標示 | EDM、簡訊發送專業平台，信件到達率高，機器、技術團隊皆於台灣本地。 | [40bebb9f](https://appmarket.cyberbiz.io/application/40bebb9f-6344-4f50-a890-a9975b4fabc6) |
| 21 | OmniSegment CDP｜行銷自動化工具★ | beBit TECH | 第三方 | 會員互動、行銷導流 | oauth | 軟體/平台 | CDP/行銷自動化/EDM | TW+/G | 洽詢/申請：填表備註「CYBERBIZ介紹」享平台限定折扣 | 電商指名度最高，整合多方顧客數據，提升行銷效能及營收增長！ | [d481ff43](https://appmarket.cyberbiz.io/application/d481ff43-5d6d-4ac6-85b2-1ffbe509e793) |
| 22 | ORCA - 數據分析洞察及行銷自動化服務★ | wavenetrd | 第三方 | 數據整合 | oauth | 軟體/平台 | CDP/行銷自動化/EDM | TW+/G | 免費試用：30 天試用（最多 3 次分析），之後付費 | 利用數據分析進行精準分群及貼標，搭配行銷自動化工具讓再行銷效益最大化 | [3de6f1a2](https://appmarket.cyberbiz.io/application/3de6f1a2-f2ba-46c6-bc23-39b4c9d2e186) |
| 23 | 台北數位 Omnisend顧客自動精準行銷方案 | 台北數位 | 第三方 | 行銷導流 | referral | 軟體/平台 | CDP/行銷自動化/EDM | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 全球近8萬電商品牌選用。以顧客為導向，針對不同客群量身設計溝通內容 | [f0be69aa](https://appmarket.cyberbiz.io/application/f0be69aa-4c6b-4e2c-b536-b529e165f6a7) |
| 24 | Benchmark 滿客郵件 - 會員導購外掛 | 滿客郵件團隊 | 第三方 | 行銷導流 | referral | 軟體/平台 | CDP/行銷自動化/EDM | TW+/G | 洽詢/申請：選擇套餐後註冊（價格未列） | 成本低、高轉換是EDM特色，提供廣告製作、成效分析、智能分眾等工具。 | [5967be50](https://appmarket.cyberbiz.io/application/5967be50-ef48-4956-a7a5-e837b142fc74) |
| 25 | 鼎新A1商務應用雲【不支援CYBERBIZ POS】 | A1商務應用雲 | 第三方 | （無分類） | oauth | 軟體/平台 | ERP/進銷存/訂單 | TW+/G | 免費試用：提供免費試用 | 數千賣家選擇，一鍵串接官網、拍賣，同步更新ERP，提升出貨效率72% | [43565097](https://appmarket.cyberbiz.io/application/43565097-2b07-4e8e-a930-336e4757b11b) |
| 26 | Bccsoft★ | Bccsoft | 第三方 | 商店營運 | oauth | 軟體/平台 | ERP/進銷存/訂單 | TW+/G | 未標示 | 線上線下完美融合！自動同步訂單與庫存，打造一體化新零售管理。 | [63cdcc42](https://appmarket.cyberbiz.io/application/63cdcc42-a9c8-4198-a366-9cc72e9384db) |
| 27 | CMT 雲端進銷存 | CMT | 第三方 | 商店營運 | oauth | 軟體/平台 | ERP/進銷存/訂單 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | O2O整合專用進銷存，支援CYBERBIZ EC與門市POS | [16e62a5d](https://appmarket.cyberbiz.io/application/16e62a5d-24b8-47d8-ba51-5f84b641bcc9) |
| 28 | 鼎新數據服務平台-UAT | DSP | 第三方 | 商店營運 | oauth | 軟體/平台 | ERP/進銷存/訂單 | TW+/G | 未標示 | 鼎新ERP系統透過此平台串接CYBERBIZ | [2169b50e](https://appmarket.cyberbiz.io/application/2169b50e-87b2-4326-a001-f65a96d210bf) |
| 29 | 數碼動量ERP系統 | HotZsoft | 第三方 | 商店營運 | oauth | 軟體/平台 | ERP/進銷存/訂單 | TW+/G | 未標示 | 解決您訂單、庫存、發票、揀貨、POS、財務問題 | [530dc5e8](https://appmarket.cyberbiz.io/application/530dc5e8-8b31-49d1-a0ec-6a762fbc5eac) |
| 30 | 莫筆克科技 | MALLBiC | 第三方 | （無分類） | oauth | 軟體/平台 | ERP/進銷存/訂單 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 提供雲端小幫手後台自動化串接服務，需先開通莫筆克後台帳號方可安裝使用 | [b9c23d6b](https://appmarket.cyberbiz.io/application/b9c23d6b-2961-4ee7-b56d-1eae8ef9c2fe) |
| 31 | 雲端進銷存-頭家懶人包 | Newmoon | 第三方 | （無分類） | oauth | 軟體/平台 | ERP/進銷存/訂單 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 電商+線下POS+B2B出貨單+物流串接+應收付帳款一次全到位 | [06ffd952](https://appmarket.cyberbiz.io/application/06ffd952-6d6c-4c2d-af80-07763a36bf65) |
| 32 | U3ERP | 玉山系統 | 第三方 | 商店營運 | oauth | 軟體/平台 | ERP/進銷存/訂單 | TW+/G | 未標示 | 玉山系統u3ERP訂單匯入 | [9a37585e](https://appmarket.cyberbiz.io/application/9a37585e-4a18-405e-bdbb-dd0e012947c5) |
| 33 | 12CM-LINE全服務解決方案 | 12CM | 第三方 | 行銷導流 | referral | 服務 | LINE 經營/會員 CRM | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 精準行銷、即時互動、品牌曝光、廣告效果，提供多元解決方案滿足企業需求 | [d5938fba](https://appmarket.cyberbiz.io/application/d5938fba-87fe-48b9-a862-936fda980f54) |
| 34 | 12CM-LINE禮物 | 12CM | 第三方 | 行銷導流 | referral | 軟體/平台 | LINE 經營/會員 CRM | TW+/G | 洽詢/申請：免上架費，品牌每月請款（抽成未列） | 業界唯一LINE禮物宅配及電子票券雙模式提供 | [b8a4d975](https://appmarket.cyberbiz.io/application/b8a4d975-3a70-460a-83aa-564a47543bc6) |
| 35 | 12CM_LINE 熟客成長方案 | 12CM | 第三方 | 會員互動 | referral | 軟體/平台 | LINE 經營/會員 CRM | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | LINE會員VIP分級獨家尊榮待遇；數位套票系統迅速實現自營流量價值 | [b37a9963](https://appmarket.cyberbiz.io/application/b37a9963-a988-454c-9ade-1fd3e5e25261) |
| 36 | 12CM_LINE圖文選單Plus | 12CM | 第三方 | 會員互動 | referral | 軟體/平台 | LINE 經營/會員 CRM | TW+/G | 明列價格：獨家優惠年費 6 萬（加贈官方帳號圖文選單編輯器） | 豐富多層圖文選單，可自主更新內容，提升好友體驗，活化品牌宣傳、銷售 | [b90d099b](https://appmarket.cyberbiz.io/application/b90d099b-049b-4d5d-b84b-2044dd159f8b) |
| 37 | AccuNix 對話式商務應用 | AccuHit | 第三方 | （無分類） | referral | 軟體/平台 | LINE 經營/會員 CRM | TW+/G | 未標示 | 靈活運用線上線下渠道優勢，滿足不同聊天室情境，並搭配多樣化行銷模式 | [5ac1a60e](https://appmarket.cyberbiz.io/application/5ac1a60e-d355-4dd2-9d39-b82ce80a6d30) |
| 38 | 藍猴 LINE POINTS 點數小額購★ | BlueMonkey | 第三方 | （無分類） | referral | 軟體/平台 | LINE 經營/會員 CRM | TW+/G | 明列價格：最低 NT$500 起購，每點 LINE POINTS NT$1.3 | 小額、彈性面額購買LINE POINTS連結型序號，滿足各式行銷需求 | [7d93353c](https://appmarket.cyberbiz.io/application/7d93353c-87ac-4e83-88fd-64f19bf53414) |
| 39 | 漸強實驗室 - 全方位電商 AI 助理 (行銷｜銷售｜客服)★ | Crescendo Lab | 第三方 | 會員互動 | oauth | 軟體/平台 | LINE 經營/會員 CRM | TW+/G | 明列價格：限時 NT$3,000（原價 6,000，週期未寫） | 無痛綁定｜綁定專屬｜顧客輪廓360 | [a8a8583c](https://appmarket.cyberbiz.io/application/a8a8583c-a842-471f-b8df-ebd1fd6aa4f1) |
| 40 | Digital Origin - LINE禮物代理 | Digital Origin 美勢科技 | 第三方 | （無分類） | referral | 服務 | LINE 經營/會員 CRM | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 官方認證合作夥伴，協助品牌擴展LINE禮物品牌旗艦店，上架商品多元銷 | [1b6545ba](https://appmarket.cyberbiz.io/application/1b6545ba-10b5-40dd-af0e-226b33059cee) |
| 41 | FLOW.APP.V1 | FLOW | 第三方 | 商店營運 | oauth | 軟體/平台 | LINE 經營/會員 CRM | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | FLOW 會員卡功能 | [4f69dead](https://appmarket.cyberbiz.io/application/4f69dead-1aa9-4e39-b5a1-af885d8d821e) |
| 42 | GOSU PARTY｜增粉模組 | GOSU | 第三方 | 會員互動 | referral | 軟體/平台 | LINE 經營/會員 CRM | TW+/G | 未標示 | 「每日簽到、分享好友」累積獎勵的 LINE 官方帳號經營模組 | [234ba414](https://appmarket.cyberbiz.io/application/234ba414-5672-401b-9063-d904f62c998a) |
| 43 | GOSU PARTY｜數隻小瑪莉 | GOSU | 第三方 | 會員互動 | referral | 軟體/平台 | LINE 經營/會員 CRM | TW+/G | 未標示 | 快速炒熱活動氣氛的遊戲互動模組，商展活動、尾牙、舞台的最佳配備！ | [d6ffc842](https://appmarket.cyberbiz.io/application/d6ffc842-4667-4675-8634-ca7a5d808248) |
| 44 | GOSU PARTY｜電子集章模組 | GOSU | 第三方 | 會員互動 | referral | 軟體/平台 | LINE 經營/會員 CRM | TW+/G | 未標示 | 適用於線上及實體活動，吸引用戶持續與品牌互動，完成集點任務！ | [42557a28](https://appmarket.cyberbiz.io/application/42557a28-f8a9-45cf-9fa9-c7bc18a63c1e) |
| 45 | JAG TW_LINE Viral | JAG | 第三方 | （無分類） | referral | 媒體/流量 | LINE 經營/會員 CRM | TW+/G | 未標示 | JAG TW_LINE Viral | [83cf042a](https://appmarket.cyberbiz.io/application/83cf042a-3abb-41c5-875e-f14da3708311) |
| 46 | Omnichat 全通路會員模組★ | Omnichat | 第三方 | 會員互動 | oauth | 軟體/平台 | LINE 經營/會員 CRM | TW+/G | 明列價格：12/31 前啟用限時 NT$30,000（原價 50,000） | 串連 EC 會員數據，開啟 LINE 會員卡，打造顧客心動循環。 | [b720cc0f](https://appmarket.cyberbiz.io/application/b720cc0f-6821-492d-8e39-7716706d4457) |
| 47 | SOOCKER LINE 官方帳號導購★ | SOOCKER | 第三方 | 會員互動 | oauth | 軟體/平台 | LINE 經營/會員 CRM | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 連接CYBERBIZ和品牌LINE官方帳號，活躍社群互動提升銷售！ | [c4f324fb](https://appmarket.cyberbiz.io/application/c4f324fb-4116-4e9a-afce-90836f69df10) |
| 48 | Shark Tank ｜ LINE 相關服務經營 | Shark Tank Taiwan克剛有限公司 | 第三方 | （無分類） | referral | 服務 | LINE 經營/會員 CRM | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 我們提供一站式 LINE 整合行銷方案，提升品牌知名度與提升銷量。 | [0702d39f](https://appmarket.cyberbiz.io/application/0702d39f-a369-464c-a072-c0ca392c8960) |
| 49 | Super 8★ | Super8 | 第三方 | 會員互動、行銷導流 | oauth | 軟體/平台 | LINE 經營/會員 CRM | TW+/G | 免費試用：14 天免費試用 | 一鍵安裝｜LINE會員綁定｜LINE、FB、IG訊息整合｜訂單標籤 | [5f6eb65d](https://appmarket.cyberbiz.io/application/5f6eb65d-d901-495f-8722-448db61e2e90) |
| 50 | 台北數位 LINE OA HELPER | 台北數位 | 第三方 | 行銷導流 | referral | 服務 | LINE 經營/會員 CRM | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 三大LINE行銷解決方案，專家一對一服務，輕鬆解決LINE行銷挑戰 | [aba2b126](https://appmarket.cyberbiz.io/application/aba2b126-3065-46fa-8a5c-a0b47672ac9d) |
| 51 | 台北數位 LINE官方帳號圖文選單 | 台北數位 | 第三方 | 行銷導流 | referral | 服務 | LINE 經營/會員 CRM | TW+/G | 未標示 | 圖文選單如同官方帳號地圖，引導好友認識服務，讓好友不迷路 | [4d55fd60](https://appmarket.cyberbiz.io/application/4d55fd60-c993-47c3-b074-7053ed4bb1b4) |
| 52 | 鬥智俱樂部 點數商城行銷方案 | 鬥智俱樂部 | 第三方 | （無分類） | referral | 軟體/平台 | LINE 經營/會員 CRM | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 免下載，加入LINE官方帳號即可暢玩的問答知識手遊。憑知識賺取獎勵！ | [d2075abe](https://appmarket.cyberbiz.io/application/d2075abe-9c8e-4eeb-8d17-2d8d9a9e4c40) |
| 53 | The Pocket Company AI口碑文案 | Accucrazy | 第三方 | （無分類） | referral | 軟體/平台 | SEO/內容 | TW+/G | 未標示 | 專屬AI上架：品牌上架自訂AI模型，提供定製化內容創作體驗。 | [594fdd4f](https://appmarket.cyberbiz.io/application/594fdd4f-2808-40d3-9af5-3e60d4c78678) |
| 54 | BMG 柏媒網絡科技｜跨境SEO（中／英） | BMG 柏媒網絡科技 | 第三方 | 跨境商務 | referral | 服務 | SEO/內容 | TW+/G | 未標示 | 一站式跨境SEO：站內/站外/技術優化等，讓您的網站在全球脫穎而出。 | [c6acdcb5](https://appmarket.cyberbiz.io/application/c6acdcb5-dc13-455a-9772-569104fa2668) |
| 55 | JKL｜搜尋引擎流量火箭成長｜SEO 顧問服務 | JKL SEO | 第三方 | 行銷導流 | referral | 服務 | SEO/內容 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 提升流量、提升關鍵字排名、搜尋引擎最佳化、SEO 服務、轉換率優化。 | [45e66983](https://appmarket.cyberbiz.io/application/45e66983-e44d-46b5-8b1f-6a35c040919c) |
| 56 | Pivot Services 產品頁關鍵字優化服務 (北美/日本) | Pivot Services | 第三方 | 跨境商務 | referral | 服務 | SEO/內容 | TW+/G | 未標示 | 在地化市場行銷,找出接地氣的SEO, 直接提高自然搜詢 | [11516ac2](https://appmarket.cyberbiz.io/application/11516ac2-a301-40b9-86ed-3ff04aae1918) |
| 57 | Ranking AI SEO 全方位解決方案 | Ranking | 第三方 | 行銷導流 | referral | 服務 | SEO/內容 | TW+/G | 未標示 | 客製化品牌成長行銷策略，佈局自然搜尋管道，創造穩定獲利模式！ | [c65cdbad](https://appmarket.cyberbiz.io/application/c65cdbad-9ee1-40b7-a94b-62996d2559ef) |
| 58 | Ranking AI SEO 工具 | Ranking | 第三方 | 行銷導流 | referral | 軟體/平台 | SEO/內容 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 一站式智能工具系統化經營SEO，12週內登上首頁，輕鬆創造高能見度！ | [64fa58de](https://appmarket.cyberbiz.io/application/64fa58de-b59e-48b3-a5bc-3554d8da8bfe) |
| 59 | RoBard 新聞稿自動化刊登 | Smart4A | 第三方 | （無分類） | referral | 媒體/流量 | SEO/內容 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 透過自動化流程刊登新聞稿，可以選擇自己想要刊登的媒體也能掌握刊登進度 | [b229cc92](https://appmarket.cyberbiz.io/application/b229cc92-5805-4834-9772-965fc6680a60) |
| 60 | Welly SEO 網站免費健檢【CYBERBIZ限定】★ | Welly SEO | 第三方 | 行銷導流 | referral | 服務 | SEO/內容 | TW+/G | 免費：免費健檢（標示市值 3,600 元） | 市值3,600元的專業SEO X AI搜尋健檢，含專員解說報告 | [a3325640](https://appmarket.cyberbiz.io/application/a3325640-c27f-4dd0-956b-d26269e5a068) |
| 61 | WellySEO 自然流量提升專案【2023限時體驗方案】 | Welly SEO | 第三方 | 行銷導流 | referral | 服務 | SEO/內容 | TW+/G | 洽詢/申請：「體驗優惠方案月費少於台灣最低薪資」，金額洽專員 | CYBERBIZ限定——SEO排名優化服務｜Welly一條龍為您執行 | [3c023169](https://appmarket.cyberbiz.io/application/3c023169-f70c-4cbb-83b6-336d574b08dd) |
| 62 | awoo SEO 人工智慧解決方案 | awoo | 第三方 | 行銷導流 | referral | 服務 | SEO/內容 | TW+/G | 明列價格：專案價月費 $22,000 元起 | 獨家 AI 搜尋佈局、SEO 服務模組，專案價 $22000 元起/ | [ed7a88c2](https://appmarket.cyberbiz.io/application/ed7a88c2-2abc-420a-b9b9-1a62a6a53cbc) |
| 63 | 台北數位 SEO A+ | 台北數位 | 第三方 | 行銷導流 | referral | 服務 | SEO/內容 | TW+/G | 未標示 | SEO優化工具協助檢視網站概況，一站式輕鬆管理您的網站 | [f364d346](https://appmarket.cyberbiz.io/application/f364d346-9a17-4549-aef7-199442c19f70) |
| 64 | 將能數位行銷★ | 將能數位行銷有限公司 | 第三方 | （無分類） | referral | 服務 | SEO/內容 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 將能數位行銷 搜尋引擎(SEO)年度優化服務 | [bfe7fd5a](https://appmarket.cyberbiz.io/application/bfe7fd5a-6e6e-46b2-b218-72ab3ea6c55a) |
| 65 | SEO優化關鍵字排名服務 | 戰國策SEO | 第三方 | 行銷導流 | referral | 服務 | SEO/內容 | TW+/G | 洽詢/申請：簽 SEO 年約「限時買一年送一年」（未列金額） | SEO保證第一頁排名，流量倍增，限時買一年送一年，3萬家企業客戶見證 | [9de38d2b](https://appmarket.cyberbiz.io/application/9de38d2b-e8a0-4214-9db9-0d637ade8107) |
| 66 | 最準行銷SEO服務(保證成效收費) | 最準行銷 | 第三方 | （無分類） | referral | 服務 | SEO/內容 | TW+/G | 成效計費：有瀏覽才計費，每月有上限；附免費網站與文章 | 保證成效的Google(SEO)流量方案，並提供免費網站及文章 | [9f14dcbf](https://appmarket.cyberbiz.io/application/9f14dcbf-79ff-41e6-b7fd-da90074fc234) |
| 67 | 發案事務所-網路新聞採買 | 發案事務所 | 第三方 | （無分類） | referral | 服務 | SEO/內容 | TW+/G | 未標示 | 因企業預算調整，提供多元新聞曝光，增加網站曝光與瀏覽，以達最佳效益 | [f944021c](https://appmarket.cyberbiz.io/application/f944021c-fb28-4bb1-b0ab-53c497044082) |
| 68 | Rule Check 文案防護盾★ | 荒坂計畫 | 第三方 | （無分類） | referral | 軟體/平台 | SEO/內容 | TW+/G | 未標示 | 協助品牌、電商與行銷團隊檢查廣告文案中的高風險用語 | [f1dbb3cd](https://appmarket.cyberbiz.io/application/f1dbb3cd-1b05-404d-9b0c-5d170765ddce) |
| 69 | Ai文章機器人​ | 里揚數位行銷 | 第三方 | 商店設計 | referral | 軟體/平台 | SEO/內容 | TW+/G | 未標示 | 經營網站卻寫不出文章,只要輸入一個關鍵字幫您寫出3000字SEO文章 | [73024ab7](https://appmarket.cyberbiz.io/application/73024ab7-ced1-41d6-8db0-e8c05704012f) |
| 70 | 錨點影音 CVO | Anchorfilm | 第三方 | 行銷導流 | referral | 服務 | UGC/影音/直播 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 錨點影音CVO影音專案，為電商夥伴們提供超值迅速的全方位影音產製服務 | [f4c1f5b6](https://appmarket.cyberbiz.io/application/f4c1f5b6-d406-466e-9e94-be001191750b) |
| 71 | Livebuy 智慧點播購物★ | Livebuy | 第三方 | 會員互動 | oauth | 軟體/平台 | UGC/影音/直播 | TW+/G | 未標示 | 新型態直播、影音開店必備！最佳短影音銷售體驗，輕鬆升級現有官網。 | [ff76f230](https://appmarket.cyberbiz.io/application/ff76f230-0a59-44b5-9e67-00727e2c9e57) |
| 72 | Tagnology - Instagram 用戶口碑內容牆★ | Tagnology | 第三方 | 行銷導流 | oauth | 軟體/平台 | UGC/影音/直播 | TW+/G | 未標示 | 重新激活過往的網紅投資，有效提升品牌信任感與轉換率 | [63765b6c](https://appmarket.cyberbiz.io/application/63765b6c-268a-4bb4-8ac2-735972f70216) |
| 73 | 二尾魚行銷 短影音代操服務商 | 二尾魚行銷 | 第三方 | 行銷導流 | referral | 服務 | UGC/影音/直播 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 提供最專業的一條龍服務，幫助客戶掌握流量紅利的短影音公司 | [e8f72656](https://appmarket.cyberbiz.io/application/e8f72656-0146-4098-a680-bcf5c11091f0) |
| 74 | MOFA-影音社群小編 | 影音社群小編 | 第三方 | 商店設計 | referral | 服務 | UGC/影音/直播 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 有別於社群小編,我們更專注於用影片來行銷您的品牌 | [a991a722](https://appmarket.cyberbiz.io/application/a991a722-5853-4951-91dc-17b15fa183e4) |
| 75 | FB直播小幫手★ | 玩藝國際 | 第三方 | 會員互動 | oauth | 軟體/平台 | UGC/影音/直播 | TW+/G | 免費試用：建立帳號後獲得免費試用 | 社群商機無限，玩藝國際168收單小幫手提供FB及IG直播+1收單服務 | [69f7fbc7](https://appmarket.cyberbiz.io/application/69f7fbc7-a817-45c3-8e4c-3ea7fe605d13) |
| 76 | 米沃專業直播間 | 米沃科技 | 第三方 | （無分類） | referral | 服務 | UGC/影音/直播 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 專業直播團隊，提供導播、直播間、直播主最優質聯播平台及服務項目。 | [1f40fb56](https://appmarket.cyberbiz.io/application/1f40fb56-7819-424d-9153-254ed07e4b75) |
| 77 | 發燒互動｜刮刮卡★ | Feversocial | 第三方 | 會員互動 | referral | 軟體/平台 | 互動遊戲/活動 | TW+/G | 明列價格：系統啟動費限時 NT$4,800（原價 6,000）；可免費註冊試用 | 不用再擔心銀粉沾滿手的全新抽獎體驗，滑鼠一按即可領獎 | [683953ae](https://appmarket.cyberbiz.io/application/683953ae-6336-4cfd-b11d-11f20cce0358) |
| 78 | 發燒互動｜創意相框★ | Feversocial | 第三方 | 會員互動 | referral | 軟體/平台 | 互動遊戲/活動 | TW+/G | 明列價格：系統啟動費限時 NT$4,800（原價 6,000）；可免費註冊試用 | 顧客圖片與品牌相框結合，於社群創造更多關注度 | [8dea157b](https://appmarket.cyberbiz.io/application/8dea157b-4fb2-4b6f-87e1-cda493d279bb) |
| 79 | 發燒互動｜加入購物車任務★ | Feversocial | 第三方 | 會員互動 | referral | 軟體/平台 | 互動遊戲/活動 | TW+/G | 明列價格：系統啟動費限時 NT$4,800（原價 6,000）；可免費註冊試用 | 借用會員原有的網路購物行為，提升會員消費動機，有效縮短消費者的猶豫期 | [9b580ea0](https://appmarket.cyberbiz.io/application/9b580ea0-1064-4b8d-9a37-9e6b77e5c820) |
| 80 | 發燒互動｜問卷調查★ | Feversocial | 第三方 | 會員互動 | referral | 軟體/平台 | 互動遊戲/活動 | TW+/G | 明列價格：系統啟動費限時 NT$4,800（原價 6,000）；可免費註冊試用 | 簡單好上手，適合產品市調滿意度調查，提供自由作答模式 | [77d05e29](https://appmarket.cyberbiz.io/application/77d05e29-19da-4077-8474-644a74ef582d) |
| 81 | 發燒互動｜問答小學堂★ | Feversocial | 第三方 | 會員互動 | referral | 軟體/平台 | 互動遊戲/活動 | TW+/G | 明列價格：系統啟動費限時 NT$4,800（原價 6,000）；可免費註冊試用 | 有對錯答案的測驗模式，可依答對題數撰寫不同的測驗結果文案 | [c134f354](https://appmarket.cyberbiz.io/application/c134f354-cc0d-4c09-aff7-eff4bd83f301) |
| 82 | 發燒互動｜圖片上傳★ | Feversocial | 第三方 | 會員互動 | referral | 軟體/平台 | 互動遊戲/活動 | TW+/G | 明列價格：系統啟動費限時 NT$4,800（原價 6,000）；可免費註冊試用 | 邀請顧客依主題上傳自己照片，多種作品牆呈現模式，增加活動豐富度 | [368266fd](https://appmarket.cyberbiz.io/application/368266fd-3a63-4b99-b72f-adbc2e3914d7) |
| 83 | 發燒互動｜好禮自由選★ | Feversocial | 第三方 | 會員互動 | referral | 軟體/平台 | 互動遊戲/活動 | TW+/G | 明列價格：系統啟動費限時 NT$4,800（原價 6,000）；可免費註冊試用 | 讓顧客選擇自己喜歡的優惠券及贈品，多選一或一鍵全領，滿足領獎欲望 | [b705c94b](https://appmarket.cyberbiz.io/application/b705c94b-f946-4f7e-82dc-e741d258e168) |
| 84 | 發燒互動｜幸運大輪盤★ | Feversocial | 第三方 | 會員互動 | referral | 軟體/平台 | 互動遊戲/活動 | TW+/G | 明列價格：系統啟動費限時 NT$4,800（原價 6,000）；可免費註冊試用 | 刺激好玩的抽獎遊戲，只要上傳贈品圖，系統自動生成輪盤 | [a9708783](https://appmarket.cyberbiz.io/application/a9708783-197b-4f03-8d10-1a54d722acb1) |
| 85 | 發燒互動｜幸運拉霸機★ | Feversocial | 第三方 | 會員互動 | referral | 軟體/平台 | 互動遊戲/活動 | TW+/G | 明列價格：系統啟動費限時 NT$4,800（原價 6,000）；可免費註冊試用 | Bling Bling 拉霸抽獎自己做，搭配熱門檔期準沒錯 | [29ed8bde](https://appmarket.cyberbiz.io/application/29ed8bde-d84a-489a-b3f3-e4eb59b24de1) |
| 86 | 發燒互動｜心理測驗★ | Feversocial | 第三方 | 會員互動 | referral | 軟體/平台 | 互動遊戲/活動 | TW+/G | 明列價格：系統啟動費限時 NT$4,800（原價 6,000）；可免費註冊試用 | 最強的測驗模式，巧妙置入產品廣告，以神不知鬼不覺的方式進行分眾導購 | [97a72a21](https://appmarket.cyberbiz.io/application/97a72a21-fc18-4648-918c-3024075d4a9b) |
| 87 | 發燒互動｜戳戳樂★ | Feversocial | 第三方 | 會員互動 | referral | 軟體/平台 | 互動遊戲/活動 | TW+/G | 明列價格：系統啟動費限時 NT$4,800（原價 6,000）；可免費註冊試用 | 點燃童年快樂的懷舊抽獎遊戲，搭配GIF動態效果更引人入勝 | [93c0358a](https://appmarket.cyberbiz.io/application/93c0358a-450c-4e49-b817-0de1c811b413) |
| 88 | 發燒互動｜每日簽到★ | Feversocial | 第三方 | 會員互動 | referral | 軟體/平台 | 互動遊戲/活動 | TW+/G | 明列價格：系統啟動費限時 NT$4,800（原價 6,000）；可免費註冊試用 | 電商都在用！鼓勵顧客回訪，於節慶使用更可以衝高人氣 | [5b729f0f](https://appmarket.cyberbiz.io/application/5b729f0f-b5df-46fe-a4a0-ab604a45a4a1) |
| 89 | 發燒互動｜留言活動★ | Feversocial | 第三方 | 會員互動 | referral | 軟體/平台 | 互動遊戲/活動 | TW+/G | 明列價格：系統啟動費限時 NT$4,800（原價 6,000）；可免費註冊試用 | 邀請顧客發表想法，可設定背景與留言顯示，增加活動氣勢 | [b480cb53](https://appmarket.cyberbiz.io/application/b480cb53-abc0-4288-a5f7-9f0cca2faaf5) |
| 90 | 發燒互動｜登錄給獎★ | Feversocial | 第三方 | 會員互動 | referral | 軟體/平台 | 互動遊戲/活動 | TW+/G | 明列價格：系統啟動費限時 NT$4,800（原價 6,000）；可免費註冊試用 | 支援電商會員登入，只要點擊即可抽獎領獎，也可結合表單搜集資料 | [99a7800d](https://appmarket.cyberbiz.io/application/99a7800d-559a-4e05-aad5-8cf3a43259ac) |
| 91 | 發燒互動｜發票登錄★ | Feversocial | 第三方 | 會員互動 | referral | 軟體/平台 | 互動遊戲/活動 | TW+/G | 明列價格：系統啟動費限時 NT$4,800（原價 6,000）；可免費註冊試用 | 串接政府系統自動驗證發票，可計算發票金額贈送電商點數 | [2fb19eb0](https://appmarket.cyberbiz.io/application/2fb19eb0-4660-4127-a54f-2d78cce08cc2) |
| 92 | 發燒互動｜紅包雨★ | Feversocial | 第三方 | 會員互動 | referral | 軟體/平台 | 互動遊戲/活動 | TW+/G | 明列價格：系統啟動費限時 NT$4,800（原價 6,000）；可免費註冊試用 | 支援天降任何您的產品圖，不會一點擊就結束，遊戲體驗滿點 | [484c4e4e](https://appmarket.cyberbiz.io/application/484c4e4e-7772-4544-b187-a3ccdec60264) |
| 93 | 發燒互動｜翻牌記憶★ | Feversocial | 第三方 | 會員互動 | referral | 軟體/平台 | 互動遊戲/活動 | TW+/G | 明列價格：系統啟動費限時 NT$4,800（原價 6,000）；可免費註冊試用 | 透過高度客製記憶遊戲，讓您的產品在顧客心中留下深刻印象 | [4bd94762](https://appmarket.cyberbiz.io/application/4bd94762-82f1-4e53-839e-7aa073956701) |
| 94 | 發燒互動｜訂單登錄★ | Feversocial | 第三方 | 會員互動 | referral | 軟體/平台 | 互動遊戲/活動 | TW+/G | 明列價格：系統啟動費限時 NT$4,800（原價 6,000）；可免費註冊試用 | 偵測會員訂單明細，以更多元、更即時的方式給予消費獎勵 | [8e9e2ef3](https://appmarket.cyberbiz.io/application/8e9e2ef3-6a8c-4373-9aa8-3267493ed122) |
| 95 | 發燒互動｜議題投票★ | Feversocial | 第三方 | 會員互動 | referral | 軟體/平台 | 互動遊戲/活動 | TW+/G | 明列價格：系統啟動費限時 NT$4,800（原價 6,000）；可免費註冊試用 | 支援單題與多題投票，如最愛新品大調查 | [3feb1de2](https://appmarket.cyberbiz.io/application/3feb1de2-1b66-4c14-afde-f85d1cdc5847) |
| 96 | AnyMind - 電商代營運 | AnyMind D2C EC | 第三方 | 商店營運 | referral | 服務 | 代營運/顧問/教育 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 電商通路代營運服務及跨境電商發展需求全包辦 | [55da202a](https://appmarket.cyberbiz.io/application/55da202a-87bd-4b24-b215-3ca0fe63ba0c) |
| 97 | Bicome | Bicome | 第三方 | （無分類） | referral | 服務 | 代營運/顧問/教育 | TW+/G | 明列價格：價格區間 2 萬–5 萬/月 | 在現在這個流量不等於留量的時代，要如何增加複購率？讓私域顧問來告訴你 | [589d8759](https://appmarket.cyberbiz.io/application/589d8759-5c58-48a7-ae4c-1400cec6079b) |
| 98 | Digital Origin - 電商平台代理 | Digital Origin 美勢科技 | 第三方 | （無分類） | referral | 服務 | 代營運/顧問/教育 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 提供品牌各大電商平台代理上架服務，讓品牌專注產品，線上銷售交給我們。 | [bf84de91](https://appmarket.cyberbiz.io/application/bf84de91-b963-463c-8994-da9e4c1a8a9c) |
| 99 | Shark Tank ｜  實體通路代理經銷 | Shark Tank Taiwan克剛有限公司 | 第三方 | （無分類） | referral | 服務 | 代營運/顧問/教育 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 減少您的時間與人力成本，進駐實體通路，如全聯、寶雅等大型連鎖通路。 | [22d6f20d](https://appmarket.cyberbiz.io/application/22d6f20d-83ba-42ff-9e7f-04d131f68817) |
| 100 | Shark Tank ｜ 線上通路代理經銷 | Shark Tank Taiwan克剛有限公司 | 第三方 | （無分類） | referral | 服務 | 代營運/顧問/教育 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 針對產品特性，提供全面的線上通路經營，如後台系統維運、行銷活動提報。 | [896fcecf](https://appmarket.cyberbiz.io/application/896fcecf-e6c2-4ca2-aae3-d8204a37144f) |
| 101 | Shark Tank ｜品牌官網代營運 | Shark Tank Taiwan克剛有限公司 | 第三方 | （無分類） | referral | 服務 | 代營運/顧問/教育 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 我們提供專業的品牌官網代營運服務，為品牌打造引人注目的官網。 | [7273f5c5](https://appmarket.cyberbiz.io/application/7273f5c5-eeaa-4937-9c62-16ca63f291d2) |
| 102 | TeSA 電商行銷顧問課程 | TeSA台灣電子商務暨創業聯誼會 | 第三方 | （無分類） | referral | 服務 | 代營運/顧問/教育 | TW+/G | 洽詢/申請：折扣碼 Cyberbiz4vip 全課程 75 折（未列原價） | 提供企業數位行銷與創業家數位轉型、數位優化、智慧零售等課程及顧問服務 | [4a7c4712](https://appmarket.cyberbiz.io/application/4a7c4712-01ab-468a-95b0-b4fba3f87b99) |
| 103 | Viewinternet - 電商代理營運 | Viewinternet 電商代理 | 第三方 | （無分類） | referral | 服務 | 代營運/顧問/教育 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 協助品牌提升電商品牌形象電商形象，品牌電商代營運與代理服務。 | [ff8b0c92](https://appmarket.cyberbiz.io/application/ff8b0c92-730e-4a00-bfcf-50abb6b1d1b2) |
| 104 | 欣新網 官網代營運服務 | hhgalaxy | 第三方 | （無分類） | referral | 服務 | 代營運/顧問/教育 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 電商一站式全整合代操-營運x物流x媒體x數據分析，讓您專注於品牌發展 | [99b5cf68](https://appmarket.cyberbiz.io/application/99b5cf68-8556-4185-a4d9-b295139c61c9) |
| 105 | 欣新網PowerSecurity電商資安健檢 | hhgalaxy | 第三方 | （無分類） | referral | 服務 | 代營運/顧問/教育 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 欣新網和專業資安大廠安碁資訊合作，提供「快篩型」檢測服務 | [1ed6858c](https://appmarket.cyberbiz.io/application/1ed6858c-2b0e-4736-b08a-3611369a99ba) |
| 106 | take!智慧體驗行銷 | take! | 第三方 | （無分類） | referral | 服務 | 代營運/顧問/教育 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | take!協助您在全台知名商場派樣，提升品牌知名度並獲取精準客群名單 | [7b0302f2](https://appmarket.cyberbiz.io/application/7b0302f2-8201-4a8f-a0c6-88c21279a5b0) |
| 107 | GSQ社群發文 | 古司奇有限公司 | 第三方 | （無分類） | referral | 服務 | 代營運/顧問/教育 | TW+/G | 未標示 | FB、IG等社群發文。 | [a8c071d8](https://appmarket.cyberbiz.io/application/a8c071d8-ae29-4529-b10e-1ac655d0e62b) |
| 108 | GSQ電商代營運 | 古司奇有限公司 | 第三方 | （無分類） | referral | 服務 | 代營運/顧問/教育 | TW+/G | 未標示 | GSQ一站式電商代營運，最值得信賴的電商夥伴 | [65f4b520](https://appmarket.cyberbiz.io/application/65f4b520-6d94-4bd5-946f-73c4003ccf35) |
| 109 | 熊小麥 創業協助 | 熊小麥有限公司 | 第三方 | （無分類） | referral | 服務 | 代營運/顧問/教育 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 線上/線下創業資源提供 | [735e6a07](https://appmarket.cyberbiz.io/application/735e6a07-79a7-416f-9163-56b1a7572d6d) |
| 110 | 熊小麥 品牌經營 | 熊小麥有限公司 | 第三方 | （無分類） | referral | 服務 | 代營運/顧問/教育 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 代營運品牌、數據分析、商城搬家 | [80b9f665](https://appmarket.cyberbiz.io/application/80b9f665-c474-45da-b5cd-f2ca20856c30) |
| 111 | 熊小麥 數位行銷規劃 | 熊小麥有限公司 | 第三方 | 行銷導流 | referral | 服務 | 代營運/顧問/教育 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 數位廣告投放/SEO工程/自媒體影片製作/新聞媒體嚗光 | [23b41a88](https://appmarket.cyberbiz.io/application/23b41a88-dccd-4229-8319-d6d9c76e506b) |
| 112 | AdPro ｜ 社群經營代操 | 艾德普科技 | 第三方 | 行銷導流 | referral | 服務 | 代營運/顧問/教育 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 一站式服務：結合數位廣告策略佈局、社群經營代操、吸睛圖像素材製作 | [0a6223f3](https://appmarket.cyberbiz.io/application/0a6223f3-d36e-49ef-a6d3-db8756fb4bca) |
| 113 | 露天導購★ | ruten | 第三方 | 行銷導流 | oauth | 軟體/平台 | 多通路/導購平台 | TW+/G | 明列價格：訂閱 600 元/30 日（優惠期 0 元）＋CPC 3 元/次＋CPS 訂單 5% | 快速跨平台展示商品，享有露天每月破千萬瀏覽人數的平台流量作為導流入口 | [288813dc](https://appmarket.cyberbiz.io/application/288813dc-2798-491c-a552-0db2af3e2ed5) |
| 114 | AdChief | AdChief | 第三方 | 行銷導流 | referral | 軟體/平台 | 廣告投放/受眾 | TW+/G | 未標示 | 我們不僅讓廣告投放變簡單，還能自動優化成效，是您提升業績的最佳夥伴！ | [8bfd6a4a](https://appmarket.cyberbiz.io/application/8bfd6a4a-74b0-4106-904c-4fbc7db5c58d) |
| 115 | AnyDigital ｜ 全媒體數位廣告聯播網 | AnyMind Group | 第三方 | 行銷導流 | referral | 媒體/流量 | 廣告投放/受眾 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | AnyDigital以數據驅動，提供品牌隨處可見的數位廣告解方！ | [1758e174](https://appmarket.cyberbiz.io/application/1758e174-2e37-430f-94ee-2f5875f1217c) |
| 116 | Atelli A.I.廣告投手★ | Atelli | 第三方 | 行銷導流 | referral | 軟體/平台 | 廣告投放/受眾 | TW+/G | 未標示 | 結合數據與AI技術，智能監控FB,IG廣告，精準開發潛在顧客。 | [1eab1061](https://appmarket.cyberbiz.io/application/1eab1061-74ae-410e-8258-5511b20d5911) |
| 117 | CMoney｜廣告受眾平台 | CMoney | 第三方 | 行銷導流 | referral | 軟體/平台 | 廣告投放/受眾 | TW+/G | 洽詢/申請：填表備註「CYBERBIZ介紹」享專案優惠價 | 真實消費的廣告受眾包，上傳廣告平台即可投遞，把廣告投給真正會買的人 | [c114c8bc](https://appmarket.cyberbiz.io/application/c114c8bc-b465-4116-a6ee-d073d21382ff) |
| 118 | Dable原生廣告解決方案 | Dable 原生廣告 | 第三方 | 行銷導流 | referral | 媒體/流量 | 廣告投放/受眾 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 最有感的Dable原生廣告，讓消費者主動找上你！ 免費AI標題產生器 | [a1720af5](https://appmarket.cyberbiz.io/application/a1720af5-0208-4cbb-b10b-87453861ee49) |
| 119 | Eagleeye ｜ 消費數據趨動精準廣告投放 | Eagleeye | 第三方 | 數據整合 | referral | 服務 | 廣告投放/受眾 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 掌握市場真實消費數據，達到精準廣告投放，每一分廣告費都發揮最大價值。 | [13f37fac](https://appmarket.cyberbiz.io/application/13f37fac-e911-4e94-9648-d29987e8a241) |
| 120 | Justar CDMP 發票廣告受眾平台★ | Eagleeye | 第三方 | （無分類） | referral | 軟體/平台 | 廣告投放/受眾 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 從真實消費數據掌握市場脈動， 精準找到高價值受眾，加速品牌成長 | [c20fdab1](https://appmarket.cyberbiz.io/application/c20fdab1-8491-405a-92a5-112b4bed4013) |
| 121 | Linker AI 廣告投放優化方案 | Linker | 第三方 | 行銷導流 | referral | 服務 | 廣告投放/受眾 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 精準AI分析打造數位廣告地圖，擬定最有效的解決策略，創造大量銷售機會 | [6e9f12f1](https://appmarket.cyberbiz.io/application/6e9f12f1-50f8-405c-9141-7bd72d15d799) |
| 122 | Linker AI 智能廣告優化系統 | Linker | 第三方 | 行銷導流 | referral | 軟體/平台 | 廣告投放/受眾 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | AI系統幫你實現自動化廣告優化，拓展受眾增加績效，轉換成長30%！ | [118c0229](https://appmarket.cyberbiz.io/application/118c0229-3c79-48c8-aa0c-018319284f4c) |
| 123 | OneAD RichMedia | OneAD | 第三方 | 行銷導流 | referral | 媒體/流量 | 廣告投放/受眾 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 以多元跨網高 CTR 大版位或特殊媒體流量，達成大規模曝光。 | [9dce54b4](https://appmarket.cyberbiz.io/application/9dce54b4-3035-4b42-8cfe-d47556db53b0) |
| 124 | OneAD SuperDrive 超級導流 | OneAD | 第三方 | 行銷導流 | referral | 媒體/流量 | 廣告投放/受眾 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 以文字快訊形式，大規模導入高比例新訪客流量，創造營業額突破性成長機會 | [34a4826f](https://appmarket.cyberbiz.io/application/34a4826f-1480-4066-ae5c-3b84c97b4c9c) |
| 125 | OneAD SuperView 影音聯播網 | OneAD | 第三方 | 行銷導流 | referral | 媒體/流量 | 廣告投放/受眾 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 流量種類最齊全的串流影音廣告產品，透過數據賦能，讓品牌廣告隨處可見 | [787081ad](https://appmarket.cyberbiz.io/application/787081ad-e41b-4f5e-9c94-433555102627) |
| 126 | OneAD YouTube 操作服務與 OneDATA 數據定向技術 | OneAD | 第三方 | 行銷導流 | referral | 服務 | 廣告投放/受眾 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 以OneDATA獨家數據定向技術，利用不同鎖定策略提高宣傳效率。 | [c56fb9e3](https://appmarket.cyberbiz.io/application/c56fb9e3-bec6-477c-8502-88bd4eddb0aa) |
| 127 | PicSee Audience | PicSee | 第三方 | 行銷導流 | referral | 軟體/平台 | 廣告投放/受眾 | TW+/G | 明列價格：CYBERBIZ 優惠價 $12,000 未稅（原價 15,000），授權 3 個月 | 每月可掌握 500 萬名看過特定關鍵字的新鮮受眾，直接投遞臉書廣告 | [502b1a0e](https://appmarket.cyberbiz.io/application/502b1a0e-1f11-40d0-82bc-2890f3e9684b) |
| 128 | AdStyle | Rosetta.ai | 第三方 | （無分類） | referral | 媒體/流量 | 廣告投放/受眾 | TW+/G | 未標示 | 全台獨家廣告跨站導流服務，只幫您引進高消費意願流量，延續轉換率！ | [c5f6b8ee](https://appmarket.cyberbiz.io/application/c5f6b8ee-465d-4c88-b05f-6d72b086b127) |
| 129 | 馬來西亞數位廣告投放 | TenMax ｜ cacaFly Malaysia | 第三方 | 跨境商務 | referral | 服務 | 廣告投放/受眾 | TW+/G | 未標示 | 馬來西亞全方位數位行銷實務首選！助您在馬來西亞市場完美落地！ | [990b9a88](https://appmarket.cyberbiz.io/application/990b9a88-bd7f-4518-9b88-c287a7d58c9e) |
| 130 | 欣新網PowerAI智能廣告管家 | hhgalaxy | 第三方 | 數據整合、行銷導流 | referral | 軟體/平台 | 廣告投放/受眾 | TW+/G | 明列價格：廣告費實報實銷＋服務費 15% | 利用PowerAI簡易設定官網廣告，讓您輕鬆帶入流量，極大化業績銷售 | [6c90fd49](https://appmarket.cyberbiz.io/application/6c90fd49-8ba6-465d-93a2-069c47ef93fd) |
| 131 | GSQ廣告投放 | 古司奇有限公司 | 第三方 | 行銷導流 | referral | 服務 | 廣告投放/受眾 | TW+/G | 未標示 | Google、FB等數位廣告媒體代操投放。 | [2022a9e9](https://appmarket.cyberbiz.io/application/2022a9e9-4550-4a84-9f07-9c493b717758) |
| 132 | 台北數位 Facebook廣告 | 台北數位 | 第三方 | 行銷導流 | referral | 服務 | 廣告投放/受眾 | TW+/G | 明列價格：服務費＝廣告費 20%，CYBERBIZ 8 折＝16% | 以FB廣告精準鎖定新舊客戶，有效降低成本、提升互動，創造品牌無限可能 | [479b63ea](https://appmarket.cyberbiz.io/application/479b63ea-f75a-4f6e-9ca7-9c97b1f4c22e) |
| 133 | 台北數位 Google Ads廣告 | 台北數位 | 第三方 | 行銷導流 | referral | 服務 | 廣告投放/受眾 | TW+/G | 明列價格：服務費＝廣告費 20%，CYBERBIZ 8 折＝16% | 運用 Google 廣告靈活接觸目標，累積熟客並發掘更多潛在客戶 | [6c0a5c08](https://appmarket.cyberbiz.io/application/6c0a5c08-2cdd-4bcf-b967-9b626522adef) |
| 134 | 台北數位 LINE廣告 | 台北數位 | 第三方 | 行銷導流 | referral | 服務 | 廣告投放/受眾 | TW+/G | 明列價格：服務費＝廣告費 20%，CYBERBIZ 8 折＝16% | 善用LINE高滲透率，以多樣化受眾分類精準打中目標，創造最佳廣告效益 | [bb848b1c](https://appmarket.cyberbiz.io/application/bb848b1c-469f-4989-b22e-7b7db2cd1fea) |
| 135 | 太空行銷-FB/IG廣告投放方案 | 太空行銷 | 第三方 | （無分類） | referral | 服務 | 廣告投放/受眾 | TW+/G | 未標示 | FB/IG數位廣告操作，包含討論/廣告架構設定/執行規劃/報表分析 | [7809a51c](https://appmarket.cyberbiz.io/application/7809a51c-9c0c-429e-af09-63df0ffc38f0) |
| 136 | 海派提提｜TikTok 電商廣告成效專家 | 海派提提股份有限公司 | 第三方 | 行銷導流 | referral | 服務 | 廣告投放/受眾 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | TikTok 官方授權一級代理商，搶進 TikTok 廣告流量紅利！ | [20b68d31](https://appmarket.cyberbiz.io/application/20b68d31-3121-4c10-a2e7-aba84a665fef) |
| 137 | 痞客邦精準導彈 | 痞客邦精準導彈 | 第三方 | （無分類） | referral | 媒體/流量 | 廣告投放/受眾 | TW+/G | 未標示 | 創新的廣告服務，讓產品在相關文章中精準推送，提升能見度和轉換率。 | [64b63bb0](https://appmarket.cyberbiz.io/application/64b63bb0-3639-4b4a-b544-0a5257c277da) |
| 138 | AdPro ｜ CRITEO成效型廣告 | 艾德普科技 | 第三方 | （無分類） | referral | 服務 | 廣告投放/受眾 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 一站式服務：結合數位廣告策略佈局、社群經營代操、吸睛圖像素材製作 | [bdf860c8](https://appmarket.cyberbiz.io/application/bdf860c8-d7f9-4f04-bef8-566c5fc2bd72) |
| 139 | AdPro ｜ Facebook成效型廣告 | 艾德普科技 | 第三方 | （無分類） | referral | 服務 | 廣告投放/受眾 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 一站式服務：結合數位廣告策略佈局、社群經營代操、吸睛圖像素材製作 | [daeb39e2](https://appmarket.cyberbiz.io/application/daeb39e2-99a9-4a13-8dea-02084f5fee74) |
| 140 | AdPro ｜ Google成效型廣告 | 艾德普科技 | 第三方 | 行銷導流 | referral | 服務 | 廣告投放/受眾 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 一站式服務：結合數位廣告策略佈局、社群經營代操、吸睛圖像素材製作 | [09fe7412](https://appmarket.cyberbiz.io/application/09fe7412-f53d-4493-8c17-24cf2eb28db1) |
| 141 | AdPro ｜ LINE成效型廣告投放 | 艾德普科技 | 第三方 | （無分類） | referral | 服務 | 廣告投放/受眾 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 一站式服務：結合數位廣告策略佈局、社群經營代操、吸睛圖像素材製作 | [891d180d](https://appmarket.cyberbiz.io/application/891d180d-9e7b-4fe6-ba79-c56533f66f7a) |
| 142 | AdPro ｜ 電商成效型廣告投放 | 艾德普科技 | 第三方 | （無分類） | referral | 服務 | 廣告投放/受眾 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 一站式服務：結合數位廣告策略佈局、社群經營代操、吸睛圖像素材製作 | [f988a680](https://appmarket.cyberbiz.io/application/f988a680-3c47-4a5e-a88a-0297860c14cb) |
| 143 | 萬心行銷｜衝刺業績的成效型服務 | 萬心行銷科技 | 第三方 | 行銷導流 | referral | 服務 | 廣告投放/受眾 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | Google創意專家，運用最新廣告AI技術，實現業績、流量雙增長！ | [7eb9e441](https://appmarket.cyberbiz.io/application/7eb9e441-120a-48c6-ac74-3fb67a85184b) |
| 144 | Optimize99★ | Nineder | 第三方 | 數據整合 | oauth | 軟體/平台 | 彈窗/轉換工具 | TW+/G | 免費試用：試用版 7 天；購買版本等級後結帳 | ROAS翻倍｜商品頁面AB測試優化工具｜提高轉換率 | [c805bd3c](https://appmarket.cyberbiz.io/application/c805bd3c-a437-47cd-a33b-ea21e523f5e9) |
| 145 | ChiChat★ | OneAI | 第三方 | （無分類） | oauth | 軟體/平台 | 彈窗/轉換工具 | TW+/G | 成效計費：成果報酬制 | AI 彈窗攔截離站流量，自動分眾推播，提升官網成交率 10% 以上 | [1c754a45](https://appmarket.cyberbiz.io/application/1c754a45-a764-41a6-bd18-8cdaea73d602) |
| 146 | Zotabox: All in One Marketing - 全方位行銷工具★ | Zotabox | 第三方 | 商店設計 | oauth | 軟體/平台 | 彈窗/轉換工具 | TW+/G | 免費方案：免費安裝、無需信用卡（付費方案未列） | 更多成交・更多名單・更多信任—— 20+ 行銷工具，讓每次進站都不白 | [212e3976](https://appmarket.cyberbiz.io/application/212e3976-c87d-4908-b1df-d32a2f693bd6) |
| 147 | AD POST 網紅行銷專案管理｜圖文業配 | AD POST | 第三方 | 行銷導流 | referral | 服務 | 推薦/聯盟/網紅 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 從媒合人選到整個業配過程，獨家科技化的專案管理系統，讓您輕鬆有效率！ | [a3927d64](https://appmarket.cyberbiz.io/application/a3927d64-af54-4442-803b-df24945aa92e) |
| 148 | AD POST 網紅行銷專案管理｜客製化業配 | AD POST | 第三方 | 行銷導流 | referral | 服務 | 推薦/聯盟/網紅 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 從媒合人選到整個業配過程，獨家科技化的專案管理系統，讓您輕鬆有效率！ | [e1a373a0](https://appmarket.cyberbiz.io/application/e1a373a0-325f-4b6b-83ca-42cbbc0f043b) |
| 149 | AD POST 網紅行銷專案管理｜影音業配 | AD POST | 第三方 | 行銷導流 | referral | 服務 | 推薦/聯盟/網紅 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 從媒合人選到整個業配過程，獨家科技化的專案管理系統，讓您輕鬆有效率！ | [5236ab36](https://appmarket.cyberbiz.io/application/5236ab36-c73f-431d-af0d-d632bed085c4) |
| 150 | Affiliates.One 聯盟網 ｜ 聯盟行銷 | Affiliates.One聯盟網 | 第三方 | （無分類） | referral | 軟體/平台 | 推薦/聯盟/網紅 | TW+/G | 洽詢/申請：申請門檻：月營業額 NT$150,000 以上、合作至少一年 | 擁有10年專業聯盟行銷服務，協助1500+家電商/品牌成功導流 | [8cef2edd](https://appmarket.cyberbiz.io/application/8cef2edd-78fc-4812-a80e-ff046b9220bb) |
| 151 | AnyTag 網紅數據資料庫 | AnyMind Group | 第三方 | 行銷導流 | referral | 軟體/平台 | 推薦/聯盟/網紅 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 獨家開發的網紅行銷平台，協助品牌主透過數據快速找到對的合作對象！ | [9da2f942](https://appmarket.cyberbiz.io/application/9da2f942-984c-4ba8-be96-490beb55de0e) |
| 152 | ChineseAN | ChineseAN | 第三方 | （無分類） | oauth | 軟體/平台 | 推薦/聯盟/網紅 | TW+/G | 成效計費：有實際業績才付行銷費用（聯盟佣金） | 利用亞太地區超過6萬多個聯盟行銷推廣渠道在線上0風險為品牌轉換訂單。 | [636710e1](https://appmarket.cyberbiz.io/application/636710e1-c1e5-4ed4-a0b0-b3ef6de165c5) |
| 153 | PreFluencer 網紅配方 | Eagleeye | 第三方 | （無分類） | referral | 軟體/平台 | 推薦/聯盟/網紅 | TW+/G | 免費試用：免費試用 3 天 | 從網紅搜尋邀約、簽約付款、到追蹤數據管理，一站式網紅媒合服務。 | [7eb340b4](https://appmarket.cyberbiz.io/application/7eb340b4-2eea-4f9c-be34-d7301c81446f) |
| 154 | Howdy Marketing 美國網紅行銷 | Howdy Marketing Group | 第三方 | 跨境商務 | referral | 服務 | 推薦/聯盟/網紅 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 專精美國網紅行銷，創造品牌聲量，口碑行銷快速轉換業績。 | [647dd07b](https://appmarket.cyberbiz.io/application/647dd07b-0f79-41b5-ada8-2e959bb84fb1) |
| 155 | SOOCKER 好友推薦★ | SOOCKER | 第三方 | 會員互動、行銷導流 | referral | 軟體/平台 | 推薦/聯盟/網紅 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 把好友＆粉絲變成品牌的推廣大使！ | [43e39ef0](https://appmarket.cyberbiz.io/application/43e39ef0-80ee-4a1a-a891-2b3623ee2e8d) |
| 156 | 馬來西亞網紅口碑行銷 | TenMax ｜ cacaFly Malaysia | 第三方 | 跨境商務 | referral | 服務 | 推薦/聯盟/網紅 | TW+/G | 未標示 | 馬來西亞全方位數位行銷實務首選！助您在馬來西亞市場完美落地！ | [5c5ec48b](https://appmarket.cyberbiz.io/application/5c5ec48b-4aa5-4852-8c05-38172c1a9738) |
| 157 | Kolr 網紅雷達★ | iKala | 第三方 | 行銷導流 | referral | 軟體/平台 | 推薦/聯盟/網紅 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | AI 網紅行銷，讓品牌爆紅！ | [9116d9f1](https://appmarket.cyberbiz.io/application/9116d9f1-ea61-4009-8a56-18f11b6bed5e) |
| 158 | Influenxio 圈圈 網紅導流行銷 | influenxio | 第三方 | 行銷導流 | referral | 軟體/平台 | 推薦/聯盟/網紅 | TW+/G | 洽詢/申請：填表購買「Cyberbiz 專屬方案」 | 圈圈為商家執行網紅導流提供一站式平台服務，省時省力與上萬網紅合作導流 | [1fe427ee](https://appmarket.cyberbiz.io/application/1fe427ee-6797-44dd-a3cb-0bdedaf32f2b) |
| 159 | 好食課 | 好食課 | 第三方 | （無分類） | referral | 服務 | 推薦/聯盟/網紅 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 全台最大的健康/營養整合行銷公司，提供完整行銷規劃及白袍專家合作 | [e8bc0f56](https://appmarket.cyberbiz.io/application/e8bc0f56-61e8-43c4-a735-865098c6fa90) |
| 160 | 捷盛數位 醫友社群貼文 | 捷盛數位 | 第三方 | （無分類） | referral | 服務 | 推薦/聯盟/網紅 | TW+/G | 未標示 | 將醫療人員，置入社群貼文。借力醫事人員影響力，提高消費者產品信任度。 | [58e54797](https://appmarket.cyberbiz.io/application/58e54797-fe2b-4606-aa58-93c6dccc70a8) |
| 161 | 捷盛數位 醫友開箱文 | 捷盛數位 | 第三方 | （無分類） | referral | 服務 | 推薦/聯盟/網紅 | TW+/G | 未標示 | 請醫事人員，為產品做見證。提高消費者產品信任，增加品牌與產品的曝光。 | [f1753196](https://appmarket.cyberbiz.io/application/f1753196-0ce8-4627-a0c4-1d71d241d39b) |
| 162 | 發案事務所-部落客體驗 | 發案事務所 | 第三方 | 行銷導流 | referral | 服務 | 推薦/聯盟/網紅 | TW+/G | 未標示 | 部落客媒合，配對合適部落客合作夥伴，撰寫產品體驗，增加網路內容 | [483e7ba8](https://appmarket.cyberbiz.io/application/483e7ba8-84a3-4ee3-82fe-57d851c1d6c7) |
| 163 | Eagleeye ｜ GA4及GSC進階營運報表 | Eagleeye | 第三方 | 數據整合 | referral | 軟體/平台 | 數據分析/報表 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 透過簡便高效專屬報表，精準追蹤網站的營運數據，抓住網站上的重要指標。 | [143dd02a](https://appmarket.cyberbiz.io/application/143dd02a-01c8-4a72-9125-90bb32c5bb63) |
| 164 | Eagleeye ｜ 綜合廣告數據報表 | Eagleeye | 第三方 | 數據整合 | referral | 軟體/平台 | 數據分析/報表 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 快速整合分析 Google Ads 與 Meta Ads 廣告成效。 | [9c802c53](https://appmarket.cyberbiz.io/application/9c802c53-0364-482a-9deb-efb3fb2bbe45) |
| 165 | DDKT 深度受眾分析｜Groundhog★ | Groundhog MI | 第三方 | 數據整合 | oauth | 軟體/平台 | 數據分析/報表 | TW+/G | 免費：App Market 免費安裝（後續方案未列） | 以站外大數據分析消費者興趣，真實還原受眾樣貌，發掘買家潛在需求 | [90cb5fa3](https://appmarket.cyberbiz.io/application/90cb5fa3-f93f-40c7-af19-01f2c92c33ad) |
| 166 | QSearch 品牌口碑即時快訊 | QSearch | 第三方 | 數據整合 | referral | 軟體/平台 | 數據分析/報表 | TW+/G | 未標示 | 當品牌或指定關鍵字在社群或論壇被提及時，即時寄送電郵或LINE通知。 | [f2b4271f](https://appmarket.cyberbiz.io/application/f2b4271f-a42c-428a-8699-672475c89c1e) |
| 167 | QSearch 品牌與競品口碑情報儀表板 | QSearch | 第三方 | 數據整合 | referral | 軟體/平台 | 數據分析/報表 | TW+/G | 未標示 | 自動且即時協助搜集品牌、競品及相關議題或合作網紅的情報動向。 | [2abc03a3](https://appmarket.cyberbiz.io/application/2abc03a3-3a45-470c-8131-9fde092589dc) |
| 168 | QSearch 品牌與競品消費者口碑調查報告 | QSearch | 第三方 | 數據整合 | referral | 服務 | 數據分析/報表 | TW+/G | 未標示 | 從社群口碑中精煉出消費者情境和競爭者分析，協助凝聚共識進行決策。 | [792990f3](https://appmarket.cyberbiz.io/application/792990f3-4cc1-4402-961a-066ff15820e1) |
| 169 | TenMax GA3 智能備份方案 | TenMax | 第三方 | （無分類） | referral | 服務 | 數據分析/報表 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 一週內快速備份 GA3 數據，完整保存過去資料！ | [92ceaf11](https://appmarket.cyberbiz.io/application/92ceaf11-dfd1-469a-8115-256b8adcef5b) |
| 170 | TenMax GA4 智能零售報表 | TenMax | 第三方 | （無分類） | referral | 軟體/平台 | 數據分析/報表 | TW+/G | 未標示 | 快速分析 GA4 數據，獲取完整數據視角，讓業績成長不是難題！ | [301d358e](https://appmarket.cyberbiz.io/application/301d358e-af0a-498c-862c-c3bf308b139d) |
| 171 | TD 圖靈數位 ｜ 代碼埋設 | 圖靈數位 | 第三方 | （無分類） | referral | 服務 | 數據分析/報表 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 助您追蹤用戶在網站上的特定行為，有效優化網站設計與行銷策略 | [c7169939](https://appmarket.cyberbiz.io/application/c7169939-c5fd-432a-a8aa-86f1650b07b8) |
| 172 | TD 圖靈數位 ｜ 報表建置 | 圖靈數位 | 第三方 | （無分類） | referral | 服務 | 數據分析/報表 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 提供GA4報表未提供或更精細的報表，數據呈現更簡單、績效分享更輕鬆 | [ea37c21a](https://appmarket.cyberbiz.io/application/ea37c21a-463c-4189-a435-2565710817d8) |
| 173 | TD 圖靈數位 ｜ 數據備份 | 圖靈數位 | 第三方 | （無分類） | referral | 服務 | 數據分析/報表 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 通用GA（GA3）將下線，立即規劃備份，避免數據遺失缺乏策略判斷依據 | [d8860313](https://appmarket.cyberbiz.io/application/d8860313-bc43-41ed-bdab-62d00d0a6744) |
| 174 | TD 圖靈數位 ｜ 顧問諮詢 | 圖靈數位 | 第三方 | （無分類） | referral | 服務 | 數據分析/報表 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 深度分析商家問題，幫助解決問題提供優化建議，有效提升營業額與轉換率 | [2bd17fbd](https://appmarket.cyberbiz.io/application/2bd17fbd-6769-43cb-a8a8-74b8836ff463) |
| 175 | TD 圖靈數位 數據分析★ | 圖靈數位 | 第三方 | 數據整合 | referral | 服務 | 數據分析/報表 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 深度分析商家數據，提供決策方向與優化建議，有效提升營業額與轉換率！ | [8dbf0d14](https://appmarket.cyberbiz.io/application/8dbf0d14-64f8-417e-abbf-9d64032310b7) |
| 176 | TD 圖靈數位｜即時分析報告★ | 圖靈數位 | 第三方 | （無分類） | referral | 服務 | 數據分析/報表 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 隨時掌握營收狀況，分析流量進站表現，輕鬆找出成交流量！ | [f9c7e75d](https://appmarket.cyberbiz.io/application/f9c7e75d-afec-475e-94d0-58a10eb83712) |
| 177 | TD 圖靈數位｜每月分析 | 圖靈數位 | 第三方 | （無分類） | referral | 服務 | 數據分析/報表 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 為您打好數據基礎，專人定期講解分析報告，幫助策略優化、提升轉換率 | [fe9f333a](https://appmarket.cyberbiz.io/application/fe9f333a-2afe-4732-b830-8a8d8bb057b5) |
| 178 | TD 圖靈數位｜電商健檢 | 圖靈數位 | 第三方 | （無分類） | referral | 服務 | 數據分析/報表 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 數據流量異常嗎？完整全面的網站 GA 健檢，含專屬分析報告及專人解說 | [dcf6d086](https://appmarket.cyberbiz.io/application/dcf6d086-6206-4d81-9da1-aecfbd593690) |
| 179 | TD 圖靈數位｜電商轉換率優化 | 圖靈數位 | 第三方 | （無分類） | referral | 服務 | 數據分析/報表 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 找出網站卡關環節，精準改善購物體驗，讓所有訪客都變成顧客！ | [88848331](https://appmarket.cyberbiz.io/application/88848331-cde5-472f-8308-77a345e5cf51) |
| 180 | 快客-CYBERBIZ串接 | 快客數據 - Cyberbiz串接 | 第三方 | 數據整合 | oauth | 軟體/平台 | 數據分析/報表 | TW+/G | 未標示 | 整合廣告數據 + CYBERBIZ 網店數據。輕鬆打造1+3方報表！ | [96241c39](https://appmarket.cyberbiz.io/application/96241c39-3d71-445f-bd48-ac743ebc0511) |
| 181 | OpView 社群口碑資料庫 | 意藍資訊 | 第三方 | （無分類） | referral | 軟體/平台 | 數據分析/報表 | TW+/G | 免費試用：可申請免費試用帳號 | 以AI智能語意分析、專利搜尋技術，為您捕捉即時輿情風向、洞悉社群脈動 | [cfe66428](https://appmarket.cyberbiz.io/application/cfe66428-428f-4b97-93f5-cd137b45e4d0) |
| 182 | Macaca★ | Bccsoft | 第三方 | （無分類） | oauth | 軟體/平台 | 會員點數/忠誠度 | TW+/G | 未標示 | 同步Macaca會員行銷系統，打造線上線下會員完美融合！ | [0329ec8f](https://appmarket.cyberbiz.io/application/0329ec8f-a38f-4591-b5a5-8f28582cfb88) |
| 183 | Ocard | Ocard | 第三方 | 會員互動 | oauth | 軟體/平台 | 會員點數/忠誠度 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | Ocard | [dd0951ff](https://appmarket.cyberbiz.io/application/dd0951ff-c524-4979-8a94-fa230388ab63) |
| 184 | 超級點數銀行 | superpoint | 第三方 | 會員互動 | oauth | 軟體/平台 | 會員點數/忠誠度 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 整合多領域點數，打造你的超自由錢包！一點在手，萬用無窮！ | [2e7abc87](https://appmarket.cyberbiz.io/application/2e7abc87-4d15-4e9b-9864-0b9acdb0cd5b) |
| 185 | 律聯(宏鼎) 商標申請、檢索 | 律聯國際智慧財產權事務所 | 第三方 | 跨境商務 | referral | 服務 | 法律/智財 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 國內外商標免費檢索，專利註冊申請，維權免費諮詢，豐富申辦經驗 | [9d989371](https://appmarket.cyberbiz.io/application/9d989371-80db-4c98-bc75-11d10b903dbb) |
| 186 | 律聯(宏鼎) 法律維權免費諮詢 | 律聯國際智慧財產權事務所 | 第三方 | 跨境商務 | referral | 服務 | 法律/智財 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 提供智慧財產權、商業法律等相關問題免費諮詢，提供專業法律服務。 | [fef019f6](https://appmarket.cyberbiz.io/application/fef019f6-e6ff-4381-b683-692b45b36eef) |
| 187 | 律聯(宏鼎)專利申請、檢索 | 律聯國際智慧財產權事務所 | 第三方 | 跨境商務 | referral | 服務 | 法律/智財 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 國內外專利免費檢索，專利文件撰寫，維權免費諮詢，豐富維權經驗。 | [86f0ebfd](https://appmarket.cyberbiz.io/application/86f0ebfd-09fb-4c14-ab47-5bf21cf29407) |
| 188 | PackAge+ 配客嘉循環包裝★ | PackAge Plus | 第三方 | （無分類） | oauth | 軟體/平台 | 物流/包裝 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 對地球更好的寄件包材、包裝減量永續解方、網購也能環保做公益 | [b51ae84a](https://appmarket.cyberbiz.io/application/b51ae84a-aa99-4cc3-a9d0-21a8e9b0dcdd) |
| 189 | Hanchphoto 商業攝影 | Hanchphoto | 第三方 | 商店營運 | referral | 服務 | 設計/攝影/網站製作 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 喚起你我對視覺的想像  我們的照片讓你很不一樣 | [08e2e82a](https://appmarket.cyberbiz.io/application/08e2e82a-730b-4542-a78a-394b81d16fa5) |
| 190 | IVY MAISON Design Studio 網站設計服務 | IVY MAISON Design Studio 網站設計專家 | 第三方 | 商店設計 | referral | 服務 | 設計/攝影/網站製作 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 18年電商專家，全面的視覺打造服務，重構品牌生命力。 | [6f7acd1f](https://appmarket.cyberbiz.io/application/6f7acd1f-813a-4fe7-83c2-1d748b8fad33) |
| 191 | 泵思設計 平面設計服務 | Penser | 第三方 | 商店設計 | referral | 服務 | 設計/攝影/網站製作 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 專為您輸出主意點子！ | [c7e40a7b](https://appmarket.cyberbiz.io/application/c7e40a7b-1a48-4f76-8c67-3e91902e916e) |
| 192 | dipp 電商全通路海量製圖★ | dipp 點譜數位 | 第三方 | 商店設計 | referral | 服務 | 設計/攝影/網站製作 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 一站式電商視覺服務，結合 AI 與專業設計，高效產優質上架與行銷素材 | [a4a97abe](https://appmarket.cyberbiz.io/application/a4a97abe-8cac-4a96-80e0-f4ef232eaeb0) |
| 193 | iStaging One App | iStaging Corp. | 第三方 | （無分類） | referral | 軟體/平台 | 設計/攝影/網站製作 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 輕鬆完成 「3D 物件重建」與「虛擬實景導覽空間」 | [e98ae17c](https://appmarket.cyberbiz.io/application/e98ae17c-5df8-48da-9193-b52699e894b9) |
| 194 | 元素創意 網站外觀修改-頁首&頁腳 | jadelab | 第三方 | 商店設計 | referral | 服務 | 設計/攝影/網站製作 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 協助商家修改HTML/CSS程式碼，局部調整排版及icon的樣式。 | [aee2bb0b](https://appmarket.cyberbiz.io/application/aee2bb0b-49a9-431a-a14e-1aa678b0ce5c) |
| 195 | Vivipic - 線上平面設計工具 | vivipic | 第三方 | 商店設計 | referral | 軟體/平台 | 設計/攝影/網站製作 | TW+/G | 免費方案：素材可免費商用（方案未列） | 線上平面設計工具，一鍵匯入素材文案，完成行銷廣告圖。 | [87f8e236](https://appmarket.cyberbiz.io/application/87f8e236-0aa2-4138-a379-69cbffc23e16) |
| 196 | 台北數位 客製化活動網頁設計 | 台北數位 | 第三方 | 行銷導流 | referral | 服務 | 設計/攝影/網站製作 | TW+/G | 未標示 | 活動網頁為您包裝品牌形象，先留住客戶第一眼，再發展下一步 | [35a2d23e](https://appmarket.cyberbiz.io/application/35a2d23e-ddbe-4149-bd7e-9e6c131874cd) |
| 197 | 台北數位 廣告素材代製作 | 台北數位 | 第三方 | 行銷導流 | referral | 服務 | 設計/攝影/網站製作 | TW+/G | 未標示 | 專業服務團隊依據客戶品牌形象，打造具識別度視覺形象 | [a03d3d45](https://appmarket.cyberbiz.io/application/a03d3d45-552a-4d9e-aa03-2db371c6747e) |
| 198 | 台北數位 抽獎活動網頁 | 台北數位 | 第三方 | 行銷導流 | referral | 服務 | 設計/攝影/網站製作 | TW+/G | 未標示 | 抽獎活動網頁以有趣的動態效果互動，創造品牌話題性 | [bbe263ff](https://appmarket.cyberbiz.io/application/bbe263ff-4c5d-494d-87f2-49490d388695) |
| 199 | 春先生創意設計 - 前端設計｜程式語法｜客製外掛 | 春先生設計 | 第三方 | 商店設計 | referral | 服務 | 設計/攝影/網站製作 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 超越模版限制！以設計思維重塑系統，為品牌發掘獨特獲利機會。 | [7f303cc0](https://appmarket.cyberbiz.io/application/7f303cc0-4e3d-457d-9011-3585cdfce728) |
| 200 | 熊小麥 Landing page設計 | 熊小麥有限公司 | 第三方 | 商店設計 | referral | 服務 | 設計/攝影/網站製作 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 商品頁、活動頁與一頁式活動頁(無語法效果) | [af10669c](https://appmarket.cyberbiz.io/application/af10669c-8104-4edc-af36-b6a393e4d294) |
| 201 | 熊小麥 平面設計 | 熊小麥有限公司 | 第三方 | 商店設計 | referral | 服務 | 設計/攝影/網站製作 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 美術平面設計與商品拍攝並協助上架 | [395bdabe](https://appmarket.cyberbiz.io/application/395bdabe-bfb7-439f-9ee6-ebbff70f9a78) |
| 202 | 熊小麥 網站/語法開發 | 熊小麥有限公司 | 第三方 | 商店設計 | referral | 服務 | 設計/攝影/網站製作 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 商城系統、客製單一功能需求、第三方串接 | [8c93b4dc](https://appmarket.cyberbiz.io/application/8c93b4dc-5964-4d34-b508-522f80445e68) |
| 203 | MOFA-網頁設計 | 網頁代管上架 | 第三方 | 商店設計 | referral | 服務 | 設計/攝影/網站製作 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 專業攝影與網頁設計的整合公司，專注於網頁視覺與用戶體驗 | [1c7d57bb](https://appmarket.cyberbiz.io/application/1c7d57bb-2080-40f7-992d-074411f5e0e2) |
| 204 | DPD / LINEX 跨境電商物流出口服務 | DPD Taiwan / LINEX | 第三方 | （無分類） | referral | 服務 | 跨境/海外 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 全球跨境派送專家，全方位物流服務及跨平台訂單管理 | [5d8e47bc](https://appmarket.cyberbiz.io/application/5d8e47bc-46ca-4926-aa07-545b90c38e0a) |
| 205 | 聿典設計 包裝及標籤設計 | Forward Creative | 第三方 | 跨境商務 | referral | 服務 | 跨境/海外 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 客製化您的產品包裝和標籤以滿足北美標準，確保符合相關法規和顧客吸引力 | [186b1ec6](https://appmarket.cyberbiz.io/application/186b1ec6-2296-43fb-903a-87a4481e2614) |
| 206 | 聿典設計 北美市場及品牌研究 | Forward Creative | 第三方 | 跨境商務 | referral | 服務 | 跨境/海外 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 分析北美競爭品牌、市場趨勢、消費者行為等資訊，為您提供準確戰略指南。 | [07358502](https://appmarket.cyberbiz.io/application/07358502-5b82-4d3a-bcaf-5f11a6bed480) |
| 207 | 聿典設計 品牌策略和視覺調整 | Forward Creative | 第三方 | 跨境商務 | referral | 服務 | 跨境/海外 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 打造品牌策略並調整品牌內容和視覺，以符合北美市場動態和消費文化。 | [ddecb7c5](https://appmarket.cyberbiz.io/application/ddecb7c5-dff7-4424-a6d7-380472ef179e) |
| 208 | 聿典設計 網頁設計 | Forward Creative | 第三方 | 跨境商務 | referral | 服務 | 跨境/海外 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 設計開發一個使用者友善、符合當地市場文化的網站，並針對北美觀眾優化。 | [3bfa1926](https://appmarket.cyberbiz.io/application/3bfa1926-93e2-47ff-821b-0d9b195734f5) |
| 209 | Hello EC | HelloEC | 第三方 | （無分類） | referral | 服務 | 跨境/海外 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 協助企業進入跨境平台 Amazon,Walmart,eBay 販售 | [776b07c1](https://appmarket.cyberbiz.io/application/776b07c1-069b-4219-9d1d-bd83efbfdb87) |
| 210 | Howdy Marketing 北美整合行銷& 顧問 | Howdy Marketing Group | 第三方 | 跨境商務 | referral | 服務 | 跨境/海外 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 量身打造有效多渠道的策略，以實戰經驗精準規劃執行，輔導美國市場行銷 | [732977d9](https://appmarket.cyberbiz.io/application/732977d9-c733-4733-9d88-1930f0bbffd4) |
| 211 | Howdy Marketing 北美社群代運營 | Howdy Marketing Group | 第三方 | 跨境商務 | referral | 服務 | 跨境/海外 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 十年以上經驗的美國小編團隊，協助品牌做美國在地化的社群內容。 | [42df425e](https://appmarket.cyberbiz.io/application/42df425e-2b5e-46dd-88e2-7fa06f7ca728) |
| 212 | MYFEEL 跨國群眾集資平台 | MYFEEL | 第三方 | 行銷導流 | referral | 軟體/平台 | 跨境/海外 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 平台服務與金流費｜上架於MYFEEL跨國群眾集資平台之服務與金流費 | [a432dfff](https://appmarket.cyberbiz.io/application/a432dfff-63c6-4ce1-94d2-d92202828fe5) |
| 213 | Pivot Services Google Ads站外導流（北美/日本) | Pivot Services | 第三方 | 跨境商務 | referral | 服務 | 跨境/海外 | TW+/G | 未標示 | Google Ads廣告站外導流服務 | [5291dda1](https://appmarket.cyberbiz.io/application/5291dda1-a58a-4648-8f33-39b0668dc776) |
| 214 | Pivot Services 亞馬遜多國平台代客操作（北美/日本) | Pivot Services | 第三方 | 跨境商務 | referral | 服務 | 跨境/海外 | TW+/G | 未標示 | 亞馬遜官方協力廠商 多國平台代客操作 | [d5d1377d](https://appmarket.cyberbiz.io/application/d5d1377d-28ad-40ce-acf7-49a84140f000) |
| 215 | 馬來西亞數位行銷 | TenMax ｜ cacaFly Malaysia | 第三方 | 跨境商務 | referral | 服務 | 跨境/海外 | TW+/G | 未標示 | 馬來西亞全方位數位行銷實務首選！助您在馬來西亞市場完美落地！ | [e110b76f](https://appmarket.cyberbiz.io/application/e110b76f-88dd-4210-a240-3d02b7ddc2c0) |
| 216 | 馬來西亞社群內容行銷 | TenMax ｜ cacaFly Malaysia | 第三方 | 跨境商務 | referral | 服務 | 跨境/海外 | TW+/G | 未標示 | 馬來西亞全方位數位行銷實務首選！助您在馬來西亞市場完美落地！ | [1f2cabdd](https://appmarket.cyberbiz.io/application/1f2cabdd-a94d-4ea2-b56b-d308c70c54f3) |
| 217 | 馬來西亞電商網站上架 | TenMax ｜ cacaFly Malaysia | 第三方 | 跨境商務 | referral | 服務 | 跨境/海外 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 馬來西亞全方位數位行銷實務首選！助您在馬來西亞市場完美落地！ | [ee064793](https://appmarket.cyberbiz.io/application/ee064793-a46a-4337-9d56-c9ab5fdef441) |
| 218 | 104人力銀行招募管理 | 104商務服務 | 第三方 | （無分類） | referral | 軟體/平台 | 預約/其他工具 | TW+/G | 洽詢/申請：填表；新客加贈 7 天廣告 | 企業招募人才第一選擇，提供百萬人才查詢、刊登徵才職缺、專人客服諮詢。 | [f00961d5](https://appmarket.cyberbiz.io/application/f00961d5-f1a1-4220-8dc8-e6f733fda6a2) |
| 219 | FMTaiwan Podcast製作廣告代理 | FMTaiwan Podcast 廣告代理公司 | 第三方 | （無分類） | referral | 服務 | 預約/其他工具 | TW+/G | 未標示 | 為您打造最合適的Podcast創意廣告，用聲音拓展品牌市場！ | [e1ff55fd](https://appmarket.cyberbiz.io/application/e1ff55fd-d495-40ed-b423-99a617eeee2c) |
| 220 | 知識科技｜Google Maps預訂付款系統 | Mapsbooking | 第三方 | 行銷導流 | referral | 軟體/平台 | 預約/其他工具 | TW+/G | 洽詢/申請：洽詢／填表（未列價格） | 在Google地圖上提供各產業商家預約系統並結合LINEPAY付款 | [5dfdaa17](https://appmarket.cyberbiz.io/application/5dfdaa17-ba51-45a4-b15b-9c9acf0eb8e3) |
| 221 | SimplyBook.me 預約管理小幫手 | SimplyBook.me | 第三方 | （無分類） | referral | 軟體/平台 | 預約/其他工具 | TW+/G | 免費方案：SimplyBook.me 免費註冊、無抽成免手續費 | SimplyBook.me 免費線上預約系統 整合金流及完整行銷模組 | [1e290f72](https://appmarket.cyberbiz.io/application/1e290f72-cfed-426a-8e57-0ff41f379102) |
| 222 | MAKE 自動化流程串接 | Smart4A | 第三方 | （無分類） | referral | 軟體/平台 | 預約/其他工具 | TW+/G | 未標示 | 與CYBERBIZ的API快速串接擴充各種訊息通知、統計及自動化服務 | [0c1849ea](https://appmarket.cyberbiz.io/application/0c1849ea-f3df-4844-807f-992706723891) |

### Inferences
- 真正能「安裝」且與商店資料串接的只有 41 款 oauth，加上 2 款特殊型（Affiliates.One old_app、iChannels ec_plugin）。其餘 179 款是導流到夥伴的名片頁，CYBERBIZ 市集在這部分扮演的角色比較像夥伴目錄，而不是 Shopify 那種 App Store。
- 41 款 oauth 依功能分：ERP／進銷存 8（Bccsoft、CMT、數碼動量、鼎新 A1、鼎新 DSP-UAT、U3ERP、莫筆克、頭家懶人包）；LINE／會員／點數 9（Super 8、漸強、Omnichat、SOOCKER LINE OA、FLOW、Ocard、超級點數銀行、Macaca、OPENPOINT）；CDP／MA／EDM 5（AUTOMATION、Eagleeye CDP、OmniSegment、ORCA、飛信資訊）；店面轉換／推薦／UGC／影音 7（Zotabox、ChiChat、Optimize99、Tagnology、Livebuy、infFITS×2）；數據 3（GA4、DDKT、快客）；AI 客服 2（Raccoon、MantaGO）；多通路 2（CHANNEL BRIDGE、露天導購）；其他各 1（Meta Ads、ChineseAN、FB直播小幫手、PackAge+、一起夢想）。

### Gaps
- 「種類」與「功能標籤」是人工判定，邊界案例（例如台北數位 SEO A+、dipp、awoo）可能有爭議。
- 54 款在描述中完全沒有價格或洽詢資訊（表中標「未標示」）。

## Q3. 統計：分類、oauth 與 referral、服務與軟體、計價模式、主要開發商

### Takeaway
222 筆中，**軟體／平台 108、服務 105、媒體／流量 9**，市集將近一半是服務 listing。**跨境商務 19 筆全部是服務**；商店設計 15 筆有 11 筆是服務；**會員互動 38 筆全部是軟體**，但其中 19 筆是 Feversocial 的模組。計價方面，**52% 只能洽詢或填表**（116 筆）；明列價格 32 筆（其中 19 筆是 Feversocial 共用的 NT$4,800 啟動費）；免費、免費方案、試用合計 15 筆；成效計費 5 筆。

### Cited Findings
- **type 與種類交叉**：oauth 41 全是軟體；referral 179 筆 ＝ 服務 105＋軟體 65（含 Feversocial 19）＋媒體 9；old_app 1、ec_plugin 1 都是軟體 — [applications 清單](https://api-appstore.cyberbiz.io/api/applications?per_page=100&page=1)
- **各分類（位置數）與 type、種類**：

| 分類 | App 數 | oauth/referral | 軟體/服務/媒體 |
|---|---|---|---|
| 行銷導流 marketing | 61 | 7 / 53（+old_app 1） | 26 / 30 / 5 |
| 會員互動 customer_engagement | 38 | 13 / 25 | 38 / 0 / 0 |
| 跨境商務 global_commerce | 19 | 0 / 19 | 0 / 19 / 0 |
| 商店設計 store_design | 15 | 2 / 13 | 4 / 11 / 0 |
| 數據整合 data_integration | 13 | 5 / 8 | 10 / 3 / 0 |
| 商店營運 operations | 10 | 7 / 3 | 7 / 3 / 0 |
| 無分類 | 71 | 9 / 61（+ec_plugin 1） | 27 / 40 / 4 |

  來源：[categories/{slot}/applications](https://api-appstore.cyberbiz.io/api/categories/global_commerce/applications)
- **功能標籤分布**（本研究判定）：廣告投放／受眾 31、LINE 經營／會員 CRM 20、數據分析／報表 20、互動遊戲／活動 19、代營運／顧問／教育 18、推薦／聯盟／網紅 18、SEO／內容 17、設計／攝影／網站製作 15、跨境／海外 14、ERP／進銷存／訂單 8、CDP／行銷自動化／EDM 7、UGC／影音／直播 7、預約／其他工具 6、AI 推薦／導購／搜尋 5、AI 客服／對話 4、會員點數／忠誠度 4、彈窗／轉換工具 3、法律／智財 3、多通路／導購平台 2、物流／包裝 1 — 見 Q2 表格
- **計價模式**（從描述原文擷取，每筆只歸一類）：洽詢／申請 116；未標示 54；明列價格 32；免費試用 7；免費 4（CHANNEL BRIDGE「目前可免費使用；未來可能依功能提供收費方案」、一起夢想「完全免費」、Welly SEO 健檢、DDKT「免費安裝」）；免費方案 4（Zotabox「免費安裝…無需信用卡」、MantaGO「免費入門方案和輕量級訂閱方案」、SimplyBook.me、Vivipic）；成效計費 5（ChiChat「成果報酬制」、Zeals「零導入費…100%成果報酬型」、ChineseAN、iChannels、最準行銷「有瀏覽才計費」）。服務類 105 筆中有 74 筆只能洽詢 — 見 Q2 表格各 App URL
- **明列價格的 13 筆非 Feversocial 項目**：
  - Omnichat 全通路會員模組：「12/31 前啟用，即享限時優惠價 30,000（原價 50,000）」 — [Omnichat](https://appmarket.cyberbiz.io/application/b720cc0f-6821-492d-8e39-7716706d4457)
  - 漸強實驗室：「限時優惠價 3,000！（原價 6,000）」 — [漸強](https://appmarket.cyberbiz.io/application/a8a8583c-a842-471f-b8df-ebd1fd6aa4f1)
  - 12CM LINE 圖文選單 Plus：「獨家優惠超值年費6萬」 — [12CM 圖文選單](https://appmarket.cyberbiz.io/application/b90d099b-049b-4d5d-b84b-2044dd159f8b)
  - PicSee Audience：「CYBERBIZ 優惠價：$12,000未稅（原價 $15,000）授權期間：3 個月」 — [PicSee](https://appmarket.cyberbiz.io/application/502b1a0e-1f11-40d0-82bc-2890f3e9684b)
  - awoo AI Marketing Platform 與 awoo SEO：「專案價月費只要 $22,000 元起」 — [awoo](https://appmarket.cyberbiz.io/application/9d4401f4-c7ef-4c2c-a6b1-5b643b47271c)
  - Bicome：「價格區間:2w-5w/月」 — [Bicome](https://appmarket.cyberbiz.io/application/589d8759-5c58-48a7-ae4c-1400cec6079b)
  - 露天導購：「訂閱費：600元/30日。優惠推廣期，訂閱只要0元。露天流量費 (CPC)：3元/次 露天導購費 (CPS)：訂單金額5%」 — [露天導購](https://appmarket.cyberbiz.io/application/288813dc-2798-491c-a552-0db2af3e2ed5)
  - 藍猴：「最低 NT$500 元即可小額購買連結型點數序號，每點 LINE POINTS 為 NT$1.3 元」 — [藍猴](https://appmarket.cyberbiz.io/application/7d93353c-87ac-4e83-88fd-64f19bf53414)
  - 台北數位 FB／Google／LINE 廣告：「Cyberbiz專屬服務費8折舉例：服務費20% x 8折=16%」 — [台北數位 FB 廣告](https://appmarket.cyberbiz.io/application/479b63ea-f75a-4f6e-9ca7-9c97b1f4c22e)
  - 欣新網 PowerAI：「服務費(AC)為廣告費用外含15%」 — [PowerAI](https://appmarket.cyberbiz.io/application/6c90fd49-8ba6-465d-93a2-069c47ef93fd)
- **試用條件的落差**：Optimize99 的 listing 寫「試用版七天」，官網 solution 頁寫「享 60天 免費試用」 — [Optimize99](https://appmarket.cyberbiz.io/application/c805bd3c-a437-47cd-a33b-ea21e523f5e9)；[solution/appmarket](https://www.cyberbiz.io/solution/appmarket/)
- **方案限制（shop_plans）**：216 筆是 TW+/G；3 筆只限台灣 plus 加企業版（CYBERBIZ-AUTOMATION、Affiliates.One old_app、iChannels）；2 筆是全部方案（GA4、Meta Ads）；1 筆再加 Global Pro（CHANNEL BRIDGE）。**沒有任何 App 開放給舊版非 plus 方案**（進階版、高手版、專業版等），除非標示 all — [applications 清單](https://api-appstore.cyberbiz.io/api/applications?per_page=100&page=1)
- **主要開發商（筆數）**：Feversocial 19、台北數位 10、圖靈數位 9、CYBERBIZ 8、Eagleeye（紅門互動）6、熊小麥 6、艾德普科技 6、TenMax/cacaFly Malaysia 5、12CM 4、Shark Tank 克剛 4、OneAD 4、Forward Creative（聿典設計）4。共 118 個開發商帳號 — [applications/{uuid} 詳情的 partner 欄位](https://api-appstore.cyberbiz.io/api/applications/0329ec8f-a38f-4591-b5a5-8f28582cfb88)
- **自製與代上架**：CYBERBIZ 自製 6、代上架第三方 3、第三方 213 — 見 Q2 表格
- **上一輪結論的更正**：
  - Affiliates.One 的開發者信箱是 upstartdna.com，不是 CYBERBIZ 自營，只是以 CYBERBIZ 帳號上架（old_app），另有一筆夥伴自己帳號的 referral。
  - OmniSegment 的開發商是 beBit TECH；Optimize99 是 Nineder；ChiChat 是 OneAI；Bccsoft 與 Macaca 是 Bccsoft（bethel.com.tw）；藍猴是 BlueMonkey；Rule Check 是「荒坂計畫」；DDKT 是 Groundhog MI。
  - 來源 — [Affiliates.One（old_app）](https://appmarket.cyberbiz.io/application/8ede06af-3093-4376-afa0-e5992070298f)；[Macaca](https://appmarket.cyberbiz.io/application/0329ec8f-a38f-4591-b5a5-8f28582cfb88)

### Inferences
- 市集的「款數」主要由三類撐起：代操服務商用一家多筆的方式上架（台北數位 10、圖靈數位 9、艾德普 6、熊小麥 6）、Feversocial 的 19 個模組，以及跨境顧問。真正有安裝與串接、可以拿來對比 Shopify App 的軟體約 43 款（41 oauth＋2 特殊型）。
- 52% 只能洽詢，加上沒有統一帳務，商家很難自助比價或購買。對新進的「自助式、明碼標價」SaaS 來說，這是差異化機會。
- shop_plans 顯示 App 安裝門檻是「plus 方案以上」，最低是專業版+（boss_plus），不一定要企業版。不過前端另有「部分應用程式僅支援有 API 的版本」的提示，可能還有 API 模組（11 選 2）的限制沒有反映在 shop_plans 欄位上。

### Gaps
- 價格欄是從文字擷取，可能漏掉以圖片呈現的價目表（carousels 是圖片，沒有分析）。

## Q4. 用全量資料重做 Shopify 類型缺口比對

### Takeaway
用 222 筆全量資料重看，上一輪判定為「沒有」的類別中，有幾項**改判為有供給**：**ERP／進銷存**（8 款 oauth）、**momo 同步**（數碼動量 ERP 串蝦皮與 MOMO）、**出貨單、揀貨、標籤列印**（數碼動量）、**Email／SMS**（飛信資訊、Benchmark、Omnisend 方案）、**B2B 訂單管理**（頭家懶人包「B2B 出貨單」，屬後台）、**毛利、帳款分析**（鼎新 A1、頭家懶人包、快客報表）、**會員點數**（Ocard、超級點數銀行、FLOW、12CM 等）。**仍然空白**的有：商品評論 App、組合包／數量折扣、願望清單、貨到通知、預購、商品選項客製化、軟體型頁面編輯器、翻譯與多幣別、訂閱制、顧客端訂單追蹤頁、退換貨入口、Cookie 同意、訂單防詐。

### Cited Findings
| Shopify 類型 | 全量 222 筆中的供給 | 與上一輪（56 筆）比較 |
|---|---|---|
| 商品評論／UGC | **沒有商品評論 App**。UGC 有 Tagnology（oauth，IG 內容牆、「版位自助嵌入」）、發燒互動｜圖片上傳。OpView、QSearch×3 是社群輿情監測，不是站內評論；The Pocket Company 是 AI 口碑文案 | 不變（評論仍空白） |
| Upsell／組合／數量折扣 | 沒有 bundle 或數量折扣 App。推薦式交叉銷售：ORCA（「商品搭售建議」＋商品頁「愛搭」推薦）、infFITS 智慧選物、OmniSegment 對話型 AI 推薦、Rosetta.AI、awoo AI、Zotabox「智能推薦輪播」 | 推薦類變多；組合包仍空白 |
| 贈品 | 發燒互動｜好禮自由選；GOSU 增粉／集章（獎勵） | 大致不變 |
| 彈窗／名單收集 | ChiChat（AI 離站彈窗）、Zotabox（「離站彈窗在訪客離開前攔截名單」）、Zeals（離站訪客偵測後開啟對話，referral） | 新增 Zeals |
| 倒數／急迫感／社會認同 | Zotabox（「倒數計時與促銷列製造緊迫感」「即時購買通知與社群口碑」）、Optimize99（「限時限量衝動外掛」） | 不變（已有） |
| 會員點數／推薦 | Ocard（「會員、點數與優惠券系統整合」）、超級點數銀行、FLOW 會員卡、Macaca、12CM 熟客成長方案（VIP 分級、數位套票）、GOSU、鬥智俱樂部點數商城、SOOCKER 好友推薦、AccuNix（MGM）、iChannels（MGM）、CYBERBIZ OPENPOINT（描述空白，推定為 7-11 OPENPOINT 點數串接） | **擴大**（上一輪只看到 SOOCKER 等少數） |
| 願望清單 | 無 | 不變（空白） |
| 貨到通知 | 無（平台原生有） | 不變 |
| 預購 | 無；只有 CMT 雲端進銷存提到「支援 CYBERBIZ 門市預購，貨到總倉配貨管理」 | 大致不變 |
| 聯盟／網紅 | Affiliates.One×2、iChannels、ChineseAN、Influenxio、Kolr、AnyTag、PreFluencer、AD POST×3、發案事務所部落客、捷盛醫友×2、好食課、Howdy／cacaFly 海外網紅 | **大幅擴大** |
| 客服聊天／機器人 | Raccoon AI、MantaGO、Alta-DI、AccuNix、Zeals、Super 8、漸強、Omnichat | 擴大（8 款） |
| Email／SMS／LINE | EDM／SMS：飛信資訊（oauth，「EDM、簡訊發送專業平台」）、Benchmark 滿客郵件、台北數位 Omnisend 方案、CYBERBIZ-AUTOMATION。LINE：12CM×4、SOOCKER LINE OA、台北數位 LINE OA HELPER／圖文選單、藍猴、JAG、GOSU | **Email／SMS 改判為有** |
| 頁面編輯器／Landing page | **沒有軟體型產品**，只有服務：熊小麥 Landing page、台北數位客製化活動網頁／抽獎活動網頁、MOFA、IVY MAISON、聿典、元素創意（修改頁首頁腳 HTML/CSS）、春先生（「客製外掛」）、電商工廠 | 軟體仍空白（服務有） |
| 商品選項／客製化 | 無 | 不變（空白） |
| 尺寸表／尺寸推薦 | 只有 infFITS AI 找尺寸 | 不變 |
| 站內搜尋／篩選 | 沒有專門的站內搜尋 App。awoo AI 宣稱可改善「站內搜尋」，OmniSegment 對話型推薦寫「消費者可以主動發起搜索」，都是 referral | 部分（間接） |
| SEO | 17 款：工具類有 Ranking AI SEO 工具、Ai文章機器人、台北數位 SEO A+、Eagleeye GA4+GSC 報表；其餘多為代操（Welly×2、JKL、戰國策、最準、將能、awoo SEO、BMG 跨境） | 擴大（多為服務） |
| 翻譯／多幣別 | 無軟體（BMG 跨境 SEO 中英是服務） | 不變（空白） |
| 訂閱制 | 無 | 不變（空白） |
| B2B／批發 | 頭家懶人包（oauth）：「B2B 出貨單：專為批發業者設計」「同時處理 B2C 和 B2B 訂單」，屬於後台 ERP，沒有前台批發價或批發入口；另有熊小麥網站開發提到 B2B2C 建置服務 | **部分改判**（後台有、前台無） |
| 配送日期／追蹤頁 | 沒有顧客端追蹤頁 App；莫筆克回傳「物流配編」；DPD／LINEX 跨境物流服務 | 不變 |
| 退換貨 | 無 | 不變（空白） |
| 發票／出貨單列印 | 數碼動量 ERP：「智慧揀貨系統…貨運標籤、出貨單、發票一併處理」；頭家懶人包「B2B 出貨單」；鼎新 A1 有電子發票模組 | **改判為有**（ERP 內含） |
| 庫存／ERP | 8 款 oauth：Bccsoft、CMT 雲端進銷存、數碼動量 ERP、鼎新 A1、鼎新 DSP-UAT、U3ERP、莫筆克、頭家懶人包 | **改判為有**（上一輪只看到 Bccsoft） |
| 蝦皮／momo 同步 | CHANNEL BRIDGE（蝦皮）；數碼動量 ERP：「多平台多賣場架構，串接蝦皮、MOMO及官網CYBERBIZ」；頭家懶人包（蝦皮）；鼎新 A1（「一鍵串接官網、拍賣」）；露天導購 | **momo 改判為有**（經由 ERP） |
| 會計／利潤分析 | 鼎新 A1：「對帳/沖帳、毛利分析、經營統計」；頭家懶人包：「應收應付帳款整理，應稅免稅毛利率」；快客：店家加廣告數據匯到 Looker Studio／Google Sheet | **部分改判**（ERP 或報表型，沒有 Shopify 式含廣告成本的利潤儀表板） |
| 表單 | 只有發燒互動｜問卷調查、登錄給獎 | 不變 |
| Cookie 同意 | 無 | 不變（空白） |
| 防詐 | 無訂單防詐；欣新網 PowerSecurity 是資安快篩服務，iChannels「系統防弊」是聯盟作弊監控 | 不變（空白） |
| AI 工具 | 30 款以上（AI 客服、AI 推薦、AI 廣告、AI SEO 文案、AI 製圖、Rule Check 文案合規、iStaging 3D） | 擴大 |
| 其他新發現 | 預約：SimplyBook.me、Mapsbooking（Google Maps 預訂＋LINE Pay）；群眾集資：MYFEEL；招募：104；電子發票捐贈：一起夢想；法律智財：律聯×3 | — |

- 上表各項原文出自各 App 詳情。主要引用：
  - 數碼動量 ERP — [數碼動量](https://appmarket.cyberbiz.io/application/530dc5e8-8b31-49d1-a0ec-6a762fbc5eac)
  - 頭家懶人包 — [頭家懶人包](https://appmarket.cyberbiz.io/application/06ffd952-6d6c-4c2d-af80-07763a36bf65)
  - 鼎新 A1 — [鼎新 A1](https://appmarket.cyberbiz.io/application/43565097-2b07-4e8e-a930-336e4757b11b)
  - Zotabox — [Zotabox](https://appmarket.cyberbiz.io/application/212e3976-c87d-4908-b1df-d32a2f693bd6)
  - 飛信資訊 — [飛信](https://appmarket.cyberbiz.io/application/40bebb9f-6344-4f50-a890-a9975b4fabc6)
  - Ocard — [Ocard](https://appmarket.cyberbiz.io/application/dd0951ff-c524-4979-8a94-fa230388ab63)
  - CMT — [CMT](https://appmarket.cyberbiz.io/application/16e62a5d-24b8-47d8-ba51-5f84b641bcc9)

### Inferences
- **確定的空白**（222 筆都沒有，部分平台原生也沒有）：願望清單、預購、商品客製選項、Cookie 同意、訂單防詐、軟體型 landing page／頁面編輯器、退換貨自助入口、訂閱客戶自助入口、顧客端品牌化追蹤頁、AI 翻譯、商品評論強化版（圖片評論、匯入、Q&A）、組合包與數量折扣（原生組合品要 11 選 2）。
- **ERP、進銷存、多通路不再是空白**，已有 8 家台灣 ERP 透過 oauth 串接，新進者難切入。
- **服務多、軟體少的類別**（SEO、頁面設計、跨境）表示商家需求存在，但目前靠人力服務滿足。把這些需求產品化成自助 SaaS（例如 AI landing page builder、SEO 自動化、跨境翻譯）是一條路線。

### Gaps
- 判斷是根據描述文字的關鍵字搜尋加人工判讀。carousel 圖片內容沒有分析，可能漏掉只寫在圖片裡的功能。

## Q5. 哪些 App 提到店面嵌入？需要什麼方案？（技術可行性）

### Takeaway
有 **10 款 oauth App** 明確描述會在店面前台出現元件或追蹤碼：Zotabox、infFITS 智慧選物、infFITS 找尺寸、Tagnology、Livebuy、ChiChat、Optimize99、ORCA（愛搭推薦）、GA4、Meta Ads。其中 Zotabox 和 infFITS 明寫「無需撰寫任何程式碼」或「不需要修改佈景主題或程式碼」。這 10 款的方案限制都是 TW+/G（GA4、Meta Ads 是全部方案），也就是**專業版+ 以上都能裝**。這呼應上一輪在夥伴後台 bundle 看到的 `js-event`／`theme-section` 店面注入機制。referral 型則多要求**商家自己貼碼**（SimplyBook.me 嵌入碼、AdChief 追蹤碼、OmniSegment 對話推薦的 GTM 埋碼、Affiliates.One 成效串接碼）。

### Cited Findings
**oauth 型（經 App Market 安裝後自動出現在前台）**
- Zotabox（store_design；方案 TW+/G）：「彈窗、促銷公告列、倒數計時器、社群口碑等 20+ 工具」「大多數商家在幾分鐘內即可上線，無需工程師，無需撰寫任何程式碼」 — [Zotabox](https://appmarket.cyberbiz.io/application/212e3976-c87d-4908-b1df-d32a2f693bd6)
- infFITS 智慧選物 AI（store_design；TW+/G）：「多元觸點：首頁、商品頁與全站浮動入口」「設定完成後，智慧選物入口就會出現在您的商店前台，不需要修改佈景主題或程式碼」 — [infFITS 智慧選物](https://appmarket.cyberbiz.io/application/28a2169a-7e92-45a8-b718-3c5e4f3e4cae)
- infFITS「AI找尺寸」（無分類；TW+/G）：「服務的呈現方式也可根據需求動態設定，讓版面更符合品牌風格特色」 — [infFITS 找尺寸](https://appmarket.cyberbiz.io/application/e730bc8a-d6a2-4aef-b9ca-654876a84171)
- Tagnology（marketing；TW+/G）：「新增『商品分類頁面』與『相關產品』版位自助嵌入功能」「全新推出『導購影音』與『靈感櫥窗』兩款『導購型』版位」 — [Tagnology](https://appmarket.cyberbiz.io/application/63765b6c-268a-4bb4-8ac2-735972f70216)
- Livebuy（customer_engagement；TW+/G）：「官網嵌入直播、短影片播放器」 — [Livebuy](https://appmarket.cyberbiz.io/application/ff76f230-0a59-44b5-9e67-00727e2c9e57)
- ChiChat（無分類；TW+/G）：「AI 彈窗攔截離站流量」，由 ChiChat 團隊負責「彈窗視覺設計」與「對話腳本撰寫」 — [ChiChat](https://appmarket.cyberbiz.io/application/1c754a45-a764-41a6-bd18-8cdaea73d602)
- Optimize99（data_integration；TW+/G）：「多版本AB實驗同時測試…商品頁面」「限時限量衝動外掛」 — [Optimize99](https://appmarket.cyberbiz.io/application/c805bd3c-a437-47cd-a33b-ea21e523f5e9)
- ORCA（data_integration；TW+/G）：「啟用後將在商品頁下方顯示推薦購買的商品」 — [ORCA](https://appmarket.cyberbiz.io/application/3de6f1a2-f2ba-46c6-bc23-39b4c9d2e186)
- CYBERBIZ Meta Ads（ALL）：「Pixel 追蹤碼自動安裝在網站上，轉換 API (CAPI) 自動整合」 — [Meta Ads](https://appmarket.cyberbiz.io/application/ab5e83ff-11e1-4e94-baaf-4a608ba481dd)
- Google Analytics 4（ALL）：在 App 設定頁貼上「評估 ID」，即可「透過 app 搜集網站的資料」 — [GA4](https://appmarket.cyberbiz.io/application/ce45a9e8-847d-4bed-8588-ad95a1a20a9a)

**referral 型（商家或服務商手動貼碼）**
- SimplyBook.me：「取得嵌入『預約套件』程式碼，複製並貼上至 CYBERBIZ 指定頁面即可」 — [SimplyBook.me](https://appmarket.cyberbiz.io/application/1e290f72-cfed-426a-8e57-0ff41f379102)
- AdChief：「第一步是埋入 AdChief 的追蹤碼」 — [AdChief](https://appmarket.cyberbiz.io/application/8bfd6a4a-74b0-4106-904c-4fbc7db5c58d)
- OmniSegment 對話型 AI 商品推薦：「僅需進行 GTM 埋碼與提供商品資料，約一週左右的串接流程」 — [OmniSegment 對話推薦](https://appmarket.cyberbiz.io/application/f63a7870-9745-4baa-81cf-f1799da4c8b9)
- Affiliates.One：申請條件包含「擁有技術能力實施成效串接碼」 — [Affiliates.One](https://appmarket.cyberbiz.io/application/8cef2edd-78fc-4812-a80e-ff046b9220bb)
- 元素創意：「協助商家修改HTML/CSS程式碼…專為拖拉版型開發的程式」 — [元素創意](https://appmarket.cyberbiz.io/application/aee2bb0b-49a9-431a-a14e-1aa678b0ce5c)

**方案**
- 上述 oauth 店面型 App 的 `shop_plans` 都是 `enterprise master_plus advance_plus boss_plus global_business global_advanced`，GA4 與 Meta Ads 是 `all` — [applications 清單](https://api-appstore.cyberbiz.io/api/applications?per_page=100&page=1)
- 夥伴後台 App 設定有 appType `other`／`js-event`／`theme-section`，後兩者要上傳 `.js` entrypoint — [partner settings chunk](https://appmarket.cyberbiz.io/_next/static/chunks/pages/partner/applications/settings/%5BappId%5D-b24279f981ea9e8e.js)（上一輪發現）

### Inferences
- 店面注入已有至少 7 家第三方、8 款 App 實際使用（彈窗、倒數、浮動按鈕、商品頁區塊、影音播放器、UGC 版位），**技術上可以做 Shopify 式的店面 widget App**。前提是成為技術夥伴、取得 oauth 型上架資格。
- 方案限制是 plus 以上（專業版+ 起），市場涵蓋所有現行付費方案。但舊版非 plus 方案的商家完全無法安裝，只能用 referral 加手動貼碼的方式（這需要可編輯程式碼的版本）。
- API 的 type 欄位只看得出 oauth，無法區分哪些 oauth App 用的是 `js-event` 或 `theme-section`。上表是依描述判斷。

### Gaps
- API 資料不含 appType 或 entrypoint 欄位，無法確認每款 App 實際用了哪一種注入方式。
- 「部分應用程式僅支援有 API 的版本」對應的是哪個欄位，資料中找不到。
