# Postbuild

Technical SEO and AI search readiness auditor for live web applications.

Postbuild evaluates public websites for traditional search and AI search discovery (`OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`), `llms.txt`, `sitemap.xml`, OpenGraph social cards, and JSON-LD structured data, generates remediation text, and prepares launch directory kits.

## Available Tools

| Tool | Behavior | Description |
| :--- | :--- | :--- |
| `postbuild_scan` | Read-only | Audits a live public URL across technical SEO, OpenGraph cards, AI search crawler directives (`OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`), `llms.txt`, `sitemap.xml`, and JSON-LD schema. |
| `postbuild_directories` | Read-only | Searches and filters 85 curated launch directories and communities by category, domain rating, and submission type. |
| `postbuild_pseo` | Read-only | Previews targeted HTML product and guide pages and structured metadata in memory. |
| `postbuild_fix` | Read-only | Returns remediation text for `robots.txt`, `llms.txt`, `sitemap.xml`, and product pages in the tool response for review. |
| `postbuild_dispatch` | Sends external pings when confirmed | Prepares pre-filled directory launch copy and submission URLs in preview mode (`dry_run: true`). Only when explicitly confirmed (`dry_run: false` with a single-use confirmation token) does it send IndexNow URL notifications to search engines and record launch dispatch status. |
| `postbuild_vault_sync` | Read-only | Audits target URLs and returns a Markdown readiness summary and JSON telemetry object in the tool response. |

## Safety & Scope

- Live URL audits (`postbuild_scan`) are read-only and require no account.
- No tool reads user email or login codes, submits external forms, deletes files or remote records, changes access permissions, or processes payments.
- Learn more at [Postbuild](https://www.postbuild.dev).
