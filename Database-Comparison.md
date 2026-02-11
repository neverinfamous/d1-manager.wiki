# Database Comparison

Compare schemas between two D1 databases to identify differences in structure.

## Overview

Database Comparison allows you to compare the schemas of two databases side-by-side, highlighting differences in tables, columns, data types, and constraints. This is useful for:

- **Schema Synchronization** - Keep development and production in sync
- **Migration Planning** - Identify changes needed for updates
- **Audit & Compliance** - Verify database consistency
- **Version Control** - Track schema evolution
- **Troubleshooting** - Find unexpected differences

## Accessing Database Comparison

From the home page:

1. Click **"Compare Databases"** button
2. Select source database (left side)
3. Select target database (right side)
4. Click **"Compare"**
5. View differences report

```
┌──────────────────────────────────────────┐
│ Database Comparison                      │
├──────────────────────────────────────────┤
│ Source:  [▼ app-development  ]           │
│ Target:  [▼ app-production   ]           │
│                                          │
│ [Cancel] [Compare]                       │
└──────────────────────────────────────────┘
```

## Comparison Results

### Summary View

High-level overview of differences:

```
┌──────────────────────────────────────────┐
│ Comparison Results                       │
├──────────────────────────────────────────┤
│ Source: app-development                  │
│ Target: app-production                   │
│                                          │
│ Summary:                                 │
│ • Tables in Source: 15                   │
│ • Tables in Target: 12                   │
│ • Tables Matching: 10                    │
│ • Tables Only in Source: 5               │
│ • Tables Only in Target: 2               │
│ • Tables with Differences: 3             │
│                                          │
│ [View Detailed Report]                   │
└──────────────────────────────────────────┘
```

### Detailed Report

#### 1. Tables Only in Source

Tables that exist in source but not in target:

```
📋 Tables Only in Source (5)
┌──────────────────────────────────────────┐
│ • new_feature_table                      │
│ • experimental_logs                      │
│ • temp_migration_data                    │
│ • test_users                             │
│ • feature_flags                          │
└──────────────────────────────────────────┘
```

**Meaning:** These tables need to be created in target database.

**Action:** Consider migrating these tables if they're production-ready.

#### 2. Tables Only in Target

Tables that exist in target but not in source:

```
📋 Tables Only in Target (2)
┌──────────────────────────────────────────┐
│ • legacy_data                            │
│ • old_format_logs                        │
└──────────────────────────────────────────┘
```

**Meaning:** Source database is missing these tables.

**Action:** Consider if source needs these tables or if they're obsolete.

#### 3. Matching Tables

Tables with identical structure:

```
✅ Matching Tables (10)
┌──────────────────────────────────────────┐
│ • users                                  │
│ • sessions                               │
│ • api_keys                               │
│ • audit_logs                             │
│ • config                                 │
│ ... (5 more)                             │
└──────────────────────────────────────────┘
```

**Meaning:** These tables are in sync.

**Action:** No action needed.

#### 4. Tables with Differences

Tables that exist in both but have schema differences:

```
⚠️ Tables with Differences (3)
┌──────────────────────────────────────────┐
│ posts                                    │
│ └─ Columns differ (2 changes)            │
│                                          │
│ comments                                 │
│ └─ Columns differ (1 change)             │
│ └─ Constraints differ                    │
│                                          │
│ products                                 │
│ └─ Columns differ (3 changes)            │
└──────────────────────────────────────────┘
```

**Expand for details:**

```
▼ posts (2 differences)

  Columns Only in Source:
  • published_at (DATETIME)
  • featured (INTEGER)

  Columns Only in Target:
  (none)

  Modified Columns:
  (none)
```

### Column-Level Comparison

For tables with differences, shows column-by-column comparison:

```
Table: users
┌────────────┬─────────────────┬─────────────────┐
│ Column     │ Source          │ Target          │
├────────────┼─────────────────┼─────────────────┤
│ id         │ INTEGER PK      │ INTEGER PK      │ ✓
│ email      │ TEXT NOT NULL   │ TEXT NOT NULL   │ ✓
│ username   │ TEXT            │ TEXT UNIQUE     │ ⚠️
│ created_at │ DATETIME        │ DATETIME        │ ✓
│ is_active  │ INTEGER DEFAULT │ (missing)       │ ⚠️
│ last_login │ (missing)       │ DATETIME        │ ⚠️
└────────────┴─────────────────┴─────────────────┘

Differences:
• username: constraints differ (UNIQUE added in target)
• is_active: column missing in target
• last_login: column missing in source
```

## Difference Types

### 1. Table Differences

**Only in Source:**

- Table exists in source, not in target
- **Resolution:** Create table in target

**Only in Target:**

- Table exists in target, not in source
- **Resolution:** Create in source or remove from target

### 2. Column Differences

**Column Added:**

```
Source has: created_at DATETIME
Target has: (missing)
→ Column needs to be added to target
```

**Column Removed:**

```
Source has: (missing)
Target has: deprecated_field TEXT
→ Column should be removed from target
```

**Column Modified:**

```
Source has: price REAL
Target has: price INTEGER
→ Data type mismatch
```

### 3. Constraint Differences

**NOT NULL:**

```
Source: name TEXT NOT NULL
Target: name TEXT
→ NOT NULL constraint added
```

**UNIQUE:**

```
Source: email TEXT
Target: email TEXT UNIQUE
→ UNIQUE constraint added
```

**DEFAULT:**

```
Source: status TEXT DEFAULT 'pending'
Target: status TEXT DEFAULT 'active'
→ Default value changed
```

**PRIMARY KEY:**

```
Source: id INTEGER
Target: id INTEGER PRIMARY KEY
→ Primary key constraint added
```

### 4. Index Differences

**Note:** Current version compares tables and columns. Index comparison coming in future release.

## Use Cases

### Use Case 1: Development → Production Sync

**Scenario:** Ensure production has latest schema changes from development.

**Workflow:**

1. Compare development (source) → production (target)
2. Review tables only in source
3. Review column differences
4. Generate migration SQL
5. Test in staging
6. Apply to production

**Example Output:**

```
Development has these changes:
• New table: feature_flags
• users.email_verified column added
• posts.published_at default changed

Action: Create migration script to apply to production
```

### Use Case 2: Branch Comparison

**Scenario:** Compare feature branch database against main branch.

**Workflow:**

1. Compare feature-db (source) → main-db (target)
2. Identify schema changes made in feature
3. Document for code review
4. Merge when approved

### Use Case 3: Rollback Verification

**Scenario:** Verify schema before rolling back deployment.

**Workflow:**

1. Compare current production → backup snapshot
2. Identify differences
3. Assess rollback safety
4. Proceed or adjust

### Use Case 4: Multi-Environment Audit

**Scenario:** Ensure all environments have consistent schemas.

**Workflow:**

1. Compare dev → staging
2. Compare staging → production
3. Document all differences
4. Create sync plan
5. Execute across environments

## Generating Migration SQL

Based on comparison results, you can generate migration SQL:

### For New Tables

```sql
-- Create table in target (from source)
CREATE TABLE feature_flags (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  key TEXT NOT NULL UNIQUE,
  enabled INTEGER DEFAULT 0,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### For New Columns

```sql
-- Add missing columns to target
ALTER TABLE users ADD COLUMN email_verified INTEGER DEFAULT 0;
ALTER TABLE posts ADD COLUMN published_at DATETIME;
```

### For Modified Columns

**Note:** SQLite doesn't support ALTER COLUMN, requires table recreation:

```sql
-- Recreate table with new schema
BEGIN TRANSACTION;

-- Create new table with correct schema
CREATE TABLE users_new (
  id INTEGER PRIMARY KEY,
  email TEXT NOT NULL UNIQUE,  -- Added UNIQUE
  name TEXT NOT NULL
);

-- Copy data
INSERT INTO users_new SELECT id, email, name FROM users;

-- Drop old table
DROP TABLE users;

-- Rename new table
ALTER TABLE users_new RENAME TO users;

COMMIT;
```

### For Removed Columns

```sql
-- Remove columns (requires table recreation in SQLite)
-- See table recreation pattern above
```

## Best Practices

### Compare Before Migration

**Always compare:**

1. Before deploying schema changes
2. After deployment (verify)
3. Regularly as part of CI/CD
4. When troubleshooting issues

### Document Differences

**Create reports for:**

- Code review
- Change management
- Compliance audit
- Team communication

### Test Migrations First

**Safe workflow:**

1. Compare databases
2. Generate migration SQL
3. Test in development
4. Test in staging
5. Apply to production
6. Verify with comparison

### Keep Schemas in Sync

**Regular maintenance:**

- Weekly comparisons
- Automated checks in CI/CD
- Schema version control
- Migration tracking

### Use Version Control for Schemas

**Recommended approach:**

```
migrations/
├── 001_create_users.sql
├── 002_add_email_verified.sql
├── 003_create_feature_flags.sql
└── README.md
```

Track schemas in git alongside code.

## Limitations

### No Data Comparison

**Only schema is compared:**

- Table structures
- Column definitions
- Constraints

**Data is NOT compared:**

- Row counts
- Actual data values
- Row-by-row differences

**Workaround:** Use [[Query Console]] to compare data:

```sql
SELECT COUNT(*) FROM table;  -- Compare row counts
```

### No Index Comparison

Current version doesn't compare indexes.

**Workaround:** Check manually:

```sql
-- List indexes
SELECT name, sql FROM sqlite_master WHERE type='index';
```

### No Trigger/View Comparison

Triggers and views are not compared.

**Workaround:** Export and compare manually.

### Foreign Key Details

Foreign key relationships are detected but not fully compared.

**Workaround:** Use [[Foreign Key Dependencies]] viewer.

## Troubleshooting

### Comparison Slow

**Cause:** Large databases with many tables.

**Solution:**

- Comparison should complete in <30 seconds typically
- If slower, check database sizes
- Consider comparing specific tables only (future feature)

### Unexpected Differences

**Cause:** Schema changed since last sync.

**Solution:**

1. Review recent changes
2. Check migration history
3. Verify correct databases selected

### Can't Select Same Database

**Cause:** Source and target must be different.

**Solution:**

- Choose two different databases
- Cannot compare database to itself

### Missing Tables in Results

**Cause:** Protected databases excluded.

**Solution:**

- `d1-manager-metadata` is automatically excluded
- This is intentional for security

## API Details

### Compare Endpoint

```http
POST /api/databases/compare
Content-Type: application/json

{
  "sourceId": "uuid-source",
  "targetId": "uuid-target"
}
```

**Response:**

```json
{
  "source": {
    "id": "uuid-source",
    "name": "app-development"
  },
  "target": {
    "id": "uuid-target",
    "name": "app-production"
  },
  "summary": {
    "tablesInSource": 15,
    "tablesInTarget": 12,
    "tablesMatching": 10,
    "tablesOnlyInSource": 5,
    "tablesOnlyInTarget": 2,
    "tablesWithDifferences": 3
  },
  "differences": {
    "onlyInSource": [...],
    "onlyInTarget": [...],
    "modified": [...]
  }
}
```

See [[API Reference]] for complete documentation.

## Example Report

```
╔════════════════════════════════════════════╗
║      Database Comparison Report            ║
╚════════════════════════════════════════════╝

Source: development-db
Target: production-db
Date: 2024-11-03 10:30:00

═══════════════════════════════════════════════
SUMMARY
═══════════════════════════════════════════════
Tables in Source:     15
Tables in Target:     12
Matching:             10
Only in Source:       5
Only in Target:       2
With Differences:     3

═══════════════════════════════════════════════
TABLES ONLY IN SOURCE (5)
═══════════════════════════════════════════════
1. feature_flags
2. experiment_results
3. beta_features
4. dev_logs
5. test_data

Action Required: Review for production readiness

═══════════════════════════════════════════════
TABLES ONLY IN TARGET (2)
═══════════════════════════════════════════════
1. legacy_users (deprecated)
2. old_sessions (migration complete)

Action Required: Consider removal

═══════════════════════════════════════════════
TABLES WITH DIFFERENCES (3)
═══════════════════════════════════════════════

1. users
   • Column added in source: email_verified (INTEGER)
   • Column modified: username (UNIQUE constraint added)

2. posts
   • Column added in source: featured (INTEGER)
   • Column added in source: published_at (DATETIME)

3. products
   • Column modified: price (REAL → INTEGER)
   • Default value changed: status ('pending' → 'active')

═══════════════════════════════════════════════
RECOMMENDATIONS
═══════════════════════════════════════════════
1. Migrate 5 new tables to production
2. Add 4 new columns to existing tables
3. Review 2 schema modifications
4. Consider removing 2 legacy tables

Generated by D1 Database Manager v1.1.1
```

## Future Enhancements

Planned features:

- **Index Comparison** - Compare indexes between databases
- **Trigger Comparison** - Compare triggers
- **View Comparison** - Compare views
- **Data Comparison** - Row count and data diff
- **Export Report** - Download as PDF/CSV/JSON
- **Automated Sync** - Generate and apply migrations automatically
- **Three-Way Comparison** - Compare 3 databases simultaneously

## Next Steps

- **[[Migration Wizard]]** - Apply schema changes
- **[[Database Management]]** - Manage databases
- **[[Query Console]]** - Generate migration SQL
- **[[Table Operations]]** - Modify tables

---

**Need Help?** See [[Troubleshooting]] or [open an issue](https://github.com/neverinfamous/d1-manager/issues).
