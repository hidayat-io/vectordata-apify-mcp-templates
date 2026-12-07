# VectorData Studio — Ready-to-Import n8n Workflow Templates

Plug-and-play automation workflows connecting **VectorData Studio** Apify Actors via the synchronous `run-sync-get-dataset-items` REST API with `={{ $env.APIFY_TOKEN }}` auth and built-in `maxTotalChargeUsd` budget protection.

## Available Templates (15 Workflows)

1. **`n8n-b2b-lead-enrichment-deliverability.json`**
   - **Chain:** Target URLs -> `website-tech-stack-contact-enricher` (`$0.005/domain`) -> `b2b-email-deliverability-auditor` (`$0.005/domain`) -> `IF deliverabilityScore >= 70 && emails.length >= 1`.
   - **Use Case:** Enrich prospect domains with tech stacks and public emails, verify SPF/DKIM/DMARC health before cold outbound, and route low-score domains to a deliverability agency pitch.

2. **`n8n-shopify-competitor-churn-alerts.json`**
   - **Chain:** Daily `08:00` Schedule -> `shopify-app-churn-radar` (`$0.004/review`) -> `IF recordType === "review" && churnSeverityScore >= 70` -> Slack Webhook Alert.
   - **Use Case:** Monitor 1–2 star competitor Shopify App reviews daily for pricing hikes, broken updates, and competitor switches (`competitorMentioned`).

3. **`n8n-saas-outage-slack-monitor.json`**
   - **Chain:** Every `15 minutes` -> `saas-status-outage-radar` (`$0.004/check`) -> `IF status === "ok" && isDegraded === true` -> Slack Webhook Alert.
   - **Use Case:** Alert your engineering/ops Slack channel immediately whenever `github`, `cloudflare`, `openai`, `anthropic`, `shopify`, `vercel`, or `supabase` degrade.

4. **`n8n-app-store-competitor-pain-alerts.json`**
   - **Chain:** Daily `09:00` Schedule -> `apple-app-store-reviews-scraper` (`$0.003/review`) -> `IF recordType === "review" && status === "ok" && painTags.length >= 1` -> Slack Webhook Alert.
   - **Use Case:** Monitor 1–2 star Apple App Store competitor reviews for `crashes`, `billing`, `login`, `slow`, `ads`, and `feature_request` signals.

5. **`n8n-google-news-ai-daily-digest.json`**
   - **Chain:** Daily `07:30` Schedule -> `google-news-rss-scraper` (`$0.002/article`) -> `IF recordType === "article" && status === "ok"` -> Format Top-10 Slack Digest -> Slack Webhook.
   - **Use Case:** Deliver a clean daily Google News briefing on AI, competitors, or target accounts without proxy or headless browser overhead.

6. **`n8n-shopify-competitor-price-monitor.json`**
   - **Chain:** Daily `06:00` Schedule -> `shopify-products-store-scraper` (`$0.001/product`) -> `IF status === "ok" && recordType === "product" && maxDiscountPercent >= 15` -> Slack Webhook Alert.
   - **Use Case:** Track competitor Shopify store markdowns, `compareAtPrice`, and in-stock variant counts automatically.

7. **`n8n-podcast-guest-outreach-leads.json`**
   - **Chain:** Niche Keywords -> `podcast-directory-lead-scraper` (`$0.005/podcast`) -> `IF status === "ok" && contactEmail !== ""` -> Push Verified Guest Leads to CRM.
   - **Use Case:** Discover active niche podcasts and verified host emails from live RSS feeds for PR guest pitching and B2B sponsorship outreach.

8. **`n8n-website-sitemap-to-rag-markdown.json`**
   - **Chain:** Weekly Schedule -> `website-to-llm-markdown-crawler` (`$0.002/page`, `discoverSitemap: true`) -> `IF status === "ok" && wordCount >= 50` -> Chunk Markdown -> Vector DB Upsert.
   - **Use Case:** Keep Qdrant, Pinecone, or pgvector RAG knowledge bases synced using SHA-256 `contentHash` change detection and token estimates.

9. **`n8n-youtube-competitor-upload-alerts.json`**
   - **Chain:** Every `6 hours` -> `youtube-channel-rss-monitor` (`$0.001/video`) -> `IF recordType === "video" && status === "ok"` -> Slack Webhook Alert.
   - **Use Case:** Track competitor and creator YouTube channels by `@handle` or `UC...` channel ID for new video launches, view/like counts, and publish timestamps without YouTube API key quotas.

10. **`n8n-sitemap-to-rag-sync-pipeline.json`**
    - **Chain:** Weekly Schedule -> `sitemap-url-extractor` (`$0.004/target`, `includeRegex: "/docs/|/blog/"`) -> Map Discovered `urls[].loc` -> `website-to-llm-markdown-crawler` (`$0.002/page`) -> Chunk Markdown with SHA-256 `contentHash` -> Vector DB Upsert.
    - **Use Case:** Two-stage enterprise RAG ingestion pipeline that expands nested `<sitemapindex>` feeds with regex filtering before converting updated pages into chunked LLM Markdown.

11. **`n8n-remote-jobs-daily-digest.json`**
    - **Chain:** Daily `08:30` Schedule -> `remote-jobs-aggregator-scraper` (`typescript`, `python`) -> `IF status === "ok"` -> Format Top-10 Jobs Digest -> Slack Webhook.
    - **Use Case:** Aggregate fresh remote engineering roles from Remotive and Arbeitnow into a daily team or community Slack digest.

12. **`n8n-github-repo-leads-enrichment.json`**
    - **Chain:** GitHub Search Queries -> `github-repo-lead-scraper` (`minStars: 50`) -> `IF homepageUrl startsWith "https://"` -> `website-contact-email-extractor` -> Push Enriched DevTools Leads to CRM.
    - **Use Case:** Discover fast-growing open-source projects with live product homepages and extract verified founder/company emails for developer-tools outreach.

13. **`n8n-sec-edgar-10k-filing-alerts.json`**
    - **Chain:** Daily `17:00` Schedule -> `sec-edgar-filings-scraper` (`AAPL`, `MSFT`, `NVDA`; `10-K`, `10-Q`) -> `IF status === "ok"` -> Slack Webhook Alert.
    - **Use Case:** Monitor public company 10-K and 10-Q SEC EDGAR filings with direct filing URLs and report periods.

14. **`n8n-arxiv-ai-research-digest.json`**
    - **Chain:** Daily `07:00` Schedule -> `arxiv-research-paper-scraper` (`$0.002/paper`, `cat:cs.AI`, `ti:LLM agent`) -> `IF status === "ok"` -> Format Top-10 Digest -> Slack Webhook.
    - **Use Case:** Deliver a daily AI research digest with direct abstract and PDF links straight to your engineering Slack channel.

15. **`n8n-wikipedia-rag-knowledge-sync.json`**
    - **Chain:** Weekly Schedule -> `wikipedia-rag-knowledge-scraper` (`$0.003/article`, `chunkSizeChars: 1200`) -> `IF status === "ok" && chunkCount >= 1` -> Flatten `chunks[]` with citation metadata -> Vector DB Upsert.
    - **Use Case:** Sync pre-chunked Wikipedia knowledge articles with page IDs, categories, and canonical URLs into Qdrant, Pinecone, or pgvector.

## Quick Import & Setup Guide

1. **Open n8n** -> click **Add workflow** -> top-right menu (`...`) -> **Import from File** and select any `.json` file in `templates/`.
2. **Set Environment Variables** in your n8n instance (Settings -> Variables or `.env`):
   - `APIFY_TOKEN`: Your Apify API token from [Apify Console Integrations](https://console.apify.com/settings/integrations).
   - `SLACK_WEBHOOK_URL`: Incoming Slack Webhook URL (required for Slack alert & digest workflows).
3. **Customize Targets & Budget Caps:**
   - Adjust `maxTotalChargeUsd` in the HTTP Request URL query string to hard-cap spend per execution.
   - Update target domains, App IDs, YouTube channels, search queries, or Shopify stores in the JSON body node.
4. **Test & Activate:** Run **Test workflow** once to confirm dataset output, then toggle the workflow **Active**.
