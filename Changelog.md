# Changelog

Version history and updates for D1 Database Manager.

## Version 1.1.0 (November 27, 2025)

**Status:** Production/Stable

### Added
- **Read Replication** - Enable/disable global read replicas with D1 Sessions API support
  - View read replication status for each database in database list (globe badge)
  - Enable/disable read replication via dedicated Replication tab
  - See which region served your queries in Query Console
  - Educational content about Sessions API for user applications
  - Sessions API wrapper for metadata database operations (sequential consistency)
  - New API endpoint: PUT `/api/databases/:dbId/replication`
  - See **[[Read Replication]]** for details
- **Time Travel** - View database bookmarks and manage checkpoints for point-in-time recovery
  - Display current database bookmark with copy-to-clipboard functionality
  - Generate CLI restore commands for Wrangler (`wrangler d1 time-travel restore`)
  - Checkpoint history showing bookmarks captured before destructive operations
  - Manual checkpoint creation for on-demand state snapshots
  - Automatic bookmark capture before DROP TABLE, DROP COLUMN, and DELETE operations
  - Retention period information (30 days Paid / 7 days Free)
  - Dedicated "Time Travel" tab in database view
  - New API endpoints: GET/POST `/api/time-travel/:dbId/bookmark`, `/history`, `/capture`
  - Database schema with `bookmark_history` table for persistent storage
  - See **[[Time Travel]]** for details
- **Job History** - Track and monitor bulk operations with comprehensive job history
  - View all bulk operations (export, import, delete, rename, optimize) in a dedicated page
  - Filter jobs by status, operation type, database, date range, job ID, and minimum errors
  - Sort jobs by started time, completed time, total items, or error count
  - View detailed event timeline for each job with progress milestones
  - Job events include timestamps, processed items, errors, and contextual details
  - Database schema with `bulk_jobs` and `job_audit_events` tables
  - Migration file for existing installations
  - See **[[Job History]]** for details
- **Circular Dependency Detector** - Proactive schema analysis for circular FK chains
  - DFS-based cycle detection algorithm
  - Severity classification (Low/Medium/High)
  - Interactive visualization of cycles
  - Pre-add validation and breaking suggestions
- **Database Rename Verification** - Comprehensive integrity verification before deleting original database
  - Validates table counts match between source and target
  - Verifies row counts for all tables  
  - Checks schema structure (column counts)
  - Automatic rollback if verification fails
  - Real-time progress indicator with verification step

### Changed
- **TypeScript Strict Mode** - Full codebase now passes the most aggressive TypeScript and ESLint strict settings
  - Enabled `exactOptionalPropertyTypes` and `noUncheckedIndexedAccess`
  - Fixed 100+ type errors across frontend and worker for full strict compliance
- **Database Rename Error Handling** - Enhanced error messages with multi-line support
- **FTS5 Detection** - Added immediate detection and blocking for databases with FTS5 tables

### Fixed
- **Database Export Timeout** - Fixed bulk database export hanging indefinitely
  - Export now correctly handles immediate completion from D1 API
  - Small databases export instantly without unnecessary polling
  - Added proper polling parameters for larger databases
- **FTS5 Export UI Notice** - Clear dialog when databases are skipped due to FTS5 tables
  - Shows which databases were skipped and why
  - Lists specific FTS5 table names
  - Non-FTS5 databases export normally
  - See **[[Bulk Operations#FTS5 Limitation]]** for details
- **FTS5 Export Limitation (Rename)** - Databases with FTS5 virtual tables cannot be renamed
  - D1's export API does not support virtual tables (FTS5)
  - Now provides immediate, clear error message instead of 2-minute timeout
  - Lists specific FTS5 tables that prevent export

---

## Version 1.0.0 (November 2, 2025)

**Status:** Production/Stable

### Features

**Database Management:**
- List and browse D1 databases
- Create new databases
- Rename databases (migration-based)
- Delete databases
- Bulk operations (download, delete, optimize)
- Upload/import SQL files

**Table Operations:**
- Browse tables with search
- View table schemas and data
- Create tables (visual designer + SQL)
- Rename, clone, delete tables
- Export tables (SQL/CSV)
- Bulk table operations

**Query Features:**
- SQL query console with syntax highlighting
- Execute queries with Ctrl+Enter
- Query history tracking
- Saved queries management
- CSV export of results
- Skip validation option

**Advanced Features:**
- Row-level filtering (type-aware)
- **Foreign Key Visualizer/Editor** - Interactive graph-based relationship management
- Foreign key dependency analysis
- **Cascade Impact Simulator** with interactive graph
- **Undo/Rollback System** with 10-operation history per database
- Cross-database search
- Database comparison
- Migration wizard
- Column management (add, rename, modify, drop)

**User Experience:**
- Dark/Light/System themes
- Responsive design
- Beautiful shadcn/ui components
- Real-time progress tracking
- URL persistence for filters

### Technology Stack

- React 19.2.0
- TypeScript 5.9.3
- Vite 7.1.12
- Tailwind CSS 3.4.18
- Cloudflare Workers + D1
- Cloudflare Access (Zero Trust)

### Security

- JWT validation
- SQL injection protection
- CORS restrictions
- Audit logging
- Input validation

## Roadmap

See **[[Roadmap]]** for planned features.

## Previous Versions

### v0.9.0 (Beta)
- Initial beta release
- Core features implemented
- Testing phase

### v0.8.0 (Alpha)
- Early alpha release
- Basic functionality
- Internal testing

## Breaking Changes

### v1.0.0
- No breaking changes from beta
- Production-ready release

## Migration Guides

### Upgrading to Latest (from v1.0.0)

If you're upgrading from v1.0.0, run the following to add new features like Job History:

**Update the schema:**

```bash
npx wrangler d1 execute d1-manager-metadata --remote --file=worker/schema.sql
```

This command is safe to run multiple times. It uses `CREATE TABLE IF NOT EXISTS` to add new tables without affecting existing data.

### v1.0.0 Release

No migrations needed for initial v1.0.0 release.

## Contributing

See **[[Contributing Guide]]** for how to contribute.

---

**Current Version:** 1.1.0  
**Last Updated:** November 27, 2025  
**Status:** Production/Stable

