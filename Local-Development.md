# Local Development

Development environment setup and workflow for D1 Database Manager.

## Overview

D1 Manager is designed for easy local development with no Cloudflare credentials required. The system automatically detects localhost and provides mock data for testing.

**Local Development Features:**

- ✅ No authentication required
- ✅ Mock D1 data automatically provided
- ✅ No Cloudflare API keys needed
- ✅ Hot reload for frontend and backend
- ✅ Full UI testing without production setup

## Prerequisites

Before starting, install:

**Required:**

- **Node.js** 20+ ([download](https://nodejs.org/))
- **npm** (comes with Node.js)

**Optional:**

- **Git** (for cloning repository)
- **VS Code** (recommended editor)

**Verify Installation:**

```bash
node --version   # Should show v20.0.0 or higher
npm --version    # Should show 9.0.0 or higher
```

## Quick Start

### 1. Clone Repository

```bash
git clone https://github.com/neverinfamous/d1-manager.git
cd d1-manager
```

### 2. Install Dependencies

```bash
npm install
```

This installs all frontend and backend dependencies.

### 3. Environment (Auto-Configured)

**No configuration needed!** The app auto-detects local vs production:

- During `npm run dev`, Vite auto-loads `.env.development` with localhost URL
- During `npm run build`, uses `window.location.origin` for production

The `.env.development` file is included in the repository and automatically used.

### 4. Start Development Servers

You need **two terminal windows**:

**Terminal 1 - Frontend (Vite):**

```bash
npm run dev
```

**Output:**

```
VITE v7.1.12  ready in 245 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help
```

**Terminal 2 - Worker API (Wrangler):**

```bash
npx wrangler dev --config wrangler.dev.toml --local
```

**Output:**

```
 ⛅️ wrangler 4.58.0
-------------------
⎔ Starting local server...
[wrangler:inf] Ready on http://localhost:8787
```

### 5. Open Application

Navigate to **http://localhost:5173** in your browser.

You'll see mock databases with sample data!

## Development Workflow

### Typical Development Session

**Morning routine:**

```bash
# Terminal 1
cd d1-manager
npm run dev

# Terminal 2 (new window)
cd d1-manager
npx wrangler dev --config wrangler.dev.toml --local

# Browser
# Open http://localhost:5173
```

**Work on features:**

1. Make code changes
2. Save files
3. Hot reload happens automatically
4. Test in browser
5. Repeat

**End of day:**

```bash
# Press Ctrl+C in both terminals to stop servers
```

### Hot Module Replacement (HMR)

**Frontend changes** (instant reload):

- React components
- CSS/Tailwind
- TypeScript files in `src/`

**Worker changes** (automatic restart):

- Worker code in `worker/`
- API routes
- Helper functions

**No restart needed** - just save and refresh!

### Project Structure

```
d1-manager/
├── src/                    # Frontend code
│   ├── components/         # React components
│   ├── services/           # API client, auth
│   ├── hooks/              # Custom hooks
│   └── App.tsx             # Main app
│
├── worker/                 # Backend code
│   ├── routes/             # API handlers
│   ├── utils/              # Helpers
│   └── index.ts            # Entry point
│
├── public/                 # Static assets
├── .env                    # Environment variables
├── package.json            # Dependencies
├── vite.config.ts          # Vite config
├── wrangler.dev.toml       # Wrangler dev config
└── tsconfig.json           # TypeScript config
```

## Mock Data System

### How It Works

**Localhost Detection:**

```typescript
// worker/index.ts
const isLocalDev = url.hostname === "localhost" || url.hostname === "127.0.0.1";

if (isLocalDev) {
  // Return mock data
  return getMockData();
}
```

**When detected:**

- Authentication is bypassed
- Mock databases are returned
- Fake data for tables and queries
- Simulated API responses

### Mock Databases

**Provided databases:**

```
dev-database
├── users (10 rows)
├── posts (25 rows)
└── comments (50 rows)

test-database
├── products (15 rows)
└── orders (30 rows)

analytics-db
├── events (100 rows)
└── metrics (20 rows)
```

### Mock Data Features

**What works locally:**

- ✅ List databases
- ✅ Browse tables
- ✅ View table schemas
- ✅ View table data
- ✅ Execute SQL queries (simulated results)
- ✅ All UI components
- ✅ Navigation and routing
- ✅ Filters and search
- ✅ Theme switching

**What doesn't work (by design):**

- ❌ Actual data persistence
- ❌ Real database operations
- ❌ Authentication flows
- ❌ Production API calls

**Purpose:** Test UI and user flows without Cloudflare.

## Making Code Changes

### Frontend Development

**File to edit:** `src/components/YourComponent.tsx`

**Example change:**

```typescript
// Before
<Button>Click Me</Button>

// After
<Button variant="destructive">Delete</Button>
```

**Result:** Browser updates instantly (HMR).

### Backend Development

**File to edit:** `worker/routes/databases.ts`

**Example change:**

```typescript
// Add new endpoint
if (url.pathname === "/api/databases/stats") {
  return new Response(
    JSON.stringify({
      total: databases.length,
      timestamp: Date.now(),
    }),
  );
}
```

**Result:** Worker restarts automatically, refresh browser.

### Styling Changes

**File to edit:** `src/index.css` or component files

**Example:**

```css
/* Add custom styles */
.custom-button {
  @apply bg-blue-500 hover:bg-blue-600 text-white;
}
```

**Result:** Styles update immediately.

## Common Development Tasks

### Task 1: Add New Feature

**Workflow:**

```
1. Create new component in src/components/
2. Add to App.tsx
3. Test in browser (http://localhost:5173)
4. Add backend endpoint in worker/routes/
5. Test API call
6. Refine and iterate
```

### Task 2: Fix Bug

**Workflow:**

```
1. Reproduce bug in local environment
2. Add console.log() for debugging
3. Check browser console (F12)
4. Check worker logs in terminal
5. Fix issue
6. Verify fix works
7. Remove debug logs
```

### Task 3: Add API Endpoint

**Workflow:**

```
1. Edit worker/routes/[appropriate-file].ts
2. Add new route handler
3. Save file (worker restarts)
4. Test with browser or curl:
   curl http://localhost:8787/api/your-endpoint
5. Update frontend to call new endpoint
```

### Task 4: Style Component

**Workflow:**

```
1. Open component file
2. Add Tailwind classes
3. Save and view changes instantly
4. Use browser DevTools to inspect
5. Iterate until perfect
```

## Debugging

### Frontend Debugging

**Browser DevTools (F12):**

```
Console tab:
  - View console.log() output
  - See errors and warnings
  - Test JavaScript interactively

Network tab:
  - See API requests
  - Check response data
  - Debug failed requests

Elements tab:
  - Inspect HTML structure
  - Modify CSS live
  - Debug layout issues
```

**React DevTools Extension:**

```
Install from:
- Chrome: Chrome Web Store
- Firefox: Firefox Add-ons

Features:
- Inspect component tree
- View component props and state
- Track re-renders
- Profile performance
```

### Backend Debugging

**Terminal Logs:**

```
Worker terminal shows:
- Console.log() output
- Error messages
- Request logs
- Warning messages
```

**Add Debug Logging:**

```typescript
// worker/routes/databases.ts
console.log("[DEBUG] Request URL:", url.pathname);
console.log("[DEBUG] Mock mode:", isLocalDev);
```

**Example Output:**

```
[DEBUG] Request URL: /api/databases
[DEBUG] Mock mode: true
```

### Common Issues

**Port Already in Use:**

```
Error: Port 5173 is already in use
Solution: Kill existing process or use different port
```

```bash
# Kill process on port 5173 (Linux/Mac)
lsof -ti:5173 | xargs kill -9

# Windows
netstat -ano | findstr :5173
taskkill /PID [PID] /F
```

**TypeScript Errors:**

```
Error: Type 'string' is not assignable to type 'number'
Solution: Fix type mismatch in code
```

**Module Not Found:**

```
Error: Cannot find module '@/components/Button'
Solution: Check import path, run npm install
```

## Testing Changes

### Manual Testing Checklist

Before committing code:

```
Frontend:
□ All pages load without errors
□ Navigation works correctly
□ Forms validate properly
□ Buttons perform expected actions
□ UI looks correct in light/dark themes
□ Mobile responsive design works

Backend:
□ API endpoints return correct data
□ Error handling works
□ Mock data loads properly
□ No console errors in worker
```

### Browser Testing

**Test in multiple browsers:**

- Chrome (primary)
- Firefox
- Safari (if on Mac)
- Edge

**Check for:**

- Layout issues
- JavaScript errors
- Feature compatibility

### Network Testing

**Use browser DevTools Network tab:**

```
1. Open DevTools (F12)
2. Go to Network tab
3. Perform actions in app
4. Check:
   - Request URLs correct
   - Status codes (200, 404, etc.)
   - Response data valid
   - No failed requests
```

## Development Best Practices

### 1. Use TypeScript Strictly

```typescript
// Good: Type-safe
interface Database {
  id: string;
  name: string;
  created_at: string;
}

const db: Database = { ... };

// Bad: Lose type safety
const db: any = { ... };
```

### 2. Follow Project Structure

```
Components in: src/components/
API calls in: src/services/api.ts
Utilities in: src/utils/ or worker/utils/
Types in: src/types/ or worker/types/
```

### 3. Use Consistent Naming

```typescript
// Components: PascalCase
DatabaseView.tsx;
TableOperations.tsx;

// Functions: camelCase
loadDatabases();
handleCreateTable();

// Constants: UPPER_SNAKE_CASE
const API_BASE_URL = "...";
const MAX_RETRIES = 3;
```

### 4. Comment Complex Logic

```typescript
// Good: Explains why
// Convert UTC timestamp to local time for display
const localTime = new Date(utcTimestamp).toLocaleString();

// Unnecessary: Explains what (code is self-explanatory)
// Create a new date
const now = new Date();
```

### 5. Handle Errors Gracefully

```typescript
try {
  const data = await api.loadDatabases();
  setDatabases(data);
} catch (error) {
  console.error("Failed to load databases:", error);
  setError("Could not load databases. Please try again.");
}
```

## Performance Optimization

### Development Build Performance

**Slow HMR:**

```bash
# Clear Vite cache
rm -rf node_modules/.vite

# Restart dev server
npm run dev
```

**Slow TypeScript:**

```bash
# Check tsconfig.json for strict settings
# Consider disabling some checks during development
```

### Worker Performance

**Fast Restarts:**

- Keep worker files small
- Avoid heavy imports
- Use lazy loading when possible

## Environment Variables

### Auto-Detection (Default)

The app automatically detects local vs production:

| Environment | Config File                      | API URL                  |
| ----------- | -------------------------------- | ------------------------ |
| Development | `.env.development` (auto-loaded) | `http://localhost:8787`  |
| Production  | (none needed)                    | `window.location.origin` |

**How it works:**

```typescript
// Frontend code (src/services/api.ts)
const WORKER_API = import.meta.env.VITE_WORKER_API || window.location.origin;
```

**No manual switching needed** - just use `npm run dev` or `npm run build`.

### Custom Configuration (Optional)

To override the default behavior, create a `.env.local` file (not committed):

```env
# Override API URL
VITE_WORKER_API=http://localhost:8787
```

## Next Steps

- **[[Architecture]]** - Understand system design
- **[[API Reference]]** - Learn API structure
- **[[Contributing Guide]]** - Contribution guidelines
- **[[Testing Guide]]** - Testing procedures

---

**Need Help?** See [[Troubleshooting]] or [open an issue](https://github.com/neverinfamous/d1-manager/issues).
