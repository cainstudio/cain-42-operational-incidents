# PROOFLOOP forensic audit: customers, demand, grade (2026-11-08)

Scope: is any PROOFLOOP customer having an A+++ experience, are buyers getting what they paid for, is there any interest, and what is blocking revenue.
Method: read-only checks of the live host, order store, sales-office state, gateway logs, the live ledger, and the public verifier run from an empty directory. No Stripe API read (the harness blocks it). The owner should check the Stripe dashboard.

## Bottom line

**PROOFLOOP has zero customers. No one has paid, ordered, or replied.** There is no customer experience to grade, so it cannot be A+++. The technology is strong. The business has not started, because no one has been asked to buy.

## Evidence

| Question | Finding | Source |
|---|---|---|
| Paid orders | **0.** The order directory has never existed, so no order was ever created. | `/root/.keystone/orders` absent |
| Order intake attempts | **0** `POST /loop/orders` in the retained logs | journald, both gateway instances (only ~13 h retained, since 2026-11-08 05:17Z) |
| Outreach sent | **0 sent, 0 replies, 0 paid ($0)** of 4,106 repos scanned; 57 drafts waiting for approval since 11-06/07 | `artifacts/proofloop-sales/digests/digest-20261108T140416Z.txt` |
| Owner alerts | **Never emailed.** `SMTP_PASSWORD` is still empty, so a real order would only reach a local log | `artifacts/proofloop-sales/mail.env`, `digest.log` |
| Verified fixes ever produced | 11 ledger records; 2 meet the v2 standard; **both are internal `customer:live-probe` runs** (the public sample) | `/app/data/keystone/ledger.jsonl` |
| Visitor interest | Traffic to PROOFLOOP assets in the log window: ~67 hits from our own server, 22 from one mobile IP (probably the owner), the rest single hits from crawler ranges (Meta 57.141.x, OVH 51.81.x). No user-agent or referrer logging exists, so real humans can't be separated from bots. | journald |
| Earlier revenue | The founder-attested $193 / 3 customers and the $115 lifetime Stripe total (10-25) **came before PROOFLOOP existed (named 11-06)**. None of it is PROOFLOOP revenue. | memory, AGENTS.md |

**Interest: none measurable.** Calling it "deadsville" is fair. It isn't dead from rejection, though. **Nobody has been asked.**

## What works (verified today)

- `curl -fsSLO https://cainstudio.online/verify_proofloop.py && python3 -I verify_proofloop.py` passed **7/7** from an empty directory: signature, tamper detection, independent test (fails on the original, passes on the fix), quorum receipt NOTARIZED, Sigstore Rekor anchor.
- Buyer pages return 200 on all 3 sites (`/loop-paid.html`, `/loop-order.html`, `/keystone-loop.html`).
- Daily self-check has passed 7/7 for 2 consecutive days.

## What is broken or missing

1. **No outreach has gone out.** By design the system never sends automatically. The human send step has not happened in 2+ days.
2. **SMTP password missing.** A real buyer's order would not reach the owner's inbox.
3. **Stripe redirect not verified.** If the $500 payment link doesn't redirect to `/loop-paid.html`, a buyer pays and lands on Stripe's generic page with no next step. The owner needs to run `scripts/falsework/stripe_pilot_redirect.py` and check it.
4. **Deliveries unanchored by default.** `CAIN_API_KEY` is not set in the operator shell, so the "notarized" promise needs `--allow-unanchored` or it blocks delivery.
5. **$149 offer is a mailto link**, not a checkout.
6. **The bounty page returns 404 on clawx.click.**
7. **Lead quality is weak.** 47 of the 60 drafted leads are repos with fewer than 50 stars. Most findings are `secret_compare_not_constant_time`. A hobby maintainer with a non-constant-time `==` won't pay $500. Measured detector recall on held-out code is 7/15, about half.
8. **More building than selling.** Since 11-06 the commit log is office agents, a bounty, an HF Space self-audit, and verifiers. All of that is more product. The operator-pivot rule in AGENTS.md says building is not selling.

## Grades

| Area | Grade | Why |
|---|---|---|
| Proof and verifiability | **A-** | Anyone can verify it in one command without trusting us, Rekor-anchored. Minus: only 2 current-standard proofs exist, both on our own sample |
| Detector quality | **C+** | About half recall on held-out code, no false alarms; lead findings are mostly minor |
| Buyer path / operations | **C** | Pages and intake work; alerts, Stripe redirect, and anchoring are still owner-blocked |
| Sales and distribution | **F** | 0 messages sent |
| Customer experience | **N/A** | No customers |
| **Overall as a business** | **D+** | Working product, no market contact |

## What it will take to make money

In order. Stop new building until step 4 produces a payment.

1. **Today, owner, about 30 minutes:** put a Gmail app password into `SMTP_PASSWORD`. Run `stripe_pilot_redirect.py --apply` and make one $0.50 test purchase end to end. Export `CAIN_API_KEY`.
2. **Give before you ask.** Pick the 5 strongest real findings. CRITICAL `rng_fabrication` cases (e.g. a service returning `0.95 + random()` as "train_accuracy") are the best. Open a **free upstream PR** with the proved fix and the signed bundle link. A merged PR is a public case study, and the paid offer has none today.
3. **Retarget buyers.** Funded companies shipping agents or MCP servers, not 3-star repos. Send 20 personal LinkedIn or email messages a week to CTOs and heads of engineering. Each one gets a free scan of *their* public repo and one finding they can check.
4. **Send by hand, every day.** Approve and send 10 of the waiting drafts after opening each finding line. Rewrite the first sentence personally. Cold email from Gmail that says "your code has a bug, pay $500" reads like bug-bounty begging. Lead with the free fix.
5. **Price for the first yes.** Make the $149 "prove any fix" a real Stripe checkout. Keep $500 as the pilot.
6. **Weekly scoreboard:** messages sent, replies, calls, paid. Don't count repos scanned or leads triaged.

**What holds PROOFLOOP back is not the proof. It is that no buyer has ever been contacted.** The first $149–$500 will come from the first 50–100 personal messages and a handful of free merged PRs, not from another feature.

## Fixes made later on 2026-11-08 (same session)

- **Bounty page 404 on clawx.click:** fixed (it now forwards to cainstudio.online). Verified live: HTTP 200.
- **Deliveries unanchored when `CAIN_API_KEY` isn't exported:** `keystone/notary.py` now falls back to `CAIN_API_KEY=` in the root-only operator `.env`. Tests can't read it (`tests/conftest.py` sets `KEYSTONE_ENV_FILE`). New `tests/test_keystone_anchor_key_resolve.py`; 56 related tests pass. Not yet confirmed: whether that key is accepted by `/api/v1/quorum/notarize`. The first real anchor will show it.
- **Send pack:** `24-hours/PROOFLOOP-SEND-PACK-2026-11-08.md`. 5 ranked leads with free-fix-first messages, and weak hashed-password leads dropped.
- Still the owner's to do: `SMTP_PASSWORD`, the Stripe redirect plus a test purchase, a $149 Stripe checkout, and **sending**.
