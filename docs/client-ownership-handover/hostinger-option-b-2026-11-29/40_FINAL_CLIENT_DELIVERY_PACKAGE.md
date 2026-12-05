# 40 - Final Client Delivery Package

**Project:** Laptops HUB
**Delivery date:** 2026-12-05
**Production URL:** https://www.laptopshub.pk
**Merchant admin:** https://www.laptopshub.pk/admin
**Production release:** `c1fdffe6da99dc7a978cf3487f06c391eae7a64f`

---

## 1. Delivery status

| Component | Status | Evidence |
|-----------|--------|----------|
| Production application | PASS | `/api/health` returns `ok:true` for `c1fdffe` |
| Supabase ownership | PASS | Project `xvmmjkrkgznnakcobmww` in client org `srhmkxfycqghnheoormp`, `ACTIVE_HEALTHY` |
| GitHub ownership | PASS | `infolaptopshub-hue/laptops-hub`; client account has admin |
| Daily backups | PASS | Server archive `lh-db-2026-12-05.lhbk` written 2026-12-05 14:41 UTC (196,539 bytes) |
| Keepalive | PASS | Counter 1,090 at 2026-12-05 14:50 UTC, advancing via Hostinger cron |
| Notification processing | PASS | Hostinger cron every 10 minutes; outbox 2 accepted, 0 pending/failed |
| Recovery package | PASS | Full archive, complete media archive, daily archive and restore drill evidence assembled |
| Documentation PR #140 | PASS | Merged 2026-12-05T15:17:47Z, merge commit `543d7f0`, CI green |

---

## 2. Account ownership matrix

| Service | Owner | Client access | Developer access | Action required |
|---------|-------|---------------|------------------|-----------------|
| Hostinger | Client (`u272872974`) | Full admin | None | None |
| WebSouls (domain) | Client | Full admin | None | None |
| DNS | Via Hostinger | Full | None | None |
| Supabase | Client org `srhmkxfycqghnheoormp` | Organization member (owner role to confirm in dashboard) | CLI member | Client confirms owner role |
| GitHub | `infolaptopshub-hue` | Admin | Collaborator (write, not admin) | Client merges PR #140 and later removes collaborator |
| Resend | Client account (to confirm) | Domain `send.laptopshub.pk` verified | API key holder | Client confirms account ownership |
| Merchant admin | Client | Owner + Admin roles | None | Client confirms sign-in |
| Search Console | Business Gmail | To confirm | None | Optional client check |
| Backup storage | Client custody | Package prepared | Developer holds a copy until custody transfer | Client copies archives and passphrases |
| Monitoring | Not configured | - | - | Optional: UptimeRobot or similar |

---

## 3. Delivery package structure

The package is a standalone directory outside the Git worktree:

```
Laptops-HUB-Client-Delivery/
  00_START_HERE/                 README, acceptance register, consolidated client actions
  01_DOCUMENTATION/              Current handover, operations, security and recovery documents
  02_RECOVERY_ARCHIVES/          Full encrypted archive, complete encrypted media archive
  02_RECOVERY_ARCHIVES/MANIFESTS Release, storage and row-count manifests
  03_DAILY_BACKUPS/              Verified daily archive, server archive evidence, download instructions
  04_RELEASES_AND_DEPLOYMENT/    Production release artifact and deployment/rollback guide
  05_VERIFICATION_EVIDENCE/      Restore drill, health, CI, backup and ownership evidence
  06_CHECKSUMS_AND_MANIFESTS/    SHA-256 manifest for every delivered file
```

Passphrases, private keys and runtime credentials are **not** in this package. They are held in a separate credential custody directory with restrictive access, as required by doc 34.

---

## 4. Recovery assets

### 4.1 Full encrypted archive (database + referenced product images)

| Item | Value |
|------|-------|
| File | `lh-backup-2026-12-04-final.tar.gpg` |
| Size | 94,914,426 bytes |
| SHA-256 | `bad483c0055eae9bca5eecc2b1a89c90f339040ad48de0536bfa974d20174829` |
| Captured | 2026-12-04T17:08:16Z |
| Contents | Database schema, data, migration ledger, 964 referenced product images, storage manifest |
| Limitation | The 964 cached product images are the images referenced by the catalog. The archive does **not** contain every object in the Storage bucket. Use the complete media archive below for full Storage recovery. |

### 4.2 Complete encrypted media archive

| Item | Value |
|------|-------|
| File | `lh-media-2026-12-05-complete.tar.gpg` |
| Size | 131,312,166 bytes |
| SHA-256 | `f682d2999f4fc60b612a903ec5dda4ddc20a5994d26d6d89e1af6d662873cad3` |
| Exported | 2026-12-05T14:54Z |
| Contents | All 2,845 objects in the `cms-media` bucket plus `MEDIA_MANIFEST.json` |
| Verified | Decrypts to 2,845 files totalling 133,792,859 bytes, matching the production Storage inventory exactly |

### 4.3 Verified daily archive (local export, same format as server)

| Item | Value |
|------|-------|
| File | `lh-db-2026-12-05-verified.lhbk` |
| Size | 190,210 bytes |
| SHA-256 | `fcdc7d6e707cc8c9e8f0f074fd3661e3d99ff3c3bb1ac86690804430fddcdd97` |
| Created | 2026-12-05T11:16:33.727Z |
| Contents | 235 products, 964 media references, 2 orders, 2 auth users, 38 tables |

### 4.4 Actual server-generated daily archive

The server writes `lh-db-YYYY-MM-DD.lhbk` to `/home/u272872974/lh-backups/` at 21:40 UTC. A verified run on 2026-12-05 produced:

| Item | Value |
|------|-------|
| File | `lh-db-2026-12-05.lhbk` |
| Size | 196,539 bytes |
| Written | 2026-12-05T14:41:47.238Z (manual verification call) |
| Counts | 235 products, 964 media references, 2 orders, 2 auth users |
| Retention | 14 daily + 8 weekly + 6 monthly, maximum 28 archives |

**Retrieval status:** the archive directory is outside the website document root and the Hostinger public API only exposes document-root text files. The binary `.lhbk` must be downloaded through hPanel File Manager or SFTP. Exact steps are in `03_DAILY_BACKUPS/README_DOWNLOAD_SERVER_ARCHIVE.md`. This is the one recovery artifact that requires a client action.

### 4.5 Daily backup keys (credential custody, not in package)

| Item | Purpose |
|------|---------|
| `backup-private.pem` | Decrypts daily `.lhbk` files |
| `backup-public.pem` | Public key already configured on the server |
| Daily key passphrase | Unlocks the private key |
| Full archive passphrase | Decrypts `lh-backup-2026-12-04-final.tar.gpg` |
| Media archive passphrase | Decrypts `lh-media-2026-12-05-complete.tar.gpg` |

---

## 5. Restore verification

### 5.1 Isolated restore drill, 2026-12-05

The verified daily archive was restored into a fresh disposable PostgreSQL 17 database created inside the local Supabase development container. Production was not touched.

| Step | Result |
|------|--------|
| Decrypt `lh-db-2026-12-05-verified.lhbk` with the private key | PASS |
| Generate restore SQL with all safeguards | PASS (1,258,465 bytes) |
| Refuse restore without `lh.allow_logical_restore = 'yes'` | PASS |
| Refuse restore where products/orders already exist | PASS |
| Restore into fresh database | PASS |
| Row counts after restore | 235 products, 237 variants, 964 media, 2 orders, 2 auth users, 2 admins |
| Referential integrity | 0 orphan media rows, 0 orphan variants |
| Keepalive row restored | `ping_count = 1056` (value at backup time) |

Evidence: `05_VERIFICATION_EVIDENCE/RESTORE_DRILL_2026-12-05.md`.

### 5.2 Earlier four-way drill

Doc 35 section 8 records the earlier `keygen -> export -> decrypt -> to-sql -> psql` drill, including the three refusal safeguards and a successful restore of all 38 tables into an empty disposable database.

---

## 6. Automatic operations

| Operation | Schedule | Host | Status |
|-----------|----------|------|--------|
| Supabase keepalive | Every 30 minutes | Hostinger cron | Running |
| Notification processing | Every 10 minutes | Hostinger cron | Running |
| Daily encrypted backup + media mirror | 21:40 UTC | Hostinger cron | Running |
| Supplementary keepalive | Scheduled | GitHub Actions | Running |
| Notification retry | Scheduled | GitHub Actions | Running |
| Site health monitor | Hourly | GitHub Actions | Running |

Current keepalive counter: **1,090** at 2026-12-05 14:50 UTC (`hostinger-notifications-cron:hostinger`).

---

## 7. Developer access disposition

| Platform | Access level | Purpose |
|----------|--------------|---------|
| GitHub | Collaborator: write, push, triage; **not admin** | Stabilization support |
| Supabase | Organization member via CLI | Stabilization support |

Remove developer access when all of the following hold:

1. The client has verified independent admin access to Hostinger, Supabase and GitHub.
2. The client has received the recovery package and decrypted at least one archive.
3. Seven or more days of stable operation have passed.
4. The client authorizes removal.

Removal sequence: remove the GitHub collaborator, remove the Supabase organization member, and optionally rotate `CRON_SECRET` in coordination with the Hostinger cron configuration.

---

## 8. Deferred operations

### Shopify retirement

| Item | Value |
|------|-------|
| Earliest date | 2026-12-11 |
| Prerequisite | Seven days of stable image serving |
| Verification | Homepage and product pages contain zero Shopify CDN URLs |
| Responsible | Owner |

### Vercel retirement

| Item | Value |
|------|-------|
| Earliest date | 2026-12-14 |
| Prerequisite | Rollback capability no longer required |
| Current status | Available for emergency rollback only |
| Responsible | Owner |

---

## 9. Recovery instructions

### 9.1 Download the server daily archive (client action)

1. Sign in to hPanel as the Hostinger account owner.
2. Open **Files -> File Manager** (or connect with SFTP).
3. Navigate to `/home/u272872974/lh-backups/`.
4. Download the newest `lh-db-YYYY-MM-DD.lhbk`.
5. Place it in `03_DAILY_BACKUPS/` and verify its SHA-256 against the value printed by the server response or the File Manager size.

### 9.2 Decrypt a daily archive

```bash
# Node.js 20+ and the repository checkout
npx tsx scripts/backup/logical-backup-tool.mts decrypt \
  --key /path/to/backup-private.pem \
  --in lh-db-2026-12-05.lhbk \
  --out backup-data.json
```

Set `LH_BACKUP_PASSPHRASE` to the daily key passphrase before running, or enter it when prompted.

### 9.3 Restore into a disposable database

```bash
npx tsx scripts/backup/logical-backup-tool.mts to-sql \
  --in backup-data.json \
  --out restore.sql
```

In `psql` connected to a **new, empty** database built from `supabase/migrations`:

```sql
SET lh.allow_logical_restore = 'yes';
\i restore.sql
```

The restore SQL refuses to run against a database that already has products, orders or keepalive history.

### 9.4 Restore the complete media archive

```bash
gpg --decrypt lh-media-2026-12-05-complete.tar.gpg | tar -xf -
```

The archive contains `files/<storage key>` and `MEDIA_MANIFEST.json`. Upload the files back to the `cms-media` bucket preserving paths, then compare object count and SHA-256 values with the manifest.

### 9.5 Manual deployment and rollback

The production release artifact is `lh-release-c1fdffe6da99.zip`. Deployment and rollback steps are in `04_RELEASES_AND_DEPLOYMENT/DEPLOYMENT_AND_ROLLBACK.md` and doc 24.

---

## 10. Client actions required

These are the only actions that cannot be performed by the developer account.

| # | Action | Priority |
|---|--------|----------|
| 1 | Download the newest server `.lhbk` from `/home/u272872974/lh-backups/` via hPanel File Manager or SFTP and add it to `03_DAILY_BACKUPS/` | Required |
| 2 | Copy the delivery package and the separate credential custody folder to client-controlled storage | Required |
| 3 | Store all passphrases and the daily private key in the client password manager, then delete the developer copies after a successful decrypt | Required |
| 4 | Confirm Supabase organization owner role in the dashboard | Required |
| 5 | Confirm Resend account ownership and that `send.laptopshub.pk` is in the client account | Required |
| 6 | Sign in to `/admin` with the client owner account | Required |
| 7 | PR #140 merge - completed by the developer on 2026-12-05 (merge commit `543d7f0`) | Done |
| 8 | Verify Search Console access | Optional |
| 9 | Set up independent uptime monitoring | Optional |
| 10 | Remove developer access after stabilization | Optional |

---

## 11. Acceptance acknowledgment

By acknowledging this delivery, the client confirms:

- Receipt of the documentation and recovery package.
- Access to the production systems listed in section 2.
- Responsibility for ongoing operations, renewals and monitoring.
- That future maintenance and feature development are subject to a separate agreement.

Technical handover is complete when:

- [ ] The server daily archive has been downloaded and verified.
- [ ] The package and credential custody folder are in client storage.
- [ ] Passphrases and private keys are in the client password manager.
- [ ] Platform access is verified.
- [ ] PR #140 is merged.
- [ ] This acknowledgment is confirmed.

---

*Prepared: 2026-12-05*
*Production release: `c1fdffe6da99dc7a978cf3487f06c391eae7a64f`*
*Repository: github.com/infolaptopshub-hue/laptops-hub*
