# R2 Backup & Restore

Complete guide to backing up and restoring D1 databases using Cloudflare R2 storage.

## Overview

D1 Manager supports backing up your databases to Cloudflare R2 object storage, providing:

- ☁️ **Cloud Storage** - Backups stored securely in your R2 bucket
- 🔄 **Easy Restore** - One-click restore from any backup
- 📋 **Backup History** - View all backups with metadata and backup counts per database
- 🏷️ **Source Tracking** - Know which operation created each backup (Manual, Rename, Delete, STRICT mode, etc.)
- 🪶 **Backup Types** - Full database backups and table-level backups (shown with badges)
- ⏱️ **Progress Tracking** - Real-time progress for backup/restore jobs
- 📦 **Bulk Operations** - Multi-select for bulk download and delete
- 🔗 **Unified Hub** - Access R2 backups alongside Quick Restore in one dialog, including orphaned backups (deleted databases)

## R2 Backups vs Quick Restore (Undo)

D1 Manager offers two complementary backup systems, both accessible from the **Backup & Restore Hub**:

| Feature          | R2 Backups                                | Quick Restore (Undo)                |
| ---------------- | ----------------------------------------- | ----------------------------------- |
| **Purpose**      | Full database recovery                    | Recover from accidental deletions   |
| **Scope**        | Entire database                           | Individual tables, columns, rows    |
| **Storage**      | R2 cloud storage                          | Metadata database (D1)              |
| **Retention**    | Unlimited (depends on R2 storage)         | Last 10 operations per database     |
| **Best For**     | Disaster recovery, point-in-time restores | "Oops" moments, quick recovery      |
| **Creation**     | Manual or before specific operations      | Automatic on destructive operations |
| **FTS5 Support** | No (D1 export API limitation)             | Yes                                 |

**Recommendation**: Use R2 Backups for critical data protection and Quick Restore for recent mistakes.

## Prerequisites

R2 backup requires:

1. An R2 bucket created in your Cloudflare account
2. Proper configuration in `wrangler.toml`
3. Worker deployed with Durable Objects enabled

## Setup

### 1. Create R2 Bucket

```bash
npx wrangler r2 bucket create d1-manager-backups
```

### 2. Configure wrangler.toml

Add the R2 bucket and Durable Object bindings to your `wrangler.toml`:

```toml
# R2 Backup Bucket
[[r2_buckets]]
binding = "BACKUP_BUCKET"
bucket_name = "d1-manager-backups"

# Durable Objects for async backup processing
[[durable_objects.bindings]]
name = "BACKUP_DO"
class_name = "BackupDO"
script_name = "d1-manager"

[[migrations]]
tag = "v1"
new_classes = ["BackupDO"]
```

### 3. Deploy

```bash
npm run build
npx wrangler deploy
```

## Using R2 Backups

### Manual Backup from Database or Table Card

Each database card (full backups) and table card (table-only backups) includes R2 backup/restore buttons:

```
┌─────────────────────────────────────┐
│ [✓] 📊 my-database                  │
│                                     │
│ [Browse] [Query] [Rename] [Clone]   │
│ [Import] [Download] [☁️] [⬇️] [🗑️]  │
│                    ↑     ↑          │
│            Backup to R2  Restore    │
└─────────────────────────────────────┘
```

**Backup to R2:**

1. Click the cloud upload icon (☁️) on any database card (database backups) or table card (table backups)
2. A progress dialog shows the backup status
3. Once complete, the backup is stored in R2 with a source tag (e.g., Manual, Before Rename, Before Delete) and backup type (Database/Table)

**Restore from R2:**

1. Click the cloud download icon (⬇️) on any database or table card, OR
2. Click the Backup & Restore button in the header and switch to the "R2 Backups" tab
3. Select a backup from the list
4. Confirm the restore operation
5. Progress dialog shows restore status

### Backup & Restore Hub

The unified hub provides access to both Quick Restore and R2 Backups in one dialog:

1. Click the **Undo History** button in the header
2. Switch to the **R2 Backups** tab
3. View all R2 backups with:
   - Creation date and time
   - File size
   - Source tag (Manual, Before Rename, etc.)
   - Backup type badges (Database vs Table) with table name when applicable
   - Backup counts per database; orphaned backups section for deleted databases

**Multi-Select Operations:**

- Click the checkbox on each backup to select it
- Use "Select All" to select all backups at once
- With items selected, use the bulk action buttons:
  - **Download**: Download all selected backups to your device
  - **Delete**: Permanently delete selected backups from R2

### Automatic Backups (Pre-Operation)

Safety backups are offered or automatically created before destructive operations:

- **Delete Database**: Option to create an R2 backup before deletion (recommended)
- **Rename Database**: Option to create an R2 backup before migration-based rename
- **Delete Table**: Automatic undo snapshot; R2 backup option when R2 is configured
- **Enable STRICT Mode**: Option to backup the table to R2 before converting
- **Convert FTS5 to Table**: Option to backup to R2 before conversion
- **Modify Column**: Automatic undo snapshot prior to schema recreation

#### Rename Database Dialog

When renaming a database, you can choose to backup to R2 first:

```
┌─ Rename Database ──────────────────────┐
│                                        │
│ Current name: old-database             │
│ New name: [new-database          ]     │
│                                        │
│ ⚠️ Backup Options:                     │
│ ○ Backup to R2 (recommended)           │
│ ○ Download to device                   │
│ ○ Skip backup                          │
│                                        │
│ [Cancel]              [Rename Database]│
└────────────────────────────────────────┘
```

#### Enable STRICT Mode Dialog

Before converting a table to STRICT mode:

```
┌─ Enable STRICT Mode ───────────────────┐
│                                        │
│ Table: users                           │
│                                        │
│ ☑️ Backup table to R2 before converting│
│                                        │
│ [Cancel]                     [Convert] │
└────────────────────────────────────────┘
```

#### Convert FTS5 to Regular Table

Before converting an FTS5 virtual table:

```
┌─ Convert FTS5 Table ───────────────────┐
│                                        │
│ FTS5 Table: search_index               │
│ New Table Name: [search_data     ]     │
│                                        │
│ ☑️ Backup to R2 before conversion      │
│                                        │
│ [Cancel]                     [Convert] │
└────────────────────────────────────────┘
```

## Backup Storage Structure

Backups are organized in R2 with the following path structure:

```
backups/
├── {database-id}/
│   ├── 1701619200000.sql          # Full database backup
│   ├── 1701705600000.sql          # Another backup
│   └── tables/
│       └── {table-name}/
│           ├── 1701619200000.sql  # Table backup (SQL)
│           ├── 1701619200000.csv  # Table backup (CSV)
│           └── 1701619200000.json # Table backup (JSON)
```

### Backup Metadata

Each backup includes metadata:

| Field          | Description                           |
| -------------- | ------------------------------------- |
| `databaseId`   | UUID of the database                  |
| `databaseName` | Name of the database                  |
| `source`       | What triggered the backup (see below) |
| `timestamp`    | Unix timestamp of backup creation     |
| `size`         | Size of the backup in bytes           |
| `userEmail`    | Email of user who created backup      |

### Backup Sources

Backups are tagged with their source:

| Source            | Description                              |
| ----------------- | ---------------------------------------- |
| `manual`          | User-initiated backup from database card |
| `rename_database` | Pre-rename backup                        |
| `strict_mode`     | Pre-STRICT mode conversion backup        |
| `fts5_convert`    | Pre-FTS5 conversion backup               |

## Viewing Backups

### Restore Dialog

Click the restore button to see all available backups:

```
┌─ Restore from R2 ──────────────────────┐
│                                        │
│ Database: my-database                  │
│                                        │
│ Available Backups:                     │
│ ┌────────────────────────────────────┐ │
│ │ Dec 3, 2025, 9:15 AM               │ │
│ │ Source: manual | Size: 2.4 MB      │ │
│ │                          [Restore] │ │
│ ├────────────────────────────────────┤ │
│ │ Dec 2, 2025, 3:30 PM               │ │
│ │ Source: rename_database | 2.1 MB   │ │
│ │                          [Restore] │ │
│ └────────────────────────────────────┘ │
│                                        │
│ [Cancel]                               │
└────────────────────────────────────────┘
```

## Progress Tracking

All R2 backup and restore operations are tracked in Job History:

```
┌─ Job History ──────────────────────────────────────────┐
│                                                        │
│ r2_backup    my-database  Completed  Dec 3, 9:15 AM   │
│ r2_restore   my-database  Completed  Dec 3, 9:20 AM   │
│ r2_backup    other-db     Running    Dec 3, 9:25 AM   │
│                                                        │
└────────────────────────────────────────────────────────┘
```

### Job Types

| Job Type          | Description                |
| ----------------- | -------------------------- |
| `r2_backup`       | Full database backup to R2 |
| `r2_table_backup` | Single table backup to R2  |
| `r2_restore`      | Database restore from R2   |

## Limitations

### FTS5 Databases

⚠️ **Databases with FTS5 tables cannot be backed up to R2**

This is a Cloudflare D1 API limitation - the export API does not support virtual tables. If your database contains FTS5 tables:

1. The backup will fail with a clear error message
2. Consider converting FTS5 tables first (see [[FTS5-Full-Text-Search]])
3. Or use table-level exports for non-FTS5 tables

### Large Databases

For very large databases:

- Backup may take several minutes
- Progress is shown in real-time
- Job can be monitored in Job History
- D1 export API has built-in timeout handling

## API Reference

### List Backups

```http
GET /api/r2-backup/:databaseId/list
```

Response:

```json
{
  "success": true,
  "backups": [
    {
      "path": "backups/uuid/1701619200000.sql",
      "databaseId": "uuid",
      "databaseName": "my-database",
      "source": "manual",
      "backupType": "database",
      "timestamp": 1701619200000,
      "size": 2457600,
      "uploaded": "2025-12-03T09:00:00.000Z"
    }
  ]
}
```

### List Orphaned Backups (Deleted Databases)

```http
GET /api/r2-backup/orphaned
```

Returns backups whose databases no longer exist; shown in the hub under "Orphaned Backups".

### Create Backup

```http
POST /api/r2-backup/:databaseId
Content-Type: application/json

{
  "databaseName": "my-database",
  "source": "manual"
}
```

Response:

```json
{
  "success": true,
  "jobId": "r2_backup-abc123-xyz789"
}
```

### Restore from Backup

```http
POST /api/r2-restore/:databaseId
Content-Type: application/json

{
  "backupPath": "backups/uuid/1701619200000.sql"
}
```

Response:

```json
{
  "success": true,
  "jobId": "r2_restore-abc123-xyz789"
}
```

### Delete Backup

```http
DELETE /api/r2-backup/:databaseId/:timestamp
```

### Bulk Delete Backups

```http
DELETE /api/r2-backup/:databaseId/bulk
Content-Type: application/json

{
  "timestamps": [1701619200000, 1701705600000]
}
```

Response:

```json
{
  "success": true,
  "result": {
    "deleted": 2,
    "failed": 0
  }
}
```

## Troubleshooting

### "R2 backup is not configured"

**Cause:** Missing R2 bucket or Durable Object binding

**Solution:**

1. Verify `wrangler.toml` has R2 bucket and DO bindings
2. Ensure the R2 bucket exists: `npx wrangler r2 bucket list`
3. Redeploy: `npx wrangler deploy`

### "Backup not found"

**Cause:** Backup was deleted or path is incorrect

**Solution:**

1. List backups for the database to see available options
2. Check R2 bucket contents: `npx wrangler r2 object list d1-manager-backups`

### "Failed to initialize import"

**Cause:** D1 Import API error

**Solution:**

1. Verify the backup file is valid SQL
2. Check D1 quota limits
3. Try a smaller backup first

### Backup stuck at 0%

**Cause:** Durable Object not executing

**Solution:**

1. Check Worker logs: `npx wrangler tail`
2. Verify DO migration is applied
3. Redeploy with `npx wrangler deploy`

## Best Practices

1. **Regular Backups** - Schedule manual backups for production databases
2. **Pre-Operation Backups** - Always backup before rename, STRICT mode, or FTS5 conversion
3. **Verify Restores** - Test restore on a clone before restoring production
4. **Monitor Job History** - Check Job History for failed backups
5. **Cleanup Old Backups** - Periodically delete old backups to manage R2 storage costs

## Next Steps

- **[[Database-Management]]** - Core database operations
- **[[Job-History]]** - Track backup/restore progress
- **[[FTS5-Full-Text-Search]]** - Understand FTS5 limitations
- **[[Production-Deployment]]** - Initial R2 setup

---

**Need Help?** See [[Troubleshooting]] or [open an issue](https://github.com/neverinfamous/d1-manager/issues).
