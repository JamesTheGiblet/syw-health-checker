# syw-health-checker ledger

Append-only, hash-chained, Ed25519-signed use records, written with the SYW demo ledger tool. Rows are never edited; a correction is a new row.

| Row | use_id | Decision |
|---|---|---|
| 1 | syw-health-checker-use-2026-12-08-0001 (spec and README sign-off: approved as the basis to build) | approved |

**Verify (from a clone of SYW beside this repo):**

```bash
python ../SYW/tools/syw_verify/verify.py --ledger ledger/ledger.jsonl \
  --trusted-key-hex $(cat ledger/public-key.txt) --checkpoint $(cat ledger/CHECKPOINT)
```

- **Key:** `public-key.txt` is James Gilbert's personal key, registered in SYW `ledger/syw-ledger-2.jsonl` row 1. The private key is held outside every repo. A signature shows possession of the key, not identity.
- **Checkpoint:** seq and hash of the last row. Keep a copy elsewhere.
- [LEDGER-DRAFT.md](../LEDGER-DRAFT.md) is the earlier unsigned working log; this ledger is the signed record.
