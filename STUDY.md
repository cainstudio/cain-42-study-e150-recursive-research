# e150-recursive-research-2026-11-22

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000082 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-23T21:12:57Z |
| Merkle root | `f990aef92e47c18589607bf245b075c3e107ac2c42eda51de947d86268a65848` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **see the bundle report** |
| Files | 43 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e150-recursive-research-2026-11-22/`.

## Contents

- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `REVIEWER_KIT.md`
- `aborted_runs/attempt1/DEVIATION.json`
- `aborted_runs/attempt1/confirm_log.txt`
- `aborted_runs/attempt1/confirm_salt_commitment.json`
- `aborted_runs/attempt1/replication_log.txt`
- `analysis.json`
- `baseline/dev_pilot.json`
- `baseline/recompute_e149.py`
- `baseline/recompute_e149_output.json`
- `chains/chains.json`
- `chains/freeze_record.json`
- `chains_log.txt`
- `docs/E150_BASELINE_AUDIT.md`
- `docs/E150_CAUSAL_ANALYSIS.md`
- `docs/E150_COST_EFFICIENCY_REPORT.md`
- `docs/E150_E149_REPLICATION_AUDIT.md`
- `docs/E150_ERRATA.md`
- `docs/E150_FAILURE_ANALYSIS.md`
- `docs/E150_FINAL_REPORT.md`
- `docs/E150_GENERALIZATION_REPORT.md`
- `docs/E150_GENERATION_LINEAGE.md`
- `docs/E150_GOVERNANCE_REPORT.md`
- `docs/E150_HISTORICAL_DISCLOSURES.md`
- `docs/E150_META_IMPROVEMENT_REPORT.md`
- `docs/E150_PREREGISTRATION.md`
- `docs/E150_PUBLICATION_AUDIT.md`
- `docs/E150_RESEARCH_PLAN.md`
- `e150-snapshot.json`
- `gates.json`
- `preregistration.json`
- `raw/rows.jsonl`
- `raw/run.json`
- `raw/salt_commitment.json`
- `raw_replication/rows.jsonl`
- `raw_replication/run.json`
- `raw_replication/salt_commitment.json`
- `tamper_fixtures.py`
- `timeline.json`
- …
