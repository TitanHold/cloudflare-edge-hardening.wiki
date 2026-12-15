# Cloudflare Edge Hardening Wiki

> [!WARNING]
> **Status: Alpha — Active Development, Not Ready for Public Use.** `cloudflare-edge-hardening` is in an early Alpha stage and under active development; configuration schemas, WAF ruleset expressions, and CLI flags may change without notice and it is not yet ready for production or public use. Beta builds are planned for Q1 2027.

**`cloudflare-edge-hardening`** is a zero-dependency Python 3.10+ toolkit to harden, optimize, and verify Cloudflare **Free-plan** zones and Cloudflare Pages deployments via the Cloudflare v4 API, paired with a **5-rule Zero-Gap WAF stack** and an **ASN-deduplicated `< 10,000`-entry IP threat list**.

## Core Capabilities

- **Declarative Zone, DNS & Pages Hardening (`scripts/apply_hardening.py`):** Automates Strict SSL, TLS 1.2+, TLS 1.3 + 0-RTT, ECH, HSTS preload, HTTP/3, Early Hints, Brotli, COOP/CORP headers, Bot Fight Mode, Free-plan rate limiting (`100 req / 10s`), `*.pages.dev` Bulk Redirects, `disable_rum` guards, and CAA records.
- **5-Rule Free-Plan WAF & `< 10,000` IP Blocklist (`scripts/build_blocklist.py`, `scripts/sync_cloudflare.py`, `scripts/sync_waf_rules.py`):** Fits within Free-plan limits (5 custom rules, 10,000 IP list entries, 4,096-char expressions) while bypassing the dashboard's 100-line CSV limit.
- **Ruleset Ownership Safety:** Every managed rule carries a `ceh_` ref; scripts inspect live entrypoints before full-replace `PUT` writes and halt rather than silently deleting unmanaged rules (override explicitly with `--force`).
- **Live Edge Probes (`scripts/verify_live.py`):** Validates HTTP status codes, security headers, WAF blocks/challenges, discovery exemptions, single-beacon analytics integrity, and `*.pages.dev` canonical 301 redirects.

## Wiki Index

1. **[WAF & Blocklist Architecture](WAF-and-Blocklist-Architecture)** — Detailed 5-rule stack, `strict` vs. `public` zone profiles, crawler discovery exemptions, ASN offloading, and offline verification.
2. **[Hardening & Verification Guide](Hardening-and-Verification-Guide)** — Zone/DNS/Pages settings, Zaraz & Web Analytics (RUM) pitfalls, least-privilege Cloudflare API token permissions, and local test suite execution.

## Quick Verification

```bash
python3 -m unittest discover -s tests -v
python3 scripts/build_blocklist.py --config config.json
python3 scripts/verify_blocklist.py
```

## Security Disclosures

Report vulnerabilities privately via GitHub Private Vulnerability Reporting on [`TitanHold/cloudflare-edge-hardening`](https://github.com/TitanHold/cloudflare-edge-hardening/security/advisories/new), email `security@titanhold.ca`, or `+1 (437) 332-1211` (**Telegram `TitanHoldCA`** / **Signal**). Initial acknowledgement target: **72 hours**. See [SECURITY.md](https://github.com/TitanHold/cloudflare-edge-hardening/blob/main/SECURITY.md).
