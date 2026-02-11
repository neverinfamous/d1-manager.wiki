# Schema Designer

Visual table creation tool for D1 Database Manager.

## Overview

The Schema Designer provides a graphical interface for creating tables without writing SQL by hand. It's perfect for:

- **Beginners** - No SQL knowledge required
- **Rapid Prototyping** - Quick table creation
- **Visual Learners** - See structure before creating
- **SQL Preview** - Learn SQL syntax as you build

## Accessing Schema Designer

From any database view:

1. Click **"Create Table"** button
2. Schema Designer dialog opens
3. Build your table visually
4. Review SQL preview
5. Click **"Create"** to execute

## Interface Components

### Table Name Input

```
┌─────────────────────────────────┐
│ Table Name:                     │
│ [users              ]           │
└─────────────────────────────────┘
```

**Requirements:**

- 1-255 characters
- Letters, numbers, underscores
- Must start with letter or underscore
- Cannot be SQLite reserved word

**Valid Examples:**

- `users`
- `blog_posts`
- `user_sessions`
- `product_categories_v2`

**Invalid Examples:**

- `123users` (starts with number)
- `user-data` (hyphens not allowed)
- `select` (reserved word)

### Column Builder

Each column has these fields:

```
┌─────────────────────────────────────────┐
│ Column 1                                │
├─────────────────────────────────────────┤
│ Name:        [id                ]       │
│ Type:        [▼ INTEGER         ]       │
│ □ NOT NULL                              │
│ □ PRIMARY KEY                           │
│ □ UNIQUE                                │
│ Default:     [                  ]       │
│                                         │
│ [+ Add Column] [Remove]                 │
└─────────────────────────────────────────┘
```

#### Column Name

**Rules:**

- 1-255 characters
- Letters, numbers, underscores
- Must start with letter or underscore
- Unique within table

**Tips:**

- Use lowercase for consistency
- Use underscores for multi-word names
- Avoid reserved words
- Be descriptive but concise

#### Column Type

**Available Types:**

| Type        | Description      | Examples                    |
| ----------- | ---------------- | --------------------------- |
| **TEXT**    | String data      | Names, emails, descriptions |
| **INTEGER** | Whole numbers    | IDs, counts, years          |
| **REAL**    | Decimal numbers  | Prices, measurements        |
| **BLOB**    | Binary data      | Images, files (base64)      |
| **NUMERIC** | Flexible numeric | Any numeric value           |

**Type Selection Guide:**

**Use TEXT for:**

- Names, descriptions
- Email addresses, URLs
- JSON data
- Timestamps (ISO 8601 strings)
- Any text content

**Use INTEGER for:**

- Primary keys
- Foreign keys
- Row counts
- Boolean values (0/1)
- Years, quantities

**Use REAL for:**

- Prices (monetary values)
- Percentages
- Measurements
- Scientific data
- Ratings

**Use BLOB for:**

- File uploads (base64 encoded)
- Binary protocols
- Encrypted data
- Rarely used in practice

**Use NUMERIC for:**

- When type flexibility needed
- Legacy database compatibility
- Mixed numeric formats

#### Constraints

**NOT NULL**

- Checkbox: Requires value for this column
- When enabled: INSERT must provide value
- When disabled: NULL allowed

**Use NOT NULL when:**

- Data is always required
- Essential to table purpose
- Required for application logic

**PRIMARY KEY**

- Checkbox: Makes column unique identifier
- Automatically adds NOT NULL
- Only one PRIMARY KEY per table
- Often used with AUTOINCREMENT

**Use PRIMARY KEY for:**

- Auto-incrementing IDs
- Unique identifiers
- Single-column keys

**UNIQUE**

- Checkbox: No duplicate values allowed
- NULL values allowed (unless NOT NULL)
- Multiple UNIQUE columns allowed

**Use UNIQUE for:**

- Email addresses
- Usernames
- SKU codes
- Any naturally unique data

#### Default Value

**Optional field** for default when INSERT omits column.

**Examples:**

**Text Defaults:**

```
Default: 'pending'
Default: 'N/A'
Default: 'Unknown'
```

**Numeric Defaults:**

```
Default: 0
Default: 1.0
Default: -1
```

**Boolean Defaults:**

```
Default: 0    (false)
Default: 1    (true)
```

**SQL Functions:**

```
Default: CURRENT_TIMESTAMP
Default: datetime('now')
Default: date('now')
Default: time('now')
```

**NULL Default:**

```
Default: NULL
(or leave empty)
```

### Managing Columns

**Add Column:**

- Click **"+ Add Column"** button
- New column row appears
- Configure as needed

**Remove Column:**

- Click **"Remove"** button on column row
- Confirmation dialog appears
- Cannot remove last column (minimum 1)

**Reorder Columns:**

- Columns appear in order added
- Cannot reorder in UI
- Edit SQL directly if order matters

**Validation:**

- Column names must be unique
- At least one column required
- Only one PRIMARY KEY allowed
- Empty names show error

### SQL Preview

Real-time preview of generated SQL:

```sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  username TEXT NOT NULL UNIQUE,
  email TEXT NOT NULL UNIQUE,
  password_hash TEXT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  is_active INTEGER DEFAULT 1
);
```

**Preview Features:**

- Updates as you type
- Syntax highlighted
- Copy-pasteable
- Shows final SQL exactly

**Use Preview to:**

- Verify structure
- Learn SQL syntax
- Debug issues
- Copy for manual editing

## Common Table Patterns

### User Authentication Table

```
Table: users

id              INTEGER     PRIMARY KEY, AUTOINCREMENT
username        TEXT        NOT NULL, UNIQUE
email           TEXT        NOT NULL, UNIQUE
password_hash   TEXT        NOT NULL
created_at      DATETIME    DEFAULT CURRENT_TIMESTAMP
last_login      DATETIME    NULL
is_active       INTEGER     DEFAULT 1
```

**Purpose:** Store user accounts with login credentials.

### Blog Posts Table

```
Table: posts

id              INTEGER     PRIMARY KEY, AUTOINCREMENT
title           TEXT        NOT NULL
slug            TEXT        NOT NULL, UNIQUE
content         TEXT        NOT NULL
author_id       INTEGER     NOT NULL
published_at    DATETIME    NULL
created_at      DATETIME    DEFAULT CURRENT_TIMESTAMP
updated_at      DATETIME    DEFAULT CURRENT_TIMESTAMP
status          TEXT        DEFAULT 'draft'
```

**Purpose:** Store blog posts with metadata.

### Products/Inventory Table

```
Table: products

id              INTEGER     PRIMARY KEY, AUTOINCREMENT
sku             TEXT        NOT NULL, UNIQUE
name            TEXT        NOT NULL
description     TEXT        NULL
price           REAL        NOT NULL DEFAULT 0.0
stock_quantity  INTEGER     DEFAULT 0
category_id     INTEGER     NULL
is_active       INTEGER     DEFAULT 1
created_at      DATETIME    DEFAULT CURRENT_TIMESTAMP
```

**Purpose:** E-commerce product catalog.

### Simple Logging Table

```
Table: activity_logs

id              INTEGER     PRIMARY KEY, AUTOINCREMENT
user_id         INTEGER     NOT NULL
action          TEXT        NOT NULL
details         TEXT        NULL
ip_address      TEXT        NULL
timestamp       DATETIME    DEFAULT CURRENT_TIMESTAMP
```

**Purpose:** Track user activity and actions.

### Settings/Configuration Table

```
Table: settings

key             TEXT        PRIMARY KEY
value           TEXT        NOT NULL
description     TEXT        NULL
updated_at      DATETIME    DEFAULT CURRENT_TIMESTAMP
```

**Purpose:** Store application configuration key-value pairs.

## Step-by-Step Walkthrough

### Example: Creating a "users" Table

**Step 1: Open Schema Designer**

- Navigate to a database
- Click **"Create Table"**

**Step 2: Name the Table**

- Enter `users` in Table Name field

**Step 3: Add ID Column**

- Name: `id`
- Type: `INTEGER`
- Check: `PRIMARY KEY`
- Note: `NOT NULL` automatically enabled

**Step 4: Add Username Column**

- Click **"+ Add Column"**
- Name: `username`
- Type: `TEXT`
- Check: `NOT NULL`
- Check: `UNIQUE`

**Step 5: Add Email Column**

- Click **"+ Add Column"**
- Name: `email`
- Type: `TEXT`
- Check: `NOT NULL`
- Check: `UNIQUE`

**Step 6: Add Created Timestamp**

- Click **"+ Add Column"**
- Name: `created_at`
- Type: `DATETIME`
- Default: `CURRENT_TIMESTAMP`

**Step 7: Review SQL Preview**

```sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  username TEXT NOT NULL UNIQUE,
  email TEXT NOT NULL UNIQUE,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

**Step 8: Create Table**

- Click **"Create"** button
- Wait for confirmation
- Table appears in database view

## Advanced Features

### AUTOINCREMENT

When PRIMARY KEY is set on an INTEGER column:

```sql
id INTEGER PRIMARY KEY AUTOINCREMENT
```

**Behavior:**

- Automatically generates unique IDs
- Starts at 1, increments by 1
- Never reuses deleted IDs
- Recommended for most tables

**When to use:**

- Primary key columns
- Auto-generated IDs
- Sequential numbering

**When NOT to use:**

- Natural keys (emails, SKUs)
- UUID-style IDs
- Non-numeric keys

### Composite Constraints

Schema Designer creates **single-column constraints**. For advanced constraints, use Query Console:

**Composite Primary Key:**

```sql
CREATE TABLE user_roles (
  user_id INTEGER NOT NULL,
  role_id INTEGER NOT NULL,
  PRIMARY KEY (user_id, role_id)
);
```

**Foreign Keys:**

```sql
CREATE TABLE posts (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id INTEGER NOT NULL,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

**Check Constraints:**

```sql
CREATE TABLE products (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  price REAL NOT NULL,
  CHECK (price >= 0)
);
```

**Table-Level Unique:**

```sql
CREATE TABLE user_profiles (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id INTEGER NOT NULL,
  provider TEXT NOT NULL,
  UNIQUE (user_id, provider)
);
```

### Using SQL Functions in Defaults

**Supported Functions:**

**Date/Time:**

```
CURRENT_TIMESTAMP    -- 2024-11-03 10:30:45
CURRENT_DATE         -- 2024-11-03
CURRENT_TIME         -- 10:30:45
datetime('now')      -- Same as CURRENT_TIMESTAMP
date('now')          -- Same as CURRENT_DATE
time('now')          -- Same as CURRENT_TIME
```

**Numeric:**

```
0
-1
1.5
```

**Text:**

```
'default_value'
'N/A'
''  (empty string)
```

**NULL:**

```
NULL
(or leave blank)
```

## Validation Rules

### Table Name Validation

**Valid:**

- `users`
- `blog_posts`
- `_temp_data`
- `data2024`

**Invalid:**

- `` (empty)
- `user-data` (hyphen)
- `123table` (starts with number)
- `select` (reserved word)

**Error Messages:**

- "Table name is required"
- "Table name contains invalid characters"
- "Table name is a reserved word"

### Column Validation

**Duplicate Names:**

```
❌ Error: Column names must be unique
   Columns: "email", "email"
```

**Empty Names:**

```
❌ Error: All columns must have names
   Column 3 is missing a name
```

**No Columns:**

```
❌ Error: Table must have at least one column
```

**Multiple PRIMARY KEYs:**

```
❌ Error: Only one PRIMARY KEY allowed
   Columns: "id", "uuid" both marked PRIMARY KEY
```

### Type Validation

All types are valid, but warnings may appear:

```
⚠️ Warning: BLOB columns can be large
   Consider file storage alternatives
```

```
⚠️ Warning: NUMERIC type is flexible but slower
   Consider INTEGER or REAL for better performance
```

## Best Practices

### Naming Conventions

**Tables:**

- Use plural nouns: `users`, `posts`, `products`
- Lowercase with underscores: `user_sessions`
- Be descriptive: `email_templates` not `templates`

**Columns:**

- Lowercase with underscores
- Descriptive: `created_at` not `ts`
- Include units: `duration_seconds` not `duration`
- Boolean prefix: `is_active`, `has_profile`

### Primary Keys

**Always include a PRIMARY KEY:**

```sql
id INTEGER PRIMARY KEY AUTOINCREMENT
```

**Alternatives:**

- UUID: `uuid TEXT PRIMARY KEY`
- Natural key: `email TEXT PRIMARY KEY`
- Composite: Use Query Console for multi-column

### Timestamps

**Include creation timestamp:**

```sql
created_at DATETIME DEFAULT CURRENT_TIMESTAMP
```

**Include update timestamp:**

```sql
updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
```

**Note:** Update timestamp requires trigger or application logic to update.

### Default Values

**Use defaults for:**

- Status fields: `DEFAULT 'pending'`
- Boolean flags: `DEFAULT 0`
- Timestamps: `DEFAULT CURRENT_TIMESTAMP`
- Counters: `DEFAULT 0`

**Don't use defaults for:**

- Required user input
- Unique identifiers (use AUTOINCREMENT)
- Sensitive data

### Data Types

**Choose appropriate types:**

- **TEXT** for variable-length strings
- **INTEGER** for whole numbers, IDs
- **REAL** for decimals, money
- **DATETIME** for timestamps (stored as TEXT in ISO 8601)

**Avoid:**

- BLOB unless necessary
- NUMERIC unless type flexibility required

## Limitations

### Not Supported in UI

The Schema Designer **cannot create:**

- Foreign key constraints
- Check constraints
- Composite primary keys
- Composite unique constraints
- Indexes
- Triggers
- Views

**Workaround:** Use Query Console to add these after table creation.

### Cannot Modify Existing Tables

Schema Designer is **create-only**. To modify:

- Use **[[Column Management]]** for column changes
- Use **[[Query Console]]** for complex modifications
- Drop and recreate table (data loss!)

### Single Table Only

Cannot create:

- Multiple tables at once
- Related tables with foreign keys
- Table hierarchies

**Workaround:** Create tables one at a time, then add foreign keys via Query Console.

## Troubleshooting

### "Table already exists"

**Cause:** Table name conflicts with existing table.

**Solution:**

1. Choose different name
2. Or drop existing table first:

```sql
DROP TABLE IF EXISTS users;
```

### "Invalid SQL syntax"

**Cause:** Generated SQL has errors (rare).

**Solution:**

1. Check SQL preview for issues
2. Copy SQL and fix manually in Query Console
3. Report bug if reproducible

### "Column name is reserved word"

**Cause:** Using SQLite reserved word as column name.

**Solution:**

1. Choose different column name
2. Or wrap in quotes: `"select"` (not recommended)

**Reserved Words:**

- `select`, `from`, `where`, `order`
- `table`, `index`, `create`, `drop`
- `and`, `or`, `not`, `null`

### "No PRIMARY KEY defined"

**Cause:** SQLite requires PRIMARY KEY for some operations.

**Solution:**

- Add an `id INTEGER PRIMARY KEY AUTOINCREMENT` column
- Or use natural key with PRIMARY KEY constraint

### Default value not working

**Cause:** Default value syntax error.

**Solution:**

- Text values need quotes: `'pending'` not `pending`
- Functions no quotes: `CURRENT_TIMESTAMP` not `'CURRENT_TIMESTAMP'`
- NULL is keyword: `NULL` not `'NULL'`

## Comparison: Schema Designer vs. Query Console

### Use Schema Designer when:

✅ Creating simple tables  
✅ Learning SQL syntax  
✅ Rapid prototyping  
✅ Standard table structures  
✅ Visual preference

### Use Query Console when:

✅ Complex constraints needed  
✅ Foreign keys required  
✅ Creating indexes  
✅ Creating views or triggers  
✅ Modifying existing tables  
✅ Batch operations  
✅ Advanced SQL features

## Examples Gallery

### E-commerce Order System

**Table: orders**

```
id              INTEGER     PRIMARY KEY AUTOINCREMENT
user_id         INTEGER     NOT NULL
total           REAL        NOT NULL DEFAULT 0.0
status          TEXT        DEFAULT 'pending'
created_at      DATETIME    DEFAULT CURRENT_TIMESTAMP
```

**Table: order_items**

```
id              INTEGER     PRIMARY KEY AUTOINCREMENT
order_id        INTEGER     NOT NULL
product_id      INTEGER     NOT NULL
quantity        INTEGER     NOT NULL DEFAULT 1
price           REAL        NOT NULL
```

### Content Management System

**Table: pages**

```
id              INTEGER     PRIMARY KEY AUTOINCREMENT
title           TEXT        NOT NULL
slug            TEXT        NOT NULL UNIQUE
content         TEXT        NULL
parent_id       INTEGER     NULL
published       INTEGER     DEFAULT 0
created_at      DATETIME    DEFAULT CURRENT_TIMESTAMP
```

### User Profiles

**Table: profiles**

```
id              INTEGER     PRIMARY KEY AUTOINCREMENT
user_id         INTEGER     NOT NULL UNIQUE
first_name      TEXT        NULL
last_name       TEXT        NULL
bio             TEXT        NULL
avatar_url      TEXT        NULL
updated_at      DATETIME    DEFAULT CURRENT_TIMESTAMP
```

## Next Steps

- **[[Table Operations]]** - Manage created tables
- **[[Column Management]]** - Modify table structure
- **[[Query Console]]** - Advanced table creation
- **[[Database Management]]** - Organize databases

---

**Need Help?** See [[Troubleshooting]] or [open an issue](https://github.com/neverinfamous/d1-manager/issues).
