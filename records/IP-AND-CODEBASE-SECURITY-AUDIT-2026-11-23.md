# CAIN-42 IP & Codebase Security Audit + Hardening Record (2026-11-23)

**Organization:** FIRME AI CORPORATION  
**System:** CAIN-42 AGI–RSI superorganism (**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**)  
**Audit Date:** `2026-11-23`  
**Scope:** All 4 production hosts (`atl` `45.76.60.231`, `lax` `45.76.169.191`, `mia` `207.246.66.130`, `sjc` `149.28.193.50`), all 3 public domains (`cainstudio.online`, `mcpgate.online`, `clawx.click`), Hugging Face Space (`vicentenoriega/CAIN-42`) & Dataset (`vicentenoriega/cain-42-evidence`), git remotes, secrets/keys, and file permissions.

---

## 1. Breach / Intrusion Check — Clean

- **Zero unauthorized SSH logins** across all 4 servers:
  - `lax`, `mia`, `sjc`: 100% of accepted SSH sessions originated solely from Atlanta (`10.88.0.1` / `45.76.60.231`).
  - `atl`: 100% of accepted SSH sessions originated solely from the founder's US carrier/home IPs (`174.208.*`, `174.236.*`, `73.12.214.210`, `67.174.52.66`).
- **Zero real secrets leaked** in tracked git files or public web roots (`.env` is `600 root:root` and untracked; all regex hits in `MALICIOUS.json` / demo presets are synthetic test fixtures).
- **Zero public GitHub remotes** attached to this repository; `git remote -v` pushes exclusively to the 3 private offsite bare repos (`drwx------ root:root /root/cain-repo.git`).
- **Core proprietary IP remains 100% private** (never published on web roots, GitHub, or HF): the entire AGI–RSI superorganism engine (`cain/cain2027/unified/` E110–E155), `platform-gateway/main.py`, `fabric_control_plane.py`, 7-moat runtime modules (`trust_state.py`, `security_context.py`, `trust_graph.py`, `adversarial_engine.py`, `cain_sentinel.py`, `cain_trust_kernel.py`), billing/accounts/marketplace, 268 suite products, Talos engines, private databases, and all Ed25519/API keys.

---

## 2. Vulnerabilities Found & Hardened Immediately

1. **Empty `DOCKER-USER` Chain on Atlanta (`45.76.60.231`):** Docker bypasses UFW; ports `8420` and `7946` (`cain-node`) were reachable from the public internet.
   - **Fixed:** Applied `/root/cain-ops/restrict_exposed_ports.sh` (`legacy`, `prometheus`, `postgres`) restricting `8420,7946` to the 4 cluster peer IPs and dropping external `9090,55432,55433`. Updated `deploy/scripts/cain-firewall-guard.sh` (runs every minute) to auto-restore `DOCKER-USER` if Docker ever restarts and flushes it.
2. **Exposed Internal Ports on `lax`, `mia`, and `sjc`:**
   - `lax` & `mia`: UFW had `2380/tcp` (etcd peer), `8420/tcp`, and `7946/tcp` open to `Anywhere`. Restricted to cluster/etcd peer IPs only.
   - `sjc`: `cain-proxy` (`19023`) and 14 backend microservices (`8405`–`8418`) were published on `0.0.0.0` without `DOCKER-USER` rules. Locked `DOCKER-USER` on `sjc` to cluster peer IPs only and persisted via `/root/cain-ops/restrict_sjc_ports.sh` (`@reboot`).
3. **11,000+ Active SSH Brute-Force Attacks Without `fail2ban` on `atl`, `lax`, `mia`:**
   - **Fixed:** Installed and enabled `fail2ban` (`sshd` jail: `maxretry=5`, `findtime=10m`, `bantime=24h`, cluster peers + active founder IP allowlisted) on `atl`, `lax`, and `mia` (joining `sjc`). Actively banning attackers immediately (`92.118.39.71` etc.). Password login preserved until SSH public keys are added so the founder is never locked out.
4. **Stray Public HTTP Server on `0.0.0.0:8931` (`PID 588492`):**
   - **Fixed:** Terminated stray `python3 -m http.server 8931` process and confirmed port `8931` closed.
5. **Sensitive File Permissions & Stray Temp File:**
   - **Fixed:** Removed legacy `/root/.ssh/.node1_pw_tmp` (Sep 15) and tightened `/root/.cain-e1*`, `/root/.cain-e8*`, `/root/.cain-integ`, `/root/.cain-launchpad`, `/root/.cain-sell` from `755` to `700`.
6. **Agent Source Diff Filtering on `cainstudio.online`:**
   - **Fixed:** Updated `platform-gateway/static_guard.py` (`GuardedStaticFiles`) to block `*_agent.diff` and `*.patch` in addition to `.pyc/.git/.env/.pem/.key/.db/.sqlite`.
7. **Automated Verification Script:** Created `scripts/ops/ip_security_audit.py` to continuously verify all 4 hosts, firewalls, `fail2ban`, permissions, and public 404 leak blocks.

---

## 3. Intentional Public Releases Requiring Founder Decision

The following were intentionally published by earlier open-source/open-core releases and **have already been downloaded by automated crawlers** (observed in `/etc/traefik/logs/access.log`):

- **`https://cainstudio.online/open-source/downloads/cain42-open-core-0.1.0..0.1.7.{tar.gz,zip,bundle}`** + **`https://cainstudio.online/git/cain42.git`** + **Hugging Face `vicentenoriega/CAIN-42/static/downloads/cain42-open-core-*`** (Apache-2.0): contains `cain_pbft_engine_33.py`, `cain/mcp_proxy.py`, `cain45/l5/*` (106 files), `cain_sdk`, `falsework`, `proofloop`.
- **`https://cainstudio.online/cainstudio-0.6.0-py3-none-any.whl`** & **`downloads/cain_sdk-2.0.0-py3-none-any.whl`** (client SDKs).
- **`platform-gateway/frontend/proof/bundle/e148-confirmatory-rsi-2026-11-22/source_diffs/e147_to_e148_agent.diff`** (13.8 KB diff of E147→E148 research agent; blocked in `static_guard.py` on next gateway reload).

If FIRME AI CORPORATION wants `cain42-open-core` and `/git/cain42.git` taken offline (or stripped down to SDK + offline verifiers only), confirm and they can be removed from both `cainstudio.online` and Hugging Face immediately.
