# ER Relationship Diagram

Visual entity-relationship diagram for understanding database schema at a glance.

## Overview

The ER (Entity-Relationship) Diagram provides a read-only, visual representation of your database schema, showing all tables with their primary keys, foreign keys, and relationships. Unlike the Foreign Key Visualizer/Editor which allows you to modify constraints, the ER Diagram focuses purely on visualization and documentation, making it perfect for understanding complex schemas and generating documentation.

**Key Features:**
- **Visual Schema Display** - See all tables with column details
- **Primary & Foreign Key Indicators** - 🔑 for primary keys, 🔗 for foreign keys
- **Interactive Navigation** - Click tables to view their data
- **Multiple Layouts** - Hierarchical (top-down) and force-directed (clustered)
- **Multi-Format Export** - PNG images, SVG vectors, and JSON data
- **Color-Coded Relationships** - Visual distinction by CASCADE, RESTRICT, SET NULL
- **Read-Only Mode** - Focused on understanding, not editing
- **Zoom & Pan Controls** - Navigate large schemas easily

## Accessing the ER Diagram

### In DatabaseView

The ER Diagram is accessible within the Relationships tab using a view toggle:

1. Navigate to a database
2. Click the **"Relationships"** tab
3. Select **"ER Diagram"** from the view toggle (default is "Foreign Key Editor")
4. The diagram loads automatically showing all tables and relationships

**Tab Location:** Database-level navigation tabs  
**View Toggle:** Top of Relationships tab content area

## Visual Elements

### Table Nodes

Each table is displayed as a card showing:

```
┌─────────────────────────┐
│ users                   │ ← Table name (header)
├─────────────────────────┤
│ 🔑 id          INTEGER  │ ← Primary key
│ 🔗 manager_id  INTEGER  │ ← Foreign key
│    name        TEXT     │ ← Regular column
│    email       TEXT     │
│    created_at  TEXT     │
└─────────────────────────┘
```

**Node Components:**
- **Header** - Table name in primary color
- **Column Icons:**
  - 🔑 (key emoji) - Primary key column
  - 🔗 (link emoji) - Foreign key column
  - No icon - Regular column
- **Column Details** - Name and data type
- **Hover Effect** - Shadow highlights on hover
- **Click Action** - Navigate to table data view

**Visual Properties:**
- Minimum width: 250px
- Maximum height: 300px (scrollable if more columns)
- Border: 2px primary color
- Rounded corners for modern look

### Relationship Edges

Edges (lines) represent foreign key constraints:

**Edge Colors (by ON DELETE action):**
- 🟡 **Yellow** (#eab308) - CASCADE (deletes propagate)
- 🔴 **Red** (#ef4444) - RESTRICT (blocks deletion)
- 🔵 **Blue** (#3b82f6) - SET NULL (nullifies FK)
- ⚪ **Gray** (#6b7280) - NO ACTION (default)

**Edge Features:**
- **Direction** - Arrow points from child to parent table
- **Label** - Shows ON DELETE action (if not NO ACTION)
- **Stroke Width** - 2px for visibility
- **Marker** - Closed arrow at target

**Example:**
```
posts ──[user_id]──> users
      (CASCADE)
```

### Legend

The legend appears in the bottom-right corner showing:

```
Legend:
🔑 Primary Key
🔗 Foreign Key
─── CASCADE (yellow line)
─── RESTRICT (red line)
─── SET NULL (blue line)
```

## Layout Options

### Hierarchical Layout (Default)

Uses the dagre algorithm for top-to-bottom hierarchical arrangement:

**Characteristics:**
- Parent tables positioned at top
- Child tables positioned below
- Clear dependency flow
- Optimal for understanding cascade direction
- Automatic rank assignment

**Best For:**
- Databases with clear parent-child relationships
- Understanding data flow and dependencies
- Visualizing cascade operations
- Documentation purposes

**Configuration:**
- Direction: Top to Bottom (TB)
- Node separation: 80px horizontal
- Rank separation: 100px vertical
- Alignment: Upper left

### Force-Directed Layout

Uses physics simulation for natural clustering:

**Characteristics:**
- Tables positioned by relationship strength
- Natural clustering of related tables
- Circular initial arrangement
- Physics-based forces (attraction/repulsion)
- 150 iterations for stability

**Best For:**
- Densely connected schemas
- Finding relationship clusters
- Identifying hub tables
- Alternative visualization perspective

**Physics Parameters:**
- Repulsion force: 5000 (keeps nodes apart)
- Attraction force: 0.01 (pulls related nodes together)
- Damping: 0.85 (stabilizes movement)
- Minimum distance: 200px

**Switching Layouts:**
Use the layout selector in the top-left control panel to toggle between layouts. The graph automatically re-calculates positions and animates to the new layout.

## Interactive Features

### Navigation Controls

**ReactFlow Built-In Controls:**
- **Zoom In** - Click (+) button or scroll up
- **Zoom Out** - Click (-) button or scroll down
- **Fit View** - Click fit button (⊡) to see all nodes
- **Pan** - Click and drag on empty space
- **MiniMap** - Small overview map in bottom-left

**Zoom Range:**
- Minimum: 0.1x (10% - see entire large schema)
- Maximum: 2x (200% - detailed view)
- Smooth zoom with mouse wheel

### Table Navigation

**Click to Navigate:**
1. Click any table node in the diagram
2. Automatically navigates to TableView for that table
3. View and filter table data
4. Use browser back button to return to diagram

**Use Cases:**
- Quick access to table data after reviewing schema
- Navigate between related tables
- Verify data relationships
- Inspect specific columns

### MiniMap

Small overview map showing:
- Entire graph at a glance
- Current viewport (highlighted rectangle)
- Node positions (simplified)
- Click to jump to area

**MiniMap Features:**
- Auto-hides on small screens
- Drag viewport rectangle to pan
- Click area to center viewport
- Always shows full schema

## Export Options

### PNG Image Export

Exports the current diagram view as a high-quality PNG image.

**Process:**
1. Click **"Export as PNG"** button in top-right panel
2. html2canvas captures the ReactFlow viewport
3. Downloads as `{database-name}-er-diagram.png`

**Specifications:**
- Format: PNG (Portable Network Graphics)
- Scale: 2x for high DPI displays
- Background: White (#ffffff)
- Includes: Current zoom and pan view

**Best For:**
- Documentation in Word/PDF documents
- Presentations and slides
- Quick sharing via email/chat
- Embedding in wikis

**File Size:** Typically 100KB - 2MB depending on schema complexity

### SVG Vector Export

Exports as scalable SVG with embedded PNG image.

**Process:**
1. Click **"Export as SVG"** button
2. Captures canvas as PNG
3. Embeds in SVG wrapper
4. Downloads as `{database-name}-er-diagram.svg`

**Specifications:**
- Format: SVG (Scalable Vector Graphics)
- Embedded: High-resolution PNG bitmap
- Scalable: No quality loss when resizing
- Includes: XML metadata (title, dimensions)

**Best For:**
- Professional documentation
- Print materials (scales infinitely)
- Design software import
- Web embedding

**Note:** The SVG contains an embedded PNG (hybrid approach) rather than pure vector paths. This ensures visual consistency while maintaining scalability.

### JSON Data Export

Exports complete schema metadata as structured JSON.

**Process:**
1. Click **"Export as JSON"** button
2. Compiles schema data from current view
3. Downloads as `{database-name}-er-diagram.json`

**JSON Structure:**
```json
{
  "database": "my-database",
  "tables": [
    {
      "name": "users",
      "rowCount": 152,
      "columns": [
        {
          "name": "id",
          "type": "INTEGER",
          "notnull": true,
          "dflt_value": null,
          "pk": true,
          "isForeignKey": false
        },
        {
          "name": "manager_id",
          "type": "INTEGER",
          "notnull": false,
          "dflt_value": null,
          "pk": false,
          "isForeignKey": true
        }
      ]
    }
  ],
  "relationships": [
    {
      "sourceTable": "users",
      "sourceColumn": "manager_id",
      "targetTable": "users",
      "targetColumn": "id",
      "onDelete": "SET NULL",
      "onUpdate": "NO ACTION"
    }
  ],
  "metadata": {
    "exportDate": "2025-11-04T12:00:00.000Z",
    "version": "1.0.0",
    "layoutType": "hierarchical"
  }
}
```

**Best For:**
- Programmatic schema analysis
- Database documentation generators
- CI/CD schema validation
- Version control tracking
- Import into other tools

**Use Cases:**
- Compare schemas across environments
- Generate API documentation
- Create migration scripts
- Audit database changes

## Real-World Examples

### Example 1: Simple Blog System

**Schema:**
```sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT UNIQUE
);

CREATE TABLE posts (
  id INTEGER PRIMARY KEY,
  user_id INTEGER NOT NULL,
  title TEXT NOT NULL,
  content TEXT,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE comments (
  id INTEGER PRIMARY KEY,
  post_id INTEGER NOT NULL,
  user_id INTEGER NOT NULL,
  text TEXT,
  FOREIGN KEY (post_id) REFERENCES posts(id) ON DELETE CASCADE,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

**ER Diagram Visualization:**
```
       users (152 rows)
      /             \
   CASCADE        CASCADE
    /                 \
  posts (487)      comments (1,234)
     |
   CASCADE
     |
  comments
```

**Insights from Diagram:**
- Users is the parent table (no incoming relationships)
- Deleting a user cascades to their posts and comments
- Comments depend on both posts and users
- Three tables, two foreign key relationships from comments

### Example 2: E-commerce System

**Schema:**
```sql
CREATE TABLE customers (id INTEGER PRIMARY KEY);
CREATE TABLE products (id INTEGER PRIMARY KEY);
CREATE TABLE categories (id INTEGER PRIMARY KEY);

CREATE TABLE orders (
  id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL,
  FOREIGN KEY (customer_id) REFERENCES customers(id) ON DELETE RESTRICT
);

CREATE TABLE order_items (
  id INTEGER PRIMARY KEY,
  order_id INTEGER NOT NULL,
  product_id INTEGER NOT NULL,
  FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
  FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE RESTRICT
);

CREATE TABLE product_categories (
  product_id INTEGER,
  category_id INTEGER,
  FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
  FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE CASCADE,
  PRIMARY KEY (product_id, category_id)
);
```

**ER Diagram Insights:**
- Customers protected from deletion if orders exist (RESTRICT)
- Orders cascade to order_items when deleted
- Products protected if in any orders (RESTRICT)
- Product-category is a many-to-many junction table
- Three parent tables: customers, products, categories

**Color Coding:**
- Red edges: customer→order, product→order_item (RESTRICT)
- Yellow edges: order→order_item, product/category→junction (CASCADE)

### Example 3: Self-Referencing Organization

**Schema:**
```sql
CREATE TABLE employees (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  manager_id INTEGER,
  FOREIGN KEY (manager_id) REFERENCES employees(id) ON DELETE SET NULL
);
```

**ER Diagram Visualization:**
```
  employees
      ↺ (self-reference)
   SET NULL
```

**Insights:**
- Single table with self-reference
- Blue edge (SET NULL) indicates manager_id nullified on deletion
- Organizational hierarchy: managers and their reports
- Deleting a manager doesn't delete employees (SET NULL)

## Best Practices

### Using the ER Diagram Effectively

**For Schema Understanding:**
1. Start with hierarchical layout to see data flow
2. Identify root tables (no incoming edges)
3. Follow cascade paths to understand deletion impact
4. Note RESTRICT edges for protected relationships

**For Documentation:**
1. Export as SVG for technical documentation
2. Export as JSON for automated documentation tools
3. Include diagram in onboarding materials
4. Update diagrams when schema changes

**For Communication:**
1. Use PNG exports in presentations
2. Show to non-technical stakeholders
3. Discuss data relationships in meetings
4. Plan migrations based on dependencies

### Comparing with Foreign Key Visualizer

**Use ER Diagram When:**
- Need quick schema overview
- Creating documentation
- Explaining schema to others
- Read-only visualization needed
- Exporting for external use

**Use Foreign Key Visualizer When:**
- Adding new foreign keys
- Modifying constraint behaviors
- Deleting relationships
- Interactive schema editing
- Testing different CASCADE options

**Workflow:**
1. Use ER Diagram to understand current schema
2. Switch to FK Visualizer to make changes
3. Return to ER Diagram to verify changes
4. Export diagram for documentation

## Troubleshooting

### Diagram Not Loading

**Symptoms:**
- Loading spinner persists
- "No tables found" message
- Blank screen

**Possible Causes:**
1. Database has no tables
2. Database has no foreign key relationships
3. Network/API error

**Solutions:**
```bash
# Verify tables exist
wrangler d1 execute <db-name> --remote --command "SELECT name FROM sqlite_master WHERE type='table'"

# Verify foreign keys exist
wrangler d1 execute <db-name> --remote --command "PRAGMA foreign_key_list(table_name)"

# Check browser console for errors
# Click Retry button if temporary network issue
```

### Tables Overlapping

**Cause:** Force-directed layout with many tables

**Solutions:**
1. Switch to hierarchical layout
2. Zoom out to see full schema
3. Use minimap to navigate
4. Consider breaking database into smaller databases

### Export Fails

**PNG/SVG Export Issues:**

**Problem:** "Failed to export" error
**Solution:**
- Ensure diagram is fully loaded
- Try smaller zoom level (less data)
- Check browser console for specific error
- Try different browser (Chrome recommended)

**JSON Export Issues:**

**Problem:** Empty or incomplete JSON
**Solution:**
- Ensure all tables loaded successfully
- Check that schema data was fetched
- Verify no network errors in console

### Performance Issues

**Symptoms:**
- Slow loading with many tables (>50)
- Laggy zoom/pan
- High CPU usage

**Solutions:**
1. Use hierarchical layout (faster than force-directed)
2. Consider database normalization to reduce complexity
3. Close other browser tabs
4. Use filter feature (future enhancement)
5. Export to JSON and use external visualization tool

### Missing Foreign Keys

**Problem:** Expected relationships not showing

**Possible Causes:**
1. Foreign keys not defined in schema (data convention only)
2. Foreign keys added via SQL not reflected yet
3. Cache issue

**Solutions:**
```sql
-- Verify foreign key exists
PRAGMA foreign_key_list(table_name);

-- If missing, add via Foreign Key Visualizer:
-- Switch to "Foreign Key Editor" view
-- Click "Add Foreign Key"
-- Define the relationship

-- Refresh the page to reload data
```

### Column Display Issues

**Problem:** Too many columns, can't see all

**Current Behavior:**
- Node max height: 300px
- Scrollable if more columns

**Workaround:**
- Click table to navigate to full schema view
- Export JSON to see complete column list
- Future enhancement: collapsible column groups

## Keyboard Shortcuts

**Zoom:**
- `+` or `=` - Zoom in
- `-` - Zoom out
- `0` - Reset zoom to 100%
- `Mouse Wheel` - Zoom in/out

**Navigation:**
- `Arrow Keys` - Pan view (when diagram focused)
- `Space + Drag` - Pan view (alternative)

**Actions:**
- `F` - Fit all nodes in view (future enhancement)
- `Esc` - Deselect selected node

## API Integration

The ER Diagram uses existing API endpoints:

**Get Foreign Keys:**
```http
GET /api/tables/:dbId/foreign-keys
```

Returns graph data with nodes (tables) and edges (relationships).

**Get Table Schema:**
```http
GET /api/tables/:dbId/schema/:tableName
```

Used to enrich column data with primary key and foreign key flags.

See **[[API Reference]]** for complete documentation.

## Related Features

- **[[Foreign Key Visualizer]]** - Interactive editor for foreign key constraints
- **[[Foreign Key Dependencies]]** - Pre-deletion impact analysis
- **[[Cascade Impact Simulator]]** - Detailed cascade operation preview
- **[[Schema Designer]]** - Visual table creation tool
- **[[Database Comparison]]** - Compare schemas across databases

## Differences from Foreign Key Visualizer

| Feature | ER Diagram | FK Visualizer |
|---------|-----------|---------------|
| **Purpose** | Visualization & documentation | Interactive editing |
| **Editable** | No (read-only) | Yes (add/modify/delete FKs) |
| **Export** | PNG, SVG, JSON | None |
| **Navigation** | Click to view table data | Optional callback |
| **Focus** | Understanding schema | Managing constraints |
| **Node Display** | All columns with PK/FK icons | First 10 columns |
| **Best For** | Documentation, overview | Constraint management |

## Future Enhancements

**Planned Features:**
1. **Table Filtering** - Show only specific tables and their relationships
2. **Column Type Colors** - Visual distinction for INTEGER, TEXT, etc.
3. **Cardinality Display** - Show 1:1, 1:N, N:M relationship types
4. **Schema Diff View** - Compare two database schemas visually
5. **PDF Export** - Direct PDF generation with custom styling
6. **Notes/Annotations** - Add custom notes to tables in exported diagrams
7. **Print Optimization** - Print-friendly layout and styling

See **[[Roadmap]]** for timeline and priority.

## Next Steps

- **[[Foreign Key Visualizer]]** - Learn to edit relationships
- **[[Schema Designer]]** - Create new tables visually
- **[[Table Operations]]** - Manage tables and data
- **[[API Reference]]** - Programmatic access to schema data

---

**Need Help?** See [[Troubleshooting]] or [open an issue](https://github.com/neverinfamous/d1-manager/issues).

