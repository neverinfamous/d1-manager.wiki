# FTS5 Full-Text Search

## Overview

FTS5 (Full-Text Search 5) is SQLite's powerful full-text search extension that enables advanced text searching with ranking, highlighting, and sophisticated query operators. The D1 Database Manager provides a comprehensive interface for creating, managing, and querying FTS5 virtual tables.

## Table of Contents

- [Introduction to FTS5](#introduction-to-fts5)
- [Creating FTS5 Tables](#creating-fts5-tables)
  - [From Scratch](#creating-from-scratch)
  - [From Existing Tables](#converting-existing-tables)
- [Tokenizers](#tokenizers)
- [Search Syntax](#search-syntax)
- [Ranking and Scoring](#ranking-and-scoring)
- [Performance Optimization](#performance-optimization)
- [Common Use Cases](#common-use-cases)
- [Troubleshooting](#troubleshooting)

## Introduction to FTS5

FTS5 is a virtual table module that provides full-text indexing and searching capabilities. Unlike traditional column indexing:

- **Tokenization**: Text is split into searchable tokens (words, n-grams, etc.)
- **Ranking**: Results are scored by relevance using BM25 algorithm
- **Phrase Matching**: Support for exact phrase queries
- **Prefix Search**: Enable autocomplete functionality
- **Highlighting**: Generate snippets with highlighted matched terms

### When to Use FTS5

✅ **Use FTS5 for:**

- Search functionality in articles, documentation, or posts
- Product catalogs with name/description search
- Log analysis and text mining
- Autocomplete and typeahead features
- Multi-lingual text search

❌ **Don't use FTS5 for:**

- Numeric range queries (use regular indexes)
- Exact string matching (use regular WHERE clauses)
- Very small datasets (overhead not worth it)
- Real-time updates with extreme write frequency

## Creating FTS5 Tables

### Creating from Scratch

Use the **Visual Schema Designer** to create a new FTS5 table:

1. Navigate to your database
2. Click the **Full-Text Search** tab
3. Click **Create FTS5 Table**
4. Configure your table:

**Basic Configuration:**

```sql
CREATE VIRTUAL TABLE articles_fts USING fts5(
  title,
  content,
  author,
  tokenize='porter'
);
```

**Fields:**

- **Table Name**: Convention is `tablename_fts` (e.g., `articles_fts`)
- **Columns**: Select which columns to index for searching
- **Unindexed Columns**: Store data but don't index (for display-only fields)

### Converting Existing Tables

Convert an existing table to FTS5 with the **Table Converter**:

1. Click **Convert Table** in the FTS5 tab
2. Select source table
3. Choose columns to index
4. Configure tokenizer and options

**Two Modes:**

**1. Standalone FTS5** (Copies Data)

```sql
-- Creates independent FTS5 table with copied data
CREATE VIRTUAL TABLE products_fts USING fts5(name, description, tokenize='unicode61');
INSERT INTO products_fts(name, description) SELECT name, description FROM products;
```

**2. External Content** (References Original Table)

```sql
-- FTS5 references original table to save space
CREATE VIRTUAL TABLE products_fts USING fts5(
  name, description,
  content='products',
  content_rowid='rowid',
  tokenize='unicode61'
);

-- Populate index
INSERT INTO products_fts(rowid, name, description)
SELECT rowid, name, description FROM products;
```

**Auto-Sync Triggers** (External Content Mode):
Enable **Create sync triggers** to automatically keep FTS5 updated:

```sql
CREATE TRIGGER products_fts_ai AFTER INSERT ON products BEGIN
  INSERT INTO products_fts(rowid, name, description)
  VALUES (NEW.rowid, NEW.name, NEW.description);
END;
```

## Tokenizers

Tokenizers determine how text is split into searchable units.

### Unicode61 (Default)

**Best for:** International text, general-purpose search

```sql
tokenize='unicode61 remove_diacritics 1'
```

**Features:**

- Unicode-aware word boundaries
- Diacritic handling (café = cafe)
- Supports all languages with word-based tokenization

**Configuration:**

- `remove_diacritics` (0, 1, 2): Handle accented characters
- `separators`: Additional separator characters
- `tokenchars`: Characters to include in tokens
- `categories`: Unicode character categories

### Porter Stemmer

**Best for:** English language search with stemming

```sql
tokenize='porter'
```

**Features:**

- English word stemming (running → run, cats → cat)
- Inherits all unicode61 options
- Improves recall for morphological variations

**Example:**

```sql
-- Searches for "run" will also match "running", "runs", "ran"
SELECT * FROM articles_fts WHERE articles_fts MATCH 'run';
```

### Trigram

**Best for:** Substring matching, fuzzy search, CJK languages

```sql
tokenize='trigram case_sensitive 0'
```

**Features:**

- Character n-gram indexing
- Substring matching without wildcards
- Excellent for Chinese, Japanese, Korean
- Larger index size

**Configuration:**

- `case_sensitive` (0, 1): Case-sensitive matching

**Use Case:**

```sql
-- Find "app" anywhere in text: "apple", "application", "app"
SELECT * FROM products_fts WHERE products_fts MATCH 'app';
```

### ASCII

**Best for:** Pure ASCII text, maximum performance

```sql
tokenize='ascii'
```

**Features:**

- Simplest, fastest tokenization
- Only handles ASCII characters
- No configuration options

## Search Syntax

### Basic Search

```sql
-- Single term
SELECT * FROM articles_fts WHERE articles_fts MATCH 'sqlite';

-- Multiple terms (implicit AND)
SELECT * FROM articles_fts WHERE articles_fts MATCH 'sqlite database';
```

### Boolean Operators

**AND (all terms required)**

```sql
SELECT * FROM articles_fts WHERE articles_fts MATCH 'sqlite AND database';
```

**OR (any term)**

```sql
SELECT * FROM articles_fts WHERE articles_fts MATCH 'sqlite OR postgres';
```

**NOT (exclude term)**

```sql
SELECT * FROM articles_fts WHERE articles_fts MATCH 'database NOT mysql';
```

**Grouping with Parentheses**

```sql
SELECT * FROM articles_fts WHERE articles_fts MATCH '(sqlite OR postgres) AND tutorial';
```

### Phrase Matching

**Exact Phrase**

```sql
-- Matches "full text search" as exact sequence
SELECT * FROM articles_fts WHERE articles_fts MATCH '"full text search"';
```

### Prefix Matching

**Wildcard Prefix** (requires prefix index)

```sql
-- Matches "app", "apple", "application"
SELECT * FROM articles_fts WHERE articles_fts MATCH 'app*';
```

**Enable Prefix Index:**

```sql
CREATE VIRTUAL TABLE articles_fts USING fts5(
  title, content,
  tokenize='unicode61',
  prefix='2 3 4'  -- Index 2, 3, and 4 character prefixes
);
```

### Column Filters

**Search Specific Column**

```sql
-- Search only in title column
SELECT * FROM articles_fts WHERE articles_fts MATCH '{title}: sqlite';

-- Search in multiple columns
SELECT * FROM articles_fts WHERE articles_fts MATCH '{title content}: database';
```

### NEAR Operator

**Proximity Search**

```sql
-- Terms within 10 tokens of each other
SELECT * FROM articles_fts WHERE articles_fts MATCH 'NEAR(sqlite database, 5)';
```

## Ranking and Scoring

### BM25 Algorithm

FTS5 uses BM25 (Best Matching 25) for relevance ranking:

```sql
SELECT *, bm25(articles_fts) AS rank
FROM articles_fts
WHERE articles_fts MATCH 'sqlite database'
ORDER BY rank;
```

**Lower scores = higher relevance** (negative numbers closer to zero are better)

### Custom BM25 Parameters

```sql
-- k1: term frequency saturation (default 1.2)
-- b: length normalization (default 0.75)
SELECT *, bm25(articles_fts, 1.0, 0.5) AS rank
FROM articles_fts
WHERE articles_fts MATCH 'search query'
ORDER BY rank;
```

**Tuning:**

- **Higher k1**: More weight to term frequency
- **Lower k1**: Less impact of repeated terms
- **Higher b**: Penalize longer documents more
- **Lower b**: Document length matters less

### Highlighting with Snippets

Generate context snippets with highlighted matches:

```sql
SELECT
  snippet(articles_fts, 1, '<mark>', '</mark>', '...', 32) AS snippet
FROM articles_fts
WHERE articles_fts MATCH 'search query';
```

**Parameters:**

- `1`: Column index to snippet (or -1 for all columns)
- `'<mark>'`: Start highlight tag
- `'</mark>'`: End highlight tag
- `'...'`: Ellipsis text
- `32`: Number of tokens in snippet

**Example Output:**

```
"...full-text search capabilities. SQLite's <mark>FTS5</mark> module provides powerful <mark>search</mark> features including..."
```

## Performance Optimization

### Index Size

FTS5 indexes can be large (often 30-50% of original data size).

**Reduce Index Size:**

1. **External Content Tables**: Reference original data instead of copying
2. **Unindexed Columns**: Store display-only data without indexing
3. **Selective Columns**: Only index searchable fields
4. **Optimize Regularly**: Run `INSERT INTO fts_table(fts_table) VALUES('optimize');`

> **Note on Statistics:** The D1 Manager displays estimated index sizes for FTS5 tables. Due to Cloudflare D1's REST API limitations (specifically, `PRAGMA page_size` is not reliably exposed), the index size and average row size are calculated using a conservative estimate of ~500 bytes per row. While not exact, these estimates are useful for capacity planning and monitoring index growth trends.

### Query Performance

**Fast Queries:**
✅ Specific terms with few matches
✅ Phrase queries with common words
✅ Column-filtered searches
✅ Prefix matches with prefix index

**Slow Queries:**
❌ Single very common words (`SELECT`, `a`, `the`)
❌ Prefix wildcard without prefix index
❌ OR queries with many terms
❌ Searches matching most documents

**Optimization Tips:**

1. **Add Prefix Index** for autocomplete
2. **Use Column Filters** to narrow search scope
3. **Combine with WHERE** clauses for additional filtering
4. **Limit Results** with reasonable LIMIT values
5. **Rebuild Index** periodically: `INSERT INTO fts_table(fts_table) VALUES('rebuild');`

### Maintenance Operations

**Rebuild Index** (after major updates):

```sql
INSERT INTO articles_fts(articles_fts) VALUES('rebuild');
```

**Optimize Index** (reduce fragmentation):

```sql
INSERT INTO articles_fts(articles_fts) VALUES('optimize');
```

**Check Index Integrity**:

```sql
INSERT INTO articles_fts(articles_fts) VALUES('integrity-check');
```

### Editing FTS5 Data

FTS5 virtual tables support standard data modification operations (INSERT, UPDATE, DELETE) just like regular tables.

**In D1 Manager:**

The FTS5 tab focuses on search functionality and table management. To edit rows in FTS5 tables:

1. Navigate to the **Tables** tab
2. Select your FTS5 table (it will be listed with other tables)
3. Use the standard row editing features

> **Note:** The FTS5 tab displays an informational notice with a quick link to the Tables view.

**Via SQL:**

```sql
-- Insert new document
INSERT INTO articles_fts (title, content, author)
VALUES ('New Article', 'Content here...', 'John Doe');

-- Update existing document
UPDATE articles_fts SET content = 'Updated content...' WHERE rowid = 5;

-- Delete document
DELETE FROM articles_fts WHERE rowid = 5;
```

**For External Content Tables:**

If using `content=` mode, you must update the source table AND the FTS5 table:

```sql
-- Update source table
UPDATE articles SET content = 'New content' WHERE id = 5;

-- Rebuild the FTS5 index to reflect changes
INSERT INTO articles_fts(articles_fts) VALUES('rebuild');
```

**With Triggers (Recommended):**

If you created the FTS5 table using the "Convert Table" feature with triggers, updates to the source table automatically sync to the FTS5 index.

## Common Use Cases

### Article Search

```sql
-- Create FTS5 table
CREATE VIRTUAL TABLE articles_fts USING fts5(title, body, author, tokenize='porter');

-- Search with ranking and snippets
SELECT
  title,
  author,
  bm25(articles_fts) AS rank,
  snippet(articles_fts, 1, '<b>', '</b>', '...', 40) AS excerpt
FROM articles_fts
WHERE articles_fts MATCH 'sqlite tutorial'
ORDER BY rank
LIMIT 10;
```

### Product Catalog Autocomplete

```sql
-- Create with prefix index
CREATE VIRTUAL TABLE products_fts USING fts5(
  name, description,
  tokenize='unicode61',
  prefix='2 3 4'
);

-- Autocomplete query
SELECT name, description
FROM products_fts
WHERE products_fts MATCH 'lapt*'  -- Matches "laptop", "laptops"
ORDER BY bm25(products_fts)
LIMIT 10;
```

### Multi-Language Content

```sql
-- Trigram for CJK + English
CREATE VIRTUAL TABLE content_fts USING fts5(
  title, body,
  tokenize='trigram'
);

-- Works for any language
SELECT * FROM content_fts WHERE content_fts MATCH '数据库';
```

### Log Analysis

```sql
-- Index log messages
CREATE VIRTUAL TABLE logs_fts USING fts5(message, level, source);

-- Find error patterns
SELECT * FROM logs_fts
WHERE logs_fts MATCH 'error AND (database OR connection)'
AND level = 'ERROR';
```

## Troubleshooting

### "No Such Column" Error

**Problem:** Trying to access non-FTS column in MATCH clause

**Solution:** Use separate WHERE for regular columns

```sql
-- Wrong
SELECT * FROM articles_fts WHERE articles_fts MATCH 'query' AND created_at > '2025-01-01';

-- Correct
SELECT * FROM articles_fts
JOIN articles ON articles_fts.rowid = articles.rowid
WHERE articles_fts MATCH 'query' AND articles.created_at > '2025-01-01';
```

### Slow Queries

**Problem:** FTS5 query taking too long

**Solutions:**

1. Check if you're using a prefix index for wildcards
2. Add column filters to narrow search scope
3. Combine with additional WHERE clauses
4. Optimize the index regularly
5. Consider using more specific search terms

### Index Not Updating

**Problem:** New data not appearing in search results

**Solutions:**

1. **Standalone Mode**: Manually insert into FTS5 table

   ```sql
   INSERT INTO fts_table SELECT col1, col2 FROM source_table WHERE id > last_indexed_id;
   ```

2. **External Content Mode**: Create update triggers

   ```sql
   CREATE TRIGGER table_ai AFTER INSERT ON source_table BEGIN
     INSERT INTO fts_table(rowid, col1, col2) VALUES (NEW.rowid, NEW.col1, NEW.col2);
   END;
   ```

3. **Rebuild Index**:
   ```sql
   INSERT INTO fts_table(fts_table) VALUES('rebuild');
   ```

### Large Index Size

**Problem:** FTS5 index consuming too much space

**Solutions:**

1. Use external content tables to avoid data duplication
2. Mark display-only columns as UNINDEXED
3. Only index searchable text fields
4. Run optimize regularly to reduce fragmentation
5. Consider if full-text search is necessary for all columns

## Best Practices

1. **Naming Convention**: Use `_fts` suffix for FTS5 tables (`articles_fts`)
2. **External Content**: Use for tables > 1000 rows to save space
3. **Sync Triggers**: Always create for external content mode
4. **Prefix Index**: Enable for autocomplete functionality
5. **Regular Maintenance**: Optimize after bulk updates
6. **Column Selection**: Only index text fields that need searching
7. **Tokenizer Choice**: Match tokenizer to your content language/type
8. **Performance Testing**: Test queries with realistic data volumes
9. **Monitoring**: Track index size and query performance
10. **Documentation**: Document your FTS5 schema and search patterns

## Additional Resources

- [SQLite FTS5 Documentation](https://www.sqlite.org/fts5.html)
- [D1 Database Manager GitHub](https://github.com/neverinfamous/d1-manager)
- [Cloudflare D1 Documentation](https://developers.cloudflare.com/d1/)
