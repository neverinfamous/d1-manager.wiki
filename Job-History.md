# Job History

Track and monitor bulk operations in D1 Manager with comprehensive job history and event timelines.

## Overview

The Job History feature provides visibility into bulk operations like database exports, imports, and other batch processes. Each operation is tracked as a job with detailed status information and an event timeline.

## Accessing Job History

Click **"Job History"** in the navigation menu to view all tracked operations.

## Job List View

The main Job History page displays all recorded jobs with:

- **Operation Type** - What type of operation (export, import, etc.)
- **Status** - Current job status with color-coded badges
- **Database** - Which database the operation targeted
- **Progress** - Items processed vs. total items
- **Errors** - Number of errors encountered
- **Started** - When the job began (relative time)
- **Job ID** - Unique identifier for the job

### Status Types

| Status | Badge Color | Description |
|--------|-------------|-------------|
| `queued` | Gray | Job is waiting to start |
| `running` | Blue (animated) | Job is currently in progress |
| `completed` | Green | Job finished successfully |
| `failed` | Red | Job encountered an error and stopped |
| `cancelled` | Yellow | Job was cancelled by user |

## Filtering Jobs

Use the filter panel to find specific jobs:

### Available Filters

- **Status** - Filter by job status (Queued, Running, Completed, Failed, Cancelled)
- **Operation** - Filter by operation type (Export, Import, Delete, etc.)
- **Database** - Filter by database name
- **Date Range** - Filter by start date (From/To)
- **Job ID** - Search for a specific job ID
- **Min Errors** - Show only jobs with at least N errors

### Sorting Options

Sort jobs by:
- Started At (newest/oldest first)
- Completed At
- Total Items
- Error Count

## Job Details Dialog

Click on any job card to view detailed information:

### Event Timeline

Each job records events as it progresses:

| Event Type | Description |
|------------|-------------|
| `started` | Job began processing |
| `progress_25` | 25% complete milestone |
| `progress_50` | 50% complete milestone |
| `progress_75` | 75% complete milestone |
| `completed` | Job finished successfully |
| `failed` | Job encountered a fatal error |
| `cancelled` | Job was cancelled |

### Event Details

Each event includes:
- **Timestamp** - When the event occurred
- **Event Type** - Type of event with icon
- **Details** - Additional context (processed items, errors, messages)

## Tracked Operations

The following operations create job history entries:

### Database Operations

| Operation | Type Code | Description |
|-----------|-----------|-------------|
| Database Export | `database_export` | Bulk download of databases as SQL |
| Database Import | `database_import` | Import SQL file to database |
| Database Delete | `database_delete` | Bulk database deletion |
| Database Rename | `database_rename` | Migration-based database rename |
| Database Optimize | `database_optimize` | Run ANALYZE on databases |

### Table Operations (Future)

| Operation | Type Code | Description |
|-----------|-----------|-------------|
| Table Export | `table_export` | Export tables as SQL/CSV |
| Table Delete | `table_delete` | Bulk table deletion |
| Table Clone | `table_clone` | Bulk table cloning |

## Example Job Card

```
┌─────────────────────────────────────────────────────┐
│ 📤 Database Export                                  │
│ my-database                                         │
│                                                     │
│ ✅ Completed                                        │
│                                                     │
│ Started: 5 minutes ago                              │
│ Total Items: 4    Processed: 3    Errors: 1        │
│                                                     │
│ Job ID: database_export-abc123-xyz789               │
└─────────────────────────────────────────────────────┘
```

## Example Event Timeline

```
Timeline for Job: database_export-abc123-xyz789

🕐 Nov 26, 2025, 3:45:22 PM
   ▶️ started
   Processing 4 databases

🕐 Nov 26, 2025, 3:45:24 PM
   📊 progress_25
   Exported: tt-1 (87 bytes)

🕐 Nov 26, 2025, 3:45:26 PM
   📊 progress_50
   Exported: aaaab (215 bytes)

🕐 Nov 26, 2025, 3:45:28 PM
   ⚠️ failed
   Database: test-new
   Reason: Contains FTS5 virtual tables (emails_fts)

🕐 Nov 26, 2025, 3:45:30 PM
   ✅ completed
   Processed: 3 of 4, Errors: 1
```

## Known Limitations

### FTS5 Export Limitation

Databases containing FTS5 (Full-Text Search) virtual tables cannot be exported via the D1 REST API. This is a Cloudflare platform limitation.

**When exporting databases with FTS5 tables:**
- The export will be skipped for those databases
- A dialog will show which databases were skipped and why
- The specific FTS5 table names are displayed
- Other databases without FTS5 will export normally

**Workaround:**
1. Drop the FTS5 tables from the database
2. Export the database
3. Recreate the FTS5 tables

See [[FTS5 Full Text Search]] for more information about FTS5 tables.

## Database Schema

Job history is stored in the `d1-manager-metadata` database:

### bulk_jobs Table

```sql
CREATE TABLE bulk_jobs (
  job_id TEXT PRIMARY KEY,
  database_id TEXT NOT NULL,
  operation_type TEXT NOT NULL,
  status TEXT NOT NULL,
  total_items INTEGER,
  processed_items INTEGER,
  error_count INTEGER,
  current_item TEXT,
  percentage REAL DEFAULT 0,
  started_at DATETIME,
  completed_at DATETIME,
  user_email TEXT,
  metadata TEXT
);
```

### job_audit_events Table

```sql
CREATE TABLE job_audit_events (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  job_id TEXT NOT NULL,
  event_type TEXT NOT NULL,
  user_email TEXT NOT NULL,
  timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
  details TEXT,
  FOREIGN KEY (job_id) REFERENCES bulk_jobs(job_id) ON DELETE CASCADE
);
```

## Migration for Existing Users

If you're upgrading from a version without Job History, run the migration to add the required tables:

**Cloudflare Workers Deployment:**

```bash
npx wrangler d1 execute d1-manager-metadata --remote --file=worker/migrations/001_add_job_history.sql
```

**Or run the full schema (safe for existing tables):**

```bash
npx wrangler d1 execute d1-manager-metadata --remote --file=worker/schema.sql
```

## API Reference

### List Jobs

```http
GET /api/jobs?status=completed&operation=database_export&limit=20&offset=0
```

**Query Parameters:**
- `status` - Filter by status
- `operation` - Filter by operation type
- `databaseId` - Filter by database ID
- `startDate` / `endDate` - Date range filter
- `jobId` - Search by job ID
- `minErrors` - Minimum error count
- `sortBy` - Sort field (started_at, completed_at, etc.)
- `sortOrder` - Sort direction (asc, desc)
- `limit` - Results per page (default: 20)
- `offset` - Pagination offset

### Get Job Details

```http
GET /api/jobs/:jobId
```

### Get Job Events

```http
GET /api/jobs/:jobId/events
```

## Next Steps

- **[[Bulk Operations]]** - Learn about bulk operations that generate job history
- **[[Database Management]]** - Manage your D1 databases
- **[[Troubleshooting]]** - Common issues and solutions

---

**Need Help?** See [[Troubleshooting]] or [open an issue](https://github.com/neverinfamous/d1-manager/issues).

