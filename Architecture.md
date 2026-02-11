# Architecture

Technical architecture and design patterns used in D1 Database Manager.

## System Overview

D1 Manager is a full-stack web application built on Cloudflare's edge platform.

```
┌─────────────────────────────────────────────────────┐
│                    User Browser                     │
│   (React 19 + TypeScript + Tailwind + shadcn/ui)   │
└──────────────────┬──────────────────────────────────┘
                   │ HTTPS + JWT Auth
┌──────────────────▼──────────────────────────────────┐
│            Cloudflare Access (Zero Trust)           │
│         (Authentication & Authorization)            │
└──────────────────┬──────────────────────────────────┘
                   │ Validated JWT
┌──────────────────▼──────────────────────────────────┐
│          Cloudflare Worker (Edge Runtime)           │
│   • Route Handling  • API Logic  • CORS             │
│   • JWT Validation  • D1 Queries • Error Handling   │
└──────┬─────────────────────┬────────────────────────┘
       │                     │
       │                     └──────────────────┐
       │                                        │
┌──────▼───────────────────┐    ┌──────────────▼──────┐
│  Cloudflare D1 (User DBs)│    │ Protected Metadata  │
│  • User databases        │    │ • d1-manager-metadata│
│  • User tables & data    │    │ • kv-manager-metadata│
│  • Managed via REST API  │    │ • Query history     │
│                          │    │ • Saved queries     │
│                          │    │ • Database tracking │
└──────────────────────────┘    └─────────────────────┘
```

## Technology Stack

### Frontend

| Technology   | Version | Purpose                  |
| ------------ | ------- | ------------------------ |
| React        | 19.2.1  | UI library with hooks    |
| TypeScript   | 5.9.3   | Type-safe JavaScript     |
| Vite         | 7.2.7   | Build tool & dev server  |
| Tailwind CSS | 4.1.17  | Utility-first styling    |
| shadcn/ui    | Latest  | Pre-built components     |
| Lucide React | Latest  | Icon library             |
| JSZip        | 3.10.1  | Client-side ZIP creation |

### Backend

| Technology         | Version    | Purpose                    |
| ------------------ | ---------- | -------------------------- |
| Cloudflare Workers | Runtime    | Edge compute platform      |
| Cloudflare D1      | Latest     | SQLite-compatible database |
| Cloudflare Access  | Zero Trust | Enterprise authentication  |
| TypeScript         | 5.9.3      | Type-safe backend code     |
| Wrangler           | 4.58.0     | Deployment & local dev     |

### Development Tools

| Tool     | Purpose         |
| -------- | --------------- |
| ESLint   | Code linting    |
| Prettier | Code formatting |
| esbuild  | Fast bundling   |
| PostCSS  | CSS processing  |

## Project Structure

```
d1-manager/
├── src/                          # Frontend source
│   ├── components/               # React components
│   │   ├── ui/                   # shadcn/ui components
│   │   ├── DatabaseView.tsx      # Database list view
│   │   ├── TableView.tsx         # Table data browser
│   │   ├── QueryConsole.tsx      # SQL query editor
│   │   ├── SchemaDesigner.tsx    # Visual table creator
│   │   ├── FilterBar.tsx         # Row filtering UI
│   │   ├── CrossDatabaseSearch.tsx   # Search feature
│   │   ├── DatabaseComparison.tsx    # Compare schemas
│   │   ├── MigrationWizard.tsx   # Data migration
│   │   └── TableDependenciesView.tsx # FK viewer
│   ├── contexts/                 # React contexts
│   │   └── ThemeContext.tsx      # Theme state
│   ├── hooks/                    # Custom hooks
│   │   └── useTheme.ts           # Theme hook
│   ├── services/                 # API & Auth services
│   │   ├── api.ts                # API client
│   │   └── auth.ts               # Auth helpers
│   ├── utils/                    # Utility functions
│   │   └── filters.ts            # Filter logic
│   ├── lib/                      # Shared libraries
│   │   └── utils.ts              # Tailwind utils
│   ├── App.tsx                   # Main app component
│   ├── main.tsx                  # React entry point
│   └── index.css                 # Global styles + themes
│
├── worker/                       # Cloudflare Worker
│   ├── routes/                   # API route handlers
│   │   ├── databases.ts          # Database CRUD
│   │   ├── tables.ts             # Table operations
│   │   ├── queries.ts            # Query execution
│   │   ├── saved-queries.ts      # Saved queries
│   │   ├── undo.ts               # Undo/rollback operations
│   │   ├── jobs.ts               # Job history and events
│   │   └── time-travel.ts        # Time Travel bookmarks
│   ├── utils/                    # Worker utilities
│   │   ├── auth.ts               # JWT validation
│   │   ├── cors.ts               # CORS headers
│   │   ├── helpers.ts            # Helper functions
│   │   ├── database-tracking.ts  # DB access tracking
│   │   ├── undo.ts               # Undo/rollback helpers
│   │   └── time-travel.ts        # Time Travel helpers
│   ├── types/                    # TypeScript types
│   │   └── index.ts              # Type definitions
│   ├── index.ts                  # Worker entry point
│   └── schema.sql                # Metadata DB schema
│
├── dist/                         # Build output (git-ignored)
├── node_modules/                 # Dependencies (git-ignored)
├── .env                          # Environment vars (git-ignored)
├── wrangler.toml                 # Production config
├── wrangler.dev.toml             # Dev config
├── vite.config.ts                # Vite configuration
├── tailwind.config.js            # Tailwind configuration
├── tsconfig.json                 # TypeScript config (root)
├── tsconfig.app.json             # Frontend TS config
├── tsconfig.node.json            # Node.js TS config
├── package.json                  # Dependencies & scripts
├── components.json               # shadcn/ui config
└── README.md                     # Project documentation
```

## Frontend Architecture

### Component Hierarchy

```
App.tsx
├── ThemeProvider (context)
├── Header
│   ├── Logo
│   ├── ThemeToggle
│   └── Logout Button
└── Main Content
    ├── DatabaseList (home view)
    │   ├── Create Database Dialog
    │   ├── Bulk Operations Toolbar
    │   ├── Database Cards
    │   │   ├── Database Card
    │   │   │   ├── Checkbox
    │   │   │   ├── Metadata
    │   │   │   └── Actions (Browse, Query, Rename)
    │   ├── Upload Dialog
    │   ├── Rename Dialog
    │   └── Delete Confirmation Dialog
    │
    ├── DatabaseView (database detail)
    │   ├── Table List
    │   ├── Search Bar
    │   ├── Create Table Dialog (Schema Designer)
    │   ├── Bulk Table Operations
    │   ├── Cascade Impact Simulator
    │   └── Table Cards
    │       └── Actions (Browse, Schema, Export, etc.)
    │
    ├── TableView (table data)
    │   ├── Filter Bar
    │   ├── Data Grid
    │   ├── Pagination Controls
    │   ├── Column Management UI
    │   │   ├── Add Column Dialog
    │   │   ├── Modify Column Dialog
    │   │   ├── Rename Column Dialog
    │   │   └── Drop Column Confirmation
    │   ├── Dependencies Viewer
    │   └── Cascade Impact Simulator
    │
    ├── QueryConsole
    │   ├── SQL Editor
    │   ├── Execute Button
    │   ├── Results Table
    │   ├── Execution Metrics
    │   ├── Save Query Dialog
    │   ├── Load Query Dialog
    │   └── Query History Panel
    │
    ├── CrossDatabaseSearch
    │   ├── Search Input
    │   ├── Scope Selector
    │   └── Results Display
    │
    ├── DatabaseComparison
    │   ├── Database Selectors
    │   ├── Compare Button
    │   └── Diff Display
    │
    └── MigrationWizard
        ├── Source/Target Selectors
        ├── Table Selection
        ├── Migration Plan
        └── Progress Tracker
```

### State Management

D1 Manager uses React's built-in state management (hooks + context).

**Local State (useState):**

- Component-specific state
- Form inputs
- Dialog visibility
- Loading states

**Context State (useContext):**

- Theme preferences (light/dark/system)
- Persisted to localStorage

**No Redux/MobX:**

- App is simple enough for React state
- Keeps bundle size small
- Reduces complexity

### Routing

Client-side routing without react-router:

```typescript
type View =
  | { type: "list" }
  | { type: "database"; databaseId: string; databaseName: string }
  | {
      type: "table";
      databaseId: string;
      databaseName: string;
      tableName: string;
    }
  | { type: "query"; databaseId: string; databaseName: string };
```

State-based navigation:

- `currentView` state determines which component to render
- Back buttons update `currentView`
- URL query params used for filters (e.g., `?filter_email=contains&filterValue_email=gmail`)

### API Client

Centralized API service (`src/services/api.ts`):

```typescript
class APIService {
  // Database operations
  async listDatabases(): Promise<D1Database[]>;
  async createDatabase(name: string): Promise<D1Database>;
  async deleteDatabase(id: string): Promise<void>;

  // Table operations
  async listTables(dbId: string): Promise<TableInfo[]>;
  async getTableData(dbId: string, tableName: string): Promise<QueryResult>;

  // Query operations
  async executeQuery(dbId: string, query: string): Promise<QueryResult>;

  // ... more methods
}

export const api = new APIService();
```

**Features:**

- Automatic authentication (cookies sent automatically)
- Error handling with meaningful messages
- Type-safe responses with TypeScript
- Progress callbacks for long operations

### Theme System

Three-mode theme system:

```typescript
type Theme = "light" | "dark" | "system";
```

**Implementation:**

```typescript
// ThemeContext.tsx
const ThemeProvider = ({ children }) => {
  const [theme, setTheme] = useState<Theme>('system')

  useEffect(() => {
    const root = window.document.documentElement
    root.classList.remove('light', 'dark')

    if (theme === 'system') {
      const systemTheme = window.matchMedia('(prefers-color-scheme: dark)').matches
        ? 'dark' : 'light'
      root.classList.add(systemTheme)
    } else {
      root.classList.add(theme)
    }
  }, [theme])

  return <ThemeContext.Provider value={{ theme, setTheme }}>
    {children}
  </ThemeContext.Provider>
}
```

**CSS Variables:**

```css
:root {
  --background: 0 0% 100%;
  --foreground: 222.2 84% 4.9%;
  /* ... more variables */
}

.dark {
  --background: 222.2 84% 4.9%;
  --foreground: 210 40% 98%;
  /* ... more variables */
}
```

## Backend Architecture

### Worker Entry Point

```typescript
// worker/index.ts
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    try {
      return await handleApiRequest(request, env);
    } catch (err) {
      console.error("[Worker] Unhandled error:", err);
      return new Response(
        JSON.stringify({
          error: "Internal Server Error",
        }),
        { status: 500 },
      );
    }
  },
};
```

### Request Flow

```
1. Request arrives at Worker
2. CORS headers determined
3. Handle OPTIONS (preflight)
4. Check if localhost (dev mode)
5. Validate JWT (if not localhost)
6. Route to appropriate handler
7. Execute business logic
8. Query D1 databases
9. Return response with CORS headers
```

### Route Handlers

Modular route handlers:

```typescript
// worker/routes/databases.ts
export async function handleDatabaseRoutes(
  request: Request,
  env: Env,
  url: URL,
  corsHeaders: Record<string, string>,
  isLocalDev: boolean,
): Promise<Response>;
```

**Routes:**

- `databases.ts` - Database CRUD operations
- `tables.ts` - Table operations + column management
- `queries.ts` - Query execution + history
- `saved-queries.ts` - Saved queries management
- `undo.ts` - Undo/rollback operations
- `jobs.ts` - Job history and events
- `time-travel.ts` - Time Travel bookmarks and checkpoints

### Authentication Flow

```typescript
// worker/utils/auth.ts
export async function validateAccessJWT(
  request: Request,
  env: Env,
): Promise<string | null> {
  // 1. Extract JWT from CF_Authorization cookie
  const jwt = extractJWT(request);

  // 2. Fetch Cloudflare Access public keys
  const keys = await fetchAccessKeys(env.TEAM_DOMAIN);

  // 3. Verify JWT signature using jose library
  const { payload } = await jwtVerify(jwt, keys, {
    issuer: env.TEAM_DOMAIN,
    audience: env.POLICY_AUD,
  });

  // 4. Return user email from payload
  return payload.email as string;
}
```

### D1 Database Access

Two types of D1 access:

**1. Metadata Database (Worker Binding):**

```typescript
// Direct access via binding
const result = await env.DB.prepare(
  "SELECT * FROM query_history WHERE database_id = ?",
)
  .bind(dbId)
  .all();
```

**2. User Databases (REST API):**

```typescript
// HTTP requests to D1 REST API
const response = await fetch(
  `https://api.cloudflare.com/client/v4/accounts/${env.ACCOUNT_ID}/d1/database/${dbId}/query`,
  {
    method: "POST",
    headers: {
      Authorization: `Bearer ${env.API_KEY}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({ sql: query }),
  },
);
```

**Why Two Methods:**

- Metadata DB: Fast, direct access for app data
- User DBs: Dynamic, any database via API

### Error Handling

Layered error handling:

**1. Route Level:**

```typescript
try {
  // Route logic
} catch (error) {
  return new Response(
    JSON.stringify({
      error: error.message,
      success: false,
    }),
    {
      status: 500,
      headers: corsHeaders,
    },
  );
}
```

**2. Worker Level:**

```typescript
export default {
  async fetch(request, env) {
    try {
      return await handleApiRequest(request, env);
    } catch (err) {
      console.error("[Worker] Unhandled error:", err);
      return new Response(
        JSON.stringify({
          error: "Internal Server Error",
        }),
        { status: 500 },
      );
    }
  },
};
```

**3. Frontend Level:**

```typescript
try {
  const result = await api.someOperation();
} catch (err) {
  setError(err.message);
}
```

### CORS Handling

```typescript
// worker/utils/cors.ts
export function getCorsHeaders(request: Request): Record<string, string> {
  const origin = request.headers.get("Origin");
  const allowedOrigins = [
    "http://localhost:5173",
    "http://localhost:8787",
    // Production origin determined dynamically
  ];

  return {
    "Access-Control-Allow-Origin": allowedOrigins.includes(origin)
      ? origin
      : "",
    "Access-Control-Allow-Methods": "GET, POST, PUT, PATCH, DELETE, OPTIONS",
    "Access-Control-Allow-Headers": "Content-Type, Authorization",
    "Access-Control-Allow-Credentials": "true",
  };
}
```

## Data Flow Examples

### Creating a Database

```
1. User clicks "Create Database"
2. Enter name in dialog
3. Click "Create" button

Frontend (App.tsx):
  handleCreateDatabase()
    → api.createDatabase(name)

API Client (api.ts):
  POST /api/databases { name }
    → fetch(WORKER_API + '/api/databases', {
        method: 'POST',
        body: JSON.stringify({ name }),
        credentials: 'include'
      })

Worker (databases.ts):
  handleDatabaseRoutes()
    → Parse body
    → Validate name
    → Call Cloudflare D1 API:
        POST https://api.cloudflare.com/client/v4/accounts/${ACCOUNT_ID}/d1/database
    → Return database info

Frontend (App.tsx):
  Receive response
    → Update databases state
    → Close dialog
    → Show new database in list
```

### Filtering Table Rows

```
1. User navigates to table view
2. Enter filter value in filter bar
3. Select operator (contains, equals, etc.)

Frontend (TableView.tsx):
  Filter inputs update URL params
    → ?filter_email=contains&filterValue_email=gmail

  useEffect watches URL params
    → Detect change
    → Call loadTableData()

API Client (api.ts):
  GET /api/tables/:dbId/data/:tableName
    ?limit=50&offset=0
    &filter_email=contains
    &filterValue_email=gmail

Worker (tables.ts):
  handleTableRoutes()
    → Parse filter params
    → Build SQL WHERE clause:
        email LIKE '%gmail%'
    → Execute query:
        SELECT * FROM table WHERE email LIKE '%gmail%' LIMIT 50 OFFSET 0
    → Return filtered results

Frontend (TableView.tsx):
  Receive results
    → Update tableData state
    → Render filtered rows
```

## Design Patterns

### 1. Service Pattern

Centralized API access:

```typescript
// api.ts
class APIService {
  async someOperation() {
    // HTTP logic
  }
}

export const api = new APIService();

// Usage in components
import { api } from "./services/api";
```

### 2. Context Pattern

Global state management:

```typescript
// ThemeContext.tsx
export const ThemeContext = createContext<ThemeContextType>(...)
export const ThemeProvider = ({ children }) => { ... }
export const useTheme = () => useContext(ThemeContext)

// Usage in components
const { theme, setTheme } = useTheme()
```

### 3. Custom Hooks Pattern

Reusable logic extraction:

```typescript
// useTheme.ts
export function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) throw new Error("useTheme must be used within ThemeProvider");
  return context;
}
```

### 4. Modular Routes Pattern

Separate route handlers:

```typescript
// worker/index.ts
if (url.pathname.startsWith('/api/databases')) {
  return await handleDatabaseRoutes(...)
}
if (url.pathname.startsWith('/api/tables')) {
  return await handleTableRoutes(...)
}
```

### 5. Error Boundary Pattern

Graceful error handling:

```typescript
try {
  return await handleApiRequest(request, env);
} catch (err) {
  console.error("[Worker] Unhandled error:", err);
  return new Response(
    JSON.stringify({
      error: "Internal Server Error",
    }),
    { status: 500 },
  );
}
```

## Performance Considerations

### Frontend Optimizations

1. **Code Splitting:**
   - Vite automatic code splitting
   - Vendor chunks separated

2. **Tree Shaking:**
   - Unused code removed in production build
   - ES modules for better tree-shaking

3. **Asset Optimization:**
   - CSS minification
   - JavaScript minification (esbuild)
   - Gzip compression by Cloudflare

4. **Lazy Loading:**
   - Components loaded on-demand
   - Large libraries (JSZip) only loaded when needed

### Backend Optimizations

1. **Edge Compute:**
   - Cloudflare Workers run at edge (low latency)
   - Deployed to 300+ locations globally

2. **Connection Pooling:**
   - D1 handles connection pooling automatically
   - No need for manual management

3. **Caching:**
   - Static assets cached aggressively
   - API responses not cached (dynamic data)

4. **Efficient Queries:**
   - Pagination (LIMIT/OFFSET)
   - Indexes on frequently queried columns
   - Prepared statements (SQL injection prevention)

## Security Architecture

### Authentication Layers

```
Layer 1: Cloudflare Access (Zero Trust)
  → Login via Identity Provider (GitHub, Google, etc.)
  → JWT issued on successful auth

Layer 2: Worker JWT Validation
  → Every API request validates JWT
  → Checks signature, issuer, audience
  → Extracts user email

Layer 3: Authorization (future enhancement)
  → Per-database access control
  → Role-based permissions
```

### Data Protection

1. **HTTPS Only:**
   - All traffic encrypted (enforced by Cloudflare)

2. **SQL Injection Prevention:**
   - Prepared statements with parameterization
   - Input validation

3. **XSS Prevention:**
   - React auto-escapes rendered content
   - Content Security Policy headers

4. **CSRF Protection:**
   - Same-origin policy
   - CORS restrictions

5. **Protected System Databases:**
   - Pattern-based protection for `*-metadata` databases
   - Blocks: list visibility, table operations, query execution
   - Prevents corruption of KV Manager, D1 Manager, and other system applications
   - Returns 403 Forbidden for unauthorized access attempts

## Next Steps

- **[[API Reference]]** - Complete API documentation
- **[[Local Development]]** - Development environment
- **[[Production Deployment]]** - Deploy to production
- **[[Contributing Guide]]** - Contribute to the project

---

**Need Help?** See [[Troubleshooting]] or [open an issue](https://github.com/neverinfamous/d1-manager/issues).
