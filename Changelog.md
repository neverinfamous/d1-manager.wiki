# Changelog

Version history and updates for D1 Database Manager.

## Version 1.1.1 (November 30, 2025)

**Status:** Production/Stable

### Added
- **Database Search Filter** - Quickly find databases by name with search box on database list page

### Changed
- **TypeScript Strictest Mode** - Achieved full compliance with TypeScript's strictest compiler options
  - `exactOptionalPropertyTypes` and `noUncheckedIndexedAccess` fully enforced
  - Zero errors across frontend and worker codebases
  - Improved type safety for API responses and state management

### Fixed
- **Insert Row NOT NULL Constraint** - Fixed insert failing with "NOT NULL constraint failed" for columns with default values
  - Columns with NOT NULL + default are now omitted from INSERT so SQLite applies the default
  - Previously failed because NULL was explicitly inserted instead of omitting the column
- **WAF-Blocked Request Error Handling** - Improved error messages when Cloudflare WAF blocks requests
  - 403 Forbidden now shows friendly message instead of JSON parse error
  - Handles cases where WAF returns HTML error page instead of JSON
- **Database Rename** - Fixed rename operation failing with "Database operation failed" error
  - Updated to use D1's new multi-step import API (init → upload → ingest → poll)
  - Added proper handling for immediate export completion on small databases
- **Database Upload (JSON)** - Fixed database upload failing when importing JSON format files
- **Foreign Key Visualizer/Editor** - Fixed multiple issues preventing FK operations:
  - Edges now render properly between tables (added ReactFlow Handle components)
  - Edit/Delete panel repositioned to be visible and clickable
  - Fixed constraint parsing for column names with underscores (e.g., `user_email`)
  - Fixed table recreation regex for quoted identifiers and CONSTRAINT prefix
  - Removed broken Controls/MiniMap components causing layout issues
  - Added dashed line styling for ON UPDATE actions
  - Added hint: "Click on a line/edge to edit or delete a constraint"
  - Added tooltip for Add FK button
- **ER Diagram** - Removed non-functional SVG export, removed MiniMap, improved Legend styling
- **Circular Dependency Detector** - Custom dark-mode controls, fixed navigation button
- **FTS5 Search** - Fixed regex escaping bug in query sanitizer that caused "Invalid regular expression" errors
- **Porter Stemmer Tokenizer** - Fixed tokenizer constructor error by properly wrapping unicode61
- **FTS5 "Convert Table" Button** - Now only appears when there are regular tables AND no existing FTS5 tables
- **Advanced Tokenizer Configuration** - Section now properly shows/hides based on tokenizer capabilities
- **Accessibility Improvements** - Fixed form field label associations in Convert Table, FTS5 Schema Designer, and Schema Designer dialogs

### Security
- **Stack Trace Exposure** - Removed internal stack traces from FTS5 error responses (now logged server-side only)
- **Docker: Busybox CVEs** - Upgraded busybox 1.37.0-r19 → 1.37.0-r20 fixing CVE-2025-46394 and CVE-2024-58251
- **Docker: ARM64 Build** - Switched to native ARM64 runners to fix QEMU emulation failures

---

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

**Current Version:** 1.1.1  
**Last Updated:** November 30, 2025  
**Status:** Production/Stable

