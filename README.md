# rjdowning.com

Official personal site for Richard Downing. A single static page, meant to be the authentic result when someone searches for Richard Downing or Rich Downing.

This repository is the source for a GitHub Pages staging copy. The custom domain is **not** attached yet, so the staging site stays reachable at the `github.io` URL before any DNS change. When you are ready to point the domain here, add a `CNAME` file containing `rjdowning.com` (see `CNAME.example`) and set the same custom domain in the repository’s Pages settings. Do not do that until the DNS records below are in place, or the staging URL will redirect to a domain that is not live.

## Staging

After Pages is enabled: https://rjdowning.github.io/rjdowning.com/

## DNS — read this before changing anything at GoDaddy

The domain is registered at GoDaddy, but **its nameservers are not GoDaddy’s**. As of 19 November 2026 (America/New_York), the `.com` registry lists:

- `NS1.MESSAGINGENGINE.COM`
- `NS2.MESSAGINGENGINE.COM`

Those are Fastmail’s nameservers. Public resolvers currently get `SERVFAIL` for the zone: the nameservers refuse queries for `rjdowning.com` (lame / broken delegation). That is why the domain has no working website and why MX and other records cannot be read from public DNS right now.

**Editing A or CNAME records in GoDaddy’s DNS panel will have no effect while nameservers still point at Fastmail.** You have two paths:

### Path A — recommended: move DNS back to GoDaddy, then add the site records

1. In Fastmail (Settings → Domains), confirm the domain is still in the account and note every record Fastmail expects, especially MX, SPF, and DKIM. Because the zone is not answering, assume you will need to re-enter Fastmail’s standard mail records at GoDaddy.
2. In GoDaddy, change nameservers from `ns1.messagingengine.com` / `ns2.messagingengine.com` to GoDaddy’s default nameservers (usually `nsXX.domaincontrol.com` — use the pair GoDaddy shows for this domain).
3. In the GoDaddy DNS zone, add the GitHub Pages records below, **and** re-add the Fastmail mail records below. Leave existing MX / SPF / DKIM / DMARC records in place if any already appear after the nameserver change; do not delete mail records when you add the website records.
4. After DNS has propagated, add the `CNAME` file and enable the custom domain on this GitHub Pages site. GitHub will issue HTTPS for `rjdowning.com` and `www.rjdowning.com`.

### Path B — keep Fastmail as the DNS host

If you want Fastmail to keep hosting DNS, do not change nameservers at GoDaddy. First fix the broken Fastmail zone (the domain must be active in the Fastmail account so `ns1`/`ns2.messagingengine.com` actually serve it). Then add the same A and `www` CNAME records in **Fastmail’s** DNS settings, not in GoDaddy’s record editor. Leave Fastmail’s MX and authentication records alone.

## GitHub Pages records (website only)

Use these at whichever provider actually serves the zone (GoDaddy after a nameserver change, or Fastmail if you keep Path B).

**Apex (`@` / `rjdowning.com`) — A records** (replace any existing A or AAAA records for the apex only; do not touch MX):

| Type | Name / Host | Value | TTL |
|------|-------------|-------|-----|
| A | `@` | `185.199.108.153` | 600 seconds (or GoDaddy default) |
| A | `@` | `185.199.109.153` | 600 |
| A | `@` | `185.199.110.153` | 600 |
| A | `@` | `185.199.111.153` | 600 |

Optional, but recommended, IPv6:

| Type | Name / Host | Value | TTL |
|------|-------------|-------|-----|
| AAAA | `@` | `2606:50c0:8000::153` | 600 |
| AAAA | `@` | `2606:50c0:8001::153` | 600 |
| AAAA | `@` | `2606:50c0:8002::153` | 600 |
| AAAA | `@` | `2606:50c0:8003::153` | 600 |

**www — CNAME** (replace any existing `www` A/CNAME, including a Fastmail `www` → `web.fastmail.com` if present):

| Type | Name / Host | Value | TTL |
|------|-------------|-------|-----|
| CNAME | `www` | `rjdowning.github.io` | 600 |

Do not CNAME the apex itself. Do not change MX, TXT (SPF/DMARC), or `fm1._domainkey` / `fm2._domainkey` / `fm3._domainkey` records when you add the website records. Replacing only A/CNAME records does not affect email, provided MX and the mail authentication records are left in place (or re-created if you move nameservers).

## Fastmail mail records to preserve or re-add

These could not be confirmed from public DNS because the zone is not answering. They are Fastmail’s current standard records and should be present if `@rjdowning.com` mail should work. Confirm against Fastmail → Settings → Domains.

| Type | Name / Host | Value | Priority |
|------|-------------|-------|----------|
| MX | `@` | `in1-smtp.messagingengine.com` | 10 |
| MX | `@` | `in2-smtp.messagingengine.com` | 20 |
| TXT | `@` | `v=spf1 include:spf.messagingengine.com ?all` | — |
| CNAME | `fm1._domainkey` | `fm1.rjdowning.com.dkim.fmhosted.com` | — |
| CNAME | `fm2._domainkey` | `fm2.rjdowning.com.dkim.fmhosted.com` | — |
| CNAME | `fm3._domainkey` | `fm3.rjdowning.com.dkim.fmhosted.com` | — |
| TXT | `_dmarc` | `v=DMARC1; p=none;` (or whatever DMARC policy you already use) | — |

Optional Fastmail records, only if you used them before: `mail` CNAME to `mail.fastmail.com`; wildcard MX; a legacy `mesmtp._domainkey` CNAME. Fastmail also used to publish a `www` CNAME to `web.fastmail.com` for file-storage websites — that one **should** be replaced by the GitHub Pages `www` CNAME above, once you are ready to serve this site.

Source: [Fastmail, Manual DNS configuration](https://www.fastmail.help/hc/en-us/articles/360060591153-Manual-DNS-configuration).

## Fonts

Headings and body use [Crimson Pro](https://github.com/Fonthausen/CrimsonPro), licensed under the SIL Open Font License (see `fonts/OFL.txt`).
