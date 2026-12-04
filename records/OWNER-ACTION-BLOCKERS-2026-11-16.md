# Owner-only blockers — exact actions

**Date:** 2026-11-16
**Purpose:** the items an AI agent cannot close because they require the owner, a third party, elapsed time, or a customer. Each entry states the action and the evidence that would close it.

| # | Blocker | Exact action | Evidence that closes it | Cannot be done by an agent because |
|---|---|---|---|---|
| 1 | IP is not assigned to FIRME AI CORPORATION | Review and sign `docs/legal/FIRME_AI_TECHNOLOGY_ASSIGNMENT_AGREEMENT.md` + Exhibit A; file the § 351 statement and board resolution; store the executed copy | Signed agreement, dated signature page, board resolution, updated cap table/IP register | Requires the owner's legal signature and counsel/CPA review |
| 2 | No third-party security audit | Commission a scoped penetration test/security audit of the hosted gateway, MCPGate, evidence verifier and cluster | Signed engagement, report, remediation log | Requires a third party |
| 3 | 72-hour soak not established | After the PBFT repair, start a fresh 72 h run from a clean checkpoint and do not count interrupted runs | `soak-multiregion-72h-...` bundle with valid checkpoints and a PASS verdict | Requires 72 hours of elapsed time |
| 4 | PBFT safety incident open | Repair/replace `cain-mr-02`; prove no two conflicting quorum certificates on a fresh run; keep it quarantined until then | New independent proof + 48 h run with zero equivocation | Requires code repair and a real fault-injection window |
| 5 | No paying customers | Send approved outreach (SMTP/Resend credential), book calls, deliver one paid audit | Signed invoice/receipt and a customer reference | Requires a counterparty |
| 6 | SMTP/email not configured | Set `CAIN_ALERT_SMTP_HOST`, `CAIN_ALERT_SMTP_USER`, `CAIN_ALERT_SMTP_PASSWORD` (or `RESEND_API_KEY`) in `.env` | `email-state.json` says `SENT` | Requires a credential |
| 7 | Vultr lockout risk | Enable auto-pay and billing alerts; add a second payment method | Vultr auto-pay screenshot/receipt and alert config | Requires the account owner |
| 8 | No patent filed | File the first provisional (PP-03) and record the application number/date | Filing receipt with number and date | Requires a filing and fee |
| 9 | No SOC 2 / ISO 42001 | Engage an auditor; complete readiness, then Type I/II | Audit report | Requires an auditor and elapsed time |
| 10 | No independent witness / transparency log | Ask an independent operator to cosign the log or publish to Rekor | Witness cosignature or Rekor entry | Requires a different trust domain |
| 11 | Incorporation unverified | Pull the stamped Articles and Statement of Information; confirm the legal name | SOS-stamped documents | Requires the account/records |
| 12 | No insurance | Bind cyber/E&O coverage | Policy declaration page | Requires an insurer |
| 13 | No case studies | Deliver 3 paid audits and ask for named references | Public case study with written permission | Requires customers |
| 14 | No trademark | File/verify CAIN, CAIN-42, MCPGate, ClawX | USPTO record | Requires a filing |

## What is now automated

- `python3 scripts/audits/max_release_gate.py` checks the code-level fixes, the E77 correction, the Vultr correction, E81 presence, parity and bytecode hygiene.
- `python3 scripts/audits/claim_integrity_audit.py` checks that unsupported historical claims are either corrected or fail the gate.
- `.github/workflows/cain-max-gate.yml` runs the gate, core tests and E81 tests in CI.

## Honesty rule

None of these blockers becomes a "pass" because a document says so. The evidence named in the table is the only thing that closes it.
