# ETHAN MARKET

ETHAN MARKET is a multi-vendor marketplace for physical and digital products, powered by Ethan Digital Academy. It has a public storefront, buyer accounts, seller onboarding and store pages, a seller workspace, a marketplace administration dashboard, order tracking, product moderation, a wishlist, reviews, image uploads, and Paystack integration.

## Stack

- Static storefront: HTML, CSS and browser JavaScript, installable as a PWA
- API: Vercel Functions (Node.js 22+)
- Database: PostgreSQL 17 on a dedicated Neon project
- Public product images: Vercel Blob
- Payments: Paystack initialize, server-side verification and signed webhooks
- Currency: NGN; monetary values are stored as integer kobo

## Main routes

- Storefront: `https://market.ethandigitalacademy.org/`
- Product SEO pages: `/product/{slug}/{product-id}`
- Seller storefronts: `/store/{store-slug}`
- Buyer protection information: `/buyer-protection`
- Affiliate portal: `/affiliate` (ETHAN AFFILIATE NETWORK)
- Affiliate API: `/api/affiliate`
- Dynamic product and store sitemaps: `/sitemap-products.xml`, `/sitemap-stores.xml`
- Marketplace API: `/api/market`
- Payment webhook: `/api/market-webhook`
- Product image upload: `/api/market-upload`
- Database health check: `/api/market?health=1`

## Revenue model

The marketplace's configured seller commission is the primary current platform revenue stream. The current standard seller commission is 5% (500 basis points) of each seller's product subtotal. Paystack processing fees are paid by ETHAN MARKET and recorded separately from seller settlement. Physical delivery is destination-zone priced using administrator-managed location rates; the nationwide fallback is currently ₦2,000 until more specific city/state zones are configured. Delivery charges are separate from marketplace commission and must not be reported as platform profit. Additional monetisation such as paid featured listings or seller subscriptions is a future option, not part of the current live revenue model.

### Features

### Buyers

- Browse approved stores and published products
- Search, category/type filters, sort, product details and seller storefronts
- Persistent shopping bag and wishlist
- Buyer registration/login and order history
- Paystack checkout (once merchant keys are configured)
- Server-side payment verification and webhook fulfilment
- Digital delivery links are shown only in paid order history; physical order tracking is shown in the same area
- Buyer receipt confirmation and per-item dispute opening
- Seller dispute-response workspace and administrator case resolution
- Product reviews after delivery

### Sellers

- Seller application and approval workflow
- Store profile, location and contact details
- Bank settlement details encrypted at rest with AES-256-GCM
- Product listing and image upload
- Physical inventory and digital product delivery link fields
- Seller dashboard for listings, paid orders, delivery tracking and settlement ledger

### Marketplace administration

- Overview of paid GMV, orders, stores and seller balances
- Seller approval/rejection/suspension
- Product approval/rejection/feature controls
- Order status monitoring
- Commission, delivery-zone and delivery-fee settings
- Seller settlement ledger with account details and transfer reference
- Dispute queue and conditional seller-payout approval

## Growth and acquisition system

The admin dashboard includes a Growth workspace for acquisition campaigns, promo codes, referral reporting and affiliate review.

- Every existing buyer and seller receives a personal referral code and shareable invite link.
- Referral attribution is captured on registration and retained through later checkout; reports count sign-ups, first paid purchases and approved sellers.
- Campaign links use UTM-style `utm_campaign`, `utm_source` and `utm_medium` values. The dashboard reports visits, sign-up views, registrations, paid orders and GMV by campaign.
- Administrators can create, pause and reactivate campaigns and can create/deactivate promo codes with discount limits, minimum basket values and redemption caps.
- Promo discounts are calculated server-side and capped by the marketplace fee for the affected basket, so seller net earnings are not reduced by the promotion.
- Buyers and sellers may apply to the affiliate programme. Administrators approve participants and configure their share of ETHAN MARKET's marketplace fee. Eligible conversions are recorded for review; affiliate transfers are manually approved and recorded, not automatic.
- Affiliate rewards on an order are voided when a buyer dispute is resolved in the buyer's favour.
- Growth events include page/product/store views and signup/checkout activity. Tracking is rate limited and is not an assurance of unique human visitors.
- Buyers can share personal invite links using the native device share sheet or WhatsApp. Approved sellers receive a share-ready store URL and direct links for their active products in the Grow & refer workspace.
- Marketplace administrators have a launch-message kit for buyer and seller outreach, alongside campaign-specific tracking links for channel attribution.

## ETHAN AFFILIATE NETWORK

The marketplace includes an affiliate network at `/affiliate`, sharing the existing ETHAN MARKET account/session system and Neon database.

- Any registered ETHAN MARKET account may apply to become an affiliate, regardless of buyer, seller, student, creator, professional or business status. Ethan administrators approve applications; seller status is not required. Once approved, affiliates can browse active product and service campaigns, apply to promote offers, and receive unique tracked referral links.
- Product owners and external businesses can submit offers, choose a commission rate from 1% to 50%, review promoter applications, and view tracked campaign clicks.
- New offers require marketplace administrator moderation before they are published.
- Affiliates submit sale references and optional HTTPS evidence. The product owner must verify each sale before approving the commission; the owner records the completed payout reference when payment has been made.
- Affiliate offer, application, click and conversion records use additive `CREATE TABLE IF NOT EXISTS` schema creation. Existing marketplace tables, customer records, orders and seller settlement records are not replaced.
- External partner conversions are owner-verified reports in this release; they are not automatically detected from a third-party checkout and ETHAN does not initiate external partner commission transfers. Do not describe a submitted conversion as payable until the owner approves it and the agreed payout is completed.
- The original marketplace referral programme remains available separately in the Growth workspace.

## ETHAN AFFILIATE 2.0 marketplace-order attribution

- Approved affiliates promoting an active ETHAN MARKET product offer are attributed through the campaign link, product SEO landing page, cart hand-off and checkout. The campaign conversion is created only after Paystack payment verification/webhook confirms a successful payment.
- Campaign commissions are calculated from the promoted product sale and capped by the marketplace fee available on that product after any applicable promotion discount. Seller net earnings and the existing seller payout ledger are not reduced.
- Campaign sales enter the existing affiliate offer conversion review workflow as pending; the offer owner or administrator must approve and record the cleared payout reference. Self-referrals are blocked. Buyer-favour dispute resolutions void unpaid campaign conversions.
- External merchant offers remain owner-reported until the merchant installs a verified integration; passing tracking parameters alone does not confirm an external sale.

## ETHAN AFFILIATE 2.0 tracking hardening

- Referral click counts now deduplicate the same browser/network fingerprint for each offer and affiliate over a rolling 24-hour window; common link-preview bots and crawlers are excluded from click totals. The visitor fingerprint is stored as a one-way SHA-256 hash, not as a raw IP address.
- Duplicate merchant order references for the same offer are rejected with a clear conflict response rather than a server error.
- Offer cards display all submitted product photos (up to five), listed price and availability when provided, alongside commission and confirmed-sale counts.
- These controls improve reporting quality but do not prove a click represents a unique person or automatically verify third-party sales.

## Payment behaviour

The backend initializes Paystack transactions server-side. It verifies the transaction status, exact amount, currency and reference before setting an order to paid. Webhook events are validated against the raw request body and the current timestamped Paystack signature format, with legacy signature support. Fulfilment and payout-ledger creation are idempotent.

Seller transfers are **not automatically initiated** by this release. The dashboard provides an internal payable ledger. Physical-item payouts remain ineligible until the buyer confirms receipt; digital-item payouts receive the configured protection period (default 7 days). An open dispute changes an unpaid payout to held. After the protection period and dispute review, an administrator may approve a payout, complete the external bank/provider transfer, and record its cleared reference.

This ledger is an operational control, **not escrow custody**. ETHAN MARKET must not claim that it independently holds or safeguards customer funds. Paystack split payments settle subaccount shares when the transaction settles, so they do not provide a delayed buyer-protection hold. A Nigerian merchant seeking a provider-managed manual payout arrangement must apply to Paystack and meet its registered-business, compliance and banking-partner conditions. Do not enable direct seller splits for protected orders unless an approved settlement design preserves the agreed protection period.

Buyer-favour dispute resolutions require the administrator to complete the refund through the payment provider first and record the provider's refund reference. ETHAN MARKET records the decision; this release does not automatically issue Paystack refunds.

## Environment variables

Set these in the Vercel project environment (server-side only):

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | Dedicated ETHAN MARKET Neon connection string |
| `MARKET_PUBLIC_URL` | Canonical marketplace origin |
| `MARKET_SUPER_ADMIN_EMAIL` | Initial marketplace owner email |
| `MARKET_OWNER_BOOTSTRAP_TOKEN` | One-time owner activation code; remove after owner registration |
| `MARKET_FIELD_ENCRYPTION_KEY` | 32-byte hex key for payout account fields |
| `BLOB_READ_WRITE_TOKEN` | Vercel Blob upload token |
| `PAYSTACK_SECRET_KEY` | Paystack test or live secret key |
| `PAYSTACK_WEBHOOK_SECRET` | Current Paystack webhook signing secret (`whsec_...`) |

Do not commit real secrets or put Paystack secret keys in browser code. See `.env.example` for the variable names only.

## First-time owner activation

1. Open the production storefront and choose **Create account**.
2. Register using the configured owner email.
3. Enter the one-time owner activation code provided separately by the marketplace operator.
4. After the owner account is successfully created, remove `MARKET_OWNER_BOOTSTRAP_TOKEN` from Vercel and redeploy. The database also prevents a second owner activation.

## Paystack setup before live transactions

1. Add the Paystack **test** secret key as `PAYSTACK_SECRET_KEY` in Vercel.
2. Add the webhook signing secret from Paystack Developer settings as `PAYSTACK_WEBHOOK_SECRET`.
3. Register `https://market.ethandigitalacademy.org/api/market-webhook` in the Paystack dashboard.
4. Test a physical order, a digital order, a failed payment, a repeated webhook and an order with more than one seller.
5. Switch to the live secret and webhook keys only after test transactions and merchant settlement details are validated.

## DNS

The Vercel project is already associated with `market.ethandigitalacademy.org`. At Spaceship, create:

- Type: `CNAME`
- Host: `market`
- Target: `d5c56c7f0f32e06b.vercel-dns-017.com`
- TTL: Auto

The custom URL becomes fully active after DNS resolution and Vercel domain status both confirm the change. The generated `*.vercel.app` URL can be used while DNS propagates.

## Local development

```bash
npm install
cp .env.example .env
# Fill in local values; never commit .env
npx vercel dev
```

The schema is initialized by the first successful API request using `CREATE TABLE IF NOT EXISTS` and seed inserts. Use a dedicated development Neon branch when testing schema changes.

## Release notes

- `1.0.0`: multi-vendor storefront, backend API, authentication, seller/admin workflows, product images, order records and Paystack integration.
- `1.1.0`: seller storefront pages, persistent-cart hydration, buyer product reviews, admin seller payout account visibility, current Paystack timestamped webhook signature parsing, security headers and cache rotation.
- `1.1.1`: serialize first-run database schema creation across concurrent serverless cold starts using a PostgreSQL advisory lock.
- `1.2.0`: buyer receipt confirmation, per-item dispute management, seller responses, conditional payout eligibility and crawlable product/store SEO pages with structured data and dynamic sitemaps.
- `1.8.0`: buyer sharing prompts, native/WhatsApp invite sharing, seller store and product marketing links, admin launch-message kit and acquisition cache rotation.
- `1.9.0`: ETHAN AFFILIATE NETWORK with moderated partner offers, affiliate applications, tracked campaign links, owner-verified sales reports and payout references.

## Operational notes

- No real products are pre-seeded. Sellers create listings and administrators approve them before publication.
- New products are `pending` until reviewed.
- Standard marketplace commission is 5%; existing seller records are aligned to 5% while historical order-item commission and payout snapshots remain unchanged.
- Payment processing is absorbed by ETHAN MARKET. The verified Paystack fee is stored per payment when Paystack returns its fee amount.
- Delivery pricing uses exact city/state overrides, then state-wide zones, then the nationwide fallback (currently ₦2,000). Administrators can add, edit and pause delivery zones from Marketplace Settings. The zone prices are manually maintained estimates; no courier API quote or live tracking integration is implied.
- Digital products currently use seller-provided HTTPS delivery links, which are displayed in a buyer's account only after payment is verified. Use a secure, access-controlled digital delivery destination.
- This is an operational software foundation, not a substitute for the marketplace's final legal terms, privacy notice, returns/refunds policy, seller agreement or Nigerian tax/compliance review.
