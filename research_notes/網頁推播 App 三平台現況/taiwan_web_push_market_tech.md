# Taiwan Web Push (網頁推播 / 瀏覽器推播) for E-commerce: Vendors, Effectiveness, Technical Constraints (as of 2026-11)

> Scope: "web push" here means W3C Push API + service worker browser notifications that a shopper opts into via the browser's "Allow notifications" prompt. LINE OA messages and native app push (91APP / CYBERBIZ APP / SHOPLINE Shopper App) are treated separately, as comparison channels.
>
> **Method caveat (important for the writer):** In this session, direct page fetches to external hosts (gs.statcounter.com, pushengage.com, cio.com.tw) were blocked by the network sandbox. Every figure below comes from search-engine extracts of the cited pages. The URL is the page the figure came from, but I could not open it to re-read it. StatCounter in particular publishes the same chart under many URL variants with different capture months, so check its figures on the live site before quoting them as exact.

## Q1. Who sells web push to Taiwan e-commerce (global and local), who are their Taiwan customers, and what does it cost?

### Takeaway
Few vendors sell web push as a standalone product in Taiwan. The only sizeable local specialist is 禾多移動 AviviD.ai (Likr 來客推播), which blends web push with a cross-site push-ad network. Elsewhere, web push is one channel inside an enterprise CDP or marketing-automation suite: Insider One, Appier AIQUA and beBit TECH OmniSegment. SMB merchants otherwise use global self-serve tools such as OneSignal, Webpushr, PushEngage, iZooto and Brevo PushOwl, which are priced in US$ and are not localized for SHOPLINE or CYBERBIZ. I found no NT$-priced, self-serve web push SaaS built for Taiwan SMB store-builder merchants.

### Cited Findings

**Market structure (older, undated source)**
- An undated Medium overview says the vendors "used by more Taiwan brands" are Insider, OneSignal, 禾多移動 and Appier. It names OneSignal, iZooto, 禾多移動 and PushEngage as the pure web-push specialists. — [Jayson Chen, Medium](https://medium.com/@jaysonchentw/web-push-%E7%B6%B2%E9%A0%81%E6%8E%A8%E6%92%AD%E5%B7%A5%E5%85%B7%E4%BB%8B%E7%B4%B9%E5%92%8C%E6%AF%94%E8%BC%83-aa339f624dfb) (date not shown; likely several years old)

**Local and regional vendors**

- **禾多移動 AviviD.ai / Likr (Taiwanese; founded 2013)**
  - **Product:** the "AviviD 網頁推播廣告" is a web-push ad network that carries ads inside web push to subscribers across partner media sites. "Likr 多渠道推播大師" retargets via LINE, SMS, email, app and web push. The admin backend is branded "Avivid推播系統" and tells merchants to remove other third-party push code before installing. — [avividai.com](https://www.avividai.com); [Likr admin login](https://master.likr.com.tw/admin/public/login); [avividai.com/services-3](https://www.avividai.com/services-3)
  - **Scale (company claims, inconsistent across pages):**
    - 2,600萬+ unique subscribers, 6,600萬+ total subscriptions and 314億+ pushes per month. Another page says 400+ media sites and 6,000萬 subscribed devices. — [avividai.com](https://www.avividai.com); [avividai.com/adtech](https://www.avividai.com/adtech)
    - The "來客推播" page says Taiwan has "超過1000萬訂閱戶". — [likr.com.tw 來客推播](https://www.likr.com.tw/likr_web/public/push_online_service)
    - Says it serves 600+ brands and expanded to Southeast Asia in 2022. — [futurecommerce.tw vendor page 2024](https://www.futurecommerce.tw/2024/vender/106)
  - **Funding:** "數百萬美元" investment from 全家 and 富邦 in 2023. The "LRMN" (Likr/LBS Retail Marketing Network) brand launched in 2024. — [INSIDE](https://www.inside.com.tw/article/31865-avividai); [AviviD 公司發展](https://www.avividai.com/about/development)
  - **Named e-commerce clients:** ONE BOY, 全家便利商店, 民視集團, 愛上新鮮, 星球爆米花, 卡滋爆米花. — [INSIDE](https://www.inside.com.tw/article/31865-avividai) (article ~2023)
  - **Media integrations:** 鏡週刊 (mirror-media) source code has a PR about restoring its "AviviD/Likr script integration" (likrNotification). — [GitHub mirror-media/Adam PR #1680](https://github.com/mirror-media/Adam/pull/1680) (date not verified)
  - **Pricing (old):** e-commerce system rental at a flat NT$6,000/month. The article said there were about 20+ e-commerce clients at the time. — [數位時代 54533](https://www.bnext.com.tw/article/54533/avivid-ai) (an older article, probably around 2019; current pricing not public)
  - **Performance claims (vendor, unverified):**
    - The COO says plain broadcast push CTR has fallen to "1%多", while Likr AI targeting can reach about 5%. — [數位時代 56866](https://www.bnext.com.tw/article/56866/likr-ai-push)
    - 愛上新鮮 spent under NT$40k over 8 months and generated over NT$2M in revenue (ROAS >55×). — [數位時代 56866](https://www.bnext.com.tw/article/56866/likr-ai-push)

- **beBit TECH (微拓科技) OmniSegment CDP**
  - **Launch:** web push launched 2024-03-26, targeting anonymous and infrequent visitors. — [CIO Taiwan 2024-03-26](https://www.cio.com.tw/bebittech-launches-web-push-feature-new-marketing-experience-with-anonymous-traffic-conversion-for-brand/); [CNA postwrite](https://www.cna.com.tw/postwrite/chi/366393)
  - **How it works:**
    - Sends the subscribe invite after behaviors such as a product-page view or an abandoned cart.
    - Uses a two-stage design: a custom soft prompt that can re-ask after an interval set by the merchant, then the native prompt.
    - Merges the visitor profile with the member profile after login.
    - Claims anonymous traffic is over 80% of total traffic.
  - **91APP:** OmniSegment also has 91APP *App Push* nodes (batch and single). These reach only members who installed the brand app. — [beBit docs: 91APP推播](https://docs.bebit-tech.com/docs/91app%E6%8E%A8%E6%92%AD); [beBit blog](https://www.bebit-tech.com/blog/91app-app-push-introduction)
  - **Pricing and customers:** no pricing or named web-push customers were published.

- **Appier AIQUA (Taiwanese, Tokyo-listed)**
  - Web push is one AIQUA channel. Taiwan cases:
    - **AREA 02:** web push creatives with automated A/B tests across web, email, app and SMS. Coupon redemption +400% and CAC −38% (2022; vendor-reported). — [工商時報 2022-09-02](https://www.ctee.com.tw/news/20220902700397-431202)
    - **衣芙 EF SHOP:** automated web, LINE and email messages. Subscription rate 4×, and active users 3.6× the industry benchmark (2022). — [工商時報 2022-04-26](https://www.ctee.com.tw/news/20220426700593-431202)
    - **草莓網 Strawberrynet:** web and app push from early 2020. CTR 7×, ROI 16×, revenue +28%. — [XFastest](https://news.xfastest.com/interview/85066/%E8%8D%89%E8%8E%93%E7%B6%B2%E9%81%8B%E7%94%A8-appier-ai-%E9%A1%A7%E5%AE%A2%E4%BA%92%E5%8B%95%E6%8A%80%E8%A1%93%E5%85%8B%E6%9C%8D%E8%B7%A8%E5%A2%83%E7%87%9F%E9%81%8B%E6%8C%91%E6%88%B0/); [TechNews 2020-09-04](https://technews.tw/2020/09/04/strawberrynet-and-appier/)
  - All AIQUA pricing is enterprise and not public.

- **Insider / Insider One (Turkish-origin; Taiwan branch)**
  - Its zh-hant site lists "網頁推播通知" as a channel and has a dedicated web push channel page. — [insiderone.com zh-hant web push](https://insiderone.com/zh-hant/channels/web-push/); [Insider One Taiwan event](https://insiderone.com/zh-hant/insider-growth-hack-series-taiwan/)
  - **Taiwan clients:**
    - Early clients (2017) included 屈臣氏, 遠傳friDay影音 and 台哥大MyVideo. The source does not say which of them used web push. — [LINE Today](https://today.line.me/tw/v3/article/Gg2lyqY)
    - A 2021 Carrefour case credits exit-intent on-site reminders with a 3.5× conversion lift. That was an on-site pop-up, not web push. — [數位時代 64197](https://www.bnext.com.tw/article/64197/insider)
    - Insider One's 2026 Taiwan activity is focused on finance (with AWS and Merkle). — [yam 2026-07-09](https://n.yam.com/Article/20260709530114)
  - Pricing is enterprise and not public.

- **紅門互動 EagleEye CDP (Taiwanese):** listed on the SHOPLINE extension store. It does "個性化行銷推送", but I found no evidence it offers browser web push. — [NOWnews](https://www.nownews.com/news/6506908)
- **EngageLab (Aurora Mobile/JPush, China-based):** markets WebPush in Traditional Chinese (zh_TW blog and docs) with a 15-day free trial. No Taiwan e-commerce customers were found. — [EngageLab zh_TW blog](https://www.engagelab.com/zh_TW/blog/tw02); [EngageLab docs](https://www.engagelab.com/zh_TW/docs/web-push/best-practices/improve-impressions)
- **"Smart Push":**
  - The "SmartPush" found in search is SHOPLINE's own email/SMS/pop-up tool (SHOPLINE global and HK app stores). It is not web push. — [SHOPLINE SmartPush](https://apps.shopline.com/detail/smartpush); [SmartPush help](https://smartpushteam.zendesk.com/hc/zh-tw/articles/18186396572439-%E8%87%AA%E5%8B%95%E5%8C%96%E8%A1%8C%E9%8A%B7%E4%BB%8B%E7%B4%B9)
  - No Taiwanese "Smart Push" web push SaaS was found.

**Global self-serve vendors: pricing (US$; no NT$ list prices found)**

- **OneSignal**
  - **Pricing:** the pricing page lists web push at US$3 per 1,000 subscribers per month on Growth, with unlimited sends. The free plan caps web push at 10,000 subscribers per send. — [OneSignal pricing](https://OneSignal.com/pricing)
  - **Conflicting rate:** an August 2025 blog post says US$0.004 per web push subscriber. — [OneSignal blog 2025-08-04](https://onesignal.com/blog/understanding-onesignals-pricing)
  - **Billing unit:** billing counts "Mobile MAU + Web Push Subscribers". Each browser subscription counts separately. — [OneSignal billing FAQ](https://documentation.onesignal.com/docs/en/billing-faq)
  - **2026 free-plan change:** mobile push MAU capped at 1,000 from 2026-09-01 for new customers and 2026-10-01 for existing ones. Web push is unaffected. — [Pushwoosh summary](https://www.pushwoosh.com/blog/onesignal-free-plan-changes/) (competitor source)
- **Webpushr:** free up to 10,000 subscribers with all features. Paid tiers are about US$29/month (50k), US$49 (100k) and US$99 (150k). — [Webpushr pricing](https://www.webpushr.com/pricing); [toolradar](https://toolradar.com/tools/webpushr/pricing)
- **PushEngage:** aggregators list a free tier of 200 subscribers, then from US$19/month for 1,000 subscribers (conflicting listings). — [Capterra](https://www.capterra.com/p/164501/PushEngage/pricing/); [G2](https://g2.com/products/pushengage/pricing)
- **iZooto:** entry plan about US$85/month for up to 30,000 subscribers. It is publisher-oriented (push ads; Taboola/Outbrain integrations). — [Capterra](https://www.capterra.com/p/153934/iZooto/pricing/); [iZooto vs OneSignal](https://izooto.com/compare/top-alternatives-to-onesignal)
- **Brevo PushOwl**
  - **Pricing:** free tier of 500 web-push impressions per month. Higher tiers are not published in the search extracts. A third party lists a "Power Bundle" at US$79/month. Custom plans start above 1M impressions per month. — [PushOwl docs pricing](https://docs.pushowl.com/en/articles/11982228-pushowl-brevo-pricing-explained); [Ecommerce Paradise](https://ecommerceparadise.com/pushowl-pricing/)
  - **Shopify listing:** 2,331 reviews, 4.8★. — see prior note `shopify_direct_verification.md`
- **CleverTap, MoEngage, Braze:** no Taiwan e-commerce web-push customers surfaced in English or Chinese searches.

### Inferences
- Taiwan has two tiers of supply:
  - Enterprise CDP and marketing-automation suites (Insider One, Appier, beBit, MoEngage-class), with custom pricing and usually NT$ six figures per year or more. This is inferred from their enterprise positioning; no prices are published.
  - US$ self-serve tools (OneSignal, Webpushr, PushEngage, PushOwl) that SHOPLINE and CYBERBIZ SMBs would have to install via raw script tags, with no member, order or coupon sync.
- 禾多 is the closest local "specialist", but its model is a shared subscriber pool and ad network (LRMN). That is a different value proposition from a merchant-owned subscriber list, and some brands may avoid it for data-ownership reasons. The second half of that point is an inference.
- The gap the client is considering is real on the supply side: a merchant-owned, store-integrated web push app priced in NT$ for SHOPLINE and CYBERBIZ, with Traditional Chinese UI, events tied to orders, coupons and 購物金, and pricing set against LINE costs.

### Gaps
- No current (2025–2026) NT$ pricing for 禾多 Likr, Insider One, Appier AIQUA or beBit OmniSegment web push.
- I could not confirm which Taiwan news or media sites currently run OneSignal or iZooto (would need script detection, e.g. BuiltWith or Wappalyzer, which was not available here).
- No verified Taiwan customer list for CleverTap, MoEngage or Braze web push.

## Q2. Do Taiwan store builders (91APP, WACA, meepShop, EasyStore, 1Shop, SHOPLINE, CYBERBIZ, Shopify-TW) offer native web push?

### Takeaway
No major Taiwan store builder was found to offer native browser web push as a standard feature, so it is not table stakes locally. Builders invest in native branded-app push (91APP, CYBERBIZ APP, SHOPLINE Shopper App) and LINE integrations instead. The one builder-run web push app found, from SHOPLINE's global/international platform, was **discontinued on 2026-07-22**, and SHOPLINE pointed merchants to PushOwl. That cuts both ways: there is a market gap, but also a warning about demand and maintenance economics.

### Cited Findings
- **SHOPLINE (global/international help center)**
  - Ran its own "WEBPUSH" app with welcome, abandoned-cart, browse-exit, shipping, price-drop and back-in-stock automations, plus revenue and coupon attribution. — [SHOPLINE AU blog](https://au.shopline.com/blog/shopline-webpush-advanced-push-notification-tool)
  - The help article is now titled "Guide to Web Push (Service Discontinued)", and the app was officially discontinued on **July 22, 2026**. — [help.shopline.com (EN)](https://help.shopline.com/hc/en-001/articles/7211569815193-Guide-to-Web-Push-Service-Discontinued)
  - The Chinese and Japanese versions tell merchants to install **PushOwl** from the SHOPLINE app marketplace, send existing subscribers a re-subscription invite, and export past campaign data. — [help.shopline.com (zh-cn)](https://help.shopline.com/hc/zh-cn/articles/7211569815193-WEBPUSH-%E4%BD%BF%E7%94%A8%E5%B8%AE%E5%8A%A9%E6%96%87%E6%A1%A3-%E6%9C%8D%E5%8A%A1%E5%B7%B2%E7%BB%88%E6%AD%A2); [help.shopline.com (ja)](https://help.shopline.com/hc/ja/articles/7211569815193-WEB%E3%83%97%E3%83%83%E3%82%B7%E3%83%A5%E9%80%9A%E7%9F%A5%E3%82%AC%E3%82%A4%E3%83%89-%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E7%B5%82%E4%BA%86)
  - **Caveat:** help.shopline.com is SHOPLINE's international platform. SHOPLINE Taiwan merchants use support.shoplineapp.com and apps.shopline.tw. Whether the TW app store lists PushOwl or any web push app is being checked by the app-store researchers.
  - SHOPLINE's branded "Shopper App" sends native app push: title up to 32 characters, body up to 100, with a Klaviyo integration for automated app push. — [help.shopline.com Push setup](https://help.shopline.com/hc/en-001/articles/25315634881049); [Shopper App × Klaviyo](https://help.shopline.com/hc/zh-cn/articles/33453393690009)
- **CYBERBIZ:** search found only native **CYBERBIZ APP** push. It covers activity, order and member notifications, auto-triggered templates for orders, logistics and customers, and scheduled campaign pushes under "APP 功能 > APP推播通知設定". No browser web push feature was found. — [CYBERBIZ DOCS: APP 核心功能](https://help.cyberbiz.io/ec/app/cyberbiz-app-feature-overview/); [CYBERBIZ APP 建置](https://help.cyberbiz.io/ec/app/setup-cyberbiz-app/)
- **91APP:**
  - Sells native app push as a core feature ("APP Push 成本近乎零，效益遠超 SMS / Email") and stresses native rather than wrapped apps. — [91APP HK mobile app page](https://www.91app.com.hk/mobile-app); [91APP marketing blog](https://marketing.91app.com/automated-marketing-retention-guide/)
  - No official 91APP browser web push feature was found.
- **WACA:**
  - Its "推播廣告" is an *on-site* pop-up with a delay of 1s to 1min and a 24h cooldown, not browser push. — [WACA support 560](https://www.waca.net/support/id/560)
  - Browser push comes via a third-party integration with **禾多 Likr AI 推播** listed on WACA's integrations page. — [WACA 整合服務](https://www.waca.net/features-intergration)
  - An old support article (about 5 years old) recommended the free PUSHCREW tool. — [WACA support 101](https://www.waca.net/support/id/101)
- **meepShop:** notifications run through LINE OA (訊息中心) and the Beeding integration (back-in-stock, abandoned cart, order notices). No web push was found. — [meepShop 訊息中心](https://supportmeepshop.com/knowledgebase/%E8%A8%8A%E6%81%AF%E4%B8%AD%E5%BF%83/); [meepShop 顧客功能設定](https://supportmeepshop.com/knowledgebase/%E9%A1%A7%E5%AE%A2%E5%8A%9F%E8%83%BD%E8%A8%AD%E5%AE%9A/)
- **EasyStore, 1Shop:** no information found on native web push, in either direction.
- **Shopify (incl. Taiwan merchants):** web push is supplied by third-party apps such as Brevo PushOwl and PushEngage, not by Shopify itself. — [Shopify App Store PushOwl](https://apps.shopify.com/pushowl); see prior note `shopify_direct_verification.md` (PushOwl: 2,331 reviews)

### Inferences
- Taiwan builders treat "push" as **app push and LINE**. Their premium tiers sell branded apps (91APP's core business, CYBERBIZ APP, SHOPLINE Shopper App). Web push would compete with that upsell, which may partly explain why no builder bundles it.
- SHOPLINE global shutting down its first-party WEBPUSH app in July 2026 and handing merchants to PushOwl suggests web push was not a strong enough revenue line for the platform to maintain. A Taiwan app vendor should verify demand with SHOPLINE TW and CYBERBIZ merchants before building, for example by asking SHOPLINE TW whether PushOwl is listed and what install counts look like.
- For CYBERBIZ merchants, web push could be pitched as the "app push for merchants who can't afford a branded app". It reaches Android and desktop shoppers without an App Store install.

### Gaps
- Whether SHOPLINE **Taiwan** (apps.shopline.tw) currently lists PushOwl or another web push app, and the install counts (app-store researchers).
- Whether CYBERBIZ's app market has any web push app (app-store researchers).
- EasyStore and 1Shop could not be verified.

## Q3. Technical constraints: iOS status in 2026, Taiwan OS/browser share, in-app browsers, Chrome/Firefox/Safari permission policies, 2025–2026 changes

### Takeaway
In Taiwan the biggest constraint is that iPhone dominates mobile, at about 57–60% of mobile OS share in mid-2026. On iOS/iPadOS, web push still works **only for sites added to the Home Screen** and opened from that icon; this is unchanged through iOS 26/27. In-app browsers (LINE, Facebook, Instagram) cannot subscribe at all. So on mobile, web push mainly reaches Android Chrome and Samsung Internet users, plus the minority of iPhone users who install the site as a web app. Desktop (about 40–47% of Taiwan page views) is fully addressable. Chrome has also tightened enforcement sharply in 2025–2026: auto-revocation for low-engagement sites (Oct 2025), Push API rate limits (Jan 2026), abuse-network detection (Aug 2026), and a lighter, non-blocking Android prompt from Chrome 155. Engagement quality, not volume, now decides deliverability.

### Cited Findings

**iOS / iPadOS**
- **History:**
  - Web Push for Home Screen web apps arrived in iOS/iPadOS 16.4 (March 2023). — [WebKit blog 13878](https://webkit.org/?p=13878)
  - Since 16.4, third-party iOS browsers can also offer Add to Home Screen, and sites added that way get push. — [OneSignal: web push for iOS](https://documentation.onesignal.com/docs/en/web-push-for-ios); [mobiloud](https://www.mobiloud.com/blog/progressive-web-apps-ios/)
- **Current status:**
  - Push is still exposed only to a Home Screen web app opened from its icon, not to a Safari tab.
  - The permission prompt must follow a user gesture, such as tapping a Subscribe button.
  - Safari never prompts users to install, and sites cannot show their own install button; users must find "Add to Home Screen" in the Share menu.
  - — [relaybell 2026](https://relaybell.com/blog/ios-web-push-2026); [mobiloud 2026](https://www.mobiloud.com/blog/progressive-web-apps-ios/); [LumaPush](https://lumapush.com/blog/safari-ios-web-push-notifications-guide)
- **Declarative Web Push:**
  - Shipped on iOS/iPadOS 18.4 for Home Screen web apps (March 2025) and reached macOS in Safari 18.5 (macOS 15.5, May 2025). The push payload itself describes the notification, so the platform can display it without running service-worker JavaScript.
  - Some coverage wrongly says macOS got it in 18.4.
  - — [WebKit: Meet Declarative Web Push](https://webkit.org/?p=16535); [WebKit: Safari 18.4](https://webkit.org/?p=16574); [WebKit: Safari 18.5](https://webkit.org/?p=16923); [MacRumors 2025-05-12](https://www.macrumors.com/2025/05/12/safari-web-push-update-macos-15-5/); [WWDC25 session 235](https://developer.apple.com/videos/play/wwdc2025/235)
- **iOS 26 (Sept 2025):** every site added to the Home Screen opens as a web app by default, with an "Open as Web App" toggle. Turning it off makes a plain bookmark with no push. — [heise](https://heise.de/-10749652); [MacRumors how-to](https://www.macrumors.com/how-to/save-safari-bookmark-web-app-iphone-home-screen/); [OneSignal docs](https://documentation.onesignal.com/docs/en/web-push-for-ios)
- **iOS 27 / Safari 27:**
  - iOS 27 is the current stable release (2026-09-14). — [Wikipedia iOS](https://en.wikipedia.org/wiki/IOS)
  - A single blog says Safari 27 added nothing new for Home Screen web apps. — [relaybell](https://relaybell.com/blog/ios-web-push-2026) (unconfirmed by Apple sources)
- **Other browsers and Declarative Web Push:** no evidence that Chrome or Firefox have shipped it. An older Pushpad post said only WebKit supported it, with other browsers discussing it in bug trackers. — [Pushpad](https://pushpad.xyz/blog/declarative-web-push); [WebKit explainer](https://webkit.github.io/explainers/DeclarativeWebPush)
- **iOS adoption:** I found no published data on the share of iOS users who install sites to the Home Screen or subscribe to iOS web push. — searched; [aimtell 2026](https://aimtell.com/blog/state-of-declarative-web-push-2026) surfaced but its content was not retrievable

**Taiwan OS and browser share (StatCounter, search extracts; verify on live site)**
- **Mobile OS:**
  - August 2026: iOS 60.17%, Android 39.82%.
  - July 2026: iOS about 59.6%, Android about 40.4%.
  - June 2026: iOS about 57.1–58.1%.
  - — [StatCounter mobile OS Taiwan](https://gs.statcounter.com/os-market-share/mobile/taiwan)
- **Mobile browser:**
  - August 2026: Chrome 49.59%, Safari 44.83%, Samsung Internet about 3.7%. — [StatCounter mobile browser Taiwan](https://gs.statcounter.com/browser-market-share/mobile/taiwan)
  - June 2026 version split: Safari iPhone 42.3%, Chrome Android 37.14%, Chrome iPhone 14.34%. Chrome on iPhone uses WebKit, so it has the same Home-Screen-only push rule. — [StatCounter browser version Taiwan](https://gs.statcounter.com/browser-version-market-share/mobile/taiwan)
  - Pages labeled October 2026 show Chrome 54.4% and Safari 38.6%, but their URLs point to older years, so they may be mislabeled.
- **Platform:**
  - October 2026: mobile 56.95%, desktop 39.96%, tablet 3.09%.
  - Other 2026 snapshots range from mobile 50–60% and desktop 39–48%; the variation is large. — [StatCounter platform Taiwan](https://gs.statcounter.com/platform-market-share/desktop-mobile-tablet/taiwan)

**In-app browsers (LINE, Facebook, Instagram)**
- Browsers embedded in apps such as Facebook and Instagram do not support web push. — [CleverTap docs](https://developer.clevertap.com/docs/web-push); [PushAlert browser support](https://pushalert.co/documentation/browser-support)
- Android WebView does not support the Web Push APIs (pushManager is unavailable). Chromium developers suggest native notifications with a bridge instead. — [Chromium service-worker-discuss](https://groups.google.com/a/chromium.org/g/service-worker-discuss/c/2-G9PwduokQ); [Pushpad: hybrid apps](https://pushpad.xyz/blog/can-i-use-the-web-push-api-with-hybrid-mobile-apps)
- A Taiwanese blog notes OneSignal-style subscribe prompts do not appear inside the **Facebook app and LINE** in-app browsers. It also notes desktop ad-blockers can block push SDK JavaScript. — [blog.user.today (iZooto/OneSignal)](https://blog.user.today/website-push-notification-izooto/)
- **LINE escape hatch:**
  - Appending `?openExternalBrowser=1` to a URL makes LINE open it in the default external browser. This works for message links, rich menus, QR codes and rich messages on iOS and Android. — [classmethod.jp](https://dev.classmethod.jp/articles/line-open-uri-in-external-browser/); [zenn.dev](https://zenn.dev/watakarinto/articles/f7ddb4a9e4cf37); [LINE Developers](https://developers.line.biz/en/docs/line-mini-app/develop/external-browser/)
  - The parameter has no effect on LIFF apps. — [classmethod.jp](https://dev.classmethod.jp/articles/line-open-uri-in-external-browser/)
  - A user setting can keep links in the in-app browser. — [iT邦幫忙](https://ithelp.ithome.com.tw/questions/10214624)
- **Taiwan in-app traffic share (old):** a 2018 InsightXplorer (創市際) study found about half of mobile web views came via in-app browsers of social apps: Facebook over 70% of that, LINE about 25%. — [時報資訊 2018-10-08](https://www.chinatimes.com/realtimenews/20181008001408-260410) (old; no recent figure found)

**Chrome policy changes**
- **2020 baseline:** the quieter permission UI arrived in Chrome 80 for users who usually block prompts and for sites with very low opt-in rates. Chrome 84 auto-enrolled abusive sites. — [Chromium Blog 2020-01](https://blog.chromium.org/2020/01/introducing-quieter-permission-ui-for.html); [Chromium Blog 2020-05](https://blog.chromium.org/2020/05/protecting-chrome-users-from-abusive.html)
- **2025-10-10 auto-revocation:** Chrome on desktop and Android automatically revokes notification permission from sites with low engagement and high notification volume. **Installed web apps are excluded.** Google says <1% of all notifications get any user interaction. Users are told and can re-grant. — [Google blog](https://blog.google/chromium/automatic-notification-permission/); [BleepingComputer](https://www.bleepingcomputer.com/news/google/google-chrome-to-revoke-notification-access-for-inactive-sites/)
- **2026-01-06 Push API rate limits:**
  - **Signals:** calculated daily — push messages per time spent on site, permission prompts per time spent, and user engagement (site engagement score, foreground minutes).
  - **Enforcement:** over-limit sends get HTTP 429.
  - **Escalation:** 1 day, then 7, then 14 days, resetting after 42 clean days.
  - **Scope:** the Notifications API while the site is open is unaffected, and "nearly all websites" are unaffected.
  - — [Chrome for Developers blog](https://developer.chrome.com/blog/web-push-rate-limits)
- **2026-07-22 lighter Android prompt:** Chrome 155 on Android replaces the large prompt with a small, non-blocking pop-up at the top of the window. Users can opt in later via a "Notifications" site control. **The permission request times out when the prompt expires without a decision**, so code waiting for "granted" must handle that. — [Chrome for Developers](https://developer.chrome.com/blog/notification-prompts-android); [Android Authority](https://www.androidauthority.com/chrome-android-redesigned-notification-prompts-3690645/); [PiunikaWeb 2026-07-23](https://piunikaweb.com/2026/07/23/chrome-155-notification-prompts-android/)
  - Android Chrome was at v150 in July 2026. The exact stable date for 155 was not confirmed.
- **2026-08-11 abuse defenses:** Chrome Security described behavioral detection of service-worker activity, sender limits that scale with repeat offenses, on-device ML on notification content, and revocation for Safe-Browsing-flagged sites. More than 7 billion unwanted Android notifications per day were blocked (Q1 2026). — [Google Security blog](https://blog.google/security/the-multi-layered-defenses-that-harden-chrome-against-abusive-notifications/); [Help Net Security 2026-08-12](https://www.helpnetsecurity.com/2026/08/12/google-chrome-abusive-web-push-notifications/)

**Firefox and Safari desktop**
- Firefox (since v72) gates the notification prompt behind a user gesture. Without one, Firefox shows only an address-bar icon. — [Mozilla Hacks](https://hacks.mozilla.org/2019/11/upcoming-notification-permission-changes-in-firefox-72/)
- Safari requires that prompting come from a user gesture ("Push notification prompting can only be done from a user gesture"). — [Apple developer docs](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers.md); [Pushpad](https://pushpad.xyz/blog/the-notification-prompt-can-only-be-triggered-by-a-user-gesture-on-some-browsers); [Batch](https://doc.batch.com/developer/technical-guides/how-to-guides/web/how-to-trigger-the-native-notification-permission-prompt-on-firefox-and-safari)
- Once a user clicks Block in a native prompt, the site cannot ask again. This is why soft (pre-permission) prompts are common. — [EngageLab docs](https://www.engagelab.com/zh_TW/docs/web-push/best-practices/improve-impressions)
- Batch notes a pre-permission prompt yields lower opt-in than a native-only prompt. — [Batch](https://doc.batch.com/developer/technical-guides/how-to-guides/web/how-to-trigger-the-native-notification-permission-prompt-on-firefox-and-safari)

### Inferences
- **Rough reachable-audience math (my estimate from the StatCounter extracts):**
  - Desktop: about 40% of Taiwan page views, essentially all on push-capable browsers.
  - Android mobile: about 57% × 40% ≈ 23% of page views.
  - iOS mobile and iPad: about 34–37% of page views, reachable only after a Home Screen install.
  - So **about 60% of page views can see a normal opt-in prompt** before subtracting in-app-browser sessions (unknown share; historically large in Taiwan because of LINE and FB link sharing).
  - Taiwan e-commerce traffic is likely more mobile than StatCounter's all-site mix, which would push the reachable share lower. That is unverified.
- **Product requirements this implies:**
  1. An **iOS "Add to Home Screen" coach-mark flow** with a PWA manifest. iOS 26 makes Home Screen installs open as web apps by default, which helps. Installed web apps are also exempt from Chrome's auto-revoke.
  2. **In-app browser detection** for LINE and FB UAs: hide the prompt and offer "open in browser". Merchants' LINE OA links can carry `openExternalBrowser=1`.
  3. **Gesture-triggered soft prompts** (needed for Safari, Firefox and iOS anyway), timed to engagement such as add-to-cart, to protect Chrome's prompt-per-time-spent signal.
  4. **Engagement-based throttling** and default frequency caps so merchants do not trigger Chrome's 429 rate limits or auto-revocation.
  5. Support for Declarative Web Push payloads for Safari, plus handling of the Chrome 155 timeout behavior.
- Chrome's 2025–2026 changes mostly hit high-volume, low-engagement senders: push-ad networks and media sites. A store sending a few triggered messages per week to engaged shoppers should be largely unaffected. Merchants who copy LINE-style daily broadcasts into web push risk losing subscribers.

### Gaps
- No Taiwan-specific measure of LINE and Facebook in-app browser share of e-commerce sessions (2018 data only). StatCounter does not clearly break out LINE's in-app browser.
- No data on Taiwan iPhone users' Home-Screen-install or iOS web push subscription rates.
- I could not confirm whether Chrome or Firefox shipped Declarative Web Push by late 2026, or the stable release date of Chrome 155.
- macOS Safari's general (non-declarative) web push support since Safari 16 / macOS Ventura was not re-verified in this session. It is widely documented in WebKit's 2022–2023 posts.

## Q4. Effectiveness benchmarks (opt-in, CTR, decay, revenue per subscriber), global and Taiwan

### Takeaway
Vendor benchmarks for 2025–2026 cluster around **6–13% opt-in** among visitors who see a prompt, higher with one-step native prompts. Broadcast CTR runs about **1–2.3%**, while **triggered automations (abandoned cart, browse abandonment) reach 5–8% CTR**. Engagement is falling: PushEngage measured notification views down 31.6% YoY (Aug 2025 to Aug 2026). Google says fewer than 1% of all Chrome notifications get any interaction. Taiwan-specific public data is thin and mostly vendor-reported or old. The best local practitioner data point is about 10% one-step and 3% two-step opt-in, with a warning that sites under about 5,000 daily UV grow lists too slowly to matter.

### Cited Findings

**Global (vendor-published; definitions differ)**
- **PushEngage 2026 benchmark:**
  - Median CTR 2.29%, view rate 38.1%, opt-in range 9–38%; data from 79,161 sites.
  - Notification views fell 31.6% YoY (Aug 2025 to Aug 2026).
  - The report cites both 479B and 500B notifications.
  - — [PushEngage benchmarks](https://www.pushengage.com/push-notification-benchmarks/)
- **PushEngage (other figures):**
  - Blended opt-in allow rate 12.8% across about 199M prompt impressions (trailing 12 months).
  - eCommerce CTR (on views) 1.90%; Shopify-identified segment 0.92%.
  - Regional: single-step opt-in about 16% for US ecommerce and about 13% for Asian ecommerce sites. Segmented notifications get 1.3× CTR.
  - — [PushEngage benchmarks](https://www.pushengage.com/push-notification-benchmarks/); [PushEngage by region](https://www.pushengage.com/web-push-notification-benchmark-data-by-region/)
- **PushPushGo 2025:** average opt-in 6% of unique visitors; average campaign CTR 0.84%; automated web push campaigns 8.21% CTR. — [PushPushGo stats](https://pushpushgo.com/en/blog/31-stats-about-web-push)
- **PushOwl (Shopify):**
  - Abandoned-cart reminder CTR 7.4% (90 Shopify Plus stores, AOV US$326).
  - Campaign CTR 3.68%; browse-abandonment CTR 5.79%.
  - — [PushOwl docs: web push benchmarks](https://docs.pushowl.com/en/articles/6361107-web-push-notification-benchmarks)
  - PushOwl also claims US$0.03–0.08 revenue per push sent (no method given). — [PushOwl blog](https://www.pushowl.com/blog/measure-omnichannel-roi-shopify)
  - It also claims US$8.10 per subscriber per month across all PushOwl channels (no method given). — [PushOwl blog](https://www.pushowl.com/blog/email-marketing-for-shopify-platform-comparison)
- **Desktop vs mobile opt-in (secondary sources disagree; no primary dataset):**
  - Desktop about 8–15% vs mobile browsers about 4–8%. — [web-push-notifications.com](https://www.web-push-notifications.com/frontend-permission-ux-subscription-flows/permission-prompt-timing-strategies/permission-prompt-conversion-rate-benchmarks/); [Push Monetization blog](https://blog.pushmonetization.com/mobile-vs-desktop-push-in-2026-where-the-real-revenue-is-hiding/)
  - Contradicted by LumaPush: desktop 11.8% vs mobile 18.6% (method not stated). — [LumaPush](https://lumapush.com/blog/web-push-notification-benchmarks-ctr-optin-rates-by-industry)
- **Chrome-wide:** fewer than 1% of all notifications receive any interaction. — [Google blog 2025-10](https://blog.google/chromium/automatic-notification-permission/)
- **App push comparison (Pushwoosh, Q4 2024 to Q2 2025):** ecommerce app push CTR about 3.78% on Android and 3.05% on iOS. — [Pushwoosh](https://www.pushwoosh.com/blog/push-notification-benchmarks/)
- **Decay and unsubscribes:** no web-push-specific churn benchmark found. Chrome now auto-revokes permission for low-engagement sites (Oct 2025), which structurally adds decay. — [Google blog](https://blog.google/chromium/automatic-notification-permission/)

**Taiwan-specific (sparse; mostly vendor or old)**
- **牧羊妮《MARTECH老實說》 (Taiwan martech consultant):**
  - One-step subscription about 10% vs two-step about 3%.
  - Web push is not an acquisition channel: a swimwear-brand client collected fewer than 500 subscribers in 2 months.
  - Advises against web push if the site has under 5,000 daily UV.
  - Cites an average allow rate of 8–12%, without a clear primary source.
  - — [nomadni.com/webpush](https://nomadni.com/webpush/) (date not shown; likely 2019–2021)
- **禾多 (vendor):** broadcast push CTR has fallen to "1%多"; AI-targeted pushes reach about 5%. — [數位時代 56866](https://www.bnext.com.tw/article/56866/likr-ai-push)
- **Appier AIQUA cases:** AREA 02 web push A/B tests (coupon redemption +400%, CAC −38%, 2022); Strawberrynet web and app push (CTR 7×, 2020). — [工商時報](https://www.ctee.com.tw/news/20220902700397-431202); [XFastest](https://news.xfastest.com/interview/85066/%E8%8D%89%E8%8E%93%E7%B6%B2%E9%81%8B%E7%94%A8-appier-ai-%E9%A1%A7%E5%AE%A2%E4%BA%92%E5%8B%95%E6%8A%80%E8%A1%93%E5%85%8B%E6%9C%8D%E8%B7%A8%E5%A2%83%E7%87%9F%E9%81%8B%E6%8C%91%E6%88%B0/)
- **Taiwan comparison channels:**
  - **LINE:** segmented LINE pushes for 早安健康嚴選商城 reached 19.7% CTR, 10× broadcast, with ROAS near 90 (Crescendo Lab case). — [LINE Biz-Solutions](https://tw.linebiz.com/case-study/crescendo-lab/)
  - **Unclear channel:** a Taipei government case says T客邦's "訊息推播" CTR rose from 13.8% to 18.7% after audience segmentation. — [台北市數位商務中心](https://dbc.gov.taipei/Knowledge/News/Detail/10049)
  - **Email:** Taiwan email median CTR 2.37% (電子豹 2026). — see prior note `taiwan_merchant_needs_landscape.md`

### Inferences
- For planning a Taiwan merchant, assume **about 5–12% opt-in on push-capable sessions**. Applied to the roughly 60% of page views that can see a prompt, that is **about 3–7% of all visitors becoming subscribers**. Assume about 1–2% CTR on broadcasts and about 5–8% on triggered abandoned-cart or browse flows. These are inferences from the benchmarks above.
- Web push lists grow slowly for small Taiwan stores. Small SHOPLINE and CYBERBIZ merchants (about 1k–3k daily UV) might gather a few hundred to a few thousand subscribers a year. The value proposition should rest on **triggered automations** (cart, back-in-stock, price drop, order or shipping status for guests), not on broadcast reach versus LINE.
- LINE segmented-push CTRs (about 13–20%) far exceed web push CTRs. Web push competes on cost and on reaching shoppers who never friend the OA, not on engagement per message.

### Gaps
- No independent (non-vendor) Taiwan web push opt-in or CTR dataset.
- No web push subscriber churn or decay curve from any vendor.
- No revenue-per-subscriber figure for web push alone.
- No Taiwan desktop-vs-mobile opt-in split.

## Q5. Cost per message: web push vs LINE OA vs SMS. Does the 2026-11-01 LINE price rise create a reason to add web push?

### Takeaway
At the margin, web push costs roughly **NT$0.01 or less per message**, since vendors bill per subscriber with unlimited sends, or offer free tiers up to 10k subscribers. **LINE OA overage costs NT$0.15–0.20** and **SMS NT$0.7–1.5**. The 2026-11-01 LINE increase raised the monthly fees for the Medium and High plans by NT$200 each, while free quotas and overage rates stayed the same. That nudges merchants toward segmentation and cheaper channels, but on its own it is a modest cost shock. The stronger argument for web push is reaching anonymous and non-LINE visitors with triggered messages at near-zero marginal cost. It complements LINE rather than replacing it.

### Cited Findings
- **LINE OA from 2026-11-01:**
  - Light: NT$0, 200 messages.
  - Medium: NT$800 → NT$1,000, 3,000 messages.
  - High: NT$1,200 → NT$1,400, 6,000 messages, overage NT$0.20/msg (NT$0.15 at higher volume).
  - Free quotas unchanged. Replies, auto-replies and the Reply API are not billed.
  - Continuing on Medium or High after 10/27 meant accepting the new price.
  - — [LINE Biz-Solutions](https://tw.linebiz.com/column/LINEOA-2026-Price-Plan/); [timezone.com.tw](https://timezone.com.tw/insight/line-oa-price-2026-11/); [chatbotta](https://chatbotta.com/guides/line-oa-pricing/); prior note `taiwan_merchant_needs_landscape.md`
- **Worked example:** 50k friends × 4 pushes per month goes from NT$27,577.5 to NT$33,000 per month. — [Omago](https://www.omago.ai/zh-tw/blog/line-official-account-costs-taiwan) (via prior note)
- **Advice in Taiwan commentary:** respond to the increase with segmentation (often cutting volume by 50%+), more auto-replies, LINE PNP notification messages (about half the cost of SMS), and LINE's message-fee rebate program. None of the articles found discussed web push as an alternative. — [LINE 商家俱樂部](https://smb-education.landpress.line.me/oa-online-ppr); [esi-tech](https://www.esi-tech.net/line-oa-2026-price-plan/); [saya consultant](https://consultant.saya.com.tw/article/1381)
- **SMS:**
  - 三竹: from NT$0.7, typically NT$0.80–0.85.
  - 中華電信: NT$0.9–1.2.
  - 遠傳: NT$1.47.
  - Chinese text over 70 characters bills as 2 messages.
  - — prior note `taiwan_merchant_needs_landscape.md` ([三竹](https://www.mitake.com.tw/product_2.aspx?t=sms); [Labspace](https://sms.labspace.com.tw/guides/sms-pricing-guide))
- **Web push vendor pricing (per subscriber, unlimited sends):**
  - OneSignal Growth: US$3 per 1,000 subscribers per month (pricing page) or US$0.004 per subscriber (Aug 2025 blog); free up to 10k subscribers per send. — [OneSignal pricing](https://OneSignal.com/pricing); [OneSignal blog](https://onesignal.com/blog/understanding-onesignals-pricing)
  - Webpushr: free to 10k subscribers; US$29/month to 50k. — [Webpushr](https://www.webpushr.com/pricing)
  - PushOwl prices by impressions: free 500 per month. — [PushOwl docs](https://docs.pushowl.com/en/articles/11982228-pushowl-brevo-pricing-explained)
- **Infrastructure cost:** Chrome's push goes through Firebase Cloud Messaging. Self-hosting senders (VAPID) pay no per-message fee to browsers. This is implied by the vendor-free-tier economics and Chrome's FCM-based infrastructure — [Google Security blog](https://blog.google/security/the-multi-layered-defenses-that-harden-chrome-against-abusive-notifications/). I did not find an explicit "free" statement in this session.

### Inferences
- **Illustrative cost math** (my calculation; exchange rate assumed at about NT$31/US$, not sourced here). Scenario: 10,000 reachable recipients × 8 messages per month = 80,000 messages.
  - **Web push (OneSignal Growth):** 10k × US$0.003 = US$30 ≈ NT$930 per month, or **≈ NT$0.012 per message**. Webpushr would be NT$0 at this size.
  - **LINE OA High:** NT$1,400 + about 74,000 overage × NT$0.15–0.20 ≈ **NT$12,500–16,200 per month, ≈ NT$0.16–0.20 per message**.
  - **SMS at NT$0.8:** ≈ **NT$64,000 per month**.
  - Web push is therefore about **15× cheaper per message than LINE overage** and about **65× cheaper than SMS**.
  - Caveats: lower view rates (about 38%) and CTRs mean the cost-per-click gap is smaller. In practice web push lists are also much smaller than LINE friend lists.
- **Does the LINE increase justify web push?** Partly. The November 2026 change raises fixed monthly fees by NT$200 (+17–25%) but does not change overage rates. The pain point is high-volume broadcasters already paying NT$10k–30k+ per month in overage. For them, shifting low-value broadcasts (new arrivals, flash sales) to web push for Android and desktop subscribers is a credible saving story. For small merchants inside the free 200 / 3,000 / 6,000 quotas, the LINE increase alone gives little reason to switch.
- **Positioning for the client:** web push as a "LINE-overage saver plus guest-shopper reach" add-on:
  - Abandoned cart for non-logged-in visitors (LINE needs a LINE UID; SMS and email need contact data).
  - Back-in-stock and price drop.
  - Order and shipping status for guests.
  - Desktop shoppers.
  - Not a LINE replacement, since LINE has about 93% reach and far higher CTR.

### Gaps
- No NT$ list price for any web push vendor sold in Taiwan (禾多 NT$6,000/month figure is old).
- No source quantifying how many Taiwan merchants exceed LINE's free quota, i.e. how many would actually feel overage costs.
- The exchange rate was not sourced in this session.

## Q6. Legal and privacy: does Taiwan's 個資法 (PDPA) treat push subscriptions or device tokens as personal data? What consent is needed?

### Takeaway
Taiwan's PDPA covers any data that can identify a person "directly or indirectly". A push subscription (endpoint URL plus keys) is probably not personal data while it is truly anonymous. Once the app links it to a member ID, email, phone, order or LINE UID (which order and cart triggers require), it becomes indirectly identifying personal data. It then needs §8 notice at collection and must honor §20 marketing opt-outs. The browser's "Allow" click is permission at the OS or browser level. It is not a PDPA notice, so merchants need a privacy-policy disclosure and an easy unsubscribe. I found no 個資會 or 法務部 interpretation specifically on web push tokens.

### Cited Findings
- **Definition (個資法 §2):** includes "其他得以直接或間接方式識別該個人之資料". 施行細則 §3 defines indirect identification as data that identifies a person only when compared, combined or linked with other data. — [全國法規資料庫 個資法](https://law.moj.gov.tw/LawClass/LawAll.aspx?PCode=I0050021); [教育部 個資法基本概念](https://ethics-s.moe.edu.tw/static/ethics/u26/p03.html); [法律好幫手](https://medium.com/%E6%B3%95%E5%BE%8B%E5%A5%BD%E5%B9%AB%E6%89%8B/%E4%BB%80%E9%BA%BC%E8%B3%87%E6%96%99%E7%AE%97%E6%98%AF%E5%80%8B%E4%BA%BA%E8%B3%87%E6%96%99-bfd77b3a98e7)
- **Cookies and ad IDs:**
  - Practitioner view: logged-in cookies and ad tracking IDs generally fall within indirect identification once linkable to an account or email. — [Musk-IS cookie consent](https://muskis.com.tw/cookie-consent/)
  - An ETtoday legal commentary notes Taiwan has no clear standard on browser-stored preference data. — [ETtoday 論壇 吳祚丞](https://forum.ettoday.net/news/1256162)
  - Identifiability depends on what the holder can link (the IP-address analogy). — [法律好幫手](https://medium.com/%E6%B3%95%E5%BE%8B%E5%A5%BD%E5%B9%AB%E6%89%8B/%E4%BB%80%E9%BA%BC%E8%B3%87%E6%96%99%E7%AE%97%E6%98%AF%E5%80%8B%E4%BA%BA%E8%B3%87%E6%96%99-bfd77b3a98e7)
- **Implied consent (推定同意):** a 台北市 legal interpretation says it requires §8 notice plus the data subject actively providing the data. Automatic collection with no active user step cannot be treated as provided by the user. Collecting new data items because a service has been extended also requires fresh §8 notice. — [台北市法規 解釋 FE322170](https://laws.gov.taipei/law/Interpretation/Content/FE322170)
- **Marketing (§20):** a non-government entity must stop marketing use immediately on objection. At the **first** marketing contact it must provide a free, easy way to refuse and bear the cost. — [個資法 §20](https://law.moj.gov.tw/LawClass/LawSingle.aspx?Pcode=I0050021&FLNO=20); [PDPC 籌備處 §20](https://www.pdpc.gov.tw/News_Content/100/307/); [理律 拒絕商業行銷指引](https://www.leeandli.com/TW/Newsletters/7144.htm)
- **2025 amendment:** promulgated 2025-11-11. It adds breach-notification duties (notify data subjects and report to the authority), moves security duties to a new §20-1, and centralizes oversight in the 個人資料保護委員會. The effective date is to be set by the Executive Yuan and had not been announced. The commission is still a 籌備處. Marketing provisions are broadly unchanged. — [mo.com.tw 個資法 2026](https://mo.com.tw/personal-data-protection-act/); [recordinglaw](https://www.recordinglaw.com/zh-TW/world-laws/world-data-privacy-laws/taiwan-data-privacy-laws/)
- **Platform rule:** Apple's privacy policy treats data "reasonably linkable" to you, such as device serial numbers, as personal data. iOS apps must publish a privacy policy URL. — [Apple privacy policy (zh-TW)](https://www.apple.com/legal/privacy/pdfs/apple-privacy-policy-tzh.pdf); [App Store Connect help](https://developer.apple.com/tw/help/app-store-connect/manage-app-information/manage-app-privacy/)
- **Platform security context:** the SHOPLINE breach found on 2026-10-31 (names, phones, addresses and orders possibly exposed; 6 listed companies filed notices) heightens merchant sensitivity to third-party apps holding customer data. — prior note `taiwan_merchant_needs_landscape.md`

### Inferences
- **Product compliance design:**
  1. Treat subscriptions linked to members or orders as personal data. Encrypt endpoints and keys, minimize retention, and delete on unsubscribe or 410 Gone.
  2. Provide merchants with template privacy-policy language naming the app vendor and the browser push services (Google FCM, Apple, Mozilla) as recipients.
  3. Make every marketing push carry a clear way to stop, such as a settings link, and honor it at once (§20). The browser-level "Block" is not enough on its own for marketing compliance.
  4. Separate transactional pushes (order or shipping) from marketing pushes.
- **Data minimization as a selling point:** anonymous subscriptions that never touch member PII are lower-risk. This plays well after the November 2026 SHOPLINE incident.
- **No specific anti-spam statute:** none for push or email was found in force. §20 is the operative rule; this is based on the absence of contrary findings.

### Gaps
- No official interpretation (法務部, 國發會 or 個資會籌備處) on whether web push endpoints or tokens are personal data.
- No Taiwan case law on push notifications.
- Cross-border transfer implications of endpoints held by US push services (FCM, APNs) under §21 were not researched; §21 only restricts transfers when the authority issues specific limits.
