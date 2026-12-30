# Apify B2B & AI Automation Toolkit (n8n, Clay, Make & MCP)

A lightweight, **zero-proxy** suite of Apify Actors and ready-to-import **n8n workflow templates** built for B2B outbound teams, growth engineers, RAG pipelines, and AI agents.

---

## Included Apify Actors

| # | Tool | Best For | Apify Store |
|---|---|---|---|
| 1 | **Website Email, DMARC & Tech Stack Enricher** | Google Maps / Apollo URLs → emails, MX/SPF/DMARC, pixels & cold-email hooks | [Open on Apify](https://apify.com/s2.workspace.official/free-website-email-dmarc-tech-stack-scraper) |
| 2 | **ATS Jobs & Hiring Signal Scraper** | Live jobs & hiring triggers from Greenhouse, Lever, Ashby & SmartRecruiters | [Open on Apify](https://apify.com/s2.workspace.official/ats-hiring-signal-scraper) |
| 3 | **Fast AI Markdown, Sitemap & JSON-LD Crawler** | Browserless docs/sitemap extraction to clean LLM Markdown + SHA-256 hashes | [Open on Apify](https://apify.com/s2.workspace.official/ai-markdown-sitemap-crawler) |
| 4 | **Bulk Email Hygiene, Disposable & MX Verifier** | Clean email lists (typos, burner domains, role inboxes, live MX/SPF/DMARC) | [Open on Apify](https://apify.com/s2.workspace.official/email-hygiene-mx-verifier) |
| 5 | **RSS, Atom & Blog News Monitor + AI Markdown** | Scheduled blog/news monitoring with keyword filters & full-article Markdown | [Open on Apify](https://apify.com/s2.workspace.official/rss-atom-blog-news-scraper) |

---

## Ready-to-Import n8n Workflows

Import any `.json` file from [`n8n-workflows/`](./n8n-workflows/) into **n8n → Workflows → Import from File** and replace `YOUR_APIFY_API_TOKEN` with your Apify token:

1. [`01-b2b-domain-enricher.json`](./n8n-workflows/01-b2b-domain-enricher.json) - Enrich website URLs with verified emails, MX/DMARC, tech stack & `salesPitchSummary`.
2. [`02-ats-hiring-signals.json`](./n8n-workflows/02-ats-hiring-signals.json) - Pull live open roles & `companyDomain` from Greenhouse, Lever, Ashby & SmartRecruiters.
3. [`03-sitemap-to-rag-markdown.json`](./n8n-workflows/03-sitemap-to-rag-markdown.json) - Crawl docs/sitemaps to clean Markdown + `contentHash` without Chromium overhead.
4. [`04-email-hygiene-verifier.json`](./n8n-workflows/04-email-hygiene-verifier.json) - Verify emails for syntax typos, disposable domains, role accounts & live MX records.
5. [`05-rss-news-ai-digest.json`](./n8n-workflows/05-rss-news-ai-digest.json) - Monitor RSS/Atom/blogs on schedule with keyword filtering and full Markdown.
6. [`06-chained-hiring-to-enriched-leads.json`](./n8n-workflows/06-chained-hiring-to-enriched-leads.json) - Full 3-stage outbound pipeline (ATS Hiring Signals -> Domain Enricher -> Email Hygiene Verifier).

## Ready-to-Publish Articles & Showcase
* [`articles/01-devto-n8n-b2b-enrichment-guide.md`](./articles/01-devto-n8n-b2b-enrichment-guide.md)
* [`articles/02-write-for-apify-pitch-and-outline.md`](./articles/02-write-for-apify-pitch-and-outline.md)
* [`articles/02-write-for-apify-full-article.md`](./articles/02-write-for-apify-full-article.md)

---

## Chained Outbound Pipeline (Zero Proxies)
1. **Find Hiring Companies:** Run `ats-hiring-signal-scraper` filtered by keywords (e.g. `"DevOps"`, `"AI"`).
2. **Enrich Domains:** Pipe `companyDomain` into `free-website-email-dmarc-tech-stack-scraper` to get inboxes, tech stack & outreach hooks.
3. **Protect Sender Reputation:** Pass extracted `emails` into `email-hygiene-mx-verifier` before sending.

---

## Connect with Claude / ChatGPT / Cursor (MCP)
All 5 Actors work directly through Apify's hosted MCP server (`https://mcp.apify.com`).
