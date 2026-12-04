# KSR-24 post-run defects (erratum)
### Basis for KSR-25; the sealed bundle is preserved unchanged

**Study:** KSR-24 `KSR24-TRINITY-UNBOUNDED-SYNTHESIS-RSI`
**Seal:** `OMEGA-000001647` — **ALLOWED** (2026-12-02T15:51:36Z)
**Finding:** the sealed record is internally valid, but **four constructs in it do not measure what their labels say**. None of the four changes an ALLOWED seal (a seal certifies re-verification, not scientific validity), and none of them is repaired by editing the bundle. KSR-25 carries the corrected controls.

---

## 1. The report says the seal is PENDING; the seal index says ALLOWED

`KSR24_REPORT.md` line 6 says `OMEGA Seal: PENDING`, while
`clawx-site/evidence/omega-publication-seals/seals/ksr24-unbounded-synthesis-rsi-2026-12-02.json`
records **OMEGA-000001647, ALLOWED**. This is a stale display string in the generated report, not an integrity failure. KSR-25 must render the seal number from the index at publish time and fail closed if it is absent.

## 2. H04 is a schedule confound, not a compute control

KSR-24's `NR_MATCHED` / `NR_2X` arms are **single-shot** (`cain/ksr24/run.py`, `single_shot_nr=True`): the seven dev generations are flattened and executed against one meter. The organism runs seven rounds of 160. Charged evaluations match (1120/2240), but the *schedule* and the *useful work* do not. In addition, `execute_ir_program(..., exact_parity_fill=True)` charges unused budget as `parity_idle_slot`, so parity is accounting parity.

**Consequence:** H03/H04 compare "iterative synthesis" with "single-shot no synthesis", not "synthesis vs no synthesis at matched useful work". The H04 null (p = 0.727) is therefore not a clean rejection of the synthesis claim, and it is not a validation either.

**KSR-25 control:** identical seven-generation schedule for every arm; report `charged_evals` and `useful_evals`; gate efficiency on capability per 1,000 **useful** evaluations; the 2× control is the same schedule at 2×.

## 3. H09 is construct-invalid (different programs, no causal memory channel)

`_eval_memory_stress` (`cain/ksr24/run.py`) runs:

- clean: `good_prog`, `mem_clean`, `rng_c`
- contaminated: `poison_prog = Comp(P, P)`, `mem_poison`, `rng_p`

The two arms differ in the **program**, the **RNG** and the **memory**. The reported −0.0391 cannot be attributed to pruning. Separately, `FivePartitionMemory.prune_and_revise` mutates `semantic`/`causal`, while `execute_ir_program` reads only `memory.candidate_support` — a channel pruning never touches. The purge has no causal path to capability in this test.

**Consequence:** H09 ("memory contamination and purge control") is **not a valid negative**; it is an uninterpretable comparison.

**KSR-25 control:** memory is demoted to exploratory. Any gated memory claim requires the same program, same dev stream and same RNG, with memory as the only selection channel, and purge implemented as re-verification of an entry rather than a TTL.

## 4. ADV-12 is a false negative in the audit

ADV-12 does:

```python
no_table = ("REGIME_OP_FAMILIES" not in ir_src.split('"""', 2)[-1]) and (".regime" not in ir_src)
```

`ir_synthesis.py` contains the docstring "ZERO inspection of `task.regime`", which contains `.regime`. The probe therefore fails, and H19 reports 12/13. An AST check finds **0 attribute reads** of `regime` and **0** of `depth_class` in `ir_synthesis.py`.

**Consequence:** the engine is clean; the audit is wrong. H19 should be 13/13. This is a **false negative in our own adversarial suite**.

**KSR-25 control:** AST attribute audit (`ast.Attribute` with `attr in {"regime","depth_class"}`), applied to `cain/ksr25/` and gated as H09. `tests/test_ksr25.py::test_zero_label_ast_audit` is the executable check.

## 5. Smaller disclosures

- **Track 2B saturation:** 14/16 for one-shot, blind-3× and Trinity. The two failing tasks fail in every arm. H16 cannot be supported on this suite (maximum possible delta 2/16, observed 0). KSR-25 requires a per-task one-shot baseline < 0.80 before a task enters the suite.
- **One truncation:** `max_tokens=4096` truncated 1/24 calls, so H22 failed at $0.500558 of $2.00. KSR-25 uses 8192 tokens, chunking and a zero-truncation gate.
- **Depth-3 denominator:** KSR-24's primary is 32 depth-2 + 32 depth-3, but the depth-3 arms are compared on only 32 tasks, so the paired SD (0.1284) makes the n = 64 MDE 0.045 — larger than the 0.10 SESOI's implied 0.034 effect. H02/H07 were underpowered by design.

## 6. What was not changed

The KSR-24 bundle, rows, signatures, Merkle root and `OMEGA-000001647` are **unchanged**. This erratum is a separate document. KSR-25 re-runs the corrected design on fresh salts; it does not relabel KSR-24.

---

`AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`.
Entity: FIRME AI CORPORATION. Team: Vincent Noriega (founder) and his two co-founders — never a one-person effort.
