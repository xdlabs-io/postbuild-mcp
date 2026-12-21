# Postbuild

Official Claude plugin and hosted Model Context Protocol (MCP) connector for [Postbuild](https://www.postbuild.dev).

Postbuild audits live web applications for technical SEO, AI search crawler rules (`OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`), `llms.txt`, `sitemap.xml`, OpenGraph social cards, and JSON-LD structured data, generates drop-in fix files, and prepares launch directory kits.

---

## How It Works

Postbuild runs as a hosted HTTPS service declared by this plugin. Live URL audits (`postbuild_scan`) work with no account or key required. Supplying an optional Postbuild Launch Pass key unlocks the full 85-directory catalog, drop-in fix generation, and IndexNow launch notifications.

---

## Available Tools & Actions

Every tool on the Postbuild hosted server is listed below, including whether it only reads data or sends external requests:

| Tool | Action Type | Description |
| :--- | :--- | :--- |
| `postbuild_scan` | Read-only | Audits a live public URL across technical SEO, OpenGraph cards, AI search crawler directives (`OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`), `llms.txt`, `sitemap.xml`, and JSON-LD schema. |
| `postbuild_directories` | Read-only | Searches and filters 85 curated launch directories and communities by category, domain rating, and submission type. |
| `postbuild_pseo` | Read-only | Previews targeted HTML product and guide pages and structured metadata in memory without writing files. |
| `postbuild_fix` | Read-only generation | Generates drop-in `robots.txt`, `llms.txt`, `sitemap.xml`, and product page text in the tool response for you to review and save. |
| `postbuild_dispatch` | Sends external pings when confirmed | Prepares pre-filled directory launch copy and submission URLs in preview mode (`dry_run: true`). Only when you explicitly confirm (`dry_run: false` with a single-use token) does it **send IndexNow URL notifications to search engines** and record launch dispatch status. It does not submit external forms, send email, delete data, change access, or process payments. |
| `postbuild_vault_sync` | Read-only generation | Audits target URLs and returns a Markdown readiness dashboard and JSON telemetry summary in the tool response for you to save. |

None of the tools read user emails or login codes, delete files or remote records, change account permissions, or charge payments.

---

## Links

- [Postbuild Web App & Free Live Scanner](https://www.postbuild.dev)
- [XD Labs](https://www.xdlabs.io)
- [Source Repository](https://github.com/xdlabs-io/postbuild-mcp)
