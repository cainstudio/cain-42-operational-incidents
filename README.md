# CAIN-42 — operational incidents and forensic audits

**CAIN-42 is an AGI–RSI research organism on a Byzantine trust fabric.**

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

This repository publishes the operational record most vendors keep private: **PBFT safety incidents**, the subsequent quarantines, cluster outages, post-run defects, and the forensic audits that found them. It is a **companion** to the sealed RSI evidence, not a substitute: these are markdown records, not sealed bundles, and they are copied unedited.

Why publish it: a system that asks to be trusted at the action boundary should be judged by how it records its own failures. Two incidents are unresolved in the strongest sense — the clusters were quarantined for customer anchoring until the fix is deployed and re-tested.

## Records (19)

| Date | Record | What it is |
|---|---|---|
| — | [PBFT-SAFETY-INCIDENT-2026-11-15.md](records/PBFT-SAFETY-INCIDENT-2026-11-15.md) | Two 3-of-4 certificates for different requests on cain-mr-02; the cluster was quarantined for customer anchoring. |
| — | [PBFT-SAFETY-INCIDENT-MR03-SEQ386367.md](records/PBFT-SAFETY-INCIDENT-MR03-SEQ386367.md) | The same safety class at sequence 386,367 on cain-mr-03; root cause and the fix's deployment status. |
| — | [CAIN-MR03-VIEW184-INCIDENT-2026-11-18.md](records/CAIN-MR03-VIEW184-INCIDENT-2026-11-18.md) | A view incident on mr-03, recorded separately from the safety incidents. |
| — | [PBFT-DEGRADATION-INCIDENT-2026-11-22.md](records/PBFT-DEGRADATION-INCIDENT-2026-11-22.md) | The 48-hour soak failure and the harness defect found with it. |
| — | [CLUSTER-OUTAGE-VULTR-2026-11-16.md](records/CLUSTER-OUTAGE-VULTR-2026-11-16.md) | Host-level outage record. |
| — | [CAIN42_ALL_SHORTCOMINGS_2026-11-16.md](records/CAIN42_ALL_SHORTCOMINGS_2026-11-16.md) | The full shortcomings list, including items still open. |
| — | [CAIN42_FORENSIC_AUDIT_2026-11-10.md](records/CAIN42_FORENSIC_AUDIT_2026-11-10.md) | Forensic audit of the ecosystem. |
| — | [CAIN42_TOTAL_FORENSIC_AUDIT_2026-11-14.md](records/CAIN42_TOTAL_FORENSIC_AUDIT_2026-11-14.md) | Total forensic audit. |
| — | [CAIN42_SENIOR_ENGINEERING_AUDIT_2026-10-23.md](records/CAIN42_SENIOR_ENGINEERING_AUDIT_2026-10-23.md) | Senior engineering audit. |
| — | [CAIN42_AUDIT_2026-10-02.md](records/CAIN42_AUDIT_2026-10-02.md) | Earlier audit. |
| — | [CAIN42_TOTAL_FORENSIC_AUDIT_2026-10-01.md](records/CAIN42_TOTAL_FORENSIC_AUDIT_2026-10-01.md) | First total forensic audit. |
| — | [CAIN42-FORENSIC-AUDIT-AND-EVOLUTION-PLAN-2026-10-01.md](records/CAIN42-FORENSIC-AUDIT-AND-EVOLUTION-PLAN-2026-10-01.md) | Audit and evolution plan. |
| — | [CAIN42-FORENSIC-AUDIT-AND-REVENUE-MAXIMUM-2026-11-10.md](records/CAIN42-FORENSIC-AUDIT-AND-REVENUE-MAXIMUM-2026-11-10.md) | Audit and revenue analysis. |
| — | [PROOFLOOP-CUSTOMER-AUDIT-2026-11-07.md](records/PROOFLOOP-CUSTOMER-AUDIT-2026-11-07.md) | Customer audit record. |
| — | [PROOFLOOP-FORENSIC-AUDIT-2026-11-08.md](records/PROOFLOOP-FORENSIC-AUDIT-2026-11-08.md) | Forensic audit of the PROOFLOOP path. |
| — | [CAIN42_MISSION2_IDENTITY_AUTHORITY_REPORT.md](records/CAIN42_MISSION2_IDENTITY_AUTHORITY_REPORT.md) | Identity/authority mission report. |
| — | [OWNER-ACTION-BLOCKERS-2026-11-16.md](records/OWNER-ACTION-BLOCKERS-2026-11-16.md) | The owner-only blockers, as recorded. |
| — | [IP-AND-CODEBASE-SECURITY-AUDIT-2026-11-23.md](records/IP-AND-CODEBASE-SECURITY-AUDIT-2026-11-23.md) | IP and codebase security audit. |
| — | [KSR24-POSTRUN-DEFECTS.md](records/KSR24-POSTRUN-DEFECTS.md) | Defects found after the KSR-24 run. |

Full list: [INDEX.json](INDEX.json) with SHA-256 per file.

## What this repository is not

It is **not** a sealed evidence bundle and it does **not** certify that any fix works. It is the historical record as written at the time. Some statements in older audits are superseded by later records; the dated filenames are the version.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
