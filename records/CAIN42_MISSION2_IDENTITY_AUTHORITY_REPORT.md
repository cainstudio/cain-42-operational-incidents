# CAIN-42 Mission 2 -- Universal Agent Identity + Authority Fabric: forensic implementation report

Date: 2026-10-06. Session: cain-studio-platform-23. Base: `60a9e448` (the first test baseline was taken at that
HEAD). Status: **PRE-PRODUCTION; NOT LIVE until the gateway restarts.** Authoritative design document:
`docs/identity/CAIN42_AGENT_IDENTITY_AUTHORITY.md`.

Scope note: two other sessions ran Missions 1 and 3 at the same time. MCPGate's boundary internals (`cain/mcp_proxy.py`)
belong to Mission 1 (session -15). This mission therefore plugs into MCPGate through its existing restriction-only
gate slot and does not edit `mcp_proxy.py`.

## 1. What already existed (Phase 0)

* **Live identity layer:** `platform-gateway/identity_engine.py` (Ed25519 identities, six kinds, lifecycle,
  rotation, delegation, capability check, impersonation check, nonce cache, audit log), served by
  `identity_api.py` at `/fabric/identity/*` with key-derived tenant (fixed 2026-09-23). Runtime attestation lives
  in `agent_identity_attestation.py` at `/fabric/attestation/*`, and DID documents in `did_documents.py`.
* **Sprawl:** 34 identity-related modules in `platform-gateway/`. Only `identity_api`, `agent_identity_api` and
  `did_documents` are mounted by `main.py`; the rest (`cain_identity_sovereignty_19`, `cain_delegation_graph_42`,
  `cain_passport`, `cain_agent_trust_passport`, ...) are libraries or dead code. `cain45/l5/{agent_identity,
  authority_fabric,capability,passport}.py` is a separate, library-only E9/E14 identity/passport stack.
* **Hosted decision path:** `/fabric/try` and `/fabric` decide on billing agent keys (`ak_...`), not on
  `identity_engine` identities.
* **No signed passport existed** over the live identity: no model/tool posture binding, and no authorization
  bound to an exact request at the identity layer.

IDENTITY -> AUTHORITY -> ACTION -> EVIDENCE (before): identity_engine identity -> capability list (+ implicit
inheritance, + delegation) -> per-module checks (mcp_proxy capability token, agi boundary, trust kernel) ->
identity_audit_log. PRINCIPAL -> AGENT -> MODEL -> TOOLS -> SUBAGENTS -> ACTIONS (before): owner key -> identity
(parent_id) -> model/tools **unbound** (only a self-reported runtime digest in attestation) -> children via
parent_id -> actions not bound to identity at all on the hosted path.

## 2-6. Vulnerabilities

| ID | Severity | Finding | Status |
|---|---|---|---|
| M2-V1 | High | **Implicit inheritance.** A child holding only `tool:read` passed `check_capability` for every capability its parent held, including `tenant:admin`, `identity:revoke` and `fabric:approve`. Consumers include the trust kernel's root-key admin gate, the AGI control boundary, agent_security and `/fabric/identity/capability/check`. This made the F-1004-04 attenuation moot. | Fixed |
| M2-V2 | High | **Root revocation did not cut downstream delegation.** H -> child A -> delegation A->B: after revoking or suspending H, `check_capability(B)` and `verify_delegation` still answered allowed/valid. | Fixed |
| M2-V3 | Medium | `rotate_credentials()` on a SUSPENDED identity set it ACTIVE, silently and with no reactivation event. | Fixed |
| M2-V4 | Medium | `check_impersonation()` ignored whether either party was suspended, revoked or expired. | Fixed |
| M2-V5 | Medium | `GET /fabric/attestation/{agent}?tenant=<anyone>` answered without an API key. Verified live (read-only probe) on all 3 domains. Only writes were gated. | Fixed in code; **live until restart** |
| M2-V6 | High | **Nonce race.** `check_and_consume_nonce()` did SELECT, then INSERT OR IGNORE, then `True`: 81 of 200 six-thread trials accepted one nonce more than once. All replay protection built on it was racy. | Fixed (0/200) |
| M2-V7 | Low | `verify_credential(check_expiry=False)` verified an identity whose status was already `expired`. | Fixed |

Remaining (not fixed, documented): the passport/identity audit log is not tamper-evident. There is no cross-node
revocation. `PassportGate` is opt-in. The hosted `/fabric` path does not use identities or passports. Reserved
`_cain_*` arguments still reach the downstream tool unless the proxy strips them (a Mission 1 file). The
behaviour change from M2-V1 may deny callers that relied on inheritance; they must now grant children explicitly.

## 7-17. Architecture

Identity, capability, delegation, passport schema, model/tool identity, revocation, attestation, MCPGate
integration, evidence and the API are specified in `docs/identity/CAIN42_AGENT_IDENTITY_AUTHORITY.md` §1-11.
In short:
* The passport (`cain.agent-passport/v1`) is an issuer-signed Ed25519 document over canonical JSON,
  domain-separated.
* The posture fingerprint binds model, runtime, prompt, memory and tools. A change is classified as NONE,
  REISSUE, REAUTHORIZE or REVOKE.
* An authorization is a 30 s, single-use, issuer-signed decision bound to the request digest.
* `PassportGate` enforces this at MCPGate.
* Evidence goes to the existing `identity_audit_log`; no second evidence system was added.

## 18. API/SDK changes

New: `/fabric/identity/passport/{issuer, issue, verify, check-action, verify-authorization, {id}/status,
{id}/{renew|reissue|rotate|suspend|restore|revoke}}`. Library: `agent_passport.*` and `PassportGate`. No public
SDK change: the `cainstudio` public package exposes no identity API, and adding one is an owner decision under
the code-stays-secret directive.

## 19-22. Tests and results

| Suite | Tests | Result |
|---|---|---|
| `tests/test_mission2_agent_passport.py` (passport ops, authority derivation, model/tool substitution, revocation, adversarial, cross-tenant, MCPGate bypasses, evidence, standalone verifier, 2 disabled-defence non-vacuity checks) | 80 | 80 pass |
| `tests/test_mission2_identity_authority.py` (M2-V1..V7 + lifecycle invariants) | 18 | 18 pass; **13 fail on HEAD's identity_engine** (fail-before verified), 5 invariants pass both ways |
| `platform-gateway/tests/test_mission2_passport_api.py` (HTTP through main.app) | 6 | 6 pass |
| `platform-gateway/tests/test_tenant_read_gate.py` (+2 for M2-V5) | 28 | 28 pass; the new case returned 404 (handler ran, no key) with the fix removed |
| Regression: all 70 files that use identity_engine + MCPGate proxy suites + Mission 1 boundary + above | 962 | 961 pass, 1 timing flake (`test_mcp_proxy_midflight_revocation::test_revocation_after_call_withholds_result`, asyncio.sleep under load avg 26; passes 4/4 isolated, does not import identity code) |

Baseline before changes: the same 70 files, 787 passed. Two of those tests asserted the M2-V1 behaviour
(`test_identity_engine::test_inherited_capability`, `test_identity_trust_decay::test_expired_parent_grants_no_inherited_capability`).
Both were rewritten to keep their intent (explicit grant, parent bound) under the new rule; neither was deleted.

Adversarial results (all DENY, each with its own reason code): missing / expired / revoked / suspended /
superseded passport; wrong agent; wrong tool; wrong capability; wrong target; wrong tenant; wrong environment and
purpose; risk above ceiling; out-of-range, unknown and non-numeric parameters; expired or revoked capability; root
revoked or suspended; delegation revoked; altered parameters, target or context after authorization; model
provider, family and version substitution; tool endpoint and provider substitution; forged passport (tampered and
attacker issuer); forged authorization; another agent's key; revoked key; replayed request; concurrent replay (1
of 8 wins); stale request; stale authorization; restart; revocation store raising.

Multi-tenant: tenant B cannot read, verify, revoke or issue for tenant A's passports, cannot present A's passport,
and cannot delegate across tenants. Covered both in the library and over HTTP.

## 21. Performance (`artifacts/mission2/BENCH.json`)

In process, sqlite WAL on tmpfs, single thread, n=2000. The 4-vCPU host was at load average ~32 during the run,
so treat these as upper bounds. Max RSS 109 MB.

| Operation | p50 ms | p95 | p99 | p99.9 | ops/s | CPU ms/op |
|---|---|---|---|---|---|---|
| passport verify offline | 0.19 | 0.36 | 1.46 | 6.8 | 3824 | 0.20 |
| passport verify online | 1.63 | 2.42 | 4.67 | 20.4 | 557 | 1.65 |
| capability lookup | 0.84 | 1.84 | 4.01 | 27.0 | 939 | 0.85 |
| delegation verify | 0.85 | 1.21 | 3.24 | 10.0 | 1042 | 0.86 |
| revocation check (identity) | 0.49 | 1.08 | 3.29 | 13.2 | 1551 | 0.51 |
| authority evaluation (check_action) | 3.04 | 9.66 | 42.1 | 110 | 215 | 3.06 |
| authorization verify + consume | 3.89 | 11.9 | 31.6 | 215 | 171 | 3.90 |
| MCPGate WITHOUT identity fabric | 0.65 | 2.39 | 4.76 | 15.6 | 1051 | 0.69 |
| MCPGate WITH identity fabric | 11.3 | 30.6 | 74.9 | 195 | 66 | 11.2 |

The cost comes from roughly 15 short-lived sqlite connections and 4 commits per call, which follows
identity_engine's open-per-call pattern. Security checks were not removed to improve these numbers.

## 23. Remaining limitations

See the design doc §13. The main ones:
* Not live.
* Opt-in at MCPGate.
* The hosted decision path is unaffected.
* Single node.
* Software-only attestation.
* No device, robot or vehicle identity kinds.
* Tools are identified by a descriptor digest, not by their own keys.
* The audit log is not tamper-evident.

## 24-25. Files changed and tests added

Changed: `platform-gateway/identity_engine.py` (M2-V1..V4, V6, V7), `platform-gateway/identity_api.py` (passport
routes), `platform-gateway/main.py` (one line: `/fabric/attestation` added to the tenant read gate),
`tests/test_identity_engine.py` and `tests/test_identity_trust_decay.py` (inheritance assertions updated),
`platform-gateway/tests/test_tenant_read_gate.py` (+2 tests).
New: `platform-gateway/agent_passport.py`, `scripts/mission2/verify_agent_passport.py`,
`scripts/mission2/bench_identity_fabric.py`, `artifacts/mission2/BENCH.json`,
`docs/identity/CAIN42_AGENT_IDENTITY_AUTHORITY.md`, this report, `tests/test_mission2_agent_passport.py`,
`tests/test_mission2_identity_authority.py`, `platform-gateway/tests/test_mission2_passport_api.py`.

## 26. Reproduce

```
python3 -m pytest -q -p no:cacheprovider tests/test_mission2_agent_passport.py tests/test_mission2_identity_authority.py
cd platform-gateway && python3 -m pytest -q -p no:cacheprovider tests/test_mission2_passport_api.py tests/test_tenant_read_gate.py
python3 scripts/mission2/bench_identity_fabric.py --n 2000
python3 scripts/mission2/verify_agent_passport.py passport.json --issuer-key <key from GET /fabric/identity/passport/issuer>
```

## 27. Capability matrix (Mission 2 success criteria)

| Question | Answered by | State |
|---|---|---|
| Who is acting | identity + request signed by its current key | Implemented, tested |
| What it is | identity kind, passport `agent_type` | Implemented (6 kinds) |
| Who owns it | passport `owner_id`, `identity.created` actor | Implemented |
| What model it runs | passport posture; mismatch at the boundary is DENY | Implemented; the runtime self-reports its posture |
| What tools it has | passport tools + fingerprints | Implemented (descriptor binding) |
| What capabilities it has | identity explicit caps (bounded) + passport caps | Implemented, tested |
| Who delegated its authority | `delegation_chain`, delegations, audit | Implemented |
| What it may do now | `check_action` -> request-bound authorization | Implemented, tested |
| What it may not do | reason-coded DENY | Implemented, tested |
| When authority expires | passport and identity expiry, 30 s authorization | Implemented |
| Whether revoked | online verify; offline verifier says it cannot tell | Implemented, single node |
| Cryptographically verifiable decision | issuer-signed authorization + standalone verifier | Implemented |
| Enforced at execution | `PassportGate` at MCPGate | Implemented, **opt-in, not live** |

## 28-30. Grades (this session's assessment, not a certification)

* **Production readiness (identity/authority fabric): C+.** Tested and integrated, but not deployed, opt-in, and
  not on the hosted path.
* **Security (identity layer): before D+ (seven authority defects, three of them high), after B-.** The open
  items are a non-tamper-evident log, single-node revocation, and self-reported posture.
* **L5 governance, identity/authority dimension: C+ -> B-.** Authority is now explicit, bounded, request-bound
  and revocation-checked at the moment of use, but only where an operator enables the gate.
