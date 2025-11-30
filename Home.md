# D1 Database Manager Wiki

*Last Updated November 29, 2025*

Welcome to the comprehensive wiki for **D1 Database Manager** - a modern, full-featured web application for managing Cloudflare D1 databases with enterprise-grade authentication.

## 🎯 Quick Links

- **[Live Demo](https://d1.adamic.tech/)** - Try it in action
- **[GitHub Repository](https://github.com/neverinfamous/d1-manager)**
- **[Docker Hub](https://hub.docker.com/r/writenotenow/d1-manager)**

## 📚 Wiki Contents

### Getting Started
- **[[Installation]]** - Set up D1 Manager locally or in production
- **[[Quick Start Guide]]** - Get up and running in minutes
- **[[Configuration]]** - Environment variables and configuration options
- **[[Authentication Setup]]** - Configure Cloudflare Access (Zero Trust)

### Core Features
- **[[Database Management]]** - Create, rename, delete, and manage databases
- **[[Table Operations]]** - Browse, create, modify, and manage tables
- **[[Query Console]]** - Execute SQL queries with advanced features
- **[[Schema Designer]]** - Visual table creation tool
- **[[Column Management]]** - Add, modify, rename, and delete columns
- **[[Bulk Operations]]** - Multi-select operations for databases and tables
- **[[Job History]]** - Track and monitor bulk operations with event timelines
- **[[Time Travel]]** - View bookmarks, checkpoint history, and CLI restore commands
- **[[Read Replication]]** - Enable/disable global read replicas with D1 Sessions API info
- **[[Undo Rollback]]** - Restore dropped tables, columns, or deleted rows

### Advanced Features
- **[[Bulk Operations]]** - Multi-select operations for databases and tables
- **[[Row Level Filtering]]** - Type-aware filtering with SQL WHERE clauses
- **[[Foreign Key Visualizer]]** - Interactive graph-based relationship management with visual editing
- **[[ER Diagram]]** - Visual entity-relationship diagram for schema documentation
- **[[Foreign Key Dependencies]]** - Relationship analysis and dependency viewer
- **[[Cascade Impact Simulator]]** - Preview deletion cascades with visual graph
- **[[Constraint Validator]]** - Detect and fix data integrity violations
- **[[Index Analyzer]]** - Intelligent index recommendations for optimal performance
- **[[Cross Database Search]]** - Search across multiple databases
- **[[Database Comparison]]** - Compare schemas between databases
- **[[Migration Wizard]]** - Transfer data between databases

### Development
- **[[Architecture]]** - Technical architecture and design patterns
- **[[API Reference]]** - Complete API endpoint documentation
- **[[Local Development]]** - Development environment setup
- **[[Worker Implementation]]** - Cloudflare Worker backend details
- **[[Frontend Architecture]]** - React app structure and components

### Deployment & Operations
- **[[Production Deployment]]** - Deploy to Cloudflare Workers
- **[[Docker Deployment]]** - Run D1 Manager in Docker
- **[[Database Optimization]]** - Indexing, ANALYZE, and performance tuning
- **[[Security Best Practices]]** - Secure your deployment
- **[[Troubleshooting]]** - Common issues and solutions

### Reference
- **[[Technology Stack]]** - Complete list of technologies used
- **[[File Structure]]** - Project organization and key files
- **[[Environment Variables]]** - All configuration options
- **[[Changelog]]** - Version history and updates
- **[[Roadmap]]** - Planned features and improvements

### Contributing
- **[[Contributing Guide]]** - How to contribute to the project
- **[[Development Workflow]]** - Git workflow and best practices
- **[[Code Style Guide]]** - Coding standards and conventions
- **[[Testing Guide]]** - How to test your changes

## 🌟 Key Features at a Glance

### Database Management
- ✅ List & browse all D1 databases with metadata
- ✅ **Search & Filter** - Quickly find databases, tables, and rows
- ✅ Create, rename, and delete databases
- ✅ Bulk operations (download, delete, optimize)
- ✅ **Job History** - Track bulk operations with event timelines
- ✅ Database comparison and migration tools
- ✅ Upload/import SQL files

### Table Operations
- ✅ Browse tables with search functionality
- ✅ View table schemas with column details
- ✅ Paginated table data browser (50 rows/page)
- ✅ Create, rename, delete, and clone tables
- ✅ Bulk table operations (export, clone, delete)
- ✅ Export tables as SQL or CSV

### Advanced Capabilities
- ✅ Row-level filtering with type-aware operators
- ✅ **Foreign Key Visualizer/Editor** - Interactive graph with visual constraint management
- ✅ **ER Relationship Diagram** - Visual schema documentation with multi-format export
- ✅ Foreign key relationship analysis
- ✅ **Cascade Impact Simulator** with interactive graph visualization
- ✅ **Time Travel** - Database bookmarks, checkpoint history, and CLI restore guidance
- ✅ **Read Replication** - Enable/disable global read replicas with D1 Sessions API info
- ✅ **Undo/Rollback System** with 10-operation history per database
- ✅ SQL query console with syntax highlighting
- ✅ Visual schema designer
- ✅ Column management (add, modify, delete)
- ✅ Query history and saved queries
- ✅ Cross-database search

### User Experience
- ✅ Dark/Light/System theme support
- ✅ Responsive design (desktop, tablet, mobile)
- ✅ Beautiful UI with shadcn/ui components
- ✅ Keyboard shortcuts
- ✅ Real-time progress tracking

## 🚀 Version Information

**Current Version:** 1.1.1  
**Last Updated:** November 29, 2025  
**Status:** Production/Stable

### Technology Stack
- **Frontend:** React 19.2.0, Vite 7.1.12, TypeScript 5.9.3
- **UI:** Tailwind CSS 3.4.18, shadcn/ui
- **Backend:** Cloudflare Workers, D1 Database
- **Auth:** Cloudflare Access (Zero Trust)

## 📖 About This Wiki

This wiki provides comprehensive documentation for:
- **Users** - Learn how to use D1 Manager effectively
- **Developers** - Understand the architecture and contribute
- **Operators** - Deploy and maintain production instances

### Navigation Tips

- Use the sidebar (if available) to browse all pages
- Each page has links to related topics
- Code examples are provided throughout
- Screenshots and diagrams illustrate key concepts

## 🤝 Getting Help

- **Bug Reports:** [GitHub Issues](https://github.com/neverinfamous/d1-manager/issues)
- **Feature Requests:** [GitHub Discussions](https://github.com/neverinfamous/d1-manager/discussions)
- **Security Issues:** See [[Security Policy]]

## 📄 License

D1 Database Manager is released under the MIT License. See the [LICENSE](https://github.com/neverinfamous/d1-manager/blob/main/LICENSE) file for details.

---

**Made with ❤️ for the Cloudflare community**

