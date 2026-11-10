# Configuration

Complete guide to configuring D1 Database Manager for different environments.

## Environment Variables

D1 Manager uses environment variables for configuration. There are two types:

1. **Frontend Environment Variables** - Stored in `.env` (Vite)
2. **Worker Secrets** - Stored securely in Cloudflare Workers

## Frontend Configuration

### .env File

Create a `.env` file in the project root:

```bash
cp .env.example .env
```

### Frontend Variables

| Variable          | Description    | Default                  | Required |
| ----------------- | -------------- | ------------------------ | -------- |
| `VITE_WORKER_API` | Worker API URL | `window.location.origin` | No       |

#### VITE_WORKER_API

Specifies where the frontend sends API requests.

**Local Development:**

```env
VITE_WORKER_API=http://localhost:8787
```

**Production:**

```env
# Comment out or remove this line
# VITE_WORKER_API=http://localhost:8787
```

> When undefined, the app uses `window.location.origin` (same domain as the frontend).

## Worker Configuration

### Wrangler Configuration Files

D1 Manager uses two Wrangler config files:

| File                | Purpose                                      |
| ------------------- | -------------------------------------------- |
| `wrangler.toml`     | Production configuration (committed to repo) |
| `wrangler.dev.toml` | Local development configuration              |

### wrangler.toml (Production)

```toml
name = "d1-manager"
main = "worker/index.ts"
compatibility_date = "2025-01-01"
compatibility_flags = ["nodejs_compat"]
workers_dev = false
preview_urls = false

# Asset configuration for serving frontend
[assets]
directory = "dist"
binding = "ASSETS"

# Custom domain routing (optional)
[[routes]]
pattern = "d1.yourdomain.com/*"
zone_name = "yourdomain.com"

# D1 database binding for metadata
[[d1_databases]]
binding = "DB"
database_name = "d1-manager-metadata"
database_id = "your-database-id-here"

# R2 Backup Bucket (optional - enables cloud backups)
[[r2_buckets]]
binding = "BACKUP_BUCKET"
bucket_name = "d1-manager-backups"

# Durable Objects for async backup processing
[[durable_objects.bindings]]
name = "BACKUP_DO"
class_name = "BackupDO"
script_name = "d1-manager"

[[migrations]]
tag = "v1"
new_classes = ["BackupDO"]

# Observability
[observability]
enabled = true
```

#### Configuration Options

**name** - Worker name (must be unique in your account)

```toml
name = "d1-manager"
```

**main** - Entry point file

```toml
main = "worker/index.ts"
```

**compatibility_date** - Cloudflare Workers runtime version

```toml
compatibility_date = "2024-10-15"
```

**workers_dev / preview_urls** - Enable/disable `*.workers.dev` and preview URLs

```toml
workers_dev = false   # Recommended when using a custom domain
preview_urls = false  # Keep disabled unless covered by Cloudflare Access
```

> **Security Warning:** Enabling `workers_dev = true` or `preview_urls = true` exposes additional public Worker hostnames that bypass a custom-domain-only Cloudflare Access policy unless every reachable hostname is explicitly covered by Cloudflare Access.

**assets** - Frontend asset serving

```toml
[assets]
directory = "dist"      # Build output directory
binding = "ASSETS"      # Binding name in Worker code
```

**routes** - Custom domain routing

```toml
[[routes]]
pattern = "d1.yourdomain.com/*"     # URL pattern
zone_name = "yourdomain.com"         # Cloudflare zone
```

> Multiple routes can be defined for multiple domains.

**d1_databases** - D1 database bindings

```toml
[[d1_databases]]
binding = "DB"                                    # Binding name
database_name = "d1-manager-metadata"             # Database name
database_id = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx"  # Database UUID
```

**r2_buckets** - R2 storage for backups (optional)

```toml
[[r2_buckets]]
binding = "BACKUP_BUCKET"                         # Binding name
bucket_name = "d1-manager-backups"                # R2 bucket name
```

**durable_objects** - Async backup processing (required if using R2)

```toml
[[durable_objects.bindings]]
name = "BACKUP_DO"
class_name = "BackupDO"
script_name = "d1-manager"

[[migrations]]
tag = "v1"
new_classes = ["BackupDO"]
```

**observability** - Logging and monitoring

```toml
[observability]
enabled = true  # Enable Worker analytics
```

### wrangler.dev.toml (Local Development)

```toml
name = "d1-manager-dev"
main = "worker/index.ts"
compatibility_date = "2024-10-15"

# No asset binding needed for local dev (Vite serves frontend)
# No D1 binding needed (uses mock data)
```

This simplified config is used for local development with mock data.

## Worker Secrets

Secrets are encrypted environment variables stored securely in Cloudflare.

### Required Secrets (Production)

| Secret        | Description                   | How to Get                  |
| ------------- | ----------------------------- | --------------------------- |
| `ACCOUNT_ID`  | Cloudflare Account ID         | Dashboard URL               |
| `API_KEY`     | Cloudflare API Token          | API Tokens page             |
| `TEAM_DOMAIN` | Cloudflare Access Team Domain | Zero Trust dashboard        |
| `POLICY_AUD`  | Application Audience Tag      | Access Application settings |

### Optional Secrets

| Secret            | Description                                                                                       | Default               |
| ----------------- | ------------------------------------------------------------------------------------------------- | --------------------- |
| `ALLOWED_ORIGINS` | Comma-separated list of additional trusted origins for credentialed CORS & state-changing APIs | Same-origin (`origin === url.origin`) |

### Setting Secrets

Use the Wrangler CLI to set secrets:

```bash
# Set each secret (you'll be prompted to enter the value)
npx wrangler secret put ACCOUNT_ID
npx wrangler secret put API_KEY
npx wrangler secret put TEAM_DOMAIN
npx wrangler secret put POLICY_AUD

# Optional: allow additional trusted frontend origins
# npx wrangler secret put ALLOWED_ORIGINS
```

### Getting Secret Values

#### ACCOUNT_ID

Found in the Cloudflare dashboard URL:

```
https://dash.cloudflare.com/YOUR_ACCOUNT_ID
                           ^^^^^^^^^^^^^^^^
```

Or go to: Workers & Pages → Overview → Account ID

#### API_KEY

1. Go to [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. Click your profile → **API Tokens**
3. Click **Create Token** → **Create Custom Token**
4. Configure permissions:
   - **Account** → **D1** → **Edit**
5. Copy the token immediately (shown only once)

> **Important:** Use an API Token, not the Global API Key.

#### TEAM_DOMAIN

Your Cloudflare Zero Trust team domain:

```
https://yourteam.cloudflareaccess.com
```

1. Go to [Cloudflare Zero Trust](https://one.dash.cloudflare.com/)
2. Settings → General
3. Copy your Team Domain

#### POLICY_AUD

Application Audience Tag from Cloudflare Access:

1. Go to Zero Trust → Access → Applications
2. Select your D1 Manager application
3. Copy the **Application Audience (AUD)** tag

Example:

```
a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6
```

### Listing Secrets

Check which secrets are set:

```bash
npx wrangler secret list
```

### Deleting Secrets

Remove a secret:

```bash
npx wrangler secret delete SECRET_NAME
```

## Database Configuration

### Create Metadata Database

The Worker uses a D1 database to store query history and saved queries:

```bash
# Create the database
npx wrangler d1 create d1-manager-metadata

# Initialize the schema
npx wrangler d1 execute d1-manager-metadata --remote --file=worker/schema.sql
```

### Update wrangler.toml

After creating the database, update `wrangler.toml`:

```toml
[[d1_databases]]
binding = "DB"
database_name = "d1-manager-metadata"
database_id = "YOUR_DATABASE_ID_FROM_CREATE_COMMAND"
```

### Protected System Database

The `d1-manager-metadata` database is automatically protected from:

- Deletion
- Renaming
- Export
- Appearing in the database list

This prevents accidental deletion of application data.

## CORS & Cross-Origin Protection

CORS (Cross-Origin Resource Sharing) and cross-origin request validation are enforced in `worker/utils/cors.ts`.

### Local Development CORS

When the Worker runs in local development mode (`localhost` / `127.0.0.1` **without** production credentials or Cloudflare Access settings), `http://localhost:*` and `http://127.0.0.1:*` origins (such as Vite on `http://localhost:5173`) are automatically permitted.

### Production CORS & `ALLOWED_ORIGINS`

In production:

- **Same-origin requests** (`originUrl.origin === requestUrl.origin`) are always permitted by default.
- **Additional trusted origins** (for example, a standalone frontend hosted on another domain) can be configured without modifying code via the optional `ALLOWED_ORIGINS` secret:

```bash
npx wrangler secret put ALLOWED_ORIGINS
# Example value: https://d1.yourdomain.com,https://admin.yourdomain.com
```

- **Untrusted origins** never receive `Access-Control-Allow-Origin` or `Access-Control-Allow-Credentials`, preflight `OPTIONS` requests from untrusted origins return `403 Forbidden`, and cross-origin state-changing `/api/*` requests (`POST`, `PUT`, `PATCH`, `DELETE`) from untrusted origins are blocked with `403 Forbidden`.

## Advanced Configuration

### Custom Port for Local Development

#### Frontend (Vite)

```bash
npm run dev -- --port 3000
```

Update `.env`:

```env
VITE_WORKER_API=http://localhost:8787
```

#### Worker (Wrangler)

```bash
npx wrangler dev --config wrangler.dev.toml --local --port 8788
```

Update `.env`:

```env
VITE_WORKER_API=http://localhost:8788
```

### Multiple Environments

Create separate configs for different environments:

```bash
wrangler.staging.toml
wrangler.production.toml
```

Deploy to specific environment:

```bash
npx wrangler deploy --config wrangler.staging.toml
```

### Build Configuration

#### Vite Configuration (`vite.config.ts`)

```typescript
export default defineConfig({
  plugins: [react()],
  server: {
    port: 5173,
    strictPort: false,
  },
  build: {
    outDir: "dist",
    sourcemap: true,
  },
});
```

#### TypeScript Configuration

**tsconfig.json** - Main TypeScript config
**tsconfig.app.json** - Frontend-specific config
**tsconfig.node.json** - Node.js-specific config

### Asset Caching

Configure asset caching in `wrangler.toml`:

```toml
[assets]
directory = "dist"
binding = "ASSETS"

# Optional: Configure caching
[assets.cache]
max_age = 31536000  # 1 year for static assets
```

## Configuration Validation

### Check Configuration

```bash
# Validate wrangler.toml
npx wrangler whoami

# Test local configuration
npx wrangler dev --config wrangler.dev.toml --local

# Test production configuration
npx wrangler deploy --dry-run
```

### Common Configuration Issues

#### Issue: "Failed to list databases"

**Cause:** Missing or incorrect `ACCOUNT_ID` or `API_KEY`

**Fix:**

```bash
npx wrangler secret list  # Check secrets are set
npx wrangler secret put ACCOUNT_ID
npx wrangler secret put API_KEY
```

#### Issue: "Authentication error"

**Cause:** Incorrect `TEAM_DOMAIN` or `POLICY_AUD`

**Fix:**

```bash
npx wrangler secret put TEAM_DOMAIN
npx wrangler secret put POLICY_AUD
```

#### Issue: "Mock data in production"

**Cause:** `VITE_WORKER_API` is set to localhost

**Fix:** Remove or comment out in `.env`:

```env
# VITE_WORKER_API=http://localhost:8787
```

Then rebuild:

```bash
npm run build
npx wrangler deploy
```

## Environment-Specific Tips

### Local Development

- Keep `VITE_WORKER_API=http://localhost:8787` in `.env`
- Use `wrangler.dev.toml` for Worker
- No secrets required
- Mock data automatically enabled

### Production

- Remove or comment out `VITE_WORKER_API`
- Use `wrangler.toml` (not tracked in git)
- Set all required secrets
- Real Cloudflare D1 data

### Staging/Testing

- Create `wrangler.staging.toml`
- Use separate D1 database for staging
- Set separate secrets with `--env staging`
- Deploy with `--config wrangler.staging.toml`

## Security Best Practices

1. **Never commit secrets** - Keep `.env` and `wrangler.toml` in `.gitignore`
2. **Use API Tokens** - Not Global API Keys
3. **Minimal Permissions** - Grant only D1 Edit permission
4. **Rotate Regularly** - Change API tokens periodically
5. **Audit Access** - Review Cloudflare Access logs

## Next Steps

- **[[Authentication Setup]]** - Configure Cloudflare Access
- **[[Production Deployment]]** - Deploy to Cloudflare Workers
- **[[Security Best Practices]]** - Secure your deployment
- **[[Troubleshooting]]** - Fix common configuration issues

---

**Need Help?** See [[Troubleshooting]] or [open an issue](https://github.com/neverinfamous/d1-manager/issues).
