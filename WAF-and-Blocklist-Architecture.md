# WAF & Blocklist Architecture

`scripts/build_blocklist.py` builds a Free-plan 5-rule Custom WAF bundle (`http_request_firewall_custom`) and an ASN-deduplicated `< 10,000`-entry Custom IP List (`$us_ca_untrustworthy`).

## Five-Rule Zero-Gap WAF Stack

| Rule | Action | Scope / Exemption | Purpose |
| :---: | :---: | :--- | :--- |
| **Rule 1** | `block` | No `cf.client.bot` exemption | Blocks non-`GET`/`HEAD` methods (exempting `POST /cdn-cgi/zaraz/*` and `POST /cdn-cgi/rum`), repo/config leaks (`/.git/`, `/.github/`, `/.wrangler/`, `/AGENTS.md`, `/README.md`, `/_headers`, `/_redirects`), CMS/exploit probes (`/.env`, `.php`/`.asp`/`.sql`/`.bak`), path traversal/SQLi/XSS patterns, and offensive scanners (`sqlmap`, `nikto`, `nmap`, `nuclei`, `ffuf`). |
| **Rule 2** | `block` | `not cf.client.bot` + discovery exemption | Enforces the explicit country allowlist (27 countries in `strict` profile), blocks Tor (`T1`) and unknown GeoIP (`XX`), and blocks `$us_ca_untrustworthy` (`< 10,000` CIDRs/IPs). |
| **Rule 3** | `block` | `not cf.client.bot` + discovery exemption | Offloads `~475` high-abuse global hosting, bulletproof, VPN, scanner, and Spamhaus `ASN-DROP` ASNs inline (`ip.src.asnum in {...}`), deduplicating them out of the Custom IP List. |
| **Rule 4** | `managed_challenge` | `not cf.client.bot` + discovery exemption | Challenges non-CA/US traffic from vetted allied countries (in `strict` profile). |
| **Rule 5** | `managed_challenge` | `not cf.client.bot` + discovery exemption | Challenges empty User-Agents, `HTTP/1.0`, and automated HTTP scrapers (`python-requests`, `httpx`, `aiohttp`, `go-http-client`, `scrapy`, `headlesschrome`). |

## Discovery-Path Exemptions

Search indexers, AI documentation fetchers, and security researchers often fetch machine-readable discovery endpoints from non-CA/US cloud IPs or scripted HTTP clients. Rules 2–5 exempt canonical discovery files while keeping HTML and interactive routes protected:

- `/robots.txt`
- `/sitemap.xml` and `*/sitemap.xml`
- `/llms.txt`, `/llms-full.txt`, and `*/llms.txt`
- `/.well-known/security.txt`

## Verification & Deployment Workflow

```bash
# Build blocklist & WAF rules locally
python3 scripts/build_blocklist.py --config config.json
python3 scripts/verify_blocklist.py

# Read-only preflight (no mutations)
python3 scripts/sync_cloudflare.py --dry-run
python3 scripts/sync_waf_rules.py --config config.json --dry-run --check-live

# Apply live (requires CLOUDFLARE_API_TOKEN & CLOUDFLARE_ACCOUNT_ID env vars)
python3 scripts/sync_cloudflare.py --list-name us_ca_untrustworthy
python3 scripts/sync_waf_rules.py --config config.json
```
