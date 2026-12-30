# Discord `#apify-writers` Pitch (Human Voice)

> **Important timing note (checked Dec 30, 2026):**
> Apify's official guide (`https://apify.notion.site/apify-content-program`) currently shows: *"Applications are paused. Thanks to everyone who contributed to the Apify Content Program! We're taking a short break and will be back with updates in Q1 2027."*
> Wait for Kevin Lewis to announce the January / Q1 2027 Call for Papers topic list before dropping a formal submission, OR paste Option A below in `#apify-writers` if you want to test interest early.

---

## Option A: Natural, Non-AI Discord Message (Paste When Reopened or as Early Feelers)

```text
Hey team, saw the pause note until Q1 2027, so just dropping an early idea for when the next Call for Papers opens.

I'd like to write a step-by-step Node 22 walkthrough on skipping Playwright for lightweight B2B Actors using native `fetch`, `node:dns/promises`, `node:tls`, and `cheerio` so runs stay around $0.001 compute. It covers the real issues I hit moving from local runs to Apify Cloud: strict AJV rejecting `null` values in `dataset_schema.json`, `format=json` breaking `output_schema.json` views, and stopping parallel PPE workers cleanly on `eventChargeLimitReached`.

Recent Dev.to article as a writing sample: https://dev.to/sammy254/how-to-build-a-zero-proxy-b2b-lead-enrichment-pipeline-in-n8n-dmarc-tech-stack-verified-emails-30n7

Happy to wait for the January topic list and adjust the angle to match.
```

---

## Why This Version Works (And What We Removed)

1. **No AI structure or em-dashes:** Removed numbered pitch walls (`1) ... 2) ...`) and formal corporate phrasing (`"We built..."`, `"Saw the pinned update..."`).
2. **Matches Apify's Notion guide:** Focuses on real debugging mistakes and concrete tradeoffs instead of promoting 5 Store listings.
3. **Real writing proof without duplicating content:** Links your live Dev.to n8n post as a writing sample while keeping the proposed Apify blog post 100% original (focused on Node 22 Actor engineering, schemas, DNS/TLS, and PPE concurrency rather than n8n).
4. **Full draft ready:** Updated `articles/02-write-for-apify-full-article.md` to follow Apify's sentence-case heading rules, singular first-person `"I"` voice, prerequisites section, internal Apify docs links, and ~1,900-word depth. Do **not** publish that draft on Dev.to or anywhere else before submitting, because Apify only pays `$500` for original unpublished articles.
