# Postbuild MCP Server (`git-paid`)

[![xdlabs-io/postbuild-mcp MCP server](https://glama.ai/mcp/servers/xdlabs-io/postbuild-mcp/badges/score.svg)](https://glama.ai/mcp/servers/xdlabs-io/postbuild-mcp)
[![npm version](https://img.shields.io/npm/v/git-paid.svg)](https://www.npmjs.com/package/git-paid)
[![Postbuild Launch Readiness](https://www.postbuild.dev/api/badge?url=www.postbuild.dev)](https://www.postbuild.dev/?scan=postbuild.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

<a href="https://www.producthunt.com/products/postbuild/reviews/new?utm_source=badge-product_review&utm_medium=badge&utm_source=badge-postbuild" target="_blank"><img src="https://api.producthunt.com/widgets/embed-image/v1/product_review.svg?product_id=1375102&theme=neutral" alt="Postbuild - Post&#0045;deploy&#0032;SEO&#0032;audit&#0044;&#0032;llms&#0046;txt&#0032;generator&#0032;&#0038;&#0032;85&#0043;&#0032;launch&#0032;kit | Product Hunt" style="width: 250px; height: 54px;" width="250" height="54" /></a>

Official Model Context Protocol (MCP) server for **[Postbuild](https://www.postbuild.dev)** (`git-paid` on npm).

[postbuild.dev](https://www.postbuild.dev) · [xdlabs.io/work/postbuild](https://www.xdlabs.io/work/postbuild) · [GitLab](https://gitlab.com/xdlabs-io/postbuild-mcp) · [npm (`git-paid`)](https://www.npmjs.com/package/git-paid)

Audits any deployed URL for technical SEO, AI search crawler rules (`OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`), `llms.txt`, `sitemap.xml`, OpenGraph social cards, and `SoftwareApplication` JSON-LD, and generates drop-in fix files.

---

## Quick Start

Postbuild runs as a hosted MCP server. Nothing is installed on your machine.

### Claude Code / Claude Desktop

Install the plugin from the Claude directory, or add the connector yourself:

```json
{
  "mcpServers": {
    "postbuild": {
      "type": "http",
      "url": "https://www.postbuild.dev/api/mcp"
    }
  }
}
```

`postbuild_scan` works without an account. For the command-line tool, see [`git-paid` on npm](https://www.npmjs.com/package/git-paid).

---

## Available MCP Tools

| Tool | Description |
| :--- | :--- |
| `postbuild_scan` | Audits a live URL across technical SEO, OpenGraph cards, AI search crawler directives (`OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`), `llms.txt`, `sitemap.xml`, and JSON-LD schema. |
| `postbuild_fix` | Generates drop-in `robots.txt`, `llms.txt`, `sitemap.xml`, and targeted HTML product pages. |
| `postbuild_pseo` | Previews and generates targeted product/guide routes and structured metadata for a domain. |
| `postbuild_directories` | Queries and filters 85 launch directories and communities by category, domain rating (DR), and submission mode. |
| `postbuild_dispatch` | Prepares pre-filled directory launch kits and submission payloads with two-phase confirmation tokens. |
| `postbuild_inbox` | Reads verification emails and extracts 6-digit OTPs from an assigned `@postbuild.dev` launch inbox. |
| `postbuild_vault_sync` | Syncs domain readiness scores and directory status to an Obsidian VaultOS dashboard. |

---

## Links

- **Web App & Free Live Scanner**: [https://www.postbuild.dev](https://www.postbuild.dev)
- **npm Package (`git-paid`)**: [https://www.npmjs.com/package/git-paid](https://www.npmjs.com/package/git-paid)
- **Built by**: [XD Labs](https://www.xdlabs.io)
