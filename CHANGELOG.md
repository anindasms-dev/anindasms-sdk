# Changelog

All notable changes to the AnindaSMS REST API v1 and the official SDKs are listed here.
Latest first. Versions follow [Semantic Versioning](https://semver.org/).

## v1.2.0 — 2026-12-11

> ⚠️ Contains changes to the SMS Verification endpoints. Please review **Breaking changes** before upgrading.

### ✨ New
- **`GET /countries?service=wa`** — lists the countries available for a service (same list as the website). SDK: `countries(service)`.
- **Offers:** `GET /prices?service=wa&country=TR` now returns **every offer** ("Service 1", "Service 2" …) with price and stock, exactly as on the website.
- **`offer` parameter on `POST /order`** — order a specific offer from `/prices`. Omit it to buy the cheapest in-stock offer.
- **Website-identical pricing:** API prices include the same provider/service markup and your **VIP tier discount**, and orders are charged the same amount.
- **VIP-based rate limits:** per-minute API limits follow your VIP tier (unlimited for tiers configured as unlimited).
- **All API responses and error messages are now in English.**
- **USD prices:** every price is also returned in USD (price_usd, price_from_usd, cost_usd, alance_usd, ormatted_usd, plus usd_try_rate). Charges are still deducted from your TRY balance at the site rate — no currency conversion needed on your side.

### 🔁 Changed (breaking)
- `GET /prices` now **requires both** `service` and `country` (use `/countries` to list countries).
- SMS country codes are now **ISO-2** (`TR`, `US`, `GB` …) instead of provider-specific numeric IDs (e.g. `62`).
- `createOrder(service, country, offer?)` replaces the old `operator` argument (the `operator` field is still accepted by the server as an alias).
- `/services` returns the same catalog as the website.
- Requests without an API key are limited to 3 per day per IP and return `401`.

### 🧩 SDKs (PHP · Python · Node.js · C# · Go)
- Added `countries(service)`; `prices(service, country)` now takes a required country; `createOrder(..., offer)`.
- Go: added `Countries()` and `Prices()`; `OrderResponse` now has an `offer` field.
- Package versions bumped to **1.2.0**.

### 🔒 Unchanged
- Rent, Proxy, eSIM and Mail endpoints keep their existing request formats (messages are now English).

## v1.1.0
- Added Number Rental (Rent), Proxy, eSIM and Temporary Mail APIs to all SDKs (PHP, Python, Node.js, C#, Go).

## v1.0.0
- Initial release of the REST API v1 and the PHP, Python, Node.js, C# and Go SDKs.