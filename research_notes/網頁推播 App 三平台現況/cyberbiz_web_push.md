# CYBERBIZ 網頁推播（Web Push）現況：App Market 與原生功能（查核日 2026-11-30）

> 範圍與定義：本檔說的「web push／網頁推播」指 **Push API + service worker 的瀏覽器推播**。消費者在瀏覽器「允許通知」提示按下同意後，即使關掉商店分頁也收得到。以下幾種**不算**：LINE OA 推播（台灣常見，也叫「推播」）、品牌 APP 原生推播、SMS／Email／EDM、站內彈窗或「即時購買通知」這類 on-site 元件。
> 資料來源：
> - (a) 已下載的 CYBERBIZ App Market 官方 API 全量 222 筆詳情 JSON（`api-appstore.cyberbiz.io/api/applications/{uuid}`，即 appmarket.cyberbiz.io App 頁顯示的內容），本機以 `python3 -I` 解析。
> - (b) 本輪 2026-11-30 從 www.cyberbiz.io 的 WordPress REST API 抓的官網、部落格頁面（原始檔存於 scratchpad `webpush_cyberbiz_raw/`）。
> - (c) appmarket.cyberbiz.io 夥伴後台 JS chunk。
> - (d) OmniSegment 公開 API 文件 wiki（GitHub，git clone）。
> - (e) WebSearch 摘要。help.cyberbiz.io、cio.com.tw、reddoor.com.tw、omnisegment.com 在本環境**無法直接連線**，這些來源的內容只取自搜尋摘要，引用處會註明「（搜尋摘要）」。
> - App 頁 URL 格式：`https://appmarket.cyberbiz.io/application/{uuid}`。

## Q1. 10 款關鍵字命中 App ＋其他提到 通知／notification／瀏覽器／訂閱 的 listing：各是哪一種「推播」？

### Takeaway
在 222 筆 listing 全文（名稱、短描述、描述 HTML、feature_highlight）中，**沒有任何一筆**出現「網頁推播／瀏覽器推播／瀏覽器通知／Web Push／browser／notification（英文）／PWA／service worker／OneSignal／FCM／小鈴鐺」。
- 10 款「推播／push」命中的 App 中，**7 款是 LINE OA 推播**（含 LINE＋SMS 組合）。
- 2 款是 CDP 的「推播訊息」，listing 沒寫渠道。其中 OmniSegment 在 App Market 外確有 web push 功能，但 listing 本身沒寫；Eagleeye 官方渠道不含 web push。
- 1 款（Hello EC）的「推播」指 KOL 推廣，與通知無關。
- 其他 30 筆「通知／訂閱」命中都屬於：給商家的系統通知、LINE／簡訊／Email 通知、站內社會認同元件，或訂閱制計價。

### Cited Findings
**判讀方法**
- 以 regex 掃 222 筆詳情 JSON。「推播|推送|push」命中 10 款（與協調者清單相同）；擴大到「通知|訂閱|瀏覽器|browser|notification|APP」共命中 41 款。再以「網頁推|瀏覽器|browser|PWA|OneSignal|web push|桌面通知|推播通知|FCM|Firebase|iZooto|PushEngage|小鈴鐺|service worker|訂閱通知|品牌APP|App推播|手機APP」做負向檢查，**命中 0 筆**。依據為 [App Market API 清單](https://api-appstore.cyberbiz.io/api/applications?per_page=100&page=1)；各詳情見下表 URL。

**10 款命中 App 判定表**（plans 代碼：TW+/G = 企業版、高手 plus、進階 plus、專業 plus、Global Business、Global Advanced；TW+ = 不含 Global）

| App（partner） | type | 方案 | 價格（listing 原文） | 「推播」原文證據 | 判定 |
|---|---|---|---|---|---|
| [漸強實驗室 - 全方位電商 AI 助理](https://appmarket.cyberbiz.io/application/a8a8583c-a842-471f-b8df-ebd1fd6aa4f1)（Crescendo Lab） | oauth | TW+/G | 「限時優惠價 3,000！（原價 6,000）」，未寫週期；LINE 通知型訊息「需另儲值訊息點數」 | 「透過 LINE、通知型訊息、及簡訊的自動通知推播」「透過 LINE Push -> LINE PNP -> SMS」 | **LINE 推播**（LINE OA push＋LINE PNP 通知型訊息＋SMS 備援），非 web push |
| [12CM-LINE全服務解決方案](https://appmarket.cyberbiz.io/application/d5938fba-87fe-48b9-a862-936fda980f54)（12CM） | referral（導到 12cm.com.tw/contact） | TW+/G | 未標價，簽報價單／合約 | 「精準推播、深度互動」「即時通知、Beacon 技術」「協助送件LINE」 | **LINE 推播**（LINE 官方服務代理），非 web push |
| [OmniSegment CDP｜行銷自動化工具](https://appmarket.cyberbiz.io/application/d481ff43-5d6d-4ac6-85b2-1ffbe509e793)（beBit TECH） | oauth | TW+/G | 未標價；新用戶填表寫「CYBERBIZ介紹」享平台限定折扣 | 「【全渠道行銷連續推播】：LINE、Email、EC官網、APP、FB Messenger、門市購物」 | **多渠道 CDP**。listing 未寫 web push（「EC官網」語意不明）。App Market 外有 web push 功能，見 Q2 |
| [Omnichat 全通路會員模組](https://appmarket.cyberbiz.io/application/b720cc0f-6821-492d-8e39-7716706d4457)（Omnichat） | oauth | TW+/G | 「12/31 前啟用，即享限時優惠價 30,000（原價 50,000）」。listing 最後更新 2024-03-20，期限應已過 | 「應用資料作為『推播受眾篩選條件』」「LINE 官帳就是你的會員卡」「別再苦苦強求 APP 下載」 | **LINE／FB Messenger／IG 對話推播**，非 web push |
| [CYBERBIZ-AUTOMATION](https://appmarket.cyberbiz.io/application/d33112fa-abb6-4acb-8a80-5b06fb2e62bc)（CYBERBIZ 自製） | oauth | TW+（不含 Global） | 未標價 | 「Step 5. 設定您要推播的訊息文案及短網址」 | **SMS／EDM／LINE OA**（見 Q3），非 web push |
| [Shark Tank ｜ LINE 相關服務經營](https://appmarket.cyberbiz.io/application/0702d39f-a369-464c-a072-c0ca392c8960)（克剛有限公司） | referral | TW+/G | 未標價（填表） | 「顧客關係管理: 聊天機器人應用、推播訊息、購物功能整合」（指 LINE） | **LINE 推播代操服務** |
| [Eagleeye CDP顧客數據平台](https://appmarket.cyberbiz.io/application/fac140c7-7c38-4f79-b060-a7519e99682e)（Eagleeye／紅門互動，reddoor.com.tw） | oauth | TW+/G | 未標價 | 「根據不同受眾與行銷劇本，發送個人化推播訊息精準觸擊」，未寫渠道 | **CDP 多渠道**（官方渠道 Email／SMS／LINE／APP，見 Q2），非 web push |
| [GOSU PARTY｜增粉模組](https://appmarket.cyberbiz.io/application/234ba414-5672-401b-9063-d904f62c998a)（GOSU） | referral（anyong.com.tw 表單） | TW+/G | 未標價 | 「減少推播成本：每日打卡獎勵機制，讓 LINE 好友主動回訪」 | **LINE OA 經營模組**；「推播成本」指 LINE 訊息費 |
| [ChiChat](https://appmarket.cyberbiz.io/application/1c754a45-a764-41a6-bd18-8cdaea73d602)（OneAI） | oauth | TW+/G | 「成果報酬制，零風險合作」 | 「AI 彈窗攔截離站流量，自動分眾推播」「串接 CYBERBIZ 資料，LINE CRM 零距離」 | **站內彈窗＋LINE CRM**（推測經 LINE 推播），listing 無 web push 證據 |
| [Hello EC](https://appmarket.cyberbiz.io/application/776b07c1-069b-4219-9d1d-bd83efbfdb87)（HelloEC） | referral（Google 表單） | TW+/G | 未標價 | 「行銷素材執行：海外新聞稿發佈/KOL推播/部落客推廣」，主體是亞馬遜代營運 | **非通知**；「推播」指 KOL 推廣 |

**其他「通知／訂閱／推送」命中 listing**（全部不是 web push）
- [Zotabox: All in One Marketing](https://appmarket.cyberbiz.io/application/212e3976-c87d-4908-b1df-d32a2f693bd6)（oauth，TW+/G，「歡迎免費安裝」）：「即時購買通知與社群口碑消除新客疑慮」「離站彈窗」。屬於**站內 social-proof 元件**。
- [Livebuy 智慧點播購物](https://appmarket.cyberbiz.io/application/ff76f230-0a59-44b5-9e67-00727e2c9e57)（oauth）：「購物車再行銷，一鍵通知顧客結帳」，**渠道未寫**，全文沒有瀏覽器推播字眼。
- [SOOCKER LINE 官方帳號導購](https://appmarket.cyberbiz.io/application/c4f324fb-4116-4e9a-afce-90836f69df10)（oauth）：「訂單成立及出貨時，好友即時收到 LINE 通知」。屬 **LINE**。
- [MantaGO](https://appmarket.cyberbiz.io/application/b10a4a32-3789-4117-b5fa-29e4defbffe9)（oauth）：feature「訂單通知」「客戶對話管理」。屬 **AI 客服／對話**。
- [知識科技｜Google Maps預訂付款系統](https://appmarket.cyberbiz.io/application/5dfdaa17-ba51-45a4-b15b-9c9acf0eb8e3)（referral）：「消費者端除了有簡訊及信箱通知外，也會即時在Line收到完成預訂通知」。屬 **SMS／Email／LINE**。
- [痞客邦精準導彈](https://appmarket.cyberbiz.io/application/64b63bb0-3639-4b4a-b544-0a5257c277da)（referral）：「讓產品在相關文章中精準推送」。屬**原生廣告版位**。
- 給**商家**的系統通知（與消費者推播無關）：
  - [ORCA](https://appmarket.cyberbiz.io/application/3de6f1a2-f2ba-46c6-bc23-39b4c9d2e186)：「發送通知信給商店管理員」
  - [CYBERBIZ CHANNEL BRIDGE](https://appmarket.cyberbiz.io/application/eb67e6a5-d38f-4a86-a1a4-8d5727dae0db)：授權到期「提醒通知」
  - [AdChief](https://appmarket.cyberbiz.io/application/8bfd6a4a-74b0-4106-904c-4fbc7db5c58d)：「主動寄信通知您」
  - [TD 圖靈數位](https://appmarket.cyberbiz.io/application/f9c7e75d-afec-475e-94d0-58a10eb83712)：「數據管家通知」
  - [QSearch](https://appmarket.cyberbiz.io/application/f2b4271f-a42c-428a-8699-672475c89c1e)：「即時寄送電郵或LINE通知」
  - [MAKE 自動化流程串接](https://appmarket.cyberbiz.io/application/0c1849ea-f3df-4844-807f-992706723891)：「可以透過 Line 介面控制及接收訊息」
  - [SOOCKER 好友推薦](https://appmarket.cyberbiz.io/application/43e39ef0-80ee-4a1a-a891-2b3623ee2e8d)：「顧客完成推薦，系統即時通知」
  - [104人力銀行](https://appmarket.cyberbiz.io/application/f00961d5-f1a1-4220-8dc8-e6f733fda6a2)：「以電話或Email通知結果」
  - 12CM 熟客成長方案／圖文選單Plus：「教育訓練通知安排」
- 「訂閱」命中的 listing 都與通知無關：
  - [Benchmark 滿客郵件](https://appmarket.cyberbiz.io/application/5967be50-ef48-4956-a7a5-e837b142fc74)：「透過訂閱表格增加名單」，指 **Email 名單**
  - [露天導購](https://appmarket.cyberbiz.io/application/288813dc-2798-491c-a552-0db2af3e2ed5)：「訂閱費：600元/30日」
  - [Atelli A.I.廣告投手](https://appmarket.cyberbiz.io/application/1eab1061-74ae-410e-8258-5511b20d5911)：「訂閱制不綁約」

**時效**
- 10 款命中 App 中，7 款最後更新停在 2024-03-20 或 2025-06-24。最新的是 ChiChat（2026-04-20 建立，2026-07-20 更新）。上述日期出自各 App 詳情 JSON 的 `updated_at`，見上表 URL。

### Inferences
- CYBERBIZ 生態系講「推播」時，實際上幾乎都是 LINE OA。這與台灣市場 LINE 主導的情況一致。web push 這個詞在 CYBERBIZ App Market 中**完全沒有出現**，連作為 CDP 渠道清單的一項都沒有。
- 對新進者的意涵：搜尋「推播」的商家，在 App Market 只會看到 LINE 方案。web push App 必須清楚寫出「瀏覽器推播／網頁推播（免 LINE 好友、免 APP 下載）」，才能與 LINE 推播區隔。同時也要回答「與 LINE 推播有什麼不同」這個教育成本問題。

### Gaps
- 沒有分析 listing 的 carousel 圖片。若有 App 只在圖片中寫 web push，本掃描會漏掉。
- ChiChat「自動分眾推播」實際使用的渠道沒有官方說明。依 feature「LINE CRM 零距離」推測是 LINE，未經證實。Livebuy「一鍵通知顧客結帳」的渠道也未說明。

## Q2. CYBERBIZ 上有沒有專門的 web push App？CDP（OmniSegment、Eagleeye）是否把 web push 當渠道？價格？

### Takeaway
**CYBERBIZ App Market 上沒有任何專門的 web push App**，oauth 型或 referral 型都沒有。唯一在產品層面確定有 web push 的是 **OmniSegment CDP**（beBit TECH）：2024-03 推出「網頁推播」並採用二階段訂閱，API 文件也有標準 Push API 訂閱欄位（endpoint／p256dh／auth）。不過 OmniSegment 的 CYBERBIZ listing 沒提到 web push，也沒有價格，它是要價不低、需顧問導入的企業級 CDP。**Eagleeye CDP** 的官方渠道是 Email／SMS／LINE／APP，**不含 web push**，也沒有公開價格。

### Cited Findings
**App Market 層面**
- 222 筆 listing 對 web push 相關字詞的負向掃描結果為 0。依據為 [App Market API 清單](https://api-appstore.cyberbiz.io/api/applications?per_page=100&page=1)，方法見 Q1。
- 先前的完整目錄分析（本機檔 `research_notes/Shopify 熱門 App 台灣移植機會/cyberbiz_api_full_catalog.md`，同一 222 筆母體）也把「彈窗／轉換工具」與「LINE 經營／會員 CRM」列為已有供給，沒有任何「web push」類別 — [App Market API 清單](https://api-appstore.cyberbiz.io/api/applications?per_page=100&page=1)

**OmniSegment CDP（beBit TECH）**
- CYBERBIZ listing：oauth、TW+/G。「安裝前，請先通知您的 beBit TECH 客戶成功經理」；「新用戶…填寫『CYBERBIZ介紹』，立享 CYBERBIZ 用戶專屬折扣」；渠道寫「LINE、Email、EC官網、APP、FB Messenger、門市購物」；建立 2025-03-05，更新 2025-06-24 — [OmniSegment CDP listing](https://appmarket.cyberbiz.io/application/d481ff43-5d6d-4ac6-85b2-1ffbe509e793)
- 2024-03-26 CIO Taiwan 報導 beBit TECH 推出 OmniSegment CDP「網頁推播（Web push）」功能（搜尋摘要），重點如下 — [CIO Taiwan：beBit TECH 推出網頁推播 (Web push) 功能](https://www.cio.com.tw/bebittech-launches-web-push-feature-new-marketing-experience-with-anonymous-traffic-conversion-for-brand/)
  - 訴求是匿名訪客：「匿名流量約佔整體流量超過 80%」。
  - 採「二階段式訂閱」：傳統一次性 web push 被使用者關閉後就無法再詢問；OmniSegment 讓「品牌可以在『OmniSegment CDP』後台設定再次出現訂閱通知的時間間隔」。
  - 可針對瀏覽商品頁或加入購物車的匿名訪客發送訂閱邀請；「在訪客註冊或登入成為會員後，將創建的訪客資料與正式會員資料合併」。
  - 可對註冊後未下單的會員排程推送首購優惠，也可觸及「不收 Email 或簡訊」的用戶。
  - 註：以上是廠商新聞稿式報導，成效數據沒有第三方驗證。
- OmniSegment 公開 API 文件中，Interactive Audiences Report 的每個 `cid_objects` 都含 `"webpush_info": {"endpoint", "p256dh", "auth", "expirationTime"}` 與 `"fcm_token"`。這是標準 W3C Push API 訂閱物件的欄位，證明是**真正的瀏覽器 web push**（另有 App push 用的 FCM token）。wiki 最後 commit 為 2026-07-13 — [OmniSegment API docs：Get Interactive Audiences API](https://github.com/beBit-tech/omnisegment-api-docs/wiki/Get-Interactive-Audiences-API)
- Import Audience API 有欄位 `is_subscriber_pn`：「是否訂閱推播通知」 — [OmniSegment API docs：Import Audience API](https://github.com/beBit-tech/omnisegment-api-docs/wiki/Import-Audience-API)
- OmniSegment 價格：CYBERBIZ listing 沒標價；Shopify App Store listing 寫安裝免費、可能另收費，也沒列出金額（搜尋摘要）。找不到任何公開月費 — [OmniSegment CDP & MA（Shopify App Store）](https://apps.shopify.com/omnisegment-cdp)
- 同一家 beBit TECH 另有 referral 型 listing「OmniSegment_對話型 AI 商品推薦」，要求「GTM 埋碼」。這顯示該廠商在 CYBERBIZ 的前台導入方式包含**商家自行貼碼或 GTM** — [OmniSegment_對話型 AI 商品推薦](https://appmarket.cyberbiz.io/application/f63a7870-9745-4baa-81cf-f1799da4c8b9)

**Eagleeye CDP（紅門互動 Reddoor）**
- CYBERBIZ listing：oauth、TW+/G，未標價；「發送個人化推播訊息精準觸擊」「串接各種行銷渠道，建立劇本驅動行銷自動化」；partner email 網域為 reddoor.com.tw；最後更新 2024-03-20 — [Eagleeye CDP listing](https://appmarket.cyberbiz.io/application/fac140c7-7c38-4f79-b060-a7519e99682e)
- 紅門互動官網列出的行銷自動化渠道是 Email／SMS／LINE／APP（搜尋摘要） — [Eagleeye CDP｜Reddoor 紅門互動](https://www.reddoor.com.tw/cdp/)
- SHOPLINE 應用商店的 Eagleeye 頁面列出的推播渠道是 SMS／Email／LINE（搜尋摘要） — [Eagleeye（SHOPLINE App Store）](https://apps.shopline.tw/zh-hant/apps/eagleeyecdp)
- 紅門官方部落格提到結合「簡訊、EDM…數位廣告(FB、IG、Google)、APP推播」，沒提到 web push（搜尋摘要） — [獨家解密：Eagleeye CDP 如何為品牌打造行銷生態圈？](https://blog.reddoor.com.tw/eagleeye-cdp-%E5%A6%82%E4%BD%95%E7%82%BA%E5%93%81%E7%89%8C%E6%89%93%E9%80%A0%E8%A1%8C%E9%8A%B7%E7%94%9F%E6%85%8B%E5%9C%88%EF%BC%9F-eagleeye-cdp%E7%8D%A8%E5%AE%B6%E8%A7%A3%E5%AF%86/)

**其他 CDP 與對話平台**
- Omnichat 文件的推播相關 release note 談的都是 LINE、Facebook、WhatsApp 的開啟與點擊篩選，搜尋找不到 Omnichat web push 功能（搜尋摘要） — [Omnichat Release note Apr 16, 2025](https://docs.omnichat.ai/release-note/apr-16-2025)
- Zotabox 的 CYBERBIZ listing 只列彈窗、促銷列、倒數、即時購買通知、推薦輪播。搜尋也找不到 Zotabox 的 web push 工具 — [Zotabox listing](https://appmarket.cyberbiz.io/application/212e3976-c87d-4908-b1df-d32a2f693bd6)

### Inferences
- **市場空白是確定的**：CYBERBIZ 商家目前若想要 web push，只能導入 OmniSegment 這類企業級 CDP（需顧問、無公開價、偏中大型品牌），或在 App Market 外自行找國際 SaaS（如 OneSignal、iZooto）手動貼碼。中小商家自助安裝、低價、專做 web push 的 App 目前不存在。
- OmniSegment 已在 CYBERBIZ 上架，代表它的 web push 技術上能在 CYBERBIZ 商店運作。它如何處理 service worker（見 Q4）是新進者最值得確認的競品情報。它的「二階段訂閱」（先用站內軟提示，再呼叫原生權限框）也是台灣市場已知的設計基準。
- 對新進者而言，主要競品不是 App Market 內的 web push App（不存在），而是：(1) 商家已在用的 LINE OA 推播（漸強、Omnichat、Super 8、SOOCKER 等，價格 NT$3,000 到 NT$30,000 不等）；(2) 企業級 CDP 內建的 web push 渠道。

### Gaps
- OmniSegment web push 的實際價格、是否已在 CYBERBIZ 商店實際上線、iOS Safari（需加入主畫面）支援度：查無公開資料（官網與 cio.com.tw 在本環境無法連線）。
- Eagleeye 是否有沒對外宣傳的 web push 渠道：查無資料。官方渠道清單都不含 web push。
- 沒辦法驗證是否有 CYBERBIZ 商家在 App Market 外自行使用 OneSignal 等國際 web push 服務（需要逐一檢查商店前台，本環境無法連到商店網域）。

## Q3. CYBERBIZ 原生：AUTOMATION 或後台「訊息推播」有沒有 web push？有沒有品牌 APP（推播）、價格？官方有沒有網頁推播內容？

### Takeaway
**CYBERBIZ 原生沒有 web push。**
- 後台「訊息推播」選單與 CYBERBIZ AUTOMATION 的渠道只有 **Email／EDM、SMS 簡訊、LINE OA**。
- CYBERBIZ 另有原生**品牌 APP（CYBERBIZ APP，前稱 OMO APP）**，提供 iOS／Android 原生推播（通知樣板＋活動推播）。2020 年上線時標示「搭配 POS 方案之企業版」，**沒有公開價格**。
- 官網、部落格 WordPress 搜尋「網頁推播」「推播通知」都是 **0 筆**。官方內容中沒有任何網頁推播或瀏覽器推播教學。

### Cited Findings
**AUTOMATION 與後台訊息工具**
- CYBERBIZ 官方方案比較表（2026-05-12 修改）在「站內促銷工具」列出「CYBERBIZ AUTOMATION 自動化行銷工具 Email / EDM / SMS簡訊 發送 購物車未結帳提醒」，第三方服務整合列「LINE OA 設定」等。整張表**沒有任何**推播、瀏覽器通知或品牌 APP 項目 — [CYBERBIZ 方案比較表（compare-all）](https://www.cyberbiz.io/pricing/compare-all/)
- 官方說明文件「使用 AUTOMATION 建立自動化推播流程」：依會員分群設定**簡訊、EDM、LINE OA** 三種發送流程，需 PLUS 或企業方案（搜尋摘要） — [使用 AUTOMATION 建立自動化推播流程 - CYBERBIZ DOCS](https://help.cyberbiz.io/ec/app-market/automation/automation-push-flow/)
- AUTOMATION 的 App Market listing：「Step 5. 設定您要推播的訊息文案及短網址」「ORFM 會員智慧分群模型」；方案為 enterprise、master_plus、advance_plus、boss_plus（不含 Global）；未標價 — [CYBERBIZ-AUTOMATION listing](https://appmarket.cyberbiz.io/application/d33112fa-abb6-4acb-8a80-5b06fb2e62bc)
- 官方 FAQ「訊息推播」（2022-08-04 修改）：
  - 後台側邊欄「訊息推播」下有「簡訊通知樣板」「Email通知樣板」「簡訊發送（顧客群組／手動／匯入 Excel）」。
  - 「Email系統發送的通知信不會收取任何費用唷，但如果是發送EDM的話，則需要費用。發送50封收取一點CYBER幣，一點CYBER幣等同於一元」。
  - 來源：[FAQ_訊息推播 - CYBERBIZ 電商部落格](https://www.cyberbiz.io/blog/lp_faq-message/)
- LINE 推播需要會員透過 LINE 快速登入或綁定官網帳號，費用依 LINE 官方帳號訊息方案計；「發送 LINE 加入好友邀請」主要提供企業版（搜尋摘要） — [LINE OA 分眾訊息推播](https://www.cyberbiz.io/support/?p=25964)；[發送 LINE 加入好友邀請 - CYBERBIZ DOCS](https://help.cyberbiz.io/ec/notifications/send-line-friend-invitation/)
- 方案介紹頁（2026-05-04 修改）每個方案都列「會員管理與推播」，但沒說明渠道。專業版 NT$2,500／月（年繳 NT$2,250／月）、進階版 NT$4,500（年繳 3,920）、高手版 NT$6,000（年繳 5,400）、企業版年繳 NT$40,000＋開辦費 NT$49,000、交易費 3% 起 — [CYBERBIZ 方案介紹 lp_pricing](https://www.cyberbiz.io/lp_pricing/)
  - 注意：這頁的方案名稱是舊制（無「+」）；App Market 的方案代碼是 plus 制。第三方評測引用 2026-11 官方主方案頁，價格為專業版+ NT$28,350／年、進階版+ NT$49,350、高手版+ NT$68,040、企業版 NT$43,000＋開辦費 NT$53,550（搜尋摘要；含稅、未稅口徑不一） — [hotels.com.tw CYBERBIZ 2026 評測](https://hotels.com.tw/cyberbiz-review-guide/)

**站內彈窗（on-site，非 web push）**
- 新版型原生「彈跳視窗」用瀏覽器 localStorage 記錄，24 小時或關閉瀏覽器後清除再跳出。這是 on-site 彈窗，不是推播 — [FAQ_網站外觀](https://www.cyberbiz.io/blog/lp_faq-themes/)

**品牌 APP（CYBERBIZ APP／OMO APP）**
- 2020.08 產品更新：「【APP】通知樣板 手機直接推播，促銷資訊不掉球……除了原本就有支援的 Email 通知樣板與簡訊通知樣板之外，現在 OMO APP 也推出通知樣板功能……透過 APP的渠道，與消費者進行溝通。支援：搭配 POS 方案之企業版」；同期上線「【APP】商品掃碼功能」 — [2020.08 產品最新動態](https://www.cyberbiz.io/blog/aug-2020-%e7%94%a2%e5%93%81%e6%9b%b4%e6%96%b0%e7%b4%80%e9%8c%84/)
- 說明中心（搜尋摘要）：
  - 後台路徑「APP 功能 → APP推播通知設定 → 通知樣板」，可開關訂單成立、付款成功、貨到、會員生日紅利、優惠券到期等自動推播。
  - 「活動推播列表」可設定標題、內容、圖片、導向頁，對象可選全部會員、會員分群或匯入 Excel。
  - 來源：[CYBERBIZ APP 核心功能導覽 - CYBERBIZ DOCS](https://help.cyberbiz.io/ec/app/cyberbiz-app-feature-overview/)；[App 通知設定教學文件](https://www.cyberbiz.io/support/?p=7978)
- 上架 iOS 需由品牌自行申請 Apple 開發者帳號並授權 CYBERBIZ；Android 由 CYBERBIZ 提供 Google Play 帳號（搜尋摘要） — [CYBERBIZ APP 建置與管理 - CYBERBIZ DOCS](https://help.cyberbiz.io/ec/app/setup-cyberbiz-app/)
- OMO 解決方案頁（2026-09-18 修改）在整合方案中列「CYBERBIZ POS、STORE PAL 門市助理、NOW! 快速到貨、TICKET 電子票券、SMART STORE、LINE深度整合 — 品牌APP」 — [OMO線上線下整合](https://www.cyberbiz.io/solution/omo/)
- **價格**：官網方案頁、比較表、OMO 頁都沒有品牌 APP 的價格。搜尋也找不到報價 — [CYBERBIZ 方案比較表](https://www.cyberbiz.io/pricing/compare-all/)；[OMO線上線下整合](https://www.cyberbiz.io/solution/omo/)
- CYBERBIZ 自家部落格對品牌 APP 的態度保留：建置成本「數萬元到百萬元不等」，「消費者下載意願極低」，並建議多數品牌先做好行動網站與會員制度 — [【電商百問30】有需要做網店平台APP嗎?](https://www.cyberbiz.io/blog/%e7%b6%b2%e5%ba%97%e5%b9%b3%e5%8f%b0app/)

**官方內容中的「網頁推播／瀏覽器推播」**
- 以 2026-11-30 的 WordPress REST 搜尋：
  - www.cyberbiz.io 主站「網頁推播」「推播通知」各 0 筆；「瀏覽器」只命中隱私權政策與發佈會頁。
  - 部落格「網頁推播」0 筆；「瀏覽器」命中的 22 筆是 SEO、SSL、網站速度等文章，沒有推播主題。
  - 部落格「推播」命中 80+ 篇，內容是 LINE、EDM、簡訊、APP、OMO。
  - 來源：[www.cyberbiz.io WP search API](https://www.cyberbiz.io/wp-json/wp/v2/search?search=%E7%B6%B2%E9%A0%81%E6%8E%A8%E6%92%AD)；[部落格 WP search API](https://www.cyberbiz.io/blog/wp-json/wp/v2/search?search=%E7%B6%B2%E9%A0%81%E6%8E%A8%E6%92%AD)
- WebSearch「CYBERBIZ 網頁推播 瀏覽器通知」只回傳一般性 web push 文章（web.dev、EngageLab），沒有任何 CYBERBIZ 官方頁 — [web.dev：所有新式瀏覽器都支援推播通知](https://web.dev/blog/push-notifications-in-all-modern-browsers?hl=zh-tw)
- 最近一次官方產品發佈會「FUTURE RETAIL 2027」（原訂 2026-11-25）主打 AI DATA、AI 智慧成單、跨境，議程中沒有推播相關產品。該活動已於 2026-11-13 公告延期 — [FUTURE RETAIL 2027 CYBERBIZ 產品發佈會](https://www.cyberbiz.io/future_retail/2027_new/)

### Inferences
- CYBERBIZ 的原生推播策略是「LINE OA＋SMS／EDM＋（企業級）品牌 APP」，沒有 web push。這留下一個中間層缺口：非 LINE 好友、不下載 APP 的匿名或輕度訪客，目前沒有低成本的再接觸渠道。
- 品牌 APP 限企業版搭配 POS（2020 年資訊）且無公開價，中小商家實際上拿不到「原生推播」。這一點可作為 web push App 的定位論述：「不用做 APP 也能推播」，CYBERBIZ 自家部落格也承認 APP 下載意願低。
- 也要注意，CYBERBIZ 未來可能把 web push 做成原生功能（如同 2020 年把推播加進 APP）。目前沒有任何跡象，但這是平台風險。

### Gaps
- CYBERBIZ APP 的現行方案條件與價格（2020 年後是否放寬到 plus 方案、是否另收年費）：help.cyberbiz.io 在本環境無法連線，搜尋摘要沒有價格。
- SMS 每則價格、AUTOMATION 是否另收費：查無公開數字。

## Q4. 技術可行性：CYBERBIZ 能否讓 App 或商家在商店根目錄放檔案（service worker）？廠商怎麼繞過？

### Takeaway
**沒有找到任何證據顯示 CYBERBIZ 讓 App 或商家在商店網域根目錄放置任意檔案**（如 `/sw.js`、`/manifest.json`、自訂 robots.txt）。
- 夥伴後台的店面注入機制（`js-event`／`theme-section`）只能上傳 `.js` entrypoint 到 CYBERBIZ 的附件儲存，沒有 service worker、manifest 或 app proxy 欄位。
- 商家端只能透過主題 CSS/HTML 編輯器改 Liquid 樣板。官方網站驗證流程刻意用 meta tag 或 DNS TXT，**不用上傳根目錄檔案**。這是平台不提供根目錄檔案託管的間接證據。
- 可行的繞道是：讓商家把**子網域**（DNS 由商家管理）指到廠商主機，在子網域用 popup／新視窗完成訂閱；或者向 CYBERBIZ 爭取平台級支援。OmniSegment 實際採用哪種方式不明。

### Cited Findings
**夥伴 App 店面注入機制**
- App Market 夥伴後台 App 設定的 appType 有 `OTHER`／`JS`／`SECTION`（即先前發現的 other／js-event／theme-section）。entrypoint 欄位是 `<input type="file" accept=".js">`，有檔案大小上限，透過附件 API 以 `{file, folder:"entrypoint"}` 上傳並取得 `entrypointAttachmentUuid`。
- 同一 chunk 中**沒有** service worker、manifest、proxy、子路徑或網域託管相關欄位：grep「proxy|worker|manifest」只命中 OAuth 授權 URL `https://${shopCyberbizDomain}/admin/oauth/authorize` 與 UI 元件。
- 其餘設定只有 callbackUrl、authorizationUrl、webhookUrl、referralUrl、API scopes、webhook events。
- 來源：[partner settings chunk](https://appmarket.cyberbiz.io/_next/static/chunks/pages/partner/applications/settings/%5BappId%5D-b24279f981ea9e8e.js)

**商家端與官方文件**
- 官方開發文件（Notion）說明 API endpoint `https://app-store-api.cyberbiz.io/` 由所有商家共用，開發者須到 partner.cyberbiz.io 註冊建立 App，內容以 OAuth、scope、webhook 為主（搜尋摘要）。沒找到 storefront script 或檔案託管文件 — [CYBERBIZ Notion：OAuth](https://cyberbiz.notion.site/OAuth-006d6e58ca8d4cd6b03ffc32556bd1b0)；[CYBERBIZ Notion：API](https://cyberbiz.notion.site/3f65a608d6ee4f828239c72278904a83)
- Google Search Console 驗證：官方教學選「HTML 標記」，把 meta 代碼貼進「網站外觀」>「套版主題管理」>「CSS/HTML 編輯器」> `theme.liquid` 的 `<head>`，**不是上傳 HTML 驗證檔**（搜尋摘要） — [註冊並驗證 Google Search Console - CYBERBIZ DOCS](https://www.cyberbiz.io/helpcenter/?p=3375)
- Facebook 網域驗證：官方建議用 DNS TXT 記錄（主機名稱 @）（搜尋摘要） — [設定 FBE 網域驗證 - CYBERBIZ DOCS](https://www.cyberbiz.io/support/?p=13973)
- Favicon 也是在「拖拉版型 → 全站設定 → 網頁圖示 Favicon」設定，不是放根目錄檔案 — [FAQ_網站外觀](https://www.cyberbiz.io/blog/lp_faq-themes/)
- 開發者心得（Threads，非官方）：
  - CYBERBIZ 使用 Shopify Liquid，「許多 Code 用自製的程式碼包起來了，所以有許多地方的程式商家是改不到的」，「沒有提供開發者工具以及完善的開發者文件」。
  - 檔案上傳「不能超過 2MB」，大圖會被壓縮。
  - API & Webhook 屬「Plus」功能，需付訂單抽成（企業版 5%、其他 1%）。
  - 來源：[@koumarke Threads 貼文](https://www.threads.com/@koumarke/post/DIDm57Rz_Fc)
- 第三方廠商在 CYBERBIZ 的前台導入方式多為**貼碼到主題或用 GTM**：
  - OmniSegment 對話推薦「僅需進行 GTM 埋碼」 — [OmniSegment_對話型 AI 商品推薦](https://appmarket.cyberbiz.io/application/f63a7870-9745-4baa-81cf-f1799da4c8b9)
  - AdChief「第一步是埋入 AdChief 的追蹤碼」 — [AdChief](https://appmarket.cyberbiz.io/application/8bfd6a4a-74b0-4106-904c-4fbc7db5c58d)
  - Omnichat 文件設有 CYBERBIZ 專屬安裝頁；Shopify 版做法是把 JS 貼進 `theme.liquid`，無法安裝時建議改用 GTM（搜尋摘要） — [Omnichat：CYBERBIZ 安裝 Omnichat](https://docs.omnichat.ai/features/tong-xun-qu-dao/wang-zhan-dui-hua-cha-jian/install/cyberbiz-an-zhuang-omnichat)；[Omnichat：Shopify 安裝](https://docs.omnichat.ai/features/tong-xun-qu-dao/wang-zhan-dui-hua-cha-jian/install/shopify)
- 商家可管理自有網域（CYBERBIZ 有「網域管理」文件），FB 驗證也要求商家自行加 DNS TXT。這代表商家**有能力設定 DNS 記錄**，例如新增子網域 CNAME — [網域管理 - CYBERBIZ DOCS](https://www.cyberbiz.io/support/?p=140)
- Web 標準限制：service worker 預設 scope 是 worker 檔案所在目錄，且必須以 HTTPS 從同源提供 — [MDN：Using Service Workers](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorker_API/Using_Service_Workers)；使用推播訊息必須使用 service worker — [web.dev：推播通知（zh-TW）](https://web.dev/blog/push-notifications-in-all-modern-browsers?hl=zh-tw)

### Inferences
- **技術上的關鍵瓶頸**：`js-event` 可以把 JS 注入店面，因此可以顯示軟提示、呼叫 `Notification.requestPermission()`。但 `navigator.serviceWorker.register()` 需要一支同源 JS 檔。entrypoint 存在 CYBERBIZ 附件儲存，推測是另一個 CDN 網域，跨源無法註冊。Liquid 主題的 asset 通常也走 CDN，推測情形相同。若無同源 SW，**無法在商店主網域取得 web push 訂閱**。
- 可能的路徑（皆為推論，未驗證）：
  1. **子網域方案**：商家把 `push.brand.com.tw` 之類 CNAME 到廠商，SW 放在子網域。訂閱權限屬於子網域 origin，必須用 popup／新視窗做二段式訂閱（OneSignal、iZooto 等對無法放檔案的平台常用此法）。缺點是轉換率較低，且 iOS Safari 只支援加入主畫面的 PWA，子網域方案在 iOS 上幾乎不可行。
  2. **廠商自有網域 popup**：例如 `brand.vendor.com`，商家不必設 DNS，但通知來源會顯示廠商網域，品牌感差。
  3. **向 CYBERBIZ 爭取平台支援**：由 CYBERBIZ 在商店根路徑代理一支 SW（類似 Shopify 對特定 App 的做法）。目前夥伴後台沒有這種欄位，需要商務談判。
  4. **商家貼碼**：只能貼 `<script>`，無法建立根目錄 `.js` 檔，所以不能解決 SW 問題。
- OmniSegment 已在 CYBERBIZ 上架又有 web push，它若能在 CYBERBIZ 主網域運作，代表 CYBERBIZ 可能私下提供了路徑或代理；若沒有，它大概用子網域或 popup。實地檢查一家 OmniSegment＋CYBERBIZ 商店的 DevTools（Application → Service Workers）就能回答，建議作為下一步驗證。
- 對「同時做 CYBERBIZ 與 SHOPLINE」的公司來說，CYBERBIZ 的可行性風險顯著高於有正式 App 機制的平台。建議在投入前先向 CYBERBIZ 夥伴窗口（partner.cyberbiz.io）確認：能否在商店網域根路徑提供 SW 檔，或是否有 app proxy 機制。

### Gaps
- **沒有直接驗證**：本環境只允許連線 appmarket／api-appstore／www.cyberbiz.io，無法打開任何 CYBERBIZ 商店前台，去檢查 `/robots.txt`、`/sw.js`、`/manifest.json` 是否存在、能否自訂，或主題 asset 的實際網域。
- 搜尋摘要提到有第三方 SEO 部落格說 91APP、CYBERBIZ、SHOPLINE「不一定具備設定 robots.txt 的功能」，但未能確認出自哪篇文章，也沒有官方文件佐證，因此只列為未證實。
- 沒有找到 CYBERBIZ 官方關於「自訂檔案」「上傳檔案到根目錄」「PWA」「service worker」的任何文件（正面或負面都沒有）。help.cyberbiz.io 無法直接搜尋。
- OmniSegment 在 CYBERBIZ 上的 SW 部署方式未知，wiki 中沒有 service worker 或安裝說明。
