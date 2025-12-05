# Roadmap

Planned features and improvements for D1 Database Manager.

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

### 1. Cloudflare Workers VPC Support ⭐⭐⭐

**Benefit:** High  
**Difficulty:** 🟡 Medium  
**Priority:** Next Release

Connect D1 databases to Cloudflare Workers VPC for secure private network access.

**Planned Features:**
- VPC configuration in wrangler.toml
- UI indicators for VPC-connected databases
- Documentation for VPC setup and troubleshooting

### 2. Dependency Export ⭐⭐

**Benefit:** Low-Medium  
**Difficulty:** 🟢 Low

Export schema relationships as JSON or documentation files for external tools.

### 3. Force Delete Mode ⭐

**Benefit:** Low  
**Difficulty:** 🟢 Low

Developer-only toggle to bypass FK constraints with audit logging in job history.

### 4. AI-Assisted Query Optimization ⭐⭐

**Benefit:** Medium  
**Difficulty:** 🟡 Medium

Suggest query optimizations based on execution plans and index analysis.

---

## 💡 Feature Requests

Have an idea? [Open a discussion](https://github.com/neverinfamous/d1-manager/discussions) on GitHub!

### Community Requested
- Real-time collaboration (multi-user editing)
- Database versioning and branching
- Query performance profiler
- Custom dashboard widgets
- Mobile app companion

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

**Version:** 2.0.0  
**Last Updated:** December 5, 2025  
**Status:** Active Development

