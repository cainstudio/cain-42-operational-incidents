# CAIN-42 Ecosystem: Forensic Audit, Grade, and Maximum-Revenue Strategy

Date: 2026-11-10. Uncommitted working file. Reproduce the numbers with `python3 scripts/business/adoption_report.py --stripe` (after sourcing `.env`) and the git commands in section 1.

CAIN-42 is a Byzantine trust fabric. This audit asks one question: how much money can that fabric make, and what is stopping it?

---

## 1. Measured facts (2026-11-10)

| Measure | Value | Source |
|---|---|---|
| Commits, all time | 2,214 | `git log` |
| Commits since 2026-10-10 | 1,139 | `git log --since` |
| Commits in the last 7 days | 253 | `git log --since=2026-11-03` |
| Tracked files | 41,217 | `git ls-files` |
| Tracked Python | ~2.0M lines | `git ls-files '*.py'` |
| Microservices | 43 dirs in `cain-microservices/` | `ls` |
| Test files | 1,027 in `tests/` | `ls` |
| **Stripe money collected, ever** | **$115** (live mode) | Stripe API |
| **Paying customers ever (Stripe)** | **2** | Stripe API |
| **Active subscriptions / MRR** | **1 / $19** | Stripe API |
| Failed charges | 9 | Stripe API |
| Accounts | 76 total, 72 test, 4 real | `cainaccounts.db` |
| API keys | 251; 1 with a paid subscription; 137 without an email | `billing.db` |
| API use, last 7 days | 3,281 calls from 14 keys; 2 keys used on 3+ days | `billing.db` |
| Sales pipeline | 1,847 leads, **all at `drafted`, 0 sent** | `artifacts/workstation/sales-pipeline.json` |
| PROOFLOOP orders | directory `/root/.keystone/orders` does not exist | filesystem |
| Real visitors pressing a product button (12 h) | 16 IPs | journald |

The founder-attested $193 / 3 customers is not all in Stripe; Stripe shows $115 / 2.

## 2. Grades

| Area | Grade | Basis |
|---|---|---|
| Engineering breadth and invention | **A-** | Real PBFT cluster on 4 hosts in 4 regions, Ed25519/Merkle evidence spine, offline verifiers, FALSEWORK→KEYSTONE→PROOFLOOP proof loop, polyglot witnesses. Rare for a team of three. |
| Engineering depth and consistency | **C+** | Strong cores sit beside prototypes, simulated paths and dead modules. External review 10-30 scored claim integrity C+ (2.35/4). Several catalog items were removed as fake on 10-26 (315 → 268). |
| Operations and reliability | **C-** | No 72-hour soak has ever passed (best 55.1 h); Traefik OOM outages; a `ufw reload` outage on 10-17; deploys depend on the owner running scripts by hand; SMTP password empty; `firmeai.com` had no MX record. |
| Claim integrity | **C** | Improving, but AGENTS.md still says the 72-hour soak "PASSED & VERIFIED" and carries a $16.3M–$32.4M register next to a $590k fair-market estimate. A buyer's diligence finds this in the first hour and discounts everything else. |
| Focus | **F** | 253 commits last week, 0 sales messages sent. 8,324 "monetization avenues", 504 revenue paths, 268 catalog products, 50 proof-factory products. AGENTS.md already names this failure ("confusing building with selling") and the pattern continued. |
| Commercial execution | **F** | $115 lifetime, $19 MRR, 1,847 drafted leads, 0 sent, 0 orders. |
| **Overall** | **D+** | A strong technical asset with almost no commercial proof. Value now depends on distribution, not on more code. |

## 3. What the codebase is worth today

- Asset sale or acqui-hire of code alone: **$150k–$600k**. The repo's own fair-market estimate is ~$590k (range $300k–$1M); comparable pre-revenue security codebases trade low because a buyer pays for customers and team, not lines of code. 2M lines without customers is a cost to a buyer (maintenance and diligence), not an asset.
- The $16.9M "IP register scenario" is not money. No buyer, investor or appraiser will pay it without revenue, filed patents and an audit. Do not lead with it in any sale or fundraising conversation.

### 3a. Recalculated values (2026-11-10, fair market value)

Method: cost approach (rebuild cost of the parts a buyer would keep, discounted for obsolescence and no customers), market approach (pre-revenue security codebase and acqui-hire sales), income approach ($19 MRR, so near zero). Since the 2026-10-16 appraisal ($590k), the code has grown (PROOFLOOP polyglot witnesses, C/C++ ASan, cockpit), and the commercial evidence has not (Stripe still $115 / 2 payers; 0 PROOFLOOP orders). Net change: roughly flat.

| Item | Point | Range | Notes |
|---|---|---|---|
| Base IP / codebase alone | **≈ $350k** | $150k–$650k | Core worth paying for: PBFT notary + evidence spine, offline verifiers, FALSEWORK/KEYSTONE/PROOFLOOP, MCP scanner. Rebuild ≈ 3–5 engineer-years; buyer pays 25–50% of that without customers. |
| FIRME AI CORPORATION (100% interest) | **≈ $600k** | $300k–$1.1M | IP + brand/domains + live infrastructure + the three-person team + corporate shell. Assumes the Technology Assignment Agreement is **signed**; until then the corporation holds little and the IP still sits with the founder. |
| Founder (Vincent Noriega, 100%) | **≈ $600k on paper** | $300k–$1.1M | Equal to the company value. Realizable today after a 25–35% lack-of-marketability discount: ≈ $400k–$450k. Paper equity, not cash. |

Founder value build-up (2026-11-10): IP ≈ $350k + brand/domains/infrastructure ≈ $50k + team and know-how ≈ $150k + revenue ≈ $2k + corporate shell ≈ $50k = company ≈ $600k; 100% ownership, no known debt or investors, so founder ≈ $600k on paper ($300k–$1.1M); after a 25–35% discount for selling a private stake ≈ $390k–$450k. If the IP assignment stays unsigned, total wealth is unchanged but a buyer applies a ~10–20% title-risk discount.

The internal register v56 reports $17.1M IP / $19.6M company / $19.6M founder. That figure is not a value: it adds a dollar amount for each new commit and has a rule that it "never decreases", so it measures how much was built, not what anyone would pay. Keep it labelled as an internal scenario; do not quote it to buyers, investors, lenders or the IRS.

What moves these numbers (in order of size): paying customers with recurring revenue (each $100k ARR adds roughly $0.5M–$1M at early-stage multiples), an SBIR award, a third-party audit, filed patents, the signed IP assignment.

## 4. Maximum revenue potential (estimate)

These are estimates with stated assumptions, not forecasts. "Max plausible" assumes the plan in section 5 is executed at full effort. "Ceiling" is what the market has paid for companies in this category.

| Horizon | If nothing changes | Realistic with the plan | Max plausible | What has to be true for "max" |
|---|---|---|---|---|
| 90 days | ~$60 | $10k–$30k | **$45k–$75k** | 8–15 paid audits at $1.5k–$5k, 2–4 bounty payouts, 1 retainer started |
| 12 months | ~$250 | $120k–$300k | **$500k–$900k** | 40–80 audits, 8–15 retainers at $1.5k–$4k/mo, one SBIR Phase I ($150k–$275k), self-serve scanner at a few hundred subscribers |
| 36 months | ~$700 | $0.8M–$2M ARR | **$4M–$8M ARR** | One product with repeatable sales (a CI/GitHub-App scanner or MCP gateway), 10–25 staff, SOC 2, 2–5 enterprise contracts at $50k–$250k |
| Exit ceiling | n/a | $5M–$20M (5–10x ARR) | **$100M–$500M** | Strategic acquisition at the scale of 2024–2025 AI-security deals (Protect AI → Palo Alto, Prompt Security → SentinelOne, Lakera → Check Point, CalypsoAI → F5). Those companies had funded teams, enterprise customers and years of distribution. Probability from today: low single digits percent. |

Honest reading: the path to the ceiling exists, and it runs through the 90-day and 12-month rows. Skipping them by building more is the reason the numbers are flat today. The fastest compounding dollars are services revenue that produces public proof, which then supports the product, which then supports a raise or acquisition.

## 5. Strategy for maximum revenue

### Phase 1 (days 1–30): turn the factory on
1. **Freeze new modules.** No new products, catalogs, evolutions or mega-specs for 30 days. The only code allowed: fixes a paying customer needs, and the delivery tool (`cain_audit/`).
2. **Fix the pipes (1 day):** set `SMTP_PASSWORD`, add MX for the sending domain, create a working $1,500 and $500 Stripe payment link, send a test to yourself.
3. **Send.** Hand-review and send 20–30 personalized messages a day from the 1,847 drafted leads (CAN-SPAM compliant, real person signing). Target companies that publish MCP servers or AI agents and have a security page or SOC 2 in progress.
4. **Free proof that sells:** run PROOFLOOP on 20 popular open-source MCP servers and agent frameworks, report real findings responsibly, and open fix PRs. Each accepted fix or CVE is a public reference. This is stream #9 and the best lead source available.
5. **One offer only:** "AI Agent / MCP Security Review with signed, offline-verifiable evidence — $2,500, 48 hours." Every deliverable includes a KEYSTONE-proved fix (upsell $500–$2,500).

### Phase 2 (days 30–120): stack the money
6. **Non-dilutive:** submit one NSF SBIR Phase I (up to ~$305k under the current solicitation; check the cap) and one DoD/AFWERX topic on AI-agent assurance. The BFT notary, offline verifiers and proof loop are a strong technical narrative. Incorporation (done) helps.
7. **Retainers:** after 3 referenced audits, offer the Trust Desk retainer ($1.5k–$4k/mo): monthly re-scan, signed evidence, drift alerts.
8. **Partners:** pitch 3–5 boutique security firms and MSSPs to resell or white-label the audit (revenue share). They have the customers you lack.

### Phase 3 (months 4–12): one product
9. **Productize the thing customers pay for twice.** Most likely a GitHub App / CI check that runs FALSEWORK + MCP scanning and attaches a signed evidence bundle to each PR ($49–$499/mo per repo/org). Distribution through GitHub Marketplace.
10. **Credibility purchases:** a third-party security audit and SOC 2 Type I once revenue covers them. They unlock enterprise deals.
11. **Raise only with traction:** with ~$300k+ ARR or a strong SBIR, a pre-seed/seed of $1M–$3M at $8M–$20M post-money is realistic in this category. Without traction, expect no interest.

### Cut (this raises value)
- **Cut infrastructure cost** to what paying work needs (see `EVOLUTION_48_INFRASTRUCTURE_DECISION.md`, ~$180–$220/mo) without deleting the off-site backups on LAX, MIA and SJC.
- **Prune the public surface:** 268 catalog items and 8,000+ generated pages dilute the one offer. Keep one landing page per sellable offer.
- **Correct AGENTS.md** where it contradicts measured evidence (72-hour soak "PASSED"; register figures beside FMV). Diligence will find it.
- **Stop counting** inventions, avenues and pages. Count messages sent, calls booked, dollars collected.

## 6. Weekly scoreboard (the only metrics that matter)

| Metric | Today | 30-day target | 90-day target |
|---|---|---|---|
| Personalized messages sent | 0 | 400 | 1,500 |
| Calls booked | 0 | 8 | 30 |
| Paid engagements | 0 | 2 | 10 |
| Cash collected (Stripe) | $115 lifetime | +$5k | +$40k |
| Public proof (accepted PRs / CVEs / case studies) | 0 | 5 | 15 |
| New CAIN modules | many | 0 | 0 |

## 7. Limits of this audit
- Revenue and customer data from Stripe and the local databases; off-Stripe payments were not seen.
- Traffic is from ~12 h of journald logs; there is no edge access log.
- No code was changed, deployed or committed. No message was sent.
- Valuation and exit figures are comparables and judgment, not an appraisal.

## 8. Founder at full time (50 h/week): value, revenue, and what to charge

**Value today:** equity ≈ $600k on paper (≈ $390k–$450k if sold now). Separately, earning power: the skills shown in the code (distributed consensus, applied cryptography, AI-agent security) pay roughly $180k–$300k a year in US salary, though without public references they are hard for a buyer to verify. Earning power is not net worth.

**The 50 hours do not change the value by themselves.** Value follows revenue and evidence. The hours matter only if most of them go to selling and delivering.

**Weekly time (50 h):** selling 20 h, paid delivery 20 h, bounties and public proof 8 h, keeping the product working 2 h. Each day (10 h): 2 h outreach before anything else, 2 h calls and demos, 4 h delivery, 1.5 h bounty or open-source fix, 0.5 h scoreboard and admin. Friday: weekly scoreboard.

**Sales funnel (assumptions):** about 100 personal messages a week → 2–4% replies → 2–4 calls → about 25% close → 0.5–1 paid job a week. One person can deliver about one $2.5k–$5k review a week in 20 h.

**12-month revenue at full effort**

| Case | Revenue | Mix |
|---|---|---|
| Low | $40k–$80k | 15–25 reviews, slow start |
| Realistic | $120k–$250k | 35–45 reviews; 3–6 retainers; 2–4 bounties |
| Strong (team of three helping) | $300k–$500k | prices up after references; 8–12 retainers; one SBIR Phase I; one reseller partner |

One person delivering alone caps services at about $250k a year. To go above that, raise prices, let Lena Noriega and Monica Diaz take sales and admin, or turn the review into a product.

**Value after 12 months, if this works:** $150k–$300k revenue with $8k–$20k recurring each month puts the company at about $1M–$3M. A seed round on that traction is typically priced at $8M–$15M, which values the founder's stake at about $6M–$12M after dilution.

**What to charge**

| Offer | Now | After 3 references |
|---|---|---|
| MCP / AI agent security review (fixed fee) | $2,500 | $5,000; deep review $7.5k–$15k |
| Hourly consulting | $150–$200 | $250–$350 |
| Fractional AI-security architect (≈ 1 day/week) | $4k–$6k a month | $6k–$10k a month |
| Proven fix added to a review | $500–$1,500 | $1,500–$2,500 |
| Founder salary from the company | $0 until revenue covers it | $5k–$8k a month once revenue holds; $120k–$180k after a seed round |
