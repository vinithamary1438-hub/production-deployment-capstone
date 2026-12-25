# Runbook

Alerts arrive by email from the `myapp-alerts` SNS topic. Each section below matches a CloudWatch alarm defined in `terraform/monitoring.tf`.

## Failure 1: Database storage running low

**Alarm:** `myapp-db-storage-low` (free storage below 2 GB)

**Impact:** When storage is full, the database stops accepting writes and the app starts returning errors.

**Steps**
1. Open the AWS Console → RDS → `myapp-db` → Monitoring and confirm `FreeStorageSpace` is dropping.
2. Check what is growing: look for large tables or logs (slow query log, binary logs).
3. Quick fix: increase storage. Edit `allocated_storage` in `terraform/database.tf` (for example 20 → 40), then run `terraform apply`. Storage can be increased without downtime.
4. Delete old data or logs only if they are safe to remove and a backup exists.
5. Confirm the alarm returns to OK within 15 minutes.

**Prevention:** review storage growth weekly; consider enabling storage autoscaling (`max_allocated_storage`).

## Failure 2: Database connections too high or app cannot connect

**Alarm:** `myapp-db-connections-high` (average connections above 80)

**Impact:** New requests fail with "too many connections" or timeouts.

**Steps**
1. RDS → `myapp-db` → Monitoring. Check `DatabaseConnections` and `CPUUtilization`.
2. Check the app tier: are servers retrying in a loop or leaking connections? Look at app logs in CloudWatch Logs (`/myapp/app`).
3. Restart the app servers one at a time so connections reset without full downtime.
4. If connections come from a traffic spike, scale out the app tier or raise the DB instance class (for example `db.t3.micro` → `db.t3.small`) via `terraform apply`.
5. If the app cannot connect at all, check that `app-sg` is still allowed in `db-sg` on port 3306 and that the RDS master user secret (in Secrets Manager) is readable by the app role.
6. Confirm the alarm returns to OK.

## Restoring from backup (if data is lost or corrupted)

1. RDS → Automated backups → select `myapp-db` → choose a restore time within the 7-day retention window.
2. Restore creates a **new** instance. Point the app at it by updating the secret, then verify the data.
3. Remove the old instance only after the restored one is confirmed good.

## Who to contact

Add the on-call name and contact here.
