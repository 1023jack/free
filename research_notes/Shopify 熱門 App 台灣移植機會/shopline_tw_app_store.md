# SHOPLINE Taiwan App Store（擴充功能商店）與開發者平台盤點（截至 2026-11）

> **研究方法與限制（請報告撰寫者務必注意）**
> - 本次 session 的網路政策**封鎖了 apps.shopline.tw、shopline.tw、support.shoplineapp.com、open-api.docs.shoplineapp.com、developer.shopline.com、web.archive.org 等所有直接抓取**（WebFetch 回傳 `ENOTFOUND`，curl 經 proxy 回 403）。若要取得完整清單，需在 session 網路設定中允許 `apps.shopline.tw`（以及 `shopline.tw`、`support.shoplineapp.com`、`shopline-developers.readme.io`）後重跑。
> - 因此以下所有內容都**只來自搜尋引擎（WebSearch extended mode）對已索引頁面的摘要/片段**。可行的做法是用 `site:apps.shopline.tw`、`"apps.shopline.tw/zh-hant/apps/" + 關鍵字`、搜尋開發者名稱與 app 名稱。這種方法**無法取得完整 app 清單、各分類 app 數、評分或安裝數**；下面的清單（約 35 項）是**部分樣本**，不是完整盤點。
> - 搜尋引擎快照的日期從幾天前到 1 年以上都有，價格與上架狀態可能已變動。

---

## Q1. apps.shopline.tw 有哪些分類？各分類有哪些 app（名稱、開發者、第一方/第三方、價格、功能）？

### Takeaway
SHOPLINE 台灣擴充功能商店在 2023 年 6 月上線，2024 年 7 月改版並推出「一鍵安裝/一鍵訂閱」。官方說法是有「近 200 個」擴充功能，分成 9 大類。公開可查到的熱門 app 以**免費的第一方工具**（聊天小工具、訂單狀態自動化、OneShip）和少數第三方行銷/CRM 工具為主（Smart Push、Zotabox/Zotasell、Ocard、Omnichat、Tagnology、beBit OmniSegment、Insider One）。付費第三方 app 多半採**年費制**，價格約落在 TW$5,000 到 TW$59,800/年，明顯高於 Shopify 常見的月費 US$5–50。

### Cited Findings

**商店基本資訊與分類**
- 官方商店網址：https://apps.shopline.tw/zh-hant （另有 `/zh-hant/apps`、`/zh-hant/collections/recommends`（精選）、`/zh-hant/apps?sort_by=install_count`（依安裝數排序）、`/zh-hant/apps?keyword=訂單` 等頁面）。頁面標題為「SHOPLINE 擴充功能商店」。另一個網域 https://appsstore.shopline.com/ 也顯示同一個「SHOPLINE 擴充功能商店」（同樣以 TW$ 標價），看起來是台灣/香港商店的別名或鏡像 — [搜尋結果：apps.shopline.tw](https://apps.shopline.tw/zh-hant)；[appsstore.shopline.com](https://appsstore.shopline.com/)
- 分類用 `category_ids` 參數區分，搜尋到的 ID 有：`62cb9ee3abf3b100746dd513`、`…dd516`、`…dd517`、`…dd518`、`…dd51a`（ID 與分類名稱的對應無法確認） — [例：category 516](https://apps.shopline.tw/zh-hant/apps?category_ids=62cb9ee3abf3b100746dd516)；[category 518](https://apps.shopline.tw/zh-hant/apps?category_ids=62cb9ee3abf3b100746dd518)
- 官方部落格（2024 年 7 月改版文）列出 **9 大類**：網店設計、市場推廣、轉換優化、客戶服務、商品銷售、商店管理、貨運和配送、尋找貨源與販售商品、庫存出貨管理。同文稱有「近 200 個 Apps」，部分可「一鍵安裝」 — [SHOPLINE Blog：全新擴充功能商店上線](https://blog.shopline.tw/shopline-app-store-upgrade/)
- 較新的搜尋快照顯示，前台分類可能還包括「數據」和「訂單」（搜尋摘要列出：數據、訂單、轉換優化、網店設計、市場推廣、客戶服務、貨運和配送）；也就是說，2024 年後分類可能有調整 — [site:apps.shopline.tw 搜尋結果](https://apps.shopline.tw/zh-hant/apps)
- 有一次關鍵字篩選的結果頁顯示「共 81 個應用」（這是篩選結果，不是商店總數） — [apps.shopline.tw/zh-hant/apps?keyword=訂單](https://apps.shopline.tw/zh-hant/apps?keyword=%E8%A8%82%E5%96%AE)
- 商店有「所有定價／免費／付費」的價格篩選，以及「本月熱門擴充功能」區塊 — [apps.shopline.tw](https://apps.shopline.tw/zh-hant)
- 香港站 https://apps.shopline.hk/zh-hant 的分類結構大致相同，但上架內容略有差異（例如香港站有 BOXFUL Fulfillment、「購買按鈕 App」） — [apps.shopline.hk](https://apps.shopline.hk/zh-hant)
- 第一方開發者頁面：「SHOPLINE Limited 開發的應用」 — [apps.shopline.hk/zh-hant/developers/625e5efc3b0d3c001da5c3db](https://apps.shopline.hk/zh-hant/developers/625e5efc3b0d3c001da5c3db)。台灣站有搜尋到的開發者頁面：`/developers/655c2b77c62edc6a386d4a5c`（數聚國際 Justar）、`/developers/64f5462cb9cfd8b3398eb634`（Ocard）、`/developers/61161f294cba0e001f2b58be`（Smart Push 相關）、`/developers/60f972c40949c5001dc4b339`（不明） — [apps.shopline.tw developers 頁](https://apps.shopline.tw/zh-hant/developers/655c2b77c62edc6a386d4a5c)

**「本月熱門擴充功能」（多個快照中反覆出現，大多標示免費）**
- SHOPLINE 聊天小工具：**第一方（SHOPLINE）**，客戶服務類，免費。「整合 4 大社群及網店訊息的官網前台客服工具」 — [apps.shopline.tw](https://apps.shopline.tw/zh-hant)
- Smart Push / SmartPush：開發者有獨立的開發者頁，免費。「強大且易用的電子報及簡訊行銷工具」；2023 年上線時新增生成式 AI 撰寫電郵標題與內容 — [apps.shopline.tw](https://apps.shopline.tw/zh-hant)；[SHOPLINE 新聞：擴充功能商店上線](https://shopline.tw/news/shopline-app-store)
- 訂單狀態自動化 APP：免費（開發者未確認，可能是 SHOPLINE）。「根據客製化指定條件，自動變更訂單狀態的實用工具」 — [apps.shopline.tw](https://apps.shopline.tw/zh-hant)
- OneShip：一站式物流解決方案，在台灣與香港站熱門區都有出現（OneShip 是 SHOPLINE 集團的物流產品，應視為第一方/關係企業；以搜尋摘要為準） — [apps.shopline.tw](https://apps.shopline.tw/zh-hant/apps?category_ids=62cb9ee3abf3b100746dd518)
- Zotabox：第三方，免費。「AI 追加銷售 + 20 種促銷工具」、「彈窗、促銷橫幅與 LINE 好友優惠，只給對的顧客看」 — [apps.shopline.tw](https://apps.shopline.tw/zh-hant)
- Zotasell：第三方（Zotabox 同家），免費。「AI 加購與交叉銷售」 — [apps.shopline.tw](https://apps.shopline.tw/zh-hant)
- Instagram 用戶口碑內容牆：協助提升品牌信任感與轉換率（開發者未確認，可能是 Tagnology） — [apps.shopline.tw](https://apps.shopline.tw/zh-hant/apps?category_ids=62cb9ee3abf3b100746dd518)
- 進階密碼校驗：免費（出現在 appsstore.shopline.com 熱門區） — [appsstore.shopline.com](https://appsstore.shopline.com/)

**其他已確認的個別 app 頁面（apps.shopline.tw）**

| App 名稱 | 開發者 | 一方/三方 | 類別（推定） | 價格 | 功能 | 來源 |
|---|---|---|---|---|---|---|
| 商店密碼保護 | SHOPLINE Limited | 第一方 | 商店管理 | 14 天免費試用，之後 TW$1,188/年或 TW$99/月 | 密碼 6–30 字元，可設起訖日期、全站或指定路徑；不支援一頁商店；只支援 Ultra Chic、Kingsman、Varm 主題 | [apps.shopline.tw/zh-hant/apps/password-protection](https://apps.shopline.tw/zh-hant/apps/password-protection)；[Help: Password Protection App](https://support.shoplineapp.com/hc/en-us/articles/21519023283353-Password-Protection-App) |
| 韓文語言包 | （推定 SHOPLINE） | 第一方（推定） | 網店設計 | TW$5,000/年 | 前台可顯示韓文，商品與優惠活動名稱有韓文欄位（搜尋摘要另稱有法、越、泰、德、日語包，但可能混入全球站資料，未確認） | [apps.shopline.tw/zh-hant/apps/korean-language](https://apps.shopline.tw/zh-hant/apps/korean-language) |
| SHOPLINE 台灣電子發票服務 | SHOPLINE | 第一方 | 商店管理 | 未取得 | 電子發票開立 | [apps.shopline.tw/zh-hant/apps/Einvoice](https://apps.shopline.tw/zh-hant/apps/Einvoice) |
| SHOP Builder - 促購元件 APP (TW) | SHOPLINE | 第一方 | 轉換優化/網店設計 | 未取得 | 給募資、預購活動用的促購元件 | [apps.shopline.tw/zh-hant/apps/sales-boost-tw](https://apps.shopline.tw/zh-hant/apps/sales-boost-tw) |
| Ocard CRM 顧客經營管家 | Ocard | 第三方 | 市場推廣/會員 | TW$15,000/年 | 全通路會員經營：無限量會員分級、多樣集點、紅利回饋、問卷、自動貼標、MGM、優惠券、自動贈禮 | [apps.shopline.tw/zh-hant/apps/ocard-crm-system](https://apps.shopline.tw/zh-hant/apps/ocard-crm-system) |
| Omnichat 全通路會員模組 | Omnichat | 第三方 | 客戶服務/會員 | 需另購 Omnichat CRM 會員模組，SHOPLINE 端另收 Apps Store 安裝費（金額未公開） | 串接 EC 會員數據，開通 LINE / FB Messenger 會員卡；LINE 官方帳號要和 SHOPLINE 後台 LINE 登入用的帳號一致 | [apps.shopline.tw 精選](https://apps.shopline.tw/zh-hant/collections/recommends)；[Omnichat 文件：串接 SHOPLINE](https://docs.omnichat.ai/features/tong-xun-qu-dao/di-san-fang-ying-yong/chuan-jie-shopline) |
| Tagnology 評論口碑牆 | Tagnology | 第三方 | 轉換優化/評價 | TW$26,880/年 | 透過 LINE 自動化邀請影音口碑評價 | [appsstore.shopline.com](https://appsstore.shopline.com/) |
| ShopWith | Tagnology | 第三方 | 市場推廣（創作者導購） | TW$59,800/年 | 創作者/網紅導購商店 | [apps.shopline.tw/zh-hant/apps/shopwith](https://apps.shopline.tw/zh-hant/apps/shopwith) |
| （AI 助理類，名稱未取得） | 未知 | 第三方 | 會員/CRM | TW$36,000/年 | 標語「無痛綁定｜綁定專屬｜顧客輪廓360」 | [appsstore.shopline.com](https://appsstore.shopline.com/) |
| OmniSegment CDP 行銷雲 | beBit TECH | 第三方 | 數據/市場推廣 | 未取得 | CDP 個人化行銷；被列為「精選合作夥伴」第一位，也是第一家加入 SHOPLINE 開放生態圈的 CDP 夥伴 | [SHOPLINE Blog：beBit TECH](https://blog.shopline.tw/partner-showcase-bebit-tech/) |
| OmniSegment 輕量化展示型 AI 商品推薦 | beBit TECH | 第三方 | 轉換優化 | 未取得 | AI 商品推薦，彈窗/嵌入版位 | [apps.shopline.tw/zh-hant/apps/6694d5bd351f14bf8636626b](https://apps.shopline.tw/zh-hant/apps/6694d5bd351f14bf8636626b) |
| Insider One 客戶數據與體驗平台 | Insider | 第三方 | 數據/轉換優化 | 未取得 | CDP；依顧客屬性做 AI 個人化推薦彈窗（千人千面） | [apps.shopline.tw/zh-hant/apps/insider-one-ai-omnichannelcdp](https://apps.shopline.tw/zh-hant/apps/insider-one-ai-omnichannelcdp) |
| AviviD.ai 猜你喜歡 | AviviD | 第三方 | 轉換優化 | 未取得 | 全自動 AI 商品標籤與商品推薦 | [apps.shopline.tw（搜尋摘要）](https://apps.shopline.tw/zh-hant) |
| awoo 人工智慧行銷平台 (AMP) | awoo 阿物科技 | 第三方 | 市場推廣/SEO | 未取得 | AI 行銷科技；2023 年第一家導入的夥伴，不需 cookie 或會員登入即可個人化推薦 | [SHOPLINE Blog（TechOrange 轉載）](https://blog.shopline.tw/shopline-apps-store-techorange/) |
| 文中ERP資料串接 | 文中資訊 (Winton) | 第三方 | 庫存出貨管理 | 未取得 | 訂單自動轉入 ERP，ERP 庫存回傳 SHOPLINE；商品對應；可選擇是否轉入運費/折扣；串接文中電子發票 | [apps.shopline.tw/zh-hant/apps/winton](https://apps.shopline.tw/zh-hant/apps/winton) |
| 鼎新 A1 商務應用雲 APP | 鼎新 Digiwin | 第三方 | 庫存出貨管理 | 一次性開通費 NT$5,000＋年維護費 NT$5,500（含稅；資料年代較舊） | 一鍵把 A1 庫存更新到 SHOPLINE、下載待出貨訂單、揀貨單、轉銷貨單 | [鼎新 A1 產品手冊](https://a1.digiwin.com/noviceNew/novice-content.php?detail=516) |
| HANDER：訂單/庫存/出貨小幫手｜商城整合服務 | 關貿網路 Tradevan | 第三方 | 庫存出貨管理 | 未取得 | 20+ 平台 Excel 訂單匯入匯出；自動抓蝦皮、MOMO、SHOPLINE 訂單；全通路庫存同步 | [apps.shopline.tw/zh-hant/apps/HANDER-OMS-Tradevan-service](https://apps.shopline.tw/zh-hant/apps/HANDER-OMS-Tradevan-service) |
| LINE 購物 | LINE 台灣 | 第三方 | 商品銷售（導購通路） | 未取得 | LINE POINTS 回饋＋比價搜尋，導流到品牌官網下單 | [apps.shopline.tw/zh-hant/apps/lineshopping-service](https://apps.shopline.tw/zh-hant/apps/lineshopping-service) |
| PackAge+ 循環包裝 | PackAge+ | 第三方 | 貨運和配送 | 未取得；需填表申請 | 循環包裝；安裝路徑為「擴充功能 > 擴充功能商店 > 立即安裝」，之後到「我的擴充功能」設定 | [PackAge+ 安裝教學](https://www.package-plus.com/2023/12/how-to-install-package-circular-packaging-on-shopline/) |
| ezPretty 線上課程預約 | ezPretty | 第三方 | 商品銷售（預約） | 未取得 | 線上課程/服務預約（搜尋摘要提及，個別頁面未直接確認） | [SHOPLINE Blog：擴充功能商店介紹（搜尋摘要）](https://blog.shopline.tw/product-article-apps-store-introduction/) |

**2023 年首批上線夥伴（目前是否仍上架、名稱與價格未逐一確認）**
- 2023 年 6 月（SHOPLINE 十週年）首批 5 家夥伴：awoo 阿物科技、BotBonnie（Appier 旗下）、beBit TECH、Influenxio 圈圈科技（KOL 媒合）、HAPPY GO 鼎鼎聯合行銷 — [PCDIY：SHOPLINE 十週年擴充功能商店](http://www.pcdiy.com.tw/detail/26439)；[SHOPLINE 新聞稿](https://shopline.tw/news/shopline-app-store)

**宣稱有串接、但商店上架狀態未確認的廠商**
- SUPER 8（no8.io）：提供「SHOPLINE 電商模組」，做 LINE 官方帳號與官網會員綁定、在 LINE 查訂單，並同步會員等級/點數/購物金/最新 10 筆訂單；安裝連結要由 SHOPLINE 提供 — [SUPER 8 Help：SHOPLINE 電商模組](https://help.no8.io/zh-TW/articles/6498073-shopline-%E9%9B%BB%E5%95%86%E6%A8%A1%E7%B5%84)
- Feversocial 發燒互動：會員小遊戲、問卷、遊戲導購，有 SHOPLINE 專屬方案頁 — [Feversocial x SHOPLINE](https://info.feversocial.com/SHOPLINE)
- SleekFlow：自家部落格說「API 連接讓 Shopline 訂單數據可在對話介面調取」，但另一篇自家比較文又說整合目錄中沒有 SHOPLINE 連接器，**前後矛盾** — [SleekFlow：Shopline 教學](https://sleekflow.io/zh-hk/blog/shopline-tutorial)；[SleekFlow vs Omnichat](https://sleekflow.io/en-us/blog/omnichat-alternative)
- Boxful：自動接收 SHOPLINE 訂單並回寫出貨狀態（香港站有 BOXFUL Fulfillment app） — [SHOPLINE Blog：Boxful](https://blog.shopline.tw/boxful-partnership-logistics/)

**注意：不可混用的全球站（apps.shopline.com）**
- 全球站 https://apps.shopline.com/ 是**另一條產品線**的商店，例如上面有免費的「Product Review」（評分 4.8）、「B2B & Wholesale Solution」（詢價、階梯價、最低訂購量）、ShareASale、Google/Facebook/TikTok pixel、feed 工具等。這些**不是台灣 shoplineapp 商家能用的 app** — [apps.shopline.com](https://apps.shopline.com/)；[apps.shopline.com/sort/advertising](https://apps.shopline.com/sort/advertising)；[apps-pre.inshopline.com](https://apps-pre.inshopline.com/)

### Inferences
- 熱門區是免費的第一方工具（聊天、訂單自動化、物流）加上免費增值的 Zotabox 系列，代表**多數商家只裝免費 app**；付費第三方 app 多是年費一萬到六萬的「企業級解決方案」（CDP、CRM、口碑），比較像 B2B 銷售導向的商店，而不是 Shopify 那種長尾自助型 app 生態。
- 很多第三方 app（Omnichat、PackAge+、SUPER 8）需要填表、另外簽約或另付 SHOPLINE「Apps Store 安裝費」，**自助安裝與內建計費並不普遍**（2024 年「一鍵訂閱」只涵蓋「部分」擴充功能）。
- 「近 200」這個數字很可能包含 SHOPLINE 自家模組/語言包/物流服務等第一方項目。若扣掉第一方，第三方 app 數量可能明顯少於 200（無法驗證）。

### Gaps
- **完整 app 清單、各分類 app 數量、評分、安裝數**：因為 apps.shopline.tw 被網路政策封鎖、且商店是 JS 渲染，都無法取得。建議允許該網域後，用瀏覽器或 WebFetch 逐頁抓 `/zh-hant/apps?category_ids=…` 及 `?sort_by=install_count`。
- category_ids 和分類名稱的對應、Smart Push 與訂單狀態自動化 APP 的確切開發者、多數 app 的價格，都沒有確認。
- Botbonnie、Influenxio、HAPPY GO、ECPay 綠界目前是否還在台灣商店上架，沒有確認。搜尋找不到「綠界」相關的 SHOPLINE 擴充功能（金流以 SHOPLINE Payments 為主）。
- 搜尋到的 app 頁面沒有顯示評分；SHOPLINE 台灣商店是否有公開評分/評論機制，也無法確認。

---

## Q2. 跟典型 Shopify App Store 比較，哪些類別稀薄或空白？

### Takeaway
在可查到的範圍內，台灣 SHOPLINE 商店的第三方 app 集中在 **CRM/會員/CDP、LINE 對話式行銷、AI 推薦/加購、ERP/訂單整合、物流**。**退換貨（RMA）、商品選項/客製化、B2B 批發、SEO 工具、機器翻譯、第三方訂閱制、第三方頁面編輯器、獨立評論 app（非 UGC 牆）、倒數/社會證明類小工具**幾乎找不到第三方 app。不過其中好幾類（評價、訂閱、加購/贈品、點數/會員等級、頁面編輯器）SHOPLINE **已有原生功能**，第三方切入的價值要另外評估（見 Q3）。

### Cited Findings
- **商品評價**：SHOPLINE 台灣有**原生**商品評價（後台「商品及分類 > 商品評價」）。可批量匯入（xls/xlsx，每檔最多 5,000 則、小於 3MB），低星評價可自動隱藏；加購品/贈品不支援評價 — [Help：How to Set Up and Manage Product Reviews](https://support.shoplineapp.com/hc/en-us/articles/360036254251-How-to-Set-Up-and-Manage-Product-Reviews)；[Help：Add and Bulk Import Product Reviews](https://support.shoplineapp.com/hc/en-us/articles/900003498986-Add-and-Bulk-Import-Manually-created-Product-Reviews-Product-Reviews)；[SHOPLINE Blog：口碑行銷「商品評價」](https://blog.shopline.tw/wom-feature-showcase/)。第三方只找到 UGC/影音口碑類：Tagnology 評論口碑牆（TW$26,880/年）、Instagram 用戶口碑內容牆 — [appsstore.shopline.com](https://appsstore.shopline.com/)
- **加購/組合/贈品**：原生有贈品滿額滿件、加購品、任選優惠（bundle）、購物車加價購 — [Help：Free Gifts Promotion](https://support.shoplineapp.com/hc/en-us/articles/115004658626-Free-Gifts-Promotion)；[Help：任選優惠](https://support.shoplineapp.com/hc/en-us/articles/360040106411-Bundle-Promotion-Step-1-General-Information)；[Help：加購品／贈品共用庫存](https://support.shoplineapp.com/hc/zh-tw/articles/360037441432)。第三方有 Zotabox、Zotasell、SHOP Builder 促購元件 — [apps.shopline.tw](https://apps.shopline.tw/zh-hant)
- **會員/點數/忠誠度**：原生有最多 5 級會員、點數、購物金（見 Q3）；第三方有 Ocard（TW$15,000/年）、Omnichat 全通路會員模組、SUPER 8 — [Ocard CRM](https://apps.shopline.tw/zh-hant/apps/ocard-crm-system)
- **彈窗/個人化**：Zotabox（彈窗、促銷橫幅）、Insider One（AI 推薦彈窗）、OmniSegment 輕量化 AI 推薦 — [Insider One](https://apps.shopline.tw/zh-hant/apps/insider-one-ai-omnichannelcdp)
- **頁面編輯器**：原生有 SHOP Builder（拖拉、15+ 互動元件，但只支援 Ultra Chic / Kingsman / Varm / Philia 主題）；沒找到第三方 page builder — [SHOPLINE Blog：SHOP Builder 案例](https://blog.shopline.tw/how-to-build-website-shop-builder/)；[shopline.tw/features/web-building](https://shopline.tw/features/web-building)
- **訂閱制/定期購**：原生「定期購商品訂閱制」是**付費模組**（官方定價頁寫 8 種週期，Help 文件寫 9 種週期，數字不一致）；沒找到第三方訂閱 app — [Help：定期購商品訂閱制｜模組介紹](https://support.shoplineapp.com/hc/zh-tw/articles/27155755773209)；[Help：Subscription Order Reminder](https://support.shoplineapp.com/hc/en-us/articles/4402913078169-Subscription-Order-Reminder)
- **B2B/批發**：只在**全球站** apps.shopline.com 找到「B2B & Wholesale Solution」；台灣站沒找到 — [apps-pre.inshopline.com](https://apps-pre.inshopline.com/)
- **多語言/翻譯**：台灣站有語言包（韓文 TW$5,000/年），沒找到自動翻譯 app — [韓文語言包](https://apps.shopline.tw/zh-hant/apps/korean-language)
- **SEO**：沒找到 SEO app；SHOPLINE 以**代操服務**（adseshop）提供廣告代操、KOL、SEO — [SHOPLINE 數字營銷服務](https://adseshop.shoplineapp.com/)
- **數據分析**：原生有「數據分析中心 (Pro)」模組；第三方以 CDP 為主（OmniSegment、Insider One） — [SHOPLINE 模組頁](https://shopline.tw/about/pricing/module)
- **預約**：只找到 ezPretty 線上課程預約 — [SHOPLINE Blog（搜尋摘要）](https://blog.shopline.tw/product-article-apps-store-introduction/)
- **退換貨 RMA**：沒找到任何第三方退換貨 app（搜尋只找到店家政策範本） — [SHOPLINE Onboarding 退換貨政策（非 app）](https://onboarding.shoplineapp.com/about/policy)
- **站內 AI 搜尋**：沒找到第三方 AI 搜尋 app；原生有「AI 智慧商品推薦」（最多 20 個推薦商品，涵蓋商品頁、分類頁、搜尋結果頁；Shopper App 不支援） — [Help：AI Smart Product Recommendation](https://support.shoplineapp.com/hc/en-us/articles/900000838886-AI-Smart-Product-Recommendation)
- **GA4 電商事件**：有第三方教學指出，SHOPLINE 原生 GA4 對 view_item、add_to_cart、purchase 等電商事件的自動追蹤**支援不完整** — [搜尋摘要：Haran 行銷筆記 GA4 教學](https://www.haranhuang.com/shopline-install-google-analytics-4.html)

### Inferences
- 在**沒有原生功能、又找不到第三方 app** 的類別中，對台灣商家可能有需求的機會點（需交叉比對其他研究者的商家需求資料）：
  1. **退換貨/RMA 自助入口**（Shopify 上的 Loop、AfterShip Returns 這類）：完全沒看到。
  2. **商品客製化選項/自訂欄位**（刻字、客製印刷、複雜選項；Shopify 上的 Infinite Options 這類）：沒看到。
  3. **B2B 批發/經銷價**（台灣站完全沒有，全球站才有）。
  4. **SEO/GEO（AI 搜尋優化）工具**：只有代操服務，沒有自助 app；SHOPLINE 2026 年主推「AI Ready」，加上原生 GA4 電商事件不完整，追蹤/SEO 工具可能有缺口。
  5. **機器翻譯/跨境多語**（只有付費語言包欄位，沒有自動翻譯）。
  6. **倒數計時、庫存緊迫感、社會證明（最近購買通知）、到貨通知、願望清單**等輕量轉換小工具：只看到 Zotabox 綜合包。
  7. **預約/票券**：只有 ezPretty。
  8. **原生功能的進階版**：例如原生評價缺乏照片/影音邀評自動化（Tagnology 已切入但年費高）、原生定期購是付費模組。
- 已經**飽和或由原生/大廠佔據**的類別：會員/點數（原生＋Ocard/Omnichat/SUPER 8）、LINE 對話式行銷、CDP、ERP 串接、物流、聊天客服。

### Gaps
- 因為無法瀏覽完整清單，「找不到」不等於「不存在」；退換貨、商品選項、B2B、SEO 這些空白需要在允許網域後實際搜尋站內確認。
- 各類別的實際安裝數、熱門程度都無法取得。

---

## Q3. SHOPLINE 方案原生提供哪些功能（第三方再做就沒意義）？

### Takeaway
SHOPLINE 台灣是「功能齊全的在地平台」：會員分級（最多 5 級）、點數、購物金、優惠券/贈品/加購/任選、商品評價、預購、AI 商品推薦、廣播中心（Email/SMS/FB/LINE）、LINE 會員綁定與導購、FB/IG/LINE 直播 +1 接單、網紅分潤/團購、POS 與 OMO、SHOPLINE Payments、電子發票、超商與宅配物流、OneWarehouse 倉儲、GA4/GTM/Meta CAPI、SHOP Builder，都是**原生或第一方付費模組**。2026 年新增**官方 MCP**。很多進階功能鎖在較高方案或另購模組（多數 NT$10,000/年）。

### Cited Findings

**方案與價格（2026）**
- 台灣四個年繳方案：網店探索者 NT$40,000、電商戰略家 NT$55,000、OMO 大師 NT$68,000、全通路領航員 NT$88,000（2026-10-10 查核官方方案頁），另收一次性開通設定費 NT$5,000；前三方案每月抽營業額 2%「系統流量維護費」，全通路領航員 1.5%，POS 訂單不計 — [SoftPick：開店平台費用總覽 2026](https://softpick.com.tw/guide/ecommerce-platform-pricing-2026)
- 方案內容：電商戰略家有 CRM 會員行銷、FB/IG/LINE 直播 +1 接單、網紅分潤系統、YouTube Shopping 串接；OMO 大師有 POS 智慧收銀、門市取貨、多店庫存；全通路領航員含 EC＋SC＋POS，並含數據分析、自動化再行銷、CRM 會員行銷、促銷活動、網紅團購、定期購、第三方整合與 **Open API** 模組；另有「旗艦企業家」需洽詢 — [搜尋摘要：SHOPLINE TW 方案訂閱商店](https://twsubscription.shoplineapp.com/products)；[全通路領航員](https://twsubscription.shoplineapp.com/products/all-in-one-1)
- 加購模組（官方模組頁，**快照約 4 年前，價格可能過時**）：促銷活動、自動化與再行銷、商店管理、數據分析中心 (Pro)、網紅團購、全通路進階整合等，多為 NT$10,000/年（原價 NT$15,000）；CRM 會員行銷模組 NT$25,000/年；品牌會員購物 App NT$70,000/年＋設定費 NT$10,000 — [SHOPLINE 額外擴充功能及模組介紹](https://shopline.tw/about/pricing/module)
- 香港方案月費 HK$499 起，維護費 0.8%（僅供對照） — [Airwallex：SHOPLINE 開店教學](https://www.airwallex.com/hk-zh/blog/shopline-overview)

**會員/CRM/忠誠度**
- 會員分級最多 5 級，可設升級條件、專屬 VIP 價、生日購物金、滿額購物金、派送購物金 — [shopline.tw/features/membership-management](https://shopline.tw/features/membership-management)
- 會員點數（「顧客管理 > 會員點數」，可依等級設定集點換算規則）；POS 支援點數折抵、線下同步累點 — [Help：會員點數基本功能介紹](https://support.shoplineapp.com/hc/zh-tw/articles/360037216692)；[SHOPLINE Blog：POS 會員點數折抵](https://blog.shopline.tw/product-article-pos-member-point-and-product-set/)
- 廣播中心可發 Email、簡訊、FB、LINE 行銷訊息；台灣國內簡訊每封 NT$1（含稅），量大有優惠 — [Help：簡訊發送服務（台灣）](https://support.shoplineapp.com/hc/zh-tw/articles/4407504610585)；[SHOPLINE Blog：會員點數與廣播中心](https://blog.shopline.tw/member-points-and-broadcast-upgrade/)

**LINE 整合**
- 「LINE 官方帳號全面導購」方案；LINE 好友與官網會員綁定（直播下單可自動綁定社群帳號為會員）；Smart OMO 會員導購工具（關聯 LINE 帳號、綁定門市推薦人、會員領券核銷） — [shopline.tw/line-solution](https://shopline.tw/line-solution)；[SHOPLINE 模組頁](https://shopline.tw/about/pricing/module)

**促銷/轉換**
- 贈品、加購品、任選優惠、購物車加價購（每店 40 組優惠活動上限依方案而定）；預購商品 — [Help：Pre-order Products](https://support.shoplineapp.com/hc/en-us/articles/205394499-Pre-order-Products)；[Help：Free Gifts Promotion](https://support.shoplineapp.com/hc/en-us/articles/115004658626-Free-Gifts-Promotion)
- 商品評價（原生，見 Q2）；AI 智慧商品推薦（原生）；定期購（付費模組）

**社群/直播/網紅**
- FB/IG/LINE 直播 +1 接單（電商戰略家以上）；網紅分潤、獨立分潤賣場、團購解決方案、「合作夥伴成效中心」（團主看業績與分潤） — [SHOPLINE 團購解決方案](https://shopline.tw/group-buying)；[SHOPLINE Blog：合作夥伴成效中心](https://blog.shopline.tw/affiliate-performance-center/)；[SHOPLINE Blog：獨立分潤賣場](https://blog.shopline.tw/hidden-store-feature/)

**OMO/POS/App**
- SHOPLINE POS（iOS App）、實體店電子發票、品牌 Shopper App（彈窗廣告、GA4 整合） — [SHOPLINE POS App Store](https://apps.apple.com/tw/app/shopline-pos/id1457672040)；[Help：Pop-up Ads Shopper App](https://support.shoplineapp.com/hc/en-us/articles/14158892055833-Pop-up-Ads-Shopper-App)

**金流/發票/物流**
- SHOPLINE Payments：官方文件寫國內信用卡 2.2%（限新台幣、台灣地區、年繳方案）；其他來源寫 2.4%（合作通道）或 2.7%（含稅），**數字不一致**；同一套金流可用在 POS 刷卡機 — [site-now：SHOPLINE Payments vs ECPay](https://site-now.app/shopline-payments-vs-ecpay/)；[ajmartech：台灣電商平台費用比較](https://ajmartech.com/blogs/all-articles/ecommerce-platform-taiwan)
- 電子發票：網店發票限年繳網路開店/社群購物方案、公司戶、台幣；實體店發票需年繳 POS 方案 — [Help：SHOPLINE 電子發票功能設定](https://support.shoplineapp.com/hc/zh-tw/articles/4406498947993)；[Help：實體店電子發票設定](https://support.shoplineapp.com/hc/zh-tw/articles/4407181555737)
- 物流：7-11、全家超取、黑貓宅急便、新竹物流（含溫層）；OneWarehouse 倉儲物流（2022 年推出，北北基桃當日配） — [Help：新竹物流出貨流程](https://support.shoplineapp.com/hc/zh-tw/articles/4402191142937)；[SHOPLINE 新聞：OneWarehouse](https://shopline.tw/news/shopline-onewarehouse-introduction)；[數位時代：OneWarehouse](https://www.bnext.com.tw/article/68643/shopline-onewarehouse)

**追蹤/網站**
- GA4（可選客戶端或伺服器端 Measurement Protocol）、內建 GTM、Meta 轉換 API（2020 年 8 月起）、Meta CAPI Offline — [SHOPLINE Blog：Meta 轉換 API](https://blog.shopline.tw/shopline-facebook-conversions-api/)；[SHOPLINE Blog：CAPI Offline](https://blog.shopline.tw/product-article-capi-offline/)
- SHOP Builder 視覺化頁面編輯器；三層商品分類 — [shopline.tw/features/web-building](https://shopline.tw/features/web-building)

**AI（2026）**
- 2026 年 6 月推出**官方 MCP**，涵蓋流量轉換、數據分析、商品管理、會員經營；商家授權後可連 Claude、ChatGPT 等 AI Agent 調用 Open API — [TechNews：SHOPLINE 推官方 MCP](https://technews.tw/2026/05/28/shopline-ai-retail-trends-report-2026/)；[shopline.tw/ai](https://shopline.tw/ai)；[SHOPLINE Blog：2026 AI Verse Day](https://blog.shopline.tw/shopline-2026-ai-verse-day/)

### Inferences
- 對要「複製 Shopify 熱門 app」的公司來說，**會員/點數/購物金、基本評價、贈品/加購/組合、超取物流、電子發票、LINE 綁定、直播接單、POS** 都已經是原生功能，直接複製沒有意義，只能做**深度加值版**（例如影音評價自動邀請、進階 bundle 規則、跨通路忠誠度遊戲化）。
- 很多原生功能**鎖在高價方案或付費模組**（定期購、CRM、數據分析 Pro）。對低階方案商家來說，價格更低的第三方替代品可能有市場，但要注意 SHOPLINE 會不會把這類 app 視為和自家模組競爭而不讓上架（推論，無證據）。

### Gaps
- 沒有取得 shopline.tw/pricing 官方逐項功能對照表（網域被封鎖）；各方案的優惠券數量限制、會員分級可用方案等細節未確認。
- 模組頁價格快照很舊；2026 年模組價格未確認。

---

## Q4. 開發者平台：台灣商家適用哪一套 Open API/App Store？上架要做什麼？有哪些擴充點？

### Takeaway
台灣/香港的 SHOPLINE（店家網域 *.shoplineapp.com）和全球 SHOPLINE（*.myshopline.com，developer.shopline.com，apps.shopline.com）是**兩套不同的 API 與商店**。**台灣商家適用**的是 **SHOPLINE Developer Center（shopline-developers.readme.io，需密碼、要聯繫 App 合作團隊）＋ Open API 文件（open-api.docs.shoplineapp.com）＋擴充功能商店（apps.shopline.tw）**。台灣端支援 OAuth 2.0 / App Installation Token、Scope 對應 Open API 與 webhook、Storefront API。上架要透過「開發者合作夥伴」申請，2024 年起有「一鍵訂閱」（安裝、付費、開通、自動續訂）。**台灣端的分潤比例、審核標準、計費 API 都沒有公開資料**。

### Cited Findings

**兩條產品線的區分**
- 一家 AI 整合廠商的部落格指出：國際版 SHOPLINE 的店家是 `{handle}.myshopline.com`，文件在 developer.shopline.com；台灣/香港平台在 `*.shoplineapp.com`，是「真正不同的 API」（單一第三方來源，但和以下官方文件結構一致） — [AgentPlanners：Connecting SHOPLINE to an AI agent](https://www.agentplanners.com/blog/shopline-ai-agent-integration)
- 台灣/香港店家的免費網域以 shoplineapp.com 結尾 — [MakeWebBetter：Shopline eCommerce Development](https://makewebbetter.com/blog/shopline-ecommerce-development/)

**台灣/香港（shoplineapp）開發者文件**
- Developer Center：https://shopline-developers.readme.io/docs/get-started ；Open API comprehensive guides：https://shopline-developers.readme.io/reference/open-api-comprehensive-guides ；搜尋摘要指出 readme.io 文件**有密碼保護，要聯繫 SHOPLINE app partnership team 才能取得** — [shopline-developers.readme.io](https://shopline-developers.readme.io/docs/get-started)；[搜尋摘要](https://shopline-developers.readme.io/docs/app-implementation-guide-with-detailed-example)
- 舊版 Open API 文件站：https://open-api.docs.shoplineapp.com/ （例：「Get Apps Setting」接口，註明舊版 APP 資訊接口即將棄用） — [open-api.docs.shoplineapp.com](https://open-api.docs.shoplineapp.com/docs/get-setting)
- Token：Developer Center 有兩種取得 Open API access token 的方式：**OAuth 2.0** 和 **App Installation Token**；Client ID／Secret Key 在「API Keys」區自動產生 — [readme.io：1. API Keys & Open API access token](https://shopline-developers.readme.io/docs/api-keys)
- App Installation Token：商家安裝後**透過 webhook 把 access token 和 merchant ID 推給 app** — [readme.io：App Installation Token](https://shopline-developers.readme.io/docs/app-installation-token)；[App Installation Token and Link Account](https://shopline-developers.readme.io/docs/app-installation-token-and-link-account)
- App Scopes：每個 scope 對應一個 Open API 與 webhook 端點，命名採 RESTful（例：Orders Show、Order Index、Order Search） — [readme.io：2. App Scopes](https://shopline-developers.readme.io/docs/app-scopes)
- 另有 **Storefront API**、**Merchant Customer Authentication**（會員身分驗證整合）文件 — [readme.io：Storefront API Introduction](https://shopline-developers.readme.io/docs/introduction_storefront_api)；[Integration Guide for Merchant Customer Authentication](https://shopline-developers.readme.io/docs/integration-guide-for-merchant-customer-authentication)
- Help Center 有「App Store」專區 — [support.shoplineapp.com App Store section](https://support.shoplineapp.com/hc/en-us/sections/360003966871-App-Store)
- 授權原則：所有 App 都要經店家授權才能安裝與取用資料，店家移除後立即停止授權 — [SHOPLINE 新聞：擴充功能商店上線](https://shopline.tw/news/shopline-app-store)

**台灣合作夥伴計畫與上架流程**
- 合作夥伴類型：**開發者合作夥伴**（已有產品，自行開發成應用程式上架到開發者中心 Developer Center／擴充功能商店）、**技術合作夥伴**（替店家做客製化需求）；提供產品介紹、技術文件、培訓課程、1-1 專人諮詢；SHOPLINE 會轉介客戶給夥伴 — [shopline.tw/cooperate](https://shopline.tw/cooperate)；[SHOPLINE Blog：開放生態圈 4 大優勢](https://blog.shopline.tw/shopline-open-platform-introduction/)
- 2024 年 5 月夥伴大會：推出「**一鍵訂閱**」，商家在擴充功能商店按「立刻安裝」，就能完成**部分**第三方擴充功能的安裝、付費、開通、自動續訂，可彈性選擇訂閱週期；上架時間從平均半年縮短到最快一週；安裝滲透率超過 70%；另推「聯盟夥伴和代理商分級」計畫 — [SHOPLINE 新聞：Partner Summit 2024](https://shopline.tw/news/shopline-partner-summit-2024)；[iThome PR](https://www.ithome.com.tw/pr/163147)；[時報資訊](https://chinatimes.com/realtimenews/20240529001191-261506?chdtv=)
- 資安：Open API 用 Token 交換機制強化資安 — [SHOPLINE Blog：Partner Summit 2024](https://blog.shopline.tw/shopline-partner-summit-2024/)
- 例外：部分 app（Omnichat）在 SHOPLINE 端要另付「Apps Store 安裝費」；部分 app（PackAge+、SUPER 8）要填表或由 SHOPLINE 提供安裝連結 — [Omnichat 文件](https://docs.omnichat.ai/features/tong-xun-qu-dao/di-san-fang-ying-yong/chuan-jie-shopline)；[PackAge+](https://www.package-plus.com/2023/12/how-to-install-package-circular-packaging-on-shopline/)；[SUPER 8 Help](https://help.no8.io/zh-TW/articles/6498073-shopline-%E9%9B%BB%E5%95%86%E6%A8%A1%E7%B5%84)
- Open API 也列為「全通路領航員」方案內含模組（商家自用 Open API 有方案門檻） — [twsubscription.shoplineapp.com](https://twsubscription.shoplineapp.com/products/all-in-one-1)

**全球 SHOPLINE（developer.shopline.com）——僅供對照，不適用台灣 shoplineapp 商家**
- Partner Portal 註冊 → Create Apps → Public App（名稱、URL、callback）→ App Details 設定語言與商店顯示名稱 → 送審；商家授權後以 OAuth code 回呼 — [developer.shopline.com：Creating an app](https://developer.shopline.com/docs/apps/application-management/creating-an-app)；[Platform introduction](https://developer.shopline.com/docs/apps/get-started/platform-introduction)
- Token endpoint `POST https://{handle}.myshopline.com/admin/oauth/token/create`；access token 有效 10 小時，需 refresh — [developer.shopline.com](https://developer.shopline.com/docs/apps/api-instructions-for-use/access-scope/?version=v20250601)
- Embedded app（iframe 嵌入後台，需整合 App Bridge）；**GDPR 強制 webhook**；事件訂閱可選 — [developer.shopline.com：Configuring public applications](https://developer.shopline.com/docs/apps/application-management/configuring-public-applications)
- 開發者服務協議：佣金依 SHOPLINE Partner System，**費率要登入後才看得到**，SHOPLINE 可自行調整；季繳/年繳訂閱按月平均撥付，商家中途取消就停付；Theme Store 另有分潤規則 — [SHOPLINE Developer Services Agreement](https://developer.shopline.com/docs/apps/get-started/shopline-developer-services-agreement)
- 第三方（Hookdeck）整理的 webhook：HMAC-SHA256 簽章（`X-Shopline-Hmac-Sha256`）、`X-Shopline-Topic`、topics 如 orders/create、products/update、customers/create、app/uninstalled（**看起來是全球 myshopline 平台的格式，不一定適用台灣**） — [Hookdeck：Guide to SHOPLINE Webhooks](https://hookdeck.com/webhooks/platforms/guide-to-shopline-webhooks-features-and-best-practices)
- 澳洲 SHOPLINE 合作頁：Integration Partner「30% Revenue Share、Lead flow from SHOPLINE」（這是轉介/整合夥伴分潤，**不是**台灣 app 開發者分潤） — [au.shopline.com/partnership](https://au.shopline.com/partnership)

### Inferences
- 台灣 app 開發者應該走 **shopline.tw/cooperate → 聯繫 App 合作團隊 → 取得 readme.io Developer Center 存取權**，而不是 developer.shopline.com 的 Partner Portal（那是全球版）。
- 台灣端的擴充點（從文件標題推論）：Admin Open API（訂單/商品/顧客等，依 scope）、webhook、OAuth/Installation Token、Storefront API、會員身分驗證整合。**目前沒有找到**台灣端有 Shopify 那種 Theme App Extension／App Embed／Checkout Extensibility／Script Tag 的公開文件；前台注入方式（例：Zotabox 彈窗、評論牆怎麼嵌入）不明。
- 台灣商店付費 app 普遍採年費制，加上「一鍵訂閱」只涵蓋部分 app，推測**計費 API 不是所有夥伴都能用**，很多夥伴仍然自行向商家收費、另外簽約。

### Gaps
- **台灣端的分潤比例（revenue share %）、審核標準/SLA、計費 API（billing/charge）、webhook topic 清單、前台擴充點（script tag/app embed/checkout）**：都沒有公開資料，readme.io 需要密碼。建議直接洽 SHOPLINE App 合作團隊。
- open-api.docs.shoplineapp.com 和 readme.io 哪個是現行版本不明（readme 部分頁面快照約 382 天前）。

---

## Q5. 有關台灣商家數、App 商店成長計畫、開發者獎勵的公開說法（2025–2026）

### Takeaway
找不到 SHOPLINE 台灣商家總數的可靠公開數字。官方公布的生態系統指標：**截至 2025 年底有 80+ 合作夥伴、近 200 項擴充功能**、夥伴服務客戶數成長 300%；2026 上半年客戶 GMV 年增 20%（約電商大盤的 2.5 倍）。2026 年戰略重心是 **AI Ready 與官方 MCP**，而不是擴大第三方 app 商店。

### Cited Findings
- 截至 2025 年底，SHOPLINE 開放生態圈累積超過 80 間合作夥伴，上架近 200 項擴充功能，商家可在後台「一鍵訂閱」；標題稱「攜手夥伴拓展服務助客戶數成長 300%」 — [Reddoor 轉載：SHOPLINE 2025 開放生態成果回顧](https://blog.reddoor.com.tw/shopline-2025-ecosystem-reddoor/)
- 數字不一致：2025 白皮書相關內容稱「已上架超過 200 款」，2025 年底回顧則寫「近 200 項」；tesa 文章稱有單一合作夥伴業績年增 3 倍、2025 年商家 GMV 逆勢成長 13% — [tesa：SHOPLINE 商家 GMV 逆勢成長 13%](https://www.tesa.center/blog/posts/shopline2025)；[SHOPLINE Blog：2025 白皮書](https://blog.shopline.tw/shopline-2025-whitepaper/)
- 2024 年：社群購物業績成長 56%、98% 消費來自會員訂單（白皮書） — [INSIDE：SHOPLINE 全方位零售白皮書](https://www.inside.com.tw/article/37660-shopline-2025)
- 2025 年品牌升級，定位「全方位零售整合專家」 — [經濟日報](https://money.udn.com/money/story/5635/8576177)
- 2026 上半年客戶 GMV 年增 20%，約電商大盤的 2.5 倍；官方 MCP 自 6 月推出後，活躍品牌數平均每週成長 45%，活躍品牌 GMV 成長比未使用者高近 70%；全球商家 AI 渠道流量 PV 年增 15 倍、訂單 35 倍；對近 300 個品牌客戶的調查顯示 85% 尚未導入 AI（以上都是公司自行公布） — [SHOPLINE Blog：2026 AI Verse Day](https://blog.shopline.tw/shopline-2026-ai-verse-day/)；[數位時代](https://www.bnext.com.tw/article/92682/stwv8x9q)；[工商時報 2026-10-18](https://www.ctee.com.tw/news/20261018700442-430502)
- 2026-05：SHOPLINE 和三大夥伴發布《AI 零售趨勢報告》 — [工商時報 2026-05-28](https://www.ctee.com.tw/news/20260528702010-430503)
- 開發者獎勵：官方說法只有「客戶轉介、技術文件、教育訓練工作坊、技術支援、最快一週上架」，沒有找到現金獎勵、免抽成期之類的開發者 incentive — [SHOPLINE 新聞：Partner Summit 2024](https://shopline.tw/news/shopline-partner-summit-2024)

### Inferences
- 生態系統規模（80+ 夥伴、約 200 項）在 2024 到 2025 年**沒有明顯成長**（2024 年已經是「近 200」），代表商店擴張速度放緩；2026 年資源轉向 AI/MCP。對新進開發者來說，競爭者少，但平台主動推廣的力道可能也有限。
- SHOPLINE 官方 MCP 與 Open API 結合 AI Agent，可能會讓「AI 型 app」（自動上架、客服、數據分析）成為平台鼓勵的新方向（推論）。

### Gaps
- 台灣商家數（例如「X 萬家品牌」）：搜尋找不到 2025–2026 年的可靠官方數字。
- 2026 年的 App 商店專屬成長計畫、開發者大會、獎勵方案：都沒有找到。
