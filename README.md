# Free Benefits Hub

Verified free APIs/tokens, AI credits/subscriptions, GPUs, servers, cloud, domains, hosting, software, licenses and coupons — for iman, mobile-first cards.

**Live:** https://imanbarati.github.io/free-benefits-hub/

## Rules
- Publish only what is confirmed on the **official source**. Leads come from X, Reddit, GitHub, LINUX DO, V2EX and official sites in English / 中文 / Português; anything unconfirmed is marked **unverified**.
- Rank **S/A/B/C** by real value *after* requirements (card, KYC, region, student/startup status, auto-renew risk), not marketing value.
- Value shown only if verified on the official page; otherwise `unverified`.
- Every card: exact benefit, value, deadline + countdown, requirements, official link, last-checked date, alerts (card / auto-renew / identity / region / new-user), and honest Iran/sanctions eligibility.
- Never misrepresent residence/identity to redeem. Offers flagged Iran-blocked are reference only.

## Tabs
Today · S-Tier Highlights · Expiring Soon · Permanently Free · Already Redeemed · My Collection · Archived
(Redeemed/Collection/Archive state is stored in the phone browser's localStorage.)

## Scan schedule (3×/day)
Muse cron `free-benefits-hub-scan`, interval 8h, Tehran time — each run:
1. Scans official pages + X/Reddit/GitHub/LINUX DO/V2EX leads (EN/ZH/PT) for new/changed free offers.
2. Verifies each on the official source; drops or marks unverified anything unconfirmed.
3. Updates `data/offers.json` (added date, deadline, last_checked), removes/expires dead offers to Archived.
4. Commits + pushes; GitHub Pages redeploys. Reports only new S/A-tier or expiring-soon finds to iman.

Data: `data/offers.json` — one object per offer, see existing entries for schema.
