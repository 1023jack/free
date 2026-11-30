# CYBERBIZ App Market 與開發者平台盤點（截至 2026-11）

## Q1. appmarket.cyberbiz.io 有哪些分類、各分類多少 App？完整 App 清單（CYBERBIZ 自製 vs 第三方）

### Takeaway
CYBERBIZ APP MARKET 於 2023-10-18 由舊「APP STORE」升級而來，官方聲稱 100+ 技術夥伴、200+ 款工具（2025-10 說法為 120+ MarTech 夥伴、200+ 第三方工具）。但實際能找到的公開上架 App 不到 40 款，且以「行銷導流／會員互動（LINE CRM）／數據 CDP／AI 客服與廣告」為主。各分類的 App 數量無法取得。分類共 6 個主分類加 1 個 AI 主題區。CYBERBIZ 自製 App 集中在行銷自動化、Meta 廣告、客服、全通路、跨境物流、門市 OMO。

### 研究方法備註（哪種方法可用）
- 本 session 的網路白名單擋掉了 appmarket.cyberbiz.io、www.cyberbiz.io 和 web.archive.org。curl 被 proxy 回 403，WebFetch 回 ENOTFOUND，所以**沒辦法直接爬 App Market、官網方案頁或 help center 全文**。以下 App 清單全部來自 WebSearch（extended 模式）的 `site:appmarket.cyberbiz.io` 與關鍵字搜尋摘要，再對照新聞稿和夥伴部落格。要確認價格與完整清單，需要在網路設定中放行 `appmarket.cyberbiz.io`、`www.cyberbiz.io`、`help.cyberbiz.io` 後重爬，或由人工登入商家後台的「APP MARKET > 擴充服務市集」核對。
- API 細節的來源是 GitHub 上的社群 SDK（actinc/cyberbiz-sdk，2026-10 更新），透過 git clone 取得。repo 內附 OpenAPI 3.1 規格與 webhook 文件，作者聲明這些內容轉錄自 CYBERBIZ 官方 swagger／Notion 文件，並用實際 API 回應校正過。

### Cited Findings
**市集規模與定位**
- 2023-10-18 CYBERBIZ 舉辦記者會，把原 APP STORE 升級為「CYBERBIZ APP MARKET 擴充服務市集」，當時宣稱結合逾 70 家技術夥伴、近 200 款工具服務，現場有 22 家合作夥伴出席 — [NOWnews](https://www.nownews.com/news/6283116)；[CYBERBIZ 部落格](https://www.cyberbiz.io/blog/cyberbiz-app-market-%E6%93%B4%E5%85%85%E6%9C%8D%E5%8B%99%E5%B8%82%E9%9B%86/)；[時報資訊 2023-10-18](https://www.chinatimes.com/realtimenews/20231018003283-260410?chdtv=)
- 運作模式是 CYBERBIZ 先和夥伴完成系統串接，品牌主在後台點選即可「一鍵開通、立即啟用」，部分工具免費或打 8 折（2023 年資訊） — [商業周刊](https://www.businessweekly.com.tw/business/indep/1003807)；[時報資訊](https://www.chinatimes.com/realtimenews/20231018003283-260410?chdtv=)
- 2025-10 的說法是：「2023 年起攜手超過 120 家 MarTech 夥伴打造 CYBERBIZ APP MARKET，提供逾 200 款第三方服務工具」 — [工商時報 2025-10-17](https://www.ctee.com.tw/news/20251017701820-430502)
- App Market 首頁自述「集結超過 100 款優惠及免費的服務與應用程式」。官網 solution 頁則寫「整合 100+ 家技術夥伴，提供 200+ 款多元擴充功能應用」，兩邊數字不一致 — [appmarket.cyberbiz.io](https://appmarket.cyberbiz.io/)；[cyberbiz.io/solution/appmarket](https://www.cyberbiz.io/solution/appmarket/)

**分類（URL slug）**
- 主分類有：全部類別 `/category/all`、行銷導流 `/category/marketing`、會員互動、數據整合 `/category/data_integration`、商店營運、商店設計 `/category/store_design`、跨境商務。全部類別頁的描述是「行銷、會員互動、數據整合、商店營運、會員管理、商店設計」 — [全部類別](https://appmarket.cyberbiz.io/category/all)；[行銷導流](https://appmarket.cyberbiz.io/category/marketing)；[數據整合](https://appmarket.cyberbiz.io/category/data_integration)；[商店設計](https://appmarket.cyberbiz.io/category/store_design)
- 首頁另有「AI ✕ 電商」主題區，子題包含 AI 客服、廣告優化、CDP、行銷自動化、設計自動化、AI X SEO、素材生成。首頁也有「熱門排行榜」，列出的 App 包括 CYBERBIZ AUTOMATION、Raccoon AI 智能客服、Livebuy 智慧點播購物、CYBERBIZ Meta Ads、Eagleeye CDP、OmniSegment CDP（排行順序無法確認） — [appmarket.cyberbiz.io](https://appmarket.cyberbiz.io/)
- Help center 的「APP MARKET 總覽」用功能分組：行銷自動化（CYBERBIZ AUTOMATION）、訊息整合（CHAT BOX 訊息通）、全通路管理（全通路管理助手／CHANNEL BRIDGE）、門市銷售工具（門市助理）、開發整合與擴充（API 與 Webhook、CYBERBIZ EXPRESS 跨境物流、Meta Ads App） — [APP MARKET 總覽 - CYBERBIZ DOCS](https://help.cyberbiz.io/ec/app-market/)
- 開發商頁面的 URL 格式是 `/associate/{uuid}`，App 頁是 `/application/{uuid}`（另有英文版 `/en/application/...`），搜尋頁在 `/search` — [associate 範例](https://appmarket.cyberbiz.io/associate/841c8307-bb08-44d5-8380-5d83c8d17864)；[search](https://appmarket.cyberbiz.io/search)

**A. CYBERBIZ 自製（first-party）App／擴充服務**

| App | 功能 | 價格 | 來源 |
|---|---|---|---|
| CYBERBIZ-AUTOMATION（CYBERBIZ AUTOMATION） | 「CYB 商家專屬行銷自動化工具」，做會員分群後自動發送簡訊、EDM、LINE OA 訊息進行再行銷。在熱門排行榜上 | 頁面摘要未顯示價格 | [App 頁](https://appmarket.cyberbiz.io/application/d33112fa-abb6-4acb-8a80-5b06fb2e62bc)；[DOCS](https://help.cyberbiz.io/ec/app-market/) |
| CYBERBIZ Meta Ads（Meta Ads App） | 「一站式投放」。安裝前要先完成 Meta 商業擴充套件（FBE）、建立廣告帳號並儲值廣告金；入口在「第三方整合 > Facebook 整合」。2025-26 年版本加入 MCP 技術，整合 FB/IG 商品目錄、AI 受眾識別和廣告創意生成 | 未公開（另需支付廣告費） | [安裝 Meta Ads App](https://help.cyberbiz.io/ec/app-market/install-meta-ads-app/)；[工商時報 2025-10-18](https://www.ctee.com.tw/news/20251018700619-430503) |
| CYBERBIZ CHAT BOX 訊息通 | 2025-10 上線。把官網、LINE、Facebook（IG）訊息整合在單一介面，AI 學習品牌語境後自動生成回覆 | 未公開 | [工商時報 2025-10-17](https://www.ctee.com.tw/news/20251017701820-430502)；[INSIDE](https://www.inside.com.tw/article/39861-2025-cyberbiz) |
| CYBERBIZ CHANNEL BRIDGE（全通路管理助手） | 2025-10 上線。結合 PIM 與 OMS 的全通路助手，第一個整合對象是蝦皮：把蝦皮商品同步到 CYBERBIZ 官網，並做訂單整合 | 未公開 | [Shopee 整合 Step1](https://help.cyberbiz.io/ec/app-market/cyberbiz-channel-bridge/shopee-integration/step1-install-and-activate/)；[CYBERBIZ 部落格 2025 峰會](https://www.cyberbiz.io/blog/2025-retail-summit/) |
| CYBERBIZ EXPRESS | 2025-10 上線的跨境物流方案，結合旗下峰潮物流倉儲 | 未公開 | [工商時報 2025-10-17](https://www.ctee.com.tw/news/20251017701820-430502) |
| 門市助理（StorePal） | 實體門市用的 OMO 銷售工具，可調用官網會員資料。初始安裝由 CYBERBIZ 顧問協助 | 未公開 | [門市助理安裝與導入](https://help.cyberbiz.io/ec/app-market/storepal/install-and-setup-storepal/) |
| Affiliates.One 聯盟網 | 聯盟行銷（CPS）平台。搜尋摘要寫是由 CYBERBIZ 經營，但未獨立核實。申請條件是要有自營官網，且月電商營收達一定門檻 | 未公開 | [App 頁](https://appmarket.cyberbiz.io/application/8ede06af-3093-4376-afa0-e5992070298f) |
| 自訂應用程式（Custom App） | 不是上架 App，而是商家自己建立 API Token 和 Webhook 串接 ERP/CRM 的入口（見 Q4） | PLUS 方案的選配模組 | [API 與 Webhook 串接指南](https://help.cyberbiz.io/ec/app-market/api-and-webhook-integration-guide/) |

**B. 第三方 App（可找到的 App 頁或開發商頁）**

| App | 開發商 | 推測分類 | 功能 | 價格／試用 | 來源 |
|---|---|---|---|---|---|
| 露天導購 | 露天市集 Ruten | 行銷導流 | 把商店商品帶到露天市集導購 | 訂閱費 NT$600／30 天（促銷期 NT$0），另收每次點擊費與訂單佣金 | [App 頁](https://appmarket.cyberbiz.io/application/288813dc-2798-491c-a552-0db2af3e2ed5) |
| Super 8 | 雲發互動科技 | 會員互動 | LINE OA CRM：好友綁定電商會員、在 LINE OA 一鍵查訂單；客服對話時同步顯示會員資料；無程式碼聊天機器人（自動貼標、分派）；依品牌網站生成 AIGC 聊天機器人；整合 LINE/FB/IG/WhatsApp/官網訊息 | 14 天免費試用（安裝按鈕導向 SUPER 8 Studio 註冊頁，帳務在第三方端） | [App 頁](https://appmarket.cyberbiz.io/application/5f6eb65d-d901-495f-8722-448db61e2e90)；[Super 8 部落格](https://blog.no8.io/cyberbiz) |
| 漸強實驗室 - 全方位電商 AI 助理（行銷｜銷售｜客服） | 漸強實驗室 Crescendo Lab | 會員互動 | 用手機或 Email 把 CYBERBIZ 會員綁定到 LINE 聯絡人，讓會員在 LINE 查訂單、優惠券、會員卡。安裝後要填廠商提供的 Module Token；需開通 CYBERBIZ Plus | 頁面寫「限時優惠價 3,000（原價 6,000）」，計費週期不明，需聯繫專人 | [App 頁（EN）](https://appmarket.cyberbiz.io/en/application/a8a8583c-a842-471f-b8df-ebd1fd6aa4f1)；[漸強教學](https://crescendolab.zendesk.com/hc/zh-tw/articles/37530234546585) |
| Raccoon AI（智能客服） | Raccoon AI | 會員互動／AI 客服 | 生成式 AI 客服中台，集中 LINE、Messenger、IG、官網訊息；透過 API 串接 CYBERBIZ，可查訂單、推薦商品、查會員優惠券 | 未顯示 | [App 頁](https://appmarket.cyberbiz.io/application/96f3cba5-0b1d-4e9a-ba74-682cd3aee142) |
| Kolr 網紅雷達 | iKala | 行銷導流 | 網紅搜尋與成效分析，資料庫涵蓋 190+ 國、粉絲 1,000 以上的網紅 | 未顯示 | [App 頁](https://appmarket.cyberbiz.io/application/9116d9f1-ea61-4009-8a56-18f11b6bed5e) |
| FB直播小幫手 | 未標明 | 行銷導流／直播 | 在 CYBERBIZ 商店加上 FB、IG、TikTok 直播銷售（留言下單） | 填寫資料後可免費試用 | [App 頁](https://appmarket.cyberbiz.io/application/69f7fbc7-a817-45c3-8e4c-3ea7fe605d13) |
| Optimize99 | 未標明 | 商店營運 | 商品頁 A/B 測試 | 未顯示 | [App 頁](https://appmarket.cyberbiz.io/application/c805bd3c-a437-47cd-a33b-ea21e523f5e9) |
| DDKT 深度受眾分析｜Groundhog | Groundhog（Groundhog Technologies） | 數據整合 | 用站外瀏覽數據做受眾分析 | 在 App Market 安裝免費，之後綁定網域 | [App 頁](https://appmarket.cyberbiz.io/application/90cb5fa3-f93f-40c7-af19-01f2c92c33ad) |
| PackAge+ 配客嘉循環包裝 | 配客嘉 | 商店營運 | 啟用後結帳多一個「循環包裝」物流選項 | 未顯示 | [App 頁](https://appmarket.cyberbiz.io/application/b51ae84a-aa99-4cc3-a9d0-21a8e9b0dcdd)；[配客嘉安裝教學](https://www.package-plus.com/2024/04/cyberbiz-how-to-install-circular-package/) |
| Livebuy 智慧點播購物 | Livebuy | 行銷導流／影音 | 「新型態直播、影音開店必備」，可購物的短影音／點播，並能做 A/B Test 找出最佳商品組合。在熱門排行榜上 | 未顯示 | [App 頁](https://appmarket.cyberbiz.io/application/ff76f230-0a59-44b5-9e67-00727e2c9e57) |
| ORCA 數據分析與行銷自動化 | wavenetrd | 數據整合 | 做精準分群、貼標，搭配行銷自動化進行再行銷 | 未顯示 | [associate 頁](https://appmarket.cyberbiz.io/associate/841c8307-bb08-44d5-8380-5d83c8d17864) |
| Atelli A.I. 廣告投手 | Atelli | 行銷導流 | 用 AI 監控 FB/IG 廣告並開發潛在顧客 | 未顯示 | [Atelli 部落格](https://www.atelli.ai/blog/cyberbiz_app-matket/)；associate 頁（搜尋摘要） |
| infFITS AI 找尺寸 | infFITS | 商店營運 | 服飾電商的尺寸推薦 | 未顯示 | [CYBERBIZ 部落格](https://www.cyberbiz.io/blog/inffits/)；associate 頁（2 款 App） |
| infFITS 智慧選物 AI | infFITS | 商店營運 | AI 選物推薦 | 未顯示 | 同上 |
| 搜尋引擎(SEO)年度優化服務 | 將能數位行銷有限公司 | 行銷導流 | 年度 SEO 代操，屬於服務而非軟體 | 未顯示 | associate 頁（搜尋摘要） |
| SOOCKER 好友推薦 | SOOCKER（沂動行銷） | 會員互動 | 好友推薦（referral）機制 | 未顯示 | associate 頁（搜尋摘要）；[時報資訊](https://www.chinatimes.com/realtimenews/20231018003283-260410?chdtv=) |
| SOOCKER LINE 官方帳號導購 | SOOCKER（沂動行銷） | 會員互動 | 串接 CYBERBIZ 與品牌 LINE 官方帳號，用社群互動帶動銷售 | 未顯示 | 同上 |
| Eagleeye CDP | Eagleeye | 數據整合／行銷自動化 | CDP 與行銷自動化。在熱門排行榜上 | 未顯示 | [appmarket 首頁](https://appmarket.cyberbiz.io/) |
| OmniSegment CDP | OmniSegment | 數據整合／行銷自動化 | CDP 與行銷自動化 | 未顯示 | [appmarket 首頁](https://appmarket.cyberbiz.io/) |
| dipp 批量製圖 | dipp | 商店設計（設計自動化） | 批量產生商品／廣告圖 | 未顯示 | [appmarket 首頁](https://appmarket.cyberbiz.io/)（搜尋摘要） |
| Welly SEO（網站 SEO 優化） | Welly | 行銷導流（AI X SEO） | 網站 SEO 優化 | 未顯示 | [appmarket 首頁](https://appmarket.cyberbiz.io/)（搜尋摘要） |
| Ranking AI SEO | Digit Spark／Ranking 震豪網路 | 行銷導流 | AI SEO | 未顯示 | [Digit Spark 新聞](https://digitspark.co/news/digit-spark-%E5%85%A5%E9%A7%90%E3%80%88cyberbiz-app-market%E3%80%89%E5%B9%B3%E5%8F%B0%EF%BC%8C%E4%BF%83%E9%80%B2%E7%A7%91%E6%8A%80%E8%A1%8C%E9%8A%B7%E5%85%B1%E6%A6%AE%EF%BC%81/) |
| Linker AI（領客智能 AI 廣告投手） | Digit Spark | 行銷導流 | AI 廣告投放優化 | 未顯示 | 同上 |
| Rosetta.ai | Rosetta.ai | 商店營運 | AI 個人化商品推薦 | 未顯示 | [CYBERBIZ 部落格](https://www.cyberbiz.io/blog/rosetta-ai/)；[Rosetta.ai](https://rosetta.ai/zh-tw/blog/cyberbiz-rosettaai-partnership) |
| Omnichat | 全通路科技 | 會員互動 | 全通路社群整合（LINE/FB/IG/WhatsApp）加網站對話插件，可串會員資料。Omnichat 文件寫明 webhook 串接需要企業版或加購抽成方案，並由 CYBERBIZ 開通 webhook 權限 | 未顯示 | [Omnichat 文件](https://docs.omnichat.ai/features/tong-xun-qu-dao/di-san-fang-ying-yong/chuan-jie-cyberbiz) |
| Dable（原生廣告） | Dable | 行銷導流 | 原生廣告導流 | 未顯示 | [CYBERBIZ 部落格](https://www.cyberbiz.io/blog/dable/) |
| 紅門互動、發燒互動（App 名稱不明） | 紅門互動、發燒互動 | 會員互動 | 被列為會員經營 MarTech 夥伴 | 未顯示 | [商業周刊](https://www.businessweekly.com.tw/business/indep/1003676)；[紅門部落格](https://blog.reddoor.com.tw/cyberbiz-app-market/) |

- 2023 年記者會出席的夥伴（具體 App 名稱未確認）：12CM Taiwan 睿鼎數位、168直播 玩藝國際、AD POST 瑪樂愛迪科技、Affiliates.One、Omnichat 全通路科技、PIXNET 痞客邦、Ranking 震豪網路媒體、Shark Tank 克剛、SOOCKER 沂動行銷、Super8 雲發互動科技、Taipei Digital 台北數位集團、take! 拿拿科技行銷、Turing digital 圖靈數位等。另一份片段還列了 Atelli、beBit TECH、CMT、Crescendo Lab、Eagleeye、捷盛數位行銷、JS ADWAYS、Linker AI、Livebuy，但無法確認這些是否屬於同一份 22 家名單 — [NOWnews](https://www.nownews.com/news/6283116)；[CYBERBIZ 部落格](https://www.cyberbiz.io/blog/2024%E9%9B%B6%E5%94%AE%E6%9C%AA%E4%BE%86%E5%8B%A2/)
- App Market 以外，已知直接整合 CYBERBIZ 的第三方：TMS ERP（同步訂單與庫存） — [TMS ERP](https://www.tmserp.com.tw/introduction_27.aspx?Mtype=2)
- 安裝流程是：後台 APP MARKET > 擴充服務市集 > 點選 App >「安裝應用程式」> 勾選授權或隱私條款 >「確認安裝」，之後到「我的擴充服務」做設定 — [Shopee 整合 Step1](https://help.cyberbiz.io/ec/app-market/cyberbiz-channel-bridge/shopee-integration/step1-install-and-activate/)；[安裝 Meta Ads App](https://help.cyberbiz.io/ec/app-market/install-meta-ads-app/)

### Inferences
- 官方宣稱「200+ 款」，但公開可索引的 App 頁很少。許多「工具」可能只是夥伴服務的介紹頁或導流頁，例如 Super 8 的安裝按鈕直接導向自家註冊頁，SEO 項目是代操服務。所以真正「一鍵安裝、在 CYBERBIZ 後台內運作」的 App 數量很可能遠低於 200。
- 第三方 App 的組成是台灣 MarTech 業者（LINE CRM、CDP、AI 客服、廣告投手、網紅、直播）占絕大多數，以「導流、會員經營」為主。Shopify 上常見的店面功能型小工具（評論、彈窗、頁面編輯器、商品選項、願望清單、訂單追蹤頁等）幾乎沒看到。
- 評分和安裝數：所有搜尋摘要都沒有出現星等或安裝數。App Market 很可能沒有公開評分系統（未證實）。

### Gaps
- 各分類的確切 App 數量、完整 App 清單和每個 App 的價格都無法取得，原因是 appmarket.cyberbiz.io 在本 session 被網路白名單封鎖，搜尋引擎只索引到少數 App 頁。需放行網域後重爬 `/category/all`、`/search` 與各 `/associate/` 頁。
- 有沒有評分或安裝數欄位無法確認。
- Affiliates.One 是否確實由 CYBERBIZ 經營（第一方或第三方）未核實。
- FB直播小幫手、Optimize99 的開發商名稱未取得。

## Q2. 相較 Shopify，哪些類別在 CYBERBIZ App Market 偏薄或空白？

### Takeaway
在 Shopify 熱門類別中，CYBERBIZ App Market 只有 SEO（3–4 款，多為代操或 AI SEO）、分析／CDP（4–5 款）、聯盟／網紅（2–3 款）、轉推薦（1 款）算是有供給。商品評論、彈窗、頁面編輯器、B2B 批發、退貨入口、商品客製化、翻譯、利潤分析、訂單追蹤頁、願望清單，都**沒有找到任何第三方 App**。其中評論、加價購／組合、會員點數、定期購、貨到通知、多語系是**平台內建**，第三方切入要做「差異化加強版」；B2B、退貨入口、願望清單、頁面編輯器、利潤分析、彈窗進階版則屬於真正的空白。

### Cited Findings
- **商品評論**：沒找到第三方評論 App。平台內建「商品評論」，但要先向客服申請開通；可設定審核、隱藏部分姓名、reCAPTCHA，審核在「會員 > 商品待審核評論」。Webhook 有 `comment_bonus/create`（評論通過後發紅利點數） — [管理商品評論](https://www.cyberbiz.io/helpcenter/?p=7894)；[商品評論](https://www.cyberbiz.io/support/?p=30610)；[cyberbiz-sdk webhooks.md](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/webhooks.md)
- **Upsell／Bundles**：沒找到第三方 App。平台內建訂單／商品加價購、組合商品（指定組合、任選組合）、任選折扣群組。AI 推薦類有 Rosetta.ai、infFITS 智慧選物 — [加價購設定](https://www.cyberbiz.io/helpcenter/?p=1008)；[組合商品](https://www.cyberbiz.io/helpcenter/?p=8055)；[任選折扣](https://www.cyberbiz.io/helpcenter/?p=1072)；[CYBERBIZ 部落格 Rosetta.ai](https://www.cyberbiz.io/blog/rosetta-ai/)
- **Loyalty／Referral**：第三方有 SOOCKER 好友推薦，以及 Super 8、漸強、SOOCKER 的 LINE 會員卡和 CRM。平台內建會員分級（VIP groups/levels）、紅利點數、推薦人分潤（見 Q3） — [時報資訊](https://www.chinatimes.com/realtimenews/20231018003283-260410?chdtv=)；[推薦人分潤 DOCS](https://help.cyberbiz.io/ec/profit-sharing/referrer-profit-sharing/)
- **彈窗／Pop-ups**：沒找到第三方 App。搜尋摘要提到後台有「彈窗廣告設定」內建教學，但未取得原始頁面 URL（見 Gaps） — 無可引用 URL
- **頁面編輯器**：「商店設計」分類存在，但只找到 dipp 批量製圖（圖片，不是頁面）。API 有 `POST /v2/pages`（建立含 HTML 區塊的自訂頁面，scope `write_content`），可以作為頁面編輯器 App 的寫入管道 — [商店設計分類](https://appmarket.cyberbiz.io/category/store_design)；[cyberbiz-openapi-v2.yaml](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/cyberbiz-openapi-v2.yaml)
- **訂閱／定期購**：沒找到第三方 App。內建「定期定額／定期訂購」（每月或每週自動成單、自動收款），在 PLUS 方案是選配模組（11 選 2），企業版內建。限制是定期定額頁不能套用任何行銷活動或分潤（滿千送百、優惠券、紅利、任選折扣），任選組合品也不支援定期定額。API 有 `/v1/periodic_orders` — [定期定額：活動設定](https://www.cyberbiz.io/helpcenter/?p=7495)；[定期訂購活動頁 DOCS](https://help.cyberbiz.io/ec/marketing/other-tools/subscription-campaign-page/)；[定期訂購訂單管理](https://help.cyberbiz.io/ec/orders/subscription-orders/)
- **B2B／批發**：沒找到任何 App 或內建批發功能的資料（見 Gaps）
- **退貨**：沒找到第三方退貨入口 App。平台有顧客申請退貨（webhook `orders/request_return`、`orders/returned`、`orders/partial_return`），API 有 `/v1/orders/{id}/manual_return`、`/returns` — [cyberbiz-sdk webhooks.md](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/webhooks.md)
- **商品選項／客製化**：沒找到客製化或刻字類第三方 App。內建商品款式／選項（API `/v1/products/{id}/product_options`）。尺寸推薦有 infFITS AI 找尺寸 — [cyberbiz-openapi-v1.yaml](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/cyberbiz-openapi-v1.yaml)；[CYBERBIZ 部落格 infFITS](https://www.cyberbiz.io/blog/inffits/)
- **SEO**：有將能數位行銷（年度代操）、Welly SEO、Ranking AI SEO。API 可讀寫商品和部落格的 `seo_meta_tags`。第三方評論指出 CYBERBIZ 需要自行撰寫結構化資料 — [Digit Spark](https://digitspark.co/news/digit-spark-%E5%85%A5%E9%A7%90%E3%80%88cyberbiz-app-market%E3%80%89%E5%B9%B3%E5%8F%B0%EF%BC%8C%E4%BF%83%E9%80%B2%E7%A7%91%E6%8A%80%E8%A1%8C%E9%8A%B7%E5%85%B1%E6%A6%AE%EF%BC%81/)；[hostswp 評論](https://hostswp.com/cyberbiz-review-pros-cons/)
- **翻譯**：沒找到翻譯 App。內建多國語言與多幣別，但翻譯要在各模組（商品、行銷活動、選單）的編輯頁逐一手動輸入。第三方評論說語系只有中、英、日 — [設定前台多國語言與多幣別](https://help.cyberbiz.io/ec/website-management/setup-multi-language-and-multi-currency/)；[hostswp 評論](https://hostswp.com/cyberbiz-review-pros-cons/)
- **分析／利潤**：有 ORCA、Eagleeye CDP、OmniSegment CDP、DDKT（Groundhog）、Optimize99（A/B test），都是行銷或受眾分析。沒找到成本、利潤、P&L 類 App — 見 Q1 表格來源
- **訂單追蹤頁**：沒找到第三方 App。平台有超商、宅配貨態（黑貓、宅配通、綠界／EZShip 超商），自訂物流無法串貨態 — [電子發票：綠界](https://www.cyberbiz.io/helpcenter/?p=3274)
- **貨到通知**：內建（版型 3.47.0 以上；每位會員對同一商品只能收一次）。Webhook 有 `variants/out_of_stock` — [設定商品到貨通知](https://help.cyberbiz.io/ec/products/engagement/setup-back-in-stock-notifications/)
- **願望清單**：沒找到 App，也沒找到內建說明文件 — 搜尋未見
- **聯盟行銷**：有 Affiliates.One 聯盟網、Kolr 網紅雷達、露天導購，加上內建推薦人分潤和 affiliate vendor orders API — 見 Q1、Q3

### Inferences
- **最空白、且技術上可做的機會**（依 API 能力判斷）：
  1. 圖片／影音評論、評論匯入、Q&A：內建只有基本評論，而且需申請開通；API 文件沒看到評論讀寫端點，只有 `comment_bonus` webhook，可行性要再確認。
  2. 願望清單和降價通知：沒有內建，也沒有 App；`cart/add` webhook 與 `customer_cart_items` API 可以輔助。
  3. B2B 批發價和客戶分級價：可能可以用 VIP 等級搭配 vip_collections／variant_discount_collections 拼湊。
  4. 退貨／換貨入口：有 `orders/request_return` 事件和退貨 API。
  5. 利潤分析：訂單和商品 API 齊全。
  6. 頁面編輯器、SEO 結構化資料：可透過 `/v2/pages`、`seo_meta_tags` 寫入。
  7. 彈窗、Email 名單收集：店面腳本注入方式不明，風險最高。
- **內建已涵蓋、第三方空間有限**：加價購、組合、任選折扣、紅利、會員分級、推薦人分潤、定期購、貨到通知、多語系、電子發票、超商取貨、POS。第三方只能做「進階版」，例如定期購的客戶自助管理入口（因為內建定期購不能疊加行銷活動）、更多語系的 AI 翻譯。
- 最大的技術不確定性是：**CYBERBIZ 公開資料沒有類似 Shopify ScriptTag／Theme App Extension 的店面注入 API**（見 Q4）。純店面型 App（彈窗、評論 widget、願望清單按鈕）可能要請商家用「程式碼編輯」（只有高手版+／企業版完整開放）手動貼碼，或和 CYBERBIZ 談原生整合。

### Gaps
- 內建「彈窗廣告」功能的官方文件 URL 未取得；願望清單、B2B 批發是否內建也未確認。
- 公開資料中找不到商品評論的 API（讀取或寫入），所以評論 App 能否匯入或同步評論未知。

## Q3. CYBERBIZ 方案已內建哪些功能（第三方做了也沒意義）？

### Takeaway
CYBERBIZ 的內建功能很重：會員分級（VIP）、紅利點數、購物金（含 POS 儲值錢包）、各式優惠券（含贈品券）、推薦人分潤和 affiliate vendor、加價購、組合商品、任選折扣、定期定額、商品評論、貨到通知、多語系多幣別、LINE 登入／購物／直播串接、CYBERBIZ PAYMENTS、電子發票（綠界、星益欣、盟立）、超商取貨、智能 POS（OMO）、智慧倉儲、EDM／簡訊／LINE OA 推播、一頁式商店、行銷自動化（CYBERBIZ AUTOMATION）、AI 客服（CHAT BOX）。很多進階功能鎖在 PLUS（「11 選 2」選配模組）或企業版。

### Cited Findings
**方案與費用（2026）**
- 方案有專業版+、進階版+、高手版+、企業版，另有優惠專案 PLUS 版 — [CYBERBIZ 方案比較表](https://www.cyberbiz.io/pricing/compare/)；[PLUS 版](https://www.cyberbiz.io/pricing/plus/)
- 某第三方站寫明「2026-11-06 查核官方主方案頁」：專業版+ NT$28,350／年、進階版+ NT$49,350／年、高手版+ NT$68,040／年，企業版 NT$43,000／年另加一次性開辦費 NT$53,550。官方另一張比較頁列的是進階版+ NT$47,000、高手版+ NT$64,800、企業版 NT$40,952，系統維護費分別為 1%、1%、5% GMV，兩頁不一致（此段出自搜尋摘要，可能來自下列其中一個來源，原頁未直接讀取） — [site-now.app](https://site-now.app/cyberbiz-fee-vs-site-now/)；[SoftPick 2026 費用總覽](https://softpick.com.tw/guide/ecommerce-platform-pricing-2026)
- 專業版+、進階版+、高手版+ 收 1% GMV 系統服務費，企業版收 5% GMV — [SoftPick](https://softpick.com.tw/guide/ecommerce-platform-pricing-2026)；[工商時報 2026-03-30](https://www.ctee.com.tw/news/20260330701138-430502)
- 專業版+ 不能加購 POS；POS 從進階版+ 起可加購；多購物車和完整程式碼編輯主要在高手版+、企業版（第三方評測） — [hotels.com.tw 評測](https://hotels.com.tw/cyberbiz-review-guide/)
- PLUS 精選功能有進階會員、促銷組合、一頁式商店、商品進階分類、API／Webhook（官網寫「免費開放串接」）。PLUS 的「11 選 2」選配模組，已知包括 API 與 Webhook 串接服務、定期訂購、贈品券；企業版則內建 API／Webhook 與定期訂購 — [PLUS 版](https://www.cyberbiz.io/pricing/plus/)；[API 與 Webhook 串接指南](https://help.cyberbiz.io/ec/app-market/api-and-webhook-integration-guide/)；[贈品券規格](https://help.cyberbiz.io/ec/marketing/coupon/gift-coupon-spec/)

**會員與忠誠度**
- 會員分級：API 有 `/v1/vip_groups`、`vip_group_levels`、`vip_collections`（VIP 專屬商品群組），webhook 有 `customer_vip_level/update` — [cyberbiz-openapi-v1.yaml](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/cyberbiz-openapi-v1.yaml)
- 紅利點數：後台可查詢和增刪會員點數，點數在所有折扣之後才折抵 — [設定紅利點數](https://www.cyberbiz.io/support/?p=6103)
- 購物金與儲值：分潤回饋可以給「紅利購物金」；POS 儲值錢包有 API `/v2/pos_wallets/{customer_id}/balance`、`/transactions`（需 POS 儲值功能） — [推薦人分潤](https://help.cyberbiz.io/ec/profit-sharing/referrer-profit-sharing/)；[cyberbiz-openapi-v2.yaml](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/cyberbiz-openapi-v2.yaml)
- 推薦人分潤：可以為網紅、會員、員工建立分潤方案，設定抽成比例和消費者回饋；訂單「結案」時才計算；指定商品分潤只適用線上 EC 訂單，且只限 PLUS 與企業版（第三方說法） — [推薦人分潤 DOCS](https://help.cyberbiz.io/ec/profit-sharing/referrer-profit-sharing/)；[分潤設定](https://www.cyberbiz.io/helpcenter/?p=559)；[mo-studio 分潤比較](https://mo-studio.org/blog/profit-sharing-system-guide)
- 聯盟／供應商分潤：API `/v2/affiliate_vendor_orders`（scope `read_affiliates`），webhook `affiliate_vendor_orders/create|cancelled|closed` — [cyberbiz-sdk webhooks.md](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/webhooks.md)

**促銷**
- 優惠券、商店優惠券、POS 優惠券、折扣規則、免運券、贈品券、加價購、任選折扣、組合商品：API 有 `/v1/discounts`、`/v1/shop_coupons`、`/v1/pos_shop_coupons`、`/v1/add_buy_collections`、`/v1/variant_discount_collections` — [cyberbiz-openapi-v1.yaml](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/cyberbiz-openapi-v1.yaml)；[加價購](https://www.cyberbiz.io/helpcenter/?p=1008)；[任選折扣](https://www.cyberbiz.io/helpcenter/?p=1072)
- 定期定額（訂閱制）：見 Q2 — [定期定額](https://www.cyberbiz.io/helpcenter/?p=7495)

**LINE、社群、直播**
- 方案比較頁列有「LINE 購物串接」和「LINE 直播串接」 — [方案比較表](https://www.cyberbiz.io/pricing/compare/)；[完整比較表](https://www.cyberbiz.io/pricing/compare-all/)
- API `/shop` 回傳 LINE 登入（`login_enable`）、LIFF（`liff_id`、`liff_enable`）、LINE chat bot 設定，表示 LINE Login／LIFF／Messaging API 是平台原生能力；也有 PLUS 用戶的 LINE OA Messaging API 串接教學 — [cyberbiz-openapi-v2.yaml](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/cyberbiz-openapi-v2.yaml)；[PLUS 用戶 LINE OA 串接](https://www.cyberbiz.io/helpcenter/?p=5855)
- EDM、簡訊、LINE OA 群發：webhook 有 `send_edm_finish`、`send_sms_finish`、`send_line_oa_message_finish`（merchant webhooks） — [cyberbiz-sdk webhooks.md](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/webhooks.md)

**金流、發票、物流、OMO**
- CYBERBIZ PAYMENTS：官方方案頁有兩種費率版本，一版是信用卡最低 2.0%、海外卡 3.0%、虛擬 ATM 1.0%（單筆上限 19 元）、超商條碼每筆 26 元，另一版是信用卡最低 1.8% — [方案比較表](https://www.cyberbiz.io/pricing/compare/)；[完整比較表](https://www.cyberbiz.io/pricing/compare-all/)
- 電子發票：CYBERBIZ 發票都以電子發票開立，支援自動開立；可串綠界、星益欣；POS 要用盟立電子發票；企業版還有代開和混稅發票。API 有 `/v1/einvoices`、`/v1/offline_einvoices` — [發票相關資訊](https://www.cyberbiz.io/support/?p=2319)；[設定綠界電子發票](https://help.cyberbiz.io/ec/website-management/ecpay-invoice/)；[星益欣電子發票設定](https://help.cyberbiz.io/ec/website-management/wixtar-e-invoice-setup/)；[POS 開始使用](https://help.cyberbiz.io/pos/get-started/)
- 超商取貨（7-11、全家、萊爾富）、宅配（黑貓、宅配通）、超商物流單：API 有 `/v1/orders/{id}/fulfillments/cvs_shipping`、`/v2/orders/cvs_shipping_labels` — [方案比較表](https://www.cyberbiz.io/pricing/compare-all/)；[cyberbiz-openapi-v2.yaml](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/cyberbiz-openapi-v2.yaml)
- 智能 POS 和 OMO：POS 整合進銷存、會員、金物流，硬體包括發票機、掃碼槍、錢箱；開通 POS 前要完成盟立電子發票和 LINE Pay 掃碼設定。API 有 `pos_shops`、`branch_stores`、庫存單據（stock invoices／receipts／requisitions）、`inventory_sync_groups` — [POS 方案功能表](https://www.cyberbiz.io/pricing/pos/)；[POS 開始使用](https://help.cyberbiz.io/pos/get-started/)
- 智慧倉儲（WMS）要另外加購，官網沒有公開價格 — [hotels.com.tw 評測](https://hotels.com.tw/cyberbiz-review-guide/)

**其他店面功能**
- 商品評論（需申請開通）、貨到通知、多國語言與多幣別：見 Q2
- 電子票券：API `/v1/order_etickets`、`submit_redeem`；部落格與 SEO meta：`/v1/blogs`、`seo_meta_tags`；廣告平台商品 feed：`/v2/product_feeds`；智慧商品群組：`/v1/smart_collections` — [cyberbiz-openapi-v1.yaml](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/cyberbiz-openapi-v1.yaml)

### Inferences
- 以下功能做成一般版 App 意義不大，除非有明顯差異化：會員分級、紅利點數、優惠券、加價購、組合商品、任選折扣、推薦人分潤、定期購（基本版）、貨到通知、電子發票、超商物流、LINE 登入與 LIFF、POS／OMO、EDM／簡訊、Meta 廣告、AI 客服（CYBERBIZ 自己有 CHAT BOX，Super 8、漸強、Raccoon、Omnichat 也已經在競爭）。
- CYBERBIZ 2025–26 的方向是把熱門第三方類別做成第一方產品（CHAT BOX 客服、CHANNEL BRIDGE 全通路、EXPRESS 物流、Meta Ads AI），定位從「工具提供者」轉向「整合型生態樞紐」。第三方開發商要注意平台**自己下場**的風險。

### Gaps
- PLUS「11 選 2」的完整模組清單未取得，因為官網方案頁被封鎖。
- 內建彈窗、願望清單、B2B 批發價是否存在未確認。
- 各方案的精確功能矩陣（例如商品評論、多語系、分潤在哪些方案可用）需重爬 `/pricing/compare-all/`。

## Q4. 開發者平台：是否有公開 Open API／開發者文件？外部公司如何成為 App Market 夥伴？有哪些 API 與擴充點、分潤或上架費？

### Takeaway
CYBERBIZ **沒有 Shopify 那種公開、自助式的開發者入口網站**（查無 developer.cyberbiz.io 一類網站）。對外文件只有 help center 的「API 與 Webhook 串接指南」和 2023 年的 PDF；v2 參考文件放在 Notion。API 是單一主機 `app-store-api.cyberbiz.io`，使用每店、每 App 一組 Bearer JWT（含 scopes），v1 約 181 個路徑、281 個操作，v2 約 24 個路徑，webhook 約 73 種事件，用 HMAC-SHA256 簽章。App 有 manifest（scopes、webhook_events、setting_fields、embedded）。公開文件找不到 OAuth 授權碼流程、店面腳本／主題擴充 API、帳務（billing）API。成為上架夥伴要走商務流程：在 cyberbiz.io/partners 填表，經資格與商業模式審核後簽約。分潤形式寫的是「API 分潤、專案分潤、或聯合行銷補助」，但沒有公開比例或上架費。

### Cited Findings
**官方文件與取得方式**
- 官方 help center 有「API 與 Webhook 串接指南」：外部 ERP／CRM 可以透過 API 取資料、透過 Webhook 收即時通知。需要工程人員自行開發，CYBERBIZ 只提供介面和文件 — [API 與 Webhook 串接指南](https://help.cyberbiz.io/ec/app-market/api-and-webhook-integration-guide/)
- 建立方式：後台 APP MARKET > 我的擴充服務 >「自訂」頁籤建立自訂應用程式，系統產生 APP Secret 和 API Token；權限可以設成唯讀；端點是 `https://app-store-api.cyberbiz.io/`；限制每秒 5 個請求、單一請求 2 MB；Webhook 在設定頁勾選事件（例如 orders/create）並填接收網址 — [API 與 Webhook 串接指南](https://help.cyberbiz.io/ec/app-market/api-and-webhook-integration-guide/)
- 2023-04-28 版官方 PDF「CYBERBIZ API、Webhook 說明文件」提到 webhook 驗證可防偽造，且 API 權限依方案而定（較舊資料） — [CYBERBIZ API_Webhook 說明文件 PDF](https://www.cyberbiz.io/support/wp-content/uploads/CYBERBIZ-API_Webhook%E8%AA%AA%E6%98%8E%E6%96%87%E4%BB%B6-20230428.pdf)
- 方案門檻：API／Webhook 在 PLUS 是 11 選 2 選配模組，企業版內建；PLUS 行銷頁寫「免費開放串接」；Omnichat 文件則說 webhook 需要企業版或加購抽成方案，並由 CYBERBIZ 開通權限 — [API 與 Webhook 串接指南](https://help.cyberbiz.io/ec/app-market/api-and-webhook-integration-guide/)；[PLUS 版](https://www.cyberbiz.io/pricing/plus/)；[Omnichat 文件](https://docs.omnichat.ai/features/tong-xun-qu-dao/di-san-fang-ying-yong/chuan-jie-cyberbiz)

**API 技術細節（社群 SDK actinc/cyberbiz-sdk，2026-10-14 v2.1.0；作者說明「沒有機器可讀的 v2 規格，本文件轉錄自 CYBERBIZ Notion 文件並以實際回應校正」）**
- 單一 HTTP API 在 `app-store-api.cyberbiz.io`，`/v1`、`/v2` 是路徑前綴，不是兩套服務；另有不帶前綴的 App 端點 `/shop`、`/settings`。v2 不取代 v1，訂單、商品、顧客的 CRUD 仍在 v1 — [cyberbiz-openapi-v2.yaml](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/cyberbiz-openapi-v2.yaml)；[CONTEXT.md](https://github.com/actinc/cyberbiz-sdk/blob/main/CONTEXT.md)
- 認證：`Authorization: Bearer <API Token>`。Token 是發給某 App、某店的 JWT，內含 scopes；`read_*` 對應 GET，`write_*` 對應 POST/PUT/DELETE。回 401 可能是 token 無效，也可能是「該功能沒有授權給該店」 — [cyberbiz-openapi-v2.yaml](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/cyberbiz-openapi-v2.yaml)
- Scopes（`/settings` 範例）：public、read/write_products、read/write_customers、read/write_orders、read_affiliates、read/write_discounts、read/write_pos、read/write_branch_stores、read_edms、customer_notifications、read/write_content、customer_oauth、read_shop_points、consume_shop_points、refill_shop_points、read/write_eticket、read_shop_emails、pim、read_shop_users — [cyberbiz-openapi-v2.yaml](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/cyberbiz-openapi-v2.yaml)
- 分頁 `per_page` 最大 50；時間戳是 Asia/Taipei 本地時間字串；金額以浮點數表示 — [cyberbiz-openapi-v2.yaml](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/cyberbiz-openapi-v2.yaml)
- API 範圍：v1 有 181 個路徑、281 個操作（本研究自行計數），涵蓋商品、款式、選項、照片、SEO meta、商品群組（custom／smart／special）、顧客（標籤、自訂欄位、紅利、優惠券、VIP、購物車內容、其他通路消費）、訂單（出貨、超商、宅配、退貨、交易、狀態、標籤）、折扣、優惠券、加價購、任選折扣、VIP 群組和等級、部落格、電子發票、電子票券、定期訂單、POS 門市、分店、庫存單據、庫存同步群組。v2 有 24 個路徑，包括 categories、menus、pages、product_feeds、affiliate_vendor_orders、customer_oauth、pos_wallets、CVS 物流單、分店庫存批次更新、shop_emails — [cyberbiz-openapi-v1.yaml](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/cyberbiz-openapi-v1.yaml)；[cyberbiz-openapi-v2.yaml](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/cyberbiz-openapi-v2.yaml)
- App manifest 與安裝：`GET /settings` 回傳該店的安裝紀錄（`shop_add_on`），內容有 settings、vendor_type、token、有效期間（start_at／end_at）、版本（webhook_url、manifest：name、version、scopes、manifest_version、type、webhook_events），另有 `embedded`（「App 是否嵌入後台」）和 status。`PUT /settings` 可以更新 manifest 宣告的 `setting_fields` — [cyberbiz-openapi-v2.yaml](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/cyberbiz-openapi-v2.yaml)
- Webhooks：POST JSON；標頭有 `X-Cyberbiz-Domain`、`X-Cyberbiz-Shop-Domain`、`X-Cyberbiz-Event`、`X-Cyberbiz-Hmac-Sha256`（以 App Secret 對 raw body 做 HMAC-SHA256，正式環境是 hex 格式）、`X-Cyberbiz-Domain-Hmac-Sha256`。重試策略沒有文件，也沒有 delivery id — [webhooks.md](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/webhooks.md)
- Webhook 事件共 73 種（本研究自行計數），包括 customers、uid_providers、bonus_points、comment_bonus、orders 的 17 種狀態（create／paid／preparing／fulfilled／received／arrived／expired／cancelled／returned／partial_return／refunded／partial_refunded／closed／request_return／opened／update）、products、variants（含 out_of_stock）、coupons、customer_vip_level、**apps/uninstall**、cart/add、customer_tags、affiliate_vendor_orders、collections、menus、domains、bulk_operations、line_chat_bot、fbe_ad_accounts、pos_wallet、stock 單據、stored_orders，以及只限 merchant webhook 的 EDM、SMS、LINE OA 發送完成事件 — [webhooks.md](https://github.com/actinc/cyberbiz-sdk/blob/main/docs/api/en/webhooks.md)
- SDK 的 PHP 版在 Packagist 名為 `actinc/cyberbiz-sdk`（v0.3.0，2026-10-14），也有 Go 和 Java 版，屬社群而非官方 — [Packagist](https://root.packagist.org/packages/actinc/cyberbiz-sdk)；[GitHub](https://github.com/actinc/cyberbiz-sdk)

**夥伴計畫與上架**
- CYBERBIZ 合作夥伴頁分三種模式：技術、服務、策略。技術夥伴「可整合平台 API、App 或外部工具，並上架至 APP Marketplace」。流程是填寫合作表單、選擇模式、CYBERBIZ 團隊聯繫並審核資格與商業模式、通過後雙方簽署協議（明確合作範疇和支援資源），之後提供資源與培訓。分潤是「根據合作模式，提供 API 分潤、專案分潤、或聯合行銷補助」 — [CYBERBIZ 合作夥伴](https://www.cyberbiz.io/partners/)
- 另有獨立的「經銷夥伴」計畫（推薦或經銷 CYBERBIZ 方案），和 App 上架不同 — [經銷夥伴](https://www.cyberbiz.io/affiliate/)
- 已上架第三方 App 的收費多在平台外進行，例如 Super 8 的安裝按鈕導向 SUPER 8 Studio 註冊頁、漸強要聯繫專人並輸入 Module Token、露天導購自收訂閱費、點擊費和佣金 — [Super 8 App 頁](https://appmarket.cyberbiz.io/application/5f6eb65d-d901-495f-8722-448db61e2e90)；[漸強 App 頁](https://appmarket.cyberbiz.io/en/application/a8a8583c-a842-471f-b8df-ebd1fd6aa4f1)；[露天導購 App 頁](https://appmarket.cyberbiz.io/application/288813dc-2798-491c-a552-0db2af3e2ed5)
- 2025-10 CYBERBIZ 調查：95.7% 的技術合作夥伴已導入或正規劃導入 AI 應用 — [工商時報 2025-10-18](https://www.ctee.com.tw/news/20251018700619-430503)

### Inferences
- 外部公司上架 App 的實際路徑大概是：申請技術夥伴、簽約、CYBERBIZ 建立 App（vendor_type 和 manifest：scopes、webhook_url、webhook_events、setting_fields、embedded）並上架到 appmarket。商家安裝後，App 透過 shop_add_on 取得該店 token。這跟 Shopify 的自助 Partner Dashboard 加 OAuth 很不一樣，**上架需要人工審核和商務談判**，時程和條件不透明。
- 帳務：公開資料沒有 Billing API（類似 Shopify RecurringApplicationCharge 的機制）。`shop_add_on` 有 start_at／end_at 有效期欄位，可能代表平台端可以代收或控管期限（推測）。多數夥伴目前在平台外自收。「API 分潤」字面上可能表示 CYBERBIZ 對 API 使用或導入的營收抽成，比例不明。
- 擴充點：有 Admin embedded app、webhook、REST API（訂單、商品、顧客、促銷、POS 都很齊）、自訂頁面（`/v2/pages`，可寫 HTML）、選單、SEO meta、商品 feed。公開資料**沒有** ScriptTag、Theme App Extension、App Proxy、Checkout Extension 的對應物，所以店面 widget 類 App（評論、彈窗、願望清單、追蹤頁）是最大的技術風險。可能的替代方案是 `/v2/pages` 的 HTML、後台程式碼編輯（高手版+／企業版）、或透過 CYBERBIZ 合作拿到原生注入。
- 每秒 5 個請求、per_page 50 的限制，對大量同步型 App（例如利潤分析、ERP）是瓶頸，需要以 webhook 驅動加增量同步來設計。
- API 和 webhook 的可用性綁在商家方案上（PLUS 選配或企業版）。這代表**第三方 App 的可觸及市場（TAM）只限中高階方案商家**。漸強就明寫「需開通 CYBERBIZ Plus」。

### Gaps
- 公開資料沒有官方開發者入口網站、App 審核規範、審核時程、上架費、營收分潤比例、Billing API、OAuth 授權碼流程（`customer_oauth` 端點文件寫 Undocumented，看起來是顧客登入用，而非 App 授權）。
- 是否存在店面腳本注入或主題擴充 API 無法確認，需向 CYBERBIZ 夥伴團隊詢問。
- 社群 SDK 的資料無法和官方完整文件逐項核對（官方 help center 被封鎖；v2 文件在 Notion，非公開索引）。

## Q5. 有無 CYBERBIZ 商家數、GMV、App Market 成長、開發者誘因等公開數據（2025–2026）？

### Takeaway
CYBERBIZ 在 2026-03 宣稱服務超過 5.5 萬家品牌（另有評測站寫 3.5 萬，可能是舊數字）。2025 年營收年增 37%（GMV 抽成收入 +21%、倉儲 +46%、OMO 交易規模 +50%），並規劃 1–2 年內 IPO，2026 年三大引擎是 AI 產品化、跨境、智慧倉儲。沒有公開的 GMV 總額。App Market 夥伴數從 2023 年的 70+ 成長到 2025 年的 120+，工具數維持「200+」。開發者誘因只有「API 分潤、專案分潤、聯合行銷補助」的文字描述。

### Cited Findings
- 「目前服務超過 5.5 萬家品牌」；2025 年全年營收年增 37%，其中 GMV 抽成收入年增 21%、倉儲業務營收年增 46%、OMO 解決方案交易規模年增 50%；1–2 年內 IPO；2026 年啟動台灣二倉，並拓展日本、韓國、東南亞海外倉 — [工商時報 2026-03-30](https://www.ctee.com.tw/news/20260330701138-430502)；[Yahoo 股市](https://tw.stock.yahoo.com/news/cyberbiz%E5%82%AC%E4%B8%89%E5%BC%95%E6%93%8E-%E6%8B%9A1-2%E5%B9%B4%E5%85%A7ipo-201000865.html)
- 「不追 EPS 拚規模！CYBERBIZ 6 年獲利挺進 IPO、2026 重押 AI 與跨境」，目標從開店平台轉型為「AI 商務基礎建設服務商」 — [工商時報 2026-03-30](https://www.ctee.com.tw/news/20260330701069-430503)；[SR Tech Media](https://srtechmedia.com/news/3d2cce5e-6589-4a8c-aa6c-2cf564ec4b36)
- 2026 年評測文章寫「2014 年創立至今已協助逾 35,000 家品牌」，和 5.5 萬的說法衝突 — [hotels.com.tw](https://hotels.com.tw/cyberbiz-review-guide/)；contradicted by [工商時報 2026-03-30](https://www.ctee.com.tw/news/20260330701138-430502)
- 海外倉擴張和用 AI 串接跨境物流資訊流 — [T 客邦](https://www.techbang.com/posts/128621-cyberbiz-ai-logistics-overseas-warehousing)
- App Market 成長：2023-10 有 70+ 夥伴、近 200 款工具，2025-10 有 120+ MarTech 夥伴、200+ 第三方工具；2025-10 推出 CHAT BOX、CHANNEL BRIDGE、EXPRESS 三大整合服務 — [NOWnews](https://www.nownews.com/news/6283116)；[工商時報 2025-10-17](https://www.ctee.com.tw/news/20251017701820-430502)
- CYBERBIZ 營運長葉隆斌表示，三大整合服務代表 CYBERBIZ 從「工具提供者」邁向「整合型生態樞紐」 — [工商時報 2025-10-17](https://www.ctee.com.tw/news/20251017701820-430502)
- 開發者誘因：API 分潤、專案分潤、聯合行銷補助；審核通過後提供資源與培訓 — [CYBERBIZ 合作夥伴](https://www.cyberbiz.io/partners/)

### Inferences
- 5.5 萬品牌是累計還是付費活躍數並不清楚。若依 1% GMV 抽成收入成長 21% 推估，平台 GMV 也在穩定成長，但沒有總額。
- App Market 夥伴數成長很快（70 增到 120+），工具數卻停在「200+」的行銷數字，而公開可索引的 App 頁很少。這表示生態系偏「夥伴關係網絡」，不是成熟的自助式 App 經濟。對新進開發商來說，好處是**店面功能型 App 競爭少**，壞處是**通路和帳務要依賴 CYBERBIZ 的商務合作**。
- IPO 前，CYBERBIZ 有誘因把高價值功能（AI 客服、廣告、物流）收歸第一方以提高營收。第三方應優先選擇 CYBERBIZ 不太可能自己做的長尾店面功能。

### Gaps
- 沒有 GMV 總額、活躍付費商家數、App Market 安裝數、App 營收或 App 數量的官方逐年數據。
- 沒有公開的開發者獎勵、補助金額，或像 Shopify 那樣「首 100 萬美元營收 0% 抽成」一類的明確政策。
- 2026 下半年（7–11 月）是否有新的 App Market 改版或開發者計畫，搜尋沒有結果。
