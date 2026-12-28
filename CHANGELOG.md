# 1.3.1
## 2026-12-28

1. [](#new)
    * Ask your visitors one short question at the right moment, such as "Is anything holding you back?" in the cart. Switch it on in your MetriXs dashboard, under Questions (Basic plan and up).
2. [](#improved)
    * The tracker script is now version 1.2.5, so returning visitors get the questions too.

# 1.3.0
## 2026-12-17

1. [](#improved)
    * New installations also count customers who are logged in, so their orders show which channel they came from. Shops that already use the module keep their own setting; turn off "Exclude logged-in customers" to get the same.

# 1.2.0
## 2026-12-17

1. [](#new)
    * Orders now show which channel, campaign and country they came from, when they are paid within 24 hours.
    * The checkout funnel now includes the step where a visitor starts the checkout.
2. [](#fixed)
    * The checkout funnel counted all orders of a day as one buyer.

# 1.1.4
## 2026-12-15

1. [](#new)
    * Clearer privacy wording: visitor data is stored on servers in Germany. Tracker cache-bust updated to v1.2.2. No other plugin-code changes.

# 1.1.3
## 2026-12-07

1. [](#new)
    * Updated the bundled tracker script (v1.2.1): sites with heavy VPN/proxy or in-app browser traffic now resolve more visitor countries. No plugin-code changes beyond the tracker cache-bust.

# 1.1.2
## 2026-10-05

1. [](#fixed)
    * Critical fix: server-side order_completed events were rejected by the MetriXs API since 1.1.1 (the event payload no longer matched the ingest schema). The payload now mirrors the tracker shape (n/u/d/p with commerce props). Revenue tracking works again for every payment method, including redirect methods like iDEAL. Orders with very many items no longer drop the whole event (items prop is truncated to the first item instead).

# 1.1.1
## 2026-09-16

1. [](#new)
    * Updated the bundled tracker script (v1.2.0): custom-event properties that look like personal data (PII) are now removed automatically before they are stored, and property limits (max 30 props, key <= 300 chars, value <= 2000 chars) are enforced. Privacy: MetriXs still stores no personal data.

# 1.1.0
## 2026-09-14

1. [](#new)
    * One-click connect: a "Connect with MetriXs" button on the module config page opens the MetriXs dashboard, where you create (or open) your account and the shop is added, connected and verified automatically. No API key copying. The manual API-key flow works unchanged.

# 1.0.0
## 2026-09-02

1. [](#new)
    * Initial release: opt-in tracker injection (off until you connect), automatic shop verification via challenge/response (no DNS records needed), logged-in customer exclusion, server-side WooCommerce-style order tracking.
