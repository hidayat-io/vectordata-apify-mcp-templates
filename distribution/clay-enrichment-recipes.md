# VectorData Studio — Clay HTTP API Enrichment Recipes

Plug-and-play **Clay HTTP API** enrichment recipes using **VectorData Studio** (`https://apify.com/vectordata-studio`) synchronous Apify Actor endpoints. All endpoints enforce zero charge on invalid/unreachable inputs and support `maxTotalChargeUsd` budget caps.

> **Clay Setup Pattern:** Add an **HTTP API** enrichment column -> Method: `POST` -> Paste the Endpoint URL -> Header `Content-Type: application/json` -> Paste the Body template -> Map output fields from the returned JSON array (`[0].fieldName`).

---

## Recipe 1: Website Tech Stack, Contacts & Hiring Signals (`Actor #9`)
- **Actor:** `vectordata-studio/website-tech-stack-contact-enricher`
- **Pricing:** `$0.005` per `domain-enriched` ($0 on unreachable domains)
- **Clay Endpoint URL:**
  `https://api.apify.com/v2/acts/vectordata-studio~website-tech-stack-contact-enricher/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&maxTotalChargeUsd=1.0`
- **Clay Request Body:**
  ```json
  {
    "urls": ["{{Company Domain}}"],
    "checkContactPage": true,
    "maxConcurrency": 1,
    "timeoutSecs": 15
  }
  ```
- **Recommended Clay Output Column Mappings:**
  - `Status` -> `[0].status`
  - `Tech Stack (All)` -> `[0].techStack.all`
  - `Public Emails` -> `[0].emails`
  - `Public Phones` -> `[0].phones`
  - `LinkedIn URL` -> `[0].socialLinks.linkedin`
  - `Is Hiring` -> `[0].isHiring`
  - `Has Pricing Page` -> `[0].hasPricingPage`
  - `Company Summary` -> `[0].companySummary`

---

## Recipe 2: B2B Email Deliverability, SPF, DKIM & DMARC Audit (`Actor #3`)
- **Actor:** `vectordata-studio/b2b-email-deliverability-auditor`
- **Pricing:** `$0.005` per `domain-audited` ($0 on malformed/NXDOMAIN domains)
- **Clay Endpoint URL:**
  `https://api.apify.com/v2/acts/vectordata-studio~b2b-email-deliverability-auditor/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&maxTotalChargeUsd=1.0`
- **Clay Request Body:**
  ```json
  {
    "domains": ["{{Company Domain}}"],
    "maxConcurrency": 1
  }
  ```
- **Recommended Clay Output Column Mappings:**
  - `Email Provider` -> `[0].emailProvider`
  - `Deliverability Score` -> `[0].deliverabilityScore`
  - `Spoofing Risk` -> `[0].spoofingRisk`
  - `DMARC Policy` -> `[0].dmarcPolicy`
  - `SPF Lookup Count` -> `[0].spfLookupCount`
  - `DKIM Selectors` -> `[0].dkimSelectorsFound`
  - `Deliverability Issues` -> `[0].issues`
  - `Agency Outreach Hook` -> `[0].outreachHook`

---

## Recipe 3: ATS Live Jobs & Tech Stack Buying Signals (`Actor #4`)
- **Actor:** `vectordata-studio/ats-tech-hiring-radar`
- **Pricing:** `$0.0015` per `job-extracted` (`company_hiring_summary` record included free)
- **Clay Endpoint URL:**
  `https://api.apify.com/v2/acts/vectordata-studio~ats-tech-hiring-radar/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&maxTotalChargeUsd=1.0`
- **Clay Request Body:**
  ```json
  {
    "companyBoards": ["{{Company Slug or ATS URL}}"],
    "remoteOnly": false,
    "maxJobsPerCompany": 20,
    "includeCompanySummary": true
  }
  ```
- **Recommended Clay Output Column Mappings (from `company_hiring_summary` or top job row):**
  - `ATS Platform` -> `[0].atsPlatform`
  - `First Job Title` -> `[0].jobTitle`
  - `Seniority` -> `[0].seniority`
  - `Detected Tech Signals` -> `[0].detectedTechStack`
  - `Min Salary` -> `[0].salaryMin`
  - `Max Salary` -> `[0].salaryMax`
  - `Job URL` -> `[0].jobUrl`

---

## Recipe 4: Podcast Directory & Host Email Discovery (`Actor #14`)
- **Actor:** `vectordata-studio/podcast-directory-lead-scraper`
- **Pricing:** `$0.005` per `podcast-extracted` ($0 on errored queries)
- **Clay Endpoint URL:**
  `https://api.apify.com/v2/acts/vectordata-studio~podcast-directory-lead-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&maxTotalChargeUsd=1.0`
- **Clay Request Body:**
  ```json
  {
    "searchTerms": ["{{Niche Keyword}}"],
    "country": "us",
    "maxPodcastsPerTerm": 10,
    "fetchRssLeads": true
  }
  ```
- **Recommended Clay Output Column Mappings (iterate dataset rows or pick top match):**
  - `Podcast Name` -> `[0].podcastName`
  - `Host / Artist` -> `[0].artistName`
  - `Host Contact Email` -> `[0].contactEmail`
  - `Website URL` -> `[0].websiteUrl`
  - `Episode Count` -> `[0].trackCount`
  - `Latest Episode Date` -> `[0].latestEpisodeDate`
  - `RSS Feed URL` -> `[0].feedUrl`

---

## Recipe 5: Shopify Store Catalog, Pricing & Stock Intelligence (`Actor #13`)
- **Actor:** `vectordata-studio/shopify-products-store-scraper`
- **Pricing:** `$0.001` per `product-extracted` ($0 on non-Shopify or 404 domains)
- **Clay Endpoint URL:**
  `https://api.apify.com/v2/acts/vectordata-studio~shopify-products-store-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&maxTotalChargeUsd=1.0`
- **Clay Request Body:**
  ```json
  {
    "storeUrls": ["{{Store Domain}}"],
    "maxProductsPerStore": 25,
    "includeUnavailable": true
  }
  ```
- **Recommended Clay Output Column Mappings:**
  - `Store Domain` -> `[0].storeDomain`
  - `Sample Product` -> `[0].productName`
  - `Vendor` -> `[0].vendor`
  - `Min Price` -> `[0].minPrice`
  - `Max Price` -> `[0].maxPrice`
  - `Max Discount %` -> `[0].maxDiscountPercent`
  - `In Stock` -> `[0].inStock`
  - `Available Variants` -> `[0].availableVariantsCount`
  - `Product URL` -> `[0].productUrl`
