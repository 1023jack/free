# Shopify App Store direct verification: category tree, top apps per category, demand ranking and zh-TW/Taiwan apps (read directly from apps.shopify.com on 2026-11-30)

> **Method (read first).** Every number in this file was read **directly from apps.shopify.com on 2026-11-30** (UTC session, about 141 HTTP requests with 1.2 s delays). Nothing comes from third-party trackers or blogs.
> - **Pages used:** the category sitemap (`/sitemap_categories_en.xml`), 7 top-level category pages, 37 leaf-category pages (`/categories/<slug>/all`, page 1 = 24 apps each), 45 keyword searches sorted by Shopify's **"Most popular"** order (`/search?q=<keyword>&sort_by=popular`, 24 apps each), 11 zh-TW pages (`?locale=zh-TW`), and 27 individual app listings (pricing plans, languages, launch date, availability).
> - **What the cards show:** every app card on category and search pages shows the exact review count, the star rating, a pricing label ("Free plan available", "Free to install", "Free trial available", "From $X/month" or "Free") and the **Built for Shopify (BFS)** badge. BFS values from the grid cards matched the app pages for all 17 top apps I opened.
> - **How the top 5 were picked:** for each feature category I merged the leaf-category page with the "Most popular" keyword search, removed off-topic apps, assigned each app to one primary category (exception: combined back-in-stock/pre-order apps), and kept the 5 with the most reviews.
> - **Caveats:**
>   - **Review counts are not installs.** Shopify publishes no install numbers. Review counts favor apps that ask for reviews in-app (many 5.0★ apps).
>   - Category pages ignore `sort_by` and show Shopify's default "relevance" order. The `sort_by=popular` parameter only works on search, and Shopify does not document it. It does not follow review counts. For example, A2Reviews with 23 reviews ranks #12 for "product reviews", above apps with about 940 reviews. That suggests it reflects installs or usage, but this is an inference.
>   - Counts change during the day. Judge.me showed 50,993 on the category page and 50,995 on its listing a few minutes later.
> - **Raw HTML and scripts** are kept in the session scratchpad: `/tmp/claude-0/-home-user-free/47684845-0277-515f-9706-10030a99f619/scratchpad/shopify_raw/` (data) and `.../scratchpad/scripts/` (parsers `parse_cards.py`, `parse_app.py`, `rank.py`).

---

## Q1. What is the full category tree on apps.shopify.com, and how many apps does each category have?

### Takeaway
On 2026-11-30 the App Store taxonomy has **7 top-level categories, 32 second-level groups and 122 leaf categories** (161 category URLs in Shopify's category sitemap). Shopify shows app counts only on leaf pages. The most crowded leaves among those checked are **Analytics (1,353 apps), Discounts (1,071), Upsell and cross-sell (1,063), SEO (982) and Chat (901)**. The homepage still says "over 16,000 apps", while the zh-TW app sitemap lists **25,816** app URLs.

### Cited Findings
- **The 7 top-level categories and their 32 groups**, with leaf categories in brackets ("-other" leaves omitted). Source for all bullets: [Shopify category sitemap](https://apps.shopify.com/sitemap_categories_en.xml) and the top-level pages, e.g. [Marketing and conversion](https://apps.shopify.com/categories/marketing-and-conversion).
  - **Sales channels** (2 groups). Selling online [marketplaces, product feeds, store data importer]. Selling in person [retail, SKU & barcodes, store locator].
  - **Finding products** (1 group). Sourcing options [dropshipping, print on demand (POD), wholesale].
  - **Selling products** (4 groups):
    - Digital goods & services [digital products, event booking, NFTs & tokengating]
    - Custom products [custom file upload, product variants]
    - Payments [pay later, payment experience, subscriptions]
    - Pricing [pricing optimization, pricing quotes]
  - **Orders and shipping** (4 groups):
    - Shipping solutions [delivery & pickup, shipping, shipping rates, 3PL]
    - Inventory [ERP, inventory optimization, inventory sync]
    - Orders [invoices & receipts, order editing, order tracking]
    - Returns & warranty [returns & exchanges, warranties & insurance]
  - **Store design** (9 groups):
    - Storefronts [mobile app builder, page builder]
    - Search & navigation [navigation & menus, search & filters]
    - Notifications [banners, forms, pop-ups]
    - Images & media [3D/AR/VR, image editor, image gallery, video & livestream]
    - Internationalization [cookie consent, currency & translation, geolocation]
    - Product display [collections, product comparison]
    - Design elements [animation & effects, badges & icons]
    - Site optimization [accessibility, SEO]
    - Content [blogs, metafields, product content]
  - **Marketing and conversion** (8 groups):
    - Advertising [ads, affiliate programs]
    - Social trust [product reviews, social proof]
    - Marketing [abandoned cart, email marketing, SMS marketing, web push]
    - Upsell & bundles [countdown timer, pre-orders, product bundles, stock alerts, upsell & cross-sell]
    - Gifts [gift cards, gift wrap & messages]
    - Checkout [cart customization, order limits]
    - Promotions [discounts, giveaways & contests]
    - Customer loyalty [donations, loyalty & rewards, wishlists]
  - **Store management** (4 groups):
    - Support [chat, FAQ, helpdesk, surveys]
    - Operations [analytics, bulk editor, staff notifications, workflow automation]
    - Security [accounts & login, anti-theft, fraud, legal]
    - Finances [accounting, taxes]
- **Size counts:**
  - The homepage says "over 16,000 apps" — [apps.shopify.com](https://apps.shopify.com/)
  - The zh-TW apps sitemap lists 25,816 app URLs (one per listed app, with `?locale=zh-TW`) — [sitemap_apps_zh_tw.xml](https://apps.shopify.com/sitemap_apps_zh_tw.xml)
- **Several requested feature types have no leaf category of their own** and are found only by search: size chart, referral, free gift (which sits under "Discounts" or "Gifts – Other"), profit analytics (under "Analytics"), B2B/wholesale (split across "Pricing quotes", "Wholesale" sourcing and "Accounts and login"), and trust badges (under "Badges and icons") — [category sitemap](https://apps.shopify.com/sitemap_categories_en.xml)
- **App counts shown on the leaf pages** (page header "N apps", read 2026-11-30):

| Leaf category (Shopify name) | Apps listed | URL |
|---|---|---|
| Analytics | 1,353 | [link](https://apps.shopify.com/categories/store-management-operations-analytics/all) |
| Discounts | 1,071 | [link](https://apps.shopify.com/categories/marketing-and-conversion-promotions-discounts/all) |
| Upsell and cross-sell | 1,063 | [link](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-upsell-and-cross-sell/all) |
| SEO | 982 | [link](https://apps.shopify.com/categories/store-design-site-optimization-seo/all) |
| Chat | 901 | [link](https://apps.shopify.com/categories/store-management-support-chat/all) |
| Delivery and pickup | 567 | [link](https://apps.shopify.com/categories/orders-and-shipping-shipping-solutions-delivery-and-pickup/all) |
| Inventory sync | 547 | [link](https://apps.shopify.com/categories/orders-and-shipping-inventory-inventory-sync/all) |
| Product variants | 545 | [link](https://apps.shopify.com/categories/selling-products-custom-products-product-variants/all) |
| Invoices and receipts | 488 | [link](https://apps.shopify.com/categories/orders-and-shipping-orders-invoices-and-receipts/all) |
| Product bundles | 480 | [link](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-product-bundles/all) |
| Pop-ups | 457 | [link](https://apps.shopify.com/categories/store-design-notifications-pop-ups/all) |
| Product reviews | 434 | [link](https://apps.shopify.com/categories/marketing-and-conversion-social-trust-product-reviews/all) |
| Loyalty and rewards | 424 | [link](https://apps.shopify.com/categories/marketing-and-conversion-customer-loyalty-loyalty-and-rewards/all) |
| Badges and icons | 389 | [link](https://apps.shopify.com/categories/store-design-design-elements-badges-and-icons/all) |
| Email marketing | 377 | [link](https://apps.shopify.com/categories/marketing-and-conversion-marketing-email-marketing/all) |
| Page builder | 339 | [link](https://apps.shopify.com/categories/store-design-storefronts-page-builder/all) |
| Social proof | 332 | [link](https://apps.shopify.com/categories/marketing-and-conversion-social-trust-social-proof/all) |
| Image editor | 331 | [link](https://apps.shopify.com/categories/store-design-images-and-media-image-editor/all) |
| Search and filters | 315 | [link](https://apps.shopify.com/categories/store-design-search-and-navigation-search-and-filters/all) |
| Order tracking | 314 | [link](https://apps.shopify.com/categories/orders-and-shipping-orders-order-tracking/all) |
| Stock alerts | 294 | [link](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-stock-alerts/all) |
| Fraud | 269 | [link](https://apps.shopify.com/categories/store-management-security-fraud/all) |
| Product feeds | 266 | [link](https://apps.shopify.com/categories/sales-channels-selling-online-product-feeds/all) |
| Returns and exchanges | 257 | [link](https://apps.shopify.com/categories/orders-and-shipping-returns-and-warranty-returns-and-exchanges/all) |
| Helpdesk | 249 | [link](https://apps.shopify.com/categories/store-management-support-helpdesk/all) |
| Wishlists | 235 | [link](https://apps.shopify.com/categories/marketing-and-conversion-customer-loyalty-wishlists/all) |
| Affiliate programs | 229 | [link](https://apps.shopify.com/categories/marketing-and-conversion-advertising-affiliate-programs/all) |
| Marketplaces | 220 | [link](https://apps.shopify.com/categories/sales-channels-selling-online-marketplaces/all) |
| Pricing quotes | 212 | [link](https://apps.shopify.com/categories/selling-products-pricing-pricing-quotes/all) |
| Forms | 203 | [link](https://apps.shopify.com/categories/store-design-notifications-forms/all) |
| Currency and translation | 194 | [link](https://apps.shopify.com/categories/store-design-internationalization-currency-and-translation/all) |
| Countdown timer | 159 | [link](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-countdown-timer/all) |
| Subscriptions | 154 | [link](https://apps.shopify.com/categories/selling-products-payments-subscriptions/all) |
| SMS marketing | 142 | [link](https://apps.shopify.com/categories/marketing-and-conversion-marketing-sms-marketing/all) |
| Pre-orders | 129 | [link](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-pre-orders/all) |
| Cookie consent | 86 | [link](https://apps.shopify.com/categories/store-design-internationalization-cookie-consent/all) |
| Gifts - Other | 75 | [link](https://apps.shopify.com/categories/marketing-and-conversion-gifts-gifts-other/all) |

- The zh-TW category page shows the same count and the same order as the English page. For example, Product reviews shows "434 個應用程式" with an identical top-12 sequence — [Product reviews, zh-TW](https://apps.shopify.com/categories/marketing-and-conversion-social-trust-product-reviews/all?locale=zh-TW)

### Inferences
- App count measures **supply and competition, not demand**. Analytics, Discounts, Upsell and SEO each have about 1,000 or more competitors. Cookie consent (86), Pre-orders (129), SMS (142) and Subscriptions (154) are small fields. Comparing these counts with the review totals in Q3 points to categories with **high demand and few competitors**:
  - Subscriptions: 17,981 reviews across the top 5, 154 apps
  - Pre-orders/back-in-stock: 13,898 to 16,252 reviews, 129 to 294 apps
  - Cookie consent: 7,226 reviews, 86 apps
  - Page builder: 18,765 reviews, 339 apps
- Shopify's taxonomy has no leaf for "Taiwan/local logistics" or "e-invoice". Taiwan apps sit under generic leaves (Delivery and pickup, Shipping, Invoices and receipts). See Q5.

### Gaps
- Shopify does not show app counts for top-level or second-level categories, only for leaves. I counted 37 of the 122 leaves (budget of about 150 requests). Counts for the other 85 leaves were not collected.
- The 25,816 sitemap figure and the "over 16,000" homepage text measure different things: the sitemap may include unlisted or regional apps, and the homepage figure is marketing copy. Shopify does not explain the difference.

---

## Q2. Top ~5 apps per requested category: exact review count, rating, pricing, free plan and BFS (as of 2026-11-30)

### Takeaway
Leaders in every category are almost all **freemium** ("Free plan available"), rated **4.7–5.0★**, and most carry the **Built for Shopify** badge. The main exceptions without BFS are Shopify's own apps, the channel apps (TikTok, Meta, Google), Klaviyo, Omnisend, Yotpo, Recharge, 17TRACK and Booster SEO.

The biggest review bases are:
- **Judge.me** (50,993)
- the channel apps: **TikTok** (16,064) and **Shop** (10,734)
- **Shopify Flow** (15,938; workflow automation)
- **Loox** (10,232)
- **Appstle Subscriptions** (9,401)
- **Pop Convert** (8,700)
- **CWILL Popup Email Marketing** (7,673)
- **Kaching Bundles** (6,960)
- **DSers** (6,497; dropshipping)

Three apps the earlier notes ranked as leaders are now **"not currently available on the Shopify App Store"**: **Privy, Rebuy and Avada Boost Sales**.

### Cited Findings

**How to read the tables:**
- "Card pricing label" is Shopify's own summary on the app card.
- "Free plan?" is **Yes** when the label is "Free plan available" or "Free". "Install free" means "Free to install" with no explicit free plan (paid or usage charges usually apply).
- "Plan prices" and "zh-TW UI" (whether the listing's *Languages* field includes Chinese (Traditional)) are filled only for the 17 top apps whose listing page I opened.
- Categories are ordered by their Q3 rank.
- Assignment rules used:
  - Kaching Bundles, Fast Bundles and Bundler count under Bundles, not Upsell.
  - BOGOS counts under Free gift.
  - Hextom Upsell Sales Boost counts under Countdown/urgency.
  - Shopify Forms counts under Pop-ups/email capture.
  - Shopify Flow (15,938 reviews, listed by Shopify inside "Email marketing") is excluded as workflow automation.
  - Back-in-stock and Pre-order share three apps (Notify Me!, STOQ, PreOrder Globo) because those apps do both.

#### 1. Product reviews 商品評價 — top-5 total 72,807 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/marketing-and-conversion-social-trust-product-reviews/all); [search "product reviews", Most popular](https://apps.shopify.com/search?q=product+reviews&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Judge.me Product Reviews App](https://apps.shopify.com/judgeme) | 50,993 | 5.0 | Free plan available | Yes | Yes | Forever Free Free; Awesome $15 / month — zh-TW UI: Yes |
| [Loox ‑ Product Reviews App](https://apps.shopify.com/loox) | 10,232 | 4.9 | Free plan available | Yes | Yes | Beginner Free; Convert $49.99 / month; Unlimited $299.99 / month — zh-TW UI: No |
| [Yotpo: Product Reviews App](https://apps.shopify.com/yotpo-social-reviews) | 4,629 | 4.8 | Free plan available | Yes | No |  |
| [Stamped Product Reviews & UGC](https://apps.shopify.com/product-reviews-addon) | 3,752 | 4.7 | From $23/month | No | No |  |
| [AG Product Reviews App & UGC](https://apps.shopify.com/air-reviews) | 3,201 | 4.9 | Free | Yes | No |  |

#### 2. Marketplace / multichannel 多通路銷售 — top-5 total 43,389 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/sales-channels-selling-online-marketplaces/all); [search "marketplace", Most popular](https://apps.shopify.com/search?q=marketplace&sort_by=popular); [search "product feed", Most popular](https://apps.shopify.com/search?q=product+feed&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [TikTok](https://apps.shopify.com/tiktok) | 16,064 | 4.8 | Free to install | Install free (no free-plan label) | No |  |
| [Shop](https://apps.shopify.com/shop) | 10,734 | 4.9 | Free | Yes | No |  |
| [Facebook & Instagram](https://apps.shopify.com/facebook) | 5,927 | 3.9 | Free to install | Install free (no free-plan label) | No |  |
| [Google & YouTube](https://apps.shopify.com/google) | 5,678 | 4.5 | Free to install | Install free (no free-plan label) | No |  |
| [Simprosys Google Shopping Feed](https://apps.shopify.com/google-shopping-feed) | 4,986 | 4.9 | Free trial available | No | No |  |

#### 3. Pop-ups / email capture 彈窗名單收集 — top-5 total 19,724 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/store-design-notifications-pop-ups/all); [search "popup", Most popular](https://apps.shopify.com/search?q=popup&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Pop Convert ‑ Pop Ups, Banners](https://apps.shopify.com/pop-convert) | 8,700 | 4.9 | Free plan available | Yes | Yes | For new stores Free; Shopify Basic $15 / month; Shopify Grow $29 / month; Shopify Advanced $79 / month — zh-TW UI: No |
| [CWILL Popup Email Marketing](https://apps.shopify.com/ecomsend) | 7,673 | 4.9 | Free plan available | Yes | Yes | Free Free; Essential $11.90 / month; Pro $29.90 / month; Premium $79.90 / month — zh-TW UI: Yes |
| [TA Banner Slider, Sales Pop up](https://apps.shopify.com/bss-banner-pop-up) | 1,284 | 5.0 | Free plan available | Yes | Yes |  |
| [Attrac Popup, Announcement Bar](https://apps.shopify.com/announcement-bar-maker-by-apphero) | 1,277 | 5.0 | Free plan available | Yes | Yes |  |
| [Shopify Forms](https://apps.shopify.com/shopify-forms) | 790 | 4.5 | Free | Yes | No |  |

#### 4. Bundles / volume discounts 組合與數量折扣 — top-5 total 18,907 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-product-bundles/all); [search "product bundles", Most popular](https://apps.shopify.com/search?q=product+bundles&sort_by=popular); [search "volume discount", Most popular](https://apps.shopify.com/search?q=volume+discount&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Kaching Bundles App & Upsells](https://apps.shopify.com/bundle-deals) | 6,960 | 5.0 | Free to install | Install free (no free-plan label) | Yes | Development stores Free to install; Starter $14.99 / month; Scale $29.99 / month; Pro $59.99 / month — zh-TW UI: No |
| [FBP: Fast Bundles & Upsell App](https://apps.shopify.com/fast-bundle-product-bundles) | 3,720 | 5.0 | Free to install | Install free (no free-plan label) | No |  |
| [Pumper Bundles Quantity Breaks](https://apps.shopify.com/pumper-quantity-breaks-product-bundles-discounts) | 3,699 | 4.9 | Free plan available | Yes | Yes |  |
| [Bundler » Product Bundles App](https://apps.shopify.com/bundler-product-bundles) | 2,814 | 4.9 | Free plan available | Yes | Yes |  |
| [AOV.ai Bundles Volume Discount](https://apps.shopify.com/aov-bundle-upsell) | 1,714 | 5.0 | Free | Yes | Yes |  |

#### 5. Page builder 頁面編輯器 — top-5 total 18,765 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/store-design-storefronts-page-builder/all); [search "page builder", Most popular](https://apps.shopify.com/search?q=page+builder&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [PageFly ✦ AI Page Builder](https://apps.shopify.com/pagefly) | 5,937 | 4.9 | Free plan available | Yes | Yes | Free Free; Builder $24 / month; Accelerate $99 / month; Enterprise $299 / month — zh-TW UI: Yes |
| [GemPages Landing Page Builder](https://apps.shopify.com/gempages) | 4,303 | 4.9 | Free plan available | Yes | Yes |  |
| [EComposer Landing Page Builder](https://apps.shopify.com/ecomposer) | 3,451 | 4.9 | Free plan available | Yes | Yes |  |
| [Section Store & Cart Drawer](https://apps.shopify.com/section-factory) | 3,091 | 4.9 | Free to install | Install free (no free-plan label) | Yes |  |
| [Shogun ‑ Landing Page Builder](https://apps.shopify.com/shogun) | 1,983 | 4.8 | Free plan available | Yes | No |  |

#### 6. SEO — top-5 total 18,333 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/store-design-site-optimization-seo/all); [search "seo", Most popular](https://apps.shopify.com/search?q=seo&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [BOOSTER AI SEO + AEO OPTIMIZER](https://apps.shopify.com/booster-apps-seo-optimizer) | 5,491 | 4.8 | Free plan available | Yes | No | FREE Free; Pro $39 / month; Premium $69 / month — zh-TW UI: No |
| [Avada AI SEO Visibility](https://apps.shopify.com/avada-seo-suite) | 4,695 | 4.9 | Free plan available | Yes | Yes |  |
| [SEOLab: All in 1 SEO & AI SEO](https://apps.shopify.com/seolab) | 3,037 | 5.0 | Free plan available | Yes | No |  |
| [Tapita AI SEO Optimizer, Speed](https://apps.shopify.com/google-seo-schema-meta-data) | 2,645 | 5.0 | Free plan available | Yes | Yes |  |
| [SearchPie: SEO, AI & Schema](https://apps.shopify.com/seo-booster) | 2,465 | 4.9 | Free plan available | Yes | Yes |  |

#### 7. Subscriptions 訂閱制 — top-5 total 17,981 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/selling-products-payments-subscriptions/all); [search "subscriptions", Most popular](https://apps.shopify.com/search?q=subscriptions&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Appstle℠ Subscriptions App](https://apps.shopify.com/subscriptions-by-appstle) | 9,401 | 5.0 | Free plan available | Yes | Yes | FREE Free; STARTER $10 / month; BUSINESS (Biz) $30 / month; BUSINESS PREMIUM $100 / month — zh-TW UI: No |
| [Seal Subscriptions App](https://apps.shopify.com/seal-subscriptions) | 3,201 | 4.9 | Free plan available | Yes | Yes |  |
| [Recharge Subscriptions App](https://apps.shopify.com/subscription-payments) | 3,161 | 4.8 | Free trial available | No | No |  |
| [Kaching Subscriptions App](https://apps.shopify.com/kaching-subscriptions) | 1,279 | 5.0 | Free plan available | Yes | Yes |  |
| [Subi Subscriptions/Memberships](https://apps.shopify.com/subi-subscriptions-memberships) | 939 | 4.9 | Free plan available | Yes | Yes |  |

#### 8. Back-in-stock 貨到通知 — top-5 total 16,252 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-stock-alerts/all); [search "back in stock", Most popular](https://apps.shopify.com/search?q=back+in+stock&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Back In Stock,Notify Me: Kbite](https://apps.shopify.com/cartbite) | 4,507 | 5.0 | Free plan available | Yes | Yes | Free Free; Basic $5 / month; Starter $9 / month; Pro $19 / month — zh-TW UI: Yes |
| [Notify Me! Back in Stock Alert](https://apps.shopify.com/preorder-back-in-stock) | 4,076 | 4.9 | Free plan available | Yes | Yes |  |
| [Preorder, Back In Stock ‑ STOQ](https://apps.shopify.com/back-in-stock-restock-alerts) | 4,004 | 5.0 | Free plan available | Yes | Yes |  |
| [PreOrder Globo / Back in Stock](https://apps.shopify.com/pre-order-pro) | 2,006 | 4.9 | Free plan available | Yes | Yes |  |
| [REZ Preorder, Back In Stock](https://apps.shopify.com/rez-back-in-stock-notify-me) | 1,659 | 5.0 | Free plan available | Yes | Yes |  |

#### 9. Email marketing 電子報 — top-5 total 15,666 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/marketing-and-conversion-marketing-email-marketing/all); [search "email marketing", Most popular](https://apps.shopify.com/search?q=email+marketing&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Shopify Messaging](https://apps.shopify.com/shopify-messaging) | 4,980 | 4.8 | Free to install | Install free (no free-plan label) | No |  |
| [Klaviyo: Email Marketing & SMS](https://apps.shopify.com/klaviyo-email-marketing) | 3,489 | 4.7 | Free to install | Install free (no free-plan label) | No | Free Free to install; SMS $15 / month; Email $20 / month — zh-TW UI: No |
| [Omnisend Email Marketing & SMS](https://apps.shopify.com/omnisend) | 3,254 | 4.7 | Free plan available | Yes | No |  |
| [Brevo PushOwl: Email,Push,SMS](https://apps.shopify.com/pushowl) | 2,331 | 4.8 | Free plan available | Yes | No |  |
| [Mailchimp Email SMS Marketing](https://apps.shopify.com/mailchimp) | 1,612 | 4.8 | Free plan available | Yes | No |  |

#### 10. Product options 商品客製選項 — top-5 total 15,385 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/selling-products-custom-products-product-variants/all); [search "product options", Most popular](https://apps.shopify.com/search?q=product+options&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Globo Product Options, Variant](https://apps.shopify.com/product-options-pro) | 5,365 | 4.9 | Free plan available | Yes | Yes | FREE Free; PREMIUM $7.43 / month; ADVANCED $14.93 / month — zh-TW UI: No |
| [Easify Custom Product Options](https://apps.shopify.com/easify-product-options) | 3,288 | 4.9 | Free plan available | Yes | Yes |  |
| [Infinite Options](https://apps.shopify.com/custom-options) | 2,642 | 4.7 | Free plan available | Yes | Yes |  |
| [OPTIS Product Options, Variant](https://apps.shopify.com/product-options-by-bss) | 2,394 | 4.9 | Free plan available | Yes | Yes |  |
| [Aris Product Options, Variants](https://apps.shopify.com/aris-product-options) | 1,696 | 5.0 | Free plan available | Yes | No |  |

#### 11. Pre-order 預購 — top-5 total 13,898 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-pre-orders/all); [search "pre order", Most popular](https://apps.shopify.com/search?q=pre+order&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Notify Me! Back in Stock Alert](https://apps.shopify.com/preorder-back-in-stock) | 4,076 | 4.9 | Free plan available | Yes | Yes |  |
| [Preorder, Back In Stock ‑ STOQ](https://apps.shopify.com/back-in-stock-restock-alerts) | 4,004 | 5.0 | Free plan available | Yes | Yes |  |
| [Preorder Now Presale Timesact](https://apps.shopify.com/timesact-discount-pre-order) | 2,153 | 5.0 | Free plan available | Yes | Yes |  |
| [PreOrder Globo / Back in Stock](https://apps.shopify.com/pre-order-pro) | 2,006 | 4.9 | Free plan available | Yes | Yes |  |
| [REZ Preorder, Back In Stock](https://apps.shopify.com/rez-back-in-stock-notify-me) | 1,659 | 5.0 | Free plan available | Yes | Yes |  |

#### 12. Order tracking 物流追蹤 — top-5 total 11,536 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/orders-and-shipping-orders-order-tracking/all); [search "order tracking", Most popular](https://apps.shopify.com/search?q=order+tracking&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [17TRACK Order Tracking](https://apps.shopify.com/17track) | 4,642 | 4.9 | Free plan available | Yes | No | Free Free; Basic $9 / month; Pro $49 / month; Premium $159 / month — zh-TW UI: Yes |
| [CWILL Order Tracking](https://apps.shopify.com/parcelpanel) | 3,242 | 4.9 | Free plan available | Yes | Yes |  |
| [Track123 Order Tracking](https://apps.shopify.com/track123) | 1,754 | 4.9 | Free plan available | Yes | No |  |
| [AfterShip Tracking & Returns](https://apps.shopify.com/aftership) | 1,522 | 4.6 | Free to install | Install free (no free-plan label) | Yes |  |
| [Route ‑ Protection & Tracking](https://apps.shopify.com/route) | 376 | 4.1 | Free to install | Install free (no free-plan label) | No |  |

#### 13. Upsell & cross-sell 加價購／交叉銷售 — top-5 total 11,497 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-upsell-and-cross-sell/all); [search "upsell cross sell", Most popular](https://apps.shopify.com/search?q=upsell+cross+sell&sort_by=popular); [search "post purchase upsell", Most popular](https://apps.shopify.com/search?q=post+purchase+upsell&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Upsell ‑ Post Purchase Upsell](https://apps.shopify.com/reconvert-upsell-cross-sell) | 3,158 | 4.8 | Free plan available | Yes | Yes |  |
| [Upsell & Cross Sell — Selleasy](https://apps.shopify.com/upsell-cross-sell-kit-1) | 2,825 | 4.9 | Free plan available | Yes | No |  |
| [Essential Upsell & Cross Sell](https://apps.shopify.com/essential-post-purchase-upsell) | 2,539 | 5.0 | Free plan available | Yes | Yes |  |
| [Kaching CartDrawer Cart Upsell](https://apps.shopify.com/cart-upsell) | 1,713 | 5.0 | Free plan available | Yes | Yes |  |
| [Essent Cart Drawer Cart Upsell](https://apps.shopify.com/essential-cart-drawer) | 1,262 | 5.0 | Free plan available | Yes | Yes |  |

#### 14. Loyalty & rewards 會員點數 — top-5 total 11,457 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/marketing-and-conversion-customer-loyalty-loyalty-and-rewards/all); [search "loyalty rewards", Most popular](https://apps.shopify.com/search?q=loyalty+rewards&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Smile: Loyalty Program Rewards](https://apps.shopify.com/smile-io) | 4,715 | 4.9 | Free plan available | Yes | Yes | Free Free; Essential $15 / month; Standard $79 / month; Growth $199 / month — zh-TW UI: No |
| [BON Loyalty Program & Rewards](https://apps.shopify.com/bon-loyalty-rewards) | 2,012 | 5.0 | Free plan available | Yes | Yes |  |
| [Joy Loyalty Program Rewards](https://apps.shopify.com/joyio) | 1,784 | 4.9 | Free plan available | Yes | Yes |  |
| [Appstle Loyalty Program Reward](https://apps.shopify.com/appstle-loyalty) | 1,508 | 5.0 | Free plan available | Yes | Yes |  |
| [Rivo: Loyalty Program, Rewards](https://apps.shopify.com/rivo-loyalty) | 1,438 | 4.7 | Free plan available | Yes | No |  |

#### 15. Live chat / helpdesk 線上客服 — top-5 total 10,878 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/store-management-support-chat/all); [search "live chat", Most popular](https://apps.shopify.com/search?q=live+chat&sort_by=popular); [search "helpdesk", Most popular](https://apps.shopify.com/search?q=helpdesk&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Shopify Inbox](https://apps.shopify.com/inbox) | 5,853 | 4.5 | Free | Yes | No |  |
| [Chatty AI Chatbot & Live Chat](https://apps.shopify.com/chatty) | 1,890 | 4.9 | Free plan available | Yes | Yes |  |
| [Tidio: AI Chatbot & Live Chat](https://apps.shopify.com/tidio-chat) | 1,365 | 4.8 | Free plan available | Yes | No |  |
| [Pushdaddy Many Chat ,Cloud API](https://apps.shopify.com/live-chat-and-cloud-api) | 938 | 4.3 | $2.99/month | No | No |  |
| [Dondy: WhatsApp Marketing+Chat](https://apps.shopify.com/dondy-marketing-ai) | 832 | 4.9 | Free plan available | Yes | Yes |  |

#### 16. Free gift / BOGO 滿額贈 — top-5 total 9,023 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/marketing-and-conversion-promotions-discounts/all); [search "free gift", Most popular](https://apps.shopify.com/search?q=free+gift&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [BOGOS: Free Gift Bundle Upsell](https://apps.shopify.com/freegifts) | 4,859 | 5.0 | Free plan available | Yes | Yes | Free Free; Basic $29.99 / month; Grow $49.99 / month; Plus $109.99 / month — zh-TW UI: No |
| [Kite Discount, Free Gift, BOGO](https://apps.shopify.com/kite-free-gift) | 1,452 | 4.9 | Free to install | Install free (no free-plan label) | Yes |  |
| [EG Auto Add to Cart Free Gift](https://apps.shopify.com/gifter-cart-auto-include) | 1,183 | 4.9 | Free plan available | Yes | Yes |  |
| [AOV.ai Free Gifts BOGO Offer](https://apps.shopify.com/avada-upsell) | 898 | 5.0 | Free plan available | Yes | Yes |  |
| [Monk Free Gift with Purchase](https://apps.shopify.com/monk-free-gift-with-purchase) | 631 | 4.9 | Free trial available | No | Yes |  |

#### 17. Social proof / trust badges 社群證明／信任徽章 — top-5 total 8,176 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/marketing-and-conversion-social-trust-social-proof/all); [search "trust badges", Most popular](https://apps.shopify.com/search?q=trust+badges&sort_by=popular); [search "sales pop", Most popular](https://apps.shopify.com/search?q=sales+pop&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Instafeed ‑ Instagram Feed](https://apps.shopify.com/instafeed) | 2,343 | 4.9 | Free plan available | Yes | Yes |  |
| [DECO Product Labels & Badges](https://apps.shopify.com/product-labels) | 1,843 | 5.0 | Free plan available | Yes | Yes |  |
| [TA AI Product Labels & Badges](https://apps.shopify.com/product-labels-by-bss) | 1,517 | 4.9 | Free | Yes | Yes |  |
| [Sami AI Product Labels & Badge](https://apps.shopify.com/product-labels-badges-samita) | 1,302 | 5.0 | Free plan available | Yes | Yes |  |
| [Essential Trust Badges & Icons](https://apps.shopify.com/essential-icon-badge-banners) | 1,171 | 5.0 | Free plan available | Yes | Yes |  |

#### 18. Affiliate 聯盟行銷 — top-5 total 7,902 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/marketing-and-conversion-advertising-affiliate-programs/all); [search "affiliate", Most popular](https://apps.shopify.com/search?q=affiliate&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [UpPromote Affiliate Marketing](https://apps.shopify.com/affliate-by-secomapp) | 3,970 | 4.9 | Free plan available | Yes | Yes | Free plan Free; Growth $29.99 / month; Professional $89.99 / month; Enterprise $199.99 / month — zh-TW UI: Yes |
| [BixGrow Affiliate Marketing](https://apps.shopify.com/bixgrow-affiliate-marketing) | 1,339 | 4.9 | Free plan available | Yes | No |  |
| [Affiliate Marketing ReferrLy](https://apps.shopify.com/affiliatery) | 1,149 | 5.0 | Free plan available | Yes | Yes |  |
| [GOAFFPRO ‑ Affiliate Marketing](https://apps.shopify.com/goaffpro) | 950 | 4.6 | Free plan available | Yes | No |  |
| [Refersion: Affiliate Marketing](https://apps.shopify.com/refersion) | 494 | 4.8 | Free plan available | Yes | No |  |

#### 19. Cookie consent — top-5 total 7,226 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/store-design-internationalization-cookie-consent/all); [search "cookie consent", Most popular](https://apps.shopify.com/search?q=cookie+consent&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Pandectes GDPR Compliance](https://apps.shopify.com/gdpr-cookie-consent) | 3,137 | 5.0 | Free plan available | Yes | Yes |  |
| [Consentmo GDPR Compliance](https://apps.shopify.com/gdpr-backpack) | 2,030 | 5.0 | Free plan available | Yes | No |  |
| [Avada GDPR Cookie Consent](https://apps.shopify.com/avada-cookie-bar) | 908 | 5.0 | Free plan available | Yes | Yes |  |
| [Nova: GDPR Cookie Consent](https://apps.shopify.com/eu-cookie-bar) | 840 | 4.7 | Free | Yes | No |  |
| [Consentik GDPR Cookie Banner](https://apps.shopify.com/eu-cookies-notification) | 311 | 4.8 | Free plan available | Yes | Yes |  |

#### 20. Translation 多語系翻譯 — top-5 total 7,028 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/store-design-internationalization-currency-and-translation/all); [search "translation", Most popular](https://apps.shopify.com/search?q=translation&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Transcy: AI Language Translate](https://apps.shopify.com/transcy-multiple-languages) | 2,554 | 4.6 | Free plan available | Yes | Yes | Free Free; Local Plus $14.90 / month; Continental $69 / month; Cross-Border $99 / month — zh-TW UI: Yes |
| [Shopify Translate & Adapt](https://apps.shopify.com/translate-and-adapt) | 1,373 | 4.4 | Free | Yes | No |  |
| [Hextom AI Translate & Currency](https://apps.shopify.com/translate-my-store) | 1,224 | 4.7 | Free plan available | Yes | Yes |  |
| [T Lab ‑ AI Language Translate](https://apps.shopify.com/content-translation) | 1,050 | 5.0 | Free to install | Install free (no free-plan label) | Yes |  |
| [Weglot: AI Translation & SEO](https://apps.shopify.com/weglot) | 827 | 4.5 | Free plan available | Yes | No |  |

#### 21. Inventory sync 庫存同步（含市集串接） — top-5 total 6,493 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/orders-and-shipping-inventory-inventory-sync/all); [search "inventory sync", Most popular](https://apps.shopify.com/search?q=inventory+sync&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [QuickSync: Etsy Integration](https://apps.shopify.com/quicksync-etsy) | 2,028 | 4.8 | Free trial available | No | No |  |
| [DPL ‑ eBay Integration](https://apps.shopify.com/ebay-integration-dpl) | 1,313 | 4.9 | Free trial available | No | Yes |  |
| [CedCommerce Amazon Channel](https://apps.shopify.com/amazon-by-cedcommerce) | 1,178 | 4.6 | Free to install | Install free (no free-plan label) | Yes |  |
| [LitCommerce eBay Etsy Amazon +](https://apps.shopify.com/litcommerce) | 997 | 4.8 | Free trial available | No | No |  |
| [DPL ‑ Etsy Integration & Sync](https://apps.shopify.com/etsy-integration-dpl) | 977 | 4.9 | Free trial available | No | Yes |  |

#### 22. Search & filters 搜尋篩選 — top-5 total 6,474 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/store-design-search-and-navigation-search-and-filters/all); [search "search filter", Most popular](https://apps.shopify.com/search?q=search+filter&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Smart Product Filter & Search](https://apps.shopify.com/product-filter-and-search) | 2,452 | 4.9 | Free plan available | Yes | Yes |  |
| [Boost AI Search & Filter](https://apps.shopify.com/product-filter-search) | 1,632 | 4.7 | Free trial available | No | No |  |
| [Searchanise AI Search & Filter](https://apps.shopify.com/searchanise) | 1,274 | 4.7 | Free plan available | Yes | No |  |
| [Wiser ‑ AI Search & Upsell App](https://apps.shopify.com/recommended-products-wiser) | 565 | 4.9 | Free to install | Install free (no free-plan label) | No |  |
| [XCloud Search & Product Filter](https://apps.shopify.com/cloudsearch) | 551 | 4.9 | Free to install | Install free (no free-plan label) | Yes |  |

#### 23. Forms 表單 — top-5 total 6,368 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/store-design-notifications-forms/all); [search "form builder", Most popular](https://apps.shopify.com/search?q=form+builder&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Powerful Contact Form Builder](https://apps.shopify.com/form-builder-contact-form) | 2,707 | 4.9 | Free plan available | Yes | Yes |  |
| [Hulk Contact Form Builder](https://apps.shopify.com/form-builder-by-hulkapps) | 2,054 | 4.9 | Free plan available | Yes | Yes |  |
| [POWR Contact Form Builder](https://apps.shopify.com/powr-form-builder) | 693 | 4.6 | Free plan available | Yes | Yes |  |
| [Pify AI Contact Form Builder](https://apps.shopify.com/pify-form-builder) | 478 | 4.7 | Free plan available | Yes | No |  |
| [Qikify Contact Form Builder](https://apps.shopify.com/contact-form-by-qikify) | 436 | 4.9 | Free plan available | Yes | Yes |  |

#### 24. Invoices / order printer 發票／出貨單列印 — top-5 total 6,333 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/orders-and-shipping-orders-invoices-and-receipts/all); [search "invoice", Most popular](https://apps.shopify.com/search?q=invoice&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Order Printer Pro: PDF Invoice](https://apps.shopify.com/order-printer-pro) | 3,111 | 4.9 | Free to install | Install free (no free-plan label) | Yes | FREE Free to install; STARTER $10 / month; GROWTH $20 / month; SCALE $40 / month — zh-TW UI: Yes |
| [Vify Order Printer PDF Invoice](https://apps.shopify.com/vify-order-printer) | 1,220 | 4.9 | Free plan available | Yes | Yes |  |
| [Order Printer Templates](https://apps.shopify.com/order-printer-templates) | 781 | 4.9 | Free to install | Install free (no free-plan label) | Yes |  |
| [Avada PDF Invoice Generator](https://apps.shopify.com/avada-pdf-invoice) | 716 | 4.9 | Free plan available | Yes | Yes |  |
| [WebPlanex: GST Invoice India](https://apps.shopify.com/gst-invoice-india) | 505 | 5.0 | Free trial available | No | Yes |  |

#### 25. Image optimization 圖片優化 — top-5 total 5,713 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/store-design-images-and-media-image-editor/all); [search "image optimizer", Most popular](https://apps.shopify.com/search?q=image+optimizer&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Tiny SEO Speed Image Optimizer](https://apps.shopify.com/smart-image-optimizer) | 2,619 | 5.0 | Free plan available | Yes | Yes |  |
| [Smart SEO AI & Image Optimizer](https://apps.shopify.com/smart-seo) | 964 | 4.9 | Free plan available | Yes | Yes |  |
| [Avada Image & Page Speed Up](https://apps.shopify.com/ap-speed-optimizer) | 765 | 5.0 | Free plan available | Yes | Yes |  |
| [SEO Image Optimizer Wizard](https://apps.shopify.com/benchmark-hero) | 716 | 4.8 | Free | Yes | No |  |
| [Hextom: Bulk Image Edit & SEO](https://apps.shopify.com/bulk-image-edit) | 649 | 4.8 | Free plan available | Yes | No |  |

#### 26. Delivery date / local pickup 指定到貨日／自取 — top-5 total 5,450 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/orders-and-shipping-shipping-solutions-delivery-and-pickup/all); [search "delivery date pickup", Most popular](https://apps.shopify.com/search?q=delivery+date+pickup&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Zapiet ‑ Pickup + Delivery](https://apps.shopify.com/click-and-collect) | 1,914 | 4.9 | Free trial available | No | Yes |  |
| [Pickup Delivery Date Pickeasy](https://apps.shopify.com/order-delivery-date-time) | 1,374 | 4.9 | Free plan available | Yes | Yes |  |
| [Essent Estimated Delivery Date](https://apps.shopify.com/essential-estimated-delivery) | 1,079 | 5.0 | Free plan available | Yes | Yes |  |
| [Delivery Date & Pickup Stellar](https://apps.shopify.com/order-delivery-date-by-identixweb) | 554 | 4.8 | Free plan available | Yes | Yes |  |
| [Estimated Delivery Date ‑ ETA](https://apps.shopify.com/estimated-delivery-days) | 529 | 4.9 | Free plan available | Yes | No |  |

#### 27. Countdown / urgency 倒數計時 — top-5 total 5,157 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-countdown-timer/all); [search "countdown timer", Most popular](https://apps.shopify.com/search?q=countdown+timer&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Essential Countdown Timer Bar](https://apps.shopify.com/essential-countdown-timer) | 1,771 | 5.0 | Free plan available | Yes | Yes |  |
| [Hextom: Upsell Sales Boost](https://apps.shopify.com/ultimate-sales-boost) | 1,513 | 4.8 | Free plan available | Yes | Yes |  |
| [GSC Countdown Timer Bar](https://apps.shopify.com/getsitecontrol-countdown-timer) | 865 | 4.9 | Free plan available | Yes | Yes |  |
| [Hextom: Countdown Timer Bar](https://apps.shopify.com/event-promotion-bar) | 767 | 4.9 | Free plan available | Yes | Yes |  |
| [Timex BFCM Low Stock Urgency](https://apps.shopify.com/countdown-pro) | 241 | 4.8 | Free | Yes | Yes |  |

#### 28. B2B / wholesale B2B 批發 — top-5 total 4,399 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/selling-products-pricing-pricing-quotes/all); [search "b2b wholesale", Most popular](https://apps.shopify.com/search?q=b2b+wholesale&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [BSS B2B Wholesale Pricing](https://apps.shopify.com/b2b-solution-custom-pricing) | 1,210 | 4.9 | Free plan available | Yes | Yes |  |
| [Sami B2B Wholesale Pricing](https://apps.shopify.com/wholesale-sami) | 1,006 | 4.9 | Free plan available | Yes | Yes |  |
| [B2B Wholesale Hub](https://apps.shopify.com/wholesale-hub) | 701 | 4.7 | Free trial available | No | Yes |  |
| [Wholesale Pricing Discount B2B](https://apps.shopify.com/wholesale-pricing-discount) | 763 | 4.9 | Free trial available | No | Yes |  |
| [QS Request a Quote, Hide Price](https://apps.shopify.com/request-for-quote-by-omega) | 719 | 4.8 | Free plan available | Yes | Yes |  |

#### 29. Currency converter 多幣別 — top-5 total 4,371 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/store-design-internationalization-currency-and-translation/all); [search "currency converter", Most popular](https://apps.shopify.com/search?q=currency+converter&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [BUCKS Currency Converter PRO++](https://apps.shopify.com/bucks-currency-converter) | 1,313 | 5.0 | Free plan available | Yes | Yes |  |
| [Beast Currency Converter](https://apps.shopify.com/doubly-currency-converter) | 1,100 | 4.5 | Free plan available | Yes | Yes |  |
| [MLV Auto Currency Converter](https://apps.shopify.com/auto-currency-switcher) | 981 | 4.8 | Free plan available | Yes | No |  |
| [Nova: Multi Currency Converter](https://apps.shopify.com/auto-currency-switcher-1) | 758 | 4.9 | Free | Yes | No |  |
| [Currency Converter Plus](https://apps.shopify.com/currency-converter-plus) | 219 | 4.6 | Free trial available | No | Yes |  |

#### 30. Fraud 防詐 — top-5 total 3,755 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/store-management-security-fraud/all); [search "fraud", Most popular](https://apps.shopify.com/search?q=fraud&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Blockify Fraud Filter, Blocker](https://apps.shopify.com/blockify) | 1,909 | 4.9 | Free plan available | Yes | Yes |  |
| [MIDA Fraud Filter, Bot Blocker](https://apps.shopify.com/mida-fraud-ip-blocker) | 590 | 4.9 | Free plan available | Yes | Yes |  |
| [Synctrack Paypal Chargebacks](https://apps.shopify.com/synctrack) | 449 | 5.0 | Free plan available | Yes | Yes |  |
| [Chargeflow Prevent Chargebacks](https://apps.shopify.com/chargeflow) | 438 | 4.4 | Free to install | Install free (no free-plan label) | No |  |
| [Bloky Fraud Filter Bot Blocker](https://apps.shopify.com/blocky-simple-country-blocker) | 369 | 4.7 | Free plan available | Yes | Yes |  |

#### 31. Returns & exchanges 退換貨 — top-5 total 3,690 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/orders-and-shipping-returns-and-warranty-returns-and-exchanges/all); [search "returns exchanges", Most popular](https://apps.shopify.com/search?q=returns+exchanges&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [AfterShip Returns & Exchanges](https://apps.shopify.com/returns-center-by-aftership) | 1,550 | 4.7 | Free plan available | Yes | Yes |  |
| [Return Prime:Return & Exchange](https://apps.shopify.com/return-prime) | 780 | 4.8 | Free to install | Install free (no free-plan label) | No |  |
| [CWILL Returns & Exchanges](https://apps.shopify.com/parcel-panel-returns-exchanges) | 497 | 4.9 | Free plan available | Yes | Yes |  |
| [Loop Returns & Exchanges](https://apps.shopify.com/loop-returns) | 451 | 4.6 | Free plan available | Yes | No |  |
| [ReturnGO Returns & Exchanges](https://apps.shopify.com/returngo) | 412 | 4.9 | Free trial available | No | No |  |

#### 32. SMS marketing（專用 SMS app） — top-5 total 3,209 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/marketing-and-conversion-marketing-sms-marketing/all); [search "sms marketing", Most popular](https://apps.shopify.com/search?q=sms+marketing&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Postscript SMS Marketing](https://apps.shopify.com/postscript-sms-marketing) | 1,207 | 4.7 | Free to install | Install free (no free-plan label) | No |  |
| [ONE: AI, Pop Up, SMS Marketing](https://apps.shopify.com/one) | 993 | 4.9 | Free plan available | Yes | No |  |
| [TxtCart AI: SMS Marketing](https://apps.shopify.com/txtcart-plus) | 583 | 4.9 | Free to install | Install free (no free-plan label) | No |  |
| [CW: WhatsApp, SMS & AI Chatbot](https://apps.shopify.com/sms-notifications-1) | 248 | 4.6 | Free trial available | No | No |  |
| [Sendvio: Email Marketing & SMS](https://apps.shopify.com/sendvio-email-marketing-sms) | 178 | 4.8 | Free to install | Install free (no free-plan label) | Yes |  |

#### 33. Referral（專用推薦 app） — top-5 total 2,863 reviews
Seen 2026-11-30 on: [search "referral", Most popular](https://apps.shopify.com/search?q=referral&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Referral Candy & Affiliate](https://apps.shopify.com/referralcandy) | 1,490 | 4.9 | Free trial available | No | Yes |  |
| [CWILL Loyalty & Referrals](https://apps.shopify.com/loloyal) | 802 | 4.9 | Free plan available | Yes | Yes |  |
| [BLOOP Referral & Affiliate](https://apps.shopify.com/bloop-referral-program) | 227 | 4.9 | Free plan available | Yes | Yes |  |
| [SC Conjured Referral Program](https://apps.shopify.com/referral-program) | 180 | 4.7 | Free trial available | No | No |  |
| [Referral Program ‑ Shopjar](https://apps.shopify.com/referral-and-affiliates) | 164 | 4.9 | Free plan available | Yes | Yes |  |

#### 34. Wishlist 願望清單 — top-5 total 2,738 reviews
Seen 2026-11-30 on: [category page](https://apps.shopify.com/categories/marketing-and-conversion-customer-loyalty-wishlists/all); [search "wishlist", Most popular](https://apps.shopify.com/search?q=wishlist&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Swym Wishlist Plus](https://apps.shopify.com/swym-relay) | 1,477 | 4.7 | Free trial available | No | No |  |
| [Wishlist Hero](https://apps.shopify.com/wishlist-hero) | 421 | 4.7 | Free plan available | Yes | No |  |
| [Swish ‑ Wishlist & Accounts](https://apps.shopify.com/wishlist-king) | 291 | 4.9 | Free trial available | No | Yes |  |
| [SE Wishlist Engine](https://apps.shopify.com/wishlist-engine) | 276 | 4.8 | Free trial available | No | Yes |  |
| [Froonze VIP Loyalty & Wishlist](https://apps.shopify.com/customer-accounts) | 273 | 5.0 | Free plan available | Yes | Yes |  |

#### 35. Size chart 尺寸表 — top-5 total 2,549 reviews
Seen 2026-11-30 on: [search "size chart", Most popular](https://apps.shopify.com/search?q=size+chart&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [Kiwi Size Chart & Recommender](https://apps.shopify.com/kiwi-sizing) | 1,246 | 4.7 | Free plan available | Yes | No |  |
| [MP Size Chart & Size Guide](https://apps.shopify.com/avada-size-chart) | 880 | 5.0 | Free plan available | Yes | Yes |  |
| [Smart Size Chart & Size Guide](https://apps.shopify.com/smartsize) | 151 | 4.9 | Free plan available | Yes | Yes |  |
| [ESC Size Charts](https://apps.shopify.com/sizeguide) | 139 | 3.3 | Free plan available | Yes | No |  |
| [BF Size Chart & Size Guide](https://apps.shopify.com/best-fit-size-charts-size-guides) | 133 | 4.7 | Free plan available | Yes | Yes |  |

#### 36. Profit analytics 利潤分析 — top-5 total 1,993 reviews
Seen 2026-11-30 on: [search "profit analytics", Most popular](https://apps.shopify.com/search?q=profit+analytics&sort_by=popular)

| App (listing) | Reviews | Rating | Card pricing label | Free plan? | BFS | Plan prices (only where listing page was opened) |
|---|---|---|---|---|---|---|
| [TrueProfit: Profit Calculator](https://apps.shopify.com/trueprofit) | 936 | 4.9 | Free trial available | No | No |  |
| [Lifetimely Profit Analytics](https://apps.shopify.com/lifetimely-lifetime-value-and-profit-analytics) | 644 | 4.9 | Free plan available | Yes | No |  |
| [BeProfit ‑ Profit Analytics](https://apps.shopify.com/beprofit-profit-tracker) | 205 | 4.4 | Free plan available | Yes | No |  |
| [Juicy Profit Analytics](https://apps.shopify.com/juicy) | 110 | 4.9 | Free plan available | Yes | Yes |  |
| [GoProfit: Profit Analytics](https://apps.shopify.com/go-profit) | 98 | 4.9 | Free to install | Install free (no free-plan label) | Yes |  |

**Aggregate pattern across the 176 unique apps above:**
- **130 (74%)** show a free plan ("Free plan available" or "Free"), 23 are "Free to install" and 23 show only a trial or a paid price.
- **114 (65%)** carry the Built for Shopify badge.
- Sources: the category and search pages linked in each table above.

**Delisted leaders.** These listings now read "This app is not currently available on the Shopify App Store" (checked 2026-11-30):
- **Privy ‑ Email, SMS & Pop Ups** — [listing](https://apps.shopify.com/privy)
- **Rebuy Personalization Engine** — [listing](https://apps.shopify.com/rebuy). The old handle returns 404: [rebuy-personalization-engine](https://apps.shopify.com/rebuy-personalization-engine).
- **Avada Boost Sales Trust Badges** — [listing](https://apps.shopify.com/avada-boost-sales)

**High-demand categories outside the requested list**, worth knowing for a replication roadmap (review counts as of 2026-11-30):
- **Workflow automation:** Shopify Flow 15,938 reviews, 4.7★, free, first-party — [listing](https://apps.shopify.com/flow); seen on the [Email marketing category page](https://apps.shopify.com/categories/marketing-and-conversion-marketing-email-marketing/all)
- **Dropshipping / print on demand:**
  - DSers 6,497 (5.0★), Printify 4,403 (4.7★), Printful 4,091 (4.8★) — [Finding products page](https://apps.shopify.com/categories/finding-products)
  - CJdropshipping 3,003, Trendsi 1,884 — [search "privy"](https://apps.shopify.com/search?q=privy&sort_by=popular). These turned up as unrelated matches in that search.
- **Free-shipping / announcement bar:** Hextom: Free Shipping Bar **3,059** (4.9★, Free plan available, no BFS); Essential Free Shipping Bar 995 — [search "free shipping bar"](https://apps.shopify.com/search?q=free+shipping+bar&sort_by=popular)
- **Cash-on-delivery order forms:** Releasit COD Form & Upsells **2,424** (4.9★, BFS) and EasySell COD Form 1,047. This is relevant to Taiwan's 貨到付款 — [search "post purchase upsell"](https://apps.shopify.com/search?q=post+purchase+upsell&sort_by=popular); [Upsell category](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-upsell-and-cross-sell/all)
- **Session replay / heatmaps:** Microsoft Clarity 2,606 (4.6★, free) and Lucky Orange 914 — [search "heatmap"](https://apps.shopify.com/search?q=heatmap&sort_by=popular)
- **EU withdrawal-button compliance (new in 2026):** EW: EU Withdrawal Button & Form **2,321** (4.9★, BFS) is #2 by reviews in the Returns and exchanges leaf — [Returns category](https://apps.shopify.com/categories/orders-and-shipping-returns-and-warranty-returns-and-exchanges/all)
- **Bulk import/export:** Matrixify 1,946 (4.9★, BFS) — [homepage](https://apps.shopify.com/)
- **All-in-one CRO suite:** Vitals 2,995 (4.9★, "Free trial available", BFS). It appears in reviews, bundles and currency results, but I did not assign it to a single category — [Product reviews category](https://apps.shopify.com/categories/marketing-and-conversion-social-trust-product-reviews/all)

**Shopify's own "Popular" collections** (identical in English and zh-TW):
- "Popular with merchants across Shopify" / 「廣獲 Shopify 商家愛用」 lists: Shopify Inbox (5,853), Klaviyo (3,489), Shopify Digital Products (1,534), Shopify Forms (790), Facebook & Instagram (5,926) and Shop (10,734) — [homepage](https://apps.shopify.com/); [zh-TW homepage](https://apps.shopify.com/?locale=zh-TW)
- "Made by Shopify" first-party apps and their ratings:
  - Rated 4.2–4.8★: Flow 4.7★ (15,938), Messaging 4.8★ (4,980), Marketplace Connect 4.2★ (2,165), Collabs 4.2★ (457), Checkout Blocks 4.2★ (227)
  - Rated below 4★: Subscriptions 3.8★ (934), Bundles 2.9★ (562), Search & Discovery 2.6★ (520), SimGym 2.8★ (43)
  - Source: [homepage](https://apps.shopify.com/)

**"Most popular" order within categories.** This is Shopify's own sort, not review counts. It shows which apps lead on (presumably) installs:
- **Product reviews:** Judge.me, CWILL (Trustoo) Product Reviews, Loox, Yotpo, AG, Stamped, Ali Reviews, Klaviyo Reviews, LAI, Fera — [search](https://apps.shopify.com/search?q=product+reviews&sort_by=popular)
- **Email marketing:** Klaviyo, Mailchimp, Omnisend, CWILL Popup, Seguno — [search](https://apps.shopify.com/search?q=email+marketing&sort_by=popular)
- **Back in stock:** Notify Me! #1, STOQ #2 — [search](https://apps.shopify.com/search?q=back+in+stock&sort_by=popular)
- **Page builder:** PageFly, GemPages, EComposer, Shogun — [search](https://apps.shopify.com/search?q=page+builder&sort_by=popular)
- **Size chart:** Kiwi Size Chart #1 — [search](https://apps.shopify.com/search?q=size+chart&sort_by=popular)

### Inferences
- **The template for a winning app is consistent:**
  - a free plan, then a $5–$30/month first paid tier, scaling by orders, revenue or usage
  - BFS badge
  - 4.8★ or higher with a 90%+ share of 5★ ratings. Examples: Judge.me 98% 5★, Kbite 99%, Appstle 98%, Kaching 98% (listing pages).
  - A Taiwan clone should plan for a free tier from day one.
- **Single-app dominance varies a lot by category:**
  - Highly concentrated: Judge.me holds 70% of the product-review top-5 reviews. Shopify Inbox (54%), BOGOS (54%), Swym (54%) and Appstle (52%) also dominate theirs.
  - Fragmented, with no runaway winner: back-in-stock (28%), upsell (27%), SEO (30%), page builders (32%).
  - Fragmented categories are easier to enter with a clone. Concentrated ones need a sharper differentiator.
- **Delisting of Privy, Rebuy and Avada Boost Sales** shows real churn even among former leaders. Rankings from 2024–2025 blog posts are unreliable for 2026.

### Gaps
- **Starting paid price.** I collected exact plan prices only for the 17 top apps and 10 Taiwan apps whose listing pages I opened. For the other ~160 apps, only Shopify's card label is recorded ("Free plan available", "From $23/month", etc.). The first paid tier needs one listing fetch per app.
- **Languages.** "Supports Chinese (Traditional)" is known only for those 27 listings (see Q5).
- **Excluded categories.** "Social proof/trust badges" mixes Instagram feeds, product labels and trust-badge apps, because Shopify splits these across "Social proof" and "Badges and icons". "Inventory sync" as Shopify defines it is dominated by marketplace connectors (Etsy, eBay, Amazon). Pure stock-sync apps are small: syncX 950, Trunk 407, Syncio 175 — [search "inventory sync"](https://apps.shopify.com/search?q=inventory+sync&sort_by=popular).
- **Not re-checked this session:** Replo, Tolstoy, Videowise, Moast, the CK WhatsApp app, QuickBooks, Shopify Order Printer, Plug In SEO, Monster Cart, Klevu, Attentive. None appeared in the top-24 results I fetched.

---

## Q3. Ranking of categories by demand (sum of reviews of each category's top 5 apps)

### Takeaway
Measured by the top-5 review total, **Product reviews (72,807)** leads by a wide margin. Next come **multichannel/marketplace channel apps (43,389)**, then a cluster at roughly 15,000–20,000: **pop-ups/email capture, bundles/volume discounts, page builders, SEO, subscriptions, back-in-stock, email marketing and product options**. Most back-office categories sit below about 7,000:
- returns
- B2B
- invoices
- delivery-date
- fraud
- forms
- search
- translation
- currency

The tail is dedicated SMS, referral, wishlist, size chart and profit analytics, all under about 3,300.

### Cited Findings
- **Ranking table** (all numbers read 2026-11-30 from the linked pages; top-5 composition and per-app links in Q2):

| # | Feature category | Top-5 review total | #1 app (reviews, rating) | #1 share of top-5 | Apps in Shopify leaf category | Shopify leaf category |
|---|---|---|---|---|---|---|
| 1 | Product reviews 商品評價 | **72,807** | [Judge.me Product Reviews App](https://apps.shopify.com/judgeme) (50,993, 5.0★) | 70% | 434 | [Product reviews](https://apps.shopify.com/categories/marketing-and-conversion-social-trust-product-reviews/all) |
| 2 | Marketplace / multichannel 多通路銷售 | **43,389** | [TikTok](https://apps.shopify.com/tiktok) (16,064, 4.8★) | 37% | 220 | [Marketplaces](https://apps.shopify.com/categories/sales-channels-selling-online-marketplaces/all) |
| 3 | Pop-ups / email capture 彈窗名單收集 | **19,724** | [Pop Convert ‑ Pop Ups, Banners](https://apps.shopify.com/pop-convert) (8,700, 4.9★) | 44% | 457 | [Pop-ups](https://apps.shopify.com/categories/store-design-notifications-pop-ups/all) |
| 4 | Bundles / volume discounts 組合與數量折扣 | **18,907** | [Kaching Bundles App & Upsells](https://apps.shopify.com/bundle-deals) (6,960, 5.0★) | 37% | 480 | [Product bundles](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-product-bundles/all) |
| 5 | Page builder 頁面編輯器 | **18,765** | [PageFly ✦ AI Page Builder](https://apps.shopify.com/pagefly) (5,937, 4.9★) | 32% | 339 | [Page builder](https://apps.shopify.com/categories/store-design-storefronts-page-builder/all) |
| 6 | SEO | **18,333** | [BOOSTER AI SEO + AEO OPTIMIZER](https://apps.shopify.com/booster-apps-seo-optimizer) (5,491, 4.8★) | 30% | 982 | [SEO](https://apps.shopify.com/categories/store-design-site-optimization-seo/all) |
| 7 | Subscriptions 訂閱制 | **17,981** | [Appstle℠ Subscriptions App](https://apps.shopify.com/subscriptions-by-appstle) (9,401, 5.0★) | 52% | 154 | [Subscriptions](https://apps.shopify.com/categories/selling-products-payments-subscriptions/all) |
| 8 | Back-in-stock 貨到通知 | **16,252** | [Back In Stock,Notify Me: Kbite](https://apps.shopify.com/cartbite) (4,507, 5.0★) | 28% | 294 | [Stock alerts](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-stock-alerts/all) |
| 9 | Email marketing 電子報 | **15,666** | [Shopify Messaging](https://apps.shopify.com/shopify-messaging) (4,980, 4.8★) | 32% | 377 | [Email marketing](https://apps.shopify.com/categories/marketing-and-conversion-marketing-email-marketing/all) |
| 10 | Product options 商品客製選項 | **15,385** | [Globo Product Options, Variant](https://apps.shopify.com/product-options-pro) (5,365, 4.9★) | 35% | 545 | [Product variants](https://apps.shopify.com/categories/selling-products-custom-products-product-variants/all) |
| 11 | Pre-order 預購 | **13,898** | [Notify Me! Back in Stock Alert](https://apps.shopify.com/preorder-back-in-stock) (4,076, 4.9★) | 29% | 129 | [Pre-orders](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-pre-orders/all) |
| 12 | Order tracking 物流追蹤 | **11,536** | [17TRACK Order Tracking](https://apps.shopify.com/17track) (4,642, 4.9★) | 40% | 314 | [Order tracking](https://apps.shopify.com/categories/orders-and-shipping-orders-order-tracking/all) |
| 13 | Upsell & cross-sell 加價購／交叉銷售 | **11,497** | [Upsell ‑ Post Purchase Upsell](https://apps.shopify.com/reconvert-upsell-cross-sell) (3,158, 4.8★) | 27% | 1,063 | [Upsell and cross-sell](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-upsell-and-cross-sell/all) |
| 14 | Loyalty & rewards 會員點數 | **11,457** | [Smile: Loyalty Program Rewards](https://apps.shopify.com/smile-io) (4,715, 4.9★) | 41% | 424 | [Loyalty and rewards](https://apps.shopify.com/categories/marketing-and-conversion-customer-loyalty-loyalty-and-rewards/all) |
| 15 | Live chat / helpdesk 線上客服 | **10,878** | [Shopify Inbox](https://apps.shopify.com/inbox) (5,853, 4.5★) | 54% | 901 | [Chat](https://apps.shopify.com/categories/store-management-support-chat/all) |
| 16 | Free gift / BOGO 滿額贈 | **9,023** | [BOGOS: Free Gift Bundle Upsell](https://apps.shopify.com/freegifts) (4,859, 5.0★) | 54% | 1,071 | [Discounts](https://apps.shopify.com/categories/marketing-and-conversion-promotions-discounts/all) |
| 17 | Social proof / trust badges 社群證明／信任徽章 | **8,176** | [Instafeed ‑ Instagram Feed](https://apps.shopify.com/instafeed) (2,343, 4.9★) | 29% | 332 | [Social proof](https://apps.shopify.com/categories/marketing-and-conversion-social-trust-social-proof/all) |
| 18 | Affiliate 聯盟行銷 | **7,902** | [UpPromote Affiliate Marketing](https://apps.shopify.com/affliate-by-secomapp) (3,970, 4.9★) | 50% | 229 | [Affiliate programs](https://apps.shopify.com/categories/marketing-and-conversion-advertising-affiliate-programs/all) |
| 19 | Cookie consent | **7,226** | [Pandectes GDPR Compliance](https://apps.shopify.com/gdpr-cookie-consent) (3,137, 5.0★) | 43% | 86 | [Cookie consent](https://apps.shopify.com/categories/store-design-internationalization-cookie-consent/all) |
| 20 | Translation 多語系翻譯 | **7,028** | [Transcy: AI Language Translate](https://apps.shopify.com/transcy-multiple-languages) (2,554, 4.6★) | 36% | 194 | [Currency and translation](https://apps.shopify.com/categories/store-design-internationalization-currency-and-translation/all) |
| 21 | Inventory sync 庫存同步（含市集串接） | **6,493** | [QuickSync: Etsy Integration](https://apps.shopify.com/quicksync-etsy) (2,028, 4.8★) | 31% | 547 | [Inventory sync](https://apps.shopify.com/categories/orders-and-shipping-inventory-inventory-sync/all) |
| 22 | Search & filters 搜尋篩選 | **6,474** | [Smart Product Filter & Search](https://apps.shopify.com/product-filter-and-search) (2,452, 4.9★) | 38% | 315 | [Search and filters](https://apps.shopify.com/categories/store-design-search-and-navigation-search-and-filters/all) |
| 23 | Forms 表單 | **6,368** | [Powerful Contact Form Builder](https://apps.shopify.com/form-builder-contact-form) (2,707, 4.9★) | 43% | 203 | [Forms](https://apps.shopify.com/categories/store-design-notifications-forms/all) |
| 24 | Invoices / order printer 發票／出貨單列印 | **6,333** | [Order Printer Pro: PDF Invoice](https://apps.shopify.com/order-printer-pro) (3,111, 4.9★) | 49% | 488 | [Invoices and receipts](https://apps.shopify.com/categories/orders-and-shipping-orders-invoices-and-receipts/all) |
| 25 | Image optimization 圖片優化 | **5,713** | [Tiny SEO Speed Image Optimizer](https://apps.shopify.com/smart-image-optimizer) (2,619, 5.0★) | 46% | 331 | [Image editor](https://apps.shopify.com/categories/store-design-images-and-media-image-editor/all) |
| 26 | Delivery date / local pickup 指定到貨日／自取 | **5,450** | [Zapiet ‑ Pickup + Delivery](https://apps.shopify.com/click-and-collect) (1,914, 4.9★) | 35% | 567 | [Delivery and pickup](https://apps.shopify.com/categories/orders-and-shipping-shipping-solutions-delivery-and-pickup/all) |
| 27 | Countdown / urgency 倒數計時 | **5,157** | [Essential Countdown Timer Bar](https://apps.shopify.com/essential-countdown-timer) (1,771, 5.0★) | 34% | 159 | [Countdown timer](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-countdown-timer/all) |
| 28 | B2B / wholesale B2B 批發 | **4,399** | [BSS B2B Wholesale Pricing](https://apps.shopify.com/b2b-solution-custom-pricing) (1,210, 4.9★) | 28% | 212 | [Pricing quotes](https://apps.shopify.com/categories/selling-products-pricing-pricing-quotes/all) |
| 29 | Currency converter 多幣別 | **4,371** | [BUCKS Currency Converter PRO++](https://apps.shopify.com/bucks-currency-converter) (1,313, 5.0★) | 30% | 194 | [Currency and translation](https://apps.shopify.com/categories/store-design-internationalization-currency-and-translation/all) |
| 30 | Fraud 防詐 | **3,755** | [Blockify Fraud Filter, Blocker](https://apps.shopify.com/blockify) (1,909, 4.9★) | 51% | 269 | [Fraud](https://apps.shopify.com/categories/store-management-security-fraud/all) |
| 31 | Returns & exchanges 退換貨 | **3,690** | [AfterShip Returns & Exchanges](https://apps.shopify.com/returns-center-by-aftership) (1,550, 4.7★) | 42% | 257 | [Returns and exchanges](https://apps.shopify.com/categories/orders-and-shipping-returns-and-warranty-returns-and-exchanges/all) |
| 32 | SMS marketing（專用 SMS app） | **3,209** | [Postscript SMS Marketing](https://apps.shopify.com/postscript-sms-marketing) (1,207, 4.7★) | 38% | 142 | [SMS marketing](https://apps.shopify.com/categories/marketing-and-conversion-marketing-sms-marketing/all) |
| 33 | Referral（專用推薦 app） | **2,863** | [Referral Candy & Affiliate](https://apps.shopify.com/referralcandy) (1,490, 4.9★) | 52% | — | no dedicated leaf (search only) |
| 34 | Wishlist 願望清單 | **2,738** | [Swym Wishlist Plus](https://apps.shopify.com/swym-relay) (1,477, 4.7★) | 54% | 235 | [Wishlists](https://apps.shopify.com/categories/marketing-and-conversion-customer-loyalty-wishlists/all) |
| 35 | Size chart 尺寸表 | **2,549** | [Kiwi Size Chart & Recommender](https://apps.shopify.com/kiwi-sizing) (1,246, 4.7★) | 49% | — | no dedicated leaf (search only) |
| 36 | Profit analytics 利潤分析 | **1,993** | [TrueProfit: Profit Calculator](https://apps.shopify.com/trueprofit) (936, 4.9★) | 47% | — | no dedicated leaf (search only) |

- **Sensitivity check: excluding apps made by Shopify or by the channel owner**, which a Taiwan third-party developer cannot replicate as such. Computed from the same pages:
  - **Marketplace/multichannel** without TikTok, Shop, Facebook & Instagram and Google & YouTube is **9,188**: Simprosys 4,986, CedCommerce Amazon 1,178, Multifeed Google Shopping Feed 1,125, LitCommerce 997, SPL TikTok Shop 902. That would move it from #2 to about #15 — [Marketplaces](https://apps.shopify.com/categories/sales-channels-selling-online-marketplaces/all); [Product feeds](https://apps.shopify.com/categories/sales-channels-selling-online-product-feeds/all); [search "inventory sync"](https://apps.shopify.com/search?q=inventory+sync&sort_by=popular)
  - **Email marketing** without Shopify Messaging is **11,427**: Klaviyo 3,489, Omnisend 3,254, Brevo PushOwl 2,331, Mailchimp 1,612, Seguno 741. That would move it from #9 to about #14 — [Email marketing](https://apps.shopify.com/categories/marketing-and-conversion-marketing-email-marketing/all)
  - **Live chat/helpdesk** without Shopify Inbox is **5,734**: Chatty 1,890, Tidio 1,365, Pushdaddy 938, Dondy 832, Gorgias 709. That would move it from #15 to about #24 — [Chat](https://apps.shopify.com/categories/store-management-support-chat/all); [search "live chat"](https://apps.shopify.com/search?q=live+chat&sort_by=popular)
  - **Pop-ups** without Shopify Forms is **19,839** (SalesPop 905 replaces Forms), still #3 — [Pop-ups](https://apps.shopify.com/categories/store-design-notifications-pop-ups/all)
  - **Translation** without Translate & Adapt is **6,435**: TS Translate 780 replaces it — [Currency and translation](https://apps.shopify.com/categories/store-design-internationalization-currency-and-translation/all)
- **Overlap note.** Back-in-stock (#8) and Pre-order (#11) share Notify Me!, STOQ and PreOrder Globo. Counting the merged feature family once, with the top 5 unique apps, gives **16,746**: Kbite 4,507, Notify Me! 4,076, STOQ 4,004, Timesact 2,153, PreOrder Globo 2,006 — [Stock alerts](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-stock-alerts/all); [Pre-orders](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-pre-orders/all)
- **Other multi-function apps.** Several apps serve two categories, but each is counted only in its primary one:
  - Kaching Bundles (6,960) is also listed in Upsell and cross-sell.
  - Smile (4,715) and BON (2,012) also appear in the Pop-ups category.
  - Appstle Subscriptions (9,401) and UpPromote (3,970) appear in the Loyalty category.
  - Source: the leaf pages above. Counting them twice would lift Upsell, Pop-ups and Loyalty by 2,000 to 17,000 reviews each.

### Inferences
- **Demand tiers for SHOPLINE/CYBERBIZ replication** (Shopify review-volume proxy; a merchant-facing feature can rank lower on Shopify because Shopify ships it natively):
  - **Tier 1, very high:** product reviews (photo reviews, AI summaries). By a wide margin, the most-proven feature.
  - **Tier 2, high, about 15k–20k:**
    - pop-up email capture with spin-to-win and discount codes
    - bundles and quantity breaks
    - page or section builder
    - SEO/AEO automation
    - subscriptions and recurring orders
    - back-in-stock plus pre-order
    - email marketing (ESP)
    - product options and swatches
  - **Tier 3, medium, about 9k–12k:** order-tracking pages, upsell and cross-sell (cart, post-purchase), loyalty points, live chat or AI chatbot, free gift/BOGO.
  - **Tier 4, about 4k–8k:**
    - social proof and badges
    - affiliate
    - cookie consent (EU-driven; low relevance in Taiwan)
    - translation
    - inventory/marketplace sync
    - search and filter
    - forms
    - invoices
    - image optimization
    - delivery date/pickup
    - countdown
    - B2B
    - currency
  - **Tier 5, under about 4k:** fraud, returns, dedicated SMS, referral, wishlist, size chart, profit analytics.
- **Very small categories on Shopify may be bundled features elsewhere, not low-demand needs.** SMS is bundled into Klaviyo, Omnisend and Shopify Messaging. Referral is bundled into loyalty and affiliate apps (Smile, UpPromote). Wishlist is bundled into Growave and Swym. A Taiwan product could bundle them the same way, for example loyalty + referral + LINE messaging.
- Multichannel ranks #2 on Shopify only because of TikTok, Meta and Google's own apps. For Taiwan the analogue is connectors to **Shopee, momo and Yahoo**. The Shopify data cannot size that, so it is an inference.

### Gaps
- **Review totals are a proxy.** With no install data from Shopify, a category whose leaders don't ask for reviews (e.g., first-party or enterprise apps) is understated. Categories with aggressive 5.0★ review-asking (bundles, back-in-stock, upsell) may be overstated.
- **Top-5 selection involves judgment** (primary-category assignment, excluding off-topic apps). The rules are stated in Q2, and the raw lists are in the scratchpad (`combined.json`). A different assignment could move mid-table categories by 2–4 places, but not the top 2 or the tail.
- I did not paginate beyond the first 24 results per category or search. A high-review app ranked low in both Shopify's relevance order and its "Most popular" order could be missing. The check searches for big names (ReConvert, Hextom Free Shipping Bar, Lucky Orange) suggest this risk is small.

---

## Q4. Corrections to numbers in the two earlier notes (old vs verified on 2026-11-30)

### Takeaway
Most review counts in the earlier notes were **directionally right but stale, usually 2–10% low**. There are several material errors:
- **Privy, Rebuy and Avada Boost Sales are no longer on the App Store.**
- **PreOrder Globo has about 2,000 reviews, not 3,220+.**
- **DSers has 6,497, not "24,000+".**
- **Swym has 1,477, not 2,309.**
- **Infinite Options, Booster SEO and Weglot do have free plans.**
- **Instafeed is alive and leads the Social proof category (2,343).**
- **App counts per category** from third-party trackers do not match Shopify's own numbers.
- **Judge.me now has 50,993 reviews and holds the BFS badge.**

### Cited Findings
**A. Marketing / conversion notes** (`shopify_marketing_conversion_apps.md`)

| Item | Old note | Verified 2026-11-30 | Source |
|---|---|---|---|
| Judge.me reviews / BFS | 44,391–49,818; BFS "not verified" | **50,993** (5.0★), **BFS yes**; plans Forever Free / Awesome $15/mo; zh-TW UI yes | [listing](https://apps.shopify.com/judgeme) |
| Loox | ~9,978; plans $49.99 / $299.99 (Loox page "$12.99") | **10,232** (4.9★); Beginner Free, Convert $49.99 (300 orders, +$50/300), Unlimited $299.99. The $12.99 tier is gone; listing language English only | [listing](https://apps.shopify.com/loox) |
| Yotpo Reviews | ~4,637, 4.8 | **4,629**, 4.8, Free plan available, no BFS | [search](https://apps.shopify.com/search?q=product+reviews&sort_by=popular) |
| Stamped | 3,749–3,757, no free plan, $23 | **3,752**, 4.7, "From $23/month" (confirmed) | same |
| Okendo | ~1,444 | **1,456**, 4.8 | [search "referral"](https://apps.shopify.com/search?q=referral&sort_by=popular) |
| Kaching Bundles | 4,632–6,700; $14.99 / $29.99 / $59.99 | **6,960**, 5.0★, BFS; Starter $14.99, Scale $29.99, Pro $59.99; free only for development stores (confirmed) | [listing](https://apps.shopify.com/bundle-deals) |
| Fast Bundle | ~3,500–3,600 | **3,720**, 5.0★, "Free to install", no BFS | [Bundles category](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-product-bundles/all) |
| Bundler | 1,871–2,773 | **2,814**, 4.9★, Free plan, BFS | same |
| BOGOS | 4,529 | **4,859**, 5.0★; Free / Basic $29.99 / Grow $49.99 / Plus $109.99 | [listing](https://apps.shopify.com/freegifts) |
| ReConvert | ~3,100 | **3,158**, 4.8★, Free plan, BFS (now titled "Upsell ‑ Post Purchase Upsell") | [search](https://apps.shopify.com/search?q=post+purchase+upsell&sort_by=popular) |
| Frequently Bought Together | ~1,000–1,200 | **1,231**, 4.9★ | [Upsell category](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-upsell-and-cross-sell/all) |
| Rebuy | "little covered", from $25 | **Not currently available on the Shopify App Store** | [listing](https://apps.shopify.com/rebuy) |
| Shopify Bundles | 2.8–2.9★, ~568–577 | **2.9★, 562** | [homepage](https://apps.shopify.com/) |
| Klaviyo | 3,300–3,427, 4.7 | **3,489**, 4.7, no BFS; Free / SMS $15 / Email $20 (251–500 contacts) | [listing](https://apps.shopify.com/klaviyo-email-marketing) |
| Omnisend | 3,180–3,200 | **3,254**, 4.7 | [Email marketing category](https://apps.shopify.com/categories/marketing-and-conversion-marketing-email-marketing/all) |
| **Privy** | 4.5★, 4,211–4,230 reviews, a pop-up leader | **Not currently available on the Shopify App Store** | [listing](https://apps.shopify.com/privy) |
| Shopify Email / Messaging | (no count) | **Shopify Messaging 4,979–4,980**, 4.8★ | [homepage](https://apps.shopify.com/) |
| Postscript | 1,100–1,126 | **1,207**, 4.7 | [SMS category](https://apps.shopify.com/categories/marketing-and-conversion-marketing-sms-marketing/all) |
| OptiMonk / Poptin / POWR | 459–460 / 334–336 / 417 | **455** / **348** / POWR Sales & Promo Popup **436** | [search "popup"](https://apps.shopify.com/search?q=popup&sort_by=popular); [search "sms marketing"](https://apps.shopify.com/search?q=sms+marketing&sort_by=popular) |
| Pop-up leaders | Privy, OptiMonk, Poptin named as leaders | Real leaders: **Pop Convert 8,700** and **CWILL Popup Email Marketing 7,673** (neither in old notes) | [Pop-ups category](https://apps.shopify.com/categories/store-design-notifications-pop-ups/all) |
| Essential Countdown Timer Bar | 1,740 | **1,771**, 5.0★ | [Countdown category](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-countdown-timer/all) |
| Hextom Countdown / Ultimate Sales Boost | 766 / (no count) | **767** / renamed "Hextom: Upsell Sales Boost" **1,513** | same |
| **Avada Boost Sales** (trust badges) | 1,495–1,627, "most-reviewed trust badge app" | **Not currently available**; Essential Trust Badges & Icons (1,171) is now the top trust-badge app | [listing](https://apps.shopify.com/avada-boost-sales); [search](https://apps.shopify.com/search?q=trust+badges&sort_by=popular) |
| SP Sales Pop up | 985–1,024 | **1,021**, 4.8 | [search "sales pop"](https://apps.shopify.com/search?q=sales+pop&sort_by=popular) |
| Vitals | ~2,980 | **2,995**, 4.9, BFS | [Product reviews category](https://apps.shopify.com/categories/marketing-and-conversion-social-trust-product-reviews/all) |
| Smile.io | 4,600–4,700; tiers "may not match" | **4,715**, 4.9; Free / Essential $15 (500 orders) / Standard $79 (1,000) / Growth $199 (2,500, then $20 per 100). Matches the old tiers | [listing](https://apps.shopify.com/smile-io) |
| BON / Rivo / Growave / LoyaltyLion | 1,950–1,975 / ~1,440 / ~1,290 / 533–543 | **2,012** / **1,438** / **1,290** / **555** | [Loyalty category](https://apps.shopify.com/categories/marketing-and-conversion-customer-loyalty-loyalty-and-rewards/all); [search "referral"](https://apps.shopify.com/search?q=referral&sort_by=popular) |
| Back in Stock Alert | ~3,800–3,826 | "Notify Me! Back in Stock Alert" **4,076** | [Stock alerts](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-stock-alerts/all) |
| Top back-in-stock app | Back in Stock Alert / STOQ | **Kbite (Back In Stock, Notify Me) 4,507**, 5.0★ (not in old notes) | [listing](https://apps.shopify.com/cartbite) |
| STOQ | 3,738 | **4,004**, 5.0★ | same |
| **PreOrder Globo** | "4.9 from 3,220+" | **2,006**, 4.9 | same |
| Timesact | 2,122 | **2,153** | [Pre-orders](https://apps.shopify.com/categories/marketing-and-conversion-upsell-and-bundles-pre-orders/all) |
| **Swym Wishlist Plus** | 1,400 or "4.8 from 2,309"; free plan | **1,477, 4.7★**, "Free trial available" (no free-plan label), no BFS | [search "wishlist"](https://apps.shopify.com/search?q=wishlist&sort_by=popular) |
| Hulk AI Wishlist | 140 | **143** | same |
| Shopify Inbox | ~5,000, 4.7 | **5,853, 4.5** | [Chat category](https://apps.shopify.com/categories/store-management-support-chat/all) |
| Tidio / Gorgias | 1,285, 4.7 / 663, 4.2 | **1,365, 4.8** / **709, 4.3** | same; [search "helpdesk"](https://apps.shopify.com/search?q=helpdesk&sort_by=popular) |
| UpPromote | 3,802 | **3,970**, 4.9; Free / $29.99 / $89.99 / $199.99 (confirmed) | [listing](https://apps.shopify.com/affliate-by-secomapp) |
| GoAffPro / Refersion / Collabs | 944 / 501 / (no count) | **950** / **494** / **457 (4.2★)** | [Affiliate category](https://apps.shopify.com/categories/marketing-and-conversion-advertising-affiliate-programs/all) |
| **Instafeed** | "not found in 2026 results" | **2,343**, 4.9★, BFS, **#1 in Social proof** | [Social proof category](https://apps.shopify.com/categories/marketing-and-conversion-social-trust-social-proof/all) |
| UpCart | 848–966; "no free plan for live stores" | **967**, 4.8; card label "Free plan available" (live-store terms not checked) | [search "free gift"](https://apps.shopify.com/search?q=free+gift&sort_by=popular) |
| Category app counts (trackers) | Product reviews 227 apps; Upsell 756 (AppStorePulse) or 1,247 (Ranksy); Analytics 1,520 | Shopify's own pages: **Product reviews 434; Upsell and cross-sell 1,063; Analytics 1,353; Discounts 1,071; SEO 982** | leaf pages in the Q1 table |

**B. Design / operations notes** (`shopify_design_operations_apps.md`)

| Item | Old note | Verified 2026-11-30 | Source |
|---|---|---|---|
| TikTok | 4.8★, ~16,000 | **16,064**, 4.8★ | [Marketplaces](https://apps.shopify.com/categories/sales-channels-selling-online-marketplaces/all) |
| Facebook & Instagram | 3.7★, 5,085–5,923 | **3.9★, 5,926–5,927** | same |
| Google & YouTube | 4.5★, 5,554–5,599 | **4.5★, 5,678** | same |
| Marketplace Connect | 4.1–4.3★, 1,900–2,150 | **4.2★, 2,165** | same |
| Simprosys Google Shopping Feed | 4,897 | **4,986**, 4.9, "Free trial available" | same |
| PageFly | 5,940; Free / $24 / $99 / $299 | **5,937**, 4.9, BFS; Free (1 slot) / Builder $24 / Accelerate $99 / Enterprise $299 (confirmed); zh-TW UI yes | [listing](https://apps.shopify.com/pagefly) |
| GemPages / Shogun | 4,258 / ~1,900 | **4,303** / **1,983** | [Page builder category](https://apps.shopify.com/categories/store-design-storefronts-page-builder/all) |
| EComposer | (store count only) | **3,451** reviews, 4.9, BFS | same |
| Globo Product Options | 4,700–5,300; from ~$9.90 | **5,365**, 4.9, BFS; Free / Premium $9.9 (BFCM $7.43) / Advanced $19.9 (BFCM $14.93) | [listing](https://apps.shopify.com/product-options-pro) |
| Easify | 2,800–3,300 | **3,288** | [Product variants](https://apps.shopify.com/categories/selling-products-custom-products-product-variants/all) |
| **Infinite Options** | 2,400–2,650; "paid only" | **2,642**, 4.7, **"Free plan available"**, BFS | [search "product bundles"](https://apps.shopify.com/search?q=product+bundles&sort_by=popular) |
| **Booster SEO** | ~5,500; "paid from $39" | **5,491–5,492**, 4.8; **FREE plan**, Pro $39, Premium $69; no BFS | [listing](https://apps.shopify.com/booster-apps-seo-optimizer) |
| Avada SEO | 4,689 | **4,695**, 4.9, BFS (now "Avada AI SEO Visibility") | [SEO category](https://apps.shopify.com/categories/store-design-site-optimization-seo/all) |
| TinyIMG / TinySEO | ~2,300–2,500 | "Tiny SEO Speed Image Optimizer" **2,619**, 5.0 | same |
| SEO King | ~540 | **544**, 4.7 | [Image editor](https://apps.shopify.com/categories/store-design-images-and-media-image-editor/all) |
| **DSers** | 5,307 or "over 24,000" | **6,497**, 5.0★ | [Finding products](https://apps.shopify.com/categories/finding-products) |
| Printify / Printful | 4,350 / 4,008 | **4,403** / **4,091–4,092** | same |
| 17TRACK | 3,200–4,600; $9 / $49 / $159 | **4,642**, 4.9, no BFS; Free / Basic $9 / Pro $49 / Premium $159 (confirmed) | [listing](https://apps.shopify.com/17track) |
| ParcelPanel / CWILL Order Tracking | 3,210 (or "4.0★") | **3,242, 4.9★**, BFS | [Order tracking](https://apps.shopify.com/categories/orders-and-shipping-orders-order-tracking/all) |
| AfterShip Tracking | ~1,200–1,500 | **1,522**, 4.6 (now "AfterShip Tracking & Returns") | same |
| Appstle Subscriptions | 8,000+ | **9,401**, 5.0, BFS; Free (to $500/mo) / Starter $10 / Business $30 / Business Premium $100 | [listing](https://apps.shopify.com/subscriptions-by-appstle) |
| Recharge / Seal / Loop / native | (no counts) | Recharge **3,161** (4.8); Seal **3,201** (4.9); Loop **824** (4.9); Shopify Subscriptions **934 (3.8★)** | [Subscriptions](https://apps.shopify.com/categories/selling-products-payments-subscriptions/all) |
| Pandectes / Consentmo / Avada GDPR | ~3,000 / ~2,000 / ~900 | **3,137** (BFS) / **2,030** (no BFS) / **908** | [Cookie consent](https://apps.shopify.com/categories/store-design-internationalization-cookie-consent/all) |
| Order Printer Pro | 2,600+; from ~$10 | **3,111**, 4.9, BFS; free up to 50 orders/mo, then $10 / $20 / $40 | [listing](https://apps.shopify.com/order-printer-pro) |
| Sufio | 430–546 | **476**, 4.8 | [search "invoice"](https://apps.shopify.com/search?q=invoice&sort_by=popular) |
| Zapiet / Stellar | 1,882 / 540 | **1,914** / **554** | [Delivery and pickup](https://apps.shopify.com/categories/orders-and-shipping-shipping-solutions-delivery-and-pickup/all); [search](https://apps.shopify.com/search?q=delivery+date+pickup&sort_by=popular) |
| AfterShip Returns / Loop / ReturnGO | 1,250–1,400 / 410–450 / (none) | **1,550** / **451** / **412** | [Returns](https://apps.shopify.com/categories/orders-and-shipping-returns-and-warranty-returns-and-exchanges/all) |
| Kiwi Size Chart | 1,000–1,240 | **1,246**, 4.7 | [search "size chart"](https://apps.shopify.com/search?q=size+chart&sort_by=popular) |
| Boost / Searchanise | 1,498–1,900 / 700–1,200 | **1,632** / **1,274** (both 4.7); top of the leaf is Smart Product Filter & Search **2,452** | [Search and filters](https://apps.shopify.com/categories/store-design-search-and-navigation-search-and-filters/all) |
| BSS B2B | ~1,100 | **1,210**, 4.9 | [search "b2b wholesale"](https://apps.shopify.com/search?q=b2b+wholesale&sort_by=popular) |
| **Weglot** | 788; free plan disputed | **827**, 4.5, **"Free plan available"** | [search "translation"](https://apps.shopify.com/search?q=translation&sort_by=popular) |
| Transcy | 2,489 or 2,647 | **2,554**, 4.6, BFS; Free / Local Plus $14.90 / Continental $69 / Cross-Border $99 | [listing](https://apps.shopify.com/transcy-multiple-languages) |
| Langify / Translate & Adapt | 680–1,367 / ~4.4 | **725** (4.7, Free plan) / **1,373 (4.4)** | same |
| Currency Converter Plus / Nova | 204 / ~700 | **219** (4.6) / **758** (4.9) | [search "currency converter"](https://apps.shopify.com/search?q=currency+converter&sort_by=popular) |
| ShipStation | ~625 | **709**, 4.3 | [Returns](https://apps.shopify.com/categories/orders-and-shipping-returns-and-warranty-returns-and-exchanges/all) |
| TrueProfit / Lifetimely / BeProfit | 800+ / (none) / 174–188 | **936** / **644** / **205** | [Analytics](https://apps.shopify.com/categories/store-management-operations-analytics/all); [search "profit analytics"](https://apps.shopify.com/search?q=profit+analytics&sort_by=popular) |
| Wyllo (NoFraud) | ~163 | **165**, 4.7 | [search "fraud"](https://apps.shopify.com/search?q=fraud&sort_by=popular) |
| Helium Customer Fields | ~281 | **358**, 4.5 | [Forms](https://apps.shopify.com/categories/store-design-notifications-forms/all) |
| Shopify Forms | (StoreCensus installs only) | **790 reviews, 4.5★** | [homepage](https://apps.shopify.com/) |
| App Store size | "over 16,000" (browse page) | Homepage still "over 16,000 apps"; zh-TW app sitemap lists **25,816** app URLs | [homepage](https://apps.shopify.com/); [sitemap](https://apps.shopify.com/sitemap_apps_zh_tw.xml) |

### Inferences
- The earlier notes' **third-party install figures** (StoreCensus, Store Leads) were not touched here and cannot be verified on apps.shopify.com, which publishes no installs. Their **review counts** were usually 2–10% low, consistent with snapshots taken 1–4 months earlier. Where an old figure differs by more than 20% (PreOrder Globo, DSers, Swym), it was likely taken from a different app or a wrong listing.
- The biggest analytical change is in **pop-ups and email capture**. With Privy gone, the leaders are Pop Convert and CWILL, two newer, cheaper (Free → $11.90–$15/mo), BFS-badged apps. That moves pop-ups from a "mid" category into the top 3.

### Gaps
- Not re-verified: StoreCensus, Store Leads, ShopThemeDetector install shares; Shopify Editions feature claims; Replo, Tolstoy, Videowise, Moast and Sauce video apps; QuickBooks and Xero connectors; Shopify Order Printer; Klevu; Attentive; Monster Cart; CK WhatsApp.

---

## Q5. What does the zh-TW locale show, and how popular are Taiwan-specific / Traditional-Chinese apps?

### Takeaway
**`?locale=zh-TW` is only a UI translation.** The zh-TW homepage collections, category order and category counts are identical to English. Shopify does **not** curate a Taiwan storefront.

Taiwan-specific apps do exist: convenience-store (超商) pickup, Taiwan e-invoice (電子發票), ECPay (綠界) integration and LINE-linked loyalty. All are **tiny by Shopify standards**:
- The leader, **Ako Taiwan CVS Pickup Einvoice**, has **157 reviews**.
- **Ako Marketing Loyalty Retarget** (which connects LINE) has **133**.
- The others have **0–39**.

For scale, the median top-5 app across the 36 global categories has 1,369 reviews. Taiwanese Shopify merchants therefore install mainly the **same global apps plus one local logistics/e-invoice app**.

Among the 17 global leaders I opened, only 8 list **Chinese (Traditional)** in their languages: Judge.me, CWILL Popup, PageFly, 17TRACK, UpPromote, Kbite, Order Printer Pro and Transcy.

### Cited Findings
- **zh-TW = translation only:**
  - The zh-TW homepage shows the same sections as English: 「廣獲 Shopify 商家愛用」 = "Popular with merchants across Shopify", 「矚目焦點」 = "In the spotlight", 「由 Shopify 製作」 = "Made by Shopify". It shows the same apps in the same order (Inbox, Klaviyo, Digital Products, Forms, Facebook & Instagram, Shop) — [zh-TW homepage](https://apps.shopify.com/?locale=zh-TW) vs [English homepage](https://apps.shopify.com/)
  - The Product reviews category in zh-TW shows "434 個應用程式" and the same top-12 order as English — [zh-TW category](https://apps.shopify.com/categories/marketing-and-conversion-social-trust-product-reviews/all?locale=zh-TW)
  - Some developers localize their listing titles for zh-TW, e.g. "Vitals: 商品評價、組合優惠及 40+", "Avada PDF 發票", "Hextom AI多語言翻譯與多幣別轉換 跨境電商", "Reputon 客戶評論" — [zh-TW search "Ako"](https://apps.shopify.com/search?q=Ako&sort_by=popular&locale=zh-TW); [zh-TW search "發票"](https://apps.shopify.com/search?q=%E7%99%BC%E7%A5%A8&sort_by=popular&locale=zh-TW); [zh-TW search "超商"](https://apps.shopify.com/search?q=%E8%B6%85%E5%95%86&sort_by=popular&locale=zh-TW)
- **Taiwan-specific apps found.** Searches for Taiwan, 台灣, 發票, 電子發票, 超商, 黑貓, LINE, ECPay, 綠界 and Ako (all zh-TW locale, "Most popular" sort). Figures as of 2026-11-30:

| App | Reviews / rating | Pricing (listing) | Languages | BFS | Launched | What it does | Source |
|---|---|---|---|---|---|---|---|
| **Ako Taiwan CVS Pickup Einvoice** (Akohub Commerce App) | **157 / 4.9★** (96% 5★) | Starter Free (checkout address validation only); **Business $29/mo = e-invoice**; **Pro $29/mo = CVS pickup + home delivery** (T-CAT, Chunghwa Post, COD at CVS); **Advanced $49/mo = both** (+HCT/3PL add-on). Each paid plan includes 200 orders/mo, then $10 per extra 100; 14-day trial | Chinese (Traditional) | No | 2020-09-25 | 7-11 and FamilyMart pickup, post office, Black Cat (黑貓) and cold-chain delivery; Taiwan e-invoice (B2C, B2B, carrier, donation) via **ECPay**; checkout recipient validation; outlying-island (離島) shipping rules. Shown reviews are from Taiwan | [listing](https://apps.shopify.com/taiwan-shipping) |
| **Ako Marketing Loyalty Retarget** (Akohub) | **133 / 4.9★** | Starter Free; Gold $29 (200 orders); Platinum $49 (600); Advanced $199 (3,000) | English | **Yes** | 2016-11-24 | Loyalty, CRM and retargeting; "Connect Facebook, Google, and **LINE**"; shown reviews from Taiwan | [listing](https://apps.shopify.com/ako-retargeting) |
| CRM PLUS on LINE (Social PLUS Inc.) | 39 / 5.0★ | Free (100 users) / Entry $10 / Growth $30 / Advanced $200 | Japanese, English | No | 2020-12-23 | LINE login and CRM for the Japanese market; shown reviews from Japan | [listing](https://apps.shopify.com/socialplus) |
| OMNI Memberships & Loyalty CRM (會員系統) (Wave Commerce) | 28 / 5.0★ | $5 / $45 / $195 / $495 per month | English | Yes | 2023-08-16 | Loyalty and VIP with POS; shown reviews from Hong Kong | [listing](https://apps.shopify.com/omni-loyalty-rewards) |
| Line Loyalty Program & Rewards | 24 / 5.0★ | Free / $15 / $299 | English | Yes | 2025-07-23 | Points and VIP loyalty. **Not related to the LINE messenger** despite the name; shown review from Singapore | [listing](https://apps.shopify.com/line-loyalty) |
| ShipAny 物流自動化（超商取貨） | 17 / 3.7★ | Free to install | — | No | — | Logistics automation incl. CVS pickup (HK-based provider; not opened) | [zh-TW search "超商"](https://apps.shopify.com/search?q=%E8%B6%85%E5%95%86&sort_by=popular&locale=zh-TW) |
| waaship：電子發票・超商取貨・跨境出貨 | 11 / 4.7★ | Free to install, additional charges may apply | Chinese (Traditional) | No | 2022-05-03 | 7-11 and FamilyMart pickup, Black Cat, post office, SF Express, Kerry; e-invoice via **ECPay (綠界)** and 鯨躍; Shopee order consolidation; inventory sync; shown reviews from Taiwan | [listing](https://apps.shopify.com/waaship) |
| 台灣超商取貨物流 支援綠界串接 四大超商 貨到付款 (Alpha Pets Co.) | 6 / 4.4★ | 入門 $14.99 / 發票 $25 / 物流 $25 / 完整 $39 per month | Chinese (Traditional) | No | 2025-12-25 | Four CVS chains, ECPay integration, COD | [listing](https://apps.shopify.com/shopify-application-483) |
| 台灣發 Taiwan Invoice (Kcinlab) | 6 / 4.3★ | $9 / $18 / $30 / $60 per month | Chinese (Traditional) | No | 2019-11-21 | Taiwan e-invoice issuing | [listing](https://apps.shopify.com/taiwan-invoice) |
| ES 台灣電子發票 | 1 / 5.0★ | Free plan available | — | No | — | Taiwan e-invoice (not opened) | [zh-TW search "台灣"](https://apps.shopify.com/search?q=%E5%8F%B0%E7%81%A3&sort_by=popular&locale=zh-TW) |
| 電子發票 (shopify-application-359) | 0 | Free trial available | — | No | — | Taiwan e-invoice (not opened) | same |
| 簡單物流｜台灣宅配超取 LINE到貨通知 裝箱單 拆單出貨 (WHATEVER STUDIO) | 0 | Free until 12/31; then $19 / $25 / $39 | Chinese (Traditional) | No | **2026-11-17** | Home delivery and CVS pickup, **LINE delivery notifications**, packing slips, split shipments | [listing](https://apps.shopify.com/easy-logistics-tw) |
| BOXFUL電商物流 ‑ 出貨小幫手 (Taiwan) | 0 | Free | Chinese (Traditional) | No | 2020-09-01 | Fulfillment / 3PL connector | [listing](https://apps.shopify.com/boxful-business) |
| JENJAN Fulfillment 真站電商倉儲物流 | 0 | Free | — | No | — | Taiwan 3PL warehouse connector (not opened) | [zh-TW search "Taiwan"](https://apps.shopify.com/search?q=Taiwan&sort_by=popular&locale=zh-TW) |
| Lumo: LINE Marketing | 0 | Free plan available | — | No | — | LINE marketing (not opened) | [zh-TW search "LINE"](https://apps.shopify.com/search?q=LINE&sort_by=popular&locale=zh-TW) |
| Jioukou ‑ Group Buy (揪團) | 4 / 5.0★ | Free plan available | — | No | — | Group buying (not opened) | same |

- **Not found as Shopify apps:**
  - An official **ECPay** app. A search for "ECPay" returns Ako and 台灣發 near the top; the rest are unrelated cookie-consent apps — [zh-TW search "ECPay"](https://apps.shopify.com/search?q=ECPay&sort_by=popular&locale=zh-TW)
  - A dedicated **LINE Official Account messaging** app with meaningful reviews. Top LINE results are WhatsApp/LINE chat buttons and Smartarget Line (7 reviews) — [zh-TW search "LINE"](https://apps.shopify.com/search?q=LINE&sort_by=popular&locale=zh-TW)
  - **Black Cat (黑貓) / T-Cat** official apps. That search returns the same Ako, waaship and ShipAny apps — [zh-TW search "黑貓"](https://apps.shopify.com/search?q=%E9%BB%91%E8%B2%93&sort_by=popular&locale=zh-TW)
- **Traditional Chinese support among global category leaders** (listing *Languages* field):
  - **Yes:** Judge.me, CWILL Popup Email Marketing (23 languages), PageFly, 17TRACK, UpPromote, Kbite, Order Printer Pro (31 languages), Transcy.
  - **No:** Loox (English only), Klaviyo (11 languages, no Chinese), Pop Convert (English only), Appstle Subscriptions (English only).
  - **Simplified Chinese but not Traditional:** Kaching Bundles, BOGOS, Smile, Globo Product Options, Booster SEO.
  - Sources: the listings linked in the Q2 tables, e.g. [Judge.me](https://apps.shopify.com/judgeme), [Loox](https://apps.shopify.com/loox), [Kaching](https://apps.shopify.com/bundle-deals), [Smile](https://apps.shopify.com/smile-io), [CWILL Popup](https://apps.shopify.com/ecomsend)

### Inferences
- **Taiwan merchants on Shopify mostly use global apps, plus one local "logistics + e-invoice" bridge.** Ako (157 reviews) is the clear Taiwan leader. Every other Taiwan-specific app has 11 reviews or fewer. These are the jobs Shopify does not cover for Taiwan: CVS pickup at checkout, legally required e-invoices, Black Cat/post-office labels, and LINE notifications. On SHOPLINE and CYBERBIZ these are typically native platform features rather than apps (to be confirmed by the SHOPLINE/CYBERBIZ researchers). So for the Taiwan replication strategy, they are **table stakes, not opportunities**.
- **Small review counts do not mean low need.** Taiwan's Shopify merchant base is small, and Taiwan reviewers rarely leave app reviews. The Shopify data shows *which* local needs exist (CVS, e-invoice, ECPay, LINE, COD, Shopee sync, group-buy), not how big they are.
- Several big global leaders do not offer Traditional Chinese (Loox, Klaviyo, Pop Convert, Appstle, Kaching, BOGOS, Smile). This suggests **localized Traditional-Chinese UX** (admin and storefront copy, LINE instead of SMS/WhatsApp, NT$ pricing) is a real differentiator for a Taiwan-built clone of Tier-1/2 features.
- A LINE-centric **loyalty + CRM + retargeting** bundle (Ako's model, $29–$199/mo) and a LINE-delivery-notification logistics app (簡單物流, launched 2026-11-17) show that Taiwan developers already treat LINE as the local equivalent of SMS/WhatsApp.

### Gaps
- Shopify publishes **no per-country install data**, so I could not measure what share of Taiwan stores use each global app. Reviewer countries could be counted from each app's review pages (each review shows the store's country), but I did not do this beyond the 3–4 reviews shown on each listing page.
- I did not open the listings of ShipAny, ES 台灣電子發票, 電子發票 (359), JENJAN, Lumo or Jioukou. Their pricing, language and launch fields are unverified.
- The searches covered 10 Taiwan-related keywords. Apps with Taiwan features but non-obvious names (e.g., Taiwan payment gateways such as 藍新/NewebPay or 街口, or Shopee-sync apps) may have been missed.
