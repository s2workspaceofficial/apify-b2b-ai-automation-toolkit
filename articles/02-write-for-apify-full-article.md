# How We Built 5 Browserless Apify Actors Running Under $0.001 Compute Per Run

When we started building B2B lead enrichment and RAG tools for Apify Store and MCP agents, the first temptation was reaching for Playwright or Puppeteer. Spin up Chromium, wait for network idle, grab the DOM, and return JSON.

Then we looked at the unit economics. If a user enriches 1,000 domains or scrapes 1,000 documentation pages under Pay-Per-Event pricing (where Apify deducts platform compute and proxy costs from your payout), launching a 500 MB headless browser for every simple HTML page eats both speed and profit margin.

So we tried a strict rule across five production Actors: **no Chromium, no Puppeteer, and no paid residential proxies**. Everything runs on Node.js 22 native `fetch`, `node:dns/promises`, `node:tls`, `cheerio`, and `turndown`.

Here is the real architecture behind our 5-Actor suite, the exact production bugs we hit deploying from local tests to Apify Cloud, and how we made Pay-Per-Event billing safe for concurrent runs.

---

## The 5-Actor Browserless Suite

All five Actors live on Apify Store and share the same lightweight Node 22 pattern:

1. **[Website Email, DMARC & Tech Stack Scraper](https://apify.com/s2.workspace.official/free-website-email-dmarc-tech-stack-scraper)**: Crawls homepage + prioritized `/contact`, `/about`, `/team`, `/pricing` links, inspects `MX`/`SPF`/`DMARC` and TLS expiry, detects tech & pixel stacks, checks `/llms.txt`, and generates cold-outreach `salesHooks`.
2. **[ATS Jobs & Hiring Signal Scraper](https://apify.com/s2.workspace.official/ats-hiring-signal-scraper)**: Queries public JSON board APIs for Greenhouse, Lever, Ashby, and SmartRecruiters with keyword/remote filters and self-hosted `companyDomain` extraction. In cloud testing, it pulled **75 jobs across 3 ATS boards in 4 seconds for $0.001 compute**.
3. **[Fast AI Markdown, Sitemap & JSON-LD Crawler](https://apify.com/s2.workspace.official/ai-markdown-sitemap-crawler)**: Expands `sitemap.xml` (including `<sitemapindex>`), strips nav/footer clutter, converts `<main>`/`<article>` HTML into clean Markdown, and computes a SHA-256 `contentHash` for RAG change detection.
4. **[Bulk Email Hygiene, Disposable & MX Verifier](https://apify.com/s2.workspace.official/email-hygiene-mx-verifier)**: Validates syntax, catches domain typos (`gmial.com` -> `gmail.com`), flags disposable/role/free emails, and runs domain-cached `MX`/`SPF`/`DMARC` lookups (`0-100` score).
5. **[RSS, Atom & Blog News Monitor](https://apify.com/s2.workspace.official/rss-atom-blog-news-scraper)**: Auto-discovers RSS/Atom links from blogs, filters by `keywords`, `maxAgeHours`, and `publishedAfter`, and converts full articles to Markdown for scheduled n8n/MCP workflows.

---

## Core Pattern: Bounded Concurrency + Safe `Actor.charge()`

When multiple async workers process URLs in parallel, two things can go wrong under Pay-Per-Event (PPE):

1. A user sets `maxTotalChargeUsd`, and 5 concurrent workers all finish a request and try to charge past the user's spending cap.
2. A local `finally { await Actor.exit(); }` block masks startup bugs because `Actor.exit()` terminates the process cleanly (`0`) even if an uncaught error happened right before it.

Here is the exact worker pattern from `src/main.js` in our domain enricher:

```javascript
import { Actor, log } from 'apify';
import { deduplicateTargets } from './normalize.js';
import { enrichDomain } from './enricher.js';

const EVENT_NAME = 'domain-enriched';

await Actor.init();

try {
    const input = (await Actor.getInput()) ?? {};
    const targets = deduplicateTargets(Array.isArray(input.domains) ? input.domains : []);

    if (targets.length === 0) {
        log.warning('No valid public domains provided in input.domains. Exiting.');
        await Actor.exit();
    }

    const concurrency = Math.min(Math.max(Number(input.concurrency) || 5, 1), 15);
    let nextIndex = 0;
    let stopRequested = false;

    async function worker() {
        while (!stopRequested) {
            const idx = nextIndex;
            nextIndex += 1;
            if (idx >= targets.length) break;

            const result = await enrichDomain(targets[idx], options);
            if (stopRequested) break;

            const chargeResult = await Actor.charge({
                eventName: EVENT_NAME,
                count: 1,
            });

            await Actor.pushData(result);

            if (chargeResult?.eventChargeLimitReached) {
                log.warning('User max spend limit reached. Stopping gracefully.');
                stopRequested = true;
                break;
            }
        }
    }

    await Promise.all(
        Array.from({ length: Math.min(concurrency, targets.length) }, () => worker()),
    );

    await Actor.exit();
} catch (err) {
    log.exception(err, 'Actor execution failed.');
    await Actor.fail('Actor execution failed.');
}
```

Checking `chargeResult?.eventChargeLimitReached` immediately stops new iterations across all workers, and replacing `finally { await Actor.exit(); }` with `await Actor.fail(...)` inside `catch` ensures real exceptions surface as failed runs with stack traces.

---

## 5 Real Production Gotchas We Hit (And How We Fixed Them)

### 1. Local Storage Passes When Cloud AJV Rejects `null`
Locally, `npm start` writes JSON files to `storage/datasets/default/` without enforcing strict type checking. On Apify Cloud, `DatasetClient.pushItems` validates every record against `.actor/dataset_schema.json` using AJV Draft-07.

Our ATS scraper passed locally, then immediately threw `HTTP 400 schema-validation-error` on Apify Cloud because fields like `companyDomain`, `department`, or `compensation` were `null` on certain jobs while the schema declared `"type": "string"`.

**Fix:** Explicitly allow `"null"` on every optional field in `.actor/dataset_schema.json`:

```json
"companyDomain": { "type": ["string", "null"] },
"compensation": { "type": ["string", "null"] },
"department": { "type": ["string", "null"] }
```

### 2. `format=json` Inside `output_schema.json` Breaks Console Views
Apify Console requires `.actor/output_schema.json` before publishing to the Store. Initially, we set:

```json
"template": "{{links.apiDefaultDatasetUrl}}/items?format=json&view=overview"
```

When Apify Console rendered the Output tab, it parsed the query string into `listItems()` parameters and rejected it with: `Did not expect property 'format' to exist, got 'json' in object`.

**Fix:** Remove `format=json&` and use `{{links.apiDefaultDatasetUrl}}/items?view=overview`.

### 3. Adjacent HTML Tags Fusing Into Fake Email TLDs
When testing our contact extractor against `apify.com`, `EMAIL_RE` matched `hello@apify.comproductapify`. Why? In the DOM, two adjacent `<span>` tags contained `hello@apify.com` and `ProductApify` with no whitespace between them, and our email regex allowed TLDs up to 15 letters.

**Fix:** Before calling `.text()`, insert spaces between adjacent closing/opening tags so element boundaries stay separated:

```javascript
$('script, style, noscript').remove();
const spacedHtml = ($('body').html() || '').replace(/></g, '> <');
const visibleText = cheerio.load(spacedHtml).text();
```

### 4. Company Registration Numbers Looking Like Phone Numbers
A permissive phone regex matched Czech company IDs like `04788290` as phone numbers. Requiring either a `tel:` link, a leading `+` country code, or standard separator punctuation (`+X ...` or `(XXX) XXX-XXXX`) eliminated false positives while keeping real international numbers like `+91-7008227337` and `+1 415 555 0199`.

### 5. Blocking SSRF Targets Before Fetching
Because these Actors accept arbitrary user-supplied URLs and domains, every normalizer rejects `localhost`, `.local`, `.internal`, and RFC 1918 / link-local / loopback IPv4 and IPv6 addresses (`127.0.0.0/8`, `10.0.0.0/8`, `169.254.0.0/16`, `172.16.0.0/12`, `192.168.0.0/16`, `::1`, `fe80::/10`) before making any outbound HTTP or DNS request.

---

## Packaging for n8n, Clay, and MCP

We also published a public companion repository with ready-to-import n8n workflows (including a 3-stage pipeline chaining ATS Hiring Signals -> Domain Enricher -> Email Hygiene Verifier):

* **GitHub Toolkit & n8n Workflows:** https://github.com/s2workspaceofficial/apify-b2b-ai-automation-toolkit
* **Live Showcase Page:** https://s2workspaceofficial.github.io/apify-b2b-ai-automation-toolkit/

Skipping Playwright is not right for heavy SPAs behind aggressive client-side rendering, but for DNS/TLS auditing, public ATS JSON boards, RSS feeds, sitemaps, and HTML contact extraction, pure Node 22 HTTP keeps runs under a second and keeps Pay-Per-Event margins above 90%.
