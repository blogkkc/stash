# stash

Self-maintained Stash (Clash) profile + remote rule sets for an overseas
(inbound / 回国) setup. No third-party rule sets are used. Every domain
here was added on purpose. Converted third-party overrides in
`overrides/` are credited in [`NOTICE`](NOTICE).

199 rules across 6 rule sets (my-direct 38, reject 38, ai 29, us 24,
china 67, douyin 3). Import:
`https://raw.githubusercontent.com/blogkkc/stash/main/stash.yaml`
(rule providers auto-update every 24h).

**This repo is the source of truth** for the Stash setup — edit
`rules/*.conf` here directly. (The Surge counterpart lives in
[blogkkc/surge](https://github.com/blogkkc/surge); the two repos are
maintained independently; the second Surge profile lives in
[blogkkc/surge-conf](https://github.com/blogkkc/surge-conf).)

## Files

| File | Policy in Stash | What goes in it |
| --- | --- | --- |
| `rules/my-direct.conf` | `DIRECT` | Residence-country local services (Malaysia), WhatsApp, Apple, Microsoft system services |
| `rules/reject.conf` | `REJECT` | Ad / tracking domains, Douyin ad SDK |
| `rules/ai.conf` | `AI` | OpenAI, Claude, Gemini (DOMAIN rules only), Copilot, Perplexity, Grok, etc. |
| `rules/us.conf` | `School` (US by default) | Microsoft 365 mail + sign-in, US colleges (jjc.edu, lanecc.edu, northampton.edu), Duo MFA, business mail — must leave from a US IP or Microsoft revokes the session |
| `rules/china.conf` | `China` | Mainland services geo-blocked or degraded abroad (Bilibili, iQiyi, Youku, Tencent Video, NetEase Cloud Music, Mango TV, CCTV, Weibo, Zhihu, Xiaohongshu, linux.do, V2EX...) |
| `rules/douyin.conf` | `China` | Douyin API + video CDN (amemv.com, douyinvod.com, aweme.snssdk.com) — Douyin modifies IP, so these follow the China group |

Telegram, TikTok, Netflix, Disney+ and X are intentionally
**not** listed anywhere: they fall through to the profile's last rule,
`MATCH,DIRECT`. WhatsApp is listed in `my-direct.conf`
(`whatsapp.com`, `whatsapp.net`, `wa.me`, DIRECT in Malaysia).

## Rule format

One rule per line, no policy in the `.conf` files — the `RULE-SET` line
in `stash.yaml` decides where a whole set goes. The files are loaded as
classical text rule-providers:

```
DOMAIN-SUFFIX, example.com
DOMAIN, api.example.com
IP-CIDR, 1.2.3.0/24, no-resolve
```

- Prefer `DOMAIN-SUFFIX` for a whole service, `DOMAIN` when only one
  subdomain should move (e.g. `v.qq.com`, `music.163.com`,
  `gemini.google.com` — never pull all of `qq.com` / `google.com` in).
- A domain suffix may live in **only one** list. First match wins, and
  the profile order is: my-direct, reject, ai, us, china, douyin.

## Setup

1. This repo is public; `stash.yaml` already points at the raw URLs of
   the rule sets in `rules/`.
2. Add your proxy nodes: uncomment the `proxy-providers` block in
   `stash.yaml` and paste your subscription URL, paste node mappings
   under `proxies:`, or use Stash's override feature.
   **Never commit a real subscription URL or node credentials.**
   Node names matter: region groups match on name (HK / SG / JP / US /
   TW / CN).
3. In Stash: add a config from URL →
   `https://raw.githubusercontent.com/blogkkc/stash/main/stash.yaml`.
   Rule providers auto-update every 24h.
4. Set the GeoIP database: Settings → More Settings → GEOIP DATABASE,
   paste `https://raw.githubusercontent.com/blogkkc/stash/main/geoip/Country.mmdb`
   and enable Auto Update. This repo's own MY+US+CN database; details
   in [`geoip/README.md`](geoip/README.md). `stash.yaml` routes
   `GEOIP,MY,DIRECT`, `GEOIP,US,DIRECT`, `GEOIP,CN,China` before
   `MATCH,DIRECT`.

## Overrides

Optional `.stoverride` files, imported separately from the profile
(Configuration → Override → add from URL). They need MitM enabled with
a trusted CA certificate to take effect.

| File | What it does | Import URL |
| --- | --- | --- |
| `overrides/http-18-tll-ad.stoverride` | 天撸啦 ad-free: `reject-dict` (200 + `{}`) for the `site_conf` / `ads_list` endpoints on `*.top` hosts. Converted from fishdown's rewrite; see [`NOTICE`](NOTICE). MitM scope is `*.top:*` (all `.top` hosts, all ports), as in the source — disable the override if that is too broad. | `https://raw.githubusercontent.com/blogkkc/stash/main/overrides/http-18-tll-ad.stoverride` |

## Maintenance

- Missed a domain? Check the app's activity log, add one line to the
  right list, commit. Git history is the changelog and the rollback.
- Site broke after a Reject change? Comment the line out with `#` first.
- `scripts/validate.py` (also run by GitHub Actions on every push)
  checks line format, cross-list duplicates, rules shadowed by an
  earlier `DOMAIN-SUFFIX`, and that `stash.yaml` references every list
  once, in profile order:

```
python3 scripts/validate.py
```
