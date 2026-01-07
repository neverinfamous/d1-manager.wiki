# Roadmap

Planned features and improvements for D1 Database Manager.

## ✅ Completed in v2.3.0

### Major Features
- ✅ **Query Insights Tab** - New tab in Metrics Dashboard for slow query analysis
  - Powered by Cloudflare's `d1QueriesAdaptiveGroups` GraphQL Analytics API
  - Performance summary cards: Critical (>100ms), Moderate (50-100ms), Fast (<50ms) queries
  - Sortable table by total time, average time, execution count, or rows read
  - Visual performance badges with color-coded severity indicators
  - Tabbed interface: "Overview" for existing charts, "Query Insights" for slow queries

### Dependencies
- ✅ **@cloudflare/workers-types** - Updated 4.20260103.0 → 4.20260107.1
- ✅ **@radix-ui/react-tabs** - Added for Query Insights tabbed interface

---

## ✅ Completed in v2.2.0

### Major Features
- ✅ **Portable Export Formats** - Export databases in SQL, JSON, or CSV/ZIP format
  - SQL: Full database dump with schema and data
  - JSON: Portable format with metadata and table data as arrays
  - CSV: ZIP archive with metadata.json + per-table CSV files
- ✅ **External Import Support** - Import databases from SQL, JSON, or CSV/ZIP sources
  - Create new database or import into existing
  - Automatic schema inference from JSON/CSV metadata
  - Table preview showing row counts before import
- ✅ **Batch Export Format Selection** - Choose SQL/JSON/CSV format for bulk downloads
  - Format dropdown when databases are selected
  - Progress indicator with database name and progress bar

### Enhancements
- ✅ **Export Rate Limiting** - 300ms inter-table delay with exponential backoff
- ✅ **Import Cache Refresh** - Database list auto-refreshes after import
- ✅ **Local vs Production Auto-detect** - Vite auto-loads .env.development

### Security
- ✅ **Node.js 22-alpine** - Upgraded from Node 20 (EOL April 2026)
- ✅ **CodeQL Escaping Fix** - Fixed incomplete string escaping bypass

---

## ✅ Completed in v2.1.0

### Major Features
- ✅ **AI Search Integration** - Semantic search over database schemas and data using Cloudflare AI Search (AutoRAG)
  - D1→R2 connector pattern for markdown export and indexing
  - Natural language queries with AI-generated SQL suggestions
- ✅ **13-Event Webhook Engine** - Expanded webhook events for cleaner external integrations
  - New events: table_create, table_delete, table_update, backup_complete, restore_complete, import_complete, export_complete, bulk_delete_complete, schema_change
  - Backward-compatible aliases for existing events
- ✅ **Health Dashboard** - At-a-glance system health overview
  - Health score (0-100) based on backup coverage, job failures, and replication
  - Low backup coverage alerts and failed backup tracking

### Enhancements
- ✅ **FTS5 Warning for Scheduled Backups** - Visual warning when configuring backups for databases with FTS5 tables
- ✅ **TailwindCSS v4 Upgrade** - Migrated to CSS-first configuration

### Security
- ✅ **jspdf Update** - Updated to 4.0.0 to address path traversal vulnerability
- ✅ **glob CVE** - Proactively addressed command injection vulnerability

### CI/CD
- ✅ **Explicit Docker Gating** - Docker builds now require lint + CodeQL to pass
- ✅ **Dependabot Grouping** - 8 npm dependency groups for cleaner PR management

---

## ✅ Completed in v2.0.0

### Major Features
- ✅ **Drizzle ORM Console** - Introspect, migrate, push, and export TypeScript schemas
- ✅ **Scheduled R2 Backups** - Daily/weekly/monthly automated backups with cron triggers
- ✅ **Metrics Dashboard** - Query volume, latency, rows read, and storage trends via GraphQL Analytics
- ✅ **Unified Backup & Restore Hub** - Undo history and R2 backups in one dialog with bulk operations
- ✅ **Comprehensive Safety Backups** - Automatic backups for delete, rename, STRICT mode, FTS5 convert
- ✅ **SQL Formatter & Autocomplete Toggle** - One-click formatting and preference persistence
- ✅ **Table-Level R2 Backup/Restore** - Backup/restore individual tables from table cards
- ✅ **STRICT Mode Enhancements** - Create with STRICT mode, pre-conversion validation
- ✅ **Generated Column Support** - STORED/VIRTUAL computed columns
- ✅ **Create All Indexes Button** - One-click apply all recommendations

### Performance
- ✅ **ER Diagram Optimization** - Single API call instead of N+1 (60-70% faster)
- ✅ **Comprehensive Client-Side Caching** - 5-minute TTL for tables, schemas, FKs, indexes
- ✅ **Parallel Batch Processing** - Index Analyzer processes 5 tables at a time

### UI/UX
- ✅ **Database & Table List Views** - Toggle between grid and sortable list views
- ✅ **Fullscreen Mode for Graphs** - FK Editor and ER Diagram fullscreen toggle
- ✅ **Sticky Navigation** - Fixed header with backdrop blur
- ✅ **Expanded Color Picker** - 27 colors organized by hue family
- ✅ **Always-Visible Undo History** - Header badge with total undo count

---

## 🚧 Planned Features (Prioritized)

### 1. AI-Assisted Query Optimization ⭐⭐

**Benefit:** Medium  
**Difficulty:** 🟡 Medium

Suggest query optimizations based on execution plans and index analysis.

### 2. Dependency Export ⭐⭐

**Benefit:** Low-Medium  
**Difficulty:** 🟢 Low

Export schema relationships as JSON or documentation files for external tools.

### 3. Force Delete Mode ⭐

**Benefit:** Low  
**Difficulty:** 🟢 Low

Developer-only toggle to bypass FK constraints with audit logging in job history.

---

## 💡 Feature Requests

Have an idea? [Open a discussion](https://github.com/neverinfamous/d1-manager/discussions) on GitHub!

---

## 🔄 Recent Changes

See **[[Changelog]]** for detailed version history.

---

## 🤝 Contributing

Want to implement a feature? See **[[Contributing Guide]]** for guidelines.

### Good First Issues
- Documentation improvements
- UI/UX enhancements
- Additional export formats
- Accessibility improvements

---

**Version:** 2.3.0  
**Last Updated:** January 7, 2026  
**Status:** Active Development

