# PBFT safety incident — cain-mr-03, sequence 386,367 (found 2026-11-23)

**Status: CONFIRMED SAFETY VIOLATION. Not repaired. Evidence preserved.**
FIRME AI CORPORATION · CAIN-42 · AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL

## What happened
Two valid quorum commit certificates exist for **different requests at the same sequence** on cain-mr-03 (atl, lax, mia, sjc):

| View | Request digest at seq 386,367 | Commit signers (Ed25519, all signatures verified) |
|---|---|---|
| 781 | `ef04cb751522…` | cain-mr3-node-1, **cain-mr3-node-2**, **cain-mr3-node-4** |
| 782 | `7cc9070b41e0…` | **cain-mr3-node-2**, cain-mr3-node-3, **cain-mr3-node-4** |

node-2 and node-4 signed COMMIT for both. Each set is a valid 3-of-4 certificate under the pinned keys
(`verify_pbft_qc_bundle.ed25519_ok` over `msg_digest`, run 2026-11-23). The view change 781 → 782 did not carry
forward the request committed in view 781; the new primary proposed a different request at the same sequence, and
replicas that had already signed COMMIT for `ef04…` signed COMMIT for `7cc9…`. In view 782 `ef04…` was committed
again at sequence 386,368.

This is the same pattern as the 2026-11-15 incident on cain-mr-02 (node-2 and node-4 signed both 3-of-4
certificates). The fix shipped after that incident did not close this path.

## How it was found
- 43 of the last 48 cain-mr-03 hourly proofs were NOT_OPERATIONAL. Each wrote through node-1, which committed the
  write but refused the certificate: "decision chain diverged at checkpoint …; chained certificates above the last
  agreed anchor are not served".
- node-1 holds the view-781 certificate. Because decision hashes are chained, every later checkpoint hash on node-1
  differs from the quorum's, so its divergence guard (2026-11-16) refuses to vouch for any later history.
  **node-1 is the witness, not the faulty replica.**
- The 2026-11-22 degradation record treated this as a "historical parent_decision_hash mismatch at 386,370" and fixed
  the symptoms (evidence-log performance, log flooding); the underlying conflicting certificates were not examined.

## Impact
- Safety: one sequence has two conflicting committed decisions. Application state hashes agree across replicas
  (the conflicting requests did not change replicated state differently), but finality was violated once.
- Liveness/observability: node-1 refuses chained certificates; hourly proofs mis-report NOT_OPERATIONAL.
- The 48 h soak (2026-11-22) separately FAILED at checkpoint 0021 (see below); it does not establish safety either way.

## Evidence (private, mode 0600)
`/root/.cain-incidents/mr03-seq386367/`
- `node1_wal_386364_386370.json` (sha256 8435ce0540e8ea9e…): node-1 WAL rows incl. both COMMIT_CERTs and the view changes.
- `peers_qc_386367.json` (sha256 6fe4ab3ec858e24e…): commit/prepare QCs for seq 386,367 from node-2/3/4.

## Do NOT
- Do not "repair" node-1 from the quorum: it would erase the only replica holding the view-781 certificate.
- Do not describe cain-mr-03 as having intact PBFT safety until the view-change bug is fixed and re-tested.

## Related findings in the same investigation (2026-11-23)
1. **48 h soak FAILED at checkpoint 0021 (harness bug, fixed):** under governance-snapshot load the reply named
   sequence 569,840, which holds a `cain-governance-snapshot` write; the soak used that sequence's certificate as its
   own authorization and MCPGate correctly refused it (UNBOUND_EXPIRATION). Fix: `certificate_belongs_to()` in
   `scripts/cain42_bft/multi_region_soak.py` + regression test.
2. **Hourly proof mis-reported health (fixed):** it now fetches the certificate from another replica when the entry
   replica refuses, and names the refusing replica (`DEGRADED_UNTRUSTED_REPLICA`) instead of NOT_OPERATIONAL.
3. **Soak cluster carries production load:** the gateway's authorization-snapshot data plane writes to cain-mr-03
   about once per second (2,055 view changes in 33 h of soak). A soak on a shared production cluster measures that
   load, not the designed fault schedule.
4. cain-mr-01 "MINIMUM_QUORUM" is normal 3-of-4 finality (rotating non-signer); 48/48 recent proofs OPERATIONAL.

## Open (owner decisions)
- Quarantine cain-mr-03 for customer anchoring / authorization snapshots until fixed (as cain-mr-02 was after 11-15)?
- Engine fix: view change must re-propose any request a replica has signed COMMIT for; regression test that replays
  this exact 781 → 782 sequence. Not changed yet (production consensus code; needs review and a staged rollout).

## Update 2026-11-24 — fix deployed on cain-mr-03 (owner: "upgrade the pbft")
- The 2026-11-23 fix (911239c97) kept the left-view vote in memory only; a restarted replica forgot it. Hotfix `6f3460545` (b056150a0 + fix + durable `pbft_left_view`, written before a VIEW_CHANGE is signed) deployed to all 4 replicas 18:40–18:54Z, rolling, image mr-6f34605 (b056150 image + one file). Tests: 5/5 (3 fail on the first fix); reference model 5/5.
- Witness preserved: node-1 still holds the view-781 COMMIT_CERT; full WAL copy (5.9 GB, sha256 6914f617…) in `/root/.cain-incidents/mr03-seq386367/`; old containers `*-was-mr-b056150-*` kept for rollback.
- Cost: a replica that votes alone to leave a view stays out until the next view change (live: 18 of 27 samples in 560 s, 0 stalled). Anti-entropy step-down re-enters a lower view by its prior argument and resets the marker.
- Still open: new soak, quarantine stays, cain-mr-01 (b2005ba, patch does not apply cleanly), mr-03 48 h soak FAILED 13:25Z.

## Update 2026-11-26 — remaining view-change safety holes closed and deployed to BOTH cain-mr-03 and cain-mr-01
- Audit of `6f3460545` found four remaining view-change safety / liveness holes, all fixed in commit `253d410d6`:
  1. **Unsafe anti-entropy view step-down removed:** `anti_entropy_tick()` previously stepped `self.view` down to `target_view` and reset `pbft_left_view` downward when `newest < commit_index`, which could allow committing request A at `seq > newest` in the lower view and then re-adopting the already-signed higher `NEW_VIEW` to commit a conflicting request B at the same sequence. `PBFTWriteAheadLog.set_left_view()` is now strictly monotonic on disk (`MAX(pbft_left_view.view, excluded.view)`), and `anti_entropy_tick()` advances strictly forward instead of stepping down.
  2. **Primary proposal guard in left views:** `submit_request()`, `_propose_locked()`, `_resend_stale_proposals()`, `_redrive_outstanding()`, and `_drive_new_view_proposals()` now refuse to sign/broadcast `PRE_PREPARE` or `PREPARE` once `_has_left_view(self.view)` is true (Castro-Liskov 4.4).
  3. **Monotonic `NEW_VIEW` adoption & formation:** `_maybe_form_new_view_locked()` and `handle_new_view()` reject views already left (`_has_left_view(v)`) and durably advance `pbft_left_view` before installing the new view.
  4. **Primary-resignation liveness:** when the current primary of view `v` signs `VIEW_CHANGE(v+1)` (resigning leadership to the next primary), peers join `VIEW_CHANGE(v+1)` and `submit_request()` re-broadcasts the primary's `VIEW_CHANGE` so healed partitions rotate cleanly to `v+1` instead of stalling.
- Verification: `test_pbft_vote_after_view_change.py` 10/10, `test_cain42_pbft_view_divergence.py` 5/5, `test_pbft_leader_equivocation.py` 3/3, full 251-test PBFT suite + 5/5 exhaustive reference model (`test_pbft_reference_model.py`), and 100/100 Byzantine fuzz seeds (`n1..n4`, 25 each: `findings=0, safe=True, post_fuzz=ALLOW`).
- Deployed rolling (image `cain-cluster-node:mr-253d410`, `sha256:f50c7f205265…`) to **all 4 `cain-mr-03` replicas** (`atl`, `lax`, `sjc`, `mia`; primary last; `node-1` view-781 witness WAL preserved) AND **all 4 `cain-mr-01` replicas** (upgraded off unpatched `mr-b2005ba`).
- Live verification via `byzantine_health.py` (2026-11-26):
  - **`cain-mr-03`:** `verdict: SAFE`, 4/4 reachable, view `3033`, stable checkpoint `800810` (`PROVEN`), identical `application_state_hash`, `quarantined: []`, `findings: []` — and the new `propose_refused_after_view_change` guard already fired live once on `cain-mr3-node-1` (`prepare_refused_after_view_change: 4`, `commit_refused_after_view_change: 1`, `propose_refused_after_view_change: 1`).
  - **`cain-mr-01`:** `verdict: SAFE`, 4/4 reachable, view `1535`, height `143754`, `max_commit_spread: 0`, identical `application_state_hash`, `quarantined: []`, `findings: []`.
- Evidence bundle: `https://clawx.click/evidence/pbft-safety-hardening-2026-11-26/` (with clean-room `verify_pbft_hardening_offline.py`).
- Still open (honest limits): `cain-mr-03` stays quarantined for customer anchoring until a fresh 48 h soak completes and verifies; historical seq 386,367 violation is preserved, not undone; validators remain vendor-operated by FIRME AI CORPORATION (`witness_cosignatures: 1 operator, 0 independent` until a human submits `docs/strategy/WITNESS-NETWORK-APPLICATION-2026-11-16.md`).
