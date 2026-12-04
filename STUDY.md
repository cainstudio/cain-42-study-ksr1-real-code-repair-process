# ksr1-real-code-repair-process-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001575 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T17:14:00Z |
| Merkle root | `92d8f09ee50897a6c9c6526c7dc9f05a7fbc3fc736f23a839657cd1e7ccbf93e` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **REAL_CODE_REPAIR_PROCESS_IMPROVEMENT_SUPPORTED** |
| Files | 11 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr1-real-code-repair-process-2026-12-01/`.

## Contents

- `GOVERNED_LEDGER.json`
- `KSR_1_REPORT.json`
- `KSR_1_ROWS.json`
- `LIMITATIONS.md`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PREREGISTRATION.json`
- `SALTS_REVEALED.json`
- `SOURCE_PROVENANCE.json`
- `TAMPER_RESULTS.json`
- `verify_ksr_1_offline.py`
