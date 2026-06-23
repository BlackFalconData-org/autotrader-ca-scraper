# Autotrader Canada Scraper

Extract structured data from [autotrader.ca](https://autotrader.ca) — autotrader.ca — Canada's largest car marketplace. Get structured make/model/year/price filters with full vehicle specs, dealer contacts (name and phone), and the complete national inventory for any make or model.

**[Autotrader Canada Scraper on Apify →](https://apify.com/blackfalcondata/autotrader-ca-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Detail enrichment** — Fetch full job descriptions, structured metadata for each listing.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Track cross-run repost detection across runs. Build audit trails of how listings evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Cap description length per listing to control output size and cost.

**Result cap** — Stop after N listings (up to 100.000). Set to 0 for the full catalog.

**Proxy support** — Route traffic through Apify Proxy or your own proxy group to avoid regional blocks and rate limits.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from autotrader.ca on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from autotrader.ca.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired listings. Perfect for price-tracking, churn analysis, and alerting pipelines.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "make": "BMW",
  "model": "x3",
  "maxResults": 10,
  "includeDetails": true
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `make` | string | — | Car manufacturer (e.g. bmw, honda, toyota, ford). Use URL-style slug. |
| `makes` | array | — | Optional: scrape several makes in one run (e.g. ["bmw", "audi"]). Each make is searched and its full inventory collected independently. Overrides the single Make field. |
| `model` | string | — | Car model (e.g. x3, civic, corolla). Use URL-style slug. Requires make. |
| `priceFrom` | integer | — | Minimum price in CAD. |
| `priceTo` | integer | — | Maximum price in CAD. |
| `yearFrom` | integer | — | Model year from (e.g. 2018). |
| `yearTo` | integer | — | Model year to (e.g. 2024). |
| `mileageTo` | integer | — | Maximum mileage in kilometers. |
| `fuelType` | enum | — | Filter by fuel type. |
| `transmission` | enum | — | Filter by transmission type. |
| `bodyType` | enum | — | Filter by body type. |
| `condition` | enum | — | Limit results by vehicle condition. `all` (default) includes both new and used listings. `new` returns only manufacturer-new vehicles. `used` returns only pre-owned listings. |
| `searchUrls` | array | — | Paste autotrader.ca search URLs directly. Overrides all filters above. Also accepts individual listing URLs. |
| `maxResults` | integer | — | Maximum total results to return (0 = unlimited — collects the complete matching inventory). |
| `includeDetails` | boolean | `true` | Fetch full listing details (description, equipment, GPS coordinates, body/colour/drivetrain). Slower but more data. |
| `descriptionMaxLength` | integer | `0` | Truncate description to N characters. 0 = no truncation. |
| `compact` | boolean | `false` | Core fields only (for AI-agent/MCP workflows). |
| `incrementalMode` | boolean | `false` | Track changes across runs. Detects NEW, UPDATED, and EXPIRED listings. |
| `stateKey` | string | — | Optional stable identifier for the tracked search universe. Leave empty to auto-derive a stable identifier from your search inputs — different make/model/filter combinations get isolated state automatically. |
| `skipReposts` | boolean | `false` | Exclude listings detected as reposts of previously seen listings. |
| `proxyConfiguration` | object | — | Proxy used for detail-page fetches. The default configuration works reliably for autotrader.ca; you can override it (e.g. switch to Residential) if you ever hit rate-limits on very large runs. |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `notificationLimit` | integer | `5` | Maximum number of listings included in each notification message (1–20). |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW and UPDATED listings. Has no effect outside incremental mode. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "14165551234"). Recipient must have messaged your business number within last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `descriptionFormat` | enum | `"all"` | Pick a single description representation. `all` keeps every variant; `text` / `html` / `markdown` drop the others. |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results. Notion is supported today (a run-summary page); other MCP connectors are best-effort as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

Every listing returns the same 66-field schema. Missing values are `null` — never omitted.

- `listingId`
- `title`
- `url`
- `portalUrl`
- `make`
- `model`
- `modelGroup`
- `variant`
- `modelVersion`
- `bodyType`
- `vehicleType`
- `condition`
- `year`
- `mileageKm`
- `firstRegistration`
- `fuelType`
- `transmission`
- `powerKw`
- `powerHp`
- `engineDisplacementCcm`
- `cylinders`
- `driveTrain`
- `bodyColor`
- `paintType`
- `numberOfSeats`
- `numberOfDoors`
- `price`
- `priceFormatted`
- `currency`
- `priceNegotiable`
- `priceEvaluation`
- `vatDeductible`
- `sellerType`
- `sellerName`
- `sellerContact`
- `sellerPhone`
- `dealerUrl`
- `sellerRatingStars`
- `sellerRatingCount`
- `country`
- `province`
- `city`
- `zip`
- `latitude`
- `longitude`
- `imageCount`
- `images`
- `description`
- `descriptionHtml`
- `descriptionMarkdown`
- `contentHash`
- `equipment`
- `emissionClass`
- `fuelConsumption`
- `co2Emissions`
- `previousOwners`
- `hasServiceHistory`
- `hadAccident`
- `nextInspection`
- `createdAt`
- `scrapedAt`
- `source`
- `changeType`
- `isRepost`
- `repostOfId`
- `repostDetectedAt`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "listingId": "50ab5090-87ba-49b3-8389-61f98fe1447d",
  "title": "Honda Civic No Accident | Manual Transmission | AS-IS",
  "url": "https://www.autotrader.ca/offers/honda-civic-no-accident-manual-transmission-as-is-gasoline-white-cat_ma31gr200622va2411tr11736-50ab5090-87ba-49b3-8389-61f98fe1447d",
  "portalUrl": "https://www.autotrader.ca/offers/honda-civic-no-accident-manual-transmission-as-is-gasoline-white-cat_ma31gr200622va2411tr11736-50ab5090-87ba-49b3-8389-61f98fe1447d",
  "make": "Honda",
  "model": "Civic",
  "modelGroup": "Civic",
  "variant": "Civic Sedan",
  "modelVersion": "No Accident | Manual Transmission | AS-IS",
  "bodyType": "Sedan",
  "vehicleType": "Car",
  "condition": "Used"
}
```

*Truncated — full records contain 66 fields. See Output fields for the complete schema.*

**[Try Autotrader Canada Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/autotrader-ca-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.005 |
| Result | $0.0016 |

See the [actor on Apify](https://apify.com/blackfalcondata/autotrader-ca-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape autotrader.ca?**
Use this actor on Apify to extract structured data from autotrader.ca. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get autotrader.ca data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape autotrader.ca?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check autotrader.ca's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [Bilbasen Scraper](https://apify.com/blackfalcondata/bilbasen-scraper?fpr=1h3gvi) — Denmark's largest car marketplace
- [mobile.de Scraper](https://apify.com/blackfalcondata/mobile-de-scraper?fpr=1h3gvi) — Germany's largest car marketplace

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Autotrader Canada Scraper](https://apify.com/blackfalcondata/autotrader-ca-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 06*
