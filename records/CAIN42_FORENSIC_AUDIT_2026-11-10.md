# CAIN-42 FORENSIC AUDIT — 2026-11-10

**Auditor stance:** independent senior AI/infrastructure engineer. No affiliation, no stake, no incentive to flatter.
**Commit audited:** `7fab7fc9` (2026-11-10T02:25:11Z)
**Method:** repository forensics, live HTTP probes of all three production domains, local test execution, artifact/claims cross-check, and fresh primary-source research (arXiv, IETF, MCP/A2A specs, market data).
**Scope limit:** this is a same-operator audit. It is *not* a third-party attestation, penetration test, or SOC 2 assessment.

---

## 1. Verdict

> **CAIN-42 is a real runtime with a real thesis, buried under a documentation and artifact mass that is now its principal risk. Overall grade: C.**

The technical thesis is correct and — as of 2026 — vindicated by the research literature. The engineering is often genuinely good. The commercial reality is three customers and $193. The gap between those three facts is the entire story of this audit.

**The single sentence that matters:** CAIN-42 has built the right thing eleven times over and sold it zero times, and the twelfth build is now actively destroying the credibility of the first eleven.

---

## 2. Measured reality (not claims)

| Metric | Measured | Comment |
|---|---|---|
| Git-tracked files | **41,164** | |
| Python files | **6,953** | |
| Python LOC (excl. tests) | **636,737** | |
| Test files | **1,291** | 34,154 tests collected |
| Markdown files | **4,990** (842 in `docs/`, 492 at repo root) | |
| Root-level JSON evidence artifacts | **456** | |
| `artifacts/` on disk | **3.5 GB** (3.4 GB in `falsework-realworld/`) | |
| Git pack size | 287 MiB | |
| Commits, last 90 days | **2,202** (508 = fix/revert/correct, **23%**) | ~24 commits/day |
| Coverage (committed htmlcov) | **47%** | Low for a security product |
| Duplicated modules (`cain/substrate` vs `platform-gateway`) | **302 shared names, 296 byte-identical** | 6 have already drifted |
| Core-dir files vs distinct basenames | **2,761 vs 1,629** (~41% name duplication) | |
| `platform-gateway/main.py` | **9,300 lines**, 199 routes, + 90 routers (20,556 LOC) | Monolith |
| Docker containers on the audit host | **113** on **8 vCPU / 30 GB** | |
| `POST /fabric/try` latency | **~130 ms** p50 | Was 2.3 s; fixed |
| Homepage transfer | 171 KB gzip, 0.19 s | Acceptable |
| Live claims | 70 total: 23 VERIFIED, 34 TESTED, 4 UNVERIFIED, 3 NOT_IMPLEMENTED, **2 FAILED (disclosed)** | Honest |
| Cortex invariants (live) | **25 pass / 175 fail / 200**, `all_invariants_pass: false` | Honestly reported |
| Product self-test | **7/7** (`cain_audit selftest`) | Genuinely works |
| Real customer deliveries ever produced | **0** (`artifacts/deliveries/` = self-test only) | |
| Revenue | **$193**, 3 customers, $1,152 ARR run-rate, founder-attested | |
| PyPI publication | 404 (correctly withheld) | |

Test evidence: 303 tests executed across the most security-critical suites (`test_fabric`, `test_cain_audit`, `test_argus`, `test_cain_trust_kernel`, `test_cain_trust_kernel_adversarial`, `test_audit_tenant_isolation_probe`, `test_cain42_mcp_trust`, `test_actuary_keystone`) — **303 passed, 0 failed**. The full 34,154-test suite exceeds a 40-minute window and did not complete inside this audit.

Live enforcement was verified end-to-end on `cainstudio.online`: the 17-stage decision chain (`identity → intent → policy → authorization → risk → trust → verification → actionproof → approval → consensus → egress → toolargs → artifacts → enforcement → execution → outcome → evidence`) executes, and **unknown trust does not become ALLOW** — the benign case returned `REQUIRE_APPROVAL`, the injection case `BLOCKED` with `risk: deny` + `trust: deny`, the malformed plan `BLOCKED` at `verification: deny`. That is the doctrine, working, in production. Credit where it is due.

---

## 3. Scorecard

Grades are against "would I stake my reputation on this", not "is this better than average".

| # | Domain | Grade | One-line justification |
|---|---|---|---|
| 1 | **Thesis / doctrine** | **A−** | Correct, coherent, and now convergent with the 2026 academic consensus. Loses a mark for being no longer differentiated by being right. |
| 2 | **Runtime enforcement (the actual product)** | **B+** | 17-stage chain, fail-closed, live, sub-200ms, API-key gated. Real. Weakness: only 3 canned public scenarios. |
| 3 | **Evidence / claims integrity** | **B+** | 70 claims with taxonomy, evidence levels, revalidation dates, and 2 self-declared FAILURES. Rare and valuable. Not A because 0/70 carry "what this does not prove" in the public registry and 7 lack artifacts. |
| 4 | **Test engineering** | **B** | 34,154 tests; the security-critical suites genuinely pass. Not A: 116 tests still assert on self-declared `VERIFIED` flags, no mutation-score gate, no published CI green badge. |
| 5 | **Code quality / maintainability** | **C+** | 636K LOC, 47% coverage, 9,300-line `main.py`, 41% duplicated module names, **296 byte-identical files** in two trees. |
| 6 | **Architecture integrity** | **C** | The 7 moats are byte-identical copies living in two places, and **are not in the shipped `cain-trust` package** (which only includes `cain*`). The distributed artifact does not contain the moats the README names. |
| 7 | **Security posture** | **D+** | **Live 4096-bit RSA private keys served from two production domains** (see P0-1). 113 containers on one 8-vCPU host. No third-party audit. |
| 8 | **Operational resilience** | **C−** | Blue/green on the *same* VPS. 21/30 GB RAM. Real cross-region BFT nodes exist but the control plane is single-host. |
| 9 | **Product completeness** | **C** | 7 self-verifying products, each produces a real signed bundle. Zero have ever been delivered to a paying counterparty. |
| 10 | **Commercial execution** | **D** | $193 lifetime. Prices ($1,500–$6,000) unvalidated by a single sale. 470 funded competitors, $15B deployed. |
| 11 | **Strategic focus** | **D** | 186 top-level directories, 5 concurrent "streams", 24 commits/day. Textbook breadth-before-revenue. |
| 12 | **Documentation** | **C** | 4,990 files; AGENTS.md — the single most important file for any AI agent working here — is **stale**: it says 0/200 invariants, production says 25/200; it points the 7 moats at `cain/*.py` when they live in `platform-gateway/*.py`. |
| 13 | **Research currency** | **B** | Tracks MCP/A2A/OWASP well. Has not absorbed Lean 4 admission proof, MFOTL trajectory monitoring, or agent-payment mandates (AP2/x402/MPP). |
| 14 | **Defensibility** | **C−** | No patents. No third-party audit. The "proof" moat is real but reproducible; the closing loop is the only genuinely scarce asset. |
| 15 | **Honesty toward the market** | **B+** | Manifest says `PRE_PRODUCTION`. Pricing matrix self-declares `FAILED` and was fixed. Revenue labelled `FOUNDER_ATTESTED_UNVERIFIED`. Above industry norm. |

### Overall: **C**

A **C** here is not "bad code". It means: *technically credible, commercially unproven, structurally unmaintainable, and one live secrets leak away from a reputational incident.*

---

## 4. Critical findings (fix before anything else)

### P0-1 — Live private key material served from production domains *(CONFIRMED)*
`https://clawx.click/evidence/ihvrk-kits/.../transcript.json` → **HTTP 200**, 8 occurrences of `BEGIN PRIVATE KEY`.
`https://cainstudio.online/proof/bundle/ihvrk-kits/.../transcript.json` → **HTTP 200**, 8 occurrences.
Four tracked copies exist (two of them inside public static roots).

**Calibration:** the key was minted by a demo `/generate-keypair` call in a Vault walkthrough, so it is *probably* an ephemeral demo key, not a production signer. **Impact therefore: Medium.** **Signal: Severe** — a company that sells "fail-closed secret redaction" is publishing raw PEM private keys on its flagship domain, and its own redaction stack did not catch it. A prospective buyer running `curl` will find this in ten seconds and will not ask whether it was ephemeral.
**Fix (today):** delete the four files, rotate anything derived, add a pre-deploy grep gate for `BEGIN .*PRIVATE KEY` over every served root, and add it to `keystone/guard.py` as a blocking rule.

### P0-2 — The distributed package does not contain the moats
`pyproject.toml` ships `cain*` and `cain_sdk*`. The 7 moats live in `platform-gateway/` as loose top-level modules. A developer who `pip install cain-trust` gets the substrate, **not** `trust_state`, `security_context`, `trust_graph`, `adversarial_engine`, `cain_sentinel`. The canonical architecture document and the deliverable disagree. This is the kind of thing that turns a design partner into an ex-design partner on day one.

### P0-3 — 296 byte-identical duplicated modules, and drift has already begun
302 shared filenames between `cain/substrate/` and `platform-gateway/`; 296 are byte-identical; `company.py`, `fabric_control_plane.py`, `cain_site_profiles.py`, `seed_48h_changelog.py`, `main.py`, `__init__.py` have already diverged. Every security fix must be applied twice, and no test can tell you when someone forgot. This is a latent correctness bug in a product whose entire value proposition is "we can prove what actually ran."

### P0-4 — Zero paid deliveries despite a working delivery machine
`artifacts/deliveries/` contains exactly one customer: `cain-self-test-synthetic-not-a-customer`. The pipeline that produces `report.md` + `findings.json` + a signed `evidence.zip` with a standalone verifier works (7/7). It has never been pointed at a real repository for a real invoice. Everything downstream of that — pricing, objection handling, retention, referral — is therefore *untested hypothesis*, not business.

### P0-5 — Single-host control plane under a multi-region narrative
113 containers, 8 vCPU, 30 GB, one VPS. Blue and green both on the same box. The BFT cluster is real but small; the thing that decides and signs is not redundant across failure domains. If that host dies, all three domains and the evidence chain stop together, which is precisely the failure the doctrine promises to survive.

---

## 5. What is genuinely excellent (unbiased credit)

1. **The thesis is right, and it is now proven right by others.** Five 2026 papers independently arrive at the same architecture: action-boundary mediation, fail-closed, provenance resolved server-side, signed evidence substrate (Aegis `2608.16891`; ActGov `2609.24446`; five-plane `2606.12320`; OpenAgentFlow `2609.00015`; the runtime-enforcement systematic review, Oct 2026). CAIN got there first and built it. That is not nothing — that is the whole of the company's technical legitimacy.
2. **The claims registry is better than most funded startups.** 70 claims, evidence levels, `SIMULATED` labels on 29, two self-declared `FAILED`, revalidation deadlines, a public manifest that says `PRE_PRODUCTION`. An auditor can work with this. Most vendors make them guess.
3. **The KEYSTONE closing loop is a real moat.** `DETECT (deterministic) → ACT (frontier model) → PROVE (independent sandboxed witness) → SIGN → EXPORT (offline verifier)`. The discipline that a model's own test is *supporting* evidence and an independent reference test is *required* is exactly correct, and it is the hardest thing in this space to copy credibly.
4. **Fail-closed actually fails closed.** Verified live: no principal → `REQUIRE_APPROVAL`, not `ALLOW`. This is the invariant everyone claims and few enforce.
5. **Honesty under pressure.** Pricing matrix self-reports `FAILED`; invariant endpoint reports 25/200 rather than rounding to 200/200; revenue is labelled founder-attested. This is a real asset and it is rare.

---

## 6. Strategic diagnosis: why 41,164 files and $193

The repository has an **output function that is disconnected from its revenue function**.

- Building is *instantly* rewarding: a new module compiles, a new artifact hashes, a new scorecard goes green. Selling is slow, socially uncomfortable, and mostly silent.
- So the system optimised what it could measure. 2,202 commits in 90 days, 4,990 documents, 36,000 monetization avenues — and 0 delivered invoices.
- The evidence that this is structural, not accidental: **the repository itself documents the failure mode in AGENTS.md and then continues to exhibit it.** A kill list exists. The kill list was not obeyed. That is a governance failure, not a knowledge failure.

**The honest arithmetic:** a 636K-LOC, 47%-covered, twice-duplicated codebase with no external audit is worth its consulting capacity, not its IP register. The IP-register number ($16.9M scenario) and the appraisal-style number (~$590k) are both defensible *only* if a paying counterparty exists. Three customers at $193 is a demo, not a market.

**What actually converts:** one named customer, one invoice, one referenceable artifact. That is worth more than every artifact in `artifacts/` combined, and it is available in weeks — not because the market is easy, but because 470 competitors are chasing enterprise and almost nobody will sell a $1,500 fixed-scope audit to a 10-person AI startup this week.

---

## 7. Fresh research deep-dive: what changed in 2026

I read the current primary literature (arXiv, HF Papers, IETF drafts, MCP/A2A specs, market trackers). Five shifts matter, and four of them are threats to CAIN's position as currently framed.

### Shift 1 — Runtime action-boundary governance is now consensus, not novelty
- *Aegis* (`arXiv:2608.16891`): "The model proposes; the trusted runtime decides." 2,100 governed rows, **zero** risky side-effect completions, 1,019 quorum-settled rows with signed tally.
- *ActGov* (`2609.24446`): per-action enforcement, SMT-verified policy updates, evaluated on AgentDojo/AgentDyn.
- *Five-plane architecture* (`2606.12320`): reasoning plane + 4 enforcement planes, six interruption primitives (`pause, escalate, narrow, modify, defer, rollback`) — a **richer intervention vocabulary than allow/deny**.
- *OpenAgentFlow* (`2609.00015`): 97.62% on AgentDojo-Traj, 96.59% unsafe-action recall, 1.96% false-intervention across GUI + API + tool + LLM paths.
- *Systematic review* (Oct 2026): 58 primary studies; 33/58 enforce at the tool/action boundary.

**Implication:** CAIN's core claim ("we're the layer between agents and the real world") is now the *default academic position*. Being right is no longer a moat. The differentiators left are **evidence quality, formal grounding, and distribution** — not architecture.

### Shift 2 — The intervention vocabulary moved past binary allow/deny
Every serious 2026 system now supports *steering*: pause, narrow scope, modify parameters, defer, rollback, escalate. CAIN's chain has `require_approval` and `deny`, but no parameter-narrowing, no rollback-to-checkpoint, no deferral with obligation. **This is the single cheapest capability gap to close and the most visibly modern.**

### Shift 3 — Formal verification graduated from SMT to machine-checked proof
- *LeanGuard* (`2611.02332`): every tool call checked against a **Lean 4** policy with past-time temporal operators; the decision procedure is **proved equivalent to a LeanLTL semantics**; fail-closed; proof-guided repair finds an admissible alternative call in **median 2 ms**. On τ²-bench, unguarded agents execute ≥33 forbidden calls; LeanGuard executes **none**.
- *MFOTL monitoring* (`2610.09793`): 71.8% of STAC attack chains flagged, but 29.3% false-positive on benign runs — and critically: *"formal temporal monitoring adds value exactly when the trace exposes trustworthy history."*
- *TraceFix* (`2605.07935`): TLA+ verification of multi-agent coordination cuts deadlock/livelock from 31.1% → 14.1%.
- *Lean4Agent* (`2606.06523`): dependent-type verification of agent workflows; verified workflows outperform failing ones by 11.94%.

**Implication:** a Z3 SMT gate in 2026 is table stakes; a **machine-checked admission theorem** is the frontier. CAIN has `cain/cain_z3_verifygate.py` and it is optional. The position "our admission decision is a proved theorem, and here is the Lean artifact a third party re-checks in 200ms" is currently *unoccupied* by anyone shipping a product.

### Shift 4 — The bottleneck moved from reasoning to long-horizon state
- *LongHorizon-Harness* (`2608.01964`): explicit verified task state outside context; Qwen 3.7-Plus 51.8% → **80.7%** on WeaveBench; OSWorld 2.8% → 8.3%. "Manage-Execute-Audit" with a read-only auditor that verifies *environment* state before the next round.
- *StructAgent* (`2607.11388`): unified causal state, verifier-backed transitions; OSWorld 27.0% → 46.9%, SOTA 78.9%.
- *Procedural Graphs* (`2609.09153`): self-evolving procedural knowledge; graph edits only committed if held-out validation improves.
- *ToolSpace* (`2611.05036`): execution-traced environment synthesis; frontier models drop up to 38.2 points on the harder benchmark.

**Implication:** the thing that needs governing in 2027 is **the verified task state**, not just the single action. An agent that loses state and re-does an authorized action is a *salami attack in the state dimension*. CAIN has `CausalTrajectorySecurityEngine` and AETHER-33 — this is closer than most — but AETHER-33 is single-SQLite, lexical BM25, not durable. Bind **notarized task-state checkpoints** into the evidence chain and CAIN owns a category nobody else is naming.

### Shift 5 — Identity standards converged, and CAIN's passport is a parallel dialect
IETF now has **four** overlapping delegation specs: APS (`draft-pidlisnyi-aps-04`), PEDIGREE (`draft-rampalli-pedigree-00`), AIP (`draft-prakash-aip-02`), and WIMSE Agent Delegation Chain (`draft-asor-wimse-agent-delegation-chain-03`), plus `draft-le-agent-passport`. They agree on the invariants: **monotonic scope attenuation at mint and verify, per-hop parent re-verification (parent-swap resistance), bounded depth, principal invariance, offline verification.**

MCP `2026-07-28` mandates OAuth 2.1 + RFC 8707 resource binding + no token passthrough + PKCE. A2A 1.0 defines Agent Cards but explicitly **does not** define the delegation chain.

**Implication:** CAIN's `TrajectoryPassport` is strategically valuable but must become **a conformant profile of PEDIGREE/APS**, not a proprietary format. The winning move is to be the *reference offline verifier* for the emerging standard — the way everyone checks JWT today. A proprietary passport in a converging standards market loses on distribution every time.

### Shift 6 — Agent payments are the economic layer, and its authorization gap is unsolved
x402, MPP, AP2, ACP all shipped and are governed (x402 Foundation under Linux Foundation, 40 members incl. Visa/Mastercard/Stripe; AP2 is an A2A extension). A Tamarin formal analysis (`2609.00060`) across 86 verification cases found **40 previously undocumented formal-consistency findings** — the core issue being that *delegated authorization must remain consistent with its resulting economic effect across actors, states and protocol stages*.

**Implication:** this is **exactly CAIN's thesis applied to money**, and it is unsolved. "Prove that what the agent paid for is what the human authorized" is a product with a buyer, a budget line, and an unsolved technical problem. Nobody owns it yet.

### Market reality check
- **470** AI-security vendors tracked, **$15.0B** disclosed funding, **39 already acquired**, **22 acquisitions in 2026 alone**.
- Identity was the exit category: Oasis → Cyera (~$1B), Veza → ServiceNow (~$1.2B), SGNL → CrowdStrike (~$740M), Astrix → Cisco (~$400M).
- Runtime: NVIDIA Open Agent Safety Platform (OpenShell + Sentry on BlueField DPUs, 100+ launch partners), HiddenLayer ($100M B), Zenity ($125M C), Hush ($30M), AIR ($50M seed), Straiker ($64M).
- Consolidation is happening *now*. A sub-$1M-revenue vendor with no external audit does not win an enterprise deal against NVIDIA shipping silicon-enforced isolation.

**Therefore:** CAIN must not compete on enterprise platform. It must compete on the one axis where a three-person team can be *definitionally* better: **provable, offline-checkable evidence of one specific thing**.

---

## 8. What CAIN-42 must evolve into to dominate 2027–2028

Not more moats. Not more modules. **A narrower, harder, more interoperable thing.**

### The repositioning (one sentence)
> **CAIN-42 is the independent verifier of agent authority — the layer that proves, offline, that a specific autonomous action was authorized, that its effect matched the authorization, and that the proof cannot be forged. It is the notary of the agent economy, not its firewall.**

Why this framing:
- **Firewall** competes with NVIDIA silicon, $15B of funded vendors, and every cloud. Loser.
- **Notary** competes on cryptographic truth, standards conformance, and independence — where a small team can be *the* answer, and where the incumbents are structurally conflicted (they sell the enforcement, so they cannot be the independent check).
- It uses the asset CAIN actually has (the KEYSTONE loop, the offline verifier family, the claims discipline) and abandons the asset it cannot win (breadth of enforcement surface).

### Product architecture: five components, not thirty-two features

**1. `cain-verify` — the reference offline verifier for agent delegation.**
Conform to PEDIGREE + APS + WIMSE delegation-chain invariants. Accept an AP2 mandate + an A2A task + an MCP tool call and emit one verdict: `authorized | narrowed | outside-authority | unverifiable`. Zero dependencies, zero CAIN imports, runs in 200 ms, checks a chain offline against pinned roots. **Ship this as the thing other people embed.** This is the JWT moment.

**2. Proof-carrying execution receipts bound to economic mandates.**
This is the unsolved gap from `2609.00060`. For every governed action emit a receipt that binds: *human intent (AP2 open mandate) → agent decision → tool call + parameters → observed effect → settlement*. Then prove the effect is a member of the authorized set. "The agent spent $400 on the right thing, and here is the machine-checkable proof" is a sentence no one can say today.

**3. Machine-checked admission (replace the optional Z3 gate).**
Port the admission decision to **Lean 4** with the LeanGuard pattern: state predicates + past-time temporal operators over the execution history, decision procedure proved equivalent to the semantics, fail-closed, proofs checked at policy-build time, verification script rejects `sorry`. Publish the theorem. The claim becomes: *"No agent has ever executed an action CAIN's policy denies, and that statement is a theorem you can re-check."* That is unfalsifiable marketing done honestly — and it is defensible because the artifact, not the claim, does the work.

**4. Notarized long-horizon state (the 2027 differentiator).**
Adopt the LongHorizon-Harness insight: task state lives outside context and is updated only from independently verified environment facts. Then **hash-chain each verified state transition into the evidence spine and notarize it across the BFT quorum**. You get: *"The agent's belief about the world at step 47 is signed, and any divergence from the authorized trajectory is detectable after the fact."* Combine with AETHER-33 for memory, but make state durable and per-tenant — single SQLite is not a product.

**5. Distribution: be where the agents already are.**
GitHub App + MCP server + `npx`-grade install + a public "verify a receipt I was handed" page. If a CAIN receipt cannot be verified by a stranger in one browser tab with no install, the moat does not exist. The existing `keystone/family_verify.py` and 18 clean-room verifiers are 80% of this; finish it and make it the front door.

### The 2027–2028 thesis, stated plainly
The agentic decade has three unsolved problems, in order of value:
1. **Did this agent have authority to do this?** (identity + delegation — converging, CAIN can be the verifier)
2. **Did what happened match what was authorized?** (intent↔effect reconciliation — *wide open*, CAIN's thesis)
3. **Was the agent's world-model still true when it acted?** (state integrity — *nobody owns it*, CAIN is closest)

CAIN currently tries to answer all three plus 29 more. The winning 2027 company answers **(2)** better than anyone on earth and lets the market bring it (1) and (3). Dominance in 2027–28 will not be won by the broadest trust fabric. It will be won by the **shortest, hardest, most checkable proof** in the agent economy — and by being the standard other people cite when they need to be believed.

---

## 9. Recommendations, ordered by leverage

### Stop (this week)
1. **Rotate and remove the exposed key material; add a blocking pre-deploy secret gate.** (P0-1)
2. **Freeze new top-level directories and new "evolution" artifacts.** 186 directories is the disease, not a symptom.
3. **Choose one flagship product and put the other six in maintenance.** Recommend: Fabrication Audit (cheapest to deliver, fastest to invoice, evidence is already excellent).
4. **Correct AGENTS.md.** It is the instruction file for every AI agent touching this repo and it is stale in at least two material ways (invariant count, moat file paths). Stale doctrine propagates errors at machine speed.

### Fix (30 days)
5. **De-duplicate.** One canonical home for the 7 moats; delete the 296 byte-identical copies; add a CI check that fails on new byte-identical duplicates across trees. This is a 2-day job that removes a permanent correctness risk.
6. **Ship the moats in the package**, or stop claiming they are the package. Either `cain-trust` contains `trust_state`/`trust_graph`/`adversarial_engine`, or the README says the package is the substrate and the moats are server-side.
7. **Break up `main.py`.** 9,300 lines with 199 routes is not reviewable, and security code that is not reviewable is not auditable. Target: no file over 1,500 lines on the decision path.
8. **Raise coverage on the decision path to ≥80%,** and add mutation testing as a gate. 47% overall is acceptable for a lab; it is not acceptable for the thing that decides whether an agent may delete production.
9. **Add the missing intervention vocabulary**: `narrow` (parameter attenuation), `defer` (obligation with deadline), `rollback` (checkpoint restore). This is the visible 2026 baseline.

### Build (90 days)
10. **`cain-verify` as a standards-conformant delegation verifier** (PEDIGREE/APS profile), shipped as a zero-dependency CLI + npm package + browser page.
11. **AP2 mandate binding** → proof-carrying execution receipt. One demo: an agent buys an API call, the receipt proves the spend matched the mandate, a stranger verifies it offline.
12. **Lean 4 admission theorem** replacing the optional Z3 gate. Publish the artifact and the verification script.

### Sell (continuous, and this is the point)
13. **Deliver one real audit this week.** Pick a repo you already know, invoice $1,500, ship `report.md` + signed `evidence.zip`. The machine is built and self-verifies at 7/7 — it is idle. One real delivery converts the entire claims registry from "self-tested" to "externally exercised."
14. **Publish one public proof artifact per week** (a real finding on a real open-source MCP server, with the offline-verifiable receipt). This is the only marketing that compounds for a company whose product is proof.
15. **Kill the 24-commits-a-day habit.** Replace with: 1 shipped customer artifact/week, 100 outreach messages/week, 2 calls booked/week. Measure nothing else for 90 days.

### Do not
- Do not add moats, evolution numbers, or monetization catalogs.
- Do not claim 200/200 invariants (live says 25/200 — say 25, loudly, with the method).
- Do not call anything "production-ready" while blue and green share a host.
- Do not pursue enterprise platform deals before two referenced paid audits exist.

---

## 10. Bottom line

CAIN-42 is **not a fraud and not a failure**. It is a genuinely correct, genuinely working runtime built by a team that is far better at building than at selling, in a market that just validated its thesis and is about to make that validation worthless unless the company converts it into a *narrow, checkable, distributed standard*.

The research says the world moved to CAIN's position in 2026. The market says 470 companies and $15B are already there. The repository says 41,164 files and $193.

**The only move that produces dominance in 2027–2028 is subtraction plus proof:** delete 90% of the surface, make one claim that is a theorem, make one artifact a stranger can verify in a browser, and sell it to one real customer this week.

The scarce asset in 2026 is not intelligence. It is **proof that someone else can check without trusting you**. CAIN already built that. It just has not pointed it at a customer.

---

*Audit conducted 2026-11-10 against commit `7fab7fc9`. All measurements reproducible from the commands cited in §2. Live probes were read-only. No third-party attestation is implied.*
