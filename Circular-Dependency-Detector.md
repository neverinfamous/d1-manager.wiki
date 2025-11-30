# Circular Dependency Detector

Proactive schema analysis tool that identifies and warns about circular foreign key chains to prevent schema design pitfalls.

> **Related Features:** See **[[Foreign Key Visualizer]]** for managing constraints and **[[Foreign Key Dependencies]]** for understanding relationships.

## Overview

The Circular Dependency Detector analyzes your database schema to find circular foreign key chains - situations where tables reference each other in a loop (e.g., A → B → C → A). These circular dependencies can cause unexpected behavior during DELETE operations and indicate potential schema design issues.

**Key Features:**
- **Automatic Detection** - Scans entire database for circular dependency chains
- **Severity Classification** - Categorizes cycles as Low, Medium, or High risk
- **Interactive Visualization** - ReactFlow-powered graph showing only tables in cycles
- **Pre-Add Validation** - Warns before adding foreign keys that would create cycles
- **Breaking Suggestions** - Recommends which constraints to modify
- **Dedicated Tab** - "Circular Dependencies" tab in database view
- **FK Visualizer Integration** - Highlight cycles button with badge count

## Why Circular Dependencies Matter

### The Problem

Circular dependencies occur when foreign key relationships form a loop:

```
users → profiles → settings → users
```

**Risks:**
- **DELETE Complexity** - Deleting from any table in the cycle affects all tables
- **CASCADE Chains** - Can trigger unexpected data loss across multiple tables
- **RESTRICT Deadlocks** - May make it impossible to delete data at all
- **Schema Confusion** - Indicates unclear data ownership and relationships

### Real-World Example

```sql
-- Circular dependency: users ↔ profiles
CREATE TABLE users (
  id INTEGER PRIMARY KEY,
  profile_id INTEGER,
  FOREIGN KEY (profile_id) REFERENCES profiles(id) ON DELETE CASCADE
);

CREATE TABLE profiles (
  id INTEGER PRIMARY KEY,
  user_id INTEGER NOT NULL,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

**Problem:** You cannot delete a user without first deleting their profile, but you cannot delete a profile without deleting the user. The CASCADE operations create a deadlock.

## Accessing the Detector

### In DatabaseView

1. Navigate to any database
2. Click the **"Circular Dependencies"** tab in the navigation bar
3. The detector automatically scans and displays any cycles found

**Tab Location:** Between "Relationships" and "Full-Text Search" tabs

### From Foreign Key Visualizer

In the **"Relationships"** tab (Foreign Key Editor view):

1. Click the **AlertTriangle icon** button in the toolbar
2. If cycles exist, they are highlighted in red with pulsing animation
3. Badge shows the number of detected cycles

## Understanding Detection Results

### No Cycles Detected

```
✓ No Circular Dependencies Detected

Your database schema has no circular foreign key dependencies. 
This is a healthy schema design!
```

**Action:** No action needed. Your schema is well-designed.

### Cycles Found

The detector displays:
- **Total count** of circular dependency cycles
- **Severity level** for each cycle (Low/Medium/High)
- **Tables involved** in each cycle
- **Dependency path** visualization
- **Risk indicators** (CASCADE presence, RESTRICT constraints)

## Detection Algorithm

The Circular Dependency Detector uses depth-first search (DFS) with path tracking:

### How It Works

1. **Build Graph** - Creates adjacency list from all foreign key edges
2. **DFS Traversal** - Visits each node, tracking current path
3. **Cycle Detection** - Identifies when revisiting a node in current path
4. **Extract Cycle** - Captures the loop from the revisited node
5. **Deduplication** - Removes duplicate cycles (same cycle, different start)
6. **Classify Severity** - Assigns risk level based on cycle characteristics

### Severity Classification

**High Severity:**
- Cycle length > 3 tables
- OR contains CASCADE with cycle length > 2
- **Impact:** High risk of unexpected data loss

**Medium Severity:**
- Cycle length = 3 tables
- OR contains CASCADE operations
- **Impact:** Moderate risk requiring careful management

**Low Severity:**
- Cycle length = 2 tables (simple bidirectional)
- AND no CASCADE operations
- **Impact:** Low risk but still a design smell

### Example Algorithm Output

```typescript
{
  tables: ['users', 'profiles', 'settings'],
  path: 'users → profiles → settings → users',
  severity: 'high',
  cascadeRisk: true,
  restrictPresent: false,
  constraintNames: ['fk_profiles_user', 'fk_settings_profile', 'fk_users_setting'],
  message: 'Circular dependency detected: users → profiles → settings → users (contains CASCADE operations)'
}
```

## Using the Detector UI

### Cycle List

Displays all detected cycles with expandable details:

```
┌────────────────────────────────────────┐
│ Detected Cycles (2)                    │
├────────────────────────────────────────┤
│ ⚠️ Cycle 1 (3 tables)        [HIGH]    │
│ ▼                                      │
│   Path: users → profiles → users       │
│   ✗ CASCADE Risk                       │
│   ℹ Has RESTRICT                       │
│                                        │
│   Impact:                              │
│   Circular dependency detected: ...    │
│                                        │
│   [View Graph] [Edit FK]               │
└────────────────────────────────────────┘
```

**Actions:**
- Click **accordion** to expand/collapse details
- Click **View Graph** to visualize the cycle
- Click **Edit FK** to navigate to Foreign Key Editor

### Graph Visualization

Interactive ReactFlow graph showing the cycle:

**Features:**
- **Red nodes** - Tables involved in the selected cycle
- **Animated edges** - Foreign key relationships forming the loop
- **Edge labels** - Shows ON DELETE action for each constraint
- **Pan & Zoom** - Navigate large cycles
- **Zoom Controls** - Custom dark-mode compatible buttons

**Legend:**
- 🔴 **Red edges** - High severity cycles
- 🟡 **Yellow edges** - Medium severity cycles
- ⚪ **Gray edges** - Low severity cycles

### Breaking Suggestions

Recommendations for resolving the cycle:

**Common Strategies:**
1. **Remove Optional FK** - If one relationship isn't critical
2. **Change CASCADE to RESTRICT** - Prevent automatic deletions
3. **Change CASCADE to SET NULL** - Allow orphaned records
4. **Restructure Schema** - Use junction table or rethink relationships

**Example:**
```
Recommendations:
• Consider if all relationships in the cycle are truly necessary
• Change CASCADE constraints to RESTRICT or SET NULL
• Remove optional foreign keys that don't enforce critical rules
• Restructure your schema to use a junction table

Constraints in this cycle:
- fk_profiles_user (profiles → users)
- fk_users_profile (users → profiles)
```

## Pre-Add Validation

When adding a new foreign key, the system automatically checks if it would create a circular dependency.

### How It Works

1. **Select Tables** - Choose source and target tables in FK Editor
2. **Automatic Check** - Backend simulates adding the FK
3. **Cycle Detection** - Identifies if the new FK completes a cycle
4. **Warning Display** - Shows cycle details if detected
5. **Acknowledgment Required** - Checkbox to proceed despite warning

### Warning Dialog

```
┌──────────────────────────────────────────┐
│ ⚠️ Circular Dependency Detected          │
├──────────────────────────────────────────┤
│ Circular dependency detected: users →    │
│ profiles → settings → users              │
│                                          │
│ users → profiles → settings → users      │
│                                          │
│ Severity: HIGH • Contains CASCADE        │
│                                          │
│ □ I understand this will create a        │
│   circular dependency and accept risks   │
│                                          │
│ [Cancel] [Add FK] (disabled)             │
└──────────────────────────────────────────┘
```

**Behavior:**
- **Add FK button disabled** until checkbox is checked
- **Checking animation** shown while simulation runs
- **No blocking** if simulation fails (fail-open for availability)

## FK Visualizer Integration

### Highlight Cycles Button

In the Foreign Key Visualizer toolbar:

**Button:** AlertTriangle icon with badge count

**States:**
- **Disabled** (grayed) - No cycles detected
- **Enabled** - Cycles present, click to highlight
- **Active** (blue) - Highlighting enabled

**Badge:** Shows number of detected cycles (e.g., "3")

### Highlighting Mode

When enabled:
- **Cycle nodes** - Red pulsing border animation
- **Cycle edges** - Red color, increased width, animated
- **Non-cycle elements** - Faded to 30% opacity
- **Clear focus** - Only circular dependencies visible

**To disable:** Click the button again to restore normal view

## API Reference

### Get Circular Dependencies

```http
GET /api/tables/:dbId/circular-dependencies
```

**Response:**
```json
{
  "result": [
    {
      "tables": ["users", "profiles"],
      "path": "users → profiles → users",
      "severity": "medium",
      "cascadeRisk": false,
      "restrictPresent": true,
      "constraintNames": ["fk_profiles_user", "fk_users_profile"],
      "message": "Circular dependency detected: users → profiles → users (contains RESTRICT constraints)"
    }
  ],
  "success": true
}
```

### Simulate Adding Foreign Key

```http
POST /api/tables/:dbId/foreign-keys/simulate
Content-Type: application/json

{
  "sourceTable": "settings",
  "targetTable": "users"
}
```

**Response:**
```json
{
  "result": {
    "wouldCreateCycle": true,
    "cycle": {
      "tables": ["users", "profiles", "settings"],
      "path": "users → profiles → settings → users",
      "severity": "high",
      "cascadeRisk": true,
      "restrictPresent": false,
      "constraintNames": ["fk_profiles_user", "fk_settings_profile"],
      "message": "Circular dependency detected: users → profiles → settings → users (contains CASCADE operations)"
    }
  },
  "success": true
}
```

## Strategies for Breaking Cycles

### Option 1: Remove Optional Relationship

If one FK in the cycle is not strictly necessary:

```sql
-- Before: users ↔ profiles (circular)
ALTER TABLE users DROP CONSTRAINT fk_users_profile;
-- Now: profiles → users (one-way)
```

**When to use:** One direction of the relationship is for convenience only

### Option 2: Change CASCADE to RESTRICT

Prevent automatic deletions:

```sql
-- Before: CASCADE allows automatic deletion
ALTER TABLE profiles 
  DROP CONSTRAINT fk_profiles_user,
  ADD CONSTRAINT fk_profiles_user 
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE RESTRICT;
```

**When to use:** You want to preserve the relationship but control deletion order

### Option 3: Use SET NULL

Allow orphaned records:

```sql
-- Make the column nullable first
ALTER TABLE users ALTER COLUMN profile_id DROP NOT NULL;

-- Then change the constraint
ALTER TABLE users 
  DROP CONSTRAINT fk_users_profile,
  ADD CONSTRAINT fk_users_profile 
  FOREIGN KEY (profile_id) REFERENCES profiles(id) ON DELETE SET NULL;
```

**When to use:** The relationship is optional and orphaned records are acceptable

### Option 4: Restructure Schema

Use a junction table to break the cycle:

```sql
-- Before: users ↔ profiles (circular)

-- After: users and profiles independently, linked via user_profiles
CREATE TABLE user_profiles (
  user_id INTEGER NOT NULL,
  profile_id INTEGER NOT NULL,
  PRIMARY KEY (user_id, profile_id),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (profile_id) REFERENCES profiles(id) ON DELETE CASCADE
);
```

**When to use:** The relationship is truly many-to-many or needs to be broken

## Best Practices

### Design Phase

**Before Creating FKs:**
1. Plan your schema relationships on paper
2. Identify natural hierarchies (e.g., user owns profile, not vice versa)
3. Avoid bidirectional references unless absolutely necessary
4. Use the detector during development to catch cycles early

### Using the Detector

**Regular Checks:**
- Run detector after major schema changes
- Check before deploying to production
- Review cycles with your team
- Document intentional cycles with clear justification

**Responding to Warnings:**
- Don't ignore cycle warnings
- Understand the impact before proceeding
- Choose appropriate ON DELETE behaviors
- Test deletion scenarios in development

### Schema Design Principles

**Avoid Circular Dependencies:**
- Establish clear ownership hierarchies
- Use one-way references where possible
- Separate concerns (e.g., authentication vs profile data)
- Consider denormalization for derived relationships

**When Cycles Are Acceptable:**
- Rare advanced use cases only
- Fully documented and understood by team
- Tested thoroughly for DELETE scenarios
- Monitored in production

## Troubleshooting

### False Positives

**Issue:** Detector reports a cycle that doesn't seem problematic

**Check:**
- Is the cycle genuinely circular in the schema?
- Are all FK relationships necessary?
- Could one direction be removed or made optional?

**Resolution:** If the cycle is intentional and well-understood, you can acknowledge and proceed

### Missing Cycles

**Issue:** You suspect a cycle but detector doesn't find it

**Verify:**
```sql
-- Check for foreign keys manually
SELECT * FROM pragma_foreign_key_list('table_name');
```

**Possible Causes:**
- Foreign keys not properly defined in schema
- Using triggers instead of FK constraints
- Application-level relationships not in database

### Performance

**Issue:** Detection is slow on large databases

**Optimization:**
- Algorithm is O(V + E) where V = tables, E = foreign keys
- Should be fast even for 100+ tables
- If slow, check for network issues or Worker timeouts

## Related Features

- **[[Foreign Key Visualizer]]** - Interactive graph editor for managing foreign keys
- **[[Foreign Key Dependencies]]** - Pre-deletion dependency analysis
- **[[Foreign Key Navigation]]** - Navigate between related tables
- **[[Cascade Impact Simulator]]** - Detailed deletion impact preview
- **[[Constraint Validator]]** - Check data integrity violations

## Next Steps

- **[[Foreign Key Visualizer]]** - Manage and modify foreign key constraints
- **[[Table Operations]]** - Learn about table management
- **[[Schema Designer]]** - Design tables with proper relationships
- **[[API Reference]]** - Programmatic access to detector

---

**Need Help?** See [[Troubleshooting]] or [open an issue](https://github.com/neverinfamous/d1-manager/issues).

