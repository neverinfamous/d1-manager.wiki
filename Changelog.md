# Changelog

Version history and updates for D1 Database Manager.

## Unreleased

**Status:** Development

### Added
- **Database Rename Verification** - Comprehensive integrity verification before deleting original database
  - Validates table counts match between source and target
  - Verifies row counts for all tables  
  - Checks schema structure (column counts)
  - Automatic rollback if verification fails
  - Real-time progress indicator with verification step

### Changed
- **Database Rename Error Handling** - Enhanced error messages with multi-line support
- **FTS5 Detection** - Added immediate detection and blocking for databases with FTS5 tables

### Fixed
- **FTS5 Export Limitation** - Databases with FTS5 (Full-Text Search) virtual tables cannot be renamed
  - D1's export API does not support virtual tables (FTS5)
  - Now provides immediate, clear error message instead of 2-minute timeout
  - Lists specific FTS5 tables that prevent export
  - See **[[Database Management#FTS5 Limitations]]** for details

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

No migrations needed for v1.0.0 release.

## Contributing

See **[[Contributing Guide]]** for how to contribute.

---

**Current Version:** 1.0.0  
**Last Updated:** November 2, 2025  
**Status:** Production/Stable

