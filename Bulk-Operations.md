# Bulk Operations

Guide to multi-select batch operations for databases and tables in D1 Manager.

## Overview

D1 Manager supports efficient bulk operations for managing multiple databases or tables simultaneously:

**Database Operations:**

- 📦 Bulk Download (SQL dumps in ZIP)
- 🗑️ Bulk Delete (with progress tracking)
- ⚡ Bulk Optimize (ANALYZE for performance)
- 📤 Upload/Import databases

**Table Operations:**

- 📋 Bulk Clone (duplicate tables)
- 📤 Bulk Export (SQL or CSV in ZIP)
- 🗑️ Bulk Delete (with dependency analysis)

## Database Bulk Operations

### Multi-Select Databases

#### Select Individual Databases

Click the checkbox on any database card to select it.

```
┌─────────────────────────────────┐
│ [✓] 📊 my-database              │
│                                 │
│ UUID: a1b2c3d4-...              │
└─────────────────────────────────┘
```

Selected databases show a blue ring around the card.

#### Select All Databases

Click the **"Select All"** button in the bulk operations toolbar to select all databases at once.

#### Clear Selection

Click **"Clear Selection"** to deselect all databases.

### Bulk Download

Export multiple databases in your chosen format (SQL, JSON, or CSV) as a ZIP archive.

**Steps:**

1. Select databases using checkboxes
2. Choose export format from dropdown (SQL/JSON/CSV)
3. Click **"Download Selected"**
4. Wait for export (progress shows current database name)
5. ZIP file downloads automatically

**Format Selection:**

```
┌─────────┐ ┌──────────────────────┐
│  SQL ▼  │ │ Download Selected    │
└─────────┘ └──────────────────────┘
```

**Export Formats:**

- **SQL** - Complete database dump with CREATE TABLE + INSERT (default)
- **JSON** - Portable JSON with metadata + arrays of objects per table
- **CSV** - ZIP containing `_metadata.json` + CSV per table

**Progress Indicator:**

```
┌─────────────────────────────────────────────────────┐
│ ↻ Exporting my-database...           2 / 5 databases │
│ ████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  40% │
└─────────────────────────────────────────────────────┘
```

**ZIP Contents (SQL):**

```
databases-sql-1704614400000.zip
├── my-database.sql
├── test-database.sql
└── production-db.sql
```

**ZIP Contents (JSON):**

```
databases-json-1704614400000.zip
├── my-database.json
├── test-database.json
└── production-db.json
```

**ZIP Contents (CSV):**

```
databases-csv-1704614400000.zip
└── my-database/
    ├── _metadata.json
    ├── users.csv
    └── orders.csv
```

**Rate Limiting:**

- 300ms delay between each database export
- Exponential backoff (2s→4s→8s) on 429 errors
- Prevents API throttling for large batch exports

**Use Cases:**

- Regular backups (SQL)
- Data analysis pipelines (CSV)
- Cross-platform data transfer (JSON)
- Archive old databases

**FTS5 Limitation:**

Databases containing FTS5 (Full-Text Search) virtual tables cannot be exported via the D1 REST API. This is a Cloudflare platform limitation.

When exporting multiple databases:

- Databases with FTS5 tables will be skipped
- A dialog shows which databases were skipped and why
- The specific FTS5 table names are displayed
- Other databases export normally

**Workaround:**

1. Drop the FTS5 tables from the database
2. Export the database
3. Recreate the FTS5 tables

See [[FTS5 Full Text Search]] for more information about FTS5 tables.

### Bulk Delete

Delete multiple databases with progress tracking and error reporting.

**Steps:**

1. Select databases using checkboxes
2. Click **"Delete Selected"**
3. Review confirmation dialog
4. Click **"Delete X Databases"**
5. Watch progress

**Confirmation Dialog:**

```
┌─────────────────────────────────────────────┐
│ Delete 3 Databases?                         │
├─────────────────────────────────────────────┤
│ This action cannot be undone.               │
│                                             │
│ Databases to delete:                        │
│ • my-database                               │
│ • test-database                             │
│ • old-database                              │
│                                             │
│ [Cancel] [Delete 3 Databases]               │
└─────────────────────────────────────────────┘
```

**Progress Tracking:**

```
Deleting database 1 of 3: my-database...
Deleting database 2 of 3: test-database...
Deleting database 3 of 3: old-database...
Complete: 3 databases deleted ✓
```

**Error Handling:**

```
Some databases failed to delete:
• old-database: Permission denied
• test-database: Not found

Successfully deleted: 1 of 3 databases
```

**Important Notes:**

- ⚠️ **Permanent**: Deletion cannot be undone
- ⚠️ **Sequential**: Deletes one at a time
- ✅ **Error Recovery**: Continues even if one fails
- ✅ **Progress Tracking**: Real-time status updates

### Bulk Optimize

Run ANALYZE on multiple databases to update query statistics for better performance.

**What it Does:**

- Executes `PRAGMA optimize` on each database
- Updates statistics for SQLite query planner
- Improves query performance
- No data modification

**Steps:**

1. Select databases using checkboxes
2. Click **"Optimize Selected"**
3. Review optimization dialog
4. Click **"Optimize X Databases"**
5. Wait for completion

**Optimization Dialog:**

```
┌─────────────────────────────────────────────┐
│ Optimize 3 Databases?                       │
├─────────────────────────────────────────────┤
│ Run ANALYZE to update query statistics      │
│                                             │
│ Operation: ANALYZE (PRAGMA optimize)        │
│                                             │
│ Databases to optimize:                      │
│ • my-database                               │
│ • test-database                             │
│ • production-db                             │
│                                             │
│ ℹ️ Note: VACUUM is not available via D1    │
│ REST API. Use Wrangler CLI for VACUUM.     │
│                                             │
│ [Cancel] [Optimize 3 Databases]             │
└─────────────────────────────────────────────┘
```

**Progress:**

```
Running ANALYZE (Database 1 of 3): my-database...
Running ANALYZE (Database 2 of 3): test-database...
Running ANALYZE (Database 3 of 3): production-db...
Complete: 3 databases optimized ✓
```

**When to Optimize:**

- After bulk data imports
- After creating new indexes
- After significant schema changes
- Periodically for large databases (monthly)

**About VACUUM:**

- VACUUM is not available via D1 REST API
- D1 automatically manages space reclamation
- For manual VACUUM:
  ```bash
  wrangler d1 execute database-name --remote --command="VACUUM"
  ```

### Upload Database

Import SQL files to create new databases or update existing ones.

**Steps:**

1. Click **"Upload Database"**
2. Select SQL file (up to 5GB)
3. Choose import mode:
   - **Create new database** - Creates fresh database
   - **Import into existing** - Adds to existing database
4. Enter name or select target
5. Click **"Upload"**

**Import Modes:**

**Create New:**

```
Mode: Create new database
Name: [imported-database     ]
File: backup.sql (2.4 MB)
```

**Import Existing:**

```
Mode: Import into existing database
Target: [▼ Select database    ]
File: additional-data.sql (1.2 MB)
```

**Important Notes:**

- 📁 **Max Size**: 5GB per file
- ⚠️ **Conflicts**: May fail if schema conflicts with existing data
- ✅ **Validation**: SQL syntax validated before execution
- 🔄 **Progress**: Upload progress shown during import

### Clone Database

Duplicate an entire database with all its tables and data.

**Steps:**

1. Find the database you want to clone
2. Click the **"Clone"** button on the database card
3. Enter a name for the new database
4. Click **"Clone Database"**
5. Wait for the clone to complete

**Clone Dialog:**

```
┌─────────────────────────────────────────────┐
│ 📋 Clone Database                           │
├─────────────────────────────────────────────┤
│ Create a copy of my-database with all its   │
│ tables and data.                            │
│                                             │
│ New Database Name:                          │
│ [my-database-copy                  ]        │
│                                             │
│ Lowercase letters, numbers, and hyphens     │
│ only. Must start with a letter.             │
│                                             │
│ [Cancel] [Clone Database]                   │
└─────────────────────────────────────────────┘
```

**Progress Tracking:**

```
Exporting source database...      10%
Creating new database...          40%
Importing data...                 60%
Clone completed!                 100%
```

**What Gets Cloned:**

- ✅ All tables (structure and data)
- ✅ All indexes
- ✅ Foreign key constraints
- ✅ Check constraints
- ❌ Database colors (metadata, not part of SQL dump)

**FTS5 Limitation:**

Databases containing FTS5 (Full-Text Search) virtual tables **cannot be cloned** due to Cloudflare D1's export API limitation.

When attempting to clone an FTS5 database:

```
┌─────────────────────────────────────────────┐
│ ⚠️ Cannot Clone FTS5 Database              │
├─────────────────────────────────────────────┤
│ This database contains 2 FTS5 table(s).     │
│ Cloudflare D1's export API does not         │
│ support virtual tables like FTS5.           │
│                                             │
│ To clone this database, first drop the      │
│ FTS5 tables, clone, then recreate them.     │
│                                             │
│ [Cancel] [Clone Database] (disabled)        │
└─────────────────────────────────────────────┘
```

**Workaround for FTS5 databases:**

1. Navigate to the FTS5 tab in the source database
2. Delete the FTS5 tables (note the configuration first)
3. Clone the database
4. Recreate the FTS5 tables in the cloned database

**Use Cases:**

- Create development/staging copies
- Test schema changes safely
- Create backups before major changes
- Share database templates

## Table Bulk Operations

### Multi-Select Tables

Similar to database selection:

- Checkbox on each table card
- **"Select All"** button
- **"Clear Selection"** to deselect

### Bulk Clone

Duplicate multiple tables with suggested names.

**Steps:**

1. Navigate to a database
2. Select tables using checkboxes
3. Click **"Clone Selected"**
4. Review/modify suggested names
5. Click **"Clone Tables"**

**Name Suggestions:**

```
Original      → Suggested Name
users         → users_copy
posts         → posts_copy
comments      → comments_copy
```

**Customization:**

```
┌─────────────────────────────────────────────┐
│ Clone 3 Tables                              │
├─────────────────────────────────────────────┤
│ users         → [users_backup    ]          │
│ posts         → [posts_archive   ]          │
│ comments      → [comments_2024   ]          │
│                                             │
│ [Cancel] [Clone Tables]                     │
└─────────────────────────────────────────────┘
```

**What Gets Cloned:**

- ✅ Table structure (columns, types, constraints)
- ✅ All data rows
- ✅ All indexes
- ❌ Foreign key references (new table is independent)
- ❌ Triggers (SQLite limitation)

**Progress:**

```
Cloning table 1 of 3: users → users_copy...
Cloning table 2 of 3: posts → posts_copy...
Cloning table 3 of 3: comments → comments_copy...
Complete: 3 tables cloned ✓
```

### Bulk Export

Export multiple tables as SQL or CSV in a ZIP archive.

**Steps:**

1. Select tables using checkboxes
2. Click **"Export Selected"**
3. Choose format: **SQL** or **CSV**
4. Click **"Export"**
5. Download ZIP file

**Format Selection:**

```
┌─────────────────────────────────────────────┐
│ Export 3 Tables                             │
├─────────────────────────────────────────────┤
│ Format:                                     │
│ ○ SQL - Complete table dump                │
│ ○ CSV - Data only                          │
│                                             │
│ Tables:                                     │
│ • users (152 rows)                          │
│ • posts (1,234 rows)                        │
│ • comments (5,678 rows)                     │
│                                             │
│ [Cancel] [Export]                           │
└─────────────────────────────────────────────┘
```

**ZIP Contents (SQL):**

```
tables-export.zip
├── users.sql
├── posts.sql
└── comments.sql
```

**ZIP Contents (CSV):**

```
tables-export.zip
├── users.csv
├── posts.csv
└── comments.csv
```

**Use Cases:**

- Table-level backups
- Data analysis (CSV)
- Migration preparation
- Sharing data with others

### Bulk Delete

Delete multiple tables with dependency analysis and progress tracking.

**Steps:**

1. Select tables using checkboxes
2. Click **"Delete Selected"**
3. Review dependencies for each table
4. Check confirmation boxes (if dependencies exist)
5. Click **"Delete Tables"**

**Dependencies Display:**

```
┌─────────────────────────────────────────────┐
│ Delete 3 Tables?                            │
├─────────────────────────────────────────────┤
│ ▼ users (2 dependencies)                    │
│   Inbound:                                  │
│   • posts references users (152 rows)       │
│     ON DELETE: CASCADE                      │
│   • comments references users (47 rows)     │
│     ON DELETE: CASCADE                      │
│                                             │
│   □ I understand dependent data will be     │
│     deleted                                 │
│                                             │
│ ▼ posts (1 dependency)                      │
│   Outbound:                                 │
│   • references users (user_id)              │
│     ON DELETE: CASCADE                      │
│                                             │
│   □ I understand dependent data will be     │
│     deleted                                 │
│                                             │
│ ▶ comments (no dependencies)                │
│                                             │
│ [Cancel] [Delete Tables] (disabled)         │
└─────────────────────────────────────────────┘
```

**Delete button enabled only when:**

- All required confirmations checked
- No dependencies, OR
- User acknowledges dependency impact

**Progress:**

```
Analyzing dependencies...
Deleting table 1 of 3: users...
Deleting table 2 of 3: posts...
Deleting table 3 of 3: comments...
Complete: 3 tables deleted ✓
```

**Important Notes:**

- ⚠️ **Cascade Impact**: Dependent rows deleted automatically
- ⚠️ **Permanent**: Cannot be undone
- ✅ **Dependency Analysis**: Shows what will be affected
- ✅ **Safety Checks**: Requires explicit confirmation

## Best Practices

### Before Bulk Operations

1. **Backup First:**

   ```bash
   # Download backups before bulk delete
   # Use bulk download or Wrangler
   wrangler d1 execute database-name --remote --command=".dump" > backup.sql
   ```

2. **Test on Subset:**

   ```
   Select 1-2 items first
   Verify operation works correctly
   Then select all items
   ```

3. **Check Dependencies:**
   ```
   Review dependency analysis carefully
   Understand cascade impacts
   Confirm you want to proceed
   ```

### During Operations

1. **Monitor Progress:**
   - Watch progress indicators
   - Note any errors
   - Don't close browser during operation

2. **Be Patient:**
   - Large operations take time
   - Don't refresh page
   - Wait for completion message

### After Operations

1. **Verify Results:**

   ```
   Check operation completed successfully
   Verify expected items created/deleted
   Test database/table functionality
   ```

2. **Review Errors:**

   ```
   Note which items failed (if any)
   Check error messages
   Retry individual items if needed
   ```

3. **Clean Up:**
   ```
   Clear selections
   Refresh views to see changes
   Delete temporary files/backups
   ```

## Limitations

### Database Operations

- **Sequential Processing**: One database at a time
- **No Parallelization**: Operations not concurrent
- **Quota Limits**: Account-wide D1 quotas apply
- **Size Limits**: Large databases may timeout
- **Protected Databases**: System database excluded
- **FTS5 Virtual Tables**: Databases with FTS5 tables cannot be exported (D1 API limitation)

### Table Operations

- **Same Database Only**: Can't clone across databases
- **No Cross-Database**: Bulk operations within one database
- **Foreign Key Checks**: Deletions respect FK constraints
- **Memory Limits**: Very large tables may fail

### API Limits

- **D1 REST API**: Standard rate limits apply
- **Request Size**: Large requests may timeout
- **Worker Limits**: 50ms CPU time per request (paid plan)

## Troubleshooting

### "Operation timed out"

**Cause:** Too many items or items too large

**Solutions:**

- Select fewer items per operation
- Use Wrangler CLI for very large operations
- Break into smaller batches

### "Some operations failed"

**Cause:** Individual items had errors

**Solutions:**

- Check error messages for each failed item
- Verify permissions
- Retry failed items individually
- Check quota limits

### "Cannot delete: Dependencies exist"

**Cause:** Tables have foreign key relationships

**Solution:**

- Review dependency analysis
- Check confirmation boxes
- Delete in correct order (child tables first)
- Or accept cascade deletions

### "ZIP download failed"

**Cause:** Browser blocked download or memory issue

**Solutions:**

- Check browser pop-up blocker
- Allow downloads from site
- Try with fewer items
- Clear browser cache

## API Reference

### Bulk Delete Databases

```http
POST /api/databases/bulk-delete
Content-Type: application/json

{
  "databaseIds": ["uuid1", "uuid2", "uuid3"]
}
```

### Bulk Export Databases

```http
POST /api/databases/export
Content-Type: application/json

{
  "databases": [
    {"uuid": "uuid1", "name": "db1"},
    {"uuid": "uuid2", "name": "db2"}
  ]
}
```

### Bulk Optimize Databases

```http
POST /api/databases/optimize
Content-Type: application/json

{
  "databaseIds": ["uuid1", "uuid2"]
}
```

### Bulk Export Tables

```http
POST /api/tables/:dbId/bulk-export
Content-Type: application/json

{
  "tableNames": ["users", "posts"],
  "format": "sql"
}
```

## Next Steps

- **[[Database Management]]** - Individual database operations
- **[[Table Operations]]** - Individual table operations
- **[[Foreign Key Dependencies]]** - Understanding dependencies
- **[[API Reference]]** - Complete API documentation

---

**Need Help?** See [[Troubleshooting]] or [open an issue](https://github.com/neverinfamous/d1-manager/issues).
