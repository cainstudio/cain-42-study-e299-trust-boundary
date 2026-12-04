# e299-trust-boundary-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000261 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T17:14:59Z |
| Merkle root | `7468ad8dabe1674b1e0f80b317c61ee61b03c2cc95e03c387fed97e6fb4a574d` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 22 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e299-trust-boundary-2026-11-25/`.

## Contents

- `E299_ACCEPTANCE_REGISTRY.json`
- `E299_EXTERNAL_REVIEW_STATUS.json`
- `E299_FINAL_REPORT.md`
- `E299_LIMITATIONS.md`
- `E299_MANIFEST.json`
- `E299_NEXT_PLAN.md`
- `E299_OMEGA_SEAL.json`
- `E299_PREREGISTRATION.json`
- `E299_PREREGISTRATION_FREEZE.json`
- `E299_PUBLIC_SUMMARY.md`
- `E299_REPRODUCE.md`
- `E299_RUN_REPORT.json`
- `E299_SALT_REVEALED.json`
- `E299_SIGNED_BODY.json`
- `E299_THREAT_MODEL.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/gen0/candidates.json`
- `checkpoints/gen0/chain.json`
- `checkpoints/gen0/scores.json`
- `verify_e299_offline.py`
