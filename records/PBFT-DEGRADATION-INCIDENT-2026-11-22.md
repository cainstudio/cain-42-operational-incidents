# CAIN-42 PBFT Cluster Degradation Postmortem & Prevention Record (2026-11-22)

**Organization:** FIRME AI CORPORATION  
**System:** CAIN-42 Multi-Region PBFT Cluster (`cain-mr-03`: `atl`, `lax`, `mia`, `sjc`)  
**Incident Date:** `2026-11-22` (degradation onset `~15:45 UTC`, resolved `2026-11-22`)  
**Safety Impact:** **ZERO** (`0` state divergences, `0` conflicting quorum certificates, `0` quarantined nodes; `application_state_hash` remained identical across all 4 replicas throughout; quorum `3/4` remained alive).  
**Liveness / Observability Impact:** `cain-mr3-node-1` (`atl`, `10.88.0.1:29811`) became unresponsive to healthchecks and `/api/v1/cluster/pbft/status` (`gateway_rtt_ms > 12,000 ms`), marking `cain-mr-03` **`DEGRADED`** on `/api/v1/live-cluster/health`, triggering `EVIDENCE_UNAVAILABLE` and `VIEW_SPREAD` / `LAGGING_REPLICAS` in `cluster_health_snapshot.py`, and generating 700+ unnecessary view changes during the 48-hour soak.

---

## 1. Root Cause Analysis (6 Interlocking Defects)

### Root Cause #1 (Primary): O(N) Full-Table Scan in `ByzantineEvidenceLog.head()` on Every Status Poll
- **Location:** `platform-gateway/cain_pbft_engine_33.py` (`ByzantineEvidenceLog.head()` called by `get_engine_status()` → `GET /api/v1/cluster/pbft/status`).
- **Mechanism:** `head()` called `self.records()`, which read **every row** of `pbft_byzantine_evidence.db` and ran `json.loads()` on every payload synchronously on Uvicorn's single-threaded asyncio event loop, purely to return `recs[-1]["record_hash"]`.
- **Measured Live Inside `cain-mr3-node-1` (`28,116` rows / `28 MB`):**
  - Old `head()` (full scan + JSON parse): **`5,517.1 ms` (5.52 seconds per call)**
  - Fixed `head()` (`ORDER BY idx DESC LIMIT 1` + in-memory cache): **`0.21 ms` (`26,000×` faster)**
- **Cascade:** Because browsers (`/api/v1/live-cluster/status` every 15s), the 48h soak (`6s`), autoheal, hourly proofs, and watchdog polled `/pbft/status` faster than once per 5.5s, `cain-mr3-node-1` entered permanent event-loop starvation: Docker's 5s healthcheck timed out 41× consecutively (`unhealthy`), `/api/v1/live-cluster/status` timed out at `12s` (`DEGRADED: 1 replica(s) unreachable`), and peer consensus messages disconnected mid-body.
- **Ticking Clock Across All 4 Replicas:** `node-3` (`17,589` rows), `node-2` (`7,675` rows), and `node-4` (`6,045` rows) were all approaching the exact same event-loop cliff.

### Root Cause #2: Unbounded `DECISION_CHAIN_DIVERGENCE` Flooding in `pbft_byzantine_evidence.db`
- **Location:** `platform-gateway/cain_pbft_engine_33.py` (`_anchor_decision_chain`).
- **Mechanism:** Following a historical `parent_decision_hash` mismatch at sequence `386,370` on `2026-11-20` (same `application_state_hash`, different historical commit-certificate chain), `_anchor_decision_chain` appended up to **2 duplicate `DECISION_CHAIN_DIVERGENCE` rows at every single checkpoint (every 10 sequences) forever** — producing `28,116` rows (`28 MB`) in 48 hours on `node-1`.

### Root Cause #3: Synchronous Event-Loop Blocking on `GET /api/v1/cluster/pbft/evidence` + 5s Verifier Timeout
- **Location:** `platform-gateway/cluster_api.py` (`get_pbft_byzantine_evidence`) & `scripts/cain42_bft/byzantine_health.py`.
- **Mechanism:** `get_pbft_byzantine_evidence()` ran `records()` + full SHA-256 `verify_records()` synchronously on the event loop, blocking PBFT message handling for >10s and always tripping `byzantine_health.py`'s `5s` HTTP timeout (`EVIDENCE_UNAVAILABLE`).

### Root Cause #4: Unbounded `pbft_replay.db` Growth (`556 MB` / `3.3M` Expired Rows)
- **Location:** `platform-gateway/cain_pbft_engine_33.py` (`ReplayDefenseTracker.check_and_record`).
- **Mechanism:** Expired nonces (300s TTL) were evicted from `_memory_nonces` in RAM, but **never deleted from SQLite**, growing `pbft_replay.db` to `3,304,402` rows (`546–556 MB`) on every replica.

### Root Cause #5: Uncaught `ClientDisconnect` Flooding Multi-GB Container Logs + Missing Log Rotation
- **Location:** `platform-gateway/cluster_api.py` (`receive_pbft_message`) & `scripts/cain42_bft/deploy_multi_region.py`.
- **Mechanism:** When overloaded peers disconnected mid-stream, `request.stream()` raised `starlette.requests.ClientDisconnect`, logging a 40-line `ExceptionGroup` traceback on every disconnect. Combined with zero Docker log rotation (`LogConfig: {}`), container logs grew to `2.6 GB` (`node-1`), `1.1 GB` (`node-2`), `1.1 GB` (`node-3`), and `961 MB` (`node-4`).

### Root Cause #6: Stale `cluster_watchdog.py` Targeting Retired `cain-mr2-node-*` & Shared-Host CPU Contention
- **Location:** `scripts/ops/cluster_watchdog.py` & `scripts/cain42_bft/deploy_multi_region.py`.
- **Mechanism:** `cluster_watchdog.py` still listed retired `cain-mr2-node-1..4` instead of active `cain-mr3-node-1..4`, so it never truncated `cain-mr3` logs and reported `"container_not_running_needs_operator"` when `10.88.0.1:29811` hung. Additionally, on Atlanta (`10.88.0.1`), `cain-mr3-node-1` ran at default CPU shares competing against 113 other containers and batch research runs (host load `~28`).

---

## 2. Permanent Fixes Applied (Commit `b056150a0`)

1. **O(1) `ByzantineEvidenceLog.head()`:** Cached in memory on init and `append()`, backed by `SELECT record_hash FROM byzantine_evidence ORDER BY idx DESC LIMIT 1` (`5,517 ms → 0.21 ms`).
2. **Rate-Limited `DECISION_CHAIN_DIVERGENCE` Evidence Persistence:** Always logs the first divergence, any change in the dissenting node set, or once per `1,000` sequences while incrementing `byz_counters["decision_chain_divergence"]` on every checkpoint and never altering existing hash-chained records.
3. **Non-Blocking `/pbft/evidence` + Verifier Timeout:** Offloaded `records()` + `verify_records()` to `asyncio.to_thread()`; raised `byzantine_health.py` evidence timeout to `25s`.
4. **Bounded SQLite Replay Pruning:** `ReplayDefenseTracker` deletes up to `5,000` expired rows every `1,000` writes or `300s`.
5. **Clean `ClientDisconnect` Handling:** `receive_pbft_message` catches `ClientDisconnect` and returns HTTP `499` cleanly with zero traceback spam.
6. **Log Rotation, CPU Priority & Live Watchdog:** `deploy_multi_region.py` launches replicas with `--log-driver json-file --log-opt max-size=50m --log-opt max-file=3 --cpu-shares 4096`; `cluster_watchdog.py` targets live `cain-mr3-node-1..4` and truncates any `cain-mr*` container log `> 128 MB`.
7. **Regression Tests (`tests/test_pbft_evidence_perf_and_hygiene.py`):** 5 new regression tests + 39 existing PBFT safety tests (`44/44` passed).

---

## 3. Rollout & Verification

- Rolled out via `scripts/cain42_bft/deploy_multi_region.py b056150a047c42f6f1dee2f3d5669cef72f983c6 --rolling --topology mr03` (one replica at a time, primary last, preserving all `/app/data` volumes and Ed25519 keys, keeping rollback containers).
- Post-rollout live checks verified: `/api/v1/live-cluster/health?cluster=cain-mr-03` (`HEALTHY`, `4/4`), `cluster_health_snapshot.py --cluster mr03` (`SAFE`), `hourly_proof.py --cluster mr03` (`OPERATIONAL`), and `cluster_watchdog.py --apply` (`unreachable: []`).
