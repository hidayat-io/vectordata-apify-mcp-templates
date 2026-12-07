# VectorData Studio — n8n.io Creator Hub Submission Kit

Ready-to-paste submission copy for all **10 importable n8n workflows** in `templates/*.json`, published by **VectorData Studio** (`https://apify.com/vectordata-studio` — 15 LIVE Dec 4–6 + Wave-3 #16–#20 launching Dec 7 -> 20 total).

---

## 1. B2B Website Tech Stack Enrichment + Email Deliverability Filter
- **Template File:** `templates/n8n-b2b-lead-enrichment-deliverability.json`
- **SEO Title:** `Enrich B2B Domains & Filter by SPF/DKIM/DMARC Deliverability`
- **Categories / Tags:** `Lead Generation`, `Sales`, `Apify`, `Email Deliverability`, `CRM`
- **Summary:**
  Automatically enrich prospect company domains with 30+ tech stack signatures and public contact emails using `vectordata-studio/website-tech-stack-contact-enricher` ($0.005/domain), then audit every valid domain's SPF, DKIM, and DMARC authentication via `vectordata-studio/b2b-email-deliverability-auditor` ($0.005/domain). Branches leads into "Outbound CRM Ready" (`deliverabilityScore >= 70 && emails.length >= 1`) or "Deliverability Agency Pitch".
- **Setup Instructions:**
  1. Import `n8n-b2b-lead-enrichment-deliverability.json`.
  2. Set `APIFY_TOKEN` in n8n Environment Variables.
  3. Edit the **Set Prospect URLs** node with your target company URLs and attach your CRM/Smartlead node to the true branch.

---

## 2. Daily Shopify App Competitor Churn Alerts to Slack
- **Template File:** `templates/n8n-shopify-competitor-churn-alerts.json`
- **SEO Title:** `Daily Shopify App Store 1-2 Star Churn & Competitor Alerts`
- **Categories / Tags:** `E-commerce`, `Shopify`, `Competitive Intelligence`, `Slack`, `Apify`
- **Summary:**
  Runs daily at 08:00 to extract newest 1–2 star reviews for competing Shopify apps via `vectordata-studio/shopify-app-churn-radar` ($0.004/review). Filters for high-severity churn (`churnSeverityScore >= 70`) and posts pain tags, competitor switch mentions, and merchant quotes straight to Slack.
- **Setup Instructions:**
  1. Import `n8n-shopify-competitor-churn-alerts.json`.
  2. Set `APIFY_TOKEN` and `SLACK_WEBHOOK_URL` in n8n Environment Variables.
  3. Replace `appSlugsOrUrls` in the HTTP Request body with your target Shopify App slugs.

---

## 3. 15-Minute SaaS Outage & Dependency Slack Monitor
- **Template File:** `templates/n8n-saas-outage-slack-monitor.json`
- **SEO Title:** `Monitor GitHub, OpenAI, Cloudflare & Stripe Outages in Slack`
- **Categories / Tags:** `DevOps`, `IT Ops`, `Monitoring`, `Slack`, `Apify`
- **Summary:**
  Polls `github`, `cloudflare`, `openai`, `anthropic`, `shopify`, `vercel`, and `supabase` status pages every 15 minutes via `vectordata-studio/saas-status-outage-radar` ($0.004/check). Whenever `isDegraded === true`, posts an instant Slack incident alert with degraded components and reliability score.
- **Setup Instructions:**
  1. Import `n8n-saas-outage-slack-monitor.json`.
  2. Set `APIFY_TOKEN` and `SLACK_WEBHOOK_URL` in n8n Environment Variables.
  3. Customize the `services` array using any of the 20 built-in presets or custom Statuspage.io URLs.

---

## 4. Daily Apple App Store Competitor Pain Alerts
- **Template File:** `templates/n8n-app-store-competitor-pain-alerts.json`
- **SEO Title:** `Track iOS App Store 1-2 Star Crash & Billing Reviews in Slack`
- **Categories / Tags:** `Mobile Apps`, `Product`, `Customer Support`, `Slack`, `Apify`
- **Summary:**
  Pulls daily 1–2 star reviews from Apple's official iTunes RSS feed via `vectordata-studio/apple-app-store-reviews-scraper` ($0.003/review), filters reviews tagged with deterministic pain categories (`crashes`, `billing`, `login`, `slow`, `ads`, `feature_request`), and notifies your product channel on Slack.
- **Setup Instructions:**
  1. Import `n8n-app-store-competitor-pain-alerts.json`.
  2. Set `APIFY_TOKEN` and `SLACK_WEBHOOK_URL` in n8n Environment Variables.
  3. Update `appIdsOrUrls` with your iOS App IDs or App Store URLs.

---

## 5. Daily Google News AI & Competitor Briefing Digest
- **Template File:** `templates/n8n-google-news-ai-daily-digest.json`
- **SEO Title:** `Send a Daily Google News AI & Competitor Digest to Slack`
- **Categories / Tags:** `Marketing`, `News`, `AI`, `Slack`, `Apify`
- **Summary:**
  Fetches structured Google News RSS articles via `vectordata-studio/google-news-rss-scraper` ($0.002/article) every morning at 07:30, formats the top 10 deduplicated stories with source attribution into a single Slack message, and delivers an instant morning briefing.
- **Setup Instructions:**
  1. Import `n8n-google-news-ai-daily-digest.json`.
  2. Set `APIFY_TOKEN` and `SLACK_WEBHOOK_URL` in n8n Environment Variables.
  3. Adjust `queries`, `language`, and `country` in the HTTP Request JSON body.

---

## 6. Daily Shopify Store Price & Discount Monitor
- **Template File:** `templates/n8n-shopify-competitor-price-monitor.json`
- **SEO Title:** `Monitor Competitor Shopify Store Discounts & Stock Drops`
- **Categories / Tags:** `E-commerce`, `Shopify`, `Pricing Intelligence`, `Slack`, `Apify`
- **Summary:**
  Scrapes live Shopify `/products.json` catalogs daily via `vectordata-studio/shopify-products-store-scraper` ($0.001/product), filters in-stock products with `maxDiscountPercent >= 15`, and alerts Slack with min/max variant prices, compare-at prices, and stock counts.
- **Setup Instructions:**
  1. Import `n8n-shopify-competitor-price-monitor.json`.
  2. Set `APIFY_TOKEN` and `SLACK_WEBHOOK_URL` in n8n Environment Variables.
  3. Update `storeUrls` with competitor Shopify domains and adjust the discount threshold in the IF node.

---

## 7. Podcast Guest Outreach & Sponsorship Lead Pipeline
- **Template File:** `templates/n8n-podcast-guest-outreach-leads.json`
- **SEO Title:** `Find Niche Podcasts & Verified Host Emails from Live RSS`
- **Categories / Tags:** `Marketing`, `PR`, `Lead Generation`, `Podcasts`, `Apify`
- **Summary:**
  Searches active podcasts by niche keywords and parses live RSS XML feeds via `vectordata-studio/podcast-directory-lead-scraper` ($0.005/podcast) to extract verified host contact emails, website URLs, and latest episode dates. Filters rows with valid `contactEmail` ready for PR/sponsorship outreach.
- **Setup Instructions:**
  1. Import `n8n-podcast-guest-outreach-leads.json`.
  2. Set `APIFY_TOKEN` in n8n Environment Variables.
  3. Edit `searchTerms` in **Set Niche Keywords** and connect the true branch to HubSpot, Google Sheets, or Smartlead.

---

## 8. Weekly Website Sitemap to RAG Markdown Pipeline
- **Template File:** `templates/n8n-website-sitemap-to-rag-markdown.json`
- **SEO Title:** `Crawl Website Sitemaps to Clean LLM Markdown for Vector DBs`
- **Categories / Tags:** `AI`, `RAG`, `Knowledge Base`, `Vector Database`, `Apify`
- **Summary:**
  Automatically discovers same-origin URLs from `/sitemap.xml` via `vectordata-studio/website-to-llm-markdown-crawler` ($0.002/page), strips boilerplate navigation/cookie banners, computes SHA-256 `contentHash` and token estimates, chunks Markdown into 1,500-character segments, and prepares payloads for Qdrant, Pinecone, or pgvector upsert.
- **Setup Instructions:**
  1. Import `n8n-website-sitemap-to-rag-markdown.json`.
  2. Set `APIFY_TOKEN` in n8n Environment Variables.
  3. Replace `startUrls` with your documentation or knowledge-base URL and connect your vector store upsert node.


---

## 9. YouTube Competitor & Creator Upload Alerts to Slack
- **Template File:** `templates/n8n-youtube-competitor-upload-alerts.json`
- **SEO Title:** `Track Competitor YouTube Uploads via RSS Without API Quotas`
- **Categories / Tags:** `Marketing`, `YouTube`, `Competitive Intelligence`, `Slack`, `Apify`
- **Summary:**
  Polls competitor or creator YouTube channels every 6 hours via `vectordata-studio/youtube-channel-rss-monitor` ($0.004/channel, $0.001/video) using `@handles` or `UC...` channel IDs. Filters `recordType === "video"` and posts video headline, views/likes, publish date, and link straight to Slack without Google Data API quota limits.
- **Setup Instructions:**
  1. Import `n8n-youtube-competitor-upload-alerts.json`.
  2. Set `APIFY_TOKEN` and `SLACK_WEBHOOK_URL` in n8n Environment Variables.
  3. Update the `channels` array with your target `@handles` or `UC...` channel IDs.

---

## 10. Two-Stage Sitemap Extractor to RAG Markdown Sync Pipeline
- **Template File:** `templates/n8n-sitemap-to-rag-sync-pipeline.json`
- **SEO Title:** `Extract Filtered Sitemap URLs & Sync Clean RAG Markdown`
- **Categories / Tags:** `AI`, `RAG`, `Knowledge Base`, `Vector Database`, `Apify`
- **Summary:**
  Chains `vectordata-studio/sitemap-url-extractor` ($0.004/target) into `vectordata-studio/website-to-llm-markdown-crawler` ($0.002/page) weekly. Expands `<sitemapindex>` trees with `includeRegex` filtering (`/docs/|/blog/`), crawls discovered URLs to clean LLM Markdown, and chunks output with SHA-256 `contentHash` and `estimatedTokens` ready for Qdrant, Pinecone, or pgvector upsert.
- **Setup Instructions:**
  1. Import `n8n-sitemap-to-rag-sync-pipeline.json`.
  2. Set `APIFY_TOKEN` in n8n Environment Variables.
  3. Replace `targets` and `includeRegex` in **Extract Sitemap URLs (Actor #20)** and connect your vector store upsert node.
