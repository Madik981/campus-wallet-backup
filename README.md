# Campus Wallet, Receipt Backup and Recovery
 
CSS4004 Distributed and Cloud Computing reference project.
 
This repository combines two assessments in one system:
 
- **Endterm pre-defense (40 points):** file upload, S3 catalogue metadata, SHA-256 verification, backup, simulated original loss, and restore.
- **Final project (100 points):** atomic campus-wallet transfers, double-entry ledger entries, deterministic JSON receipts, receipt backup, three YugabyteDB nodes, two backup workers, lease recovery, Raft failure experiments, and a full local Docker Compose deployment.
 
## Architecture
 
FastAPI writes wallet and catalogue data to YugabyteDB YSQL. Ordinary uploads and generated wallet receipts are stored in MinIO, a self-hosted S3-compatible object store running on your own machine, under `originals/`. Backup workers copy objects to `backups/`, download them again, and compare SHA-256 hashes before marking jobs `VERIFIED`. Restore copies a verified backup to `restored/` and verifies the restored bytes.
 
A wallet transaction and its pending receipt metadata commit together in YugabyteDB. Receipt generation and S3 upload happen afterward in a worker. The receipt key and JSON content are deterministic, so retries do not create another financial transaction. Do not claim that YugabyteDB and S3 commit atomically.
 
## Prerequisites
 
- Python 3.12
- Docker with Docker Compose
- AWS CLI (used as an S3-compatible client for your local MinIO)
- A local MinIO object store (one Docker container in the Compose file, no cloud account needed)
- At least 8 GB free RAM for the final three-node local cluster
- Git
 
## Local endterm setup on Windows

Run these commands in PowerShell from the repository root. Start Docker Desktop in Linux containers mode and check that `docker version` shows a `Server` section. Check the S3 client with `aws --version`.

### Configure the environment and start MinIO

```powershell
if (!(Test-Path -LiteralPath .env)) { Copy-Item -LiteralPath .env.example -Destination .env }
```

Edit `.env` and replace `RUN_ID`, `ADMIN_TOKEN`, `S3_BUCKET`, `AWS_ACCESS_KEY_ID`, and `AWS_SECRET_ACCESS_KEY` with your own lab values. Keep the existing `.env` when restarting the same run. AWS CLI uses the local MinIO credentials and endpoint. Keep `.env` out of Git.

```powershell
Get-Content -LiteralPath .env | ForEach-Object {
    if ($_ -match '^(RUN_ID|S3_BUCKET|AWS_ACCESS_KEY_ID|AWS_SECRET_ACCESS_KEY)=(.+)$') {
        [Environment]::SetEnvironmentVariable($Matches[1], $Matches[2], 'Process')
    }
}
$env:AWS_SESSION_TOKEN = $null
$env:AWS_SECURITY_TOKEN = $null
$env:COMPOSE_PROFILES = $null
$s3Args = @('--endpoint-url', 'http://127.0.0.1:9000', '--region', 'us-east-1', '--no-cli-pager')

docker compose config --quiet
if ($LASTEXITCODE -ne 0) { throw 'Check the Compose configuration and .env.' }
docker compose up -d minio
if ($LASTEXITCODE -ne 0) { throw 'MinIO did not start.' }
curl.exe --fail --silent --show-error --retry 10 --retry-delay 2 --retry-connrefused http://127.0.0.1:9000/minio/health/live
if ($LASTEXITCODE -ne 0) { throw 'MinIO did not pass its health check.' }
```

Create the private bucket once for this MinIO volume. On subsequent starts, run `head-bucket` to check the existing bucket.

```powershell
aws s3api create-bucket --bucket $env:S3_BUCKET @s3Args
```

```powershell
aws s3api head-bucket --bucket $env:S3_BUCKET @s3Args
if ($LASTEXITCODE -ne 0) { throw 'Check the MinIO bucket and credentials before starting the API.' }
```

### Prepare the YugabyteDB data volume and start YSQL

Before the first start with a new `yb1-data` volume, give the `yugabyte` user ownership of the mounted data directory. If `yb1` is already restarting with `Permission denied` for `/home/yugabyte/yb_data/conf`, stop it with `docker compose stop yb1` first. The one-off command updates the directory owner and preserves the data.

```powershell
docker compose run --rm --no-deps --user 0 --entrypoint /bin/sh yb1 -c 'chown yugabyte:users /home/yugabyte/yb_data'
if ($LASTEXITCODE -ne 0) { throw 'Could not prepare the yb1 data volume.' }
```

```powershell
docker compose up -d yb1
if ($LASTEXITCODE -ne 0) { throw 'YugabyteDB did not start.' }
$deadline = (Get-Date).AddMinutes(3)
do {
    docker compose exec -T yb1 postgres/bin/pg_isready -U yugabyte -h yb1 -p 5433
    $ready = $LASTEXITCODE -eq 0
    if (!$ready) { Start-Sleep -Seconds 2 }
} until ($ready -or (Get-Date) -ge $deadline)
if (!$ready) { throw 'YSQL is unavailable. Check docker compose logs --tail=100 yb1.' }
```

### Start the API and backup worker

Start the API first so it can initialize the schema. Start the worker once `/health` confirms that the database and bucket are accessible.

```powershell
docker compose up --build -d api
if ($LASTEXITCODE -ne 0) { throw 'The API did not start.' }
$health = curl.exe --fail --silent --show-error --retry 10 --retry-delay 2 --retry-connrefused http://127.0.0.1:8000/health
if ($LASTEXITCODE -ne 0) { throw 'Check docker compose logs --tail=100 api.' }
$healthData = $health | ConvertFrom-Json
if ($healthData.status -ne 'ok' -or $healthData.run_id -cne $env:RUN_ID) {
    throw 'The health response did not confirm the configured RUN_ID.'
}
$health
docker compose up -d backup-worker-1
if ($LASTEXITCODE -ne 0) { throw 'The backup worker did not start.' }
docker compose ps
```

Expect `status=ok` with your `RUN_ID` and four running services named `minio`, `yb1`, `api`, and `backup-worker-1`.
 
## Final cluster setup
 
Set the multi-host connection string in `.env`:
 
```text
DATABASE_URL=postgresql://yugabyte:yugabyte@yb1:5433,yb2:5433,yb3:5433/yugabyte?target_session_attrs=any
```
 
Then start the remaining database nodes and second worker:
 
```bash
docker compose --profile cluster up -d yb2 yb3
docker compose --profile cluster up -d --build api backup-worker-1 backup-worker-2
```
 
Check membership through `yb_servers()`. Inspect Raft leadership in the YugabyteDB tablet UI. Leadership is per tablet; there is not one global database leader.
 
## Main API routes
 
| Method | Route | Purpose |
|---|---|---|
| GET | `/health` | Check YugabyteDB, MinIO (S3), and `RUN_ID` |
| POST | `/accounts` | Create a wallet account |
| GET | `/accounts` | List accounts for the current run |
| POST | `/transfers` | Make an idempotent atomic transfer |
| GET | `/transfers/{transfer_id}` | Read a transfer and receipt metadata |
| GET | `/ledger/{transfer_id}` | Read its DEBIT and CREDIT entries |
| POST | `/files` | Upload an ordinary file |
| GET | `/files` | List catalogue records for the current run |
| GET | `/files/{file_id}` | Read file and backup-job status |
| GET | `/files/{file_id}/download/{copy_kind}` | Download `original`, `backup`, or `restored` |
| POST | `/files/{file_id}/restore` | Restore from a verified backup |
 
Mutating routes require `X-Admin-Token`. Transfers also require a unique `Idempotency-Key` containing 3–100 characters.
 
## Integration tests
 
Run tests only against your own environment and test `RUN_ID`:
 
```bash
docker compose exec api pytest -q tests/test_integration.py
```
 
For the short endterm defense, run only:
 
```bash
docker compose exec api pytest -q tests/test_integration.py::test_upload_backup_loss_and_restore
```
 
The recovery test deletes only the original object in MinIO. Never delete the backup during the loss exercise.
 
## Load test
 
Set `SENDER_ID` and `RECEIVER_ID` to funded accounts with enough balance for every request. Use small transfers and unique idempotency keys:
 
```bash
export API_URL=http://localhost:8000
export SENDER_ID='your-sender-uuid'
export RECEIVER_ID='your-receiver-uuid'
export REQUEST_COUNT=50
export CONCURRENCY=5
docker compose exec -e API_URL -e ADMIN_TOKEN -e SENDER_ID -e RECEIVER_ID \
-e REQUEST_COUNT -e CONCURRENCY \
api python scripts/load_transfers.py
```
 
Run load tests only against your own local deployment. Save raw output for the report.
 
## Evidence and submission
 
Keep these directories in your repository:
 
- `evidence/`: run manifest, raw test output, SQL results, checksum comparisons, deployment identifiers, and failure experiment records.
- `report/`: concise endterm summary or final report.
- `report/slides/`: five endterm slides or 10–12 final slides.
 
Every final screenshot and report must be traceable to the same `RUN_ID` and Git commit. Do not invent successful writes during quorum loss or copy performance values from another run.
 
## Deployment summary
 
Deploy the same Compose file from your final Git tag on your own machine with docker compose --profile cluster up -d --build and the settings from .env. The MinIO object store ships in the same Compose stack, so no extra services are needed; keep strong MinIO credentials in .env and never commit them. Everything stays local: the API listens on http://localhost:8000, MinIO on http://localhost:9000, and the database and workers communicate over the private Compose network.
 
Persistent Docker volumes are not backups. The three database containers on one host demonstrate container/process failure, not host-level high availability.
 
## Security and integrity rules
 
- Never commit credentials, tokens, private keys, or `.env`.
- Do not expose ports 5433, 7000, 9000, or 15433 publicly.
- Keep the stack local: do not forward or expose its ports beyond your own machine.
- Recover the cluster fully between destructive experiments.
- Record software versions and disclose AI assistance.
- You must understand and be able to modify every part of the submitted code.
 
The source is syntax-checked reference code. Each student must run their own integration, recovery, failure, and deployment tests and submit actual results.
