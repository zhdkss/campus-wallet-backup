# Live demonstration (10 minutes)

Run in **Git Bash** from the repository root. `demo.sh` prints every command before it runs it
and waits for Enter between steps. All values come from `.env`; the admin token is shown as `$H`.

```bash
bash demo.sh            # full final demo: steps 1-7 below
bash demo.sh endterm    # endterm pre-defense: health, invalid requests, upload -> backup -> loss -> restore
bash demo.sh lease      # optional live worker lease recovery (~1 min)
bash demo.sh failure    # optional live one-node failure: stop yb2, transfer, start yb2 (~2 min)
```

| Step | Time | What is shown | Rubric |
|---|---|---|---|
| 1 | 1 min | `git log`, tag, `docker compose ps` (7 services), `/health` with RUN_ID | A7 |
| - | — | invalid requests: no token → 401, empty file → 422, unknown id → 404 | endterm upload criterion |
| 2 | 2 min | two accounts, transfer 25.00, balances 975/125, one DEBIT + one CREDIT | A2 |
| 3 | 1 min | same Idempotency-Key → same transfer_id, HTTP 200, balances unchanged | A3 |
| 4 | 2 min | receipt JSON, `originals/…/receipts/` + `backups/…` in MinIO, identical SHA-256 | A4 |
| 5 | 1 min | upload → VERIFIED → delete original (404) → restore → `RESTORE TEST PASSED` | A1 |
| 6 | 2 min | lease evidence (B5), Raft failure evidence (B6), live `yb_servers()` | A5, A6 |
| 7 | 1 min | total balance, ledger reconciliation = 0 bad transfers, test and load results | A3, A8 |

MinIO console: http://localhost:9001 · YugabyteDB UI: http://localhost:15433
