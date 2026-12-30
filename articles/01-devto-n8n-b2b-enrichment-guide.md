---
title: How to Build a Zero-Proxy B2B Lead Enrichment Pipeline in n8n (DMARC, Tech Stack & Verified Emails)
published: false
description: Turn raw company domains or active ATS job boards into clean contacts, MX/DMARC audits, tech stacks, and cold-email outreach hooks in n8n—without burning browser or proxy credits.
tags: n8n, automation, apify, webscraping
---

Most B2B lead-enrichment pipelines burn money for two reasons:
1. They spin up headless browsers (Playwright/Puppeteer) just to read a `/contact` page and detect a few scripts.
2. They skip **email hygiene and DNS checks** (`MX`, `SPF`, `DMARC`), causing cold emails to bounce or land in spam.

Here is a fast, **browserless, proxy-free** 3-step pipeline you can run inside **n8n** in under 2 minutes.

---

## Architecture: 3 Lightweight Stages

1. **Stage 1 — Live Hiring Intent (`Greenhouse`, `Lever`, `Ashby`, `SmartRecruiters`):**
   Pull open roles filtered by keywords (`"Engineer"`, `"AI"`, `"DevOps"`) using public JSON ATS endpoints instead of scraping fragile HTML job boards.
2. **Stage 2 — Domain Enrichment & "Sales Hook" Audit:**
   Crawl the homepage + `/contact` / `/about` pages over plain HTTP, inspect `MX` / `SPF` / `DMARC` / TLS expiry via DNS, detect CMS + ad pixels (`Shopify`, `GA4`, `Meta Pixel`, `Stripe`), check `/llms.txt`, and auto-generate a `salesPitchSummary` column (e.g., `Missing DMARC record | No Meta Pixel installed`).
3. **Stage 3 — Email Hygiene & Disposable/Typo Filtering:**
   Deduplicate extracted emails, flag `gmial.com`/`outlok.com` typos, strip disposable burner domains, separate role accounts (`info@`, `sales@`), and score `0–100`.

---

## Ready-to-Import n8n JSON Workflow

You can grab the complete chained n8n workflow JSON (and individual workflows) from GitHub:
- **GitHub Repository:** https://github.com/s2workspaceofficial/apify-b2b-ai-automation-toolkit
- **Chained Workflow File:** `n8n-workflows/06-chained-hiring-to-enriched-leads.json`

### Step 1: Call the ATS Hiring Signal Scraper
```bash
curl -X POST "https://api.apify.com/v2/acts/s2.workspace.official~ats-hiring-signal-scraper/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "companies": ["https://boards.greenhouse.io/stripe", "https://jobs.ashbyhq.com/linear"],
    "keywords": ["Engineer", "AI"],
    "maxJobsPerCompany": 10
  }'
```

### Step 2: Enrich Extracted Domains (Contacts + MX/DMARC + Tech Stack)
```bash
curl -X POST "https://api.apify.com/v2/acts/s2.workspace.official~free-website-email-dmarc-tech-stack-scraper/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "domains": ["stripe.com", "linear.app"],
    "maxPagesPerDomain": 4,
    "checkDnsAndSsl": true,
    "checkAiReadiness": true
  }'
```

### Step 3: Clean & Score Extracted Emails Before Sending
```bash
curl -X POST "https://api.apify.com/v2/acts/s2.workspace.official~email-hygiene-mx-verifier/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "emails": ["sales@example.com", "john@gmial.com", "temp@mailinator.com"],
    "checkDns": true
  }'
```

---

## Tools Used (All Browserless & Proxy-Free)
- [ATS Jobs & Hiring Signal Scraper](https://apify.com/s2.workspace.official/ats-hiring-signal-scraper)
- [Website Email, DMARC & Tech Stack Scraper](https://apify.com/s2.workspace.official/free-website-email-dmarc-tech-stack-scraper)
- [Bulk Email Hygiene, Disposable & MX Verifier](https://apify.com/s2.workspace.official/email-hygiene-mx-verifier)

If you try the workflow in n8n or want extra fields added (e.g., additional ATS boards or tech signatures), drop a comment below!
