# Ceki Real Browser Fetch

**Scrape the un-scrapable.** Get past Cloudflare, DataDome and the rest — with
real browsers, not headless ghosts.

Every request runs in a genuine Chrome browser belonging to a real person, on a
residential connection, with a profile that has an actual browsing history
behind it. Not a datacenter IP. Not a fresh fingerprint. A browser that looks
exactly like the one your customers are using.

## Why it works

Anti-bot systems do not check whether your browser is "stealthy". They check
whether it looks *lived in*: a real fingerprint, real cookies, a residential IP,
history the site has seen before.

Ceki rents browsers from real people through a marketplace. That is the whole
trick — you are not pretending to be a human, you are borrowing one's browser.

```
Your request → Ceki fetch service → rented Chrome → residential proxy → page
```

## What you get

| | |
|---|---|
| **HTML** | The full rendered page, after JavaScript, exactly as a user sees it |
| **Screenshots** | Real PNG captures — viewport or full-page |
| **Cookies** | The session the browser picked up along the way |

One URL, one dataset item. Clean JSON, straight into your pipeline.

```jsonc
{
  "url": "https://example.com",
  "ok": true,
  "status": 200,
  "title": "Example Domain",
  "html": "<!DOCTYPE html>...",
  "screenshot": "<base64 PNG>",
  "timing": { "navigateMs": 840, "totalMs": 1553 }
}
```

## What it costs

Pennies. Seriously.

| Event | Price |
|---|---|
| Page fetched | **$1.00 per 1,000 pages** |
| Screenshot | **$2.00 per 1,000 screenshots** |
| Actor start | $0.05 per 1,000 runs |

That is a tenth of a cent for a fully rendered page behind Cloudflare — with a
real fingerprint and a residential IP, not a datacenter one.

Failed fetches are **not charged**. Neither are screenshots that never arrived.
You pay for what you actually receive.

Apify bills its compute and storage on top, as with any actor.

## Who it is for

- **Price and catalogue monitoring** on sites that block ordinary scrapers.
- **SEO and brand monitoring** where you need the page a human would see.
- **Screenshot pipelines** — visual regression, ad verification, compliance
  archives.
- **Research** on sites that simply refuse to serve a headless browser.

## Input

| Field | Type | Default | What it does |
|---|---|---|---|
| `urls` | string[] | — | **Required.** Pages to fetch. |
| `returnFields` | array | `["html"]` | Any of `html`, `cookies`, `screenshot`. |
| `fullPageScreenshot` | boolean | `false` | Whole scrollable page instead of the viewport. |
| `solveChallenge` | boolean | `true` | Click through a Cloudflare interstitial. |
| `waitUntil` | `load` \| `networkidle` \| `selector` | `load` | How long to wait after navigation. |
| `waitSelector` | string | — | CSS selector to await. |
| `networkIdleMs` | integer | `500` | Quiet window for `networkidle`. |
| `timeoutSecs` | integer | `60` | Per-URL budget. A timeout fails that URL, not the run. |
| `concurrency` | integer | `4` (max `16`) | URLs in flight at once. |
| `browserId` | integer | — | Pin every URL to one browser. Useful for keeping one identity across calls. |

## Quick start

```bash
npm install && npm run build
CEKI_FETCH_URL=<service-url> CEKI_FETCH_KEY=<your-key> npx apify run --purge
```

Input comes from `storage/key_value_stores/default/INPUT.json`.

## Good to know

- **Throughput is limited by the number of browsers in the pool.** Requests
  above that wait in a queue rather than failing — a big run is slower, not
  broken.
- **`html` always comes back on success.** `cookies` and `screenshot` are
  best-effort: some browser providers restrict what they forward.
- **Screenshots are large.** A full-page PNG is base64 and can run to hundreds
  of kilobytes per URL. Ask for `html` alone when you do not need the image.
- **Pinning a `browserId` serialises.** All requests for that browser go one at
  a time. That is the point of pinning — it is not a way to get parallelism.

## License

Apache-2.0
