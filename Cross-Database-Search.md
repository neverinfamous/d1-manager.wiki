# Cross-Database Search

Search across multiple D1 databases simultaneously for tables, columns, or data.

## Overview

Cross-Database Search allows you to search across all your D1 databases at once, making it easy to find tables, columns, or specific data without navigating through each database individually.

**Key Features:**

- 🔍 **Multi-Database Search** - Search all databases simultaneously
- 🎯 **Multiple Search Scopes** - Table names, column names, or table data
- ⚡ **Fast Results** - Efficient parallel searching
- 📊 **Result Grouping** - Results organized by database
- 🔗 **Quick Navigation** - Click to jump directly to results

## Accessing Cross-Database Search

From the home page (database list):

1. Expand the **"Cross-Database Search"** card
2. Enter your search term
3. Select search scope
4. Click **"Search"**
5. View results grouped by database

```
┌──────────────────────────────────────────┐
│ Cross-Database Search            [▼]     │
├──────────────────────────────────────────┤
│ Search: [users____________] [Search]     │
│                                          │
│ Search in:                               │
│ ○ Table names                            │
│ ● Column names                           │
│ ○ Table data                             │
└──────────────────────────────────────────┘
```

## Search Scopes

### 1. Table Names

**What it searches:** Names of tables across all databases.

**Use when:**

- Looking for a specific table
- Finding tables with similar names
- Discovering related tables

**Example:**

```
Search term: "user"

Results:
┌─────────────────────────────────────┐
│ Database: app-production            │
│ • users                             │
│ • user_sessions                     │
│ • user_preferences                  │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│ Database: analytics                 │
│ • user_events                       │
└─────────────────────────────────────┘
```

**Matching Logic:**

- Case-insensitive partial match
- Matches anywhere in table name
- `"user"` matches `users`, `user_sessions`, `oauth_users`

### 2. Column Names

**What it searches:** Column names within all tables across all databases.

**Use when:**

- Finding tables with a specific column
- Tracking usage of a field
- Schema analysis

**Example:**

```
Search term: "email"

Results:
┌─────────────────────────────────────┐
│ Database: app-production            │
│ Table: users                        │
│ • email                             │
│ • backup_email                      │
│                                     │
│ Table: subscribers                  │
│ • email                             │
└─────────────────────────────────────┘
```

**Matching Logic:**

- Case-insensitive partial match
- Searches all columns in all tables
- Shows database → table → columns

### 3. Table Data

**What it searches:** Actual data within TEXT columns across all tables.

**Use when:**

- Finding specific values
- Searching for names, emails, or keywords
- Data discovery

**Example:**

```
Search term: "alice@example.com"

Results:
┌─────────────────────────────────────┐
│ Database: app-production            │
│ Table: users (1 match)              │
│ • Row 5: email = "alice@example.com"│
│                                     │
│ Table: audit_log (2 matches)        │
│ • Row 42: user_email = "alice..."   │
│ • Row 53: user_email = "alice..."   │
└─────────────────────────────────────┘
```

**Matching Logic:**

- Case-insensitive partial match
- TEXT columns only (not INTEGER/REAL/BLOB)
- Limited to first 100 matches per table
- Shows row numbers and matching values

**Performance Note:** Data search is slower than table/column search as it scans all rows.

## Search Results

### Result Display Format

**Grouped by Database:**

```
┌──────────────────────────────────────────┐
│ Search Results (3 databases, 7 matches)  │
├──────────────────────────────────────────┤
│ ▼ app-production (4 matches)             │
│   Table: users                           │
│   • Column: email                        │
│   • Column: backup_email                 │
│                                          │
│   Table: subscribers                     │
│   • Column: email                        │
│   [View in Database →]                   │
│                                          │
│ ▼ analytics (2 matches)                  │
│   Table: events                          │
│   • Column: user_email                   │
│   [View in Database →]                   │
│                                          │
│ ▼ logs (1 match)                         │
│   Table: access_log                      │
│   • Column: email                        │
│   [View in Database →]                   │
└──────────────────────────────────────────┘
```

### Result Information

Each result shows:

- **Database name**
- **Table name**
- **Match details** (column name or data value)
- **Match count** per table
- **Quick navigation link**

### No Results

```
┌──────────────────────────────────────────┐
│ No results found                         │
├──────────────────────────────────────────┤
│ No matches for "xyz" in any database     │
│                                          │
│ Try:                                     │
│ • Different search term                  │
│ • Different search scope                 │
│ • Check spelling                         │
└──────────────────────────────────────────┘
```

## Navigation from Results

### Click to Navigate

Results include clickable links:

**For Table Names:**

```
[View Table] → Opens database view, highlights table
```

**For Column Names:**

```
[View Table] → Opens database view, shows table schema
```

**For Data Matches:**

```
[View Row] → Opens table view, filters to matching rows
```

### Breadcrumb Navigation

After clicking:

```
Home > database-name > table-name
```

Click breadcrumbs to navigate back.

## Search Tips

### Use Wildcards (Implicit)

All searches use partial matching:

```
Search: "user"
Matches: users, user_sessions, oauth_user, app_users
```

### Be Specific for Better Results

**Too broad:**

```
Search: "id"
Result: Hundreds of matches (most tables have "id" column)
```

**More specific:**

```
Search: "user_id"
Result: Focused matches
```

### Use Different Scopes

**Try multiple searches:**

1. Table names: Find tables
2. Column names: Find specific fields
3. Data: Find actual values

### Case Doesn't Matter

```
"email" = "Email" = "EMAIL"
```

All searches are case-insensitive.

## Performance Considerations

### Search Speed

**Fast (< 1 second):**

- Table name search
- Column name search (small databases)

**Medium (1-5 seconds):**

- Column name search (many databases/tables)

**Slower (5-30 seconds):**

- Data search (large tables)
- Many databases simultaneously

### Optimization Tips

**For faster searches:**

1. Use table/column search when possible
2. Limit number of databases
3. Use more specific search terms
4. Consider indexing frequently searched columns

**For data searches:**

- Add indexes on searchable TEXT columns
- Use [[Row Level Filtering]] for single-table searches
- Use [[Query Console]] for complex queries

## Use Cases

### Use Case 1: Schema Migration

**Scenario:** Find all tables using `user_id` column for schema update.

**Steps:**

1. Search scope: **Column names**
2. Search term: `user_id`
3. Review results
4. Update each table as needed

### Use Case 2: Data Cleanup

**Scenario:** Find test data across all databases.

**Steps:**

1. Search scope: **Table data**
2. Search term: `test@example.com`
3. Locate all test records
4. Delete from each database

### Use Case 3: Schema Discovery

**Scenario:** Understand how user data is stored.

**Steps:**

1. Search scope: **Table names**
2. Search term: `user`
3. Find all user-related tables
4. Review structure of each

### Use Case 4: Compliance Audit

**Scenario:** Find all tables storing email addresses.

**Steps:**

1. Search scope: **Column names**
2. Search term: `email`
3. Document all locations
4. Verify compliance controls

### Use Case 5: Debugging

**Scenario:** Find where a specific ID is referenced.

**Steps:**

1. Search scope: **Table data**
2. Search term: `abc-123-def`
3. Find all occurrences
4. Trace relationships

## Limitations

### Data Search Limitations

**Not Searched:**

- INTEGER columns
- REAL columns
- BLOB columns
- NULL values

**Only TEXT columns** are searched for data.

**Workaround:** Use [[Query Console]] for numeric searches:

```sql
SELECT * FROM table WHERE numeric_column = 123;
```

### No Regular Expressions

Searches use simple partial matching:

**Supported:**

```
"user" matches "users", "user_data"
```

**Not Supported:**

```
^user$ (regex patterns)
user|admin (OR logic)
user* (wildcards)
```

**Workaround:** Use [[Query Console]] for regex:

```sql
SELECT * FROM table WHERE column GLOB 'pattern*';
```

### Result Limits

**Per-table limit:**

- Maximum 100 matches per table (data search)
- All matches shown (table/column search)

**Workaround:** Use [[Row Level Filtering]] or [[Query Console]] for complete results.

### No Cross-Database Joins

Cannot search across tables in different databases simultaneously.

**Workaround:** Search each database, then manually combine results.

### Protected Databases

The `d1-manager-metadata` database is excluded from searches.

## API Details

### Search Endpoint

```http
GET /api/search?term=user&scope=columns
```

**Query Parameters:**

- `term` (required) - Search term
- `scope` (required) - One of: `tables`, `columns`, `data`

**Response:**

```json
{
  "results": [
    {
      "database": "app-production",
      "database_id": "uuid-...",
      "matches": [
        {
          "type": "column",
          "table": "users",
          "column": "email",
          "value": null
        }
      ]
    }
  ],
  "totalMatches": 7,
  "searchTerm": "email",
  "searchScope": "columns"
}
```

See [[API Reference]] for complete documentation.

## Best Practices

### Start Broad, Then Narrow

1. Search with general term
2. Review all results
3. Refine search term
4. Navigate to specific results

### Document Your Findings

When searching for compliance or auditing:

1. Export search results (screenshot)
2. Document database/table locations
3. Note any unexpected findings
4. Create remediation plan

### Combine with Other Tools

**Workflow:**

1. **Cross-Database Search** - Find candidate tables
2. **[[Row Level Filtering]]** - Filter specific data
3. **[[Query Console]]** - Complex analysis
4. **[[Database Comparison]]** - Compare structures

### Regular Searches for Monitoring

**Set up routine searches:**

- Weekly: Search for "test" data
- Monthly: Audit email storage locations
- Quarterly: Review schema consistency

## Troubleshooting

### Search Takes Too Long

**Cause:** Searching large amount of data.

**Solutions:**

1. Use table/column search instead of data search
2. Use more specific search terms
3. Search individual databases instead
4. Use [[Query Console]] for targeted queries

### Too Many Results

**Cause:** Search term too broad.

**Solutions:**

1. Use more specific term: "user_id" vs "id"
2. Use different search scope
3. Navigate to specific database and use [[Row Level Filtering]]

### Missing Expected Results

**Cause:** Data in non-TEXT column or incorrect scope.

**Solutions:**

1. Verify correct search scope selected
2. Check column data types
3. Try different search scopes
4. Verify data exists in target database

### Protected Database Not Searchable

**Cause:** `d1-manager-metadata` is automatically excluded.

**Solution:** This is intentional for security. Access metadata via [[Query Console]] if needed.

## Example Workflows

### Find All User Data

```
Step 1: Table Names
Search: "user"
→ Find: users, user_sessions, user_prefs

Step 2: Column Names
Search: "user"
→ Find all tables with user_id, username, user_email

Step 3: Data Search
Search: "alice@example.com"
→ Find specific user data
```

### Schema Consistency Check

```
Step 1: Column Names
Search: "created_at"
→ Document all tables with timestamps

Step 2: For each database
Compare: column types, default values
Result: Identify inconsistencies
```

### Security Audit

```
Step 1: Column Names
Search: "password"
→ Find all password fields

Step 2: Column Names
Search: "api_key"
→ Find all API key storage

Step 3: Column Names
Search: "secret"
→ Find all secret storage

Result: Audit encryption/protection
```

## Future Enhancements

Planned features:

- **Advanced Filters** - Filter by data type, table size
- **Export Results** - Download search results as CSV/JSON
- **Search History** - Track previous searches
- **Saved Searches** - Bookmark common searches
- **Regex Support** - Advanced pattern matching

## Next Steps

- **[[Database Management]]** - Manage found databases
- **[[Table Operations]]** - Work with found tables
- **[[Row Level Filtering]]** - Filter data in found tables
- **[[Query Console]]** - Advanced searches

---

**Need Help?** See [[Troubleshooting]] or [open an issue](https://github.com/neverinfamous/d1-manager/issues).
