# Write for Apify ($500 USD) — Pitch & Technical Outline

Submit via Apify's official Call for Papers (`https://apify.com/write-for-apify` and Apify Discord).

---

## Proposed Title
**How We Built a 5-Actor Browserless B2B & RAG Toolkit Running at ~$0.001 Compute Per Run (HTTP, DNS/TLS, AJV Schemas & PPE Billing)**

## Why It Fits `Write for Apify`
Apify explicitly rejects fluff and marketing pitches—they want **real engineering trade-offs, working code, and hard lessons learned**:
1. **Why Skipping Playwright/Proxies Cut Compute Costs by >90%:** Comparing headless browser crawling vs. targeted HTTP + Cheerio + Turndown + Node `node:dns/promises` + `node:tls` (showing real run metrics: 75 ATS jobs in 4s for `$0.001`, 5 domains enriched in ~1s).
2. **Hard Technical Gotcha #1 — AJV Draft-07 `schema-validation-error` on `DatasetClient.pushItems`:** Why local runs passed while Apify Cloud threw HTTP 400 (`null` vs `["string", "null"]`), plus why `format=json` in `output_schema.json` broke Console's table viewer.
3. **Hard Technical Gotcha #2 — Making Pay-Per-Event (`Actor.charge()`) Safe for Agents:** Handling `ChargeResult.eventChargeLimitReached` inside concurrent worker pools so scheduled MCP/n8n callers never overshoot `maxTotalChargeUsd`.
4. **Hard Technical Gotcha #3 — Extraction Edge Cases in the Wild:** Preventing adjacent HTML tags (`<span>email</span><span>Nav</span>`) from fusing into fake TLDs, rejecting company registration numbers in phone regexes, and `publishedAfter` / `maxAgeHours` cutoffs for scheduled RSS polling via MCP.

---

## Live Working Actors & Code Referenced in the Article
1. `free-website-email-dmarc-tech-stack-scraper`
2. `ats-hiring-signal-scraper`
3. `ai-markdown-sitemap-crawler`
4. `email-hygiene-mx-verifier`
5. `rss-atom-blog-news-scraper`
6. Public n8n Toolkit Repo: `https://github.com/s2workspaceofficial/apify-b2b-ai-automation-toolkit`
