# Hardening & Verification Guide

This guide summarizes the zone/DNS/Pages optimizations applied by `scripts/apply_hardening.py` and key Cloudflare Free-plan operational notes documented in [`docs/SECURITY_AND_PERFORMANCE.md`](https://github.com/TitanHold/cloudflare-edge-hardening/blob/main/docs/SECURITY_AND_PERFORMANCE.md) and [`docs/ANALYTICS_AND_WAF_PITFALLS.md`](https://github.com/TitanHold/cloudflare-edge-hardening/blob/main/docs/ANALYTICS_AND_WAF_PITFALLS.md).

## 1. Zone, Header & Pages Defaults

- **TLS & Transport:** `ssl: strict`, `always_use_https: on`, `automatic_https_rewrites: on`, `min_tls_version: 1.2`, `tls_1_3: zrt`, `ech: on`, HSTS (`max-age=31536000; includeSubDomains; preload; nosniff`).
- **Delivery:** `http3: on`, `0rtt: on`, `early_hints: on`, `brotli: on`, `websockets: off` for static sites, `X-Powered-By` stripped.
- **Cross-Origin Headers (`http_response_headers_transform`):** Uniform `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Resource-Policy: same-site`.
- **Canonical `*.pages.dev` Redirects:** Account-level Bulk Redirects (`301`) from `*.pages.dev` to custom domains paired with `X-Robots-Tag: noindex, nofollow` in origin `_headers`.
- **Managed `robots.txt` Disabled:** Keeps `is_robots_txt_managed: false` so explicit site `robots.txt` and sitemap declarations are never altered.
- **Free-Plan Rate Limit:** `100 req / 10s` per `["cf.colo.id", "ip.src"]` with `(not cf.client.bot)`.

## 2. Analytics & RUM Pitfalls

- **Strict CSP vs. Auto-Injected RUM:** Automatic Cloudflare Web Analytics injection appends an external `beacon.min.js` script that can violate strict `script-src 'self'` CSPs on static sites. Use `http_config_settings` (`disable_rum: true`) or disable automatic JS injection when strict zero-third-party CSP is enforced.
- **Free-Plan 1-Rule RUM Limit:** Free-plan RUM rulesets allow only 1 rule total; use Zone Configuration Rules (`http_config_settings`) to scope `disable_rum` cleanly per host before enabling `auto_install`.
- **Edge Propagation Timing:** Allow ~3–5 seconds for WAF rule propagation and ~2.5 minutes for RUM/Zaraz HTML injection changes before running `scripts/verify_live.py`.

## 3. Least-Privilege Cloudflare API Token Scopes

- **Account:** `Account Filter Lists: Edit`, `Account Rulesets: Edit` *(optional)*, `Cloudflare Pages: Edit` *(optional)*
- **Zone:** `Zone: Read`, `Zone Settings: Edit`, `Zone WAF: Edit`, `Bot Management: Edit`, `Transform Rules: Edit`, `Configuration Rules: Edit` *(optional)*, `DNS: Edit` *(optional)*

## 4. Running Tests & Live Probes

```bash
python3 -m unittest discover -s tests -v
python3 scripts/apply_hardening.py --config config.json --dry-run --check-live
python3 scripts/verify_live.py --config config.json
```
