# Undo / Rollback Operations

Comprehensive guide to the undo and rollback system in D1 Database Manager.

## Overview

The **Undo/Rollback System** (also called "Quick Restore") provides safety and confidence when performing destructive operations by automatically capturing snapshots before changes are made. This allows you to quickly restore dropped tables, deleted columns, or removed rows with a single click.

**Key Features:**

- 🕐 **10-Operation History** - Last 10 operations per database
- 📸 **Automatic Snapshots** - Captures table schemas, indexes, and data
- 🗄️ **Per-Database Storage** - Undo history stored in metadata database
- 🌍 **Global Undo Button** - Badge count shows available operations
- 📋 **Unified Backup & Restore Hub** - Combined view of undo history and R2 backups
- ⚡ **Smart Restoration** - Conflict detection and clear warnings

## Quick Restore vs R2 Backups

D1 Manager offers two complementary backup systems, both accessible from the **Backup & Restore Hub**:

| Feature          | Quick Restore (Undo)              | R2 Backups                                |
| ---------------- | --------------------------------- | ----------------------------------------- |
| **Purpose**      | Recover from accidental deletions | Full database recovery                    |
| **Scope**        | Individual tables, columns, rows  | Entire database                           |
| **Storage**      | Metadata database (D1)            | R2 cloud storage                          |
| **Retention**    | Last 10 operations per database   | Unlimited (depends on R2 storage)         |
| **Best For**     | "Oops" moments, quick recovery    | Disaster recovery, point-in-time restores |
| **Automatic**    | Yes, on destructive operations    | Manual or before specific operations      |
| **FTS5 Support** | Yes                               | No (D1 export API limitation)             |

**Recommendation**: Use Quick Restore for recent mistakes and R2 Backups for critical data protection.

## Supported Operations

### DROP TABLE

When you delete a table (regular or FTS5 virtual table), D1 Manager captures:

- ✅ Complete table schema (CREATE statement)
- ✅ All indexes
- ✅ All data rows
- ✅ Table metadata

**Sources:**

- Manual table deletion from Tables view
- FTS5 table deletion from FTS5 Manager
- FTS5 table deleted during "Convert to Regular Table" operation

**Restoration:**

- Recreates the table with exact schema
- Restores all indexes
- Restores all data rows
- Warns if table name already exists

### STRICT Mode Conversion

When you convert a table to STRICT mode, D1 Manager captures:

- ✅ Original non-STRICT table schema
- ✅ All indexes
- ✅ All data rows

**Note:** STRICT mode conversion drops the original table and creates a new STRICT version. The undo snapshot allows you to restore the original non-STRICT table if needed.

**Restoration:**

- Restores the original non-STRICT table
- Restores all original data
- Useful if STRICT mode causes compatibility issues

### DROP COLUMN

When you delete a column, D1 Manager captures:

- ✅ Column name and type
- ✅ Column constraints (NOT NULL, DEFAULT)
- ✅ Column position
- ✅ All row data for that column

**Restoration:**

- Adds column back with original type
- Restores NOT NULL and DEFAULT constraints
- Restores all column data
- Warns if column already exists

### DELETE ROW

When you delete rows, D1 Manager captures:

- ✅ WHERE clause used for deletion
- ✅ All row data before deletion
- ✅ Row count

**Restoration:**

- Re-inserts deleted rows
- Preserves original data
- Warns if rows would conflict with existing data

## Using the Undo System

### Global Backup & Restore Button

Located in the application header, **always visible**:

```
┌────────────────────────────────────┐
│ D1 Manager   [🔄 Undo History (3)] │
└────────────────────────────────────┘
```

**Badge Count:**

- When viewing a database/table: Shows undo count for that database
- On database list view: Shows total undo count across all databases
- Updates automatically after destructive operations
- Click to open the **Backup & Restore Hub**

**From List View:**
When clicking the undo button from the database list view, a database picker dialog appears:

```
┌─────────────────────────────────────────────────┐
│ Select Database                                  │
├─────────────────────────────────────────────────┤
│ 🗄️ production-db                    3 items     │
│ 🗄️ staging-db                       1 item      │
│ 🗄️ test-db                          No history  │
└─────────────────────────────────────────────────┘
```

This allows you to view any database's backup & restore options without navigating to it first.

### Backup & Restore Hub

The hub provides a **tabbed interface** with two sections:

**Tab 1: Quick Restore (Undo History)**

```
┌─────────────────────────────────────────────────┐
│ 🗄️ Backup & Restore - my-database              │
├─────────────────────────────────────────────────┤
│ [Quick Restore]  [R2 Backups]                   │
├─────────────────────────────────────────────────┤
│ ⬇ DROP_TABLE: users                             │
│   Dropped table 'users' with 152 rows           │
│   November 4, 2025 at 2:30 PM                   │
│   [Restore]                                     │
├─────────────────────────────────────────────────┤
│ ⬇ DROP_COLUMN: posts.author                    │
│   Dropped column 'author' from table 'posts'    │
│   November 4, 2025 at 1:15 PM                   │
│   [Restore]                                     │
├─────────────────────────────────────────────────┤
│ ⬇ DELETE_ROW: comments                          │
│   Deleted 5 rows from 'comments'                │
│   November 4, 2025 at 12:00 PM                  │
│   [Restore]                                     │
└─────────────────────────────────────────────────┘
│ [Clear History]                        [Close]  │
└─────────────────────────────────────────────────┘
```

**Tab 2: R2 Backups**

```
┌─────────────────────────────────────────────────┐
│ 🗄️ Backup & Restore - my-database              │
├─────────────────────────────────────────────────┤
│ [Quick Restore]  [R2 Backups]                   │
├─────────────────────────────────────────────────┤
│ [2 selected]     [Download] [Delete]            │
├─────────────────────────────────────────────────┤
│ ☑ [Manual Backup] Dec 3, 2025, 9:15 AM          │
│   Size: 2.4 MB                                  │
│   [⬇] [🗑] [Restore]                            │
├─────────────────────────────────────────────────┤
│ ☑ [Before Rename] Dec 2, 2025, 3:30 PM          │
│   Size: 2.1 MB                                  │
│   [⬇] [🗑] [Restore]                            │
└─────────────────────────────────────────────────┘
│ [Refresh]                              [Close]  │
└─────────────────────────────────────────────────┘
```

**Operation Details:**

- **Operation Type** - DROP_TABLE, DROP_COLUMN, or DELETE_ROW
- **Description** - What was changed
- **Timestamp** - When the operation occurred
- **User Email** - Who performed the operation (if available)

### Restoring Operations

**Steps:**

1. Click **"Undo History"** button in header
2. Review the list of operations
3. Click **"Restore"** on the operation you want to undo
4. Review confirmation dialog with warnings
5. Click **"Confirm Restore"**
6. Operation is restored

**Confirmation Dialog:**

```
┌─────────────────────────────────────────────────┐
│ ⚠️ Confirm Restore                               │
├─────────────────────────────────────────────────┤
│ Are you sure you want to restore:               │
│ Dropped table 'users' with 152 rows             │
│                                                  │
│ This will recreate the table and restore        │
│ all data.                                        │
│                                                  │
│ [Cancel] [Confirm Restore]                      │
└─────────────────────────────────────────────────┘
```

### Conflict Warnings

If restoration would cause conflicts, you'll see warnings:

**Table Name Conflict:**

```
⚠️ Warning: Table 'users' already exists
Cannot restore dropped table because a table with
this name exists. Rename or delete the existing
table first.
```

**Column Name Conflict:**

```
⚠️ Warning: Column 'email' already exists
Cannot restore dropped column because a column with
this name exists in the table.
```

## Operation Limits

### 10-Operation History

- Only the last **10 operations per database** are kept
- Older operations are automatically removed
- FIFO (First In, First Out) deletion

**Why 10 operations?**

- Balances between usefulness and storage
- Covers most "oops" moments
- Prevents metadata database bloat

### Storage Location

Undo history is stored in the **d1-manager-metadata** database:

**Table: `undo_history`**

```sql
CREATE TABLE undo_history (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  database_id TEXT NOT NULL,
  operation_type TEXT NOT NULL,
  target_table TEXT NOT NULL,
  target_column TEXT,
  description TEXT NOT NULL,
  snapshot_data TEXT NOT NULL,
  executed_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  user_email TEXT
);

CREATE INDEX idx_undo_history_database
  ON undo_history(database_id, executed_at DESC);
```

### Snapshot Data Structure

**DROP_TABLE Snapshot:**

```json
{
  "operation_type": "DROP_TABLE",
  "tableSchema": {
    "createStatement": "CREATE TABLE users (...)",
    "indexes": ["CREATE INDEX idx_users_email ON users(email)"],
    "data": [
      { "id": 1, "name": "Alice", "email": "alice@example.com" },
      { "id": 2, "name": "Bob", "email": "bob@example.com" }
    ]
  }
}
```

**DROP_COLUMN Snapshot:**

```json
{
  "operation_type": "DROP_COLUMN",
  "columnData": {
    "columnName": "phone",
    "columnType": "TEXT",
    "notNull": false,
    "defaultValue": null,
    "position": 3,
    "rowData": [
      { "id": 1, "phone": "555-0100" },
      { "id": 2, "phone": "555-0200" }
    ]
  }
}
```

**DELETE_ROW Snapshot:**

```json
{
  "operation_type": "DELETE_ROW",
  "rowData": {
    "whereClause": "id = 42",
    "rows": [{ "id": 42, "title": "Post Title", "content": "..." }]
  }
}
```

## API Reference

### Get Undo History

Retrieve undo operations for a database.

```http
GET /api/undo/:dbId/history
```

**Response:**

```json
{
  "success": true,
  "history": [
    {
      "id": 1,
      "database_id": "uuid-...",
      "operation_type": "DROP_TABLE",
      "target_table": "users",
      "target_column": null,
      "description": "Dropped table 'users' with 152 rows",
      "snapshot_data": "{...}",
      "executed_at": "2025-11-04T14:30:00.000Z",
      "user_email": "user@example.com"
    }
  ]
}
```

### Restore Operation

Restore a specific undo operation.

```http
POST /api/undo/:dbId/restore/:undoId
```

**Response:**

```json
{
  "success": true,
  "message": "Operation restored successfully"
}
```

**Error Response:**

```json
{
  "success": false,
  "error": "Restore operation failed",
  "message": "Unable to restore the selected operation..."
}
```

### Clear Undo History

Clear all undo operations for a database.

```http
DELETE /api/undo/:dbId/clear
```

**Response:**

```json
{
  "success": true,
  "cleared": 10
}
```

## Frontend Integration

### API Client

```typescript
// Get undo history
const response = await api.getUndoHistory(databaseId);
const history = response.history;

// Restore operation
await api.restoreUndo(databaseId, undoId);

// Clear history
await api.clearUndoHistory(databaseId);
```

### Delete with Undo

When deleting rows with undo capture:

```typescript
// Delete rows with undo snapshot
await api.deleteRowsWithUndo(databaseId, tableName, "id = 42");
```

This automatically captures the snapshot before deletion.

## Best Practices

### 1. Review Before Restoring

Always review the operation details before restoring:

- Check the timestamp
- Verify the table/column name
- Confirm the operation type

### 2. Handle Name Conflicts

If you see a conflict warning:

- **Table conflicts:** Rename or delete the existing table first
- **Column conflicts:** Rename or delete the existing column first

### 3. Regular Cleanup

Clear old undo history if you no longer need it:

- Keeps metadata database clean
- Frees up storage space
- Click **"Clear All History"** in the undo dialog

### 4. Understand Limitations

Undo cannot restore:

- ❌ Foreign key references (tables restored without FKs to other tables)
- ❌ Triggers (not captured in snapshots)
- ❌ Operations beyond the 10-operation limit
- ❌ Operations from before the undo system was installed

## Upgrade Instructions

### For Existing Users

If you're upgrading from a version without undo support, you need to update your metadata database schema:

```bash
# Run this command to add the undo_history table
npx wrangler d1 execute d1-manager-metadata --remote --file=worker/schema.sql
```

**This is safe to run:**

- Existing tables won't be affected
- Only adds new tables and indexes
- No data loss

### Verify Undo Table

Check that the table was created:

```bash
npx wrangler d1 execute d1-manager-metadata --remote \
  --command="SELECT name FROM sqlite_master WHERE type='table' AND name='undo_history';"
```

**Expected output:**

```
name
undo_history
```

## Troubleshooting

### "Undo history is empty"

**Cause:** No destructive operations have been performed yet, or history was cleared.

**Solution:** Perform a destructive operation (drop table, delete row) and the undo button will appear.

### "Failed to restore operation"

**Possible causes:**

- Table name conflict (table already exists)
- Column name conflict (column already exists)
- Database permissions issue
- Corrupted snapshot data

**Solution:**

- Check for name conflicts first
- Review error message for specific issue
- Try clearing and re-creating the conflicting resource

### "Undo button not appearing"

**Cause 1:** Metadata database doesn't have `undo_history` table

**Solution:** Run the schema update command (see Upgrade Instructions above)

**Cause 2:** No operations in current database

**Solution:** Switch to a database where you've performed destructive operations

### "Error: Internal server error" when viewing history

**Cause:** The `undo_history` table doesn't exist in your metadata database.

**Solution:** Run the schema upgrade command:

```bash
npx wrangler d1 execute d1-manager-metadata --remote --file=worker/schema.sql
```

### Snapshot Data Too Large

**Issue:** Very large tables may create large snapshots

**Current Limits:**

- No hard limit on snapshot size
- Stored as JSON TEXT in SQLite
- May impact performance for tables with millions of rows

**Recommendations:**

- Undo works best for small-to-medium tables (< 100K rows)
- For very large tables, consider manual backups instead

## Security Considerations

### User Attribution

Undo history tracks which user performed each operation:

- Stored in `user_email` field
- Extracted from Cloudflare Access JWT
- Helps with audit trails

### Access Control

Undo operations inherit the same access control as other operations:

- Requires valid Cloudflare Access authentication
- No additional permissions needed
- All authenticated users can restore operations

### Data Retention

Undo snapshots contain full row data:

- Sensitive data is stored in snapshots
- Stored in the same D1 account
- Subject to same security policies as main databases
- Consider privacy implications when capturing user data

## Architecture Notes

### Backend Implementation

**Snapshot Capture (`worker/utils/undo.ts`):**

- `captureTableSnapshot()` - Captures table before DROP
- `captureColumnSnapshot()` - Captures column before DROP
- `captureRowSnapshot()` - Captures rows before DELETE
- `saveUndoSnapshot()` - Saves to metadata database

**Snapshot Restoration (`worker/routes/undo.ts`):**

- `restoreDroppedTable()` - Recreates table, indexes, and data
- `restoreDroppedColumn()` - Adds column and restores data
- `restoreDeletedRows()` - Re-inserts deleted rows

**Error Handling:**

- Graceful degradation if `undo_history` table doesn't exist
- Detailed server-side logging
- Generic error messages to users (security best practice)

### Frontend Implementation

**Components:**

- `UndoHistoryDialog.tsx` - Main undo UI dialog
- Badge in `App.tsx` header - Shows undo count

**Integration:**

- `DatabaseView.tsx` - Notifies after table deletion, STRICT mode conversion
- `TableView.tsx` - Notifies after row/column deletion
- `FTS5Manager.tsx` - Notifies after FTS5 table deletion
- `onUndoableOperation()` callback - Refreshes undo count

## Performance Considerations

### Snapshot Creation

Snapshot creation happens synchronously:

- Small tables (< 1K rows): < 100ms
- Medium tables (1K-10K rows): 100-500ms
- Large tables (10K-100K rows): 500ms-5s
- Very large tables (> 100K rows): May timeout

**Impact:**

- DELETE operations slightly slower due to snapshot
- Progress indicator shows during capture
- User notified if snapshot fails (operation continues)

### Snapshot Restoration

Restoration speed depends on data size:

- Small tables: < 1 second
- Medium tables: 1-5 seconds
- Large tables: 5-30 seconds
- Progress indicator shown during restoration

### Storage Impact

Each snapshot consumes metadata database storage:

- Small table: ~1-10 KB
- Medium table: ~10-100 KB
- Large table: ~100 KB - 1 MB

**10 operations typically:** < 1 MB total

## Future Enhancements

Potential improvements under consideration:

1. **Configurable History Limit** - Allow users to adjust beyond 10 operations
2. **Selective Undo** - Restore only specific rows from a deletion
3. **Undo Stack Visualization** - Timeline view of operations
4. **Export Snapshots** - Download snapshots as backup files
5. **Redo Support** - Redo an undone operation
6. **Batch Undo** - Restore multiple operations at once

See [[Roadmap]] for feature prioritization.

## Related Features

- **[[Table Operations]]** - Table deletion with automatic undo
- **[[Column Management]]** - Column operations with undo support
- **[[Foreign Key Dependencies]]** - Understanding impact before deletion
- **[[Cascade Impact Simulator]]** - Analyze deletion cascades
- **[[Database Management]]** - Overall database operations

## Summary

The Undo/Rollback System provides:

- ✅ Safety net for destructive operations
- ✅ Quick recovery from mistakes
- ✅ Confidence to experiment
- ✅ Audit trail of changes
- ✅ Simple, intuitive interface

**Remember:**

- Only last 10 operations per database
- Requires metadata database schema upgrade for existing users
- Works best for small-to-medium sized operations
- Cannot restore foreign keys or triggers

---

**Need Help?** See [[Troubleshooting]] or [open an issue](https://github.com/neverinfamous/d1-manager/issues).
