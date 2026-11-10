# Security Best Practices

Secure your D1 Database Manager deployment and protect your data.

## Overview

D1 Manager includes multiple security layers by default, but proper configuration and deployment practices are essential for production security.

**Security Features:**

- 🔐 Cloudflare Access (Zero Trust) authentication
- 🛡️ JWT validation on every request
- 🔒 SQL injection protection
- 🌐 CORS restrictions
- 📝 Audit logging
- 🔑 API token permissions

## Authentication & Authorization

### Cloudflare Access Setup

**Essential for production:**

1. **Enable Cloudflare Access** for your domain
2. **Configure Identity Provider** (GitHub, Google, Azure AD)
3. **Create Access Application** for D1 Manager
4. **Set Policies** (who can access)

See **[[Authentication Setup]]** for detailed configuration.

### API Token Security

**Create token with minimal permissions:**

```bash
# Cloudflare Dashboard → API Tokens → Create Token
Permissions:
✓ Account → D1 → Edit

# NOT Global API Key (too permissive)
```

**Store securely:**

```bash
# Use Wrangler secrets (encrypted)
npx wrangler secret put API_KEY

# Never commit to git
# Never log or expose in responses
```

### JWT Validation

**Automatic validation in worker:**

```typescript
// Every request validates JWT
const userEmail = await validateAccessJWT(request, env);
if (!userEmail) {
  return new Response("Unauthorized", { status: 401 });
}
```

**Validation checks:**

- Signature validity
- Token not expired
- Correct issuer (TEAM_DOMAIN)
- Correct audience (POLICY_AUD)

## Network Security

### HTTPS Only

**Always use HTTPS in production:**

✅ **Good:**

```
https://d1.yourdomain.com
https://d1-manager.workers.dev
```

❌ **Bad:**

```
http://d1.yourdomain.com  # Unencrypted!
```

**Cloudflare enforces HTTPS** by default for Workers.

### CORS Configuration

**Restrict allowed origins:**

Same-origin requests are trusted automatically in production. To allow additional trusted origins for credentialed CORS, configure the `ALLOWED_ORIGINS` secret:

```bash
npx wrangler secret put ALLOWED_ORIGINS
# Enter: https://d1.yourdomain.com,https://admin.yourdomain.com
```

Localhost origins (`http://localhost:*`, `http://127.0.0.1:*`) are permitted **only** when the Worker runs locally without production credentials or Cloudflare Access configuration.

**Never use:**

```typescript
// ❌ DON'T DO THIS
'Access-Control-Allow-Origin': '*'  // Never use wildcards or reflect arbitrary origins!
```

### Firewall Rules

**Cloudflare Firewall:**

- Block suspicious IPs
- Rate limiting
- Bot protection
- Geographic restrictions (if needed)

## Data Protection

### SQL Injection Prevention

**Always use parameterized queries:**

✅ **Safe:**

```typescript
const result = await db
  .prepare("SELECT * FROM users WHERE email = ?")
  .bind(userEmail)
  .all();
```

❌ **Unsafe:**

```typescript
const query = `SELECT * FROM users WHERE email = '${userEmail}'`;
const result = await db.prepare(query).all();
```

### Input Validation

**Validate all user input:**

```typescript
// Database names
function isValidDatabaseName(name: string): boolean {
  return (
    /^[a-z0-9-]{3,63}$/.test(name) &&
    !name.startsWith("-") &&
    !name.endsWith("-")
  );
}

// Table names
function isValidTableName(name: string): boolean {
  return /^[a-zA-Z_][a-zA-Z0-9_]*$/.test(name);
}

// Column names
function isValidColumnName(name: string): boolean {
  return /^[a-zA-Z_][a-zA-Z0-9_]*$/.test(name);
}
```

### Output Sanitization

**React auto-escapes** rendered content:

```typescript
// Safe: React escapes automatically
<div>{userProvidedContent}</div>

// Dangerous: Bypasses escaping
<div dangerouslySetInnerHTML={{ __html: content }} />
```

### Sensitive Data

**Never log sensitive information:**

```typescript
// ❌ Bad
console.log("User password:", password);
console.log("API Key:", env.API_KEY);

// ✅ Good
console.log("User authenticated:", userEmail);
console.log("API call successful");
```

## Access Control

### Worker Secrets

**Protect secrets:**

```bash
# Set secrets securely
npx wrangler secret put ACCOUNT_ID
npx wrangler secret put API_KEY
npx wrangler secret put TEAM_DOMAIN
npx wrangler secret put POLICY_AUD

# Optional: comma-separated list of additional trusted CORS origins
# npx wrangler secret put ALLOWED_ORIGINS
```

**Never:**

- Commit secrets to git
- Commit wrangler.toml (secrets are set via wrangler CLI)
- Log secrets
- Expose in API responses

### D1 Permissions

**API token needs:**

- **D1 Edit** permission (for full functionality)
- **Not** Global API Key
- **Not** Read-only (won't work for creates/updates)

### Principle of Least Privilege

**Grant minimum necessary access:**

✅ **Good:**

```
API Token: D1 Edit (specific permission)
Access Policy: GitHub org members only
```

❌ **Bad:**

```
API Token: Global API Key (all permissions)
Access Policy: Anyone with link
```

## Deployment Security

### Environment Variables

**Production .env:**

```env
# Don't set VITE_WORKER_API in production
# Let it use window.location.origin

# Local development only:
# VITE_WORKER_API=http://localhost:8787
```

### Wrangler Configuration

**Secure wrangler.toml:**

```toml
# ✅ Do commit
name = "d1-manager"
main = "worker/index.ts"
routes = [...]

# ❌ Don't commit secrets
# Set via: npx wrangler secret put <NAME>
```

**Use .gitignore:**

```
wrangler.toml
.env
.dev.vars
```

**Provide examples:**

```
.env.example
```

### Workers Security

**Enable strict mode:**

```typescript
"use strict";
```

**Validate all inputs:**

```typescript
if (!dbId || typeof dbId !== "string") {
  return new Response("Invalid database ID", { status: 400 });
}
```

**Handle errors securely:**

```typescript
try {
  // Operation
} catch (error) {
  // Don't expose internal errors
  console.error("[Internal]:", error);
  return new Response("Operation failed", { status: 500 });
}
```

## Audit & Monitoring

### Query History

**Automatic logging:**

```sql
CREATE TABLE query_history (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  database_id TEXT NOT NULL,
  query TEXT NOT NULL,
  executed_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  duration_ms REAL,
  rows_affected INTEGER,
  error TEXT,
  user_email TEXT
);
```

**Track:**

- Who executed queries
- When queries ran
- What queries executed
- Errors encountered

### Access Logs

**Cloudflare Analytics:**

- Request counts
- Status codes
- Geographic distribution
- Error rates

**Cloudflare Access Logs:**

- Authentication attempts
- Successful logins
- Failed logins
- User sessions

### Monitoring Alerts

**Set up alerts for:**

- High error rates
- Unusual query patterns
- Failed authentication attempts
- API rate limit hits

## Common Vulnerabilities

### XSS (Cross-Site Scripting)

**Protection:**

- React auto-escapes content
- Avoid `dangerouslySetInnerHTML`
- Validate user input
- Use Content Security Policy

**CSP Headers:**

```typescript
'Content-Security-Policy': "default-src 'self'; script-src 'self'"
```

### CSRF (Cross-Site Request Forgery)

**Protection:**

- Strict allowlist-based CORS (`ALLOWED_ORIGINS` + same-origin default; untrusted origins receive no `Access-Control-Allow-Origin` / `Access-Control-Allow-Credentials` headers)
- Server-side `Origin` and `Sec-Fetch-Site` validation rejecting untrusted cross-origin state-changing `/api/*` requests (`POST`, `PUT`, `PATCH`, `DELETE`) with `403 Forbidden`
- Cloudflare Access JWT validation on every production API request

### Clickjacking

**Protection:**

```typescript
'X-Frame-Options': 'DENY'
'Content-Security-Policy': "frame-ancestors 'none'"
```

### Information Disclosure

**Avoid:**

- Stack traces in production
- Detailed error messages to users
- Version information in headers
- Directory listings

## Protected System Databases

D1 Manager automatically protects system metadata databases from user access to prevent accidental corruption of dependent applications.

### Pattern-Based Protection

**Automatically protected databases:**

- Any database name ending with `-metadata` or `-metadata-dev`
- Examples: `d1-manager-metadata`, `kv-manager-metadata`, `app-metadata`

**Protection scope:**

- Hidden from database list
- Blocked table operations
- Blocked query execution
- Blocked export operations
- Returns 403 Forbidden error

### Why This Matters

**Cross-application safety:**

```
Demo Site Example:
├── d1.adamic.tech (D1 Manager)
│   └── Uses d1-manager-metadata for query history
├── kv.adamic.tech (KV Manager)
│   └── Uses kv-manager-metadata for tags & audit logs
└── Both visible in same Cloudflare account
```

**Without protection:**

- Users could view/edit KV Manager's metadata
- Deleting tables would break KV Manager
- Corrupted data causes application failures

**With protection:**

- Metadata databases invisible to users
- Operations return 403 Forbidden
- Applications remain functional and isolated

### Implementation

The protection is enforced at the Worker level:

```typescript
// Automatic protection in all route handlers
if (!isLocalDev) {
  const dbInfo = await getDatabaseInfo(dbId, env);
  if (dbInfo && isProtectedDatabase(dbInfo.name)) {
    return createProtectedDatabaseResponse(corsHeaders);
  }
}
```

**Local development:**

- Protection bypassed for localhost
- Allows testing without restrictions
- Mock data used when credentials absent

### Best Practices

**Naming conventions:**

```bash
# ✅ Good (automatically protected)
app-name-metadata
service-metadata-dev

# ❌ Bad (not protected)
metadata-app-name
app-metadata-backup
```

**For custom applications:**

- Use the `-metadata` suffix for system databases
- Benefits from automatic protection
- Works with the D1 Manager ecosystem

## Data Security

### At Rest

**D1 data security:**

- Encrypted at rest by Cloudflare
- Automatic backups
- Geographic replication
- System databases protected from user operations

### In Transit

**HTTPS everywhere:**

- Client → Cloudflare (TLS 1.3)
- Cloudflare → Worker (encrypted)
- Worker → D1 (encrypted internal)

### Backups

**Regular backups:**

```bash
# Export important databases
npm run backup  # Or manual export via UI
```

**Store securely:**

- Encrypted storage
- Access-controlled
- Regular testing
- Off-site copies

## Compliance

### GDPR Considerations

**If handling EU user data:**

1. **Data Minimization** - Only collect needed data
2. **Purpose Limitation** - Use data only for stated purpose
3. **Right to Deletion** - Provide data deletion
4. **Data Portability** - Allow data export
5. **Privacy by Design** - Security built-in

### Audit Trails

**Maintain logs for:**

- Data access
- Data modifications
- Administrative actions
- Authentication events

**Retention:**

- As required by regulations
- Securely stored
- Regularly reviewed

## Incident Response

### Preparation

**Have plan for:**

- Suspected breach
- Data loss
- Service disruption
- Credential compromise

### Response Steps

**If breach suspected:**

1. **Isolate** - Disable affected access
2. **Assess** - Determine scope
3. **Contain** - Stop ongoing access
4. **Remediate** - Fix vulnerability
5. **Notify** - Inform affected parties (if required)
6. **Review** - Update procedures

**If API key compromised:**

```bash
# Immediately
npx wrangler secret delete API_KEY

# Generate new key in Cloudflare Dashboard

# Set new key
npx wrangler secret put API_KEY

# Deploy
npx wrangler deploy
```

## Security Checklist

### Pre-Deployment

- [ ] Cloudflare Access configured across **all** reachable Worker hostnames (`workers_dev = false` and `preview_urls = false` when using a custom domain)
- [ ] API token created (D1 Edit only)
- [ ] All secrets set via wrangler (`ACCOUNT_ID`, `API_KEY`, `TEAM_DOMAIN`, `POLICY_AUD`, and optional `ALLOWED_ORIGINS`)
- [ ] .env removed from production
- [ ] Secrets never hardcoded in `wrangler.toml`
- [ ] CORS origins restricted (same-origin default or explicit `ALLOWED_ORIGINS`)
- [ ] HTTPS enforced
- [ ] Input validation enabled
- [ ] Error handling doesn't expose internals
- [ ] SQL queries parameterized

### Post-Deployment

- [ ] Access policies tested
- [ ] Authentication working
- [ ] API endpoints secured
- [ ] Logs monitoring enabled
- [ ] Backup process tested
- [ ] Incident response plan ready
- [ ] Team trained on security
- [ ] Regular security reviews scheduled

## Regular Maintenance

### Weekly

- Review access logs
- Check for failed auth attempts
- Monitor error rates

### Monthly

- Review API token permissions
- Update dependencies
- Check for security updates
- Review access policies

### Quarterly

- Full security audit
- Penetration testing (if applicable)
- Update incident response plan
- Team security training

## Resources

**Security Documentation:**

- [Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/policies/access/)
- [Workers Security](https://developers.cloudflare.com/workers/platform/security/)
- [D1 Security](https://developers.cloudflare.com/d1/platform/security/)

**Reporting Security Issues:**

- See **[[Security Policy]]** (SECURITY.md)
- Email: security@yourdomain.com
- GitHub Security Advisories

## Next Steps

- **[[Authentication Setup]]** - Configure Cloudflare Access
- **[[Production Deployment]]** - Deploy securely
- **[[Troubleshooting]]** - Security issues
- **[[Configuration]]** - Secure configuration

---

**Need Help?** See [[Troubleshooting]] or [open an issue](https://github.com/neverinfamous/d1-manager/issues).
