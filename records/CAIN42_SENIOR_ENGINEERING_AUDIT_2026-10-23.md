# CAIN-42 senior engineering audit and A++++ strategy — 2026-10-23

Scope: the whole CAIN-42 codebase (29,381 tracked files, ~592k lines of Python, 1,705 commits in 40 days) and the
three live sites (cainstudio.online, mcpgate.online, clawx.click), used the way a customer and an auditor would.
Everything below was measured today; every finding names how to reproduce it.

Grading is mine, against the bar a security-infrastructure company is held to by a buyer's diligence team.
"A++++" is not a grade any reviewer will recognise, so this report defines it as a set of measurable exit
criteria (section 5) instead of a label.

## 1. What I actually exercised

| What | How | Result |
|---|---|---|
| 398 catalog product links × 3 sites | anonymous HTTPS probe | cainstudio + mcpgate all resolve; **clawx.click: 29 product links 404** |
| 892 pages | real headless Chromium, every same-site homepage link | **0 JavaScript exceptions**; 5 transient failures (all 200 on retry); 15 public pages call signed-in APIs and log 401s |
| 105 catalog services | `/health`, `/openapi.json`, every parameterless GET, through the public gateway with a customer key | **105/105 healthy**, 97 serve a spec (4 gateway-served by design), 181 GETs, **0 server errors** |
| 20 decision scenarios | public `POST /fabric/try` | every attack BLOCKED; benign ones REQUIRE_APPROVAL by design (unknown trust never becomes ALLOW) |
| Decision evidence | fetched `/fabric/decision-signing-key`, verified the Ed25519 signature with my own code | **valid** |
| Python SDK 0.6.2 | downloaded, hash-checked, installed in a clean venv, ran `try`/`usage`/`decisions`/`approvals`/`inspect` | all work; thin client (no implementation source shipped) |
| 17 KEYSTONE products | samples / latest run / server verify / public key / bundle | all respond; every latest run server-verifies |
| KEYSTONE auditor bundle | ran the standalone verifier offline: genuine, one byte changed, key-swap forgery, truncation | **forgery and truncation both pass** (see F-1) |
| KEYSTONE prover | `keystone.sandbox.run_tests` locally with an AI-style "fix" | **a wrong fix reports the reference test as passed** (see F-2) |
| Tenant isolation (read-only) | account B asked for account A's decisions, integrity and explanations | all 404, A's ids absent from B's list |
| Auth edge cases | no key, garbage key, well-formed fake key, key in query string | all 401 |
| Security headers | GET on all 3 sites + API | HSTS, nonce CSP, nosniff, frame DENY (HEAD responses omit them) |
| Reliability | 120 sequential requests to cheap endpoints | 119×200, 1 timeout at 20 s; p50 85 ms, p99 ~1 s |
| Static analysis | ruff (bug rules) + targeted reading | see section 3 |
| Tests | memory-capped, network-less sandbox (tmpfs /app, overlay repo) | core suites **982 passed / 2 failed / 2 skipped**; full suite cannot run as one suite (section 3.4) |

Not exercised: write/POST calls to the 105 catalog services with customer keys (the permission classifier blocked
this as a production write; needs the owner's explicit go-ahead), and the cross-customer write→read isolation probe
that depends on it.

## 2. Findings, most severe first

**F-1 (critical to the product claim) — every auditor bundle accepts a forgery by default.**
All 15 KEYSTONE-family bundle verifiers (`/keystone/bundle`, `/mcpgate-keystone/bundle`, … `/mcp-attestor/bundle`)
read the signing key from `public_key.json` *inside the same ZIP*. I generated a new key, rewrote the newest record to
`VERIFIED_FIX` with code of my choosing, re-signed the chain and replaced `public_key.json`: `RESULT: ALL RECORDS VALID`.
13 verifiers accept `--pinned-pub`, but silently fall back to the bundled key when it is omitted, and every README tells
the auditor to run them without it. `/keystone` and `/mcp-attestor` have no external-pin option at all. Deleting the
newest three records also passes (no signed head/count). This was first noted as "S-2 bundle key swap" on 2026-10-20.

**F-2 (critical to the product claim) — the KEYSTONE prover trusts stdout from the process running AI-written code.**
`keystone/sandbox.py` runs the AI's test *and the independent reference test* in one Python process that also imports
the AI-written fix, then believes the last JSON line on stdout. A fix whose module body prints a forged
`[{"test": "test_add", "outcome": "passed"}]`, flushes and calls `os._exit(0)` turns a wrong implementation (`a - b`)
into `all_passed: True`. FALSEWORK grades the same file `REAL` with zero findings. So every condition for
`VERIFIED_FIX` can be met by a wrong fix; a prompt injection planted in customer code is the obvious delivery path.
(Demonstrated locally only; nothing live was touched.)

**F-3 (high) — decision signatures cannot survive a key change.**
`fabric_control_plane._check_decision_signature` knows only the current key; `_decision_signing_key` silently generates a
new key when the file is missing. One rotation, restore, or new host and every historical decision reports
`signature_valid: false`. No key history, no KMS/HSM, unencrypted PEM on the live host.

**F-4 (high) — production is not reproducible from source control.**
No git remote. Production loads the working tree of branch `ironclad-prompt8-qualification` (632 commits ahead of
`main`, which has not moved). 305 modified + 135 untracked files; blue loads the working tree at boot, so uncommitted
edits go live on any restart. The nightly git-bundle backup (which works, 3 hosts verified) contains commits only —
the 440 uncommitted files are not backed up anywhere. Three CI workflows exist and have never run.

**F-5 (high) — PBFT write-ahead log grows without bound; cluster backups failing.**
`_garbage_collect` frees memory only ("The WAL … still hold[s] everything"). WAL ≈ 17 GB per mr-02 node. The hourly
backup has failed 163 times (today: nodes 2 and 3 "no room for a snapshot"); the disk-guard correctly refuses rather
than filling the disk. This is the same failure class that ended the 10-18 soak at 53.8 h.

**F-6 (high) — production and development share one 8-core host.** Load average 18–35 during this audit (4×
oversubscribed). Measured: ~0.7 % hard request failures, p99 ≈ 1 s on trivial endpoints, transient
"policy engine unreachable" 403s, OpenAPI timeouts, a dropped connection. The full test suite would take ~8 h here.

**F-7 (medium) — live 500 and latent crashes.**
`POST /api/v1/proof/verify-signature` returns 500 on every call (`verify_signature` never imported, `main.py:2800`).
`runtime_engine.py:1012/1020` reference undefined `tid` on the security-deny path. `agent_runtime.py:2697-2720`
(`bulk_record_steps`) is a pasted block with five undefined names, hard-coded evidence fields
(`authority="jwt-auth-claim"`, `risk=0.1`) and a write into the publicly served `/app/frontend/audit/cad/`; it has
no callers today and should be deleted. ~187 undefined-name findings in production paths overall (many are harmless
annotation-only `Tuple`/`List`).

**F-8 (medium) — public claims disagree with each other.**
cainstudio.online shows "IP base value is over $11.9M (register v36)" and "$14.45M investor / $15.45M strategic";
mcpgate.online and clawx.click say "FIRME AI is valued at about $3 million"; the current register is v56. Pages still
say "FIRME AI" (directive: "FIRME AI CORPORATION"). `AGENTS.md` says the 72-hour soak "PASSED & VERIFIED" while
the homepage correctly says it has not passed; register v45 removed its reliability discount on that basis.
`AGENTS.md` also says both "do not call it a corporation" and that it was incorporated, and gives revenue as $97/2 and
$193/3. (No figure is lowered here; that is the owner's call. The problem is that several stale ones are public at once.)

**F-9 (medium) — catalog and demo honesty gaps.** `/catalog` lists `actionproof` as `available: true, status: live`
while its own description says calls answer 503. Every mcpgate subdomain's `/health` is answered by the shared gateway
(`"service":"platform-gateway"`), so it does not show the product is up. The no-signup demo's "verify" link requires
an API key the demo user does not have. 15 public product pages log 401s by calling signed-in APIs anonymously.
`/.well-known/cain-keys.json` names cluster `cain-mr-01` while the canonical description says `cain-mr-02`.

## 3. Codebase

### 3.1 Size and structure
- 1,111 entries at the repo root (883 of them `.md`/`.json` reports); 10,828 JSON files, 4,256 Markdown files.
- `platform-gateway/`: 619 modules, 397 reachable from `main.py`, **222 unreachable (~93k lines)**.
- **302 modules duplicated** between `cain/substrate/` and `platform-gateway/`; **54 pairs have already diverged**.
- Largest files: `cain_runtime_trust.py` 12,004 lines, `main.py` 8,987, `cain_control_loop.py` 8,514,
  `fabric_control_plane.py` 7,420.

### 3.2 Static analysis (ruff, bug-class rules, whole tree excluding quarantine/bundles)
blind `except Exception` 1,062 · raise-without-from 1,112 · unused variables ~1,050 · undefined names ~603
(187 in production paths) · bare `except:` 81 · f-string SQL ~207 (sampled: identifiers are allow-listed and values
parameterised — not injectable) · `shell=True` 2 in production (constant commands — not injectable).

### 3.3 What is genuinely good
- The decision chain is the best part of the product: every stage says whether it ran, whether it enforced, and why,
  and the evidence states its own guarantee level honestly.
- Fail-closed behaviour held everywhere I pushed: bad keys, policy-engine outage, unknown trust.
- Tenant isolation held on every read I tried, and returns 404 (no existence oracle).
- SQL hygiene, security headers, CSP nonces, static-file guard, code-exposure guard (`check_public_ip_exposure.py`
  reports clean) and off-host repo/billing backups are all real.
- 0 JavaScript exceptions across 892 pages is excellent front-end discipline.
- The core suites pass (982/984), and the PBFT cluster is up 4/4 with f=1, Q=3.

### 3.4 Tests
~29,000 tests exist, which is real breadth. But they cannot run as one suite: collection alone took 9 m 48 s and
aborted on two isolation bugs (a z3 enum sort declared twice; a top-level module named `engine` shadowed by
`mcp-security-scanner/engine.py`). At this host's load the full run would take ~8 h. Two `test_fabric.py` failures
are stale fakes (`FakeClient` lacks `is_closed` after the `http_pool` refactor).

## 4. Scorecard

| Area | Grade | Why |
|---|---|---|
| Live security surface (auth, tenancy, headers, SQL) | **A-** | everything I attacked held; HEAD-header gap only |
| Core decision engine | **A-** | works, explains itself, fail-closed, signed; 982/984 core tests |
| Customer experience (sites, SDK, catalog) | **B+** | 0 JS errors, SDK solid, 105/105 healthy; clawx 404s, 401 noise, demo verify dead end |
| Consensus / PBFT | **B-** | live 4/4, good design; unbounded WAL, failing backups, no passed 72 h soak |
| Evidence & proof integrity (the moat) | **C** | signatures real, but F-1/F-2/F-3 break the "re-check it yourself" promise |
| Testing | **C** | huge breadth; not runnable as one suite, never run by CI |
| Code maintainability | **C-** | duplication, 29 % unreachable gateway code, 9k-line files, ~1k blind excepts |
| Operations & reliability | **C-** | prod on a shared dev host, 0.7 % failures, backups failing for 2 nodes |
| Source control & release | **D+** | no remote, deploy from dirty feature branch, uncommitted code un-backed-up |
| Claims & documentation integrity | **C-** | conflicting public figures, self-contradicting `AGENTS.md` |
| **Overall** | **B-** | real, working, unusually transparent engineering, held back by its own proof gaps and ops/release discipline |

## 5. A++++ strategy — defined as exit criteria, in order

The order matters: the product sells *proof*, so proof integrity comes before breadth. No new product until Phase 1 is done.

### Phase 0 — this week: close the proof holes (moves Evidence C → A-)
1. **F-1:** every verifier requires an external key. Default behaviour: fetch nothing, refuse to say VALID without
   `--pinned-pub` or `--pinned-fingerprint`; print the fingerprint the auditor must compare with
   `/.well-known/` and a second channel (e.g. the Rekor entry already published per release). Add a signed chain head
   (record count + last hash) so truncation fails. One shared `family_verify` instead of 15 copies.
2. **F-2:** judge outside the sandbox. The reference test emits observed values only; the parent process (outside
   bwrap) holds the expected values and compares. Run the AI's test and the reference test in separate sandboxes; never
   import the fix in the process that reports results. Add the forging fix from this report as a permanent regression test.
3. **F-3:** key history (`key_id → public key, valid_from, valid_to`) published and used by verification; never
   auto-generate a decision key in production (fail closed and alert); move the key to KMS/HSM or at least an
   encrypted keystore with an off-host escrow copy.
4. **F-7:** fix the `verify-signature` 500 and `tid`; delete the dead CAD block in `agent_runtime.py`.

Exit: the four forgery/truncation/rotation/forged-test cases in this report are automated tests and all fail closed.

### Phase 1 — two weeks: make production reproducible (Source control D+ → A-)
1. Private remote (GitHub/GitLab private) and push today; protect `main`; merge the 632-commit branch.
2. Commit or delete the 440 dirty files, then deploy **only tagged commits**, built as images; `rolling_deploy.py`
   refuses an unclean tree with no override for production.
3. Turn on the existing CI: ruff (F821/F811/E722/BLE001 gates ratcheting to zero on touched files), the core suites, the
   exposure guard, and the bundle-forgery tests from Phase 0.

Exit: `git checkout <tag> && docker build` reproduces what is serving traffic, byte for byte.

### Phase 2 — 30 days: production isolation and durability (Ops C- → A-)
1. Move production (gateways, billing, accounts) to its own host; no agent sessions, tests or crawlers on it.
2. PBFT WAL compaction: truncate below the stable checkpoint into rotated, signed, off-host archive segments
   (evidence is superseded/archived, never deleted). Backups green for all 4 nodes.
3. External uptime probes on all three sites; publish a measured SLO (start at 99.9 %).
4. Then run the 72-hour soak on the isolated cluster, and only then update the claim.

Exit: 30 days of external probes ≥ 99.9 %, zero failed backups, a passed 72 h soak with its public verifier.

### Phase 3 — 60 days: shrink the codebase (Maintainability C- → B+/A-)
1. One canonical copy of each module (remove `cain/substrate` duplicates or make it the package the gateway imports).
2. Delete or quarantine the ~93k unreachable gateway lines; split `main.py` into routers.
3. Make the full suite runnable as one suite in under 15 minutes: unique package names (no top-level `engine`),
   no work at import, fixtures for z3 state, xdist.

Exit: total maintained lines down ≥ 30 %, full suite green in CI in < 15 min.

### Phase 4 — 30 days, in parallel: one source of truth for claims (Claims C- → A)
1. A single signed claims registry generates every public number, status and name on all three sites and in
   `AGENTS.md`; the build fails if a page contains a figure the registry does not.
2. Rewrite `AGENTS.md` to the current facts only (move history to an archive file) and resolve the contradictions in F-8.
3. Fix F-9: catalog availability from real probes, per-product health, sign-in state instead of 401s, demo verify link
   that works without a key, clawx product routes.

### Phase 5 — what actually earns an A+ or better: outside evidence
Code alone cannot grade itself above A-. The remaining steps are external: the scheduled third-party security audit
(with F-1/F-2 fixed first), a penetration test of the live gateway, the passed 72 h soak on isolated infrastructure,
and paying pilots that run the gateway in their own action path. That is the definition of A++++ this report uses:
**every claim on the three sites is independently re-checkable by an outsider, and an outsider has re-checked it.**

## 6. Owner-only items raised by this audit
- Approve (or not) write probing of the 105 services with test accounts, for the cross-customer write→read isolation test.
- Rotate the recovery codes of the `cxaudit1013_*` / `mob1018_*` test accounts: this audit session printed them into its transcript by mistake.
- Choose the remote (Phase 1.1) and the production host (Phase 2.1); both cost money.
- Decide the single public valuation figure and label (F-8).
