# Query Console

Complete guide to the SQL Query Console in D1 Database Manager.

## Overview

The Query Console is a powerful SQL editor for executing queries against D1 databases.

**Features:**
- 📝 SQL editor with syntax highlighting
- ⚡ Execute queries with keyboard shortcuts
- 📊 Formatted result display
- 📈 Execution metrics (time, rows affected)
- 💾 Save and load queries
- 📜 Query history tracking
- 📤 Export results to CSV
- ⚠️ Validation and safety checks

## Opening the Query Console

### From Database Card

Click the **"Query"** button on any database card.

### From Table View

Click **"Query Console"** in the navigation when viewing a database.

## Editor Interface

```
┌─────────────────────────────────────────────────────┐
│ Query Console - my-database                         │
├─────────────────────────────────────────────────────┤
│                                                     │
│ 1  SELECT * FROM users                              │
│ 2  WHERE created_at > date('now', '-7 days')        │
│ 3  ORDER BY created_at DESC;                        │
│                                                     │
│ [Execute] [Save Query] [Load] [History] [Export]   │
│ □ Skip validation                                   │
└─────────────────────────────────────────────────────┘
```

## Writing Queries

### Basic SELECT

```sql
SELECT * FROM users;
```

### SELECT with WHERE

```sql
SELECT id, name, email
FROM users
WHERE created_at > date('now', '-30 days');
```

### JOIN Queries

```sql
SELECT 
  u.name,
  p.title,
  p.created_at
FROM users u
INNER JOIN posts p ON u.id = p.user_id
ORDER BY p.created_at DESC
LIMIT 10;
```

### Aggregate Functions

```sql
SELECT 
  status,
  COUNT(*) as count,
  AVG(total) as avg_total,
  SUM(total) as sum_total
FROM orders
GROUP BY status;
```

### Subqueries

```sql
SELECT name, email
FROM users
WHERE id IN (
  SELECT DISTINCT user_id 
  FROM orders 
  WHERE total > 100
);
```

## Executing Queries

### Method 1: Keyboard Shortcut (Recommended)

Press **Ctrl+Enter** (Windows/Linux) or **Cmd+Enter** (Mac)

### Method 2: Execute Button

Click the **"Execute"** button

## Query Results

### Table Display

Results appear in a formatted table:

```
┌──────┬──────────┬──────────────────┬─────────────┐
│ id   │ name     │ email            │ created_at  │
├──────┼──────────┼──────────────────┼─────────────┤
│ 1    │ Alice    │ alice@email.com  │ 2024-11-01  │
│ 2    │ Bob      │ bob@email.com    │ 2024-11-02  │
│ 3    │ Charlie  │ charlie@email.com│ 2024-11-03  │
└──────┴──────────┴──────────────────┴─────────────┘

✓ Query executed successfully
⏱ Duration: 15ms
📊 3 rows returned
```

### Execution Metrics

After each query:

- **Duration** - Query execution time in milliseconds
- **Rows Returned** - Number of rows in result set (SELECT)
- **Rows Affected** - Number of rows modified (INSERT/UPDATE/DELETE)
- **Changes** - Total database changes
- **Last Row ID** - Last inserted ROWID (INSERT)

### Error Display

If a query fails:

```
❌ Query failed: near "SELEC": syntax error

⏱ Duration: 2ms
```

Common errors:
- Syntax errors
- Table/column not found
- Type mismatches
- Constraint violations

## Query Types

### SELECT Queries

Read data from tables:

```sql
-- All columns
SELECT * FROM users;

-- Specific columns
SELECT name, email FROM users;

-- With conditions
SELECT * FROM users WHERE id = 1;

-- With sorting
SELECT * FROM users ORDER BY name ASC;

-- With limit
SELECT * FROM users LIMIT 10;

-- With offset (pagination)
SELECT * FROM users LIMIT 10 OFFSET 20;
```

### INSERT Queries

Add new data:

```sql
-- Single row
INSERT INTO users (name, email) 
VALUES ('Alice', 'alice@example.com');

-- Multiple rows
INSERT INTO users (name, email) VALUES
  ('Bob', 'bob@example.com'),
  ('Charlie', 'charlie@example.com');

-- From another table
INSERT INTO users_backup 
SELECT * FROM users WHERE created_at < date('now', '-1 year');
```

### UPDATE Queries

Modify existing data:

```sql
-- Update single row
UPDATE users 
SET email = 'newemail@example.com'
WHERE id = 1;

-- Update multiple rows
UPDATE users 
SET status = 'active'
WHERE created_at > date('now', '-30 days');

-- Update with calculation
UPDATE products 
SET price = price * 1.10
WHERE category = 'electronics';
```

### DELETE Queries

Remove data:

```sql
-- Delete specific rows
DELETE FROM users 
WHERE id = 1;

-- Delete with condition
DELETE FROM sessions 
WHERE expires_at < datetime('now');

-- Delete all (use with caution!)
DELETE FROM temp_data;
```

**⚠️ Warning:** DELETE is permanent. Always backup first!

### CREATE Queries

Create new database objects:

```sql
-- Create table
CREATE TABLE products (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL,
  price REAL DEFAULT 0.0,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Create index
CREATE INDEX idx_products_name ON products(name);

-- Create unique index
CREATE UNIQUE INDEX idx_users_email ON users(email);

-- Create view
CREATE VIEW active_users AS
SELECT * FROM users WHERE status = 'active';
```

### DROP Queries

Delete database objects:

```sql
-- Drop table
DROP TABLE temp_data;

-- Drop table if exists (safe)
DROP TABLE IF EXISTS temp_data;

-- Drop index
DROP INDEX idx_old_index;

-- Drop view
DROP VIEW old_view;
```

**⚠️ Warning:** DROP is permanent and cannot be undone!

### ALTER Queries

Modify table structure:

```sql
-- Add column
ALTER TABLE users ADD COLUMN phone TEXT;

-- Rename column
ALTER TABLE users RENAME COLUMN name TO full_name;

-- Drop column
ALTER TABLE users DROP COLUMN old_column;

-- Rename table
ALTER TABLE old_name RENAME TO new_name;
```

## Safety Features

### Query Validation

D1 Manager validates queries before execution:

- **Destructive Operations** - DROP, DELETE, TRUNCATE
- **Confirmation Required** - For operations that modify data
- **System Tables** - Protection against modifying sqlite_* tables

### Skip Validation

For advanced users, check **"Skip validation"** to bypass warnings:

```
□ Skip validation (bypass safety checks)
```

Use with caution! Only skip validation if you understand the consequences.

### Protected Tables

These tables cannot be modified via Query Console:

- `sqlite_master` - System catalog
- `sqlite_sequence` - Auto-increment tracking
- Any table in `d1-manager-metadata` database

## Saved Queries

### Save a Query

1. Write your query
2. Click **"Save Query"**
3. Enter query details:
   - **Name** - Descriptive name (required)
   - **Description** - Optional notes
4. Click **"Save"**

**Example:**

```
Name: Active Users Report
Description: Get all users active in last 30 days
Query:
  SELECT name, email, last_login
  FROM users
  WHERE last_login > date('now', '-30 days')
  ORDER BY last_login DESC;
```

### Load a Saved Query

1. Click **"Load"** button
2. Browse saved queries
3. Click on a query to load it
4. Edit if needed
5. Execute

### Saved Query List

```
┌─────────────────────────────────────────┐
│ Saved Queries                           │
├─────────────────────────────────────────┤
│ • Active Users Report                   │
│   Last 30 days of active users          │
│                                         │
│ • Monthly Sales Summary                 │
│   Aggregate sales by month              │
│                                         │
│ • Top Products                          │
│   Best selling products                 │
└─────────────────────────────────────────┘
```

### Edit Saved Queries

1. Load the query
2. Modify as needed
3. Click **"Save Query"**
4. Use same name to update

### Delete Saved Queries

1. Open saved queries list
2. Click delete icon (🗑️) next to query
3. Confirm deletion

## Query History

All executed queries are automatically tracked.

### View History

Click **"History"** to see recent queries:

```
┌─────────────────────────────────────────────────────┐
│ Query History                                       │
├─────────────────────────────────────────────────────┤
│ 🕐 2024-11-03 10:30 AM                              │
│ SELECT * FROM users WHERE id = 1;                   │
│ ✓ Success • 15ms • 1 row                            │
│ [Copy] [Rerun]                                      │
├─────────────────────────────────────────────────────┤
│ 🕐 2024-11-03 10:25 AM                              │
│ UPDATE users SET email = 'new@example.com' ...      │
│ ✓ Success • 23ms • 1 row affected                   │
│ [Copy] [Rerun]                                      │
├─────────────────────────────────────────────────────┤
│ 🕐 2024-11-03 10:20 AM                              │
│ SELECT COUNT(*) FROM posts;                         │
│ ❌ Failed • syntax error                            │
│ [Copy] [Rerun]                                      │
└─────────────────────────────────────────────────────┘
```

**History Details:**
- **Timestamp** - When query was executed
- **Query** - SQL statement
- **Status** - Success or error
- **Metrics** - Duration and row count
- **Actions** - Copy to editor or rerun

### Rerun from History

1. Click **"Rerun"** on any history entry
2. Query loads in editor
3. Press Execute to run again

### Clear History

History is stored per-database and persists across sessions.

## Export Results

Export query results to CSV format.

### Export Single Query

1. Execute a SELECT query
2. Click **"Export"** button
3. Choose CSV format
4. File downloads as `query-results.csv`

**CSV Format:**

```csv
id,name,email,created_at
1,Alice,alice@email.com,2024-11-01
2,Bob,bob@email.com,2024-11-02
```

### Large Result Sets

For large results:
- Results are paginated in UI
- Export includes all rows (not just visible page)
- Consider adding LIMIT clause for very large tables

## Advanced Features

### Multiple Statements

Execute multiple statements separated by semicolons:

```sql
-- Multiple statements in one execution
CREATE TABLE temp_data (id INTEGER, value TEXT);
INSERT INTO temp_data VALUES (1, 'test');
SELECT * FROM temp_data;
DROP TABLE temp_data;
```

**Note:** Results shown for last statement only.

### Transactions

Use transactions for atomic operations:

```sql
BEGIN TRANSACTION;

UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;

COMMIT;
-- Or ROLLBACK; to undo changes
```

### PRAGMA Statements

Query database configuration:

```sql
-- List all tables and indexes
PRAGMA table_list;

-- Get table info
PRAGMA table_info(users);

-- Get foreign keys
PRAGMA foreign_key_list(users);

-- Check database integrity
PRAGMA integrity_check;

-- Get database statistics
PRAGMA optimize;
```

### Common Table Expressions (CTE)

Use WITH for complex queries:

```sql
WITH recent_users AS (
  SELECT * FROM users 
  WHERE created_at > date('now', '-7 days')
)
SELECT 
  r.name,
  COUNT(p.id) as post_count
FROM recent_users r
LEFT JOIN posts p ON r.id = p.user_id
GROUP BY r.id, r.name;
```

### Window Functions

Perform calculations across rows:

```sql
SELECT 
  name,
  score,
  RANK() OVER (ORDER BY score DESC) as rank,
  AVG(score) OVER () as avg_score
FROM players
ORDER BY rank;
```

## Best Practices

### 1. Always Use WHERE with DELETE/UPDATE

```sql
-- Bad: Affects all rows
DELETE FROM users;

-- Good: Specific condition
DELETE FROM users WHERE status = 'inactive';
```

### 2. Test SELECT Before DELETE/UPDATE

```sql
-- First, preview what will be affected
SELECT * FROM users WHERE status = 'inactive';

-- Then execute the modification
DELETE FROM users WHERE status = 'inactive';
```

### 3. Use LIMIT for Exploration

```sql
-- Explore data with LIMIT
SELECT * FROM large_table LIMIT 10;

-- Not: SELECT * FROM large_table;
```

### 4. Use Indexes for Performance

```sql
-- Check query plan
EXPLAIN QUERY PLAN 
SELECT * FROM users WHERE email = 'test@example.com';

-- Create index if needed
CREATE INDEX idx_users_email ON users(email);
```

### 5. Save Complex Queries

Don't rewrite complex queries - save them for reuse!

### 6. Use Transactions for Multi-Step Operations

```sql
BEGIN TRANSACTION;
-- Multiple operations
COMMIT;
```

## Troubleshooting

### "Syntax error near..."

**Cause:** Invalid SQL syntax

**Solution:**
- Check for typos
- Verify table/column names exist
- Check SQLite documentation for correct syntax

### "No such table"

**Cause:** Table doesn't exist in database

**Solution:**
```sql
-- List all tables
SELECT name FROM sqlite_master WHERE type='table';
```

### "No such column"

**Cause:** Column doesn't exist in table

**Solution:**
```sql
-- Check table schema
PRAGMA table_info(table_name);
```

### "Query execution timeout"

**Cause:** Query taking too long

**Solution:**
- Add LIMIT clause
- Create indexes on filtered columns
- Optimize query with EXPLAIN QUERY PLAN

### "Permission denied"

**Cause:** Trying to modify protected tables

**Solution:**
- Don't modify system tables (sqlite_*)
- Don't modify metadata database tables

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+Enter` / `Cmd+Enter` | Execute query |
| `Ctrl+S` / `Cmd+S` | Save query |
| `Ctrl+L` / `Cmd+L` | Load saved query |
| `Esc` | Close dialogs |

## API Endpoints

### Execute Query

```http
POST /api/query/:dbId/execute
Content-Type: application/json

{
  "query": "SELECT * FROM users LIMIT 10;",
  "skipValidation": false
}
```

Response:
```json
{
  "results": [
    {"id": 1, "name": "Alice", "email": "alice@example.com"}
  ],
  "meta": {
    "duration": 15,
    "rows_read": 1,
    "rows_written": 0
  },
  "success": true
}
```

### Execute Batch

```http
POST /api/query/:dbId/batch
Content-Type: application/json

{
  "queries": [
    "INSERT INTO users (name) VALUES ('Alice');",
    "INSERT INTO users (name) VALUES ('Bob');"
  ]
}
```

### Get Query History

```http
GET /api/query/:dbId/history
```

## Examples

### Create and Populate Table

```sql
-- Create table
CREATE TABLE employees (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  first_name TEXT NOT NULL,
  last_name TEXT NOT NULL,
  department TEXT,
  salary REAL,
  hire_date DATE DEFAULT CURRENT_DATE
);

-- Add index
CREATE INDEX idx_employees_dept ON employees(department);

-- Insert data
INSERT INTO employees (first_name, last_name, department, salary) VALUES
  ('John', 'Doe', 'Engineering', 95000),
  ('Jane', 'Smith', 'Marketing', 85000),
  ('Bob', 'Johnson', 'Engineering', 105000);

-- Query data
SELECT * FROM employees WHERE department = 'Engineering';
```

### Data Analysis

```sql
-- Department statistics
SELECT 
  department,
  COUNT(*) as employee_count,
  AVG(salary) as avg_salary,
  MIN(salary) as min_salary,
  MAX(salary) as max_salary
FROM employees
GROUP BY department
ORDER BY avg_salary DESC;
```

### Data Cleanup

```sql
-- Find duplicates
SELECT email, COUNT(*) as count
FROM users
GROUP BY email
HAVING count > 1;

-- Remove duplicates (keep first)
DELETE FROM users
WHERE rowid NOT IN (
  SELECT MIN(rowid)
  FROM users
  GROUP BY email
);
```

## Next Steps

- **[[Schema Designer]]** - Visual table creation
- **[[Table Operations]]** - Manage tables
- **[[Row Level Filtering]]** - Advanced data filtering
- **[[API Reference]]** - Complete API documentation

---

**Need Help?** See [[Troubleshooting]] or [open an issue](https://github.com/neverinfamous/d1-manager/issues).

