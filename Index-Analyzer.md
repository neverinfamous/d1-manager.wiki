# Index Analyzer

The **Index Analyzer** is an intelligent performance optimization tool that analyzes your D1 database schema and query patterns to recommend optimal indexes. It combines schema-based analysis with query history pattern detection to provide actionable recommendations that can significantly improve database performance.

## Overview

The Index Analyzer helps you:

- **Identify Missing Indexes** - Discover columns that would benefit from indexing
- **Optimize Query Performance** - Reduce rows read and improve query execution times
- **Understand Impact** - Get clear explanations of expected performance improvements
- **Quick Implementation** - Create recommended indexes with one click or use **Create All Indexes** to apply all recommendations at once (with optional R2 backup prompt)
- **Faster Analysis** - Parallelized batch analysis with caching for quick re-runs and instant results after the first run

## Accessing the Index Analyzer

1. Navigate to any database in D1 Manager
2. Click the **Performance** tab (⚡ icon) in the database view
3. The analyzer will automatically run when you open the tab

You can manually re-run the analysis at any time by clicking the **Re-analyze** button.

**Performance:** The analyzer batches schema/index queries in parallel (5 tables at a time) and caches results for quick tab revisits. Cache is invalidated after index creation or schema changes.

## How It Works

The Index Analyzer uses a dual-analysis approach:

### 1. Schema Analysis

The analyzer examines your database structure to identify:

- **Foreign Key Columns** - Columns that reference other tables (high priority for indexing)
- **Unique Constraints** - Columns with unique constraints that may benefit from explicit indexes
- **Non-Null TEXT Columns** - Common filter targets like usernames, emails, status fields
- **Integer Columns** - Potential foreign keys or status codes

**Example:** If you have a `posts` table with a `user_id` column that references the `users` table, the analyzer will recommend creating an index on `user_id` to speed up JOIN operations.

### 2. Query Pattern Detection

The analyzer reviews your recent query history (last 100 queries) to find:

- **WHERE Clause Columns** - Columns frequently used for filtering
- **JOIN Conditions** - Columns used in table joins
- **ORDER BY Columns** - Columns used for sorting results
- **GROUP BY Columns** - Columns used for aggregation

**Example:** If you frequently run queries like `SELECT * FROM users WHERE email = ?`, the analyzer will detect high usage of the `email` column in WHERE clauses and recommend an index.

## Understanding Recommendations

Each recommendation includes:

### Priority Level

- **🔴 High Priority** - Critical for performance (foreign keys, frequently queried columns)
- **🟡 Medium Priority** - Moderate impact (occasionally queried columns, sort columns)
- **🔵 Low Priority** - Optional improvements (rarely queried columns)

### Rationale

A clear explanation of why the index is recommended:

- "Used in WHERE clause 5 times in recent queries"
- "Foreign key column referencing users.id"
- "Used in ORDER BY clause 3 times"

### Estimated Impact

Description of expected performance improvements:

- "High - Will significantly speed up filtered queries"
- "High - Dramatically improves JOIN performance"
- "Medium - Speeds up sorted result retrieval"

### Suggested SQL

Ready-to-execute SQL statement following D1 best practices:

```sql
CREATE INDEX idx_posts_user_id ON posts(user_id);
```

## Statistics Dashboard

The analyzer provides three key metrics:

1. **Recommendations** - Total number of index optimization opportunities
2. **Tables Without Indexes** - Count of tables with no user-defined indexes (excluding auto-created primary key indexes)
3. **Query Efficiency** - Average efficiency score based on recent queries (if available)

## Creating Indexes

You have two options for implementing recommendations:

### One-Click Creation

1. Find a recommendation you want to implement
2. Click the **Create Index** button
3. The index will be created automatically
4. The analyzer will refresh to show updated recommendations

### Create All Indexes

- Click **Create All Indexes** to apply every recommendation in one flow
- Optional R2 backup prompt (when R2 is configured) lets you snapshot before mass index creation
- Progress dialog shows per-table status and results
- Use **Re-analyze** after completion to confirm indexes are applied

### Manual Creation

1. Click **Copy SQL** to copy the suggested SQL statement
2. Navigate to the **Query Builder** tab
3. Paste and execute the SQL
4. Optionally customize the index name or structure

## Best Practices

### When to Create Indexes

✅ **DO Create Indexes For:**

- Foreign key columns (critical for JOIN performance)
- Columns frequently used in WHERE clauses
- Columns used for sorting (ORDER BY) in common queries
- Unique columns like email addresses or usernames

❌ **DON'T Create Indexes For:**

- Primary key columns (already auto-indexed)
- Small tables with few rows (< 100 rows)
- Columns that are rarely queried
- Every column "just in case"

### Index Naming Convention

The analyzer follows the standard naming format:

```
idx_<table_name>_<column_name>
```

**Examples:**

- `idx_users_email`
- `idx_posts_user_id`
- `idx_comments_post_id`

This makes it easy to identify what each index is for when managing your database.

### Multi-Column Indexes

While the current version focuses on single-column indexes, you can manually create composite indexes for queries that filter on multiple columns:

```sql
-- For queries like: WHERE customer_id = ? AND order_date = ?
CREATE INDEX idx_orders_customer_date ON orders(customer_id, order_date);
```

**Important:** Column order matters! The leftmost column should be the most selective (most unique values).

### Index Maintenance

- **Run PRAGMA optimize** after creating indexes to update query statistics
- **Monitor index usage** - Unused indexes consume storage and slow down writes
- **Re-analyze periodically** as your query patterns change

## Performance Considerations

### Benefits of Indexes

- **Faster Reads** - Significantly reduces rows scanned for filtered queries
- **Improved JOINs** - Foreign key indexes make table joins much faster
- **Better Sorting** - ORDER BY can use indexes to avoid full table sorts
- **Lower Costs** - Fewer rows read means lower D1 query costs

### Trade-offs

- **Write Overhead** - INSERT, UPDATE, and DELETE operations must update indexes
- **Storage Usage** - Indexes consume additional database storage
- **Diminishing Returns** - Too many indexes can slow down write operations

**Rule of Thumb:** Create indexes for read-heavy workloads. For write-heavy tables, be more selective.

## Understanding Existing Indexes

The analyzer displays all current indexes organized by table:

- **Index Name** - The identifier for the index
- **Columns** - Which columns are included in the index
- **UNIQUE** - Whether the index enforces uniqueness

**Auto-Generated Indexes:**

- `sqlite_autoindex_*` - Automatically created for PRIMARY KEY constraints
- These don't need to be manually recreated

## Query Efficiency Metric

If available, the Query Efficiency metric shows how well your indexes are performing:

- **> 80%** - Excellent - Queries are very efficient
- **60-80%** - Good - Most queries use indexes well
- **40-60%** - Fair - Some optimization opportunities
- **< 40%** - Poor - Many queries would benefit from indexes

This is calculated as: `rows returned / rows read` across recent queries.

## Examples

### Example 1: Foreign Key Index

**Scenario:** You have a blog with `posts` and `comments` tables. Comments reference posts via `post_id`.

**Recommendation:**

```
Table: comments
Column: post_id
Priority: High
Rationale: Foreign key column referencing posts.id. Indexes on foreign keys significantly improve JOIN performance.
SQL: CREATE INDEX idx_comments_post_id ON comments(post_id);
```

**Impact:** When you query all comments for a specific post, the database can use the index instead of scanning all rows.

### Example 2: Frequently Filtered Column

**Scenario:** Your user authentication system frequently queries users by email address.

**Recommendation:**

```
Table: users
Column: email
Priority: High
Rationale: Used in WHERE clause 12 times in recent queries. High filter frequency indicates strong indexing candidate.
SQL: CREATE INDEX idx_users_email ON users(email);
```

**Impact:** Login queries (`WHERE email = ?`) will be dramatically faster.

### Example 3: Sorted Results

**Scenario:** Your admin dashboard displays users sorted by creation date.

**Recommendation:**

```
Table: users
Column: created_at
Priority: Medium
Rationale: Used in ORDER BY clause 4 times. Indexes can avoid full table sorts.
SQL: CREATE INDEX idx_users_created_at ON users(created_at);
```

**Impact:** Sorting operations will be faster, especially for large tables.

## Troubleshooting

### "No Recommendations" Message

If the analyzer shows no recommendations:

- ✅ Your database is well-optimized!
- All critical columns already have indexes
- Query patterns don't reveal optimization opportunities

You can still review existing indexes in the lower section.

### Recommendation Doesn't Appear After Creation

- Click **Re-analyze** to refresh the analysis
- The created index should now appear in "Existing Indexes"
- The recommendation should be removed from the list

### Query History Not Available

If you just created the database or haven't executed many queries:

- The analyzer will rely on schema analysis only
- Execute some queries to provide data for pattern detection
- Re-analyze after running typical workload queries

## Related Features

- **[Query Console](Query-Console)** - Execute queries and view performance metrics
- **[Foreign Key Visualizer](Foreign-Key-Visualizer)** - Understand table relationships
- **[Database Optimization](Database-Optimization)** - Run PRAGMA optimize and other maintenance tasks

## Technical Details

### Analysis Algorithm

1. **Fetch Schema** - Get all tables and columns via `PRAGMA table_info`
2. **Get Foreign Keys** - Identify relationships via `PRAGMA foreign_key_list`
3. **List Existing Indexes** - Check current indexes via `PRAGMA index_list`
4. **Query History** - Retrieve last 100 queries from metadata database
5. **Parse Queries** - Extract column references from WHERE, JOIN, ORDER BY, GROUP BY clauses
6. **Score & Prioritize** - Weight recommendations by frequency and relationship importance
7. **Generate SQL** - Create optimized CREATE INDEX statements

### Supported Index Types

Currently supports:

- Single-column B-tree indexes (SQLite default)
- UNIQUE indexes (if specified in schema)

Future enhancements may include:

- Composite (multi-column) indexes
- Partial indexes with WHERE clauses
- Expression indexes

## FAQ

**Q: How often should I run the analyzer?**
A: Re-analyze whenever you add new tables, change query patterns, or notice performance issues.

**Q: Can I delete recommended indexes later?**
A: Yes, use `DROP INDEX idx_name` in the Query Console if an index is no longer needed.

**Q: Do indexes affect writes?**
A: Yes, INSERT/UPDATE/DELETE operations are slightly slower, but the read performance improvement usually outweighs this cost.

**Q: What if I create the wrong index?**
A: Simply drop it and create a different one. Index operations don't affect your data, only query performance.

**Q: Why doesn't it recommend composite indexes?**
A: The current version focuses on single-column indexes for simplicity. You can manually create composite indexes when needed.

## API Reference

The Index Analyzer uses the following API endpoint:

```
GET /api/indexes/:databaseId/analyze
```

**Response:**

```json
{
  "recommendations": [
    {
      "tableName": "posts",
      "columnName": "user_id",
      "indexType": "single",
      "priority": "high",
      "rationale": "Foreign key column...",
      "estimatedImpact": "High - ...",
      "suggestedSQL": "CREATE INDEX idx_posts_user_id ON posts(user_id);"
    }
  ],
  "existingIndexes": [
    {
      "tableName": "users",
      "indexes": [
        {
          "name": "sqlite_autoindex_users_1",
          "columns": ["id"],
          "unique": true
        }
      ]
    }
  ],
  "statistics": {
    "totalRecommendations": 4,
    "tablesWithoutIndexes": 2,
    "averageQueryEfficiency": 0.65
  }
}
```

## Additional Resources

- [SQLite Index Documentation](https://www.sqlite.org/queryplanner.html)
- [Cloudflare D1 Best Practices - Use Indexes](https://developers.cloudflare.com/d1/best-practices/use-indexes/)
- [D1 Pricing - Rows Read](https://developers.cloudflare.com/d1/platform/pricing/)
