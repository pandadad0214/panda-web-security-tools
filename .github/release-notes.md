**Install** from [PyPI](https://pypi.org/project/panda-web-security-tools/) (needs [uv](https://docs.astral.sh/uv/) and a free [Apify token](https://console.apify.com/settings/integrations)):

```bash
uvx panda-web-security-tools@{{VERSION}}
```

- **Cursor / Claude / VS Code:** command `uvx`, args `["panda-web-security-tools"]`, env `APIFY_TOKEN`.
- Official MCP Registry name: `io.github.pandadad0214/panda-web-security-tools`.

### Added
- `hacker_news_mention_monitor` (from panda-federation-tools 1.9.0) and `google_news_monitor` (from 1.9.1). This server now has 9 tools.

### Changed
- Syncs with panda-federation-tools 1.9.1 (`uv.lock` updated from 1.8.0). Requires `panda-federation-tools>=1.8.0,<2`.
- Picks up the renamed `broken_link_checker` (Broken Link Checker & Redirect Map Validator) and `bulk_domain_whois_expiry` (Domain Availability Checker & WHOIS Expiry) titles.
- README, Gemini extension and registry descriptions now say 9 tools.

Full docs: [README](https://github.com/pandadad0214/panda-web-security-tools#readme).
