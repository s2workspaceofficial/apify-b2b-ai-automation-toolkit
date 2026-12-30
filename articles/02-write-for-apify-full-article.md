<!--
Meta description (154 chars):
Learn how I built browserless Node 22 Apify Actors under $0.001 compute using fetch, DNS/TLS, cheerio, strict AJV schemas, and safe PPE billing.
Primary keyword: browserless Apify Actor
Target length: ~1,900 words
Note: Keep unpublished outside Apify until reviewed (Apify requires original articles).
-->

# Building browserless Apify Actors under $0.001 compute per run

When I started building my first data extraction tools on Apify, I reached for Playwright automatically. Every tutorial I had read spun up Chromium, waited for network idle, queried the DOM, and pushed items to the dataset.

Then I checked what happened when someone ran that pattern against 500 or 1,000 company domains under [Pay-Per-Event pricing](https://docs.apify.com/platform/actors/publishing/monetize). Apify deducts platform compute and proxy usage before calculating developer payout. Booting a headless browser for sites that already serve plain HTML or public JSON endpoints wastes memory, slows every batch down, and turns unit economics upside down.

I tested a different rule on my next builds: no Chromium, no Puppeteer, and no residential proxies unless the target site strictly blocks HTTP or requires client-side JavaScript rendering. Everything runs on Node.js native `fetch`, `node:dns/promises`, `node:tls`, and `cheerio`.

In this walkthrough, I will show how that architecture works in practice, walk through the core code I used for parallel DNS/HTTP extraction and Pay-Per-Event concurrency, and share five real bugs that passed on my laptop and broke the moment I deployed to Apify Cloud.

---

## When skipping Playwright makes sense (and when it fails)

Browserless Actors are not a universal replacement for Crawlee's PlaywrightCrawler. Before dropping a headless browser, I run a quick sanity check on what the target actually needs:

* **Good fit for pure HTTP:** Company homepages and `/contact` pages (to extract emails, phones, and tech tags), public Applicant Tracking System (ATS) JSON APIs like Greenhouse or Lever, XML sitemaps, RSS feeds, HTTP security headers, and DNS/TLS audits.
* **Bad fit for pure HTTP:** Single-page applications where content renders only after JavaScript executes, login-gated dashboards, and endpoints protected by strict Cloudflare interactive challenges.

Testing this on an ATS job board scraper showed how big the gap can be. Querying public JSON endpoints across three company job boards extracted 75 job records in 4 seconds on Apify Cloud at `$0.001` platform compute usage. A Playwright loop doing the same work takes much more memory and time per page.

[Screenshot placeholder: Apify Console run summary showing 75 dataset results in 3 to 4 seconds at $0.001 usage — descriptive filename: `apify-console-ats-run-summary.png`, alt text: "Apify Console run details showing 75 extracted jobs completed in 4 seconds for $0.001 compute usage"]

---

## Prerequisites

To follow along or test the patterns below locally and on Apify Cloud, make sure you have:

* **Node.js `20.0.0` or newer** (I used Node `22.16.0` locally and Node `22` on Apify Cloud so native `fetch` and `AbortSignal.timeout()` work with zero polyfills).
* **A free Apify account** and the [Apify CLI](https://docs.apify.com/cli/) (`apify login`) for cloud builds and dataset testing.
* **Dependencies in `package.json`:** `apify` (`^3.4.0`) and `cheerio` (`^1.0.0`). Set `"type": "module"` so ES imports work cleanly.

Here is the minimal `package.json` I use across these browserless Actors:

```json
{
  "name": "browserless-domain-enricher",
  "version": "1.0.0",
  "type": "module",
  "main": "src/main.js",
  "scripts": {
    "start": "node src/main.js",
    "test": "node --test test/*.test.js"
  },
  "dependencies": {
    "apify": "^3.4.0",
    "cheerio": "^1.0.0"
  },
  "engines": {
    "node": ">=20.0.0"
  }
}
```

---

## Step 1: Replacing heavyweight browser calls with native HTTP, DNS, and TLS

A common mistake when people hear "domain enrichment" is opening a browser tab just to read metadata that actually lives at the network layer or in static HTML.

For a domain intelligence Actor, half of what B2B buyers care about never touches the browser DOM at all: mail provider detection (`MX`), email authentication (`SPF` and `DMARC`), response headers (`HSTS`, `CSP`, `X-Frame-Options`), and SSL certificate expiry dates.

### Parallel DNS and TLS inspection without external APIs

Using Node's built-in `node:dns/promises` and `node:tls` modules removes paid third-party DNS/SSL APIs from the stack. The catch is that DNS lookups and TLS sockets hang on misconfigured domains if you do not wrap every call in a strict timeout.

Here is the pattern I wrote in `src/dnsSsl.js` to keep slow targets from stalling a worker:

```javascript
import dns from 'node:dns/promises';
import tls from 'node:tls';

function withTimeout(promise, ms, fallback) {
    let timer;
    return Promise.race([
        promise.catch(() => fallback),
        new Promise((resolve) => {
            timer = setTimeout(() => resolve(fallback), ms);
        }),
    ]).finally(() => clearTimeout(timer));
}

export function checkSslCertificate(hostname, timeoutMs = 6000) {
    return new Promise((resolve) => {
        let settled = false;
        const finish = (result) => {
            if (settled) return;
            settled = true;
            resolve(result);
        };

        const socket = tls.connect(
            { host: hostname, port: 443, servername: hostname, rejectUnauthorized: false },
            () => {
                try {
                    const cert = socket.getPeerCertificate();
                    const authorized = socket.authorized;
                    if (!cert || !cert.valid_to) {
                        socket.destroy();
                        return finish({ sslValid: false, sslIssuer: null, sslExpiresAt: null, sslDaysRemaining: null });
                    }
                    const expires = new Date(cert.valid_to);
                    const days = Math.floor((expires.getTime() - Date.now()) / 86_400_000);
                    const issuer = cert.issuer?.O || cert.issuer?.CN || null;
                    socket.destroy();
                    return finish({
                        sslValid: Boolean(authorized) && days >= 0,
                        sslIssuer: issuer,
                        sslExpiresAt: expires.toISOString(),
                        sslDaysRemaining: days,
                    });
                } catch {
                    socket.destroy();
                    return finish({ sslValid: false, sslIssuer: null, sslExpiresAt: null, sslDaysRemaining: null });
                }
            },
        );

        socket.setTimeout(timeoutMs, () => {
            socket.destroy();
            finish({ sslValid: false, sslIssuer: null, sslExpiresAt: null, sslDaysRemaining: null });
        });

        socket.on('error', () => {
            socket.destroy();
            finish({ sslValid: false, sslIssuer: null, sslExpiresAt: null, sslDaysRemaining: null });
        });
    });
}
```

Notice `rejectUnauthorized: false` inside `tls.connect()`. I made the mistake of omitting it on my first pass. Without it, Node throws a socket error on self-signed or expired certificates, so you lose the certificate metadata you actually wanted to report. Setting `rejectUnauthorized: false` lets the handshake complete, reads `socket.authorized` separately, and still captures the issuer and expiry timestamp.

### Safe HTML fetching with size caps

When fetching pages with native `fetch`, malformed servers can return multi-megabyte files or hang indefinitely. Capping response text at `500_000` characters and forcing `AbortSignal.timeout(timeoutMs)` keeps memory predictable under 1 GB container limits:

```javascript
async function safeFetch(url, timeoutMs) {
    try {
        const res = await fetch(url, {
            method: 'GET',
            redirect: 'follow',
            signal: AbortSignal.timeout(timeoutMs),
            headers: {
                'User-Agent': 'Mozilla/5.0 (compatible; B2BDomainEnricher/1.0; +https://apify.com)',
                Accept: 'text/html,application/xhtml+xml,text/plain;q=0.9,*/*;q=0.8',
            },
        });

        const headers = {};
        res.headers.forEach((value, key) => {
            headers[key.toLowerCase()] = value;
        });

        const contentType = headers['content-type'] || '';
        const text = await res.text();

        return {
            ok: res.ok,
            status: res.status,
            finalUrl: res.url || url,
            headers,
            text: text.slice(0, 500_000),
            contentType,
        };
    } catch {
        return {
            ok: false,
            status: 0,
            finalUrl: url,
            headers: {},
            text: '',
            contentType: '',
        };
    }
}
```

Notice also that before making any outbound HTTP or DNS request, a normalizer must reject `localhost`, `.local`, `.internal`, and private IP ranges (`127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.0.0/16`, `::1`, `fe80::/10`). Accepting arbitrary URLs from Actor input without blocking private ranges opens your Actor to Server-Side Request Forgery (SSRF) against internal metadata services.

---

## Step 2: Making Pay-Per-Event billing safe under concurrency

If you plan to monetize an Actor on Apify Store using Pay-Per-Event (PPE), concurrent worker loops introduce a subtle bug when users pass `maxTotalChargeUsd`.

Suppose you run 5 concurrent workers. Worker 1 finishes domain #98 and calls `Actor.charge()`, hitting the user's spending cap. Meanwhile, workers 2 through 5 are already awaiting `fetch()` on domains #99 through #102. When those requests resolve two seconds later, naive workers call `Actor.charge()` and push extra items past the limit, or throw ungracefully mid-batch.

Another subtle trap is `finally { await Actor.exit(); }`. On an early version of my code, a schema validation error threw inside `try`, logged to the console, and then the `finally` block executed `Actor.exit()`, which overrode the error and exited with status `0` (`SUCCEEDED`) even though zero items were saved.

Here is the worker coordinator from `src/main.js` that fixed both issues using the [Apify JavaScript SDK](https://docs.apify.com/sdk/js/docs/guides/apify-platform):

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
    const options = {
        maxPagesPerDomain: Math.min(Math.max(Number(input.maxPagesPerDomain) || 4, 1), 10),
        checkSubpages: input.checkSubpages !== false,
        checkDnsAndSsl: input.checkDnsAndSsl !== false,
        checkAiReadiness: input.checkAiReadiness !== false,
        checkSensitiveExposures: input.checkSensitiveExposures !== false,
        timeoutMs: Math.min(Math.max(Number(input.timeoutMs) || 10000, 3000), 30000),
    };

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

Two details matter here:
1. Checking `stopRequested` both in the `while` condition and right after `await enrichDomain(...)` prevents in-flight workers from charging or pushing extra results after another worker hits `chargeResult?.eventChargeLimitReached`.
2. Calling `await Actor.fail(...)` inside `catch` instead of `await Actor.exit()` inside `finally` ensures failed builds actually mark the Apify run as `FAILED` so monitoring alerts work properly.

[Screenshot placeholder: Apify Console dataset output table showing enriched domain fields and clean overview columns — descriptive filename: `apify-console-dataset-overview.png`, alt text: "Apify Console dataset overview tab showing extracted company domain, email, DMARC, and tech stack columns"]

---

## Five bugs that passed locally and broke on Apify Cloud

Local testing with `npm start` only exercises `Actor.getInput()` and JSON file writes under `storage/datasets/default/`. It skips strict Apify Cloud platform validation. Every one of these five issues slipped past my local tests and showed up only after pushing to Apify.

### 1. Cloud AJV rejects `null` values in `dataset_schema.json`

When I ran my ATS scraper locally, pushing records where `companyDomain` or `compensation` was `null` worked without a complaint. The moment I ran the Actor on Apify Cloud, `DatasetClient.pushItems` threw an immediate `HTTP 400 schema-validation-error`.

On Apify Cloud, the platform validates every pushed item against `.actor/dataset_schema.json` using strict AJV Draft-07 validation. If a field in your [dataset schema](https://docs.apify.com/platform/actors/development/actor-definition/dataset-schema) says `"type": "string"`, passing `null` fails the entire batch.

**The fix:** Explicitly allow `"null"` alongside `"string"` on every optional property in `.actor/dataset_schema.json`:

```json
{
  "actorSpecification": 1,
  "fields": {
    "type": "object",
    "properties": {
      "ats": { "type": "string" },
      "companySlug": { "type": "string" },
      "companyName": { "type": ["string", "null"] },
      "companyDomain": { "type": ["string", "null"] },
      "department": { "type": ["string", "null"] },
      "compensation": { "type": ["string", "null"] }
    }
  }
}
```

[Screenshot placeholder: Apify Cloud run log showing HTTP 400 schema-validation-error on DatasetClient.pushItems before fixing nullable fields — descriptive filename: `apify-cloud-schema-validation-error.png`, alt text: "Apify run log displaying HTTP 400 schema-validation-error from DatasetClient.pushItems"]

### 2. Adding `format=json` in `output_schema.json` breaks Console tabs

While preparing the Actor for Store publication, Apify Console flagged a missing `.actor/output_schema.json`. Following an old snippet, I set the dataset view template to:

```json
"template": "{{links.apiDefaultDatasetUrl}}/items?format=json&view=overview"
```

As soon as I opened the Output tab after a successful run, Apify Console threw: `Did not expect property 'format' to exist, got 'json' in object`. The Console parses query parameters from [output schema](https://docs.apify.com/platform/actors/development/actor-definition/output-schema) templates directly into `listItems()` options, and `format` is not a valid client parameter there.

**The fix:** Strip `format=json&` completely:

```json
"template": "{{links.apiDefaultDatasetUrl}}/items?view=overview"
```

### 3. Adjacent HTML tags fuse into fake email TLDs

Running `cheerio` against `apify.com` during testing returned a strange extracted email: `hello@apify.comproductapify`.

In the page markup, two adjacent `<span>` elements held `hello@apify.com` and `ProductApify` with zero whitespace between the closing and opening tags. Calling `$('body').text()` concatenated both strings into one word, and my email regex (`\.[a-zA-Z]{2,15}\b`) swallowed `comproductapify` as a long top-level domain.

**The fix:** Insert a space between adjacent closing and opening tags before extracting visible text:

```javascript
$('script, style, noscript').remove();
const spacedHtml = ($('body').html() || '').replace(/></g, '> <');
const visibleText = cheerio.load(spacedHtml).text();
```

### 4. Company IDs masquerading as phone numbers

My first phone regex accepted any 8-to-13-digit run on a webpage. On European company footers, that picked up corporate registration IDs like `04788290` as valid phone leads.

Requiring either an explicit `tel:` link, a leading `+` country prefix, or formatted separator groups stopped ID false positives while still matching real numbers such as `+91-7008227337` and `+1 415 555 0199`:

```javascript
const PHONE_RE = /(?:\+\d{1,3}[\s.-]?\(?\d{1,5}\)?[\s.-]?\d{2,5}[\s.-]?\d{2,5}(?:[\s.-]?\d{1,4})?|\(?\d{3}\)?[\s.-]\d{3}[\s.-]\d{4})/g;
```

### 5. Local runs ignore Pay-Per-Event warnings and billing caps

During local runs where `.actor/pay_per_event.json` was not active on the platform side, calling `Actor.charge()` printed `WARN Ignored attempt to charge for an event - the Actor does not use the pay-per-event pricing`. That is harmless locally, and confirms the SDK call is wired correctly, but you should always verify one real run on Apify Console after switching pricing mode to `PAY_PER_EVENT` to confirm `chargeResult` behaves as expected.

[Screenshot placeholder: Apify Console Runs list showing clean $0.001 compute runs across builds — descriptive filename: `apify-console-runs-list-cost.png`, alt text: "Apify Console runs history table comparing failed schema run 0.0.1 against passing 0.0.2 and 0.0.3 builds"]

---

## Ethical scraping and target boundaries

Keeping crawls lightweight does not change your legal or ethical checklist:

* Fetch only public endpoints and pages that require no login.
* Identify your crawler honestly in the `User-Agent` header when building outreach or enrichment tools, keep concurrency bounded (`5` to `15`), and enforce strict timeouts so you never overwhelm small sites.
* Check `/robots.txt` policies for automated workflows and respect opt-out directives when crawling content beyond explicit user-supplied single URLs.

---

## Next steps and open source toolkit

You do not need a 500 MB headless browser container for every scraping job on Apify. For DNS and TLS audits, public ATS boards, XML sitemaps, RSS feeds, and HTML contact extraction, native Node.js `fetch` plus `cheerio` keeps memory low, speeds up execution, and leaves healthy Pay-Per-Event margins.

I also published companion [n8n workflow templates on GitHub](https://github.com/s2workspaceofficial/apify-b2b-ai-automation-toolkit) showing how to chain browserless Actors together in automated pipelines. If you want to test this pattern yourself:

1. Start from the worker coordinator and `.actor/dataset_schema.json` structure above.
2. Add your target-specific HTTP client or `cheerio` parser in a separate module with `node --test` unit coverage.
3. Push to Apify Cloud early with `apify push` so you catch AJV schema or output view issues before publishing.

---

## Frequently asked questions

### Does a browserless Actor still need proxies on Apify?

Usually no for DNS lookups, TLS checks, XML sitemaps, RSS feeds, and public ATS JSON APIs. However, if you scrape high-volume HTML sites behind strict CDN rate limits, you can route `fetch` requests through [Apify Proxy](https://docs.apify.com/platform/proxy) without switching back to Playwright.

### What if a target website loads all emails or jobs via client-side JavaScript?

Inspect the browser Network tab first. Many JavaScript apps still pull their content from a clean JSON endpoint or embed initial state inside a `<script id="__NEXT_DATA__">` tag in the HTML, both of which `fetch` and `cheerio` can read directly. If the site genuinely requires browser execution or interactive DOM clicks, switch that specific scraper to Crawlee's `PlaywrightCrawler`.

### Why use `node --test` instead of Jest or Vitest?

Node's built-in test runner (`node --test`) needs zero devDependencies. That keeps Docker image builds fast when you push updates to Apify Cloud.
