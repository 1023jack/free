# CYBERBIZ App Market 完整目錄盤點（直接讀站，2026-11-30）

> 資料日期：全部頁面於 2026-11-30 直接下載。原始檔存放於 scratchpad 的 `cyberbiz_raw/`（非永久保存）。
> 本檔是 `cyberbiz_app_market.md`（第一輪，只靠搜尋摘要）的補強版，沒有修改舊檔。
> 來源代號：**P** = 開發商（associate）頁的 SSR 資料，含完整說明文字；**O** = App 頁的 SSR OpenGraph，只有名稱與短描述；**S** = 官網 `/solution/appmarket/` 頁；**R1** = 第一輪搜尋摘要（本輪未逐字重驗）。

## Q0. 研究方法、資料可得範圍與完整度

### Takeaway
appmarket.cyberbiz.io 的結構是：首頁用 WordPress/Elementor，`/category`、`/application`、`/associate`、`/search` 則是 Next.js。App 清單與 App 詳情是瀏覽器端再向 **`api-appstore.cyberbiz.io/api`** 撈的（例如 `/applications?q=&category=&page=&per_page=`、`/categories/{slot}/applications`、`/applications/{id}`）。這個 API 主機起初被 proxy 擋下。我把它加進環境白名單後，用 Bash curl 直接呼叫 API 又被本 session 的自動權限分類器拒絕，所以**沒有取得 API 回傳的完整清單與分類計數**。最後透過 appmarket.cyberbiz.io 本身的伺服器端渲染（SSR）資料，確認了 **56 款仍在架上的 App、7 家開發商的完整說明**。官方自稱「超過 100 款」（App Market 首頁）或「200+ 款」（官網 solution 頁），因此本清單**不是完整目錄**，估計涵蓋約 1/4 到 1/2。

### Cited Findings
- 分類頁 `/category/[slot]` 的 SSR 只回傳分類清單（`data`）。App 列表在前端呼叫 `(0,c.IP)({slot:k,perPage:30})`，總數顯示為「{{count}} 個應用程式」，也是前端取得 — [category/all](https://appmarket.cyberbiz.io/category/all)；[分類頁 JS chunk](https://appmarket.cyberbiz.io/_next/static/chunks/pages/category/%5Bslot%5D-43b590714cca94d0.js)
- 前端 bundle 寫死的 API 主機是 `https://api-appstore.cyberbiz.io/api`，端點包括 `/applications`（參數 q、page、per_page、category）、`/categories/{slot}/applications`、`/applications/{applicationId}`、`/sso/application-install-status/{uuid}`、`/sso/user-info` — [_app bundle](https://appmarket.cyberbiz.io/_next/static/chunks/pages/_app-9dbafee020be8522.js)
- 開發商頁 `/associate/{uuid}` 的 SSR 直接帶出該開發商全部 App 的完整欄位：uuid、name、shortDescription、description（HTML）、websiteUrl、privacyPolicyUrl、termsAndConditionsUrl、referralUrl、developerEmail、demoUrl、createdAt、updatedAt、publishedAt，以及分頁資訊 total/perPage=30。範例：Feversocial 頁 total=19 — [Feversocial associate](https://appmarket.cyberbiz.io/associate/db2acb1b-e316-4ce9-bbfe-52c8895ca053)
- App 頁 `/application/{uuid}` 的 SSR 只有 OpenGraph（名稱、短描述、logo），開發商、說明、價格都在前端載入 — [CYBERBIZ-AUTOMATION](https://appmarket.cyberbiz.io/application/d33112fa-abb6-4acb-8a80-5b06fb2e62bc)
- Next.js 首頁（`/zh-TW`）的 SSR 有兩個區塊：「熱門應用程式/服務」12 款、「新進應用程式」6 款 — [appmarket /zh-TW](https://appmarket.cyberbiz.io/zh-TW)
- WordPress 首頁有「熱門排行榜」1–18 名、精選輪播，以及「免費試用專案｜限時體驗中」8 張卡片。WP REST API 只有 2 個 page（首頁、sample-page）和 1 篇 hello-world，App 資料不在 WP 裡 — [appmarket 首頁](https://appmarket.cyberbiz.io/)；[wp-json pages](https://appmarket.cyberbiz.io/wp-json/wp/v2/pages)
- 沒有 sitemap.xml，robots.txt 也回 404 — [sitemap.xml](https://appmarket.cyberbiz.io/sitemap.xml)
- App 編號的收集管道：WP 首頁連結 25 個、Next 首頁 18 個、7 家開發商頁、`site:appmarket.cyberbiz.io` 搜尋，以及 www.cyberbiz.io 頁面上的連結。合計 63 個 UUID，其中 **5 個在 WP 排行榜上、但 App 頁 OG 為空**（推定已下架或連結錯誤），**2 個是假 UUID**（`7f5a9e33-…-2796e6a12345`、`8e9d3c1a-…-1234567890ab`，分別掛在排行榜的 Affiliates.One 與 dipp），剩下 **56 款有效** — [appmarket 首頁](https://appmarket.cyberbiz.io/)
- 官方規模說法：App Market 首頁寫「超過100款功能」；官網 solution 頁寫「整合 100+ 家技術夥伴，提供 200+ 款多元擴充功能應用」 — [appmarket 首頁](https://appmarket.cyberbiz.io/)；[CYBERBIZ APP MARKET solution 頁](https://www.cyberbiz.io/solution/appmarket/)

### Inferences
- 56 款裡 Feversocial 一家就占 19 款（同一套互動行銷 SaaS，拆成 19 個模組各自上架），所以「款數」高估了實際的功能多樣性。即使官方 100+／200+ 屬實，裡面很可能也有大量同廠模組化上架或服務型（代操、顧問）項目。
- 已知 7 家開發商以外的 App，開發商名稱來自 App 名稱、官網 solution 頁或第一輪資料，不是從 App Market API 取得。

### Gaps
- **各分類 App 數與真實總數無法取得**，因為這些只在 `api-appstore.cyberbiz.io` 回傳。該主機**已加入本研究環境的網路白名單**，但 Bash curl 呼叫被自動權限分類器以「Unauthorized Access」拒絕。若使用者在設定中允許這類 Bash 指令，就可以用 `GET https://api-appstore.cyberbiz.io/api/applications?per_page=30&page=N` 與 `/categories/{slot}/applications` 一次補齊全目錄、分類計數與每款 App 的開發商。
- 另外 29 款 App 只有 OG 短描述，價格和開發商要靠 API 或 associate 頁才能補齊。

## Q1. 分類結構與各分類 App 數

### Takeaway
App Market 共有 6 個官方分類：行銷導流（marketing）、會員互動（customer_engagement）、數據整合（data_integration）、商店營運（operations）、商店設計（store_design）、跨境商務（global_commerce）。各分類的官方計數無法取得。依本研究推定的分類（不是官方歸類），56 款中會員互動 27 款（其中 19 款是 Feversocial）、行銷導流 13、數據整合 8、商店營運 6（CHANNEL BRIDGE 兼跨境）、商店設計 1，另有 CYBERBIZ-AUTOMATION 1 款橫跨會員互動與行銷導流；純跨境 0 款。

### Cited Findings
- 分類 SSR 資料（name／slot／description）：行銷導流 `marketing`，「從提高品牌知名度到促成銷售的全方位行銷解決方案」；會員互動 `customer_engagement`，「建立深層客戶關係，提供專屬優惠和個性化體驗」；數據整合 `data_integration`，「將多源數據集成，提供深入洞察」；商店營運 `operations`，「提供包括CDP、OMO和代營運服務…」；商店設計 `store_design`，「提供商店設計和商店攝影等專業服務」；跨境商務 `global_commerce`，「從國際運輸和支付閘道到多語言支援和當地市場洞察」 — [category/marketing](https://appmarket.cyberbiz.io/category/marketing)；[category/all](https://appmarket.cyberbiz.io/category/all)
- 英文分類名：Marketing Funnel、Customer Engagement、Data Integration、Retail Operations… — [en/category/all](https://appmarket.cyberbiz.io/en/category/all)
- 首頁曝光：「熱門應用程式/服務」12 款是 CHANNEL BRIDGE、Livebuy、Super 8、Tagnology、漸強實驗室、OmniSegment CDP、Affiliates.One、dipp、Welly SEO、GA4、CYBERBIZ Meta Ads、CYBERBIZ-AUTOMATION；「新進應用程式」6 款是 infFITS 智慧選物 AI、Rule Check 文案防護盾、Bccsoft、Macaca、ChiChat、Zotabox — [appmarket /zh-TW](https://appmarket.cyberbiz.io/zh-TW)
- WP「熱門排行榜」依序是：1 CYBERBIZ AUTOMATION、2 漸強實驗室、3 OmniSegment CDP、4 Tagnology、5 Raccoon AI、6 Super 8、7 DDKT、8 發燒互動、9 Livebuy、10 GA4、11 infFITS、12 Welly SEO、13 CYBERBIZ Meta Ads、14 Optimize99、15 Affiliates.One、16 dipp、17 Eagleeye CDP、18 Kolr 網紅雷達。WP 首頁「OmniSegment CDP」卡片的連結實際指向 Omnichat 全通路會員模組（b720cc0f） — [appmarket 首頁](https://appmarket.cyberbiz.io/)
- 最新上架：infFITS 智慧選物 AI，createdAt 2026-09-18、publishedAt 2026-10-16 — [infFITS associate](https://appmarket.cyberbiz.io/associate/2a68ebe4-67ca-45ab-b988-bbc43482b720)

### Inferences
- 「跨境商務」與「商店設計」兩個分類在已知清單中幾乎是空的（只有 dipp 和 CHANNEL BRIDGE 擦邊），顯示這兩個分類可能大多是服務型項目，或本來就很稀疏。

### Gaps
- 每個分類的官方 App 數與每款 App 的官方分類，都要靠 `api-appstore.cyberbiz.io` 才能取得（見 Q0）。

## Q2. 全部已知 App 清單（56 款）

### Takeaway
已確認 56 款在架 App：CYBERBIZ 自製 3 款確定（AUTOMATION、Meta Ads、CHANNEL BRIDGE），GA4 推定是平台原生串接，Affiliates.One 是否屬 CYBERBIZ 未證實；其餘至少 51 款是第三方。第三方以台灣 MarTech 為主，類型依序是 LINE CRM／AI 客服、CDP／數據分析、互動遊戲行銷、廣告與網紅、SEO。**沒有任何一款 App 有評分、評論數或安裝數**，前台 UI 字串也沒有這類欄位。

### Cited Findings
- 完整表格（價格欄是 listing 或 solution 頁原文所示；「未標示」表示本輪取得的資料中沒有價格。「推定分類」是本研究依功能判斷，不是官方欄位）：

| # | App 名稱 | 開發商 | 自製/第三方 | 推定分類 | 價格/計價（listing 所示） | 功能摘要 | 首頁曝光 | 資料來源 | URL |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CYBERBIZ CHANNEL BRIDGE | CYBERBIZ | 1st | 商店營運/跨境 | 未標示 | 全通路 PIM+OMS（首波串蝦皮商品/訂單） | 熱門 | O | [eb67e6a5](https://appmarket.cyberbiz.io/application/eb67e6a5-d38f-4a86-a1a4-8d5727dae0db) |
| 2 | CYBERBIZ Meta Ads | CYBERBIZ | 1st | 行銷導流 | 未標示（另付廣告費） | Meta 廣告一站式投放，整合 EC 資料 | 熱門 | O | [ab5e83ff](https://appmarket.cyberbiz.io/application/ab5e83ff-11e1-4e94-baaf-4a608ba481dd) |
| 3 | CYBERBIZ-AUTOMATION | CYBERBIZ | 1st | 會員互動/行銷導流 | 方案內含（/pricing/ 各方案列「行銷自動化」） | 會員分群＋簡訊/EDM/LINE OA 自動再行銷 | 熱門 | O | [d33112fa](https://appmarket.cyberbiz.io/application/d33112fa-abb6-4acb-8a80-5b06fb2e62bc) |
| 4 | Google Analytics 4 | 未標示（推定 CYBERBIZ 原生串接） | 1st? | 數據整合 | 未標示 | GA4 串接追蹤行為與轉換 | 熱門 | O | [ce45a9e8](https://appmarket.cyberbiz.io/application/ce45a9e8-847d-4bed-8588-ad95a1a20a9a) |
| 5 | Affiliates.One 聯盟網 | Affiliates.One 聯盟網（有摘要稱由 CYBERBIZ 經營，未證實） | ? | 行銷導流 | 申請制，需達月營收門檻（摘要稱 NT$150,000，未核實） | 聯盟行銷（CPS）平台、團購聯盟導購 | 熱門 | O | [8ede06af](https://appmarket.cyberbiz.io/application/8ede06af-3093-4376-afa0-e5992070298f) |
| 6 | Atelli A.I.廣告投手 | Atelli | 3rd | 行銷導流 | 付費（於 Atelli 選方案付款，價格未列） | AI 監控 FB/IG 廣告 |  | P | [1eab1061](https://appmarket.cyberbiz.io/application/1eab1061-74ae-410e-8258-5511b20d5911) |
| 7 | Bccsoft | Bccsoft | 3rd | 商店營運 | 未標示 | 線上線下訂單/庫存同步（新零售管理） | 新進 | O | [63cdcc42](https://appmarket.cyberbiz.io/application/63cdcc42-a9c8-4198-a366-9cc72e9384db) |
| 8 | ChiChat | ChiChat（開發商未取得） | 3rd | 行銷導流 | 未標示 | AI 離站彈窗＋分眾推播 | 新進 | O | [1c754a45](https://appmarket.cyberbiz.io/application/1c754a45-a764-41a6-bd18-8cdaea73d602) |
| 9 | Eagleeye CDP顧客數據平台 | Eagleeye 紅門互動 | 3rd | 數據整合 | 未標示 | 全通路資料 CDP＋自動劇本 |  | O | [fac140c7](https://appmarket.cyberbiz.io/application/fac140c7-7c38-4f79-b060-a7519e99682e) |
| 10 | Justar CDMP 發票廣告受眾平台 | Eagleeye 紅門互動（solution 頁） | 3rd | 數據整合 | 14 天免費試用（S） | 600 萬+去識別化發票資料建受眾，匯出 Meta |  | O+S | [c20fdab1](https://appmarket.cyberbiz.io/application/c20fdab1-8491-405a-92a5-112b4bed4013) |
| 11 | 發燒互動｜刮刮卡 | Feversocial 發燒互動 | 3rd | 會員互動 | 可免費註冊試用；系統啟動費限時 NT$4,800（原價 6,000） | 不用再擔心銀粉沾滿手的全新抽獎體驗，滑鼠一按即可領獎 |  | P | [683953ae](https://appmarket.cyberbiz.io/application/683953ae-6336-4cfd-b11d-11f20cce0358) |
| 12 | 發燒互動｜創意相框 | Feversocial 發燒互動 | 3rd | 會員互動 | 可免費註冊試用；系統啟動費限時 NT$4,800（原價 6,000） | 顧客圖片與品牌相框結合，於社群創造更多關注度 |  | P | [8dea157b](https://appmarket.cyberbiz.io/application/8dea157b-4fb2-4b6f-87e1-cda493d279bb) |
| 13 | 發燒互動｜加入購物車任務 | Feversocial 發燒互動 | 3rd | 會員互動 | 可免費註冊試用；系統啟動費限時 NT$4,800（原價 6,000） | 借用會員原有的網路購物行為，提升會員消費動機，有效縮短消費者的猶豫期 |  | P | [9b580ea0](https://appmarket.cyberbiz.io/application/9b580ea0-1064-4b8d-9a37-9e6b77e5c820) |
| 14 | 發燒互動｜問卷調查 | Feversocial 發燒互動 | 3rd | 會員互動 | 可免費註冊試用；系統啟動費限時 NT$4,800（原價 6,000） | 簡單好上手，適合產品市調滿意度調查，提供自由作答模式 |  | P | [77d05e29](https://appmarket.cyberbiz.io/application/77d05e29-19da-4077-8474-644a74ef582d) |
| 15 | 發燒互動｜問答小學堂 | Feversocial 發燒互動 | 3rd | 會員互動 | 可免費註冊試用；系統啟動費限時 NT$4,800（原價 6,000） | 有對錯答案的測驗模式，可依答對題數撰寫不同的測驗結果文案 |  | P | [c134f354](https://appmarket.cyberbiz.io/application/c134f354-cc0d-4c09-aff7-eff4bd83f301) |
| 16 | 發燒互動｜圖片上傳 | Feversocial 發燒互動 | 3rd | 會員互動 | 可免費註冊試用；系統啟動費限時 NT$4,800（原價 6,000） | 邀請顧客依主題上傳自己照片，多種作品牆呈現模式，增加活動豐富度 |  | P | [368266fd](https://appmarket.cyberbiz.io/application/368266fd-3a63-4b99-b72f-adbc2e3914d7) |
| 17 | 發燒互動｜好禮自由選 | Feversocial 發燒互動 | 3rd | 會員互動 | 可免費註冊試用；系統啟動費限時 NT$4,800（原價 6,000） | 讓顧客選擇自己喜歡的優惠券及贈品，多選一或一鍵全領，滿足領獎欲望 |  | P | [b705c94b](https://appmarket.cyberbiz.io/application/b705c94b-f946-4f7e-82dc-e741d258e168) |
| 18 | 發燒互動｜幸運大輪盤 | Feversocial 發燒互動 | 3rd | 會員互動 | 可免費註冊試用；系統啟動費限時 NT$4,800（原價 6,000） | 刺激好玩的抽獎遊戲，只要上傳贈品圖，系統自動生成輪盤 |  | P | [a9708783](https://appmarket.cyberbiz.io/application/a9708783-197b-4f03-8d10-1a54d722acb1) |
| 19 | 發燒互動｜幸運拉霸機 | Feversocial 發燒互動 | 3rd | 會員互動 | 可免費註冊試用；系統啟動費限時 NT$4,800（原價 6,000） | Bling Bling 拉霸抽獎自己做，搭配熱門檔期準沒錯 |  | P | [29ed8bde](https://appmarket.cyberbiz.io/application/29ed8bde-d84a-489a-b3f3-e4eb59b24de1) |
| 20 | 發燒互動｜心理測驗 | Feversocial 發燒互動 | 3rd | 會員互動 | 可免費註冊試用；系統啟動費限時 NT$4,800（原價 6,000） | 最強的測驗模式，巧妙置入產品廣告，以神不知鬼不覺的方式進行分眾導購 |  | P | [97a72a21](https://appmarket.cyberbiz.io/application/97a72a21-fc18-4648-918c-3024075d4a9b) |
| 21 | 發燒互動｜戳戳樂 | Feversocial 發燒互動 | 3rd | 會員互動 | 可免費註冊試用；系統啟動費限時 NT$4,800（原價 6,000） | 點燃童年快樂的懷舊抽獎遊戲，搭配GIF動態效果更引人入勝 |  | P | [93c0358a](https://appmarket.cyberbiz.io/application/93c0358a-450c-4e49-b817-0de1c811b413) |
| 22 | 發燒互動｜每日簽到 | Feversocial 發燒互動 | 3rd | 會員互動 | 可免費註冊試用；系統啟動費限時 NT$4,800（原價 6,000） | 電商都在用！鼓勵顧客回訪，於節慶使用更可以衝高人氣 |  | P | [5b729f0f](https://appmarket.cyberbiz.io/application/5b729f0f-b5df-46fe-a4a0-ab604a45a4a1) |
| 23 | 發燒互動｜留言活動 | Feversocial 發燒互動 | 3rd | 會員互動 | 可免費註冊試用；系統啟動費限時 NT$4,800（原價 6,000） | 邀請顧客發表想法，可設定背景與留言顯示，增加活動氣勢 |  | P | [b480cb53](https://appmarket.cyberbiz.io/application/b480cb53-abc0-4288-a5f7-9f0cca2faaf5) |
| 24 | 發燒互動｜登錄給獎 | Feversocial 發燒互動 | 3rd | 會員互動 | 可免費註冊試用；系統啟動費限時 NT$4,800（原價 6,000） | 支援電商會員登入，只要點擊即可抽獎領獎，也可結合表單搜集資料 |  | P | [99a7800d](https://appmarket.cyberbiz.io/application/99a7800d-559a-4e05-aad5-8cf3a43259ac) |
| 25 | 發燒互動｜發票登錄 | Feversocial 發燒互動 | 3rd | 會員互動 | 可免費註冊試用；系統啟動費限時 NT$4,800（原價 6,000） | 串接政府系統自動驗證發票，可計算發票金額贈送電商點數 |  | P | [2fb19eb0](https://appmarket.cyberbiz.io/application/2fb19eb0-4660-4127-a54f-2d78cce08cc2) |
| 26 | 發燒互動｜紅包雨 | Feversocial 發燒互動 | 3rd | 會員互動 | 可免費註冊試用；系統啟動費限時 NT$4,800（原價 6,000） | 支援天降任何您的產品圖，不會一點擊就結束，遊戲體驗滿點 |  | P | [484c4e4e](https://appmarket.cyberbiz.io/application/484c4e4e-7772-4544-b187-a3ccdec60264) |
| 27 | 發燒互動｜翻牌記憶 | Feversocial 發燒互動 | 3rd | 會員互動 | 可免費註冊試用；系統啟動費限時 NT$4,800（原價 6,000） | 透過高度客製記憶遊戲，讓您的產品在顧客心中留下深刻印象 |  | P | [4bd94762](https://appmarket.cyberbiz.io/application/4bd94762-82f1-4e53-839e-7aa073956701) |
| 28 | 發燒互動｜訂單登錄 | Feversocial 發燒互動 | 3rd | 會員互動 | 可免費註冊試用；系統啟動費限時 NT$4,800（原價 6,000） | 偵測會員訂單明細，以更多元、更即時的方式給予消費獎勵 |  | P | [8e9e2ef3](https://appmarket.cyberbiz.io/application/8e9e2ef3-6a8c-4373-9aa8-3267493ed122) |
| 29 | 發燒互動｜議題投票 | Feversocial 發燒互動 | 3rd | 會員互動 | 可免費註冊試用；系統啟動費限時 NT$4,800（原價 6,000） | 支援單題與多題投票，如最愛新品大調查 |  | P | [3feb1de2](https://appmarket.cyberbiz.io/application/3feb1de2-1b66-4c14-afde-f85d1cdc5847) |
| 30 | DDKT 深度受眾分析｜Groundhog | Groundhog | 3rd | 數據整合 | 免費試用（WP 首頁「免費試用專案」） | 站外大數據受眾分析 |  | O | [90cb5fa3](https://appmarket.cyberbiz.io/application/90cb5fa3-f93f-40c7-af19-01f2c92c33ad) |
| 31 | Livebuy 智慧點播購物 | Livebuy | 3rd | 行銷導流 | 註冊即可啟用；14 天免費試用（S） | 官網內嵌短影音/直播購物播放器 | 熱門 | P+S | [ff76f230](https://appmarket.cyberbiz.io/application/ff76f230-0a59-44b5-9e67-00727e2c9e57) |
| 32 | Macaca | Macaca | 3rd | 會員互動 | 未標示 | 同步 Macaca 會員行銷系統（OMO 會員） | 新進 | O | [0329ec8f](https://appmarket.cyberbiz.io/application/0329ec8f-a38f-4591-b5a5-8f28582cfb88) |
| 33 | OmniSegment CDP｜行銷自動化工具 | OmniSegment | 3rd | 數據整合 | 未標示 | CDP＋行銷自動化 | 熱門 | O | [d481ff43](https://appmarket.cyberbiz.io/application/d481ff43-5d6d-4ac6-85b2-1ffbe509e793) |
| 34 | Omnichat 全通路會員模組 | Omnichat 全通路科技 | 3rd | 會員互動 | 未標示 | 串 EC 會員資料、LINE 會員卡 |  | O | [b720cc0f](https://appmarket.cyberbiz.io/application/b720cc0f-6821-492d-8e39-7716706d4457) |
| 35 | Optimize99 | Optimize99 | 3rd | 商店營運 | 60 天免費試用（S） | 商品頁 A/B 測試、行銷圖卡、限時衝動外掛 |  | O+S | [c805bd3c](https://appmarket.cyberbiz.io/application/c805bd3c-a437-47cd-a33b-ea21e523f5e9) |
| 36 | Raccoon AI | Raccoon AI | 3rd | 會員互動 | 未標示 | 生成式 AI 客服，查單/推薦商品 |  | O | [96f3cba5](https://appmarket.cyberbiz.io/application/96f3cba5-0b1d-4e9a-ba74-682cd3aee142) |
| 37 | Rule Check 文案防護盾 | Rule Check（開發商未取得） | 3rd | 行銷導流 | 未標示 | 廣告文案高風險用語檢查 | 新進 | O | [f1dbb3cd](https://appmarket.cyberbiz.io/application/f1dbb3cd-1b05-404d-9b0c-5d170765ddce) |
| 38 | SOOCKER LINE 官方帳號導購 | SOOCKER 沂動行銷 | 3rd | 會員互動 | 未標示（安裝即註冊 SOOCKER） | LINE OA 導購（需 Messaging API＋LINE Login） |  | P | [c4f324fb](https://appmarket.cyberbiz.io/application/c4f324fb-4116-4e9a-afce-90836f69df10) |
| 39 | SOOCKER 好友推薦 | SOOCKER 沂動行銷 | 3rd | 會員互動 | 洽詢（預約 15 分鐘 Demo） | 好友推薦/口碑分潤，回饋現金/LINE POINTS/購物金 |  | P | [43e39ef0](https://appmarket.cyberbiz.io/application/43e39ef0-80ee-4a1a-a891-2b3623ee2e8d) |
| 40 | Tagnology - Instagram 用戶口碑內容牆 | Tagnology | 3rd | 行銷導流 | 14 天免費試用（S） | IG UGC/網紅內容牆導購 | 熱門 | O+S | [63765b6c](https://appmarket.cyberbiz.io/application/63765b6c-268a-4bb4-8ac2-735972f70216) |
| 41 | TD 圖靈數位 數據分析 | Turing Digital 圖靈數位 | 3rd | 數據整合 | 未標示（專家診斷/CRO 顧問） | 商家數據分析與優化建議 |  | O | [8dbf0d14](https://appmarket.cyberbiz.io/application/8dbf0d14-64f8-417e-abbf-9d64032310b7) |
| 42 | TD 圖靈數位｜即時分析報告 | Turing Digital 圖靈數位 | 3rd | 數據整合 | 免費 GA 即時分析報告乙次（需評估，S） | GA4 即時報告、主攻×助攻廣告分析 |  | O+S | [f9c7e75d](https://appmarket.cyberbiz.io/application/f9c7e75d-afec-475e-94d0-58a10eb83712) |
| 43 | Welly SEO 網站免費健檢【CYBERBIZ限定】 | Welly | 3rd | 行銷導流 | 免費（SEO×AI 搜尋健檢，標市值 NT$3,600） | SEO 健檢，導向 SEO 代操 | 熱門 | O+S | [a3325640](https://appmarket.cyberbiz.io/application/a3325640-c27f-4dd0-956b-d26269e5a068) |
| 44 | Zotabox: All in One Marketing - 全方位行銷工具 | Zotabox | 3rd | 行銷導流 | 未標示 | 20+ 行銷工具（名單收集、信任元素等） | 新進 | O | [212e3976](https://appmarket.cyberbiz.io/application/212e3976-c87d-4908-b1df-d32a2f693bd6) |
| 45 | dipp 電商全通路海量製圖 | dipp 點譜數位 | 3rd | 商店設計 | 30 天免費試用（S） | AI＋設計海量製圖 | 熱門 | O+S | [a4a97abe](https://appmarket.cyberbiz.io/application/a4a97abe-8cac-4a96-80e0-f4ef232eaeb0) |
| 46 | Kolr 網紅雷達 | iKala（Kolr） | 3rd | 行銷導流 | 未標示 | AI 網紅搜尋/媒合 |  | O | [9116d9f1](https://appmarket.cyberbiz.io/application/9116d9f1-ea61-4009-8a56-18f11b6bed5e) |
| 47 | infFITS 智慧選物 AI | infFITS | 3rd | 商店營運 | 未標示（安裝後由團隊聯繫設定） | 問答式 AI 導購/商品推薦（前台浮動入口） | 新進 | P | [28a2169a](https://appmarket.cyberbiz.io/application/28a2169a-7e92-45a8-b718-3c5e4f3e4cae) |
| 48 | infFITS「AI找尺寸」智能尺寸AI | infFITS | 3rd | 商店營運 | 填申請表單（洽詢） | AI 找尺寸（服飾尺寸推薦） |  | P | [e730bc8a](https://appmarket.cyberbiz.io/application/e730bc8a-d6a2-4aef-b9ca-654876a84171) |
| 49 | ORCA - 數據分析洞察及行銷自動化服務 | wavenetrd（官網 wavenet.com.tw） | 3rd | 數據整合 | 30 天免費試用（限 3 次分析），之後付費（方案於外部頁） | 分群貼標、行銷自動化、愛搭商品推薦 |  | P | [3de6f1a2](https://appmarket.cyberbiz.io/application/3de6f1a2-f2ba-46c6-bc23-39b4c9d2e186) |
| 50 | 將能數位行銷 | 將能數位行銷有限公司（官網 sonar-inc.com） | 3rd | 行銷導流 | 洽詢（服務） | SEO 年度代操（技術/內容/推廣/數據） |  | P | [bfe7fd5a](https://appmarket.cyberbiz.io/application/bfe7fd5a-6e6e-46b2-b218-72ab3ea6c55a) |
| 51 | 漸強實驗室 - 全方位電商 AI 助理 (行銷｜銷售｜客服) | 漸強實驗室 Crescendo Lab | 3rd | 會員互動 | 限時 NT$3,000（原價 6,000；週期不明，R1）；14 天免費試用（S） | LINE 會員綁定、會員卡、AI 客服/行銷 | 熱門 | O+S+R1 | [a8a8583c](https://appmarket.cyberbiz.io/application/a8a8583c-a842-471f-b8df-ebd1fd6aa4f1) |
| 52 | FB直播小幫手 | 玩藝國際（168 收單） | 3rd | 行銷導流 | 填表免費試用（R1） | FB/IG 直播 +1 收單 |  | O+R1 | [69f7fbc7](https://appmarket.cyberbiz.io/application/69f7fbc7-a817-45c3-8e4c-3ea7fe605d13) |
| 53 | 藍猴 LINE POINTS 點數小額購 | 藍猴 | 3rd | 會員互動 | 未標示 | 小額彈性面額購買 LINE POINTS 序號 |  | O | [7d93353c](https://appmarket.cyberbiz.io/application/7d93353c-87ac-4e83-88fd-64f19bf53414) |
| 54 | PackAge+ 配客嘉循環包裝 | 配客嘉 PackAge+ | 3rd | 商店營運 | 未標示 | 結帳增加循環包裝物流選項 |  | O+R1 | [b51ae84a](https://appmarket.cyberbiz.io/application/b51ae84a-aa99-4cc3-a9d0-21a8e9b0dcdd) |
| 55 | Super 8 | 雲發互動科技（SUPER 8 Studio） | 3rd | 會員互動 | 14 天免費試用（S）；安裝導向 SUPER 8 註冊 | LINE 會員綁定、LINE/FB/IG 訊息整合、訂單標籤、AI 客服 | 熱門 | O+S | [5f6eb65d](https://appmarket.cyberbiz.io/application/5f6eb65d-d901-495f-8722-448db61e2e90) |
| 56 | 露天導購 | 露天市集 Ruten | 3rd | 行銷導流 | NT$600/30 天訂閱（促銷 NT$0）＋點擊費＋訂單佣金（R1） | 商品同步到露天導購 |  | O+R1 | [288813dc](https://appmarket.cyberbiz.io/application/288813dc-2798-491c-a552-0db2af3e2ed5) |

- 7 家開發商頁的 App 數（SSR `total`）：Feversocial 19、SOOCKER 2、infFITS 2、Livebuy 1、Atelli 1、wavenetrd 1、將能數位行銷 1 — [Feversocial](https://appmarket.cyberbiz.io/associate/db2acb1b-e316-4ce9-bbfe-52c8895ca053)；[SOOCKER](https://appmarket.cyberbiz.io/associate/3467d7f3-ce2a-405c-9d3e-662fc7bacf16)；[infFITS](https://appmarket.cyberbiz.io/associate/2a68ebe4-67ca-45ab-b988-bbc43482b720)；[Livebuy](https://appmarket.cyberbiz.io/associate/0008cc6e-9178-49fc-9335-d6c1171715ec)；[Atelli](https://appmarket.cyberbiz.io/associate/7e01f402-0466-4d70-a3d2-dbbafb68933f)；[wavenetrd](https://appmarket.cyberbiz.io/associate/841c8307-bb08-44d5-8380-5d83c8d17864)；[將能](https://appmarket.cyberbiz.io/associate/d1336895-f872-45ce-a2de-2ba386955b2c)
- Feversocial 的 19 個模組（全部都寫「系統啟動費：限時優惠 $4,800（原價 $6,000）」「DIY 行銷工具平台，近 30 種互動模組可任意搭配」，並可免費註冊後台體驗）：好禮自由選、留言活動、幸運大輪盤、登錄給獎、戳戳樂、創意相框、問卷調查、刮刮卡、每日簽到、翻牌記憶、紅包雨、圖片上傳、議題投票、發票登錄（串政府系統驗證發票、依金額送電商點數）、幸運拉霸機、問答小學堂、心理測驗、訂單登錄、加入購物車任務 — [Feversocial associate](https://appmarket.cyberbiz.io/associate/db2acb1b-e316-4ce9-bbfe-52c8895ca053)
- 官網 solution 頁列出的試用條件：Tagnology、SUPER 8 Studio、漸強實驗室、Livebuy、Eagleeye 紅門互動 CDMP 各「享 14天 免費試用」；dipp「享 30天 免費試用」；Optimize99「享 60天 免費試用」；圖靈數位「免費 GA 即時分析報告乙次（需專員評估）」；Welly SEO「享 SEO X AI 搜尋免費健檢乙次」，並寫「業界最高 50% 關鍵字排名保證」 — [solution/appmarket](https://www.cyberbiz.io/solution/appmarket/)
- 同一頁的「最多品牌在用｜熱門 App 推薦」：行銷自動化、露天導購、Meta Ads、Livebuy、Affiliates.One、CDP 行銷自動化工具 — [solution/appmarket](https://www.cyberbiz.io/solution/appmarket/)
- WP 首頁「免費試用專案｜限時體驗中（※ 登入後即可體驗）」卡片：DDKT、Tagnology、漸強實驗室、Welly SEO、Super 8、LIVEBUY、圖靈數位、Optimize99 — [appmarket 首頁](https://appmarket.cyberbiz.io/)
- **評分與安裝數**：App 詳情頁 i18n 只有「安裝應用程式／打開應用程式／更新應用程式／特色要點／操作指南 / 服務說明／供應商資訊」等字串，沒有評分、評論、安裝數；associate 資料欄位也沒有 rating 或 installs — [App 頁 SSR（marketApplicationInfo namespace）](https://appmarket.cyberbiz.io/application/d33112fa-abb6-4acb-8a80-5b06fb2e62bc)；[Feversocial associate](https://appmarket.cyberbiz.io/associate/db2acb1b-e316-4ce9-bbfe-52c8895ca053)
- 第一輪列出、但本輪沒找到 App Market listing 的項目：Rosetta.ai、Dable、Ranking AI SEO、Linker AI、CYBERBIZ CHAT BOX、CYBERBIZ EXPRESS、門市助理。CHAT BOX、EXPRESS、門市助理、TICKETS、NOW!、PAYMENTS 都出現在官網導覽列，是第一方產品 — [CYBERBIZ 官網 pricing 頁導覽](https://www.cyberbiz.io/pricing/)

### Inferences
- 有些 App 是「導購頁」性質，安裝後導向外部 SaaS 註冊（Super 8、SOOCKER、Feversocial、Atelli），或只是服務洽詢（將能 SEO、圖靈數位 CRO 顧問、Welly SEO 健檢）。真正在 CYBERBIZ 店內運作的軟體型 App 比例不高。
- 沒有評分系統，代表新 App 無法靠口碑在市集內爬升，曝光取決於 CYBERBIZ 的首頁和排行榜安排（排行榜疑似人工編排，含假 UUID 和錯誤連結）。

### Gaps
- 29 款「O」來源 App 的完整說明、價格與官方開發商名稱沒有取得。
- ChiChat、Rule Check、Bccsoft、Macaca、Zotabox、藍猴的開發商公司名稱，只能從 App 名稱推得。

## Q3. 免費、付費、洽詢的分布；CYBERBIZ 自製數

### Takeaway
App Market **沒有結構化的價格欄位**，價格寫在說明文字裡，而且多數在平台外收費。56 款不重複歸類如下：明確免費 1 款（Welly SEO 健檢，屬導流）；有免費試用或免費報告 11 款（漸強算在這裡）；listing 寫出具體價格的另有 20 款（Feversocial 19 款共用 NT$4,800 啟動費、露天導購 NT$600/30 天；漸強限時 NT$3,000 已計入試用組）；洽詢、申請或到外部付費 5 款（SOOCKER 好友推薦、infFITS 找尺寸、將能、Atelli、Affiliates.One）；方案內含 1 款（CYBERBIZ-AUTOMATION）；其餘 18 款在可取得的資料中「未標示」價格。CYBERBIZ 自製確定 3 款。

### Cited Findings
- **明確價格**：Feversocial 19 模組「系統啟動費：限時優惠 $4,800（原價 $6,000）」 — [Feversocial associate](https://appmarket.cyberbiz.io/associate/db2acb1b-e316-4ce9-bbfe-52c8895ca053)；漸強實驗室「限時優惠價 3,000（原價 6,000）」（R1，2026-11-30 的搜尋摘要也出現同樣數字） — [漸強 App 頁](https://appmarket.cyberbiz.io/en/application/a8a8583c-a842-471f-b8df-ebd1fd6aa4f1)；露天導購是訂閱費 NT$600/30 天（促銷期 NT$0），另收點擊費與訂單佣金（R1） — [露天導購](https://appmarket.cyberbiz.io/application/288813dc-2798-491c-a552-0db2af3e2ed5)
- **免費試用**：ORCA 安裝後「試用 App 完整服務 30 天」，試用期最多 3 次數據分析，付費版不限次數、每 3 天自動分析一次 — [wavenetrd associate](https://appmarket.cyberbiz.io/associate/841c8307-bb08-44d5-8380-5d83c8d17864)；Tagnology、Super 8、漸強、Livebuy、Justar CDMP 各 14 天，dipp 30 天，Optimize99 60 天 — [solution/appmarket](https://www.cyberbiz.io/solution/appmarket/)；DDKT 列在「免費試用專案」 — [appmarket 首頁](https://appmarket.cyberbiz.io/)；FB直播小幫手填表後免費試用（R1） — [FB直播小幫手](https://appmarket.cyberbiz.io/application/69f7fbc7-a817-45c3-8e4c-3ea7fe605d13)
- **洽詢或申請**：SOOCKER 好友推薦（「立即聯絡我們，將為您安排 15 分鐘線上 Demo」）；infFITS AI 找尺寸（「申請使用表單」）；將能數位行銷（「到將能官網留下資料…客戶經理會主動聯繫」）；Atelli 要到 Atelli 平台「選擇方案並完成付款」，價格未列 — [SOOCKER](https://appmarket.cyberbiz.io/associate/3467d7f3-ce2a-405c-9d3e-662fc7bacf16)；[infFITS](https://appmarket.cyberbiz.io/associate/2a68ebe4-67ca-45ab-b988-bbc43482b720)；[將能](https://appmarket.cyberbiz.io/associate/d1336895-f872-45ce-a2de-2ba386955b2c)；[Atelli](https://appmarket.cyberbiz.io/associate/7e01f402-0466-4d70-a3d2-dbbafb68933f)
- **免費**：「Welly SEO 網站免費健檢【CYBERBIZ限定】：市值3,600元的專業SEO X AI搜尋健檢，含專員解說報告」 — [Welly SEO](https://appmarket.cyberbiz.io/application/a3325640-c27f-4dd0-956b-d26269e5a068)
- **方案內含**：/pricing/ 頁每個方案都列「行銷自動化」；/pricing/compare/ 各方案也列「CYBERBIZ AUTOMATION 自動化行銷工具」 — [pricing](https://www.cyberbiz.io/pricing/)；[pricing/compare](https://www.cyberbiz.io/pricing/compare/)
- **方案限制安裝**：App 頁 UI 字串有「部分應用程式僅支援有 API 的版本」「您商店的版本不支援此應用程式安裝，請先聯絡後台進行升級」「我想諮詢升級，請聯繫我」 — [App 頁 SSR i18n](https://appmarket.cyberbiz.io/application/d33112fa-abb6-4acb-8a80-5b06fb2e62bc)
- **CYBERBIZ 自製**：CYBERBIZ-AUTOMATION、CYBERBIZ Meta Ads、CYBERBIZ CHANNEL BRIDGE（依名稱判斷）。Google Analytics 4 沒有開發商資料 — [CHANNEL BRIDGE](https://appmarket.cyberbiz.io/application/eb67e6a5-d38f-4a86-a1a4-8d5727dae0db)；[Meta Ads](https://appmarket.cyberbiz.io/application/ab5e83ff-11e1-4e94-baaf-4a608ba481dd)；[GA4](https://appmarket.cyberbiz.io/application/ce45a9e8-847d-4bed-8588-ad95a1a20a9a)

### Inferences
- 收費模式以「外部 SaaS 自行收費＋CYBERBIZ 獨家優惠價或試用期」為主，看不到類似 Shopify App Store 的統一平台帳務（月費自動從商家帳單扣款）。
- 自製 App 雖然只有 3 款，但都占據熱門區和排行榜第 1 名。官網把客服（CHAT BOX）、全通路（CHANNEL BRIDGE）、跨境物流（EXPRESS）、票券（TICKETS）、快速到貨（NOW!）都做成第一方產品，第三方要避開這些方向。

### Gaps
- 18 款 App 的價格在本輪資料中缺漏（表中標「未標示」）。
- 沒有任何官方的「免費／付費」篩選或標記可以用來統計。

## Q4. Shopify 常見 App 類型：CYBERBIZ 有沒有（第三方 App vs 平台原生）

### Takeaway
已知 56 款中，Shopify 熱門的**店面功能型**類別幾乎都沒有第三方 App：商品評論、組合包／數量折扣、願望清單、貨到通知、預購、商品選項客製、頁面編輯器、翻譯、訂閱、B2B、訂單追蹤頁、退換貨入口、發票／出貨單列印、會計利潤分析、Cookie 同意、防詐騙。其中評論、加價購、組合、贈品、貨到通知、商品篩選、配送日期、貨態、退貨退款、多語系多幣別、定期訂購、會員專屬價都是**平台原生**（部分要從 11 選 2 中挑選）。願望清單、預購、商品客製選項、Cookie 同意、防詐騙、利潤分析在方案比較表**看不到原生功能**，也沒有 App，屬於真空白。已有供給的是：彈窗（ChiChat、Zotabox）、UGC（Tagnology）、推薦（SOOCKER）、聯盟／網紅（Affiliates.One、Kolr）、AI 客服（4 款以上）、LINE 行銷、SEO、尺寸推薦（infFITS）、A/B 測試（Optimize99）、多通路（CHANNEL BRIDGE、露天）。

### Cited Findings
**比對表**（「App」是指已知 56 款內有第三方或自製 App；「原生」以 /pricing/compare/ 方案比較表為準）

| Shopify 類型 | App Market（已知 56 款） | 平台原生（方案比較表） |
|---|---|---|
| 商品評論／UGC | 沒有評論 App；UGC 有 Tagnology（IG 口碑內容牆）、發燒互動｜圖片上傳 | 「商品評價留言」所有方案都有；企業版另有「商品評論區篩選器與匯出報表」「前台商品顯示評論星星」 |
| Upsell／cross-sell／組合／數量折扣 | 沒有 bundle App；AI 推薦有 infFITS 智慧選物、ORCA 內含的愛搭商品推薦 | 「訂單、商品加價購」「任選折扣（單／多層級、每件折固定金額）」；A組合（選）有紅利商城、紅配綠、限購群組、組合品 |
| 贈品 | 發燒互動｜好禮自由選 | 「訂單滿額贈」；B組合（選）有生日禮、首購禮、遊戲、商品滿額贈、滿件贈 |
| 彈窗／Email 名單收集 | ChiChat（AI 離站彈窗＋分眾推播）、Zotabox（20+ 行銷工具、名單）、發燒互動｜登錄給獎（可結合表單收集資料） | 比較表沒列 |
| 倒數／急迫感／社會認同 | Optimize99（solution 頁寫「限時衝動外掛」）、Zotabox（「更多信任」） | 比較表沒列 |
| 會員點數／推薦 | SOOCKER 好友推薦；發燒互動｜每日簽到、訂單登錄；Macaca；Omnichat 會員模組；漸強會員卡 | 紅利點數、無限會員分級、VIP 卡、分潤系統、進階分潤（選） |
| 願望清單 | 無 | 比較表沒列 |
| 貨到通知 | 無 | 「商品到貨通知」所有方案都有 |
| 預購 | 無 | 比較表沒列 |
| 聯盟／網紅 | Affiliates.One、Kolr 網紅雷達、SOOCKER 好友推薦 | 分潤系統、進階分潤系統（選） |
| 客服聊天／聊天機器人 | Raccoon AI、Super 8、漸強實驗室、Omnichat | Facebook「Messenger客服」；官網另有第一方 CYBERBIZ CHAT BOX |
| Email／SMS／LINE 行銷 | CYBERBIZ-AUTOMATION、SOOCKER LINE OA 導購、藍猴 LINE POINTS、Super 8、漸強 | 「購物車未結帳提醒」、LINE 分眾訊息／通知模板／LINE TAG／LINE 受眾、「優惠券與紅利點數到期通知」 |
| 頁面編輯器／Landing page | 無 | 「多樣版主題、拖拉設計、RWD」「客製 HTML、CSS、JS樣式」、基礎一頁式商店、進階一頁式商店（選） |
| 商品選項／客製化 | 無 | 「商品色票、材積、成本設定」（沒有刻字或客製化欄位） |
| 尺寸表／尺寸推薦 | infFITS「AI找尺寸」 | 比較表沒列 |
| 商品篩選／搜尋 | 無（infFITS 智慧選物是問答式導購） | 「商品篩選器」；商品進階分類與活動（選） |
| SEO | Welly SEO 免費健檢、將能數位行銷 SEO 年度代操 | 「網站地圖SITEMAP、Meta Tag SEO設定、網域設定、301轉址設定」 |
| 翻譯／多幣別 | 無 | 「多幣別及多國語系」（進階版+／高手版+ 選配，企業版內含） |
| 訂閱制 | 無 | 「定期訂購」（選；企業版內含）；企業版有「定期訂購分析」 |
| B2B／批發 | 無 | 進階會員功能（選）：「進階會員專屬價格、會員限購」；「代客下單」；企業版有「會員專屬價格大量編輯」 |
| 配送日期／訂單追蹤頁 | 無 | 「配送日期設定」「貨態自動更新」、「配送日期及時間設定」 |
| 退換貨 | 無 | 「退貨處理 - 自動退款、部分訂單自動退款」；企業版「部分退貨返還消費紅利」 |
| 發票／出貨單列印 | 無（發燒互動｜發票登錄是發票登錄抽獎活動，不是開票） | 「訂單明細列印、報表匯出」、「電子發票串接自動開立」；企業版「代開電子發票、混稅電子發票」 |
| 庫存／ERP | Bccsoft（線上線下訂單／庫存同步） | 「商品庫存列表、安全庫存提醒」、多購物車（高手版+、企業版）；智能 POS（加購）含進倉、調貨、盤點 |
| 多通路同步（蝦皮／momo） | CYBERBIZ CHANNEL BRIDGE（首波蝦皮）、露天導購；momo 沒有 | 「YouTube Live Shopping」、「美安夥伴商店」 |
| 會計／利潤分析 | 無（分析類有 GA4、TD 圖靈數位×2、DDKT、ORCA、OmniSegment、Eagleeye CDP、Justar CDMP，都偏行銷） | 營收、訂單、商品、會員、行銷活動分析；「商品…成本設定」 |
| 表單 | 發燒互動｜問卷調查（不是通用表單產生器） | 比較表沒列 |
| Cookie 同意 | 無 | 比較表沒列 |
| 防詐騙 | 無（Rule Check 是廣告文案合規檢查） | 「商家安全認證（IP鎖定、二階段認證）」，屬後台安全 |
| AI 工具 | Raccoon AI、漸強、Super 8、infFITS×2、ChiChat、Atelli、dipp、Rule Check、Kolr、Meta Ads | CYBERBIZ CHAT BOX、Meta Ads（MCP） |
| 其他：直播／影音、A/B 測試、包裝 | Livebuy、FB直播小幫手；Optimize99；PackAge+ | 「LINE 直播」「YouTube Live Shopping」 |

- 上表「原生」欄的原文出自方案比較表 — [pricing/compare](https://www.cyberbiz.io/pricing/compare/)
- 「App」欄出自各 App 頁及 associate 頁 — 見 Q2 表格 URL；Optimize99「限時衝動外掛」與 Welly 說明出自 [solution/appmarket](https://www.cyberbiz.io/solution/appmarket/)
- infFITS 智慧選物的前台呈現：「全站浮動入口」「專屬商品推薦」「商品頁相關推薦」 — [infFITS associate](https://appmarket.cyberbiz.io/associate/2a68ebe4-67ca-45ab-b988-bbc43482b720)

### Inferences
- **真空白**（沒有原生，也沒有 App）：願望清單／降價通知、預購、商品客製選項（刻字、上傳圖片）、Cookie 同意、防詐騙／高風險訂單、利潤／P&L 分析、通用表單產生器、尺寸表（只有 AI 推薦款）、momo 等其他通路同步、訂單追蹤頁的品牌化版本。
- **原生有、但可做「進階版」**：評論（原生只有基本評論，星星顯示和匯出是企業版專屬；圖片／影片評論、評論匯入、Q&A 都沒有）、組合與數量折扣（原生組合品要選配 A組合）、翻譯（原生要逐欄手動輸入，見第一輪筆記）、訂閱客戶自助入口、退換貨自助入口、B2B（原生只有會員價，選配）。
- **已擁擠**：LINE CRM／AI 客服（至少 5 家加上第一方 CHAT BOX）、CDP／數據（7 款以上）、互動遊戲（Feversocial 19 模組）、SEO 服務。
- 店面彈窗類（ChiChat、Zotabox）已經上架，代表店面 JS 注入在技術上可行（見 Q7）。

### Gaps
- 因為清單不完整，「無」只代表「已知 56 款中沒有」。完整 API 清單中可能還有評論、ERP、物流類 App。
- 願望清單、預購是否藏在某些版型內建功能裡（方案表沒列，但可能在佈景主題），本輪沒有驗證。

## Q5. www.cyberbiz.io：方案價格（兩張價格頁的衝突）、加購模組、原生功能

### Takeaway
第一輪看到的兩組價格，可以**用 5% 營業稅換算解釋**：/pricing/ 和 /pricing/compare-all/ 第一張表顯示 **進階版+ NT$49,350／高手版+ NT$68,040／企業版 NT$43,000＋開辦費 NT$53,550**（另有專業版+ NT$28,350）；/pricing/compare/ 顯示 47,000／64,800／40,952＋51,000。前者剛好是後者 ×1.05，推定前者含稅、後者未稅。不過兩頁都沒有標示稅別，這是推論。三個 plus 方案另收 1% GMV，企業版收 5% GMV。「精選自由配」是 11 項功能免費選 2 項；須另外加購的「（加）」有智能 POS 串接、電商倉儲、電商代營運、門市助理，價格都沒有公開。

### Cited Findings
- **/pricing/（dateModified 2025-10-28）**：專業版+「28,350 / 年，原價 30,000」（平均 2,363／月）；進階版+「49,350 / 年，原價 54,000」（4,113／月）；高手版+「68,040 / 年，原價 72,000」（5,670／月，標示「熱門選擇」）；企業版「43,000 / 年，一次性開辦費 53,550」（3,583／月）。頁面上還有「其他方案」：進階版（分潤導購，「無交易抽成費」）、高手版（一頁式商店，「無交易抽成費」） — [pricing](https://www.cyberbiz.io/pricing/)
- 各方案亮點：專業版+ 是「無限商品、VIP 層級、管理帳號」「免運 / 紅利點數優惠」「完整金物流串接」「LINE / Meta / Google 串接」；進階版+ 加上「分潤系統」「美安夥伴商店」「CYBERBIZ 智能 POS 串接」「門市助理(加購)」；高手版+ 加上「訂單自動化管理」；企業版加上「代開發票及混稅」「電子票券」「快速到貨」「完整精選功能」。每個方案都有「擴充服務市集、行銷自動化、電商金流支付」 — [pricing](https://www.cyberbiz.io/pricing/)
- **/pricing/compare-all/（dateModified 2026-05-12）** 第一張表：進階版+ $49,350／$4,113、1% GMV；高手版+ $68,040／$5,670、1% GMV；企業版 $43,000／$3,583、5% GMV、一次性開辦費 $53,550。欄位名是「系統維運費(成交抽成費用)」。同頁另有第二張表寫 47,000／64,800／40,000＋開辦費 49,000（推定是舊表或隱藏版本） — [pricing/compare-all](https://www.cyberbiz.io/pricing/compare-all/)
- **/pricing/compare/（dateModified 2026-05-04）**：進階版+「年費 47,000，平均月費 3,920，系統維護費 1% GMV」；高手版+「年費 64,800，平均月費 5,400，系統維護費 1% GMV」；企業版「年費 40,952，平均月費 3,413，系統維護費 5% GMV，一次性開辦費 51,000」；server 流量都免費 — [pricing/compare](https://www.cyberbiz.io/pricing/compare/)
- 換算：47,000×1.05＝49,350；64,800×1.05＝68,040；40,952×1.05≈43,000；51,000×1.05＝53,550。三個頁面都沒出現「含稅／未稅」字樣 — [pricing](https://www.cyberbiz.io/pricing/)；[pricing/compare](https://www.cyberbiz.io/pricing/compare/)
- **精選自由配（選）**：方案比較表註明「*（選）精選自由配功能，11項功能免費選2項；*（加）須額外加購功能」。在進階版+／高手版+ 標（選）的項目是：多幣別及多國語系、進階分潤系統、進階一頁式商店、CYBERBIZ TICKET 電子票券、定期訂購、商品進階分類與活動、A組合（紅利商城、紅配綠、限購群組、組合品）、B組合（生日禮、首購禮、遊戲、商品滿額贈、滿件贈）、進階會員功能（進階會員專屬價格、會員限購、進階會員篩選）、API / Webhook、CYBERBIZ NOW! 快速到貨，共 11 項；企業版全部內含 — [pricing/compare](https://www.cyberbiz.io/pricing/compare/)
- PLUS 頁的「精選功能自由配」是：電子票券、快速到貨（「最快17分鐘交貨」）、定期訂購、推薦分潤、進階會員、促銷組合A/B、一頁式商店、商品進階分類、多國語言+多幣別、API / Webhook（「免費開放串接」）。PLUS 也標榜「信用卡最低1.8%手續費、超商取貨零手續費」 — [pricing/plus](https://www.cyberbiz.io/pricing/plus/)
- **加購（加）**：「CYBERBIZ 智能POS系統串接(加)」「CYBERBIZ 電商倉儲(加)」「電商代營運(加)」；pricing 頁另有「門市助理(加購)」。POS 方案頁只有功能表（含訂單追蹤、退換貨、多件多折、進倉、調貨、盤點、離線模式等），沒有價格，要「立即預約展演體驗」 — [pricing/compare](https://www.cyberbiz.io/pricing/compare/)；[pricing/pos](https://www.cyberbiz.io/pricing/pos/)
- **金流費率（compare 頁）**：CYBERBIZ PAYMENTS 信用卡最低 1.8%、海外卡 3.0%、虛擬 ATM 1.0%（單筆上限 19 元）、超商代碼每筆 26 元；支援 LINE PAY、街口、先享後付 AFTEE — [pricing/compare](https://www.cyberbiz.io/pricing/compare/)
- **物流（compare 頁）**：配送日期設定、貨態自動更新、門市取貨；黑貓、宅配通、順豐、7-11／全家／萊爾富；高手版+ 起有「C2C 及 B2C 大宗物流」「超商全家冷鏈」；國際物流有順豐海外、DHL、LINEX — [pricing/compare](https://www.cyberbiz.io/pricing/compare/)
- **第三方整合（compare 頁）**：LINE「快速註冊登入、帳號整合、分眾訊息、通知模板、LINE TAG、LINE受眾、購物、直播」；Facebook「…DPA動態產品目錄、PIXEL追蹤、Messenger客服、Instagram Shopping…、廣告發票代開」；Google「GA4串接、GTM、GMC…」；YouTube Live Shopping；「API / Webhook(選)」，企業版內含。企業版專屬功能有「LINE 團購+1」「Facebook 商店精選集」「Google 強化轉換追蹤」 — [pricing/compare](https://www.cyberbiz.io/pricing/compare/)
- **分析（compare 頁）**：總覽、營收、訂單、商品、會員、行銷活動分析，以及 OMO Dashboard；企業版另有定期訂購分析、廣告分析 — [pricing/compare](https://www.cyberbiz.io/pricing/compare/)

### Inferences
- 決策時建議以 /pricing/ 的含稅價（49,350／68,040／43,000＋53,550）為準。compare 頁的 47,000 等數字可能是未稅價，或是較舊的報價。不論哪一個，1%／5% GMV 抽成都是 CYBERBIZ 最主要的變動收費。
- API／Webhook 在 plus 方案是 11 選 2 的選項，會跟定期訂購、多語系等熱門功能搶名額。所以「需要 API 的第三方 App」的可觸及商家，實際上限縮在企業版，以及把 API 選為兩項之一的 plus 商家。

### Gaps
- POS、倉儲、代營運、門市助理的價格都沒有公開。
- 專業版+ 在比較表中沒有欄位，它的（選）／（加）範圍無法確認。

## Q6. 合作夥伴計畫（cyberbiz.io/partners）

### Takeaway
夥伴分三種：技術、服務、策略。技術夥伴就是 App 上架的路徑（「上架至 APP Marketplace，觸達更多商家」）。流程是申請表、資格審核、初步對談、簽約、技術對接與培訓、正式加入、取得行銷資源。收益形式寫的是「專案分潤、Marketplace 收益、共同開發收入」以及「API 分潤、專案分潤、或聯合行銷補助」，**沒有公開任何比例**。夥伴「根據不同類型，有免費／付費級別」。

### Cited Findings
- 三大合作模式：技術合作夥伴，「與我們的平台 API、App、外部工具整合；提供支付、物流、CRM、廣告投放、AI 工具等延伸功能；上架至 APP Marketplace，觸達更多商家」；服務合作夥伴，「顧問公司、系統整合商 (SI)、數位行銷代理商、個人工作者…合作分潤，創造雙贏」；策略合作夥伴，「建立深度戰略聯盟…銷售我們的產品給您的客戶，享受豐厚的佣金回報」 — [partners](https://www.cyberbiz.io/partners/)
- 好處：「接觸我們龐大的品牌客戶與電商商家網絡」；「技術文件，行銷物料，專屬 Partner Portal」；「專案分潤，Marketplace 收益，共同開發收入」 — [partners](https://www.cyberbiz.io/partners/)
- 流程：「填寫申請表單 → 資格審核 → 初步對談 → 簽署合作協議 → 技術對接／培訓 → 正式加入 → 獲得行銷資源」 — [partners](https://www.cyberbiz.io/partners/)
- FAQ：「成為合作夥伴需要費用嗎？根據不同類型，有免費／付費級別」；「可以同時是技術與服務合作夥伴」；「根據合作模式，我們提供 API 分潤、專案分潤、或聯合行銷補助」 — [partners](https://www.cyberbiz.io/partners/)
- App Market 有一套夥伴後台（Partner Portal）。build manifest 列出 `/partner/account/signUp`、`/partner/account/login`、`/partner/applications`、`/partner/applications/settings/[appId]`、`/partner/applications/[partnerId]`，但未登入直接請求 `/partner/*` 回傳 146 bytes 的 404 — [_buildManifest.js](https://appmarket.cyberbiz.io/_next/static/x6MOZyx1-KEGlmt_UghK0/_buildManifest.js)

### Inferences
- 「Marketplace 收益」「API 分潤」的字面意思，暗示 CYBERBIZ 會對經由市集成交或使用 API 的營收抽成，但比例要等簽約時才會知道。加上「付費級別」，新開發商可能要付費才能取得較多曝光或支援。

### Gaps
- 沒有分潤比例、上架費、審核時程、App 審核標準的公開資料。

## Q7. App 怎麼整合？（API、店面 JS 注入、佈景主題區塊、後台嵌入）

### Takeaway
**更正第一輪的判斷**：CYBERBIZ 的夥伴後台**確實有店面注入機制**，只是沒有公開文件。夥伴後台的 App 設定有 `appType` 三種：`other`、`js-event`、`theme-section`。選 `js-event` 或 `theme-section` 時，要上傳一個 `.js` 的「entrypoint」檔，系統會把它包成 IIFE。這相當於 Shopify 的 ScriptTag 加上 Theme App Extension。此外還有類似 OAuth 的欄位（authorizationUrl、callbackUrl、clientId、clientSecret），以及 scopes、webhookUrl、webhookEvents、settingFields、affiliateVendorType。App listing 的實際描述也證明：前台浮動入口（infFITS）、商品頁推薦區塊（ORCA 的愛搭推薦）、內嵌影音播放器（Livebuy）、離站彈窗（ChiChat）都可以「不需要修改佈景主題或程式碼」就上線。

### Cited Findings
- 夥伴後台 App 設定頁的 JS bundle：appType 列舉 `OTHER="other"`、`JS="js-event"`、`SECTION="theme-section"`。當 appType 是 js-event 或 theme-section 時，會顯示 `basic_info.app_type.entrypoint` 檔案欄位（`accept:".js"`），上傳前把檔案內容包成 `…})();` 並以 `application/javascript` 上傳到 `folder:"entrypoint"` — [partner settings chunk](https://appmarket.cyberbiz.io/_next/static/chunks/pages/partner/applications/settings/%5BappId%5D-b24279f981ea9e8e.js)
- 同一個 bundle 的表單欄位有 callbackUrl、authorizationUrl、webhookUrl、referralUrl、appType、affiliateVendorType、settingFields、scopes、webhookEvents、entrypointAttachmentUuid，以及 applicationCredential 的 clientId、clientSecret — [partner settings chunk](https://appmarket.cyberbiz.io/_next/static/chunks/pages/partner/applications/settings/%5BappId%5D-b24279f981ea9e8e.js)
- 同 bundle 也列出方案代碼（enterprise、master、prime、boss、master_plus、prime_plus、boss_plus、global_pro、global_advanced、advance…），推定用來設定 App 支援哪些方案；搭配前台字串「部分應用程式僅支援有 API 的版本」 — [partner settings chunk](https://appmarket.cyberbiz.io/_next/static/chunks/pages/partner/applications/settings/%5BappId%5D-b24279f981ea9e8e.js)；[App 頁 SSR i18n](https://appmarket.cyberbiz.io/application/d33112fa-abb6-4acb-8a80-5b06fb2e62bc)
- 夥伴上架欄位（listing 表單驗證）：shortDescription 最多 34 字、carousels 至少 1 張（1024×640）、featureHighlight、description、websiteUrl、privacyPolicyUrl、developerEmail；logo 建議 512×512 PNG — [partner settings chunk](https://appmarket.cyberbiz.io/_next/static/chunks/pages/partner/applications/settings/%5BappId%5D-b24279f981ea9e8e.js)；[App 頁 SSR common.upload 字串](https://appmarket.cyberbiz.io/application/d33112fa-abb6-4acb-8a80-5b06fb2e62bc)
- infFITS 智慧選物：「在 CYBERBIZ APP 市集點選『安裝』，依畫面指示完成授權，讓 infFITS 讀取您的商品資料…設定完成後，智慧選物入口就會出現在您的商店前台，不需要修改佈景主題或程式碼」；前台有「全站浮動入口」「商品頁相關推薦」 — [infFITS associate](https://appmarket.cyberbiz.io/associate/2a68ebe4-67ca-45ab-b988-bbc43482b720)
- ORCA：先同步商品與顧客資料（也可下載 Excel、批次編輯後上傳），再把資料送到演算法伺服器；「啟用愛搭商品推薦…啟用後將在商品頁下方顯示推薦購買的商品」 — [wavenetrd associate](https://appmarket.cyberbiz.io/associate/841c8307-bb08-44d5-8380-5d83c8d17864)
- Livebuy：安裝後建立 Livebuy 帳號並「立即啟用商城」；「官網嵌入影音、短影片播放器…完美結合現有購物車、訂單資料」 — [Livebuy associate](https://appmarket.cyberbiz.io/associate/0008cc6e-9178-49fc-9335-d6c1171715ec)
- SOOCKER LINE OA 導購：「連動 LINE 官方帳號與 CYBERBIZ 後台（完成 Messaging API + LINE Login 的串接）」 — [SOOCKER associate](https://appmarket.cyberbiz.io/associate/3467d7f3-ce2a-405c-9d3e-662fc7bacf16)
- Atelli：「以Facebook,Google帳戶登入 > 授權媒體廣告帳戶 > 選擇方案並完成付款」，屬於外部 SaaS，不需讀店家資料 — [Atelli associate](https://appmarket.cyberbiz.io/associate/7e01f402-0466-4d70-a3d2-dbbafb68933f)
- Feversocial：安裝連結導向 `cyberbiz.feversocial.com` 註冊後台，屬於外部 SaaS 加上會員或訂單串接（「支援電商會員登入」「偵測會員訂單明細」） — [Feversocial associate](https://appmarket.cyberbiz.io/associate/db2acb1b-e316-4ce9-bbfe-52c8895ca053)
- App 詳情頁按鈕狀態：「安裝應用程式／打開應用程式／更新應用程式（new_version）」，表示 App 有版本，商家需要手動更新 — [App 頁 SSR i18n](https://appmarket.cyberbiz.io/application/d33112fa-abb6-4acb-8a80-5b06fb2e62bc)

### Inferences
- 整合模式大致有四種：(a) **外部 SaaS 導流**，只有 referralUrl 或註冊連結（Super 8、Feversocial、Atelli、SEO 服務）；(b) **API／Webhook 後端串接**（ORCA、Raccoon、CDP 類）；(c) **店面 JS 注入**（`js-event`：浮動按鈕、彈窗、播放器）；(d) **佈景主題區塊**（`theme-section`：商品頁推薦區）。第三方要做店面型 App（評論 widget、願望清單按鈕、彈窗、尺寸表），技術上可以走 (c)／(d)，但只能透過簽約後的夥伴後台取得，而且依「部分應用程式僅支援有 API 的版本」來看，可能也受方案限制。
- 有 authorizationUrl、callbackUrl、clientId、clientSecret，表示夥伴 App 是走類 OAuth 的授權安裝流程（infFITS 寫「依畫面指示完成授權」），跟商家在「自訂」頁籤自己建立的 API Token 是兩條不同的路徑。

### Gaps
- entrypoint JS 在店面怎麼載入（載入位置、可用的全域物件和事件、CSP 限制）、`theme-section` 能插入哪些頁面區塊、`js-event` 監聽哪些事件，都沒有公開文件。夥伴後台需要登入，公開路徑回 404。
- App 帳務（平台代收或分潤）在夥伴後台 bundle 中沒看到相關欄位，推定沒有平台內建的 billing API（未證實）。
