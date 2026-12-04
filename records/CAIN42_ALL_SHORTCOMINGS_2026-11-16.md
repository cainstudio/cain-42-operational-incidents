# CAIN-42 — Complete Shortcoming Register

**Date:** 2026-11-16 (UTC)
**Entity:** FIRME AI CORPORATION
**Scope:** repository, runtime code, live sites, evidence bundles, tests, CI, operations, product, commercial funnel, legal/IP
**Method:** direct inspection and execution; every number below was produced by a command or HTTP request on 2026-11-16. Nothing is inferred from a status document.
**Rule:** a shortcoming is listed only when there is evidence for it. Unverified areas are listed separately in §7, not asserted.

---

> **Remediation batch 1 (same day):** the cluster liveness bug, test bytecode pollution, E77
> unsupported-claim correction, public `verified: true` claims, launchpad/conformance secrets,
> E81-on-serving-branch, package/gateway parity and a 12-check release gate are fixed and
> verified. See `docs/audits/CAIN42-REMEDIATION-STATUS-2026-11-16.md`. The unsigned IP
> assignment and the third-party/time-bound blockers remain; see
> `docs/audits/OWNER-ACTION-BLOCKERS-2026-11-16.md`.

## 0. The answer in one paragraph

CAIN-42 is not short of modules, layers or ambition. It is short of **truth discipline, external validation, distribution, and a clean release**. The strongest engineering asset is the core trust kernel and the Agentic 75 engines. The weakest assets are the published evidence, the commercial funnel, the legal ownership of the IP, and the operational discipline that lets 2,496 files sit uncommitted while a live product is being sold. The single most dangerous fact is that the corporation does not yet own the technology: the Technology Assignment Agreement has blank signature lines.

---

## 1. What was executed for this audit

| Check | Result |
|---|---|
| Core trust-kernel tests (`test_cain_trust_kernel*`, trust-state, adversarial) | **90 passed** |
| E81 package tests (`tests/test_e81_*.py`) | **61 passed** |
| Agentic 75 self-test | **75/75 DELIVERABLE**, verified manifests |
| `cain_audit` delivery self-test | **7/7** products delivered and verified |
| Full test collection | **38,074 tests collected** in 193.6 s |
| `test_cain42_agent_package.py` | **1 failed** (a `.pyc` inside a signed evidence bundle); 4 passed. The stray `.pyc` was removed and the test then passed 5/5; a global `sys.dont_write_bytecode` guard was added to `tests/conftest.py` |
| Cluster status liveness bug | **Confirmed in code**: `get_cluster_status()` counted stored `.state`, not `effective_state()`. Fixed in both copies; tests pass; **not deployed** (gateway restart required) |
| Installed dependency audit (`pip-audit`) | **148 known vulnerabilities in 18 packages** |
| `pip check` | **6 dependency conflicts** |
| Claim-integrity audit | **1 CRITICAL, 3 HIGH** (all E77) |
| Live sites | `cainstudio.online`, `mcpgate.online`, `clawx.click` all HTTP 200 / health 200 |
| Live cluster probe (`/api/v1/live-cluster/status?cluster=cain-mr-03`) | 4/4 reachable, **same_height false, same_view false** at sample time |
| Live demo writes without auth | `POST /api/v1/sandbox/passport/issue` → 200; `POST /api/v1/compliance/worm/export` → 200 |
| TLS | `cainstudio.online` certificate valid 2026-09-20 → **2026-12-19** |
| Ops snapshot | **1 paying customer, $19 MRR, $115 lifetime**; 6 real accounts; 7 real keys; 61 human visitors / 7 d |
| Containers / host | **114 containers**; load **5.8** on 8 vCPU; **15 GB swap fully used**; Docker **65 GB** |
| Working tree | **2,496 changed paths**; 11 GB tree; 775 MB `.git`; 3.7 GB artifacts |

---

## 2. The ten worst shortcomings

1. **The corporation does not own the IP.** The Technology Assignment Agreement has blank signature lines (`docs/legal/FIRME_AI_TECHNOLOGY_ASSIGNMENT_AGREEMENT.md`). A buyer would be buying from an individual, not from FIRME AI CORPORATION.
2. **The Byzantine trust fabric had a real safety failure and the 48-hour soak failed.** `cain-mr-02` produced two conflicting 3-of-4 quorum certificates at sequence 1872339 / view 3437; `node-2` and `node-4` signed both. The incident is open. The 72-hour soak is not established.
3. **Published evidence still contains unsupported claims.** E77 says **80/80 adversarial vectors** with zero scenario records, **410 executed and independently verified tasks** with no per-task rows, and **1,000,411 durable rows** mostly synthetic filler. The claim-integrity gate reports 1 CRITICAL + 3 HIGH.
4. **No third-party assurance.** No security audit, no SOC 2, no ISO 42001, no independent witness, no transparency-log entry. The quorum is vendor-operated.
5. **The commercial funnel does not connect.** **3,284 leads, 0 contactable, $0 contactable pipeline** (nominal $7.46M). PROOFLOOP: **60 drafts, 0 sent, 0 replies, 0 paid**. Live revenue: **1 customer, $19 MRR**.
6. **The release is not reproducible.** **2,496 dirty paths**; E81 code lives on `evolution-81` while the serving branch is `evolution-79`; no clean tag; CI runs small subsets of **38,074** tests.
7. **The product contradicts its own trust thesis.** Public endpoints hardcode `"verified": true` for controls with no per-control evidence (`/api/v1/proof/security`), and an enterprise scorecard marks PBFT and formal invariants `VERIFIED` while the PBFT incident is open.
8. **Security defaults and dependency debt.** A static launchpad bearer token, a hardcoded conformance HMAC secret, a source-visible default memory key in E77, **148 CVEs in 18 installed packages**, and 6 dependency conflicts.
9. **Reliability claims outrun the tests.** One-hour endurance is the maximum; 6/24/72/168 h were not run. No network partition. SQLite single-writer. 1,000 workers blocked; 500 measured maximum. Off-host anchor is the same administrative domain.
10. **Capability is real but small.** Tiny local CPU models (135M–0.5B), **0 remote model calls**, narrow constructed benchmarks, and collaboration that did not beat a single agent (E81: 10/24 vs 10/24, p = 1.0).

---

## 3. Complete register

Severity: **P0** existential/stop-ship · **P1** serious, fix before enterprise sale · **P2** material debt · **P3** hygiene.

### A. Truth, evidence and claims

| ID | Sev | Shortcoming | Evidence / consequence |
|---|---|---|---|
| A1 | P0 | E77 adversarial count is a constant, not a run | `artifacts/e77/...J_security...adversarial_vectors_tested=80`, `scenario_ids=[]`; claim audit CRITICAL |
| A2 | P0 | E77 “410 executed and independently verified” has no per-task execution rows | claim audit HIGH |
| A3 | P0 | 1,000,411 “durable task records” vs 410 executed; most are synthetic filler | claim audit HIGH |
| A4 | P0 | E77 evidence signing keys were generated per build; the “pinned key” claim was false | `scale_clawx_evidence77.py` calls `Ed25519PrivateKey.generate()` |
| A5 | P1 | The false E77 bundle is still publicly downloadable | `clawx-site/evidence/evolution-77-...` and the ZIP |
| A6 | P1 | Claim-integrity gate covers E77 only; E79/E80/E81/homepage not cross-checked | `scripts/audits/claim_integrity_audit.py` |
| A7 | P1 | The offline verifier proves internal consistency, not that the work happened | verifier design; no external witness |
| A8 | P1 | E81 evidence key is self-generated and its fingerprint is not published out of band | E81 `public_key.txt`; verifier `--pinned-key` optional |
| A9 | P1 | No transparency-log entry (Rekor or equivalent) and no independent witness | E81 limitations; `0` witness cosignatures |
| A10 | P1 | No RFC 3161 timestamp on the current evolution bundles | no TSA evidence in E81 |
| A11 | P1 | E77 “1-hour endurance” citation was previously a missing file; current E81 1 h is real but only 1 h | E77 audit trail; E81 endurance.json |
| A12 | P1 | E77 “36/75 transferred” was a slice, not a transfer experiment | audit finding C8; corrected to 0 in later artifacts |
| A13 | P2 | Public memory-benchmark names were used for 5-task internal suites | E77 audit finding C11 |
| A14 | P2 | “75/75 mission-integrated” redefined a smoke test as mission integration | E77 audit finding C7 |
| A15 | P2 | 456 root-level JSON artifacts and 6,392 markdown files; claims and versions are hard to audit | repo count |
| A16 | P2 | Historical pages still contain overclaim wording such as “court-admissible” in archived bundles | live `proof/bundle/...` historical pages |
| A17 | P2 | Evidence catalogs are unsigned listings, not signed claims | `clawx-site/evidence-catalog.json` |
| A18 | P3 | Superseded docs are preserved but not uniformly marked superseded | docs/ and root JSONs |

### B. Security and cryptography

| ID | Sev | Shortcoming | Evidence |
|---|---|---|---|
| B1 | P0 | No third-party security audit or penetration test | SECURITY.md; audit records |
| B2 | P0 | No SOC 2 / ISO 27001 / ISO 42001 certification | same |
| B3 | P0 | No hardware attestation; no KVM/microVM/Firecracker/Kata | `artifacts/e81/sandbox.json`; only bubblewrap |
| B4 | P0 | Static default bearer token in the launchpad services | `cain/launchpad/services.py:47` |
| B5 | P0 | Hardcoded HMAC signing secret for conformance reports | `cain_conformance.py:150,2081`; mirrored in `platform-gateway/` |
| B6 | P0 | E77 memory encryption key is in source | audit finding C12 |
| B7 | P1 | 148 known vulnerabilities in 18 installed packages | `pip-audit` |
| B8 | P1 | 6 dependency conflicts | `pip check` |
| B9 | P1 | 741 write routes have no FastAPI dependency guard; auth is per-handler | route introspection: 876 write routes, 741 with 0 dependencies |
| B10 | P1 | Unauthenticated write/export endpoints return 200 | `POST /api/v1/sandbox/passport/issue`, `POST /api/v1/compliance/worm/export` |
| B11 | P1 | Public security-control endpoint hardcodes `verified: true` for 7 controls | `platform-gateway/main.py:2849-2856`; live `/api/v1/proof/security` |
| B12 | P1 | Enterprise scorecard marks PBFT and formal invariants `VERIFIED` while the PBFT incident is open | `platform-gateway/routers/enterprise.py:300-305` |
| B13 | P1 | Live `/api/v1/cluster/status` reports `PROVEN` on a topology-only basis | `cluster_api.py` / `cain_cluster.py`; fixed to `TOPOLOGY_ONLY` in code, not deployed |
| B14 | P1 | Live `/api/v1/cluster/status` counted stored state, not heartbeat liveness | `get_cluster_status()`; fixed in code, not deployed |
| B15 | P1 | 488 swallowed exceptions (`except ...: pass/continue`) | static scan; top: `cain_pbft_engine_33.py` 15×2 copies |
| B16 | P1 | 303 HTTP calls without an explicit timeout | static scan; 36 in each `main.py` copy |
| B17 | P1 | Weak nonce generation with `random.random()` in a swarm lab | `cain/runtime/swarm.py:37` |
| B18 | P1 | 64 MD5/SHA-1 uses, mostly identifiers | static scan |
| B19 | P1 | 36 hardcoded default secret/token/password-like assignments | static scan; some are test/demo |
| B20 | P2 | 21 `shell=True` uses; two production command wrappers in `cain/frontier/` | static scan |
| B21 | P2 | 15 `verify=False` uses; most are internal checkpoint loads, but the pattern is risky | static scan |
| B22 | P2 | 13 security-relevant `random.*` uses; most in labs, but no lint rule prevents production use | static scan |
| B23 | P2 | Kill switch is process/in-process, not a network or hardware boundary | E81/ARGUS limitations |
| B24 | P2 | Process workers share UID/filesystem with the parent; only bubblewrap mode isolates | E68/E81 limitations |
| B25 | P2 | No secrets scanning or dependency audit in CI | 4 workflows inspected |
| B26 | P2 | `.env` exists on the host with 0600; no KMS/HSM | file perms; no KMS integration |
| B27 | P2 | 255 API keys, 240 active, only 7 real; key lifecycle not externally audited | ops snapshot |
| B28 | P3 | `pickle.loads` in a catalog demo string; not executed, but the pattern is present | `catalog_demos.py:19` |

### C. Reliability, scale and operations

| ID | Sev | Shortcoming | Evidence |
|---|---|---|---|
| C1 | P0 | PBFT safety incident is open; two conflicting quorum certificates were produced. The later outage was separately caused by a Vultr payment lockout (founder-attested) and does not explain the equivocation | `docs/audits/PBFT-SAFETY-INCIDENT-2026-11-15.md`; `docs/audits/CLUSTER-OUTAGE-VULTR-2026-11-16.md` |
| C2 | P0 | 48-hour soak is not established; the run failed at checkpoint 0, and the follow-on run stopped at 1.636 h during the Vultr lockout | incident doc; `soak-multiregion-48h-2026-11-16-mr03d` addendum |
| C3 | P0 | 72-hour soak is not established; longest is ~55.1 h | AGENTS.md; audit records |
| C4 | P1 | Only 1-hour endurance is demonstrated; 6/24/72/168 h not run | E81 endurance.json |
| C5 | P1 | No network-partition test for the new fabric | E81/E72 limitations |
| C6 | P1 | SQLite is the durable store; single-writer | E68/E81 capacity |
| C7 | P1 | 1,000 concurrent OS workers blocked by SQLite contention; 500 measured maximum | E81 capacity_plan.json |
| C8 | P1 | Off-host anchor is in the same administrative domain, not an independent witness | E81 second_host_verification.json |
| C9 | P1 | Production is concentrated on one host; cluster replicas are remote but the control plane is local | infra inspection |
| C10 | P1 | 114 containers, load 5.8 on 8 vCPU, 15 GB swap fully used | host inspection |
| C11 | P1 | Docker uses 65 GB; build artifacts and images are not pruned | disk inspection |
| C12 | P1 | Email ops/alerts are `NOT_CONFIGURED`; no SMTP credential | `/app/data/ops/report-latest.md` |
| C13 | P1 | No on-call rotation, paging, or documented incident response drill | no such runbook/evidence |
| C14 | P1 | Backup restore is local only; off-host copy is same-admin-domain replication | `artifacts/e64/backup_restore.json` |
| C15 | P2 | Live cluster sample showed `same_height=false`, `same_view=false` | `/api/v1/live-cluster/status?cluster=cain-mr-03` |
| C16 | P2 | 2,387 registered routes; 832 POST / 32 DELETE / 19 PUT / 17 PATCH | route introspection |
| C17 | P2 | Two gateway instances behind a load balancer can report different instance-local benchmarks | `/api/v1/proof/benchmarks` limitations |
| C18 | P2 | No capacity plan for >3 concurrent audit deliveries | commercial tooling has no queue/owner map |
| C19 | P3 | TLS certificate expires 2026-12-19; renewal is manual unless automated | `openssl s_client` |

### D. Architecture and code health

| ID | Sev | Shortcoming | Evidence |
|---|---|---|---|
| D1 | P1 | E81 code is not on the serving branch (`evolution-79`) | `git log HEAD..evolution-81`; `git ls-tree HEAD` has no `cain/cain2027/e81` |
| D2 | P1 | 2,496 changed paths; release cannot be reproduced from a clean tree | `git status --short` |
| D3 | P1 | No clean release tag for the current evidence | no tag evidence |
| D4 | P1 | 387 shared Python files exist in both `cain/substrate` and `platform-gateway`; 7 are currently drifted | parity test; 3 drift from concurrent edits, 4 pre-existing at HEAD |
| D5 | P1 | `main.py` is 9,507 lines / 466 KB; frontend `index.html` 9,142 lines / 1 MB | `wc -l`, file size |
| D6 | P1 | 8,740 tracked Python files; 70,558 on disk including worktrees | repo count |
| D7 | P1 | `pyproject.toml` says `requires-python >=3.9`, but the code uses 3.10+ syntax; version is still `4.0.0` | pyproject; static scan |
| D8 | P1 | 126 requirements files; no single lockfile/SBOM for the runtime | file count |
| D9 | P1 | 1,197 `__pycache__` directories / 8,664 `.pyc` files in the tree | filesystem scan |
| D10 | P2 | Evolution layers E63–E81 accrete rather than consolidate | docs/evolution-* |
| D11 | P2 | Duplicate `main.py` and many large modules between package and gateway | parity set |
| D12 | P2 | 456 root-level JSON artifacts create ambiguous sources of truth | repo count |
| D13 | P2 | No dependency lock for 3.14 / 3.11 CI split | workflows |
| D14 | P3 | Mixed deprecation debt (`@app.on_event` deprecated) | test warnings |

### E. Testing and CI

| ID | Sev | Shortcoming | Evidence |
|---|---|---|---|
| E1 | P1 | Full 38,074-test suite is never run in CI | 4 workflows run small subsets |
| E2 | P1 | No coverage gate | workflows |
| E3 | P1 | E81 tests are not on the serving branch; E81 code not merged | branch state |
| E4 | P1 | `test_cain42_agent_package.py` failed because a `.pyc` was written inside a signed bundle | fixed by deleting pycache + `sys.dont_write_bytecode`; root cause was test/runtime pollution |
| E5 | P1 | 7 shared-module parity tests fail because package and gateway copies drifted | parity test |
| E6 | P1 | No secrets scan, dependency audit, type check, or lint in CI | workflows |
| E7 | P2 | Test suite is slow: collection alone 193.6 s | measured |
| E8 | P2 | Many tests are integration/network-dependent; flakiness is disclosed in `conftest.py` | conftest |
| E9 | P2 | No mutation testing / property testing gate for new security code | no evidence |
| E10 | P2 | No clean-room reproduction job for the current evidence bundle | no CI job |
| E11 | P3 | 3.9/3.11/3.14 version matrix is inconsistent with the code | pyproject + CI |

### F. AI capability

| ID | Sev | Shortcoming | Evidence |
|---|---|---|---|
| F1 | P1 | Only local CPU models (135M–1.5B); 0 remote model calls | E81 cost/model eval |
| F2 | P1 | Collaboration did not beat a single agent; E81 10/24 vs 10/24, p = 1.0 | E81 collaboration_benchmark |
| F3 | P1 | E79 single-agent 34.4%; E75 8/8 only on narrow single-function repair | E79/E75 evidence |
| F4 | P1 | No SWE-bench Verified / GAIA / OSWorld / WebArena result | no evidence |
| F5 | P1 | Public memory benchmarks blocked (datasets absent); 16-question constructed suite only | E81 memory_evaluation |
| F6 | P1 | Agentic 75 engines are deterministic; 0 model-backed, 0 mission-integrated in E81 | E81 gap analysis |
| F7 | P2 | 1-hour endurance only; no multi-day autonomy | E81 endurance |
| F8 | P2 | Model output validation is structural, not semantic truth | E68/E81 limits |
| F9 | P2 | No continuous learning in production; skill promotion withheld | E75/E81 |
| F10 | P2 | No frontier red-team of model behavior | no evidence |
| F11 | P3 | Local model latency is seconds per call; concurrency is low | E81 model_evaluation |
| F12 | P3 | Costs are $0 locally, but host time is not priced in product economics | E81 cost report |

### G. Product and commercial

| ID | Sev | Shortcoming | Evidence |
|---|---|---|---|
| G1 | P0 | 1 paying customer, $19 MRR, $115 lifetime; 3 canceled; 1 failed $49.75 | ops report |
| G2 | P0 | Founder attestation says 3 customers / $193 / $96 MRR; live Stripe says 1 / $19 | `FOUNDER_REVENUE_ATTESTATION.json` vs ops |
| G3 | P0 | 3,284 leads, **0 contactable**, $0 contactable pipeline; $7.46M nominal | `cain_audit.sales.metrics()` |
| G4 | P0 | 2,595 follow-ups due; 0 sent | sales metrics |
| G5 | P0 | PROOFLOOP: 7,933 leads, 4,649 scanned, 426 findings, 60 drafted, **0 sent / 0 replies / 0 paid** | `proofloop_office.metrics()` |
| G6 | P1 | Human traffic: 61 visitors / 201 views in 7 days; 149,736 requests/24h are mostly bots | ops report |
| G7 | P1 | No SMTP password; email delivery not configured | ops report |
| G8 | P1 | 75 Agentic-75 SKUs plus 6 products; no single focused offer | product roster |
| G9 | P1 | No named case study, logo, testimonial, or design partner | no evidence |
| G10 | P1 | Prices are proposals, not validated rates | product docs |
| G11 | P1 | No self-serve conversion path at current traffic | 1 customer / 61 visitors |
| G12 | P1 | No CRM integration; sales state in JSONL/SQLite | `cain_audit/sales.py` |
| G13 | P2 | No guarantee/refund evidence in the sales flow | no evidence |
| G14 | P2 | No MSA/DPA/procurement pack verified for enterprise | no reviewed DPA found |
| G15 | P2 | Delivery capacity for >3 concurrent audits is unplanned | no queue/owner map |
| G16 | P3 | Marketplace listings and catalog demos inflate surface without demand | 114 containers, catalog demos |

### H. Legal, IP and finance

| ID | Sev | Shortcoming | Evidence |
|---|---|---|---|
| H1 | P0 | Technology Assignment Agreement is **unsigned**; corporation holds no IP | blank signature lines; IP contribution checklist unticked |
| H2 | P0 | No patent filed; owner-attested “filing in progress” has no application number/date | no patent number in repo |
| H3 | P1 | Incorporation is founder-attested; SOS auto-query returns HTTP 429 | company docs |
| H4 | P1 | No trademark registration/verification | company docs |
| H5 | P1 | No insurance (cyber/E&O) | no policy evidence |
| H6 | P1 | No audited financials; revenue is founder-attested | attestation |
| H7 | P1 | No board/advisors; 3-person team | AGENTS.md |
| H8 | P2 | No executed customer contracts/MSA template reviewed by counsel | no evidence |
| H9 | P2 | No IP assignment register completed for domains/accounts/keys | manifest is a snapshot, not a signed transfer |
| H10 | P2 | Founder stock/83(b)/QSBS records are templates, not filed documents | docs/legal |
| H11 | P3 | Old Delaware package remains in the repo beside the California record | company docs |

### I. Data, privacy and compliance

| ID | Sev | Shortcoming | Evidence |
|---|---|---|---|
| I1 | P1 | No third-party privacy/DPA review | no reviewed DPA found |
| I2 | P1 | Account/billing SQLite encryption at rest is not demonstrated | no SQLCipher/AES-at-rest evidence |
| I3 | P1 | No documented data-retention enforcement in production | policy docs exist, no runtime proof |
| I4 | P1 | No SOC 2 / ISO 42001 controls audit | none |
| I5 | P2 | Customer data handling for delivered audits is not evidenced end-to-end | `cain_audit` outputs local bundles |
| I6 | P2 | PII redaction engines exist but are not wired into every delivery path | code vs pipeline |
| I7 | P2 | Traffic logs hash client IPs (good) but retention is 14 days raw / indefinite DB, not policy-bound | ops docs |
| I8 | P3 | No published subprocessor list | no evidence |

### J. Organization and execution

| ID | Sev | Shortcoming | Evidence |
|---|---|---|---|
| J1 | P0 | The binding constraint is distribution, not code: 0 outreach sent | sales/proofloop metrics |
| J2 | P1 | 2,496 dirty paths let concurrent sessions overwrite each other | repo state; 3 modules drifted during this audit |
| J3 | P1 | No single owner map for 114 containers / 2,387 routes | no inventory |
| J4 | P1 | 3-person team, bus factor 3; no on-call | AGENTS.md |
| J5 | P2 | The failure mode is breadth before revenue (2,000+ modules, $115 lifetime) | audit history |
| J6 | P2 | No weekly revenue/retention review enforced by tooling | no evidence |

---

## 4. What is genuinely not broken

- The **core trust kernel** is real: 90/90 targeted tests passed, including adversarial suites.
- The **E81 package** is real and tested: 61/61 tests passed in this run.
- **Agentic 75** produces 75/75 verified manifests.
- **`cain_audit`** delivers and verifies 7/7 products.
- The **three public sites** are live and healthy; TLS is valid.
- The **offline verifier** works and imports no CAIN code.
- The **ops telemetry** is honest about bots vs humans and reports missing email as `NOT_CONFIGURED`, not zero.
- The **evidence culture** is unusually candid in many places; the failure is that the latest public claims bypassed it.

---

## 5. Fix order

### 0–7 days
1. Sign the Technology Assignment Agreement (owner + counsel).
2. Publish a correction notice on the E77 evidence page; mark the 80/80, 410-task and 1,000,411-row claims `WITHDRAWN` / `UNSUPPORTED`; keep the raw files.
3. Freeze new modules. Commit or quarantine the working tree; tag a clean release.
4. Merge E81 into the serving branch (or stop advertising E81 on the site until it is).
5. Fix the public `verified: true` claims and the `PROVEN` cluster wording; restart the gateway.
6. Fix default credentials: launchpad token from env/random per process; conformance HMAC from env/key file.
7. Send the first 100 outreach messages; the missing SMTP credential is a one-secret fix.

### 7–30 days
8. Run the full test suite in CI; add coverage, secrets, dependency and parity gates.
9. Pin one evidence key and publish its fingerprint out of band; re-sign current bundles.
10. Close the PBFT incident or keep the cluster out of customer evidence; start a new 48-hour soak.
11. Reduce the host: stop idle containers, prune Docker, cut swap, document an owner map.
12. Fix dependency CVEs and conflicts; produce an SBOM/lockfile.
13. Publish two named case studies after three paid audits.

### 30–90 days
14. Third-party penetration test and security audit.
15. 72-hour soak and a network-partition drill.
16. KVM/microVM isolation and hardware-attestation evidence.
17. 10 paying customers and $50k MRR.
18. Real benchmark subset (SWE-bench Verified mini, OSWorld subset, full LoCoMo/LongMemEval where licensed).

### 90+ days
19. SOC 2 Type I → Type II; ISO 42001 mapping.
20. Independent conformance program and multi-vendor witness network.
21. Enterprise deployments and a partner/OEM motion.

---

## 6. What cannot be fixed by code

- A third-party audit requires a third party.
- A 72-hour soak requires 72 hours.
- A paying customer requires a customer.
- A signed IP assignment requires the owner and counsel.
- A patent requires a filing and an examiner.
- A SOC 2 report requires an auditor.
- A witness signature requires an independent operator.

No amount of new modules closes those. Claiming otherwise is the exact failure this register documents.

---

## 7. What this audit could not verify

- The full 38,074-test suite was collected but not executed end-to-end.
- No production payment flow was exercised.
- No customer data was inspected.
- No third-party code audit, legal review, or financial audit was performed.
- No network-partition or multi-day soak was run.
- No hardware attestation was available (no TEE/KVM).
- Dependency audit reports installed packages, not the exact deploy image of every service.
- The live cluster probe is a point-in-time sample; it is not a soak.

These are open verification gaps, not passes.

---

## 8. Reproduce the key checks

```bash
git status --short | wc -l                     # 2496
python3 -m pytest --collect-only -q            # 38074 collected
python3 -m pytest -q tests/test_cain_trust_kernel.py tests/test_cain42_trust_state_machine.py \
  tests/test_cain_trust_kernel_3.py tests/test_cain_trust_kernel_adversarial.py \
  tests/test_cain42_adversarial_security.py   # 90 passed
cd /root/cain-e81-worktree && python3 -m pytest -q tests/test_e81_*.py   # 61 passed
python3 scripts/audits/claim_integrity_audit.py   # 1 CRITICAL, 3 HIGH
python3 -m pip_audit -f json -o /tmp/pip-audit.json   # 148 vulns / 18 packages
python3 -m pip check                              # 6 conflicts
python3 -m cain_audit.cli selftest                # 7/7
python3 -m cain_agentic_products.cli selftest     # 75/75
curl -s https://cainstudio.online/api/v1/proof/security
curl -s https://cainstudio.online/api/v1/live-cluster/status?cluster=cain-mr-03
```

---

*This is an internal engineering and operations audit. It is not a legal opinion, a financial audit, a security certification, or a third-party assessment. Every count is a point-in-time measurement on 2026-11-16.*
