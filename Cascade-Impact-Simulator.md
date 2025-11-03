# Cascade Impact Simulator

The **Cascade Impact Simulator** is an enterprise-grade feature that provides comprehensive visualization and analysis of cascading DELETE operations before they are executed. This powerful tool helps prevent accidental data loss and provides complete transparency into foreign key relationships.

## Overview

When deleting rows or tables in a database with foreign key constraints, the deletion can cascade to related tables, potentially affecting hundreds or thousands of rows across multiple tables. The Cascade Impact Simulator analyzes these relationships and shows you exactly what will happen before you commit to the deletion.

## Key Features

### 1. Interactive Graph Visualization

The simulator uses ReactFlow to render an interactive dependency graph showing all affected tables and their relationships:

- **Color-Coded Nodes**
  - **Red** - Source table/row being deleted
  - **Yellow** - CASCADE tables (rows will be automatically deleted)
  - **Blue** - SET NULL tables (foreign keys will be set to NULL)
  - **Gray** - RESTRICT tables (will block the deletion)

- **Interactive Controls**
  - Zoom and pan to explore large graphs
  - Minimap for navigation
  - Animated edges showing CASCADE actions
  - Click nodes to see details

### 2. Theoretical Simulation

The simulator performs a **non-destructive** analysis without executing any writes to the database:

- **Recursive Graph Traversal** - Uses BFS (Breadth-First Search) to find all cascade paths
- **Row Count Estimation** - Calculates affected rows at each cascade level
- **Circular Dependency Detection** - Identifies circular foreign key references
- **Depth Limiting** - Prevents infinite loops by limiting to 10 cascade levels
- **Constraint Analysis** - Detects RESTRICT/NO ACTION constraints that would block deletion

### 3. Detailed Impact Analysis

The Details tab provides comprehensive breakdowns:

- **Impact Summary**
  - Total rows affected across all tables
  - Number of affected tables
  - Maximum cascade depth
  - Number of CASCADE actions

- **Warnings System**
  - **High Severity** - Large-scale cascades (>100 rows), deep cascades (>5 levels)
  - **Medium Severity** - Moderate cascades (10-100 rows), medium depth (3-5 levels)
  - **Low Severity** - Small-scale cascades (<10 rows)

- **Affected Tables by Depth**
  - Organized by cascade level (0, 1, 2, etc.)
  - Before and after row counts
  - Action type for each table

- **Blocking Constraints**
  - Lists tables with RESTRICT or NO ACTION constraints
  - Shows why deletion might fail

- **Circular Dependencies**
  - Identifies tables with circular foreign key relationships
  - Warns about potential issues

### 4. Multi-Format Export

Export the simulation results for documentation, auditing, or analysis:

- **CSV Export**
  - Tabular format with all affected entities
  - Includes table names, actions, row counts, depths, and severity
  - Summary statistics appended
  - Warnings and constraints sections included

- **JSON Export**
  - Complete graph structure with metadata
  - Statistics object
  - All cascade paths, warnings, and constraints
  - Machine-readable format for automation

- **Text Export**
  - Human-readable summary report
  - Formatted with headers and sections
  - Easy to read and share
  - Includes all analysis details

- **PDF Export**
  - Visual graph screenshot
  - Summary statistics
  - Warnings and affected tables
  - Professional format for documentation

## Access Points

### Row Deletion (TableView)

When deleting a row from the table data browser:

1. Click the delete icon next to any row
2. In the confirmation dialog, click **"Simulate Cascade Impact"**
3. The simulator opens with analysis for that specific row
4. Review the impact before proceeding with deletion

**Technical Details:**
- Automatically builds WHERE clause from primary key columns
- Simulates deletion of single or multiple rows
- Shows cascade impact specific to the selected row(s)

### Table Deletion (DatabaseView)

When deleting an entire table:

1. Select a table and click the delete button
2. In the confirmation dialog, click **"Simulate Cascade Impact"**
3. The simulator shows impact of dropping the entire table
4. Review before confirming table deletion

**Technical Details:**
- Analyzes all foreign key relationships
- Shows impact on all dependent tables
- Calculates total row counts across entire table

## Usage Workflow

### Step 1: Initiate Simulation

- Navigate to the delete operation (row or table)
- Click the "Simulate Cascade Impact" button in the delete dialog
- Wait for analysis to complete (usually <2 seconds)

### Step 2: Review Visualization

- **Graph Tab** - Examine the interactive dependency graph
  - Red node is your deletion source
  - Follow yellow paths to see CASCADE effects
  - Check blue nodes for SET NULL operations
  - Gray nodes indicate blocking constraints

- Use zoom and pan to explore large graphs
- Hover over nodes to see details
- Follow edges to understand relationships

### Step 3: Analyze Details

- **Details Tab** - Review comprehensive analysis
  - Check Impact Summary for overview
  - Read all warnings carefully
  - Review affected tables by depth
  - Verify no unexpected CASCADE actions
  - Check for blocking constraints

### Step 4: Export (Optional)

- **Export Tab** - Generate reports if needed
  - Choose CSV for spreadsheet analysis
  - Choose JSON for programmatic processing
  - Choose Text for easy sharing
  - Choose PDF for formal documentation

### Step 5: Make Informed Decision

- Return to the delete dialog
- Proceed with deletion if acceptable
- Cancel if impact is too severe
- Modify foreign key constraints if needed

## Technical Implementation

### Backend

**API Endpoint:** `POST /api/tables/:dbId/simulate-cascade`

**Request Body:**
```json
{
  "targetTable": "posts",
  "whereClause": "id = 42"
}
```

**Algorithm:**
1. Count rows matching WHERE clause (or all rows if no clause)
2. Query `PRAGMA foreign_key_list()` for all tables
3. Build dependency graph using BFS traversal
4. Calculate row counts at each cascade level
5. Detect circular dependencies
6. Generate warnings based on thresholds
7. Return structured simulation result

**Performance:**
- Optimized for schemas with 100+ tables
- Typical simulation completes in <2 seconds
- Uses connection pooling and batch queries
- Caches foreign key metadata

### Frontend

**Components:**
- `CascadeImpactSimulator.tsx` - Main dialog component with tabs
- `CascadeSimulationEngine.ts` - Graph processing and layout
- `CascadeExportService.ts` - Multi-format export functionality

**Dependencies:**
- **ReactFlow** (v11.10.4) - Interactive graph visualization
- **dagre** - Hierarchical graph layout algorithm
- **jsPDF** (v2.5.1) - PDF generation
- **html2canvas** (v1.4.1) - Graph screenshot capture

**Layout Algorithm:**
- Nodes grouped by cascade depth
- Horizontal spacing: 250px
- Vertical spacing: 150px
- Automatic center alignment
- Dagre hierarchical layout for complex graphs

## Examples

### Example 1: Simple CASCADE

**Scenario:** Deleting a user with CASCADE on posts

```
users (1 row) [RED]
  └─> posts (15 rows) [YELLOW] CASCADE
       └─> comments (87 rows) [YELLOW] CASCADE
```

**Impact:**
- Total: 103 rows affected
- Depth: 2 levels
- Severity: Medium

### Example 2: SET NULL Action

**Scenario:** Deleting a post with SET NULL on user's last_post_id

```
posts (1 row) [RED]
  ├─> comments (12 rows) [YELLOW] CASCADE
  └─> users (1 row) [BLUE] SET NULL (last_post_id)
```

**Impact:**
- Total: 13 rows deleted, 1 updated
- Depth: 1 level
- Severity: Low

### Example 3: RESTRICT Blocking

**Scenario:** Deleting a category with RESTRICT on products

```
categories (1 row) [RED]
  └─> products (5 rows) [GRAY] RESTRICT
```

**Impact:**
- Deletion will be blocked
- Must delete or reassign products first
- Severity: High (operation will fail)

### Example 4: Circular Dependency

**Scenario:** Tables with mutual foreign keys

```
users (1 row) [RED]
  └─> profiles (1 row) [YELLOW] CASCADE
       └─> users (circular reference detected)
```

**Impact:**
- Circular dependency warning
- Cascades resolved by SQLite
- Review relationships carefully

## Best Practices

### 1. Always Simulate Before Deleting

- **Critical Operations** - Simulate every deletion in production
- **Large Tables** - Simulate when deleting from tables with >1000 rows
- **Foreign Keys** - Always simulate when foreign keys exist

### 2. Review Warnings Carefully

- **High Severity** - Consider alternatives to deletion
- **Deep Cascades** - Verify relationships are correct
- **Large Impact** - Export report for documentation

### 3. Export for Documentation

- **Audit Trail** - Save PDF reports for compliance
- **Team Review** - Share reports before major deletions
- **Historical Record** - Keep JSON exports for analysis

### 4. Handle Blocking Constraints

- **RESTRICT** - Delete dependent rows first
- **NO ACTION** - Similar to RESTRICT, resolve dependencies
- **Modify Constraints** - Consider changing to CASCADE or SET NULL if appropriate

### 5. Performance Considerations

- **Large Databases** - Simulation may take longer (>2 seconds)
- **Complex Schemas** - Deep hierarchies increase analysis time
- **Timeout** - Simulator has 30-second timeout

## Limitations

### Current Limitations

1. **Single Table Source** - Simulates one table/row at a time (not bulk)
2. **Depth Limit** - Maximum 10 cascade levels to prevent infinite loops
3. **Row Count Estimation** - Simplified calculation (assumes all rows reference parent)
4. **Trigger Effects** - Does not simulate database triggers
5. **Transaction Rollback** - Not a true "dry-run" with actual deletion

### Future Enhancements

- **Bulk Simulation** - Simulate multiple table deletions at once
- **Trigger Simulation** - Include trigger effects in analysis
- **True Dry-Run** - Execute DELETE in transaction and rollback
- **Performance Metrics** - Show estimated deletion time
- **Comparison Mode** - Compare multiple deletion strategies

## Troubleshooting

### Simulation Takes Too Long

**Problem:** Simulation doesn't complete within 30 seconds

**Solutions:**
- Check for very deep foreign key hierarchies
- Verify no infinite circular dependencies
- Simplify foreign key constraints if possible
- Contact support if issue persists

### Inaccurate Row Counts

**Problem:** Simulated counts don't match actual results

**Cause:** Simplified estimation algorithm

**Solution:**
- Row counts are estimates, not exact
- Use for understanding scale, not precision
- Run actual COUNT queries for exact numbers

### Graph Too Complex

**Problem:** Too many nodes to visualize effectively

**Solutions:**
- Use zoom and pan controls
- Check minimap for overview
- Focus on specific cascade paths
- Export to JSON for programmatic analysis

### Missing Dependencies

**Problem:** Some relationships not shown

**Causes:**
- Foreign keys not properly defined
- Constraints created without foreign keys
- Indirect relationships through views

**Solutions:**
- Verify foreign key definitions
- Check PRAGMA foreign_key_list manually
- Document indirect relationships separately

## API Reference

### Simulate Cascade Impact

**Endpoint:** `POST /api/tables/:dbId/simulate-cascade`

**Parameters:**
- `dbId` (path) - Database UUID
- `targetTable` (body) - Table name being deleted from
- `whereClause` (body, optional) - WHERE clause for row deletion

**Response:**
```json
{
  "targetTable": "posts",
  "whereClause": "id = 42",
  "totalAffectedRows": 103,
  "maxDepth": 2,
  "cascadePaths": [...],
  "affectedTables": [...],
  "warnings": [...],
  "constraints": [...],
  "circularDependencies": [...]
}
```

**Error Codes:**
- `400` - Invalid request (missing targetTable)
- `404` - Database or table not found
- `500` - Simulation failed

## Related Features

- **[[Foreign Key Dependencies]]** - View basic dependencies before simulator
- **[[Table Operations]]** - Table deletion operations
- **[[Database Management]]** - Database-level operations
- **[[Bulk Operations]]** - Multi-table operations

## See Also

- [[API Reference]] - Complete API documentation
- [[Architecture]] - Technical architecture details
- [[Troubleshooting]] - Common issues and solutions

---

**Last Updated:** November 3, 2025  
**Feature Status:** ✅ Production Ready
