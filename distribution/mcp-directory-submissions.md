# VectorData Studio — MCP Directory & AI Agent Submission Kit

Use this copy-paste kit to submit **VectorData Studio** (`https://apify.com/vectordata-studio`) and its **30-Actor Pay-Per-Event Suite** (**20 LIVE Dec 4–7** + **Wave-4 #21–#25 launching Dec 8** + **Wave-5 #26–#30 launching Dec 9** -> **30 total**) to **Smithery**, **Glama**, **mcp.so**, **PulseMCP**, and **Claude / Cursor** configs.

---

## Directory Listing Profile (Smithery / Glama / mcp.so)

- **Publisher / Organization:** `VectorData Studio`
- **Publisher URL:** `https://apify.com/vectordata-studio`
- **Server / Endpoint Type:** Remote Hosted MCP (`https://mcp.apify.com`) via Apify Actors MCP Server (`@apify/actors-mcp-server`)
- **Tagline (<=80 chars):** `30 zero-browser B2B, SEO/GEO, Finance & RAG data tools via Apify MCP`
- **Short Summary:**
  VectorData Studio provides 30 deterministic, HTTP-only Apify Actors exposed over Apify's hosted Model Context Protocol (`https://mcp.apify.com`) — 20 LIVE across Dec 4–7, 5 Wave-4 launching Dec 8, and 5 Wave-5 launching Dec 9. Built without headless browsers (`~0.0005 CU` compute footprint), every tool enforces strict input validation, zero-charge-on-error guarantees, and `maxTotalChargeUsd` budget caps.
- **Categories / Tags:** `mcp`, `apify`, `b2b-enrichment`, `seo`, `geo`, `ecommerce`, `rag`, `markdown`, `pdf`, `youtube`, `deliverability`, `competitor-intelligence`, `arxiv`, `sec-edgar`, `github`, `remote-jobs`, `y-combinator`, `product-hunt`, `rdap`, `wayback-machine`, `pubmed`

---

## Complete 30-Actor MCP Catalog & Pay-Per-Event Pricing

| # | Actor Slug | Status / Wave | Primary Use Case | PPE Event(s) & USD Rate |
| :---: | :--- | :---: | :--- | :--- |
| 1 | `vectordata-studio/shopify-app-churn-radar` | LIVE | Shopify App Store reviews, churn tags & competitor switches | `app-profile` (**$0.01**), `review-analyzed` (**$0.004**) |
| 2 | `vectordata-studio/ecom-ai-shopping-auditor` | LIVE | E-commerce AI bot access (`GPTBot`), `llms.txt` & Product JSON-LD audit | `store-audited` (**$0.008**) |
| 3 | `vectordata-studio/b2b-email-deliverability-auditor` | LIVE | Pure-DNS MX, RFC 7208 SPF, DKIM, DMARC & spoofing risk audit | `domain-audited` (**$0.005**) |
| 4 | `vectordata-studio/ats-tech-hiring-radar` | LIVE | Greenhouse, Lever & Ashby job postings + 35+ tech stack signals | `job-extracted` (**$0.0015**) |
| 5 | `vectordata-studio/wp-plugin-churn-radar` | LIVE | WordPress.org plugin installs, abandoned-risk & review churn tags | `plugin-profile` (**$0.005**), `review-analyzed` (**$0.003**) |
| 6 | `vectordata-studio/hn-buying-intent-radar` | LIVE | Hacker News Algolia buying-intent & willingness-to-pay signal radar | `signal-extracted` (**$0.002**) |
| 7 | `vectordata-studio/oss-package-risk-auditor` | LIVE | npm & PyPI Google OSV CVE, copyleft license & staleness auditor | `package-audited` (**$0.003**) |
| 8 | `vectordata-studio/saas-status-outage-radar` | LIVE | Live uptime & 30d incident reliability across 20 SaaS presets | `status-checked` (**$0.004**) |
| 9 | `vectordata-studio/website-tech-stack-contact-enricher` | LIVE | 30+ tech signatures, public emails, phones, socials & hiring flags | `domain-enriched` (**$0.005**) |
| 10 | `vectordata-studio/website-seo-geo-metadata-auditor` | LIVE | Technical SEO + AI search (GEO) readiness scoring (`0–100`) | `page-audited` (**$0.004**) |
| 11 | `vectordata-studio/apple-app-store-reviews-scraper` | LIVE | iOS App Store profiles & reviews with deterministic pain tags | `app-profile` (**$0.01**), `review-extracted` (**$0.003**) |
| 12 | `vectordata-studio/google-news-rss-scraper` | LIVE | Google News search RSS + custom RSS/Atom feed extraction | `article-extracted` (**$0.002**) |
| 13 | `vectordata-studio/shopify-products-store-scraper` | LIVE | Shopify `/products.json` catalog, variant prices, discounts & stock | `product-extracted` (**$0.001**) |
| 14 | `vectordata-studio/podcast-directory-lead-scraper` | LIVE | Active podcast discovery + live RSS XML host email extraction | `podcast-extracted` (**$0.005**) |
| 15 | `vectordata-studio/website-to-llm-markdown-crawler` | LIVE | Clean HTML/sitemap to RAG Markdown with tokens & SHA-256 hash | `page-converted` (**$0.002**) |
| 16 | `vectordata-studio/pdf-text-markdown-extractor` | LIVE | Serverless PDF to clean RAG Markdown, metadata & SHA-256 hash | `pdf-extracted` (**$0.005**) |
| 17 | `vectordata-studio/google-play-app-scraper` | LIVE | Google Play Android app profiles & reviews with pain tags | `app-profile` (**$0.005**), `review-extracted` (**$0.001**) |
| 18 | `vectordata-studio/website-contact-email-extractor` | LIVE | Department-bucketed B2B emails (`sales`/`support`/`press`/`hr`), phones & socials | `domain-extracted` (**$0.004**) |
| 19 | `vectordata-studio/youtube-channel-rss-monitor` | LIVE | YouTube `@handle`/`UC...` Atom RSS monitor with views, likes & thumbnails | `channel-checked` (**$0.004**), `video-extracted` (**$0.001**) |
| 20 | `vectordata-studio/sitemap-url-extractor` | LIVE | Recursive `robots.txt` + `<sitemapindex>` URL extractor with regex filters | `sitemap-extracted` (**$0.004**) |
| 21 | `vectordata-studio/remote-jobs-aggregator-scraper` | Dec 8 | Deduplicated remote engineering, SaaS & AI jobs from Remotive + Arbeitnow APIs | `job-extracted` (**$0.001**) |
| 22 | `vectordata-studio/github-repo-lead-scraper` | Dec 8 | GitHub Search API repository & developer lead extraction with stars, topics & license | `repo-extracted` (**$0.002**) |
| 23 | `vectordata-studio/sec-edgar-filings-scraper` | Dec 8 | Official SEC EDGAR `10-K`/`10-Q`/`8-K` corporate filings & CIK lookup | `filing-extracted` (**$0.003**) |
| 24 | `vectordata-studio/arxiv-research-paper-scraper` | Dec 8 | Official arXiv Atom API paper abstracts, authors, categories & direct PDF URLs | `paper-extracted` (**$0.002**) |
| 25 | `vectordata-studio/wikipedia-rag-knowledge-scraper` | Dec 8 | Clean multilingual Wikipedia extracts chunked for LLM RAG pipelines | `article-extracted` (**$0.003**) |
| 26 | `vectordata-studio/y-combinator-companies-scraper` | Dec 9 | Y Combinator companies filtered by keyword, batch (`W24`) & hiring flags | `company-extracted` (**$0.001**) |
| 27 | `vectordata-studio/product-hunt-launches-scraper` | Dec 9 | Product Hunt daily launches & maker Atom feed with keyword filtering | `launch-extracted` (**$0.002**) |
| 28 | `vectordata-studio/domain-whois-rdap-ssl-auditor` | Dec 9 | ICANN RDAP registrar/expiry, Cloudflare DNS & live TLS/SSL certificate audit | `domain-audited` (**$0.004**) |
| 29 | `vectordata-studio/wayback-machine-archive-scraper` | Dec 9 | Internet Archive Wayback Machine CDX historical snapshots & timestamps | `snapshot-extracted` (**$0.001**) |
| 30 | `vectordata-studio/pubmed-biomedical-papers-scraper` | Dec 9 | NCBI PubMed E-Utilities biomedical papers, PMIDs, DOIs & authors | `article-extracted` (**$0.002**) |

---

## Ready-to-Paste Client Configs

### 1. Claude Desktop / Cursor (`mcp.json` — Full 30-Actor Suite)

```json
{
  "mcpServers": {
    "vectordata-studio-suite": {
      "url": "https://mcp.apify.com/?actors=vectordata-studio/shopify-app-churn-radar,vectordata-studio/ecom-ai-shopping-auditor,vectordata-studio/b2b-email-deliverability-auditor,vectordata-studio/ats-tech-hiring-radar,vectordata-studio/wp-plugin-churn-radar,vectordata-studio/hn-buying-intent-radar,vectordata-studio/oss-package-risk-auditor,vectordata-studio/saas-status-outage-radar,vectordata-studio/website-tech-stack-contact-enricher,vectordata-studio/website-seo-geo-metadata-auditor,vectordata-studio/apple-app-store-reviews-scraper,vectordata-studio/google-news-rss-scraper,vectordata-studio/shopify-products-store-scraper,vectordata-studio/podcast-directory-lead-scraper,vectordata-studio/website-to-llm-markdown-crawler,vectordata-studio/pdf-text-markdown-extractor,vectordata-studio/google-play-app-scraper,vectordata-studio/website-contact-email-extractor,vectordata-studio/youtube-channel-rss-monitor,vectordata-studio/sitemap-url-extractor,vectordata-studio/remote-jobs-aggregator-scraper,vectordata-studio/github-repo-lead-scraper,vectordata-studio/sec-edgar-filings-scraper,vectordata-studio/arxiv-research-paper-scraper,vectordata-studio/wikipedia-rag-knowledge-scraper,vectordata-studio/y-combinator-companies-scraper,vectordata-studio/product-hunt-launches-scraper,vectordata-studio/domain-whois-rdap-ssl-auditor,vectordata-studio/wayback-machine-archive-scraper,vectordata-studio/pubmed-biomedical-papers-scraper",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### 2. Local Stdio MCP (`npx @apify/actors-mcp-server`)

```json
{
  "mcpServers": {
    "vectordata-studio-local": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "vectordata-studio/website-to-llm-markdown-crawler,vectordata-studio/pdf-text-markdown-extractor,vectordata-studio/sitemap-url-extractor,vectordata-studio/google-news-rss-scraper,vectordata-studio/b2b-email-deliverability-auditor,vectordata-studio/website-contact-email-extractor"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### 3. Curated Bundle Configs for Directory Submissions

- **B2B Outbound & RevOps Bundle (`actors=...`):**
  `vectordata-studio/website-tech-stack-contact-enricher,vectordata-studio/website-contact-email-extractor,vectordata-studio/b2b-email-deliverability-auditor,vectordata-studio/ats-tech-hiring-radar,vectordata-studio/podcast-directory-lead-scraper`
- **E-Commerce & Mobile App Intelligence Bundle (`actors=...`):**
  `vectordata-studio/shopify-products-store-scraper,vectordata-studio/shopify-app-churn-radar,vectordata-studio/ecom-ai-shopping-auditor,vectordata-studio/apple-app-store-reviews-scraper,vectordata-studio/google-play-app-scraper`
- **RAG, Docs, Video & DevOps Agent Bundle (`actors=...`):**
  `vectordata-studio/sitemap-url-extractor,vectordata-studio/website-to-llm-markdown-crawler,vectordata-studio/pdf-text-markdown-extractor,vectordata-studio/google-news-rss-scraper,vectordata-studio/youtube-channel-rss-monitor,vectordata-studio/oss-package-risk-auditor,vectordata-studio/saas-status-outage-radar`
