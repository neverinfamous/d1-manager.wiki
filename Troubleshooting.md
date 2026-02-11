# Troubleshooting

Solutions to common problems and errors in D1 Database Manager.

## Quick Diagnostics

### Check System Status

```bash
# 1. Verify Node.js version (must be 20+)
node --version

# 2. Check Wrangler authentication
wrangler whoami

# 3. List Worker secrets
wrangler secret list

# 4. Test Worker logs
wrangler tail

# 5. Verify D1 databases
wrangler d1 list
```

### Enable Debug Mode

View detailed logs in the browser console (F12).

## Installation Issues

### "npm install" Fails

**Error:** `npm ERR! peer dependency errors`

**Solutions:**

```bash
# Option 1: Clear cache and reinstall
npm cache clean --force
rm -rf node_modules package-lock.json
npm install

# Option 2: Use --legacy-peer-deps
npm install --legacy-peer-deps

# Option 3: Update Node.js to latest LTS
node --version  # Should be 20+
```

### Port Already in Use

**Error:** `Port 5173 is already in use`

**Solutions:**

```bash
# Windows: Find and kill process
netstat -ano | findstr :5173
taskkill /PID <PID> /F

# Linux/Mac: Kill process
lsof -ti:5173 | xargs kill -9

# Or use different port
npm run dev -- --port 3000
```

### Wrangler Not Found

**Error:** `wrangler: command not found`

**Solutions:**

```bash
# Option 1: Install globally
npm install -g wrangler

# Option 2: Use npx (no install needed)
npx wrangler --version

# Option 3: Add to PATH (if installed locally)
export PATH="$PATH:./node_modules/.bin"
```

## Authentication Issues

### Authentication Loop

**Symptoms:**

- Redirected to login repeatedly
- Never reaches D1 Manager interface

**Causes & Solutions:**

**1. Incorrect TEAM_DOMAIN:**

```bash
# Verify format (must include https://)
wrangler secret put TEAM_DOMAIN
# Enter: https://yourteam.cloudflareaccess.com (not yourteam.cloudflareaccess.com)
```

**2. Incorrect POLICY_AUD:**

```bash
# Get correct AUD from Access application
# Zero Trust → Access → Applications → Your App → Application Audience (AUD)
wrangler secret put POLICY_AUD
```

**3. Domain Mismatch:**

```toml
# In wrangler.toml, ensure domain matches Access application
[[routes]]
pattern = "d1.yourdomain.com/*"  # Must match Access app domain
zone_name = "yourdomain.com"
```

**4. Browser Cookies Disabled:**

- Check browser allows cookies
- Try incognito/private browsing mode
- Clear browser cache and cookies

### "Authentication error: 401"

**Symptoms:**

- API requests fail with 401 Unauthorized
- Console shows authentication errors

**Causes & Solutions:**

**1. JWT Expired:**

- Close browser and reopen
- Clear cookies and re-authenticate

**2. Missing CF_Authorization Cookie:**

```javascript
// Check in browser console (F12)
document.cookie;
// Should contain CF_Authorization
```

**3. Localhost Bypass Not Working:**

```typescript
// Check worker/index.ts
const isLocalhost = isLocalDevelopment(request);
// Should detect localhost correctly
```

### "User Not Authorized"

**Symptoms:**

- Login succeeds but shows "Unauthorized"
- Cloudflare Access allows but Worker rejects

**Solutions:**

**1. Check Access Policies:**

```
Zero Trust → Access → Applications → Your App → Policies
- Ensure user's email/domain is included
- Check no blocking rules apply
```

**2. Verify Identity Provider:**

```
Settings → Authentication
- Ensure GitHub/Google OAuth configured correctly
- Test login separately
```

## Database Issues

### "Failed to list databases"

**Symptoms:**

- Empty database list (not mock data)
- Error message "Failed to list databases"

**Causes & Solutions:**

**1. Missing/Incorrect ACCOUNT_ID:**

```bash
# Get Account ID from dashboard URL
# https://dash.cloudflare.com/YOUR_ACCOUNT_ID

wrangler secret put ACCOUNT_ID
# Enter: your-account-id (no hyphens)
```

**2. Missing/Incorrect API_KEY:**

```bash
# Create new API token with D1 Edit permission
# Dashboard → Profile → API Tokens → Create Token

wrangler secret put API_KEY
# Enter: your-api-token
```

**3. Insufficient Permissions:**

```
API token must have:
- Account → D1 → Edit (not just Read)
```

**4. API Token Expired:**

- Create new API token
- Update secret

**5. Network Issues:**

```bash
# Test D1 API directly
curl -X GET \
  "https://api.cloudflare.com/client/v4/accounts/${ACCOUNT_ID}/d1/database" \
  -H "Authorization: Bearer ${API_KEY}"
```

### "Cannot rename database with FTS5 tables"

**Symptoms:**

- Error message: "Cannot rename database with FTS5 tables"
- Lists specific FTS5 table names
- Rename operation fails immediately

**Cause:**
Cloudflare D1's export API does not support virtual tables (FTS5). Databases containing Full-Text Search tables cannot be exported/imported, which is required for the rename operation.

**Solution:**

**Option 1: Manual Migration (Recommended)**

1. Create a new database with the desired name
2. Use the Migration Wizard to migrate non-FTS5 tables
3. Manually recreate FTS5 tables in the new database:
   ```sql
   CREATE VIRTUAL TABLE articles_fts USING fts5(title, content);
   INSERT INTO articles_fts SELECT title, content FROM articles;
   ```
4. Verify data integrity
5. Delete the original database

**Option 2: Remove FTS5 Tables Temporarily**

1. Backup your FTS5 data
2. Drop FTS5 tables from the database
3. Perform rename operation
4. Recreate FTS5 tables
5. Restore FTS5 data

**Verification:**
Check if your database has FTS5 tables:

```sql
SELECT name FROM sqlite_master
WHERE type='table' AND sql LIKE '%USING fts5%';
```

See **[[FTS5-Full-Text-Search]]** and **[[Database Management#FTS5 Limitations]]** for more details.

### "Mock Data in Production"

**Symptoms:**

- Seeing dev-database, test-database in production
- Not seeing real D1 databases

**Cause:** Frontend configured for local development

**Solution:**

```bash
# 1. Edit .env - comment out local API
# .env
# VITE_WORKER_API=http://localhost:8787

# 2. Rebuild frontend
npm run build

# 3. Redeploy
wrangler deploy

# 4. Clear browser cache
# Ctrl+Shift+R or Cmd+Shift+R
```

### "Database not found"

**Symptoms:**

- Error when accessing specific database
- Database exists in Cloudflare dashboard

**Solutions:**

**1. Verify Database ID:**

```bash
# List all databases
wrangler d1 list

# Check UUID matches
```

**2. Check Database Permissions:**

- Ensure API token has access to all databases

**3. Database Deleted:**

- Database may have been deleted
- Refresh database list

### "Quota exceeded"

**Symptoms:**

- Cannot create new databases
- Error mentions quota limit

**Solutions:**

**1. Check Current Usage:**

```bash
wrangler d1 list
```

**2. Delete Unused Databases:**

```bash
wrangler d1 delete database-name
```

**3. Upgrade Plan:**

- Free: 10 databases
- Paid: More databases (check Cloudflare pricing)

## Table Issues

### "Table not found"

**Symptoms:**

- Error when accessing table
- Table shows in list but data fails to load

**Solutions:**

**1. Verify Table Exists:**

```sql
-- In Query Console
SELECT name FROM sqlite_master WHERE type='table';
```

**2. Check Table Name:**

- SQLite is case-sensitive for quoted names
- Use exact capitalization

**3. Refresh View:**

- Navigate back to database list
- Re-open database

### "Column not found"

**Symptoms:**

- Error when filtering or viewing table
- Column exists but not accessible

**Solutions:**

**1. Check Schema:**

```sql
PRAGMA table_info(table_name);
```

**2. Verify Column Name:**

- Check for typos
- Check capitalization

**3. Reload Table View:**

- Navigate away and back

### "Cannot drop column: Table would be empty"

**Symptoms:**

- Error when trying to delete column
- Table has only one column

**Cause:** SQLite requires tables to have at least one column

**Solution:**

```sql
-- Add a new column first
ALTER TABLE table_name ADD COLUMN temp INTEGER;

-- Then drop the old column
ALTER TABLE table_name DROP COLUMN old_column;
```

### "Foreign key constraint failed"

**Symptoms:**

- Cannot delete rows
- Error mentions foreign key

**Solutions:**

**1. Check Dependencies:**

```sql
-- View foreign keys
PRAGMA foreign_key_list(table_name);
```

**2. Delete Dependent Rows First:**

```sql
-- Delete rows in child tables first
DELETE FROM comments WHERE post_id = 1;
DELETE FROM posts WHERE id = 1;
```

**3. Cascade Delete:**

```sql
-- If ON DELETE CASCADE is set, parent deletion cascades
-- Check with PRAGMA foreign_key_list
```

**4. Temporarily Disable FK (not recommended):**

```sql
PRAGMA foreign_keys = OFF;
-- Perform operation
PRAGMA foreign_keys = ON;
```

## Query Issues

### "Syntax error near..."

**Symptoms:**

- Query fails with syntax error
- Error points to specific position

**Common Causes:**

**1. Missing Semicolon:**

```sql
-- Bad
SELECT * FROM users

-- Good
SELECT * FROM users;
```

**2. Reserved Keywords:**

```sql
-- Bad
SELECT order FROM orders;  -- 'order' is reserved

-- Good
SELECT "order" FROM orders;  -- Quote reserved word
-- Or
SELECT order_id FROM orders;  -- Use different name
```

**3. Typos:**

```sql
-- Check for:
- Table name misspellings
- Column name typos
- Missing commas in SELECT lists
- Unmatched parentheses
```

**4. Unsupported SQLite Features:**

```sql
-- SQLite doesn't support:
- FULL OUTER JOIN
- RIGHT JOIN (use LEFT JOIN with swapped tables)
- Some MySQL/PostgreSQL specific functions
```

### "Query execution timeout"

**Symptoms:**

- Query takes too long
- Times out before completion

**Solutions:**

**1. Add LIMIT:**

```sql
-- Instead of
SELECT * FROM large_table;

-- Use
SELECT * FROM large_table LIMIT 100;
```

**2. Add Indexes:**

```sql
-- Create index on filtered columns
CREATE INDEX idx_users_email ON users(email);
```

**3. Optimize Query:**

```sql
-- Check query plan
EXPLAIN QUERY PLAN
SELECT * FROM users WHERE email = 'test@example.com';

-- Look for "SCAN table" (bad) vs "SEARCH table using index" (good)
```

**4. Use Pagination:**

```sql
-- First page
SELECT * FROM large_table LIMIT 100 OFFSET 0;

-- Second page
SELECT * FROM large_table LIMIT 100 OFFSET 100;
```

### "Permission denied"

**Symptoms:**

- Cannot execute certain queries
- DROP/DELETE operations blocked

**Causes & Solutions:**

**1. Protected Tables:**

```
Cannot modify:
- sqlite_master
- sqlite_sequence
- d1-manager-metadata database tables
```

**2. Skip Validation:**

```
Check "Skip validation" checkbox in Query Console
(Use with caution!)
```

## Deployment Issues

### "Failed to publish"

**Symptoms:**

- `wrangler deploy` fails
- Build errors shown

**Solutions:**

**1. Verify Build:**

```bash
npm run build
# Check for errors
```

**2. Check wrangler.toml:**

```bash
wrangler validate
```

**3. Test Locally First:**

```bash
wrangler dev --config wrangler.toml
```

**4. Check Account:**

```bash
wrangler whoami
# Verify correct account
```

### "Database binding error"

**Symptoms:**

- Worker deployed but errors accessing metadata DB
- "DB is not defined" error

**Solution:**

**1. Verify D1 Binding in wrangler.toml:**

```toml
[[d1_databases]]
binding = "DB"  # Must match code
database_name = "d1-manager-metadata"
database_id = "your-database-id"  # Must be set
```

**2. Create Database if Missing:**

```bash
wrangler d1 create d1-manager-metadata
wrangler d1 execute d1-manager-metadata --remote --file=worker/schema.sql
```

**3. Update wrangler.toml with database_id**

**4. Redeploy:**

```bash
wrangler deploy
```

### "Custom domain not working"

**Symptoms:**

- Workers.dev URL works
- Custom domain shows 404 or DNS error

**Solutions:**

**1. Check Routes in wrangler.toml:**

```toml
[[routes]]
pattern = "d1.yourdomain.com/*"
zone_name = "yourdomain.com"  # Must be in Cloudflare
```

**2. Verify DNS:**

```bash
nslookup d1.yourdomain.com
# Should resolve to Cloudflare
```

**3. Check Zone:**

```
Dashboard → Websites → yourdomain.com
- Ensure domain is active in Cloudflare
- Check nameservers point to Cloudflare
```

**4. Wait for Propagation:**

- DNS changes can take up to 48 hours
- Test with `dig` or `nslookup`

## Performance Issues

### "Slow database listing"

**Symptoms:**

- Takes long time to load database list
- App feels sluggish

**Causes & Solutions:**

**1. Many Databases:**

```
- D1 API lists all databases
- More databases = slower response
- Consider archiving unused databases
```

**2. Network Latency:**

```bash
# Check response time
curl -w "@curl-format.txt" -o /dev/null -s https://your-worker.workers.dev/api/databases
```

**3. Large Database Metadata:**

```
- File size and table count computed per database
- Consider caching (future enhancement)
```

### "Query execution slow"

**Symptoms:**

- Queries take several seconds
- Query Console slow to respond

**Solutions:**

**1. Add Indexes:**

```sql
-- Check if query uses indexes
EXPLAIN QUERY PLAN your_query;

-- Create missing indexes
CREATE INDEX idx_column ON table_name(column);
```

**2. Optimize Query:**

```sql
-- Use WHERE instead of HAVING when possible
-- Select specific columns instead of *
-- Use LIMIT for large results
```

**3. Run ANALYZE:**

```sql
ANALYZE;
-- Or use the Optimize Database feature in UI
```

### "Export/Import slow"

**Symptoms:**

- Large databases take long to export/import
- Operation times out

**Solutions:**

**1. Use Wrangler for Large DBs:**

```bash
# Export
wrangler d1 execute database-name --remote --command=".dump" > backup.sql

# Import
wrangler d1 execute database-name --remote --file=backup.sql
```

**2. Split Large SQL Files:**

```bash
# Split into 10MB chunks
split -b 10M large-file.sql chunk-

# Import chunks separately
```

**3. Compress Before Upload:**

```bash
gzip large-file.sql
# Upload compressed file (if supported)
```

## Browser Issues

### Console Errors

**Open Browser Console:** F12 or Ctrl+Shift+I (Cmd+Opt+I on Mac)

**Common Errors:**

**1. "Failed to fetch"**

```
Cause: CORS or network issue
Solution:
- Check WORKER_API in .env
- Verify Worker is running
- Check browser network tab for exact error
```

**2. "Unexpected token"**

```
Cause: Invalid JSON response
Solution:
- Check Worker logs: wrangler tail
- Look for server errors
```

**3. "403 Forbidden"**

```
Cause: Authentication or authorization issue
Solution:
- Clear cookies and re-authenticate
- Check Cloudflare Access policies
```

### UI Not Loading

**Symptoms:**

- Blank page
- Loading spinner never stops
- Components don't render

**Solutions:**

**1. Check Browser Console:**

```
F12 → Console tab
- Look for red error messages
```

**2. Clear Browser Cache:**

```
Ctrl+Shift+Delete (Windows/Linux)
Cmd+Shift+Delete (Mac)
- Clear cached images and files
```

**3. Try Different Browser:**

```
Test in:
- Chrome/Edge (Chromium)
- Firefox
- Safari
```

**4. Disable Browser Extensions:**

```
- Try incognito/private mode
- Disable ad blockers
- Disable script blockers
```

### Theme Not Persisting

**Symptoms:**

- Theme resets on page reload
- Can't save theme preference

**Solutions:**

**1. Check localStorage:**

```javascript
// In browser console
localStorage.getItem("theme");
// Should return 'light', 'dark', or 'system'
```

**2. Allow localStorage:**

```
- Check browser privacy settings
- Ensure cookies/storage not blocked
```

**3. Clear and Reset:**

```javascript
// In browser console
localStorage.clear();
// Reload page
```

## Getting Help

### Collect Debug Information

When reporting issues, include:

```bash
# 1. System info
node --version
npm --version
wrangler --version

# 2. Worker status
wrangler whoami
wrangler secret list

# 3. Recent logs
wrangler tail | tail -n 50

# 4. Browser console errors
# F12 → Console → Screenshot errors

# 5. Network tab
# F12 → Network → Find failed request → Copy as cURL
```

### Report Issues

1. **Check Existing Issues:**
   - [GitHub Issues](https://github.com/neverinfamous/d1-manager/issues)
   - Search for similar problems

2. **Create New Issue:**
   - Use issue templates
   - Provide debug information
   - Include steps to reproduce

3. **Ask Questions:**
   - [GitHub Discussions](https://github.com/neverinfamous/d1-manager/discussions)
   - Community support

### Emergency Rollback

If deployment breaks production:

```bash
# List recent deployments
wrangler deployments list

# Rollback to previous version
wrangler rollback

# Or rollback to specific deployment
wrangler rollback --version <deployment-id>
```

## Next Steps

- **[[Configuration]]** - Check configuration
- **[[Production Deployment]]** - Deployment guide
- **[[API Reference]]** - API documentation
- **[[Contributing Guide]]** - Report bugs

---

**Still need help?** [Open an issue](https://github.com/neverinfamous/d1-manager/issues) with debug information.
