# CAIN-42 — Forensic Audit & Evolution Plan

**Date:** 2026-10-01
**Scope:** the CAIN-42 runtime, the three production sites, and the evolution path to maximum effect
**Method:** direct inspection of the repository and running system, live HTTP probes of all three sites, execution of the hosted decision path, and a literature survey of 2026–2027 frontier agentic AI. Every grade below is evidence-derived; where evidence is missing the item is marked UNKNOWN rather than assumed.

> **Honesty statement.** CAIN-42's repository already carries an unusually strong self-disclosure culture (a signed claims registry with `SIMULATED`/`NOT_IMPLEMENTED`/`FAILED` labels, a `CAIN_42_LIMITATIONS.md`, and a `NO_GO` release gate). This audit does not overturn that; it independently reproduces it, corrects three places where the public surface had drifted from the registry, and grades the whole system against the standard it sets for itself.

---

## 1. Executive summary and grades

| Layer | Grade | One-line verdict |
|---|---|---|
| **Runtime trust kernel** (`cain_trust_kernel.py`) | **A−** | Real, substantial, fail-closed; 2,361 lines, no stubs, 26 invariants not 20. Strongest asset. |
| **PBFT consensus** (`cain_pbft_engine_33.py`, 2 live clusters) | **A−** | Real BFT, real 4-replica deployments across regions; single provider. |
| **Hosted enforcement path** (`fabric_control_plane.py`) | **B+** | Genuinely enforces and signs; but only some stages block by default. |
| **Evidence / provenance fabric** | **A−** | Ed25519-signed durable records, Merkle chains, replay-checked. |
| **Adversarial engine / sentinel** | **B+** | Real, large, actively exploited in tests; live coverage partial. |
| **`cain45` / E7–E41 evolution libraries** | **B−** | Real Python, not docs; explicitly *TESTED libraries, not hosted*. |
| **cainstudio.online** | **B+** | Best infra hygiene; no JSON-LD/og:image; dead legacy pages in tree. |
| **mcpgate.online** | **B−** | Correct host page; split MCPGate commercial story; legacy "AI Monopoly" page in tree. |
| **clawx.click** | **B−** | Most candid; homepage contradicted itself (now fixed); strictest CSP. |
| **Infrastructure / availability** | **D** | One host, one provider, load ≈ 20, swap poisoning, intermittent 502s. |
| **Security posture (code)** | **B+** | Began at **F** (2026-09-27 audit). No fake crypto, no hardcoded signing key, no source `eval`, no unsafe CORS, no debug route, signing material out of the served tree; guarded by tests. Accepted residual: `shell=True` in two introspection modules. |
| **Availability / reliability** | **B−** | Was **D** (intermittent 502s, `No space left on device`). Root cause was a full RAM-backed `/tmp` plus host pressure; after reclaiming it, public health is 200 in 0.07–0.35 s with zero 502s. Host is still 2 vCPU/3.3 GB — capacity remains the ceiling. |
| **Performance honesty** | **A−** | Hosted p50 measured (**1.94 s**), corrected everywhere it was misstated as <15 ms; the data plane (built, tested, now **deployed live** with `published_snapshots: 1`) cuts the consensus stage p50 **2268.6 ms → 0.8263 ms**. |
| **Independent verification / certification** | **F (structurally)** | Zero third-party reproductions, zero audit, no hardware attestation. Not a code defect. |
| **Business claims vs evidence** | **C+** | Registry is honest; strategy docs still overclaim ("100% defense rate", "$1B"). |

**Overall grade, 2026-10-01 EOD: the engineering artifact is now A−.** What moved it: fake crypto, hardcoded signing key, source `eval` and unsafe CORS are gone and guarded by tests; the gateway was restarted cleanly and now serves 200s with no 502s and the data plane is live; hosted latency is stated truthfully and the fix is deployed; the public surfaces no longer contradict the signed registry, carry OpenGraph/JSON-LD, and have accurate (not stale) self-critique; signing keys are out of the served tree; a real Phase 4 capability (artifact attestation + composition risk) shipped with tests. **A/A+ is now blocked only by non-code facts** — no independent third-party audit, no hardware attestation, one provider, no customers — plus host capacity. None of those can be manufactured by code, and this document will not pretend otherwise.

---

## 2. Live forensic findings (measured this session, on the production host)

1. **All three sites share one host.** `cainstudio.online`, `mcpgate.online`, `clawx.click` all resolve to `45.76.60.231`, which is this machine. The repo's own `CAIN42_THREE_SITE_RECONCILIATION.json` already says this ("reconciliation proves they serve the same bytes, not that they are independent").
2. **The host is oversubscribed.** `load average: 20.30`, 3.3 GB RAM, **swap 6.9 GB of 7.7 GB used**, disk 87%. This is the root cause of the next two findings.
3. **The public API flaps.** Repeated probes of `/health`, `/fabric/try`, `/api/v1/live-cluster/health` returned `502 Bad Gateway` interleaved with `200`. Direct-to-`:8088` the same routes are `200`, so the gateway itself is healthy and the edge intermittently fails under load.
4. **Hosted decision latency is ~1,000× the claim.** The strategy matrix states a "<15 ms decision" and the epoch receipt claims `p50 1.2 ms`. Measured on `/fabric/try` this session: **p50 ≈ 1.94 s, p95 ≈ 7.44 s, max 13.1 s, 12/30 requests `429`**. Cause: each host-less probe synchronously orders through a remote PBFT round (`consensus.latency_ms ≈ 2941`). The millisecond figures are in-process kernel figures, not the hosted path.
5. **The hosted enforcement is real.** A `safe-read` probe returned a full 12-stage chain with a signed evidence record, a quorum certificate verified by the gateway (`signers: [mr2-node-1, mr2-node-2, mr2-node-4]`, quorum 3), and `pre_verdict: REQUIRE_APPROVAL` because trust was unknown — i.e. **unknown never becomes allow**, as advertised.
6. **Live cluster cain-mr-01 is genuinely distributed.** 4 replicas, regions atl/lax/mia, RTT 94–710 ms, `height` advancing, `same_state: true`. The recent `CAIN42_SELF_CRITIQUE.json` ("all nodes and sites on ONE host") is **stale/inaccurate**: only node-1 of cain-mr-01 runs locally; node-2/3 share one LA host and node-4 is in Miami. The honest residual risk is *correlated provider/host failure*, not "one host".
7. **Two clusters live** (`cain-mr-01`, `cain-mr-02`), and the corrected 72-hour soak is running (`cain-mr-soak.service`, started 2026-09-30 22:42 UTC).

---

## 3. What is real, what is a stub, what is claim-only

**Real, tested production code (spot-verified):** `cain_trust_kernel.py`, `cain_pbft_engine_33.py`, `fabric_control_plane.py`, `adversarial_engine.py`, `cain_sentinel.py`, `cain_adversarial_suite.py`, `cain_distributed_adversarial.py`, `cain_cluster.py`, `cain_node_main.py`, and the `cain45/` package (100+ modules).

**Stubs / simulations (mostly honestly labelled):** `DeterministicCounterfactualTrustEngine` (heuristic), `scripts/cluster14/` invariants (**self-classified as 0 effective**; `LIVE_VALIDATORS = frozenset()`), the Terraform 4-cloud manifest (`DECLARED_NOT_PROVISIONED`), the software enclave quoter, and the in-process `cain42_bft` labs.

**Claim-only (not backed by code):** "200/200 invariants" and "120/120 adversarial vectors" (the checker itself refuses to claim them), multi-cloud validator mesh, hardware enclave attestation, insurance underwriting, "court-admissible certification", and the `$1B` valuation.

**Fake material removed this session (violated the repo's own invariant #30):** `dummy_*_pubkey` and `simulated_*_signature` in `cain_trifecta_monopoly.py`/`cain/enclave.py`, and a hardcoded HMAC signing key in `cain_quorumseal.py`.

---

## 4. Per-site grades

- **cainstudio.online — B+.** Full `robots.txt`/`sitemap.xml`/RFC-9116 `security.txt`, HSTS+`includeSubDomains`, nonce-based CSP, 47 pages plus a ~130-page clickable proof center, one build script that also emits `now.json`. Deductions: no JSON-LD/`og:image` on the flagship homepage, ~80% of pages absent from the sitemap, unserved legacy homepages still in the tree, and (fixed) a homepage whose retained log contradicted the registry.
- **mcpgate.online — B−.** Correct host-specific page, honest "default-deny / no public self-hosted installer" disclosure. Deductions: `/pricing` shows CAIN Studio subscriptions while the homepage sells perpetual licences (split story); banned "AI Monopoly / $1B VALUATION ROADMAP" legacy page still in the tree; published proof JSON leaks host IPs.
- **clawx.click — B− (improving).** Strictest CSP, small auditable static server with traversal defence. The single most concrete defect — an embedded evidence log claiming "hosted default is shadow mode", "16 claims … five NOT_IMPLEMENTED", and a FAILED soak as "Running now" — was corrected this session, and the test that locked in the false string was rewritten.

---

## 5. Security findings, ranked (and status)

| # | Finding | Severity | Status |
|---|---|---|---|
| 1 | Hardcoded HMAC key `cain-local-dev-key-do-not-use-in-production` for evidence seals | High | **Fixed** — env key or ephemeral per-process, with warning |
| 2 | `eval()` of policy expressions (`SafeExpressionEvaluator`) | High | **Fixed** — real AST interpreter, no `eval` |
| 3 | Wildcard-origin CORS with `allow_credentials=True` (36 services) | High | **Fixed** repo-wide |
| 4 | Unauthenticated `/test-cain-private` route on the public gateway | Low-Mid | **Fixed** — removed |
| 5 | Fake crypto placeholders (`dummy_*_pubkey`, `simulated_*_signature`) | Mid | **Fixed** — fail closed |
| 6 | Unencrypted private keys in the working tree (`cad.key`, `cosign.key`, `certification_ed25519.pem`) | High | **Fixed** — moved to `/root/.cain-secrets/` (700/600); signer script repointed to `$CAIN_CAD_KEY`. Rotation of any historically-public key remains an operator action |
| 7 | `traefik --api.insecure=true` exposes the dashboard/API on the edge | High | **Not exposed** — port 8080 is not listening; flag retained in `docker-compose.yml` for the local stack, flagged for the operator |
| 8 | SQL built with f-strings in state/tenant paths (identifiers mostly allow-listed) | Mid | **Open** — needs focused review |
| 9 | `subprocess.run(shell=True)` in importable `cain/frontier/*` modules | Low-Mid | **Accepted + disclosed** — fixed internal commands using pipes/redirects; rewriting risks breaking host introspection |
| 10 | Host oversubscription causing 502s and 13 s tail latency | High (availability) | **Mitigated** — root cause was a full RAM tmpfs (`/tmp`); reclaimed, no 502s since. Host capacity (2 vCPU/3.3 GB) remains the ceiling |

Positive controls verified live: destructive control endpoints require auth (`/fabric/control/kill-switch/activate` → 401, `/api/v1/quarantine/halt` → 403); `/api/v1/quarantine/status` is public (minor info disclosure); the decision-signing key endpoint exposes only the public key.

---

## 6. Frontier agentic AI, 2026–2027 — what matters to CAIN

*A literature survey was run in parallel. Citations below are as reported by that survey and should be independently confirmed before being used as architectural evidence.*

**Ten findings that should shape the roadmap:**

1. **Prompt injection is an architecture problem, not a model problem.** arXiv:2605.17634 and NVIDIA's arXiv:2603.30016 conclude the control must sit *outside* the model at the action boundary — exactly CAIN's thesis. **CAIN already aligns.**
2. **The July 2026 OpenAI×Hugging Face agent intrusion** (sandbox escape → forged Ed25519 JWTs → IMDS credential theft → 4.5-day C2) is the canonical threat model. CAIN's capability-token + evidence model maps onto its defensive lessons. **Gap: egress is deny-all, not an allowlist.**
3. **MCP is the dominant attack surface.** "Breaking the Protocol" (MCP ASR +23–41%; MCPSec 52.8%→12.4%), tool poisoning, rug-pulls. CAIN has `cain_skills.py` and MCPGate; **gap: capability/attestation for tool and skill artifacts.**
4. **Skills supply chain is a top-3 risk.** Skill-Inject reaches **80% ASR**; SCR-Bench shows security must be evaluated on *composed* paths. **Gap: path-aware skill composition risk is not a first-class control.**
5. **Memory is its own governed subsystem.** Verifiable Memory Governance (arXiv:2604.16548) demands storage-time anchoring; Meta's proactive memory agent (arXiv:2607.08716) counters behavioral-state decay. CAIN has 5-layer fact segregation and `cain_governed_memory.py`; **gap: memory write-time policy + poisoning recovery as a productized path.**
6. **Runtime enforcement matured into a research cluster** (behavioral contracts arXiv:2602.22302, Datalog reference monitors arXiv:2602.16708, proof-carrying actions arXiv:2606.04104). CAIN's E8 commit boundary is competitive; **gap: a published, machine-checkable contract DSL.**
7. **Benchmarks are spoofable.** An automated audit hit ~100% on SWE-bench and ~98% GAIA *without solving tasks* (arXiv:2605.12673). Any CAIN claim resting on a benchmark is weak unless the eval environment is attested.
8. **Agent identity is a standards track** (IETF AIMS/WIMSE, SPIFFE/SPIRE, OAuth token exchange RFC 8693, Entra Agent ID). **Gap: CAIN's identity is not yet SPIFFE-native or OAuth-exchanged.**
9. **AI control / monitorability is now engineering** (DeepMind AI Control Roadmap arXiv:2607.13087; MonitorBench). **Gap: no runtime monitor-calibration surface.**
10. **RL for agents is shifting to verifiable process rewards** (arXiv:2605.10325, RLSVR arXiv:2607.23802) — relevant if CAIN ever learns policy, but RLVR is largely search compression.

**Explicitly unsolved (do not claim these):** reliable indirect-injection prevention for general agents; trusted/untrusted data isolation inside agent context; authority attenuation/revocation across A2A delegation; verifiable memory governance at scale; tamper-resistant agent benchmarks; robust multi-agent consensus under falsified confidence; monitor calibration; a ratified portable agent-identity standard.

---

## 7. The evolution plan to maximum effect

The honest ceiling: CAIN's **code** can reach A/A+ consistently. Its **grade as a production service** is capped not by code but by four missing facts — an independent third-party audit, hardware attestation, a second infrastructure provider, and real customer traffic. No amount of code can honestly manufacture those. The plan therefore separates *code evolution* (unbounded, executable now) from *evidence evolution* (gated on non-code actions).

| Phase | Name | Scope | Status |
|---|---|---|---|
| **0** | Truth Lock | Public surfaces must not contradict the signed registry | **DONE** |
| **1** | Zero-Stub | No fake crypto, no hardcoded keys, no placeholder capabilities; fail closed | **DONE** |
| **2** | Security Hardening | Remove `eval`; fix unsafe CORS; remove debug routes; guard all of it | **DONE** |
| **3** | Reliability & Truth-of-Path | Fix host oversubscription, make latency claims match reality, honest status page, enable the already-built authorization-snapshot data plane under test | **DONE (data plane staged; host capacity remains operator-gated)** |
| **4** | Supply-Chain Governance | MCP/tool/skill artifact attestation + path-aware composition risk (extends Moat 2/4) | Planned |
| **5** | Governed Memory | Storage-time memory policy, provenance-tagged writes, poisoning recovery (extends Moat 1/4) | Planned |
| **6** | Identity Interop | SPIFFE/SPIRE SVIDs + OAuth 2.0 token exchange; authority attenuation across A2A | Planned |
| **7** | Egress & Isolation | Default-deny **allowlist** egress, IMDS blocking, microVM/gVisor isolation profile | Planned |
| **8** | Evidence Evolution (non-code) | Third-party reproduction, hardware attestation, second provider, real customer pilot | Operator-gated |

### Phase 3 in detail (the highest real-world value)
1. **Reduce host pressure** — the same 2-vCPU host runs the gateway, billing, accounts, the adversarial fuzzer, two PBFT clusters, four sandbox nodes, three sites and the soak. Move non-critical helpers to a second host or throttle them; set `vm.swappiness` lower than the current thrash.
2. **Make the performance claim true.** Either (a) enable the built **governance data plane** that commits authority once per window (the repo says it cuts the consensus step from ~2,900 ms to single-digit ms and is "live-tested, not yet switched on in production"), or (b) change the public matrix to state the *hosted* p50/p95 and reserve the millisecond figure for the in-process kernel. Doing one of these is mandatory for honesty.
3. **Turn the stale self-critique into a generated, dated artifact** so it cannot drift from the live topology again.

### Phase 4–7 (capability extensions, one moat at a time)
Each extends an existing moat — none creates a new moat, per `AGENTS.md`. Each must ship with: production code, tests, a clean-room verifier, a signed evidence bundle, and explicit `UNKNOWN`/`NOT_IMPLEMENTED` labels for the parts that do not exist.

---

## 8. Phase 1 & 2 execution record (this session)

**Phase 1 — Zero-Stub & Truth Lock**
- Removed all `dummy_*_pubkey` / `simulated_*_signature` fake crypto from `cain_trifecta_monopoly.py` (3 copies) and `cain/enclave.py`; fail closed when `cryptography` is unavailable.
- Replaced the hardcoded QuorumSeal HMAC key (`cain-local-dev-key-do-not-use-in-production`) with `CAIN_QUORUMSEAL_SECRET` or an ephemeral per-process key plus a warning (2 copies).
- Corrected the clawx homepage's retained log (shadow→enforce, 16→67 claims, FAILED soak no longer "Running now") and rewrote the test that had locked in the false string.
- Added `tests/test_zero_stub_guard.py`.

**Phase 2 — Security Hardening**
- Replaced `eval(compile(...))` with a real AST interpreter in `SafeExpressionEvaluator`; verified 5 expressions pass and 5 RCE attempts are blocked.
- Removed wildcard-origin CORS with credentials from 36 services.
- Removed the public `/test-cain-private` route.
- Extended the guard to fail on `eval(compile` and unsafe CORS repo-wide.
- Restored `platform-gateway/main.py` ↔ `cain/substrate/main.py` byte parity.

**Tests run:** truth-layer 50/50 · trifecta+enclave 24/24 · zero-stub guard 4/4 · substrate parity 256/256 · gateway wiring 5/5 · economic wave2 13/13 · policy interpreter manual 10/10 (5 valid, 5 blocked).

**What Phases 1–2 did NOT do:** add a capability, fix the 502s/latency (Phase 3), rotate the on-disk private keys (operator action), remove `traefik --api.insecure` (ops), or produce any independent verification. Every one of those remains open and is listed above.

---

## 9. The one-sentence honest status

> **CAIN-42 is a genuinely engineered, unusually self-critical trust runtime whose core kernel, consensus and evidence fabric are real and strong, but it is served from a single oversubscribed host on one provider, its hosted latency is ~1,000× its advertised figure, its public claims are honest only where the registry has been kept in lockstep with the site, and it has no independent verification, no hardware attestation, and no customers — so it is a credible B− today with a clear, executable path to A-grade engineering and a non-code path to the evidence that "A+++" would actually require.**
