# Live demonstration script (10 minutes)

Run in **Git Bash** from the repository root. All values come from `.env`.

```bash
set -a; source .env; set +a
export AWS_DEFAULT_REGION=us-east-1 API=http://localhost:8000
H="X-Admin-Token: $ADMIN_TOKEN"
```

## 1. RUN_ID, commit, healthy deployment (1 min)

```bash
git log -1 --oneline; git describe --tags
docker compose --profile cluster ps
curl -s $API/health
```

## 2. Accounts + atomic transfer + two ledger entries (2 min)

```bash
A=$(curl -s -X POST $API/accounts -H "$H" -H 'Content-Type: application/json' \
  -d '{"owner_name":"Demo-Alice-'$RUN_ID'-'$RANDOM'","initial_balance":"1000.00"}' | python -c "import sys,json;print(json.load(sys.stdin)['account_id'])")
B=$(curl -s -X POST $API/accounts -H "$H" -H 'Content-Type: application/json' \
  -d '{"owner_name":"Demo-Bob-'$RUN_ID'-'$RANDOM'","initial_balance":"100.00"}' | python -c "import sys,json;print(json.load(sys.stdin)['account_id'])")
KEY="demo-$RUN_ID-$RANDOM"
T=$(curl -s -X POST $API/transfers -H "$H" -H "Idempotency-Key: $KEY" -H 'Content-Type: application/json' \
  -d '{"from_account":"'$A'","to_account":"'$B'","amount":"25.00"}')
echo "$T"; TID=$(echo "$T" | python -c "import sys,json;print(json.load(sys.stdin)['transfer_id'])")
curl -s $API/accounts | python -m json.tool | grep -A2 Demo
curl -s $API/ledger/$TID | python -m json.tool
```

## 3. Idempotent retry (1 min): same key → same transfer_id, HTTP 200, balances unchanged

```bash
curl -s -w '\nHTTP %{http_code}\n' -X POST $API/transfers -H "$H" -H "Idempotency-Key: $KEY" \
  -H 'Content-Type: application/json' -d '{"from_account":"'$A'","to_account":"'$B'","amount":"25.00"}'
```

## 4. Receipt, MinIO original + backup, matching hashes (2 min)

```bash
RF=$(curl -s $API/transfers/$TID | python -c "import sys,json;print(json.load(sys.stdin)['receipt']['file_id'])")
curl -s $API/files/$RF | python -m json.tool
curl -sL $API/files/$RF/download/original -o r-orig.json
curl -sL $API/files/$RF/download/backup   -o r-back.json
sha256sum r-orig.json r-back.json; cat r-orig.json
```

MinIO console: http://localhost:9001 → bucket → `originals/` and `backups/`.

## 5. Delete original, restore from verified backup (1 min)

```bash
printf 'Demo evidence for %s %s\n' "$RUN_ID" "$(date)" > demo.txt
F=$(curl -s -X POST "$API/files?owner_name=demo" -H "$H" -F file=@demo.txt | python -c "import sys,json;print(json.load(sys.stdin)['file_id'])")
sleep 5; curl -s $API/files/$F
K=$(aws s3api list-objects-v2 --bucket "$S3_BUCKET" --endpoint-url http://localhost:9000 \
  --prefix "originals/$RUN_ID/$F/" --query 'Contents[0].Key' --output text)
docker compose exec api python scripts/simulate_loss.py "$K"
aws s3api head-object --bucket "$S3_BUCKET" --key "$K" --endpoint-url http://localhost:9000 || true
curl -s -X POST $API/files/$F/restore -H "$H"
curl -sL $API/files/$F/download/restored -o demo-restored.txt
sha256sum demo.txt demo-restored.txt; cmp demo.txt demo-restored.txt && echo 'RESTORE TEST PASSED'
```

## 6. Worker lease recovery + DB node failure (2 min)

Show `evidence/B5_*` and `evidence/B6_*`, then explain:

- `claim_job` takes PENDING jobs or RUNNING jobs whose `lease_until < now()`; `attempts` increases.
- Completion `UPDATE ... WHERE job_id=%s AND worker_id=%s AND status='RUNNING'`: a stale worker
  updates 0 rows, so it cannot overwrite the new owner's result.
- RF3: each tablet has its own Raft leader; one node down → majority (2/3) remains; two nodes down →
  no majority → writes fail, no fake success.

## 7. Load results, limitations (1 min)

Show `evidence/B9_load_*.txt` and the graph in the report.
