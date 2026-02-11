# Migration Wizard

Transfer data between D1 databases with an intuitive step-by-step wizard.

## Overview

The Migration Wizard provides a guided interface for migrating data from one database to another. It helps you:

- **Transfer Data** - Move tables between databases
- **Schema Migration** - Copy table structures
- **Selective Migration** - Choose which tables to migrate
- **Progress Tracking** - Monitor migration status
- **Validation** - Verify successful transfers

## Accessing Migration Wizard

From the home page:

1. Click **"Migrate Database"** button
2. Follow the step-by-step wizard
3. Select source and target databases
4. Choose tables to migrate
5. Review migration plan
6. Execute migration

```
┌──────────────────────────────────────────┐
│ Migration Wizard              Step 1 of 4│
├──────────────────────────────────────────┤
│ Select Source Database                   │
│                                          │
│ [▼ app-development          ]            │
│                                          │
│ [Cancel] [Next →]                        │
└──────────────────────────────────────────┘
```

## Migration Steps

### Step 1: Select Source Database

Choose the database to migrate FROM:

```
┌──────────────────────────────────────────┐
│ Step 1: Select Source Database           │
├──────────────────────────────────────────┤
│ Choose the database to copy data from:   │
│                                          │
│ ○ app-development (15 tables)            │
│ ○ staging-db (12 tables)                 │
│ ○ backup-2024-11-01 (15 tables)          │
│                                          │
│ [Cancel] [Next →]                        │
└──────────────────────────────────────────┘
```

### Step 2: Select Target Database

Choose the database to migrate TO:

```
┌──────────────────────────────────────────┐
│ Step 2: Select Target Database           │
├──────────────────────────────────────────┤
│ Choose the destination database:         │
│                                          │
│ ○ app-production (10 tables)             │
│ ● Create new database                    │
│   Name: [app-production-v2____]          │
│                                          │
│ [← Back] [Next →]                        │
└──────────────────────────────────────────┘
```

**Options:**

- **Existing Database** - Merge into existing (may overwrite)
- **New Database** - Create fresh database

### Step 3: Select Tables

Choose which tables to migrate:

```
┌──────────────────────────────────────────┐
│ Step 3: Select Tables                    │
├──────────────────────────────────────────┤
│ [Select All] [Select None]               │
│                                          │
│ ☑ users (1,234 rows)                     │
│ ☑ posts (5,678 rows)                     │
│ ☑ comments (12,345 rows)                 │
│ ☐ temp_data (temporary)                  │
│ ☐ logs (archived)                        │
│                                          │
│ Selected: 3 tables, ~19,257 rows         │
│                                          │
│ [← Back] [Next →]                        │
└──────────────────────────────────────────┘
```

**Selection Tips:**

- Use **Select All** for full database copy
- Deselect temporary/test tables
- Check row counts for size estimation

### Step 4: Review & Execute

Review migration plan before proceeding:

```
┌──────────────────────────────────────────┐
│ Step 4: Review Migration Plan            │
├──────────────────────────────────────────┤
│ Source: app-development                  │
│ Target: app-production-v2 (new)          │
│                                          │
│ Tables to migrate: 3                     │
│ • users (1,234 rows)                     │
│ • posts (5,678 rows)                     │
│ • comments (12,345 rows)                 │
│                                          │
│ Total estimated rows: 19,257             │
│                                          │
│ ⚠️ Note: DEFAULT column values like      │
│ datetime('now') will not be preserved    │
│                                          │
│ [← Back] [Start Migration]               │
└──────────────────────────────────────────┘
```

### Step 5: Migration Progress

Real-time progress tracking:

```
┌──────────────────────────────────────────┐
│ Migration in Progress...                 │
├──────────────────────────────────────────┤
│ ████████████████░░░░░░░░░░  60%          │
│                                          │
│ ✓ Creating target database               │
│ ✓ Migrating users (1,234 rows)           │
│ ⟳ Migrating posts (3,406/5,678 rows)     │
│ ⋯ Pending: comments                      │
│                                          │
│ Elapsed: 45s  Estimated remaining: 30s   │
│                                          │
│ [Cancel Migration]                       │
└──────────────────────────────────────────┘
```

**Progress Indicators:**

- ✓ Completed
- ⟳ In progress
- ⋯ Pending
- ✗ Failed

### Step 6: Migration Complete

Summary of results:

```
┌──────────────────────────────────────────┐
│ Migration Complete! ✓                    │
├──────────────────────────────────────────┤
│ Successfully migrated 3 tables           │
│                                          │
│ ✓ users: 1,234 rows                      │
│ ✓ posts: 5,678 rows                      │
│ ✓ comments: 12,345 rows                  │
│                                          │
│ Total: 19,257 rows migrated              │
│ Duration: 1m 15s                         │
│                                          │
│ [View Target Database] [Close]           │
└──────────────────────────────────────────┘
```

## Migration Process

### How It Works

**1. Schema Migration:**

```sql
-- Export schema from source
SELECT sql FROM sqlite_master WHERE name = 'users';

-- Create table in target
CREATE TABLE users (...);
```

**2. Data Migration:**

```sql
-- Export data from source
SELECT * FROM users;

-- Insert into target (batched)
INSERT INTO users VALUES (...), (...), ...;
```

**3. Index Migration:**

```sql
-- Recreate indexes
CREATE INDEX idx_users_email ON users(email);
```

**What Gets Migrated:**

- ✅ Table structure (columns, types)
- ✅ All data rows
- ✅ Indexes
- ✅ NOT NULL constraints
- ✅ UNIQUE constraints
- ✅ PRIMARY KEY constraints

**What Doesn't Get Migrated:**

- ❌ DEFAULT values with functions (e.g., `datetime('now')`)
- ❌ Foreign key constraints (may need manual recreation)
- ❌ Triggers
- ❌ Views

### Batching Strategy

Data is migrated in batches for efficiency:

**Small Tables (<1,000 rows):**

- Single batch
- Fast migration

**Medium Tables (1,000-10,000 rows):**

- Batches of 1,000 rows
- Progress updates

**Large Tables (>10,000 rows):**

- Batches of 5,000 rows
- Detailed progress tracking

## Use Cases

### Use Case 1: Environment Promotion

**Scenario:** Promote development data to staging.

**Steps:**

1. Source: development-db
2. Target: staging-db (existing)
3. Select: All tables
4. Execute: Overwrite staging

### Use Case 2: Data Backup

**Scenario:** Create backup before major changes.

**Steps:**

1. Source: production-db
2. Target: backup-2024-11-03 (new)
3. Select: All tables
4. Execute: Full copy

### Use Case 3: Selective Migration

**Scenario:** Copy only user data to test environment.

**Steps:**

1. Source: production-db
2. Target: test-db
3. Select: users, profiles, preferences
4. Execute: Partial copy

### Use Case 4: Database Consolidation

**Scenario:** Merge multiple databases into one.

**Steps:**

1. First migration: db1 → consolidated
2. Second migration: db2 → consolidated
3. Third migration: db3 → consolidated
4. Result: All data in consolidated database

### Use Case 5: Schema Upgrade

**Scenario:** Apply schema changes with data migration.

**Steps:**

1. Source: old-schema-db
2. Target: new-schema-db (new, with updated schema)
3. Select: All tables
4. Execute: Migrate to new schema
5. Manual: Fix incompatibilities

## Best Practices

### Always Backup First

**Before migrating:**

```
1. Export source database (Download)
2. Store backup safely
3. Verify backup integrity
4. Then proceed with migration
```

### Test with Small Dataset

**Safe workflow:**

```
1. Create test database with sample data
2. Test migration on test database
3. Verify results
4. Then migrate production
```

### Verify After Migration

**Verification checklist:**

```
✓ Row counts match (SELECT COUNT(*))
✓ Sample data spot-checks
✓ Primary keys working
✓ Indexes present
✓ Application functionality
```

### Handle Failures Gracefully

**If migration fails:**

```
1. Note which tables completed
2. Check error message
3. Fix issue (space, permissions, etc.)
4. Retry remaining tables
5. Consider manual SQL for problem tables
```

### Consider Foreign Keys

**Foreign key handling:**

```
1. Note foreign key relationships before migration
2. Migrate in correct order (parent tables first)
3. Recreate foreign keys after migration
4. Verify referential integrity
```

## Limitations

### DEFAULT Values Not Preserved

**Issue:** Functions in DEFAULT are not migrated.

**Example:**

```sql
-- Original
created_at DATETIME DEFAULT CURRENT_TIMESTAMP

-- After migration
created_at DATETIME  -- DEFAULT lost
```

**Workaround:**

```sql
-- Manually add DEFAULT after migration
ALTER TABLE users ...;  -- Requires table recreation
```

### Foreign Keys Require Manual Recreation

**Issue:** Foreign key constraints not automatically migrated.

**Workaround:**

```sql
-- After migration, recreate foreign keys
CREATE TABLE posts_new (
  ...
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### Large Migrations May Take Time

**Performance:**

- 10,000 rows: ~1 minute
- 100,000 rows: ~10 minutes
- 1,000,000 rows: ~1-2 hours

**Tips:**

- Migrate during low-traffic periods
- Monitor progress
- Use CLI for very large datasets

### No Incremental Migration

**Issue:** Cannot migrate only new/changed rows.

**Current:** Full table copy every time.

**Workaround:** Use [[Query Console]] for incremental:

```sql
-- Copy only new rows
INSERT INTO target.table
SELECT * FROM source.table
WHERE created_at > 'last-migration-date';
```

## Troubleshooting

### Migration Fails Midway

**Cause:** Network issue, timeout, or constraint violation.

**Solution:**

1. Check which tables completed successfully
2. Note the error message
3. Fix the underlying issue
4. Run wizard again, selecting only remaining tables

### Row Count Mismatch

**Cause:** Concurrent writes during migration or data loss.

**Solution:**

```sql
-- Compare row counts
SELECT COUNT(*) FROM source.table;  -- e.g., 1234
SELECT COUNT(*) FROM target.table;  -- e.g., 1234
```

If mismatch:

1. Check migration logs
2. Retry migration
3. Verify no data constraints preventing inserts

### Out of Storage Space

**Cause:** Target database quota exceeded.

**Solution:**

1. Free up space in target
2. Delete unnecessary tables
3. Upgrade quota if needed
4. Retry migration

### Constraint Violation Errors

**Cause:** UNIQUE or PRIMARY KEY conflicts.

**Solution:**

```
1. Verify target database is empty (or compatible)
2. Check for duplicate data in source
3. Drop conflicting tables in target
4. Retry migration
```

### Timeout Errors

**Cause:** Migration taking too long.

**Solution:**

1. Migrate smaller batches
2. Migrate fewer tables at once
3. Use CLI for very large datasets:

```bash
wrangler d1 execute target-db --file=export.sql
```

## CLI Alternative

For very large migrations, use Wrangler CLI:

**Export from source:**

```bash
wrangler d1 export source-db --output=export.sql
```

**Import to target:**

```bash
wrangler d1 execute target-db --file=export.sql
```

**Benefits:**

- No timeout limits
- Faster for large datasets
- Better error handling
- Can resume if interrupted

## API Details

### Migration Endpoint

```http
POST /api/databases/migrate
Content-Type: application/json

{
  "sourceId": "uuid-source",
  "targetId": "uuid-target",
  "createNew": false,
  "newName": "new-db-name",
  "tables": ["users", "posts", "comments"]
}
```

**Response:**

```json
{
  "migrationId": "migration-uuid",
  "status": "in_progress",
  "tablesCompleted": 1,
  "tablesTotal": 3,
  "rowsMigrated": 1234,
  "errors": []
}
```

See [[API Reference]] for complete documentation.

## Future Enhancements

Planned features:

- **Incremental Migration** - Copy only new/changed rows
- **Schema Transformation** - Apply transformations during migration
- **Scheduled Migrations** - Automatic periodic syncs
- **Dry Run Mode** - Preview without executing
- **Rollback** - Undo migration if issues detected

## Next Steps

- **[[Database Management]]** - Manage migrated databases
- **[[Database Comparison]]** - Verify migration success
- **[[Table Operations]]** - Work with migrated tables
- **[[Query Console]]** - Fix foreign keys post-migration

---

**Need Help?** See [[Troubleshooting]] or [open an issue](https://github.com/neverinfamous/d1-manager/issues).
