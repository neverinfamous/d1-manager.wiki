# Testing Guide

Testing strategies and procedures for D1 Database Manager.

## Overview

While D1 Manager doesn't currently have automated tests, this guide covers manual testing procedures and future testing plans.

## Current Testing Approach

### Manual Testing

All features are tested manually during development:

1. **Local Development Testing** - Using mock data
2. **Production Testing** - Using live Cloudflare D1 databases
3. **Cross-Browser Testing** - Chrome, Firefox, Safari, Edge
4. **Responsive Testing** - Desktop, tablet, mobile viewports

## Manual Testing Procedures

### Local Development Testing

**Setup:**

```bash
# Terminal 1 - Frontend
npm run dev

# Terminal 2 - Worker
npx wrangler dev --config wrangler.dev.toml --local
```

**Access:** `http://localhost:5173`

### Testing Checklist

#### Database Operations

**Create Database:**

- [ ] Dialog opens correctly
- [ ] Name validation works (3-63 chars, lowercase, hyphens)
- [ ] Creation succeeds with valid name
- [ ] Error shown for invalid names
- [ ] New database appears in list

**Rename Database:**

- [ ] Dialog shows current name
- [ ] Validation works
- [ ] Progress indicator displays
- [ ] Backup warning shown
- [ ] Rollback on failure
- [ ] Success confirmation

**Delete Database:**

- [ ] Confirmation dialog appears
- [ ] Database name displayed
- [ ] Deletion succeeds
- [ ] Database removed from list

**Bulk Operations:**

- [ ] Select/deselect checkboxes work
- [ ] "Select All" works
- [ ] Bulk download creates ZIP
- [ ] Bulk delete with progress tracking
- [ ] Upload handles SQL files correctly

#### Table Operations

**Browse Tables:**

- [ ] Tables load correctly
- [ ] Search filters tables
- [ ] Table cards display metadata
- [ ] Actions menu works

**Create Table (Schema Designer):**

- [ ] Dialog opens
- [ ] Add columns works
- [ ] Type selection works
- [ ] Constraints (PK, NOT NULL, UNIQUE) work
- [ ] SQL preview updates live
- [ ] Validation prevents errors
- [ ] Table created successfully

**View Table Data:**

- [ ] Data loads with pagination
- [ ] Column headers displayed
- [ ] 50 rows per page
- [ ] Navigation works (next/prev)
- [ ] Empty tables show message

**Row-Level Filtering:**

- [ ] Filter bar appears above columns
- [ ] Operator dropdown shows type-appropriate options
- [ ] TEXT filters: contains, equals, starts/ends with
- [ ] NUMBER filters: =, >, <, ≥, ≤
- [ ] NULL checks work
- [ ] Multiple filters combine correctly
- [ ] URL updates with filter params
- [ ] Filters persist on page reload
- [ ] Clear filter works

**Table Dependencies:**

- [ ] Dependencies load when deleting
- [ ] Outbound deps shown
- [ ] Inbound deps shown
- [ ] ON DELETE behavior displayed
- [ ] Row counts accurate
- [ ] Confirmation checkbox required

**Cascade Impact Simulator:**

- [ ] Graph visualization loads
- [ ] Nodes color-coded correctly
- [ ] Edges show relationships
- [ ] Impact summary accurate
- [ ] Export options work (CSV, JSON, Text, PDF)
- [ ] Warnings displayed appropriately

**Column Management:**

- [ ] Add column dialog works
- [ ] Rename column succeeds
- [ ] Modify column (type/constraints) works
- [ ] Drop column confirmation required
- [ ] Operations reflect in schema

**Bulk Table Operations:**

- [ ] Multi-select works
- [ ] Bulk clone with name suggestions
- [ ] Bulk export creates ZIP
- [ ] Bulk delete with dependencies

#### Query Console

**SQL Execution:**

- [ ] Editor loads with syntax highlighting
- [ ] Ctrl/Cmd+Enter executes query
- [ ] SELECT results displayed correctly
- [ ] INSERT/UPDATE/DELETE confirmation
- [ ] Skip validation checkbox works
- [ ] Error messages shown for invalid SQL

**Query Management:**

- [ ] Save query dialog works
- [ ] Load query dialog works
- [ ] Saved queries persist
- [ ] Query history displays (if enabled)

**CSV Export:**

- [ ] Export button appears for results
- [ ] CSV downloads correctly
- [ ] Column headers included
- [ ] Data formatted properly

#### Theme System

**Theme Toggle:**

- [ ] Cycles through System/Light/Dark
- [ ] System matches OS preference
- [ ] Light theme displays correctly
- [ ] Dark theme displays correctly
- [ ] Preference persists

#### Authentication (Production Only)

**Cloudflare Access:**

- [ ] Redirects to OAuth login
- [ ] GitHub authentication works
- [ ] JWT stored correctly
- [ ] Authenticated requests succeed
- [ ] Logout clears session

### Cross-Browser Testing

**Test in each browser:**

**Chrome/Edge:**

- [ ] All features work
- [ ] UI renders correctly
- [ ] No console errors

**Firefox:**

- [ ] All features work
- [ ] UI renders correctly
- [ ] No console errors

**Safari:**

- [ ] All features work
- [ ] UI renders correctly
- [ ] No console errors

### Responsive Testing

**Desktop (1920x1080):**

- [ ] Layout optimal
- [ ] All elements visible
- [ ] No overflow

**Tablet (768x1024):**

- [ ] Sidebar collapses or adjusts
- [ ] Tables readable
- [ ] Dialogs fit screen

**Mobile (375x667):**

- [ ] Navigation accessible
- [ ] Tables scroll horizontally
- [ ] Buttons touchable
- [ ] Text readable

### Performance Testing

**Load Time:**

- [ ] Initial load < 3 seconds
- [ ] Database list loads quickly
- [ ] Table data loads within 1 second

**Large Datasets:**

- [ ] 1000+ rows paginate smoothly
- [ ] Filtering performs well
- [ ] No UI freezing

**Network:**

- [ ] Works on slow connections
- [ ] Loading states displayed
- [ ] Graceful error handling

### Security Testing

**Input Validation:**

- [ ] SQL injection prevented
- [ ] XSS attempts blocked
- [ ] Invalid names rejected
- [ ] File upload validated

**Authentication:**

- [ ] Unauthenticated requests fail (production)
- [ ] JWT validation works
- [ ] Expired tokens handled

**Authorization:**

- [ ] Protected system DB hidden
- [ ] Protected DB operations blocked (403)

## Testing New Features

### Before Submitting PR

1. **Test locally** with mock data
2. **Test all related features** (not just new code)
3. **Test edge cases** (empty states, errors, invalid input)
4. **Test in multiple browsers**
5. **Test responsive design**
6. **Check console** for errors/warnings
7. **Verify TypeScript** compiles with no errors

### Feature Testing Template

**Feature:** _Feature Name_

**Test Cases:**

1. **Happy Path:**
   - User performs expected action
   - Expected result occurs

2. **Edge Cases:**
   - Empty input
   - Maximum input
   - Special characters
   - Network errors

3. **Error Handling:**
   - Invalid input
   - API errors
   - Timeout
   - Permission denied

4. **Performance:**
   - Large datasets
   - Slow network
   - Rapid interactions

### Bug Report Testing

**Before reporting bug:**

1. Reproduce consistently
2. Test in different browser
3. Clear cache and test again
4. Check browser console
5. Note exact steps to reproduce

**Bug report should include:**

- Browser and version
- Operating system
- Steps to reproduce
- Expected behavior
- Actual behavior
- Screenshots (if applicable)
- Console errors (if any)

## Future Testing Plans

### Automated Testing (Planned)

**Unit Tests:**

- Utility functions
- Filter logic
- Data formatting
- Validation functions

**Integration Tests:**

- API client methods
- Component interactions
- State management

**E2E Tests:**

- Full user workflows
- Critical paths
- Authentication flow

### Test Framework Stack (Proposed)

**Unit/Integration:**

- **Vitest** - Fast, Vite-native test runner
- **React Testing Library** - Component testing
- **MSW** - API mocking

**E2E:**

- **Playwright** - Cross-browser E2E testing
- **Axe** - Accessibility testing

### Test Coverage Goals

**Target coverage:**

- Utilities: 80%+
- Components: 60%+
- Critical paths: 100%

## Common Issues

### Local Development

**"Can't connect to Worker":**

- Check both terminals running
- Verify ports: 5173 (frontend), 8787 (worker)
- Check `.env` has `VITE_WORKER_API=http://localhost:8787`

**"Mock data not loading":**

- Ensure using `wrangler.dev.toml`
- Check localhost detected in worker

**"TypeScript errors":**

- Run `npm install` to update types
- Check for missing imports
- Verify `tsconfig.json` correct

### Production Testing

**"Authentication loop":**

- Verify `TEAM_DOMAIN` correct
- Check `POLICY_AUD` matches Access app
- Ensure user allowed in Access policy

**"Failed to list databases":**

- Check `ACCOUNT_ID` correct
- Verify `API_KEY` has D1 Edit permissions
- Check API token not expired

**"Still seeing mock data":**

- Verify `.env` has `VITE_WORKER_API` commented out
- Rebuild: `npm run build && npx wrangler deploy`
- Clear browser cache

## Testing Tools

### Browser DevTools

**Console:**

- View errors
- Check API responses
- Debug JavaScript

**Network Tab:**

- Monitor API calls
- Check request/response
- Verify CORS headers

**Application Tab:**

- Check localStorage (theme)
- View cookies (JWT)
- Monitor storage

**Lighthouse:**

- Performance audit
- Accessibility check
- Best practices

### Development Tools

**TypeScript:**

```bash
npx tsc --noEmit  # Type check
```

**ESLint:**

```bash
npm run lint  # Check code style
```

**Build:**

```bash
npm run build  # Verify build works
```

## Test Data

### Mock Data (Local)

**Databases:**

- `dev-database` - Development database
- `test-database` - Test database

**Tables:**

- `users` - User accounts
- `posts` - Blog posts
- `comments` - Post comments

**Relationships:**

- `posts.user_id` → `users.id` (CASCADE)
- `comments.post_id` → `posts.id` (CASCADE)
- `comments.author_id` → `users.id` (SET NULL)

### Production Test Data

**Create test database:**

```sql
-- Create test database for safe testing
CREATE TABLE test_users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL
);

INSERT INTO test_users (name, email) VALUES
  ('Alice', 'alice@example.com'),
  ('Bob', 'bob@example.com');
```

**Clean up after testing:**

```sql
DROP TABLE test_users;
```

## Best Practices

1. **Test Early, Test Often**
2. **Test in Multiple Browsers**
3. **Test Edge Cases**
4. **Document Test Procedures**
5. **Report Bugs Clearly**
6. **Verify Fixes**
7. **Regression Test**

## Next Steps

- **[[Contributing Guide]]** - How to contribute
- **[[Development Workflow]]** - Git workflow
- **[[Code Style Guide]]** - Coding standards
- **[[Local Development]]** - Development setup

---

**Test thoroughly, ship confidently!** ✅
