# Row Level Filtering

Type-aware filtering with SQL WHERE clauses for precise data browsing.

## Overview

D1 Manager provides **filtering at every level**:

| Level | Location | Features |
|-------|----------|----------|
| **Databases** | Database list page | Search by name, instant results |
| **Tables** | Table list view | Search by name, partial matching |
| **Rows** | Table data view | Type-aware operators, SQL WHERE clauses |

This page covers **row-level filtering** - the most powerful filtering capability. For database and table search, see [[Database Management]] and [[Table Operations]].

Row-level filtering allows you to search and filter table data using type-aware operators that generate SQL WHERE clauses on the backend. This provides:

- **Precise Filtering** - Find exactly what you need
- **Type-Aware Operators** - Different operators for TEXT, INTEGER, REAL
- **URL Persistence** - Filters saved in URL for sharing
- **Server-Side Processing** - Efficient filtering in D1
- **SQL Injection Protection** - Safe parameterized queries

## Accessing Filters

When viewing table data:

1. Navigate to a database
2. Click **"Browse"** on any table
3. Filter bar appears above the table
4. One filter input per column

```
┌────────────────────────────────────────────┐
│ Filters                            [Clear] │
├────────────────────────────────────────────┤
│ id: [▼ equals    ] [      ]               │
│ name: [▼ contains  ] [      ]             │
│ email: [▼ contains  ] [gmail  ]  (active) │
│ created_at: [▼ >=     ] [      ]           │
└────────────────────────────────────────────┘
```

## Filter Interface

### Filter Input Components

Each column has:
1. **Operator dropdown** - Select comparison type
2. **Value input** - Enter filter value
3. **Active indicator** - Shows when filter is applied

### Active Filter Indicators

**Badge Count:**
```
🔍 3 filters active
```

**Highlighted Inputs:**
- Active filters have blue border
- Cleared filters return to normal

**Table Label:**
```
Table: users (filtered)
```

## Filter Types by Column Type

### TEXT Column Filters

Available operators for TEXT columns:

| Operator | Description | Example | SQL Generated |
|----------|-------------|---------|---------------|
| **contains** | Value appears anywhere | `gmail` | `WHERE email LIKE '%gmail%'` |
| **equals** | Exact match | `alice@example.com` | `WHERE email = 'alice@example.com'` |
| **not equals** | Not exact match | `test` | `WHERE email != 'test'` |
| **starts with** | Begins with value | `admin` | `WHERE email LIKE 'admin%'` |
| **ends with** | Ends with value | `.com` | `WHERE email LIKE '%.com'` |
| **is null** | Column is NULL | (no value) | `WHERE email IS NULL` |
| **is not null** | Column is not NULL | (no value) | `WHERE email IS NOT NULL` |

**Examples:**

Find emails containing "gmail":
```
Operator: contains
Value: gmail
Result: alice@gmail.com, bob.gmail.user@example.com
```

Find names starting with "A":
```
Operator: starts with
Value: A
Result: Alice, Adam, Amanda
```

Find emails ending with ".org":
```
Operator: ends with
Value: .org
Result: user@example.org, admin@nonprofit.org
```

### INTEGER/REAL Column Filters

Available operators for numeric columns:

| Operator | Symbol | Description | Example | SQL Generated |
|----------|--------|-------------|---------|---------------|
| **equals** | = | Exact match | `42` | `WHERE age = 42` |
| **not equals** | ≠ | Not equal | `0` | `WHERE age != 0` |
| **greater than** | > | Strictly greater | `18` | `WHERE age > 18` |
| **greater or equal** | ≥ | Greater or equal | `21` | `WHERE age >= 21` |
| **less than** | < | Strictly less | `65` | `WHERE age < 65` |
| **less or equal** | ≤ | Less or equal | `100` | `WHERE age <= 100` |
| **is null** | NULL | Column is NULL | (no value) | `WHERE age IS NULL` |
| **is not null** | NOT NULL | Not NULL | (no value) | `WHERE age IS NOT NULL` |

**Examples:**

Find users older than 18:
```
Operator: >
Value: 18
Result: All rows where age > 18
```

Find prices between $10 and $50:
```
Filter 1: price >= 10
Filter 2: price <= 50
Result: All rows where price between 10 and 50
```

Find zero-stock products:
```
Operator: equals
Value: 0
Result: All rows where stock = 0
```

### NULL Filters

Special operators for NULL values:

**is null:**
- No value input needed
- Finds rows where column is NULL
- Useful for finding missing data

**is not null:**
- No value input needed
- Finds rows where column has any value
- Useful for finding complete records

**Example:**

Find users without profile pictures:
```
Column: avatar_url
Operator: is null
Result: All users where avatar_url IS NULL
```

### BETWEEN Operator

Range queries for numeric and date columns:

|| Operator | Description | Input Fields | Example | SQL Generated |
||----------|-------------|--------------|---------|---------------|
|| **between** | Value within range (inclusive) | Min and Max | `10` to `50` | `WHERE age BETWEEN 10 AND 50` |
|| **not between** | Value outside range | Min and Max | `0` to `18` | `WHERE age NOT BETWEEN 0 AND 18` |

**Examples:**

Find adults:
```
Column: age
Operator: between
Min: 18
Max: 65
Result: WHERE age BETWEEN 18 AND 65
```

Find products in price range:
```
Column: price
Operator: between
Min: 10.00
Max: 100.00
Result: WHERE price BETWEEN 10.00 AND 100.00
```

Find dates in current month:
```
Column: created_at
Operator: between
Min: 2024-11-01
Max: 2024-11-30
Result: WHERE created_at BETWEEN '2024-11-01' AND '2024-11-30'
```

**Benefits:**
- More efficient than two separate filters (`>= AND <=`)
- Clearer intent for range queries
- Works with numeric, date, and text columns

### IN Operator

Filter by multiple specific values:

|| Operator | Description | Input Format | Example | SQL Generated |
||----------|-------------|--------------|---------|---------------|
|| **in** | Value matches any in list | Comma-separated | `active, pending, review` | `WHERE status IN ('active', 'pending', 'review')` |
|| **not in** | Value doesn't match any in list | Comma-separated | `deleted, archived` | `WHERE status NOT IN ('deleted', 'archived')` |

**Examples:**

Find multiple user IDs:
```
Column: id
Operator: in
Values: 1, 5, 10, 25, 100
Result: WHERE id IN (1, 5, 10, 25, 100)
```

Find specific statuses:
```
Column: status
Operator: in
Values: active, pending, review
Result: WHERE status IN ('active', 'pending', 'review')
```

Exclude test users:
```
Column: email
Operator: not in
Values: test@example.com, admin@example.com
Result: WHERE email NOT IN ('test@example.com', 'admin@example.com')
```

**Input Format:**
- Comma-separated values: `value1, value2, value3`
- Automatic trimming of whitespace
- Numeric detection for numeric columns
- Limit: 100 values maximum (for performance)
- Counter shows: `5/100` values entered

**Benefits:**
- Cleaner than multiple OR conditions
- Efficient for filtering by specific sets
- Works with any column type

## Using Multiple Filters

Filters combine with **AND** logic:

**Example 1: Find Gmail users named Alice**
```
name: contains "Alice"
email: contains "gmail"

SQL: WHERE name LIKE '%Alice%' AND email LIKE '%gmail%'
```

**Example 2: Find adult users in age range**
```
age: >= 18
age: <= 65

SQL: WHERE age >= 18 AND age <= 65
```

**Example 3: Find active, verified accounts**
```
is_active: equals 1
is_verified: equals 1
email: is not null

SQL: WHERE is_active = 1 AND is_verified = 1 AND email IS NOT NULL
```

## URL Persistence

Filters are automatically saved in the URL:

**Example URL:**
```
/table/users?filter_email=contains&filterValue_email=gmail&filter_age=gt&filterValue_age=18
```

**Benefits:**
- **Bookmarkable** - Save filtered views
- **Shareable** - Send links to colleagues
- **Browser History** - Navigate back to filtered views
- **Persistent** - Filters remain on page reload

**URL Parameters:**
- `filter_<column>` - Operator type
- `filterValue_<column>` - Filter value

## Filter Workflow

### 1. Apply Filter

**Steps:**
1. Select operator from dropdown
2. Enter value in input field
3. Filter applies automatically
4. Table updates with filtered results
5. URL updates with filter parameters

**No "Apply" button needed** - filters apply as you type.

### 2. Modify Filter

**Steps:**
1. Change operator or value
2. Table updates immediately
3. URL updates automatically

### 3. Clear Single Filter

**Steps:**
1. Clear the value input
2. Or select default operator
3. Filter removes automatically

### 4. Clear All Filters

**Steps:**
1. Click **"Clear All Filters"** button
2. All filters reset
3. Full table data loads
4. URL parameters cleared

## Advanced Filtering Techniques

### Range Queries

Use two filters on the same column:

**Age Range (18-65):**
```
age: >= 18
age: <= 65
```

**Date Range:**
```
created_at: >= 2024-01-01
created_at: < 2025-01-01
```

**Price Range ($10-$50):**
```
price: >= 10.00
price: <= 50.00
```

### Exclusion Filters

Find everything except a value:

**Exclude specific email:**
```
email: not equals "test@example.com"
```

**Exclude NULL values:**
```
email: is not null
```

### Pattern Matching

Use TEXT operators for flexible matching:

**Find all .edu emails:**
```
email: ends with ".edu"
```

**Find admin accounts:**
```
username: starts with "admin"
```

**Find temporary data:**
```
name: contains "temp"
```

### Combining Filters

**Active Gmail users:**
```
email: contains "gmail"
is_active: equals 1
```

**Recent high-value orders:**
```
created_at: >= 2024-11-01
total: >= 100.00
status: equals "completed"
```

**Incomplete profiles:**
```
first_name: is null
OR
last_name: is null
```

*Note: OR logic requires Query Console*

## Performance Considerations

### Indexed Columns

Filters on indexed columns are **fast**:

```sql
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_posts_created ON posts(created_at);
```

Queries like:
```sql
WHERE email = 'alice@example.com'  -- Fast (indexed)
WHERE created_at > '2024-01-01'     -- Fast (indexed)
```

### Non-Indexed Columns

Filters on non-indexed columns may be **slower**:

```sql
WHERE description LIKE '%keyword%'  -- Slow (full table scan)
```

**Tip:** Add indexes for frequently filtered columns.

### LIKE with Leading Wildcard

Pattern: `LIKE '%value%'` or `LIKE '%value'`

- Cannot use indexes efficiently
- Requires full table scan
- Slower on large tables

**Optimization:**
- Use `starts with` when possible (uses indexes)
- Consider full-text search (FTS5) for text search
- Limit result sets with other filters first

### Combining Many Filters

Multiple filters are efficient:

```sql
WHERE age >= 18 
  AND email LIKE '%gmail%' 
  AND is_active = 1
```

SQLite optimizes multi-condition queries automatically.

## Security

### SQL Injection Protection

All filters use **parameterized queries**:

**Safe Input:**
```typescript
// User input: robert'; DROP TABLE users; --
const query = db.prepare('SELECT * FROM users WHERE name = ?')
  .bind("robert'; DROP TABLE users; --")
```

**Result:** Input treated as literal string, not SQL.

### Input Escaping

Special characters are escaped:
- Single quotes: `'` → `''`
- Backslashes: `\` → `\\`
- Wildcards: `%`, `_` → literal in equals

### No Raw SQL

Users cannot inject raw SQL through filter interface.

For raw SQL, use **[[Query Console]]** with skip validation.

## OR Logic Support

Filters can be combined with **AND** or **OR** operators:

### AND Logic (Default)

All conditions must be true:

```
email: contains "gmail"  [AND]
name: contains "alice"   [AND]
age: > 18

SQL: WHERE email LIKE '%gmail%' AND name LIKE '%alice%' AND age > 18
```

### OR Logic

Any condition can be true:

```
email: contains "gmail"  [OR]
email: contains "yahoo"  [AND]
age: > 18

SQL: WHERE (email LIKE '%gmail%' OR email LIKE '%yahoo%') AND age > 18
```

### Using the Logic Toggle

1. Apply a filter to any column
2. Click **AND** or **OR** toggle buttons above the column name
3. The operator applies between this filter and the next one
4. Filters with OR are grouped in parentheses in SQL
5. Default is AND when no operator is selected

**Example Grouping:**
```
status: equals "active"    [OR]
status: equals "pending"   [AND]
priority: > 5

Generates: WHERE (status = 'active' OR status = 'pending') AND priority > 5
```

## Filter Presets

Quick-apply common filter patterns with built-in and custom presets.

### Built-In Presets

**Empty Values:**
- Shows rows with NULL values in any column
- Uses OR logic across first 5 columns
- Useful for finding incomplete records

**Non-Empty Values:**
- Shows rows with all columns filled
- Uses AND logic to require all values
- Useful for finding complete records

**Date-Based Presets:**
- **Last 7 Days** - Rows from past week
- **Last 30 Days** - Rows from past month
- **This Month** - Rows from current month start
- **This Year** - Rows from current year start
- Automatically detects DATE/TIME columns

**Numeric Range Presets:**
- **Range 0-100** - Values between 0 and 100
- **Positive Values** - Values greater than 0
- Automatically detects numeric columns

### Custom Presets

**Saving a Preset:**
1. Apply your desired filters
2. Click **"Save Preset"** button
3. Enter preset name (e.g., "Active Gmail Users")
4. Enter description (optional)
5. Click **Save**

**Applying a Preset:**
1. Click **"Apply preset..."** dropdown
2. Select from built-in or custom presets
3. Filters instantly applied to table

**Managing Custom Presets:**
- Stored in browser localStorage
- Per-user, per-browser
- Delete icon next to each custom preset
- Survives page reloads
- Not shared across browsers/devices

**Example Custom Preset:**
```
Name: High Priority Active Tasks
Description: Tasks that need immediate attention
Filters:
  - status: equals "active"
  - priority: >= 8
  - due_date: <= today
```

### Complex Expressions

Cannot filter by:
- Calculated columns
- Aggregate functions
- Subqueries
- Joins

**Workaround:** Use Query Console for complex queries.

### ~~Single Value Per Filter~~ ✅ Now Supported

Use the **IN** operator for multiple values:

```
✅ email: in "alice@example.com, bob@example.com, charlie@example.com"
```

Generates:
```sql
SELECT * FROM users 
WHERE email IN ('alice@example.com', 'bob@example.com', 'charlie@example.com');
```

**Limit:** 100 values maximum per IN filter

### Case Sensitivity

TEXT filters are **case-insensitive** by default in SQLite:

```
contains "alice" matches "Alice", "ALICE", "aLiCe"
```

For case-sensitive: Use Query Console with GLOB:
```sql
SELECT * FROM users WHERE name GLOB 'Alice';
```

## Troubleshooting

### Filter Not Working

**Cause:** Value input empty or operator not selected.

**Solution:**
1. Ensure value is entered
2. Check correct operator selected
3. Try clearing and re-entering

### No Results Found

**Cause:** Filters too restrictive.

**Solution:**
1. Clear some filters
2. Check for typos in values
3. Try broader operators (contains vs equals)
4. Verify data exists: `is not null`

### URL Too Long

**Cause:** Too many filters creates long URL.

**Solution:**
- URLs work up to ~2000 characters
- Browser handles automatically
- Clear unused filters
- Use Query Console for complex filtering

### Slow Performance

**Cause:** Filtering large table without indexes.

**Solution:**
1. Add indexes on filtered columns:
```sql
CREATE INDEX idx_users_email ON users(email);
```

2. Reduce result set with additional filters
3. Use pagination (automatic)
4. Optimize query in Query Console

### Special Characters

**Issue:** Filtering for values with special characters.

**Solution:**
- Special characters automatically escaped
- Wildcards `%` `_` work in LIKE operators
- For literal `%` or `_`, use equals operator

## API Details

### Backend Implementation

Filters generate SQL WHERE clauses:

**Request:**
```
GET /api/tables/:dbId/data/:tableName
  ?filter_email=contains
  &filterValue_email=gmail
  &filter_age=gt
  &filterValue_age=18
```

**Generated SQL:**
```sql
SELECT * FROM users 
WHERE email LIKE '%gmail%' 
  AND age > 18 
LIMIT 50 OFFSET 0;
```

### Filter Parameter Format

**Pattern:**
- `filter_<columnName>` - Operator type
- `filterValue_<columnName>` - Filter value

**Operator Values:**
- `contains`, `equals`, `notEquals`
- `startsWith`, `endsWith`
- `gt`, `gte`, `lt`, `lte`
- `isNull`, `isNotNull`

## Examples

### E-commerce Examples

**Find out-of-stock products:**
```
stock_quantity: equals 0
```

**Find expensive products:**
```
price: > 100.00
```

**Find active products in electronics:**
```
category: equals "electronics"
is_active: equals 1
```

**Find discounted products:**
```
discount_percent: > 0
price: > 10.00
```

### User Management Examples

**Find unverified users:**
```
is_verified: equals 0
```

**Find recently registered users:**
```
created_at: >= 2024-11-01
```

**Find admin users:**
```
role: equals "admin"
is_active: equals 1
```

**Find users without profiles:**
```
profile_id: is null
```

### Content Examples

**Find draft posts:**
```
status: equals "draft"
```

**Find published posts by author:**
```
status: equals "published"
author_id: equals 42
```

**Find posts needing review:**
```
status: equals "pending"
published_at: is null
```

### Logging Examples

**Find errors in logs:**
```
level: equals "error"
```

**Find recent activity:**
```
timestamp: >= 2024-11-03
```

**Find user-specific logs:**
```
user_id: equals 123
action: contains "login"
```

## Best Practices

### Use Appropriate Operators

**For exact matches:**
- Use `equals` for precise filtering
- Faster than `contains`

**For fuzzy matching:**
- Use `contains` for flexible search
- Use `starts with` for prefix matching

**For ranges:**
- Use `>=` and `<=` for inclusive ranges
- Use `>` and `<` for exclusive ranges

### Start Broad, Then Narrow

1. Apply one filter first
2. Check results
3. Add more filters to narrow
4. Avoid over-filtering from the start

### Bookmark Common Filters

Save URLs for frequently used filters:
- Active users
- Recent orders
- Pending approvals
- Error logs

### Combine with Search

1. Use database/table search to find data
2. Use filters to narrow results
3. Use sorting for final organization

## Next Steps

- **[[Table Operations]]** - Browse filtered data
- **[[Query Console]]** - Complex filtering with SQL
- **[[Database Management]]** - Organize your data
- **[[API Reference]]** - Filter API documentation

---

**Need Help?** See [[Troubleshooting]] or [open an issue](https://github.com/neverinfamous/d1-manager/issues).

