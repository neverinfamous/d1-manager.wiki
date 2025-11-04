# Constraint Validator

Detect and fix data integrity violations in your D1 databases with comprehensive constraint validation.

## Overview

The Constraint Validator is a powerful feature that helps you maintain data integrity by detecting orphaned records, broken foreign key references, NOT NULL violations, and UNIQUE constraint violations. It provides both automatic pre-operation checks and a dedicated interface for manual database scans.

**Key Features:**
- **Full Database Scans** - Validate all constraints across your entire database
- **Foreign Key Validation** - Detect orphaned records and broken references
- **NOT NULL Validation** - Find NULL values in NOT NULL columns
- **UNIQUE Validation** - Identify duplicate values in unique columns
- **Guided Fix Workflow** - Apply fixes with explicit user confirmation
- **Fix Strategies** - Choose between deleting orphans or setting to NULL
- **Dedicated Tab** - Integrated as "Constraints" tab in database view
- **Automatic Warnings** - Pre-operation validation before destructive actions

**Related Features:**
- **[[Foreign Key Dependencies]]** - View relationships before deletion
- **[[Foreign Key Visualizer]]** - Interactive constraint management
- **[[Cascade Impact Simulator]]** - Preview cascade operations

## What Are Constraints?

### Database Constraints

**Constraints** are rules enforced by the database to maintain data integrity:

1. **Foreign Key Constraints** - Ensure references between tables are valid
2. **NOT NULL Constraints** - Prevent NULL values in specific columns
3. **UNIQUE Constraints** - Prevent duplicate values in columns or column combinations
4. **Primary Key Constraints** - Combination of UNIQUE and NOT NULL
5. **CHECK Constraints** - Enforce custom validation rules (not yet validated)

### Why Constraint Validation Matters

**Benefits:**
- **Data Integrity** - Catch violations before they cause issues
- **Schema Health** - Understand the state of your database
- **Safe Operations** - Validate before destructive changes
- **Cleanup Guidance** - Get recommendations for fixing violations

**Common Scenarios:**
```
✗ Orphaned posts reference deleted users
✗ NULL email addresses in users table (NOT NULL violation)
✗ Duplicate usernames in unique column
✗ Broken references after manual data manipulation
```

## Accessing the Constraint Validator

### Dedicated Constraints Tab

1. Navigate to a database in D1 Manager
2. Click the **"Constraints"** tab (next to Full-Text Search)
3. The validator automatically runs a full scan on first load
4. Click **"Run Validation"** to refresh at any time

### Location

```
Database View → [Tables] [Query Builder] [Relationships] [Full-Text Search] [Constraints]
```

## Understanding the Interface

### Health Status Card

**Healthy Database:**
```
✓ Database Healthy
Last validated: 11/4/2025, 2:30 PM
Total Violations: 0
```

**Violations Detected:**
```
⚠ Constraint Violations Detected
Last validated: 11/4/2025, 2:30 PM
Total Violations: 8
```

### Statistics Cards

Three cards display violation counts by type:

1. **Foreign Key Violations** - Orphaned records count
2. **NOT NULL Violations** - NULL values in NOT NULL columns
3. **UNIQUE Violations** - Duplicate values in unique columns

### Violations List

Violations are grouped by type in an accordion:

**Each violation shows:**
- Severity indicator (🔴 Critical, 🟡 Warning, 🔵 Info)
- Table and column name
- Detailed description
- Number of affected rows
- Whether it's fixable
- Available fix strategies

## Constraint Types

### Foreign Key Violations

**Description:** Records with foreign keys that reference non-existent parent records (orphaned records).

**Example:**
```sql
-- posts table references users
CREATE TABLE posts (
  id INTEGER PRIMARY KEY,
  user_id INTEGER NOT NULL,
  FOREIGN KEY (user_id) REFERENCES users(id)
);

-- If user_id 5 doesn't exist in users table:
-- Any post with user_id=5 is an orphaned record
```

**Detection Method:**
```sql
PRAGMA foreign_key_check(table_name);
```

**Violation Display:**
```
⚠ Foreign Key Violation
Table: posts
Column: user_id
5 orphaned records reference non-existent users
Fixable: Yes
Strategies: Delete, Set to NULL
```

**Severity Levels:**
- **Critical:** >50 affected rows
- **Warning:** 10-50 affected rows
- **Info:** <10 affected rows

### NOT NULL Violations

**Description:** NULL values found in columns with NOT NULL constraints.

**Example:**
```sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY,
  email TEXT NOT NULL  -- Email must not be NULL
);

-- Violation: Row with email = NULL
```

**Detection Method:**
```sql
-- For each NOT NULL column:
SELECT COUNT(*) 
FROM table_name 
WHERE column_name IS NULL;
```

**Violation Display:**
```
✗ NOT NULL Violation
Table: users
Column: email
1 row has NULL value in NOT NULL column "email"
Fixable: No (Manual fix required)
```

**Severity:** Always **Critical** (data model violation)

**Fix Strategy:** Manual intervention required - you must:
1. Update rows to provide valid values
2. Or drop the NOT NULL constraint if it's too strict

### UNIQUE Violations

**Description:** Duplicate values found in columns with UNIQUE constraints.

**Example:**
```sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY,
  username TEXT UNIQUE  -- Usernames must be unique
);

-- Violation: Multiple rows with username='john'
```

**Detection Method:**
```sql
-- For each UNIQUE constraint:
SELECT column_name, COUNT(*) as cnt 
FROM table_name 
WHERE column_name IS NOT NULL
GROUP BY column_name 
HAVING cnt > 1;
```

**Violation Display:**
```
⚠ UNIQUE Violation
Table: users
Column: username
3 duplicate values found in UNIQUE column "username"
Fixable: No (Manual fix required)
```

**Severity:** Always **Warning** (can be temporarily tolerated)

**Fix Strategy:** Manual intervention required - you must:
1. Delete or update duplicate rows
2. Or drop the UNIQUE constraint if duplicates are acceptable

## Running Validations

### Full Database Scan

**Validates all tables** in the database for all constraint types.

**Steps:**
1. Click **"Run Validation"** button
2. Wait for scan to complete (usually seconds)
3. Review violations by type in the accordion

**Performance:**
- Small databases (<10 tables): 1-2 seconds
- Medium databases (10-50 tables): 2-5 seconds
- Large databases (>50 tables): 5-15 seconds

**What's Checked:**
- All foreign key relationships using `PRAGMA foreign_key_check`
- All NOT NULL columns for NULL values
- All UNIQUE indexes for duplicates

### Automatic Validation

The validator can automatically check for violations before destructive operations:

**Pre-Table Delete:**
- Validates foreign key relationships
- Warns if orphaned records would be created
- Shows inline warning with violation count
- Link to view details in Constraints tab

**Pre-Row Delete:**
- Checks if row is referenced by foreign keys
- Warns if deletion would violate constraints
- Provides "Validate Impact" button for detailed analysis

**Note:** Automatic validation is non-blocking - warnings inform but don't prevent operations (except RESTRICT constraints).

## Fixing Violations

### Selecting Violations to Fix

**Multi-Select:**
1. Click checkboxes next to fixable violations
2. Use "Select All Fixable" button for bulk selection
3. Selected count shown: "Fix Selected (5)"

**Only Foreign Key violations are automatically fixable** - NOT NULL and UNIQUE require manual fixes.

### Fix Strategies

#### Delete Orphaned Records

**When to use:** Most common fix for orphaned records.

**What it does:**
```sql
DELETE FROM table_name 
WHERE foreign_key_column NOT IN (
  SELECT primary_key FROM referenced_table
);
```

**Example:**
```
Before: posts with user_id 5, 7, 9 (users don't exist)
After:  Those posts are permanently deleted
```

**Best for:**
- Cleaning up old data
- Removing invalid references
- Data that has no meaning without the parent record

#### Set Foreign Keys to NULL

**When to use:** Keep records but remove invalid references.

**What it does:**
```sql
UPDATE table_name 
SET foreign_key_column = NULL 
WHERE foreign_key_column NOT IN (
  SELECT primary_key FROM referenced_table
);
```

**Example:**
```
Before: posts with user_id 5 (user doesn't exist)
After:  posts.user_id = NULL (posts remain, but have no author)
```

**Requirements:**
- Column must be nullable (NOT NULL prevents this)
- Column must not be a primary key

**Best for:**
- Optional relationships
- Historical data that should be preserved
- Cases where NULL has meaning (e.g., "unknown author")

**Note:** This strategy is only available if all selected violations have nullable columns.

### Applying Fixes

**Steps:**

1. **Select violations** using checkboxes
2. **Click "Fix Selected (N)"** button
3. **Review Impact Summary**
   ```
   Selected Violations: 5
   Total Rows Affected: 23
   ```
4. **Choose Fix Strategy**
   - Delete Orphaned Records (default)
   - Set Foreign Keys to NULL (if available)
5. **Read the warning**
   ```
   ⚠ This operation will modify your data
   Backup recommended before proceeding. Changes cannot be undone automatically.
   ```
6. **Check confirmation**
   ```
   ☐ I understand this will modify 23 row(s) across 3 table(s).
      I have backed up my data if needed.
   ```
7. **Click "Apply Fixes"**
8. **Wait for completion**
   - Progress bar shows fix application
   - Success/error summary displayed
9. **Validation auto-refreshes** to show updated state

### Explicit User Control

Following the cascade simulator pattern, all fixes require **explicit confirmation**:

✓ **"Apply Fixes" button** - Disabled until confirmation checkbox is checked  
✓ **Confirmation checkbox** - Must be manually checked by user  
✓ **Warning banner** - Clear communication about data modification  
✓ **Impact summary** - Shows exactly what will be affected  
✓ **No silent auto-corrections** - Every fix requires user action  

This ensures you're always in control and aware of changes being made.

## Best Practices

### Before Running Validation

**1. Enable Foreign Keys**
```sql
-- Verify foreign keys are enabled (D1 enables by default)
PRAGMA foreign_keys;
-- Should return: 1
```

**2. Understand Your Schema**
- Review table relationships
- Know which columns are nullable
- Understand cascade behaviors

**3. Backup Critical Data**
```bash
# Export database before fixes
wrangler d1 export <database-name> --remote > backup.sql
```

### Interpreting Results

**Zero Violations:**
```
✓ Database is healthy
✓ All constraints are satisfied
✓ No action needed
```

**Foreign Key Violations Only:**
```
⚠ Orphaned records exist
→ Consider fixing with Delete or Set NULL strategies
→ Review why orphans were created
→ May indicate issues in application logic
```

**NOT NULL Violations:**
```
✗ Critical data model violation
→ Manual fix required immediately
→ Update rows with valid values
→ Or reconsider if NOT NULL is appropriate
```

**UNIQUE Violations:**
```
⚠ Duplicate data exists
→ Manual deduplication needed
→ Identify and merge or delete duplicates
→ Or remove UNIQUE constraint if duplicates are valid
```

### Fixing Strategy Decision Tree

```
Is violation fixable automatically?
├─ NO (NOT NULL or UNIQUE)
│  └─ Manual fix required
│     ├─ NOT NULL: Provide values or drop constraint
│     └─ UNIQUE: Deduplicate or drop constraint
│
└─ YES (Foreign Key)
   └─ Should orphaned data be kept?
      ├─ NO → Use "Delete Orphaned Records"
      │        (Clean removal of invalid data)
      │
      └─ YES → Use "Set Foreign Keys to NULL"
               (Preserve data, remove references)
               ⚠ Only if column is nullable
```

### After Applying Fixes

**1. Verify Results**
- Re-run validation to confirm fixes worked
- Check affected tables manually if needed

**2. Investigate Root Cause**
- Why did orphans appear?
- Application bug?
- Manual data manipulation?
- Missing cascade rules?

**3. Prevent Future Violations**
```sql
-- Add ON DELETE CASCADE to prevent orphans
FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE

-- Or use ON DELETE SET NULL for optional relationships
FOREIGN KEY (author_id) REFERENCES users(id) ON DELETE SET NULL
```

## Real-World Examples

### Example 1: Blog System Cleanup

**Scenario:** Users were deleted manually, leaving orphaned posts and comments.

**Initial Validation:**
```
Foreign Key Violations: 2
- posts: 15 orphaned records (user_id references non-existent users)
- comments: 42 orphaned records (user_id references non-existent users)
```

**Fix Strategy:**
1. Select both violations
2. Choose "Delete Orphaned Records"
3. Apply fixes
4. Result: 57 orphaned rows deleted

**Outcome:** Database cleaned, no orphaned content.

### Example 2: E-commerce Soft Deletes

**Scenario:** Products were soft-deleted (marked inactive) but order_items still reference them.

**Initial Validation:**
```
Foreign Key Violations: 1
- order_items: 8 orphaned records (product_id references deleted products)
```

**Fix Strategy:**
1. Review order history importance
2. Choose "Set Foreign Keys to NULL"
3. Apply fixes
4. Result: order_items preserved, product_id set to NULL

**Outcome:** Order history maintained, invalid references removed.

### Example 3: Import Data Issues

**Scenario:** CSV import created users with NULL emails (NOT NULL constraint).

**Initial Validation:**
```
NOT NULL Violations: 1
- users: 5 rows have NULL value in NOT NULL column "email"
```

**Fix Strategy:**
1. Manual fix required (not automatically fixable)
2. Options:
   a) Update rows: `UPDATE users SET email = 'unknown@example.com' WHERE email IS NULL`
   b) Delete invalid rows: `DELETE FROM users WHERE email IS NULL`
3. Re-run validation to confirm

**Outcome:** Manual intervention resolved data quality issue.

## Troubleshooting

### No Violations Found (But You Know There Are Issues)

**Possible Causes:**
1. Foreign keys not enabled
   ```sql
   PRAGMA foreign_keys = ON;
   ```
2. Constraints not defined in schema
3. Using application-level constraints (not database-enforced)

### Fix Application Failed

**Common Errors:**

**Error: "Cannot delete"**
- Cause: RESTRICT constraint prevents deletion
- Solution: Check cascade rules, may need manual handling

**Error: "Cannot set to NULL"**
- Cause: Column has NOT NULL constraint
- Solution: Use "Delete" strategy instead, or make column nullable

**Error: "Lock timeout"**
- Cause: Table is being accessed by another operation
- Solution: Wait and retry, or close other connections

### Performance Issues

**Large Database Validation Slow:**
- Normal for databases with many tables/rows
- Consider validating specific tables only (use API directly)
- Run during off-peak hours for production databases

**Fix Application Timeout:**
- Fixing thousands of violations may take time
- Break into smaller batches if possible
- Monitor progress indicator

## API Access

### Validate Full Database

```http
POST /api/constraints/:dbId/validate
```

**Response:**
```json
{
  "result": {
    "database": "my-database",
    "timestamp": "2025-11-04T19:30:00.000Z",
    "totalViolations": 3,
    "violationsByType": {
      "foreign_key": 2,
      "not_null": 1,
      "unique": 0
    },
    "violations": [
      {
        "id": "fk-posts-user_id-0",
        "type": "foreign_key",
        "severity": "warning",
        "table": "posts",
        "column": "user_id",
        "affectedRows": 5,
        "details": "5 orphaned records reference non-existent users",
        "fixable": true,
        "fixStrategies": ["delete", "set_null"],
        "metadata": {
          "parentTable": "users",
          "parentColumn": "id",
          "fkId": 0
        }
      }
    ],
    "isHealthy": false
  },
  "success": true
}
```

### Validate Specific Table

```http
POST /api/constraints/:dbId/validate-table
Content-Type: application/json

{
  "tableName": "posts"
}
```

### Apply Fixes

```http
POST /api/constraints/:dbId/fix
Content-Type: application/json

{
  "violations": ["fk-posts-user_id-0", "fk-comments-post_id-0"],
  "fixStrategy": "delete"
}
```

**Response:**
```json
{
  "result": [
    {
      "violationId": "fk-posts-user_id-0",
      "success": true,
      "rowsAffected": 5
    },
    {
      "violationId": "fk-comments-post_id-0",
      "success": true,
      "rowsAffected": 12
    }
  ],
  "success": true
}
```

See **[[API Reference]]** for complete documentation.

## Limitations

### Constraint Types

**Currently Validated:**
- ✓ Foreign Key constraints
- ✓ NOT NULL constraints
- ✓ UNIQUE constraints

**Not Yet Validated:**
- ✗ CHECK constraints (planned)
- ✗ Trigger-based constraints
- ✗ Application-level constraints

### SQLite Specifics

**D1 Limitations:**
- Uses `PRAGMA foreign_key_check` (may not catch all issues)
- No deferred constraints support
- Limited multi-column UNIQUE detection

### Automatic Fixes

**Only Foreign Key violations are automatically fixable.**

NOT NULL and UNIQUE violations require manual intervention because:
- NOT NULL: Requires knowledge of valid values
- UNIQUE: Requires business logic to deduplicate

### Scale Considerations

**Large Databases:**
- Validation may take 10+ seconds for very large databases
- Fix application is sequential (may be slow for thousands of violations)
- Consider targeted validation for specific tables

## Security Considerations

### Permissions

Constraint validation and fixes require:
- D1 database access permissions
- Execute permission for DROP/UPDATE operations
- Cloudflare API token with D1 Edit access

### Audit Trail

**Operations are logged:**
- Validation runs (timestamp, user, results)
- Fix applications (before/after state, affected rows)
- Errors and failures

**Review logs in:**
- Browser console (client-side)
- Worker logs (server-side)
- D1 query history (if enabled)

### Data Loss Prevention

**Built-in safeguards:**
- Explicit confirmation required for all fixes
- Warning banners before destructive operations
- Impact summary showing affected rows
- No automatic or silent fixes
- Backup reminder in UI

## Next Steps

- **[[Foreign Key Dependencies]]** - Understand relationships before deletion
- **[[Foreign Key Visualizer]]** - Visual constraint management
- **[[Cascade Impact Simulator]]** - Preview deletion cascades
- **[[Table Operations]]** - Delete and modify tables safely
- **[[Database Management]]** - Overall database operations

---

**Need Help?** See [[Troubleshooting]] or [open an issue](https://github.com/neverinfamous/d1-manager/issues).

