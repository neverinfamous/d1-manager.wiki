# Scheduled Backups

Scheduled backups allow you to automatically backup your D1 databases to R2 storage on a daily, weekly, or monthly schedule. Backups run automatically via Cloudflare Workers cron triggers.

**Key capabilities:**

- Configure per-database schedules (daily/weekly/monthly) with specific hour and day selection
- See **next run**, **last run time**, and **last status** directly in the Schedule tab
- Enable/disable schedules without deleting them
- Job History records scheduled backups as `Scheduled Backup` operations with status
- All scheduled backups appear in the Backup & Restore hub with `scheduled` source tags

## Prerequisites

Scheduled backups require R2 storage to be configured. If you haven't already set up R2 backups, see [R2-Backup-Restore](R2-Backup-Restore) for setup instructions.

Additionally, you need to add a cron trigger to your wrangler.toml:

```toml
[triggers]
crons = ["0 * * * *"]  # Every hour at minute 0
```

The cron trigger runs hourly to check for and execute any due scheduled backups.

## Setting Up a Scheduled Backup

### From the Backup & Restore Dialog

1. Click the **Backup & Restore** button on any database card
2. Navigate to the **Schedule** tab
3. Click **Configure Schedule**
4. Choose your settings:
   - **Frequency**: Daily, Weekly, or Monthly
   - **Day of Week** (weekly only): Sunday through Saturday
   - **Day of Month** (monthly only): 1st through 28th
   - **Time (UTC)**: Hour of day to run (00:00 - 23:00)
5. Click **Create** to save the schedule

### Schedule Options

| Frequency | Description                              | Additional Settings        |
| --------- | ---------------------------------------- | -------------------------- |
| Daily     | Runs every day at the specified hour     | Hour only                  |
| Weekly    | Runs once per week on the specified day  | Day of week + Hour         |
| Monthly   | Runs once per month on the specified day | Day of month (1-28) + Hour |

**Note:** Monthly schedules are limited to days 1-28 to ensure the backup runs in all months (avoiding issues with February, etc.).

## Managing Schedules

### Viewing Schedule Status

Each scheduled backup shows:

- **Next Run**: When the backup will next execute
- **Last Run**: When the backup last ran
- **Last Status**: Success or Failed
- **Created**: When the schedule was created

### Enable/Disable Schedules

You can temporarily disable a schedule without deleting it:

1. Open the Backup & Restore dialog
2. Go to the **Schedule** tab
3. Click **Disable** to pause the schedule
4. Click **Enable** to resume

Disabled schedules will not run but retain their configuration.

### Editing Schedules

1. Open the Backup & Restore dialog
2. Go to the **Schedule** tab
3. Click the **Edit** button (pencil icon)
4. Modify your settings
5. Click **Update** to save

### Deleting Schedules

1. Open the Backup & Restore dialog
2. Go to the **Schedule** tab
3. Click the **Delete** button (trash icon)
4. Confirm deletion

**Note:** Deleting a schedule does not delete existing backups. All previously created backups remain available in the R2 Backups tab.

## How It Works

### Cron Trigger

The D1 Manager worker includes a `scheduled()` handler that runs on each cron trigger:

1. Queries the `scheduled_backups` table for enabled schedules
2. Checks each schedule's `next_run_at` timestamp
3. For due schedules, triggers the backup via `BackupDO` (Durable Object)
4. Updates `last_run_at`, `next_run_at`, and status
5. Records the backup job in Job History

### Job History

All scheduled backups are recorded in Job History with:

- **Operation Type**: `Scheduled Backup`
- **Status**: Completed or Failed
- **Metadata**: Database name, schedule type, scheduled time, next run

View job history from the **Job History** dialog to see all scheduled backup executions.

### Backup Storage

Scheduled backups are stored in R2 with the source type `scheduled`. They appear in the **R2 Backups** tab alongside manual backups and can be:

- Downloaded to your local machine
- Restored to the database
- Deleted when no longer needed

## Troubleshooting

### Backups Not Running

1. **Check R2 configuration**: Ensure `BACKUP_BUCKET` and `BACKUP_DO` are configured in wrangler.toml
2. **Check cron trigger**: Verify the `[triggers]` section is present with the cron expression
3. **Check schedule is enabled**: Disabled schedules won't run
4. **Deploy the worker**: After adding the cron trigger, you must redeploy: `npx wrangler deploy`

### Backup Failed

Check Job History for error details:

1. Open **Job History** from the header
2. Filter by operation type `scheduled_backup` and status `failed`
3. Review the error message for details

Common failure reasons:

- D1 export API timeout (database too large)
- FTS5 tables present (cannot export with FTS5)
- R2 bucket access issues

### Overdue Backups

If a backup shows as "overdue" (past scheduled time but hasn't run), this typically means:

- The cron trigger hasn't fired yet (wait for the next hour)
- The worker isn't deployed with the cron trigger
- A previous backup is still in progress

## API Reference

### List All Scheduled Backups

```
GET /api/scheduled-backups
```

Returns all configured schedules.

### Get Schedule for Database

```
GET /api/scheduled-backups/:databaseId
```

Returns the schedule for a specific database, or null if none exists.

### Create/Update Schedule

```
POST /api/scheduled-backups
```

Request body:

```json
{
  "database_id": "uuid",
  "database_name": "my-database",
  "schedule": "daily|weekly|monthly",
  "day_of_week": 0,
  "day_of_month": 1,
  "hour": 2,
  "enabled": true
}
```

### Delete Schedule

```
DELETE /api/scheduled-backups/:databaseId
```

### Toggle Enable/Disable

```
PUT /api/scheduled-backups/:databaseId/toggle
```

## Database Schema

Scheduled backups are stored in the `scheduled_backups` table:

```sql
CREATE TABLE scheduled_backups (
  id TEXT PRIMARY KEY,
  database_id TEXT NOT NULL UNIQUE,
  database_name TEXT NOT NULL,
  schedule TEXT NOT NULL,
  day_of_week INTEGER,
  day_of_month INTEGER,
  hour INTEGER DEFAULT 0,
  enabled INTEGER DEFAULT 1,
  last_run_at TEXT,
  next_run_at TEXT,
  last_job_id TEXT,
  last_status TEXT,
  created_at TEXT,
  updated_at TEXT,
  created_by TEXT
);
```

This table is created by migration `005_add_scheduled_backups.sql`. If upgrading, click the upgrade banner in the app to apply the migration automatically.
