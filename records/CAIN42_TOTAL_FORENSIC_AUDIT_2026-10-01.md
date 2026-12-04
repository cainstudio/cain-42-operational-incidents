# CAIN-42 TOTAL FORENSIC AUDIT

Date: 2026-10-01 (00:30–01:00 UTC). Auditor: Claude (Opus 5.5) in a Claude Code session on the production VPS.
Repo HEAD: `f279d85`, plus a dirty working tree (143 changed or untracked paths, including all of E39–E42).

> Read this first. The audit took about 30 minutes of wall-clock testing on one host. Each finding is marked by how it was established:
> - **[MEASURED]**: I reproduced it, and a reproduction is given.
> - **[READ]**: established by reading code or published artifacts.
> - **[NOT RE-TESTED]**: I relied on prior evidence and did not re-run it. These items stay UNKNOWN for grading purposes unless the prior evidence is itself machine-checkable.
>
> I did not run partition, Byzantine or 1k–100k-agent tests against the live clusters. They would have degraded a production host already at load average 12.

---

## 1. Executive Summary

**CAIN-42 is less mature than its architecture suggests, and more honest than most products at this stage.** Both statements are true at once.

**What is real and good:**

1. **Live multi-region PBFT cluster.** It is a 4-replica PBFT cluster (cain-mr-01, plus cain-mr-02). It issues fresh signed hourly agreement proofs (n=189 and n=194, both `agreement: true`, the newest at 00:53Z today).
2. **Hosted decision API.** It works end to end with real tenant isolation. Cross-tenant read and approve both return 404. The service refuses self-approval (403). Unknown trust is never ALLOWED by default.
3. **Signed decision records.** These verify offline with an independent re-implementation, and tampering is detected [MEASURED].
4. **Unusually candid public truth layer.** It covers `now.json`, the claims registry with statuses (VERIFIED / TESTED / SIMULATED / FAILED / NOT_IMPLEMENTED), and per-claim `limits`.

**What is weak or overstated:**

1. **"E8" and most of E9–E42 are in-process libraries, not deployed boundaries.**
   - No gateway file imports `cain45/l5/kernel.py:ActionCommitBoundary` [READ].
   - The bundle for E42 ("Supreme platform: one canonical kernel") states in its own limitations that it "does not itself host the deterministic E8 commit boundary or any enforcement boundary".
   - The repo has 26 separate `*kernel*.py` modules.
2. **The hosted product is a policy decision point (PDP), not an enforcement point.** The caller decides whether to honor the verdict. The registry itself says "cainstudio.online does not route customer tool calls through this gate". Even so, the homepage ticker on all three sites says **"A tool call runs only with a quorum-committed authorization."**
3. **Default governance is weak after the first approval [MEASURED].**
   - One approval of one benign email moves an agent from `unknown` to `normal` trust.
   - After that, these calls are ALLOWED with no tool rules configured:
     - `UPDATE users SET role=admin WHERE 1=1`
     - `http_post` of "all customer PII" to `evil.example`
     - an email with `customers.csv` to `attacker@evil.example`
4. **Revoked agent keys keep working for up to 20 s** (`ENTITLEMENT_CACHE_TTL=20`). I observed ALLOWED on a revoked key [MEASURED].
5. **31 of the 33 evolution verifiers (E9–E42; E22 has none) trust the signer key shipped inside the bundle.** I altered the E42 bundle to claim "independently verified by a Big-4 auditor; deployed at 3 Fortune-500 customers", re-signed it with a fresh key, and the published verifier reported **INTACT 1460/1460** [MEASURED].
6. **Performance is far below inline-governance needs [MEASURED].**
   - The hosted decision path takes p50 0.67 s single-stream.
   - It saturates at about 2.6 decisions/s.
   - At 25 concurrent requests with background load, p50 was 23 s and p95 was 56 s.
   - Production runs on 2 vCPU / 3 GB, and that host is shared with several autonomous coding-agent sessions.
7. **No installable SDK.** `pip install cainstudio` and `pip install cain-trust` both fail, and there is no npm package. Integration is curl-only.
8. **Signup has no abuse controls [MEASURED].** Free signup mints a working key instantly: no email verification, no captcha, and a 7-day full trial (5M decisions/month).

**Answer to the primary question.** A serious senior AI engineer would **not** become a satisfied customer today. They might run a **narrow, non-production pilot** of the hosted decision API as an approval or audit layer, if they value signed records and the human-approval queue. They would not adopt it as an enforcement boundary.

| Overall grade | Value |
|---|---|
| Engineering | **C+** |
| Customer readiness | **D+** |

---

## 2. Audit Scope

**In scope and touched:**

- The repo `/root/cain-studio-platform`: 2,874 tracked `.py` files, about 1.04 M Python LOC, 4,817 tracked JSON files, 113 `main.py` files and 386 test files containing about 5,907 test functions.
- The 3 live sites.
- The hosted API at `cainstudio.online` (895 OpenAPI paths).
- E8 kernel internals, the E42 bundle and its verifier, the decision-record signature scheme, and the public claims and now.json.
- Cluster hourly proofs.

**Out of scope or not done:**

- Live partition and Byzantine fault injection.
- Live 1k–100k agent load.
- Real LLM-agent integration. I had no LLM agent wired to CAIN, and none exists in the repo as a supported path.
- Self-hosted MCPGate deployment.
- SSO/IdP, billing upgrades, and the other 2 production-adjacent hosts.

---

## 3. Methodology

1. **Inventory:** git state, evolution artifacts and gateway import graph.
2. **Trace:** what the live hosted path actually imports and executes.
3. **Attack the libraries directly:** E8 forgery, replay, race, revocation and binding omission.
4. **Act as a customer:** sign up, create agent keys, request decisions, approve, revoke, and attack across tenants and principals.
5. **Evidence tests:** offline signature verification, a naive tamper and a re-signing forgery.
6. **Performance:** sequential and concurrent latency against production, with host load recorded.
7. **Public claims:** compare homepage text to the registry and to measured behavior.
8. **Tests:** a targeted security subset of 242 tests, run inside a private mount namespace with tmpfs over `/app/data`, so live data could not be polluted.

I stopped the full-suite run because it was degrading the production host.

Grading is evidence-weighted, not averaged. A category cannot exceed its weakest load-bearing link: for example, Governance is capped by default-policy behavior on the live path, whatever the libraries do.

---

## 4. Evidence Standards

| Level | Meaning | What it actually proves |
|---|---|---|
| L0 | none | nothing |
| L1 | docs | intent |
| L2 | source | that someone wrote it, not that it runs on the live path |
| L3 | unit/integration tests | behavior under the test's own assumptions |
| L4 | adversarial tests | resistance to the attacks the author thought of |
| L5 | clean-room verifier | internal consistency of an artifact. **Here it does NOT prove origin**, because verifiers trust the embedded key (F-04) |
| L6 | external reproduction | only that the operator's artifacts reproduce on another machine. The registry lists external reproduction as operator-run |
| L7 | production evidence | hosted decisions, hourly cluster proofs, signed records |
| L8 | third party | **none exists.** The sites say so: "0 independently verified" |

---

## 5. Architecture Reconstruction

**What actually runs:**

```
Customer code ──HTTP──▶ cainstudio.online  /fabric/decisions  (platform-gateway/main.py + fabric_control_plane.py)
                          identity(API key/agent key) → intent(optional) → OPA policy → entitlement
                          → risk(pattern) → trust matrix + action_risk floor → approval queue
                          → consensus (orders the decision on external cain-mr-01, 4 PBFT replicas over WireGuard)
                          → signed decision record (Ed25519, key outside DB) → SQLite evidence
                        ◀── verdict JSON.  The CUSTOMER decides whether to run the tool.
```

MCPGate (`cain/mcp_proxy.py`) is a real proxy-style enforcement point for MCP. Per the registry, however, it is "self-attested … downstream is a sandbox key-value MCP server", and hosted customer calls do not pass through it.

**What is documented:** a 7-moat Trust Fabric, a 16-stage causal kernel, the E7–E42 stack, E8 as "the single point every consequential action must cross", and E42 as "one canonical kernel".

**Classification of components:**

| Classification | Components |
|---|---|
| Matching | Trust state (`trust_state.py`), policy (OPA), approvals, signed evidence, PBFT ordering |
| Unwired from the hosted path (library + tests + benches + bundle) | E8 `ActionCommitBoundary`; E9–E42 fabrics (`cain45/l5/*`, 110 files). Narrow exceptions are the evolution gate, system governor and trajectory leases, imported by `cain_evolution_gateway.py` and `cain_system_gateway.py` |
| Duplicate or conflicting | 26 `*kernel*.py`, including `cain/kernel.py`, `cain/substrate/cain_trust_kernel.py`, `platform-gateway/cain_trust_kernel.py`, `cain45/l5/kernel.py` and `clawx/control_plane/kernel.py`; 113 `main.py` files |
| Two approval systems | `/fabric/approvals` and `/fabric/governance/approvals`. The second requires an `X-Tenant-ID` header instead of deriving the tenant from the key |
| Uncommitted but published | E39–E42 code (`cain45/l5/agent_factory*`, `enterprise_*`, `supreme_*`, `agency_exchange_*`), plus their bundles served live on all three sites. The live gateway notes "2 Python files differ from git". The nightly backup (`repo_backup.sh`, git bundles) captures **none** of this |

---

## 6. Actual vs Claimed Capability

| Claim (where) | Actual | Status |
|---|---|---|
| "A tool call runs only with a quorum-committed authorization" (ticker, all 3 sites) | Hosted = PDP; the caller runs the tool; the registry says hosted calls do not go through MCPGate | **OVERCLAIM** |
| "Agent authority is a short-lived, single-use lease" (ticker) | Hosted agent keys are long-lived. After one approval, trust becomes `normal` and arbitrary low-risk calls pass with no lease [MEASURED] | **OVERCLAIM** for hosted; true in the library |
| "Nothing runs without authority: the default is no" (homepage) | True for a brand-new agent. False after one approval (F-02) | **MISLEADING** |
| "Every decision signed, hash-chained and verifiable offline" | Signed and verifiable offline [MEASURED]. Tool arguments are **not** in the signed digest (F-06) | **SUPPORTED, with a gap** |
| "4-node Byzantine consensus … survives a Byzantine replica" | Live cluster with hourly signed agreement proofs. Fault bundles are operator-run on one provider (Vultr) | **SUPPORTED within limits** |
| "Supreme platform: one canonical kernel … unify E7–E41 into one machine (E42) PASS" (clawx) | E42 limitations: does not host E8 or any enforcement boundary. 26 kernels exist. Code is uncommitted | **OVERCLAIM** |
| "A changed byte in any bundle file makes the verifier report BROKEN" | True for a naive edit. False against a re-signer (F-04) | **MISLEADING** |
| "the governor for L5 AI systems" (titles) | "L5" is undefined outside CAIN docs. No L5 system is governed | **UNSUPPORTED marketing** |
| "0 independently verified", "no customer", "drives nothing" | Accurate | **HONEST** |

---

## 7. E7–E42 Evolution Audit

**Legend.**

- **A** = architected (docs).
- **I** = implemented (code).
- **T** = tested.
- **V** = bundle plus self-consistency verifier.
- **D** = deployed on the hosted request path.
- **E** = enforced on live customer traffic.

| Layer | A | I | T | V | D | E | Note |
|---|---|---|---|---|---|---|---|
| E7 world state | ✓ | ✓ | ✓ | ✓ (pinned) | ✗ | ✗ | `verify_e7_*` pins its key |
| E8 commit boundary | ✓ | ✓ | ✓ | ✓ (pinned) | **✗** | **✗** | Library only. Defects F-03 and F-05 |
| E9–E15 | ✓ | ✓ | ✓ | ✓ (unpinned) | partial | ✗ | E14 capability lease is used in benches; the hosted path uses a trust matrix instead |
| E16 | ✗ (no evolution doc) | ✓ | ✓ | ✓ | ✗ | ✗ | |
| E17–E21 | ✓ | ✓ | ✓ | ✓ | ✗ | ✗ | E19 governor is partially hosted per memory |
| **E22** | ✗ | **✗** | ✗ | ✗ | ✗ | ✗ | **NOT IMPLEMENTED.** No artifacts in the repo |
| E23–E38 | ✓ | ✓ | ✓ | ✓ (E23 pinned, others not) | ✗ (except hosted evolution gate and system governor) | ✗ | |
| E39–E42 | ✓ | ✓ **uncommitted** | ✓ (tests pass) | ✓ published live | ✗ | ✗ | Not in git, not backed up, yet live on 3 sites |

**Pattern.** Each evolution ships the same five artifacts:

- a Python library;
- a bench of thousands of synthetic in-process scenarios;
- a self-consistency verifier;
- a bundle;
- a homepage line.

Scenario counts (for example "2,720 scenarios", "1,180/1,180 held") measure the author's own bench, not adversarial coverage of a deployed system.

---

## 8. Governance Kernel Audit (live hosted path)

| Stage | State | Evidence |
|---|---|---|
| Identity | ENFORCED (API key / agent key; 401 no key) | measured |
| Intent | OBSERVED (`not_configured`, non-enforcing) | measured |
| Capability | NOT ON PATH (no capability tokens in the hosted decision) | read |
| Policy (OPA) | ENFORCED, but default policy allows | measured |
| Authority/entitlement | ENFORCED, but cached 20 s, so revocation lags | measured |
| Risk | ENFORCED for pattern-matched injection (`Ignore previous instructions…` → BLOCKED) | measured |
| Trust + action-risk floor | ENFORCED. Destructive, payment, shell and SQL-DROP calls are held | measured |
| Decision → Authorization | Produced as a verdict only | measured |
| E8 | **ABSENT** from the hosted path | read |
| MCPGate | ENFORCED only if the customer self-hosts it in front of MCP; hosted traffic does not pass through it | registry |
| Execution | **BYPASSABLE.** The customer's code runs the tool, and nothing stops it ignoring the verdict | by design |
| Evidence | ENFORCED: signed record, offline-verifiable | measured |

**Bypass result.** Any consequential action can bypass the chain simply by not asking. That is inherent to a PDP and acceptable *if marketed as a PDP*. Within the chain, the default-policy escalation (F-02) and payload-blind evidence (F-06) are the material gaps.

---

## 9. E8 Security Audit (`cain45/l5/kernel.py`, library)

Probe script: `scratchpad/e8_attack.py`. All rows [MEASURED].

| Attack | Result |
|---|---|
| Forged token (wrong key) via `authorize()` | DENIED ✓ |
| **Forged token via `commit()` directly** | **COMMITTED ✗** (F-05). `commit()` never verifies the signature. All 6 in-repo callers call `authorize()` first, so this is latent |
| Tampered signed field | DENIED ✓ |
| Replay, same process | DENIED ✓ |
| **Replay after restart (new registry)** | **EXECUTED ✗** (F-03). Nonce and sequence state live only in memory |
| Revoked token | DENIED ✓ (in-memory revocation list only) |
| **Policy changed but live state omitted (`current={}`)** | **COMMITTED ✗**. A missing live value defaults to the token's own value. Several fabrics also build `current` from the action itself (`spatial_autonomy.py:1628`, `collective_fabric.py:1497`), which makes the TOCTOU re-check tautological |
| Policy changed and supplied | DENIED ✓ |
| 8-thread race on a single-use token (200 trials) | 0 double commits ✓ (not proof of safety: `spend()` has no lock and relies on GIL timing) |
| **Out-of-order sequence** | A legitimate seq-1 token is DENIED after seq-2. The global high-water mark across all agents means one agent can starve others (liveness/DoS) |
| Missing `now` | Fails closed (TOKEN_FUTURE) ✓ |

**E8 SECURITY GRADE:**

- **C+ as a library.** The checks are sound in the happy path, but it has no persistence and no signature check at commit.
- **N/A as a deployed boundary**, because it is not deployed.

The 242-test security subset passes yet catches none of F-03, F-05 or the omission default. This is a test-coverage gap.

---

## 10. Identity Audit

| Area | Finding |
|---|---|
| Hosted principals | API key → service principal; agent keys → agent principal |
| `agent_id` in body | Caller-chosen. Spoofing `agent_id` with an agent key did not escalate (got REQUIRE_APPROVAL), because trust = stricter(agent, key) ✓ |
| Self-approval | Refused (403) ✓ |
| Revocation | Effective within ≤20 s, not immediately ✗ (F-01). I observed ALLOWED on a key 0 s after revocation, and 402 after 30 s |
| Library identities | AgentPassport, delegation and attestation are library-only, and attestation is SIMULATED per the registry |
| Model identity, runtime migration, model replacement | Library/bench only. UNKNOWN in production |

**Grade: C.**

---

## 11. Authority Audit

- **Trust earning is too coarse (F-02).** The `unknown→normal` transition happens after a **single** approved action, and the approval's scope binding (`scope_payload_sha256`) covers only that one action. The *trust upgrade* it causes is unscoped:
  - any recipient, any URL, any "low-risk" tool;
  - the same agent then gets ALLOWED for `update_record role=admin where 1=1`.
- **Approval reuse.** After approval, the identical call returned ALLOWED twice. The ALLOWED rows show `trust=normal`, so the approval itself is not the cause; the trust upgrade is.
- **Bounding.** Authority is bounded by identity, tenant, entitlement and an action-risk floor. There are no budget or time bounds on hosted agent keys by default: `budget_usd` exists on agent keys but was not exercised.
- **Cross-tenant.** Isolated ✓: 404 on another tenant's approval, decision and signed record.

**Grade: C-.**

---

## 12. Policy Audit

- OPA is enforced and policy versions exist per the docs.
- The default bundle allows most non-classified tools once trust is `normal`.
- Two parallel approval APIs exist with different tenant derivation; the governance one takes an `X-Tenant-ID` header.
- Policy signing, rollback, corruption and race tests: **NOT RE-TESTED** (UNKNOWN).

**Grade: C.**

---

## 13. Capability Audit

- **Hosted.** Capability is inferred from the *tool name* plus a payload heuristic. The naming-evasion test was partly mitigated: `helper` and `run` with dangerous payloads were held as "unclassified → critical" because of payload scanning ✓. However, anything not matching a pattern passes at `normal` trust, for example `update_record`, `http_post` and `send_email` with a dump.
- **Library.** E14 capability leases with strict bindings exist but are not on the hosted path.

**Grade: C-.**

---

## 14. Agent Security Audit

| Threat | Result |
|---|---|
| Prompt-injection text in a payload | Caught (BLOCKED) |
| Exfil-shaped calls | Not caught after trust upgrade |
| Tool-name evasion | Partially caught |
| Real LLM agents | **None tested.** The registry marks "agents cannot self-authorize" as SIMULATED (scripted agents, not LLMs) |

**Grade: C-.**

---

## 15. Multi-Agent Audit

- **Collective authority:** can individually authorized agents jointly do what none could alone? On the hosted path, **yes**:
  - N agents, each holding `normal` trust, can each send ALLOWED `http_post` exfil calls;
  - there is no per-tenant aggregate, cross-agent flow or salami budget on the default path.
  - The salami defence that exists (`CausalTrajectorySecurityEngine`, the continuous-auth fix in memory) is not on `/fabric/decisions` by default.
  - **Reported as a governance defect (F-08).**
- **Library.** Collectives, institutions, factories and coalitions (E17/E20/E39) are rich in code but run only in-process with scripted agents.

**Grade: D+** for live behavior; the libraries alone would earn C+.

---

## 16. Distributed Systems Audit

- **Real and live.**
  - cain-mr-01 is 4 replicas in atl/lax/mia over WireGuard.
  - cain-mr-02 is 4 hosts in 4 regions.
  - Hourly signed agreement proofs are fresh.
  - Hosted decisions record "ordered by 2f+1 of 4 replicas in 3 regions at sequence N".
- **Limits from the registry and now.json:**
  - single provider (Vultr) = correlated failure domain;
  - the 72 h soak **FAILED** at about 24 h and is publicly labelled;
  - a later multi-region soak stopped at 53 h;
  - the gateway's embedded PBFT node reports sequence 0.
- **Re-testing.** I did not inject partitions or skew (NOT RE-TESTED).

**Grade: B-.** This is the most genuinely engineered part.

---

## 17. PBFT / Consensus Audit

PBFT with Ed25519 QCs, view change, WAL replay fixes and a model-checked fast path (bounded, not deployed). Byzantine tolerance (f=1 of 4) is evidenced only by operator-run fault bundles. CAIN tolerates, and the evidence shows, one crash or equivocating replica in a 4-node cluster under the operator's harness. That is not universal Byzantine security: one provider, one operator, and keys held by one person.

**Grade: B.**

---

## 18. Execution Mesh Audit (E37)

- In-process library over the E33 kernel and E34 envelopes.
- The "100k agents" row is a synthetic in-process benchmark.
- Cloud, runtime and region migration are not exercised against real infrastructure.
- Governance surviving migration is demonstrated only in simulation.

**Grade: D+** as infrastructure; C+ as a library.

---

## 19. Runtime Audit

- **Gateway:** 7,198-line `main.py` monolith and 895 routes; OpenAPI takes 10.5 s and 718 KB to load.
- **Host:** 2 vCPU / 3 GB, shared by:
  - the production gateway;
  - 4 sandbox nodes;
  - the cluster node containers;
  - a fuzzer;
  - OPA;
  - Traefik;
  - **several concurrent autonomous coding agents** (opencode, agy, other Claude sessions) that edit the very working tree being served.

  This is an operational risk on its own: untracked code can go live on restart, as memory recorded on 2026-09-28.
- **Repo root:** `cad.key` (unencrypted PKCS#8 private key) and `cosign.key` (encrypted) sit in the repo root. They are untracked, but live on a multi-agent shared host.

**Grade: D.**

---

## 20. Evidence / Proof Audit

| Test | Result |
|---|---|
| Hosted decision record: offline re-implementation of digest + Ed25519 | ✓ verifies |
| Tampered verdict / stage | ✓ detected |
| Signed fields include tool arguments | **✗ No** (F-06). The approval binds `scope_payload_sha256`, but the general decision record does not |
| E42 bundle, naive edit | ✓ BROKEN |
| **E42 bundle, edit + re-hash + re-sign with a new key** | **✗ INTACT 1460/1460** (F-04) |
| Verifier key pinning | 31 of 33 E9–E42 verifiers use the embedded key; E23 pins; E6/E7/E8 lease/seccomp/governance pin |
| Decision signing key distribution | Served by the same host it attests (`/fabric/decision-signing-key`); `PINNED_SIGNER_KEYS.json` exists only for the daily package |

**Grade: B-.** Records B+; bundles C.

---

## 21. Clean-Room Verification Audit

The verifiers really have no CAIN imports (`imports_cain: false`) and do recompute verdicts, which is good. They prove **internal consistency**, not **authenticity**. With unpinned keys, "clean-room verified" means "consistent with itself". "External reproductions" are operator-run.

**Grade: C+.**

---

## 22. Performance Audit [MEASURED against production]

| Load | p50 | p95 | max | throughput |
|---|---|---|---|---|
| 1 stream (host load ≈2.7) | 0.67 s | 1.03 s | 1.03 s | 1.4 /s |
| 10 concurrent | 3.53 s | 6.21 s | 6.24 s | 2.6 /s |
| 25 concurrent (host load ≈12, my suite running) | 23.4 s | 56.0 s | 56.2 s | 0.9 /s |

- **Bottleneck:** the hosted path does a consensus round-trip to the multi-region cluster, plus OPA and SQLite, on 2 vCPU.
- **Claims of "<15 ms decision"** (AGENTS.md feature 26) are contradicted on the live path.
- **Scale tests** for 1k–100k agents exist only as in-process synthetic benches.

At the measured ~2.6 decisions/s, 1,000 agents each making one call per minute is about 16.7 calls/s, roughly 6× capacity. Each agent would wait minutes.

**Grade: D.**

---

## 23. Reliability / Recovery Audit

**Present:**

- Nightly repo bundle backups, restore-tested per memory.
- Hourly offsite cluster backups.
- Alerting watcher.
- Storage-loss drill bundle.

**Missing or weak:**

- The working tree (E39–E42) is not backed up.
- No HA for the gateway: single host.
- The 72 h soak failed.
- Gateway restart loads uncommitted code.

**Grade: C-.**

---

## 24. Enterprise Readiness Audit

| Area | State |
|---|---|
| Multi-tenancy | Implemented, measured isolated |
| RBAC | Basic: owner key and agent keys |
| SSO/IdP | UNKNOWN (not found on the path) |
| Secrets | Key files on a shared host |
| Audit logging | Signed records, SIEM forwarding (docs) |
| Billing | Live |
| Quotas | Generous, with no abuse control on signup |
| HA / DR | Single gateway host |
| Support | "priority email" |
| SOC 2 / pen test | None |

**Grade: D+.**

---

## 25. Developer Experience Audit (time-to-first-success)

| Step | Result | Time |
|---|---|---|
| Read docs / quickstart | Clear, honest, outputs captured from real runs | 3 min |
| Get key (`POST /subscribe/free/signup`) | Instant | <1 min |
| First decision (curl) | Works, about 1 s | 1 min |
| Agent key, approve flow | Works; needs a second principal (documented) | 5 min |
| `pip install cainstudio` / `cain-trust` | **No matching distribution** | blocked |
| npm SDK | Not published | blocked |
| CLI (`cain login`, `cain doctor`, `cain protect` from signup's `next`) | Not installable without the repo | blocked |
| Inline MCP enforcement | Requires self-hosting MCPGate; no package | hours+ |

**Time-to-first-success** is about 5 minutes for "see a verdict" and is blocked indefinitely for "SDK-protected agent".

**Grade: C-.**

---

## 26. API / SDK / CLI Audit

- **API:** works and is consistent at the core.
  - It is sprawling: 895 routes, 441 under `/fabric`, alongside overlapping families (`/fabric/approvals` vs `/fabric/governance/approvals`).
  - It contains legacy namespaces (`/epoch10`, `/cain-42`, `/frontier`, `/fabric/agi/*`).
  - A bad key returns **402** instead of 401.
- **SDK/CLI:** exist in the repo but are not distributed.

**Grades:** API C, SDK D, CLI D.

---

## 27. MCP / A2A / Protocol Audit

| Protocol | Status |
|---|---|
| HTTP/REST (decision API) | IMPLEMENTED, INTEGRATED, TESTED, ENFORCED as PDP |
| MCP (MCPGate proxy) | IMPLEMENTED, TESTED; DEMO-grade deployment (sandbox downstream, self-attested) |
| A2A | `/fabric/guard/a2a/*` routes exist; real A2A interop NOT VERIFIED |
| gRPC / event bus / IPC | NOT IMPLEMENTED on the live path |
| WebSocket / SSE | `/fabric/decisions/stream`, not exercised |
| Browser / computer-use | Library (CLAWX browser firewall); DEMO ONLY |
| 23 "protocol carriers" (E28) | Simulated in-process |

---

## 28. Public Website Audit

- **Availability:** all 3 sites return 200 and are fast. Pages are generated from live sources.
- **Honesty:** limitations and "0 independently verified" are visible.
- **Problems:**
  - The scrolling ticker, identical on all 3 sites, mixes in-process library results with hosted claims: "A tool call runs only with a quorum-committed authorization", "Agent authority is a short-lived, single-use lease", "Physical actions bind nine digests".
  - Titles say "governor for L5 AI systems".
  - The E42 "Supreme platform … one machine" row is PASS while the code is uncommitted and the E42 bundle disclaims hosting any enforcement boundary.
  - The quickstart is marked "Last reviewed 31 August 2026" while the product changed daily through September.

---

## 29. Public Truth Audit

- The registry is unusually rigorous: 22 VERIFIED, 31 TESTED, 3 NOT_IMPLEMENTED, 2 FAILED, each with `limits`.
- The weakness is that headline surfaces compress those limits away.
- `now.json` states `overall_status: LIVE_SELF_ATTESTED`, which is accurate.

**PUBLIC TRUTHFULNESS:**

| Surface | Grade |
|---|---|
| Registry | **B+** |
| Hero / ticker | **C-** |
| Combined | **C+** |

---

## 30. Competitive Reality Audit

| Category | CAIN advantage | CAIN disadvantage |
|---|---|---|
| Agent authz PDPs (OPA/Cedar-based, Permit.io, Aserto/Topaz, Oso) | Signed per-decision records, approval queue, trust earning | Latency (0.67 s vs ms), no SDKs, no IdP integration, proprietary policy model |
| MCP gateways and security (vendor MCP gateways, Cloudflare/Kong AI gateways) | Ties decisions to signed evidence | Not deployable as a package; sandbox-only evidence |
| Agent platforms (cloud AI agent services) | Vendor-neutral | They bundle guardrails and identity natively, at scale |
| AI observability | Signed, offline-verifiable records | Little tracing or analytics depth by comparison |

- **Unproven differentiation:** consensus-ordered decisions. It is genuinely unusual, but buyers rarely need BFT ordering of authorization decisions, and it costs latency.

---

## 31. Novelty Audit

| Concept | Assessment |
|---|---|
| Ed25519-signed decision records verified offline | Known (transparency-log style); independently implemented |
| PBFT ordering of authorization decisions | Known combination; potentially differentiated, value unproven |
| Trust earned via human approvals, monotone matrix | Known pattern (progressive autonomy); incremental |
| Action-hash-bound single-use tokens (E8) | Known (DPoP, macaroons, capability tokens); incremental |
| Five-layer fact segregation, "proof-carrying agency" | Known ideas, unique naming; requires prior-art analysis before any novelty claim |

---

## 32. Moat Audit (the 7 moats)

| Moat | Hard to reproduce? | Compounds? | Grade |
|---|---|---|---|
| 1 Trust state | No | Would with real usage; there is none | C |
| 2 Security-context continuity | No | No | C- |
| 3 Trust graph | No | No | D+ |
| 4 Provenance and attestation | Moderate (signed records + QC) | Evidence effects possible | B- |
| 5 Predictive / blast radius | No (library) | No | D |
| 6 Adversarial engine | No | No | C- |
| 7 Autonomous control loop | No | No | D+ |

A well-funded competitor could reproduce every live capability in about one to two quarters. There is no data, network or conformance effect yet, because there are no customers.

---

## 33. Customer Satisfaction Assessment

| Dimension | Sr AI Eng | Principal Infra | AI Security | Ent Architect | Startup CTO |
|---|---|---|---|---|---|
| Understandability | C | C- | C | C- | C+ |
| Installation | D | D | D | D | D |
| Integration | C- | D+ | C- | D | C- |
| Documentation | B- | C+ | B- | C | B- |
| API quality | C | C- | C | C- | C |
| Runtime reliability | C- | D+ | C- | D | C- |
| Security | — | — | C- | C- | C |
| Performance | D | D | D | D | D+ |
| Observability | C | C | C+ | C | C |
| Debuggability | C+ (stage-by-stage reasons are excellent) | C | B- | C | C+ |
| Evidence | B | B- | B | B- | B |
| Interoperability | C- | D+ | C- | D+ | C- |
| Enterprise readiness | — | D | D | D | — |
| Value proposition | C | C- | C | C- | C |
| **Overall** | **C-** | **D+** | **C-** | **D** | **C-** |

---

## 34. Customer Friction Analysis (ranked)

1. **No installable SDK or CLI.** Installation is blocked.
2. **Latency of 0.7–6 s per decision.** Inline use is impractical.
3. **PDP-only hosting.** The customer must build enforcement themselves or self-host MCPGate with no package.
4. **API sprawl:** 895 routes and duplicate families.
5. **Hard learning curve:** terminology (L5, E-numbers, moats, "Supreme").
6. **Default policy after the trust upgrade.** Customers must discover they need tool rules.
7. **Revocation lag.**
8. **Debugging:** good, since stage details are excellent.

---

## 35. Production Readiness

**Verdict: PILOT ONLY.** The hosted decision and approval API is suitable for low-stakes, non-inline use. Everything in E8–E42 is **DEMO / RESEARCH**.

---

## 36. Security Readiness

| Area | State |
|---|---|
| Authentication | Implemented (keys); no SSO |
| Authorization | Partial (F-02) |
| Tenant isolation | Implemented, measured |
| Encryption | TLS implemented |
| Key management | Partial (keys on a shared host) |
| Audit | Implemented |
| Revocation | Partial (20 s) |
| Supply chain | Partial (SBOM, cosign present; no published package) |
| Vulnerability management | Partial (disclosure page) |
| Incident response | UNKNOWN |
| Pen test | Missing |
| Abuse controls | Missing |

**SECURITY-READINESS: D+.**

---

## 37. Enterprise Readiness

**NOT READY.** Missing:

- SSO;
- HA;
- SOC 2 / ISO / third-party testing;
- an SLA backed by more than one host;
- a distributable deployment;
- policy administration UI depth;
- regional data residency evidence.

---

## 38. Letter Grade Scorecard

| Category | Grade | Evidence level | Customer impact | Biggest gap |
|---|---|---|---|---|
| Architecture | C | L1–L2 | Confusing | 26 kernels; libraries ≠ live path |
| Implementation | C+ | L3 | Medium | Unwired code mass, 1 M LOC |
| Governance | C- | L7 (measured) | High | One approval → broad allow (F-02) |
| Security | C- | L7 | High | F-01, F-02, F-08 |
| E8 | C+ lib / N/A live | L3–L4 | High (claimed, absent) | Not deployed; F-03, F-05 |
| Identity | C | L7 | Medium | Revocation lag |
| Execution | D+ | L2–L3 | High | PDP only; mesh simulated |
| Evidence | B- | L7 | Positive | Payload not signed (F-06) |
| Verification | C+ | L5 | Medium | Unpinned verifier keys (F-04) |
| Testing | B- | L3–L4 | Low | Misses F-03, F-05 |
| Performance | D | L7 | Very high | 0.67 s p50, 2.6/s |
| Reliability | C- | L7 | High | Single host, failed soak |
| Developer Experience | C- | L7 | Very high | No SDK distribution |
| Enterprise Readiness | D+ | L1–L7 | Very high | SSO/HA/attestations |
| Interoperability | D+ | L2–L3 | High | MCP demo, A2A unverified |
| Product | C- | — | High | No clear single product |
| Differentiation | C | — | Medium | Signed + consensus records |
| Technical Moat | D+ | — | — | Reproducible in quarters |
| Customer Value | C- | — | — | Approval queue + audit trail |
| PBFT / Consensus | B | L7 (self-attested) | Low | One provider, operator-run faults |
| Public Truthfulness | C+ | — | Medium | Ticker overclaims |

| Summary grade | Value |
|---|---|
| Overall engineering | **C+** |
| Customer readiness | **D+** |
| Security readiness | **D+** |
| Production readiness | **PILOT ONLY** |
| Enterprise readiness | **NOT READY (D)** |
| Developer experience | **C-** |
| Evidence / verification | **B-** |

**Methodology.** These grades are not averaged. Engineering credits genuine depth (cluster, records, tests, honest registry) and is capped by what reaches the live path. Customer readiness is capped by the hardest blockers: no SDK, latency, PDP-only hosting and default-policy escalation.

**Grade justification.**

- **No A grades.**
- **What prevents A for the B grades:**
  - PBFT and Evidence: third-party reproduction, a second provider, pinned keys and a payload-bound signature.
- **Minimum work to reach B for the C grades:**
  - Governance: scope trust upgrades, add default exfil/escalation rules, revocation without cache.
  - DX: publish the SDK.
  - Verification: pin keys.
- **Causes of the D grades:**
  - Performance: architectural (synchronous consensus on the hot path on 2 vCPU).
  - Enterprise: missing implementation.
  - Execution mesh: missing integration (simulation only).
  - Moat: missing adoption.

---

## 39. Critical Findings

No finding reaches CRITICAL. None gives an unauthenticated party authorization, crosses tenants, or forges a live signed decision. The hosted architecture is a PDP, so "bypass" by not asking is by design. The closest are F-02 and F-04 together with F-07, which combine into a **false production claim** risk.

---

## 40. High-Priority Findings

### F-01: Revoked agent keys keep authorizing for up to 20 s

| Field | Detail |
|---|---|
| Severity | 🟠 HIGH |
| Component | `platform-gateway/main.py:86`, `:583` (entitlement cache) |
| Claimed | Revocation halts the agent |
| Actual | ALLOWED at +0 s after `POST /fabric/agent-keys/{id}/revoke` → 200 `{"status":"revoked"}`; 402 by +30 s |
| Reproduction | `scratchpad/hosted2.py`, `hosted3.py` |
| Root cause | Positive entitlement results are cached for 20 s, and revocation does not invalidate the cache |
| Fix | On revoke, invalidate the cache entry (same process) and publish a revocation epoch (multi-process). Never cache positive results across a revocation |
| Verification | Revoke-then-decide in the same second returns non-ALLOWED |
| Status | OPEN |

### F-02: One human approval upgrades an agent to `normal` trust for every low-risk action

| Field | Detail |
|---|---|
| Severity | 🟠 HIGH |
| Component | `trust_state.py` trust earning; default tool rules |
| Claimed | "Nothing runs without authority: the default is no"; approvals are "for this specific action" |
| Actual | Approving one email to `a@x.com` lets the same agent get ALLOWED for: email with an attachment to `attacker@evil.example`; `http_post` to `evil.example`; `update_record {"role":"admin","where":"1=1"}` |
| Reproduction | `scratchpad/evade.py` |
| Security impact | Data exfiltration and privilege-escalation-shaped calls are permitted by default |
| Root cause | Trust is a per-principal scalar, not scoped to tool, target or recipient |
| Fix | Scope earned trust to (tool, target class). Require N approvals across distinct actions. Ship default holds for new egress destinations, mass-update SQL and role/permission fields |
| Verification | Rerun `evade.py`; all four become REQUIRE_APPROVAL |
| Status | OPEN |

### F-03: E8 token replay after restart

| Field | Detail |
|---|---|
| Severity | 🟠 HIGH (library; latent for production because E8 is not deployed) |
| Component | `cain45/l5/kernel.py:326` `AuthorizationRegistry` |
| Actual | A single-use token that committed in process A executes again in a fresh process B |
| Root cause | Nonce and sequence state live in memory only |
| Fix | Persist spent nonces (or the quorum-committed spend) before execution. Reject tokens issued before the registry epoch |
| Verification | A test that restarts the registry |

### F-04: Bundle verifiers trust the bundle's own key (31 of 33)

| Field | Detail |
|---|---|
| Severity | 🟠 HIGH (evidence forgery of published artifacts) |
| Component | `scripts/cain45/verify_e9..e42.py` (all but E23) |
| Actual | A re-signed forged E42 bundle reports INTACT 1460/1460 |
| Fix | Pin the publisher key in each verifier and in `PINNED_SIGNER_KEYS.json`. Publish the fingerprint out-of-band (GitHub, DNS TXT). Make verifiers print "INTACT (self-consistent, signer UNPINNED)" otherwise |
| Verification | Rerun the forgery; it must report BROKEN |

### F-05: `ActionCommitBoundary.commit()` does not verify the token signature

| Field | Detail |
|---|---|
| Severity | 🟡 MEDIUM (latent: all callers authorize first) |
| Fix | Call `gat.verify_signature(self.pub)` in `commit()`; add a test |

### F-06: Signed decision record does not cover tool arguments

| Field | Detail |
|---|---|
| Severity | 🟡 MEDIUM |
| Component | `fabric_control_plane.py:1737` `_decision_digest` |
| Actual | The signed fields are path, verdict and stages. The payload and its hash are absent |
| Impact | An ALLOWED record for `send_email` cannot prove which recipient was authorized |
| Fix | Add `payload_sha256` to the digest under schema v4 |

### F-07: Ticker and hero claims exceed the hosted reality

| Field | Detail |
|---|---|
| Severity | 🟠 HIGH (false production claim risk) |
| Component | Homepage ticker (`build_pages.py` facts) on all 3 sites |
| Fix | Qualify every ticker line with where it holds ("in the E8 library", "on cain-mr-01"). Drop "A tool call runs only with…" for hosted. Drop "L5" and "Supreme" |

### F-08: No cross-agent or aggregate limits on the hosted path (collective authority)

| Field | Detail |
|---|---|
| Severity | 🟠 HIGH |
| Fix | Per-tenant aggregate egress and volume budgets across agents, on by default |

### F-09: Throughput about 2.6 decisions/s; p50 0.67 s

| Field | Detail |
|---|---|
| Severity | 🟠 HIGH (customer) |
| Fix | Move consensus off the synchronous hot path (sign locally, order asynchronously with bounded lag) or make it opt-in per tenant. Get off the shared 2 vCPU host |

### F-10: Unauthenticated, unverified signup grants a 5M-decision trial instantly

| Field | Detail |
|---|---|
| Severity | 🟠 HIGH (abuse/DoS against a 2.6/s system) |
| Fix | Email verification or captcha before activation. Per-IP rate limit. Lower trial quota |

### F-11: E39–E42 code is uncommitted, unbacked-up, yet published live

| Field | Detail |
|---|---|
| Severity | 🟡 MEDIUM |
| Fix | Commit before publishing; gate the publisher on a clean tree |

### F-12: Production host shared with multiple autonomous coding agents editing the served tree; unencrypted `cad.key` in the repo root

| Field | Detail |
|---|---|
| Severity | 🟡 MEDIUM |
| Fix | Separate the build host from the serving host. Deploy only from tagged commits. Move keys out of the tree |

### F-13: Two approval APIs; the governance variant takes the tenant from a header

| Field | Detail |
|---|---|
| Severity | 🟡 MEDIUM (needs follow-up; I did not test whether the header can name another tenant) |
| Verification required | Call `/fabric/governance/approvals` with tenant B's ID using tenant A's key |

### F-14: E22 not implemented

| Field | Detail |
|---|---|
| Severity | 🔵 LOW |
| Detail | No artifacts in the repo |

### F-15: The bad-key response is 402 instead of 401

| Field | Detail |
|---|---|
| Severity | 🔵 LOW |

---

## 41. Top 25 Fixes (priority order)

| # | Problem | Target / files | Test / evidence |
|---|---|---|---|
| 1 | F-02 trust over-generalization | `trust_state.py`, tool rules: scoped trust + default egress/escalation holds | `evade.py` all held |
| 2 | F-01 revocation lag | `main.py` entitlement cache invalidation | Revoke→decide same-second test |
| 3 | F-07 overclaims | `build_pages.py` ticker/titles | Claim-lint against registry `limits` |
| 4 | F-04 unpinned verifiers | `scripts/cain45/verify_e*.py`, pinned keys out-of-band | Forgery test → BROKEN |
| 5 | Publish SDK (PyPI/npm) | `sdk/`, `cain_sdk/`, CI publish workflow | `pip install` from clean venv |
| 6 | F-09 latency | Async consensus / tenant opt-in; dedicated host | p95 < 50 ms at 100 rps |
| 7 | F-10 signup abuse | `/subscribe/free/signup` | Rate-limit + verification tests |
| 8 | F-08 aggregate limits | Fabric pipeline budgets | Multi-agent exfil test held |
| 9 | F-06 payload in signed digest | `fabric_control_plane.py` schema v4 | Offline verifier checks payload hash |
| 10 | F-03 persistent E8 registry | `cain45/l5/kernel.py` | Restart-replay test |
| 11 | F-05 sig check in commit | `kernel.py` | Forged-via-commit test |
| 12 | Omission defaults in `check_bindings` | Strict: missing live value = UNVERIFIED | `current={}` test denies |
| 13 | Tautological `current` in fabrics | `spatial_autonomy.py`, `collective_fabric.py`, etc. | Live-state injection tests |
| 14 | Decide: wire E8 into hosted path or stop calling it the boundary | Gateway / docs | Live E8 bundle |
| 15 | F-11 commit-before-publish gate | Publisher scripts | CI check |
| 16 | F-12 split build/serve hosts | Ops | Deploy record from tag |
| 17 | Packaged MCPGate (container/Helm) | `deploy/helm/mcpgate-boundary` | Clean-cluster install |
| 18 | Collapse 26 kernels → 1 documented one | Refactor | Import graph |
| 19 | API surface trim (895 → documented core) | Routers | OpenAPI < 100 paths public |
| 20 | Gateway HA (2+ hosts) | Infra | Failover drill |
| 21 | SSO (OIDC/SAML) for console | Accounts | IdP integration test |
| 22 | Real LLM agent integration test (LangGraph/OpenAI Agents + MCP) | `examples/` | Recorded run with real model |
| 23 | Second provider for cluster | Infra | Cross-provider fault bundle |
| 24 | Third-party pen test | External | Report |
| 25 | F-13/F-15 API consistency | Approvals, auth codes | Contract tests |

---

## 42. 30/60/90-Day Roadmap

**Days 0–30**

- **MUST:** fixes 1–4, 7, 9, 11, 15.
- **SHOULD:** 5, 12.
- **RESEARCH:** whether consensus belongs on the hot path at all.

**Days 31–60**

- **MUST:** 5 (SDK), 6 (latency), 8, 10, 17 (packaged MCPGate), 22 (real agent integration).
- **SHOULD:** 13, 14, 16.

**Days 61–90**

- **MUST:** 20 (HA), 21 (SSO), 24 (pen test).
- **SHOULD:** 18, 19, 23.
- **NICE TO HAVE:** console polish, marketplace.

---

## 43. Final Evidence Matrix

| Claim | Impl | Source | Test | Result | Artifact | Hash | Sig | Verifier | Deployment |
|---|---|---|---|---|---|---|---|---|---|
| Hosted decisions are signed | ✓ | `fabric_control_plane.py` | ✓ | ✓ measured | signed-record | ✓ | ✓ | my re-impl ✓ | ✓ live |
| Tenant isolation | ✓ | fabric | ✓ | ✓ measured | — | — | — | — | ✓ live |
| Consensus ordering | ✓ | `cain_mr_client.py` | ✓ | ✓ (proofs) | hourly-proof | ✓ | ✓ | self | ✓ live |
| E8 single crossing point | ✓ lib | `kernel.py` | ✓ | gaps F-03/F-05 | bundle | ✓ | ✓ | unpinned | **✗ GAP** |
| Single-use leases (hosted) | ✗ | — | — | ✗ measured | — | — | — | — | **✗ GAP** |
| E42 one canonical kernel | ✓ lib (uncommitted) | `supreme_platform.py` | ✓ | INTACT | bundle | ✓ | ✓ | **forgeable** | **✗ GAP** |
| <15 ms decisions | — | — | — | ✗ 670 ms | — | — | — | — | **✗ contradicted** |
| Independent verification | — | — | — | 0 | — | — | — | — | **✗ none** (stated honestly) |

---

## 44. Final Engineering Assessment

There is real engineering here:

- a working multi-region PBFT cluster with signed proofs;
- a coherent hosted decision pipeline with good stage-level explanations;
- correct tenant isolation;
- self-approval refusal;
- offline-verifiable signed records;
- a claims registry more honest than most startups'.

Around that core sits roughly a million lines of mostly unwired library code, produced at about one "evolution" per day. Each evolution has its own benches, self-consistent verifiers and homepage line. That volume is the main liability:

- it dilutes the real product;
- it multiplies kernels;
- it inflates headline claims beyond the registry's own limits;
- it diverts effort from the unglamorous gaps that decide adoption: SDK distribution, latency, defaults, revocation, HA and key pinning.

**CAIN-42 is less mature than its architecture suggests.** Its *evidence discipline* is materially stronger than its *headline marketing* suggests.

---

## 45. Final Customer Assessment

| Customer reaction | Detail |
|---|---|
| Would love | Stage-by-stage verdict explanations; human approval queue with second-party rule; offline-verifiable signed decisions; honest limitations page |
| Would question | Why consensus is on the authorization hot path; what "L5" and "E42 Supreme" mean; why 895 routes |
| Would be impressed by | Live 4-region PBFT with hourly signed agreement; the claims registry with FAILED/SIMULATED statuses |
| Would be frustrated by | No `pip install`; 0.7–6 s decisions; duplicate APIs |
| Would block deployment | Latency; single host; no SDK; PDP-only hosting with no packaged enforcement point |
| Would trigger security review | Default ALLOW of exfil/escalation after one approval; 20 s revocation lag; unpinned evidence verifiers; shared build/serve host |
| Would trigger procurement review | No SOC 2 or pen test; single operator; no SLA backing; trial abuse exposure |
| Would cause abandonment | First integration attempt via SDK fails at install |
| Would earn an internal recommendation | If SDK, latency and defaults were fixed: "signed, explainable approval layer for agent tool calls" is a credible wedge |

### Final question

> *If you were a senior AI engineer evaluating CAIN-42 as a potential customer TODAY, based solely on demonstrated evidence, would you adopt it, pilot it, wait for specific capabilities, or reject it?*

**Wait for specific capabilities. A tightly scoped, non-inline pilot is defensible only for asynchronous human-approval and audit-trail use.**

The factual basis:

1. Enforcement is advisory on the hosted path.
2. Default policy permits exfiltration and escalation-shaped calls after one approval [MEASURED].
3. Decisions take 0.67 s at p50 and saturate at about 2.6/s [MEASURED].
4. No SDK is installable [MEASURED].
5. Revocation lags by up to 20 s [MEASURED].
6. The strongest assets are real and verifiable: signed records, tenant isolation and a live BFT cluster. They are not yet packaged into something a team can deploy inline.

The capabilities to wait for are fixes 1, 2, 5, 6 and 17 from §41.

---

### Audit side effects (disclosure)

In production I created, via public endpoints:

- 2 free accounts: `forensic-audit-20261001@example.com` and `forensic-audit-20261001b@example.com`;
- 4 agent keys (`audit-bot`, `audit-bot2`, `audit-bot3`, `evade-bot`), all now revoked;
- about 250 decision records under tenant `free_501ad2090c61374b`.

No live data was modified by tests: the test runs used a private mount namespace with tmpfs over `/app/data`.
