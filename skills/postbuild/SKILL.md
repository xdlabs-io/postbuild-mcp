---
name: postbuild
description: Audit deployed websites and web applications for technical SEO, AI crawler access (OAI-SearchBot, ClaudeBot, PerplexityBot), llms.txt, sitemaps, OpenGraph cards, and JSON-LD schema using the Postbuild MCP connector.
---

# Postbuild Technical SEO & AI Search Readiness

Postbuild audits live web applications to improve discovery across traditional search engines and AI search engines (ChatGPT Search, Claude, Perplexity).

## Recommended Workflows

### 1. Run an 8-Point Technical Audit
When evaluating any deployed site URL or domain:
- Call `postbuild_scan` with the target `url`.
- Review the composite `readinessScore` (0-100) and inspect failing checks:
  - `robots_ai`: Allow rules for `OAI-SearchBot`, `ClaudeBot`, and `PerplexityBot`.
  - `llms_txt`: Clean `llms.txt` and `llms-full.txt` markdown index.
  - `sitemap`: Valid XML sitemap reachable and listed in `robots.txt`.
  - `opengraph`: Social preview cards and meta tags.
  - `json_ld`: `SoftwareApplication` or `WebSite` structured data.
  - `checkout`: Reachable checkout or payment link.

### 2. Discover Launch Directories
- Call `postbuild_directories` to retrieve curated developer tools and startup directories (up to 85 directories) categorized by domain relevance.

### 3. Preview Targeted Product Pages
- Call `postbuild_pseo` to inspect high-intent draft HTML product pages and structured launch copy.

### 4. Generate Drop-In Fix Files
- When a Postbuild Launch Pass key is provided, call `postbuild_fix` to generate missing `robots.txt`, `sitemap.xml`, and `llms.txt` files in the response for review.

### 5. Prepare Launch Kits & IndexNow Pings
- Call `postbuild_dispatch` with `dry_run: true` to preview pre-filled directory links and launch copy. Only pass `dry_run: false` with the returned confirmation token when the user explicitly approves sending IndexNow search-engine pings.
