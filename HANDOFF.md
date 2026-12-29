# Free Benefits Hub — HANDOFF for other AIs

Written 2026-12-29 (Asia/Tehran) by Pepper (Muse) at iman's order:
"You pull plug on benefits hunter write handoff.md repo hand it over to other ais your work is done well job"

## Status at handoff

- **Live:** https://imanbarati.github.io/free-benefits-hub/ (GitHub Pages, verified 200 at last scan)
- **Repo:** `imanbarati/free-benefits-hub` — `index.html` (single-page, mobile-first cards) + `data/offers.json`. No build step.
- **65 offers** as of last scan **2026-12-29 19:31 Tehran**: 6 S-tier, 28 A, 19 B, 12 C. 63 verified on official source, 2 marked unverified.
- Tabs: Today · S-Tier Highlights · Expiring Soon · Permanently Free · Already Redeemed · My Collection · Archived.
  Redeemed/Collection/Archive state lives in the phone browser's `localStorage` — never in the repo. Do not try to sync it.
- Owner: **iman** (GitHub `imanbarati`, timezone Asia/Tehran, based in Iran, travels China/Iran).
  His projects this hub serves: Posmana marketplace (s.posmana.com, Cloudflare Workers/D1), WikiAtlas, Whitebrand.

## ⛔ Hunter cron REMOVED — do not restart

The 3×/day scan cron (`free-benefits-hub-scan`, every 8h) was **removed 2026-12-29 by iman's explicit order**.
Do NOT recreate, reschedule, or resume automatic scanning unless iman himself asks again in so many words.
Manual scans happen only when he asks. This handoff is the state; nothing is running.

## Scan spec (when iman asks for a manual scan)

Goal: free APIs/tokens, AI credits/subscriptions, GPUs, servers, cloud, domains, hosting, software, licenses, hidden coupons.

- **Leads:** official sites + X, Reddit, GitHub, LINUX DO, V2EX — in **English, 中文， Português**.
- **Publish ONLY what you confirm on the official source.** Aggregator/blog/social claims are leads, not facts.
  Anything you cannot confirm on the official page: either leave it out, or add it with `"verified": false`
  and say so in `benefit`/`value` (existing examples: `is-a.dev`, `ElevenLabs Free (unverified)`).
- **Rank S/A/B/C by real value after requirements**, not marketing:
  - **S** = large, immediately usable, low friction (e.g. no card, Iran-proven).
  - **A** = strong value with a gate (application, company email, card, region unconfirmed).
  - **B** = modest value or heavy friction. **C** = marginal, expiring, identity-gated, or reference-only.
  - A "$100k" program with selection + unconfirmed Iran eligibility is A, not S. A free tier iman already runs in production is S.
- **Value only if verified** on the official page; otherwise write `unverified`. Maximums ("up to $X") must say max/not guaranteed.
- **Iran flags are mandatory and honest.** `iran_status`: `"ok"` only when proven working for iman or officially Iran-eligible;
  otherwise `"blocked"` with `iran` text like "Not confirmed eligible from Iran — apply truthfully, do not misrepresent residence".
  **Never** suggest fake residence/identity/enrollment, VPN-to-evade-eligibility, or borrowed documents. Blocked offers are reference only.
- **Alerts** on every card, as applicable: card required / bills beyond free tier, auto-renew, identity/KYC, region lock,
  new-user only, student/startup gate, application/selection, credit expiry, existing-customer exclusion.
- **Deadlines:** real date in `deadline` (`YYYY-MM-DD`) only if the official page states one; the UI renders a countdown.
  Credit-expiry-after-signup is NOT a deadline — put it in `requirements`/`alerts`, keep `deadline: null`.
  `permanent: true` only for standing free tiers with no end date.
- **Expiry hygiene each scan:** offers past `deadline` → remove or mark expired (check how `index.html` treats them first);
  re-verify only changed/expiring offers plus a rotating slice — do not re-fetch all 65 every time.
- **Report to iman only** new S/A-tier or expiring-soon (<14 days) finds. No-change scans stay quiet. Brief, concrete, no hype.

## data/offers.json schema

```json
{
  "last_scan": "2026-12-29 19:31 Tehran",
  "offers": [
    {
      "id": "kebab-case-unique-id",
      "name": "Display name incl. headline amount",
      "category": "AI API | Cloud/Hosting | GPU/Compute | Startup Credits | ...",
      "tier": "S | A | B | C",
      "benefit": "Exact benefit, quotas, what it does NOT cover",
      "value": "$X verified | $X max verified | unverified",
      "requirements": "Who qualifies, signup/application steps, credit expiry",
      "url": "https://official-source-page",
      "iran": "Honest Iran eligibility sentence",
      "iran_status": "ok | blocked",
      "alerts": ["Card on file", "Auto-renew", "..."],
      "deadline": "YYYY-MM-DD or null",
      "permanent": false,
      "verified": true,
      "added": "YYYY-MM-DD",
      "last_checked": "YYYY-MM-DD"
    }
  ]
}
```

All 16 fields are present on all 65 offers — keep it that way. `id` must stay stable (phone localStorage keys off it).
Update `last_scan` on every scan, `added` only for new offers, `last_checked` for anything you actually re-verified.

## How to update / push / verify

```bash
cd ~/workspace/free-benefits-hub   # or your own clone of imanbarati/free-benefits-hub
git pull
# edit data/offers.json (validate: python3 -m json.tool data/offers.json > /dev/null)
git add data/offers.json
git commit -m "Free Benefits Hub scan YYYY-MM-DD: +N offers (M total), <headline finds>"
git push
# GitHub Pages redeploys automatically (~1 min). Verify BOTH:
curl -s -o /dev/null -w '%{http_code}\n' https://imanbarati.github.io/free-benefits-hub/
curl -s https://imanbarati.github.io/free-benefits-hub/data/offers.json | head -c 200   # check last_scan is yours
```

Commit-message convention so far: `Free Benefits Hub scan <date> <time>: +N <tier> (<names>), <total> total`.
Never commit secrets/tokens/API keys — this repo is public and contains only offer data.
If push is rejected, pull/rebase; another AI may have scanned. Dedupe by `id` and by provider+program, not just name.

## Top offers at handoff (verify before quoting — they change)

**S-tier (6):**
1. **Cloudflare free stack** — Workers 100k req/day, Pages, D1 5M rows read/day, R2 10GB, KV. Iran-proven, already runs Posmana. R2 needs card, bills beyond free.
2. **Cloudflare for Startups Tier 3 — $10,000/1yr** bootstrapped. Needs incorporated company + business-domain email; Iran approval unverified. Biggest realistic win (relieves Posmana D1 caps).
3. **Deepgram $200 credit**, no card. Official pages conflict on expiry — card says assume 1 year.
4. **Modal Starter $30/mo** compute (card for GPU, overage bills).
5. **NVIDIA NIM** free prototype endpoints (~40 RPM).
6. **Exa $10/mo + $10 bonus**.

**A-tier highlights:** Cloudflare Workers AI 10k Neurons/day (Iran OK, same account as Posmana) · Unstructured $150 no card ·
Speechmatics $100 no card (+ startups up to $50k) · Voyage AI 200M free tokens/model · AssemblyAI Startups $1,500/mo ×12 ·
Deepgram Startups $1k–$100k · Linkup $20/mo (+ startups $20k) · EveryInfra up to $500 · Together AI Accelerator up to $15k
(catch: first $15 purchase unlocks API keys) · Mux $500 · RunPod Startups $1k Starter GPU credits (bootstrapped-friendly, try first) ·
Baseten up to $25k · BytePlus V-Start up to $100k coupons + 10B tokens · Novita Sandbox up to $10k (sandbox only, NOT Model APIs) ·
Kaggle 30 GPU-hrs/week · OpenRouter `:free` (50/day, 1,000/day after a $10 purchase) · Groq, Cohere 1,000/mo, Tavily 1,000/mo ·
Neon/Turso/Supabase/Render/GitHub Pages free tiers · PostHog $50k + Sentry $5k startup credits · Notion 3mo Business.

**Known dead ends (already checked, don't re-add):** Mistral API free tier, Together base free credits (needs $15 first),
fal base credits, DigitalOcean "$200", Hetzner credits, Nutrient $500 promo (ended; $5/mo C-tier card remains).
Oracle/GCP $300/AWS $200/Azure $200: card + billing-country gated, Iran-blocked reference only.

## Expiring 2026-12-31 (2 days after handoff)

- **Fish Audio S3 Pro free** (`s3-pro-free`, B) — free through Dec 31, no numeric cap published.
- **Tencent TokenHub** (C) — 1M free tokens/model, but claiming freezes $10–30 balance per model; Tencent Cloud primary account; Iran unconfirmed.
- **Qiniu Conatus** (C) — 100M free tokens/day; Chinese real-name gate; Iran unconfirmed.
After Dec 31 these three should be expired/removed on the next manual scan. Apply only truthfully.

## Queued unverified leads (not published — verify on official source first)

From the 2026-12-29 11:31 scan, aggregator-only at the time:
AMD AI Developer $100 credit · Isaacus · Wiro · Render holiday $15 · Devin $200.
Also standing unverified cards in the data: `is-a.dev` subdomain, ElevenLabs Free (reported 10k credits/mo, official page not retrieved).

## Token-saving (iman's standing preference)

Batch searches; reuse existing entries; re-verify only changed/expiring offers + a rotating slice per scan;
scripts over repeated model calls; one commit per scan; report only S/A/expiring. He adds jobs, you manage the queue —
brief status first, live-vs-pushed-vs-blocked clearly separated, correct wrong figures openly.

## Scan history

- 2026-12-28 launch: 43 offers. Scans that day → 55 (Unstructured/Speechmatics/Voyage/AssemblyAI/Deepgram/Linkup/Workers AI).
- 2026-12-29: 03:31 → 60 (EveryInfra/Together/Mux/fal/Qiniu) · 11:31 → 62 (RunPod/Baseten) · 19:31 → 65 (BytePlus/Novita/Fish Audio).
- Hunter cron removed 2026-12-29 evening at iman's order. This file is the handover.
