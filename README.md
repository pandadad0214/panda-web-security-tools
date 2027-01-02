# Panda Web Security Tools

[![pandadad0214/panda-web-security-tools MCP server](https://glama.ai/mcp/servers/pandadad0214/panda-web-security-tools/badges/score.svg)](https://glama.ai/mcp/servers/pandadad0214/panda-web-security-tools)

<!-- mcp-name: io.github.pandadad0214/panda-web-security-tools -->

Give Claude, Cursor or any MCP client 10 site, email, agent-safety and monitoring tools: SPF/DKIM/DMARC audits, AI search and SEO checks, page change monitoring, hidden prompt-injection scans, domain availability and expiry, broken links and redirect maps, and RSS/Atom, Hacker News and Google News monitoring. Each tool runs one public-data Apify Actor on your own Apify account and is priced per result (the hidden AI instructions scanner is free). Part of the [Panda Federation](https://github.com/pandadad0214/panda-federation-tools) toolkit (48 tools in four focused servers).

> **What it is not:** not a managed SOC, firewall, or hosted SaaS — this is a free, MIT-licensed local Python MCP server (`uvx panda-web-security-tools`) for domain/email/AI-safety checks. **Pricing:** free to install; domain/SEO Apify Actors bill per event on your Apify account ([live list rates](https://pandafederation.com/pricing.html)), and Hidden AI Instructions Scanner is $0 free. **Product page:** [pandafederation.com/mcp/panda-web-security-tools/](https://pandafederation.com/mcp/panda-web-security-tools/) · **Try free (no key):** [Free browser SPF/DKIM/DMARC Checker](https://pandafederation.com/tools/email-security-checker/) · **Free keyless Remote MCP:** `https://mcp.pandafederation.com/mcp`.

[![PyPI](https://img.shields.io/pypi/v/panda-web-security-tools)](https://pypi.org/project/panda-web-security-tools/)
[![Latest Release](https://img.shields.io/github/v/release/pandadad0214/panda-web-security-tools?label=latest%20release)](https://github.com/pandadad0214/panda-web-security-tools/releases/latest)
[![Umbrella](https://img.shields.io/badge/index-panda--federation--tools-blue)](https://github.com/pandadad0214/panda-federation-tools)
[![Apify Store](https://img.shields.io/badge/Apify_Store-pandadad0214-00a3ff)](https://apify.com/pandadad0214)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-pandadad0214-panda-web-security-tools-37f95bd3/badge.svg)](https://www.tensorblock.co/mcp/servers/github-pandadad0214-panda-web-security-tools-37f95bd3)


<a href="https://launchmcp.co?utm_source=badge&utm_medium=referral" target="_blank" rel="nofollow noopener noreferrer"><img src="https://launchmcp.co/featured-badge.png?v=1" alt="Featured on Launch MCP" width="200" height="52" /></a>
[![Approved on SaaSHub](https://cdn-b.saashub.com/img/badges/approved-color.png?v=1)](https://www.saashub.com/panda-federation-tools?utm_source=badge&utm_campaign=badge&utm_content=panda-federation-tools&badge_variant=color&badge_kind=approved)
[![Listed on Submit AI Tools](https://submitaitools.org/static_submitaitools/images/submitaitools.png)](https://submitaitools.org/pandadad0214-github-io-panda-federation-tools/)

## Part of [Panda Federation](https://pandafederation.com/)

[![Part of Panda Federation](https://pandafederation.com/assets/badge.svg)](https://pandafederation.com/)

This project is a module of the Panda Federation — public-data tools, MCP servers, and local-first apps in one catalog. See the rest of the work, including books when they publish and the matching free or paid editions of this tool, at the [official site](https://pandafederation.com/).

Follow on X: [@PandaFedHQ](https://x.com/PandaFedHQ)

## How to use this

```bash
uvx panda-web-security-tools
```

1. **Get a free Apify token** at [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations) (the free plan includes $5 of monthly credit) and install [uv](https://docs.astral.sh/uv/).
2. **Add the server to your MCP client:** command `uvx`, args `["panda-web-security-tools"]`, env `APIFY_TOKEN` (Cursor JSON below).
3. **Ask in plain words**, e.g. "Audit the email security of acme.com and its three competitors and list the DNS fixes." Start with one or two inputs and read the `summary` / `agentSummary` line before widening.

**Claude Desktop setup (local server):** Claude Desktop starts local servers from its config file, so **Add custom connector** is not used here (that option is only for remote servers with an `https://` URL, such as the free [remote MCP server](https://mcp.pandafederation.com/mcp)).

1. Install [uv](https://docs.astral.sh/uv/) so the `uvx` command is available.
2. Open Claude Desktop's settings: on macOS click the **Claude** menu, then **Settings...**; on Windows open **Settings**. Choose **Developer**, then **Edit Config**. This opens `claude_desktop_config.json` (macOS: `~/Library/Application Support/Claude/`, Windows: `%APPDATA%\Claude\`).
3. Add the `panda-web-security-tools` entry from the JSON below inside `mcpServers`. If the file already lists other servers, add a comma between entries and keep the existing ones.
4. Save the file, then fully quit Claude Desktop (macOS: Cmd+Q) and open it again.
5. In a chat, click **+**, hover over **Connectors**, and choose **Manage connectors** to confirm `panda-web-security-tools` is listed.

If Claude Desktop cannot find `uvx`, use its full path as the `command` (run `which uvx` on macOS or Linux, or `where uvx` on Windows).

```json
{"mcpServers": {"panda-web-security-tools": {"command": "uvx", "args": ["panda-web-security-tools"], "env": {"APIFY_TOKEN": "apify_api_YOUR_TOKEN"}}}}
```

## For AI agents

| Field | Value |
| --- | --- |
| Purpose | Focused MCP server with 10 site, email and agent-safety tools: SPF/DKIM/DMARC audits, AI search and SEO checks, page change monitoring, hidden prompt-injection scans, domain availability and expiry, broken links and redirect maps, and RSS/Atom, Hacker News and Google News monitoring. |
| Use when | A task needs a read-only audit of public DNS, web pages, links or feeds: email spoofing risk, AI/SEO readiness, page changes, hidden AI instructions, domain availability or expiry, dead links or redirect maps, or new RSS/Atom, Hacker News or Google News mentions. |
| Do not use when | You need penetration testing or logged-in scans (not offered), or the task is research (`panda-research-tools`), funding (`panda-public-funding-tools`) or leads (`panda-leads-tools`). |
| Install | `uvx panda-web-security-tools` (stdio, Python 3.11+) |
| Auth | `APIFY_TOKEN` env var; runs bill to that Apify account. |
| Tools | 10, listed under [Tools](#tools-10) |
| Outputs | JSON rows plus a one-line `summary` / `agentSummary`; Excel/CSV files on the Apify run. |
| Side effects and cost | Starts Apify runs; pay per result; empty runs are not charged per result; `run_max_charge_usd` caps each call. Read-only toward third-party sites. |

## Start-of-year checklist workflow

For a new-year website health check, run `bulk_domain_whois_expiry` to find domains nearing expiration, `email_domain_security_checker` for SPF, DKIM and DMARC, `broken_link_checker` for dead links, and `ai_search_seo_audit` for crawler and metadata issues. If a check is incomplete, report it as incomplete rather than clean.

Start with one to three items and set `run_max_charge_usd` on each call.

## Recurring check workflow

After moving or redesigning a site, run `broken_link_checker` with its Wayback lookup to find dead links and earlier captures of missing pages, then start `website_change_monitor` on the most important new pages. Collect regulator and industry updates with `rss_feed_monitor` and `google_news_monitor`, then send the combined rows to `only_new_digest_alerts` to keep a short weekly digest. Keep the same state key between scheduled digest runs.

Start with one to three items and set `run_max_charge_usd` on each call.

## Other ways to install

From the umbrella package (same tools):

```bash
uvx --from panda-federation-tools panda-web-security-tools
```

From this repo instead of PyPI:

```bash
uvx --from git+https://github.com/pandadad0214/panda-web-security-tools panda-web-security-tools
```

Cursor / Claude / VS Code: command `uvx`, args `["panda-web-security-tools"]`, env `APIFY_TOKEN`.

Official MCP Registry name for this stdio package: `io.github.pandadad0214/panda-web-security-tools` ([server.json](server.json)). That name is separate from the hosted research server `io.github.pandadad0214/panda-research-mcp`. Registry clients install the PyPI package with `uvx panda-web-security-tools`. The git command above stays the install path from this repo.

## Use with Gemini CLI

Install this repo as a [Gemini CLI extension](https://geminicli.com/docs/extensions/) (adds the MCP server plus a short `GEMINI.md` context file). Needs [Gemini CLI](https://geminicli.com/), [uv](https://docs.astral.sh/uv/), and a free [Apify token](https://console.apify.com/settings/integrations).

```bash
gemini extensions install https://github.com/pandadad0214/panda-web-security-tools
```

The extension prompts for `APIFY_TOKEN` on install and launches the server with `uvx panda-web-security-tools`. Gallery listing is automatic once this public repo carries the `gemini-cli-extension` topic and a root `gemini-extension.json` (crawled daily).

## Tools (10)

- `email_domain_security_checker`
- `ai_search_seo_audit`
- `website_change_monitor`
- `hidden_ai_instructions_scanner`
- `bulk_domain_whois_expiry`
- `broken_link_checker`
- `rss_feed_monitor`
- `hacker_news_mention_monitor`
- `google_news_monitor`
- `only_new_digest_alerts`: delta tracker for scheduled datasets that emits only new rows, writes DIGEST.md and alerts Slack/Discord/JSON webhooks

Each tool runs one Apify Actor on your account. Empty runs are not charged per result; every call is capped by `run_max_charge_usd`. Full schemas and prices: [umbrella README](https://github.com/pandadad0214/panda-federation-tools#domain-tool-lists).

## Rate limits, errors, and output shape

- **No double-charge retries:** Inherits `panda-federation-tools` retry behavior—only pre-run failures where no Actor run started (HTTP `429` rate limits and connection errors, up to 2 attempts) are retried, honoring `Retry-After` headers capped at 30s.
- **Fresh runs & free keyless option:** Every tool runs fresh on your `APIFY_TOKEN` (empty runs are not charged per result). For free, keyless, edge-cached lookups (9 tools including USGS Earthquakes), use `https://mcp.pandafederation.com/mcp` (policy & worked examples at `https://mcp.pandafederation.com/metadata.json`).
- **Worked JSON output shape (success):**

```json
{
  "actor": "pandadad0214/email-domain-security-checker",
  "count": 1,
  "agentSummary": "email_domain_security_checker: returned 1 item(s) from pandadad0214/email-domain-security-checker.",
  "items": [
    {
      "domain": "pandafederation.com",
      "spf": "pass",
      "dmarc": "pass",
      "policy": "reject"
    }
  ]
}
```

- **Structured error payload (`isError: true`):**

```json
{
  "error": "Apify rate limit reached. Retry after 12s.",
  "code": "rate_limited",
  "status": 429,
  "retryable": true,
  "retry_after_seconds": 12.0,
  "actor": "pandadad0214/email-domain-security-checker"
}
```

## Sibling domain servers

- [`panda-research-tools`](https://github.com/pandadad0214/panda-research-tools) — Scholarly integrity and papers: citation checks, literature and PubMed search, academic experts, PDF tables, Wayback Machine snapshots, topic trends.
- [`panda-public-funding-tools`](https://github.com/pandadad0214/panda-public-funding-tools) — Public money, filings and safety monitors: grants, contracts, SAM.gov bids, SBIR/STTR topics, SEC financials, clinical trials, Federal Register, recalls, VIN decode, EU tenders.
- [`panda-leads-tools`](https://github.com/pandadad0214/panda-leads-tools) — Public leads and enrichment: NPI providers, podcasts, local businesses, hiring signals, website enrichment, team pages, trucking carriers, IRS nonprofits, building permits, new Florida, Texas, New York and Colorado businesses, H-1B sponsors, French companies.

Index / compatibility mega-server: [panda-federation-tools](https://github.com/pandadad0214/panda-federation-tools) (use only when you truly need every tool).

## TDQS standard

New tools join this domain only while the count stays in the 3–15 band. Descriptions follow the checklist in the umbrella repo. See [tdqs-standard](https://github.com/pandadad0214/panda-federation-tools) / project docs.

Built by Panda Federation. MIT licensed.