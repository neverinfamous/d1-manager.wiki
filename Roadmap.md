# Roadmap

Planned features and improvements for D1 Database Manager.

## Completed Features ✅

See **README.md** in the main repository for the complete list of implemented features.

**Highlights:**
- ✅ Full database CRUD operations
- ✅ Advanced table management
- ✅ Query console with history
- ✅ Row-level filtering
- ✅ Foreign key dependency analysis
- ✅ **Cascade Impact Simulator** (v1.0.0)
- ✅ Cross-database search
- ✅ Database comparison
- ✅ Migration wizard
- ✅ Column management
- ✅ Bulk operations
- ✅ Theme support

## Planned Features (Prioritized)

From **README.md** in the main repository:

### 1. Undo / Rollback Last Operation ⭐⭐⭐⭐½

**Benefit:** High  
**Difficulty:** 🔴 High

Instantly revert recent schema or data changes for safer experimentation.

### 2. Foreign Key Visualizer / Editor ⭐⭐⭐⭐½

**Benefit:** High  
**Difficulty:** 🔴 High

Interactive graph to view and edit table relationships in real time.

### 3. FTS5 Virtual Table Management ⭐⭐⭐⭐

**Benefit:** High  
**Difficulty:** 🔴 High

Create and manage full-text search indexes (FTS5) with tokenizers, ranking (bm25), highlighting, and query performance metrics.

### 4. Constraint Validator ⭐⭐⭐⭐

**Benefit:** High  
**Difficulty:** 🟡 Medium

Detect orphaned records and broken foreign key references before destructive operations.

### 5. Index Analyzer ⭐⭐⭐½

**Benefit:** Medium-High  
**Difficulty:** 🟡 Medium

Suggest missing or suboptimal indexes based on schema and query patterns.

### 6. Relationship Diagram ⭐⭐⭐½

**Benefit:** Medium-High  
**Difficulty:** 🟡 Medium

Auto-generate an ER-style diagram showing all table relationships.

### 7. Advanced Row Filters ⭐⭐⭐

**Benefit:** Medium  
**Difficulty:** 🟡 Medium

Add OR logic, BETWEEN, IN, and preset filters in the data browser.

### 8. Quick Navigation Links ⭐⭐½

**Benefit:** Medium  
**Difficulty:** 🟢 Low

Add direct navigation between dependent tables with breadcrumbs.

### 9. Circular Dependency Detector ⭐⭐½

**Benefit:** Medium  
**Difficulty:** 🟡 Medium

Detect and warn users about circular foreign key chains.

### 10. Dependency Export ⭐⭐

**Benefit:** Low-Medium  
**Difficulty:** 🟢 Low

Export schema relationships as JSON or documentation files.

### 11. Force Delete Mode ⭐

**Benefit:** Low  
**Difficulty:** 🟢 Low

Developer-only toggle to bypass FK constraints (with audit logging).

## Feature Requests

Have an idea? [Open a discussion](https://github.com/neverinfamous/d1-manager/discussions) on GitHub!

## Contributing

Want to implement a feature? See **[[Contributing Guide]]** for guidelines.

---

**Version:** 1.0.0  
**Last Updated:** November 2, 2025  
**Status:** Active Development

