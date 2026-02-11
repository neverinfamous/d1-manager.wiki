# Installation

This guide covers all methods for installing and setting up D1 Database Manager.

## Prerequisites

Before you begin, ensure you have:

- **Node.js 20 or higher** - [Download here](https://nodejs.org/)
- **npm** (comes with Node.js)
- **Git** - For cloning the repository
- **Cloudflare Account** - Required for production deployment (free tier available)

## Installation Methods

### Method 1: Clone from GitHub (Recommended)

```bash
# Clone the repository
git clone https://github.com/neverinfamous/d1-manager.git

# Navigate to the project directory
cd d1-manager

# Install dependencies
npm install
```

### Method 2: Download Release

1. Visit the [Releases page](https://github.com/neverinfamous/d1-manager/releases)
2. Download the latest release archive
3. Extract the archive
4. Navigate to the extracted directory
5. Run `npm install`

### Method 3: Docker

```bash
# Pull the Docker image
docker pull writenotenow/d1-manager:latest

# Run the container
docker run -p 8787:8787 \
  -e ACCOUNT_ID="your-account-id" \
  -e API_KEY="your-api-key" \
  -e TEAM_DOMAIN="https://yourteam.cloudflareaccess.com" \
  -e POLICY_AUD="your-policy-aud" \
  writenotenow/d1-manager:latest
```

See [[Docker Deployment]] for more details.

## Post-Installation Setup

### 1. Environment Configuration

Copy the example environment file:

```bash
cp .env.example .env
```

For local development, the default values work out of the box:

```env
# .env (local development)
VITE_WORKER_API=http://localhost:8787
```

**Important:** For production, comment out or remove `VITE_WORKER_API` so the app uses `window.location.origin`.

### 2. Verify Installation

Check that all dependencies are installed correctly:

```bash
# Check Node.js version (should be 20+)
node --version

# Check npm version
npm --version

# Verify the build works
npm run build
```

### 3. Wrangler Configuration

The `wrangler.toml` file is included in the repository with production settings.

Edit `wrangler.toml` with your D1 database ID and R2 bucket name (see [[Configuration]]).

## Development Setup

For local development with mock data:

```bash
# Terminal 1 - Start frontend dev server
npm run dev
# Runs on: http://localhost:5173

# Terminal 2 - Start Worker API
npx wrangler dev --config wrangler.dev.toml --local
# Runs on: http://localhost:8787
```

The app will be available at **http://localhost:5173** with full functionality using mock data.

### Development Features

- ✅ **No Authentication Required** - Auth bypassed for localhost
- ✅ **Mock D1 Data** - Sample databases, tables, and queries
- ✅ **No Cloudflare Credentials** - Works without API keys
- ✅ **Hot Module Replacement** - Instant reload on changes
- ✅ **Full Feature Testing** - Test all UI components

## Production Setup

For production deployment, you'll need to:

1. **Create a Cloudflare account** (if you don't have one)
2. **Install Wrangler CLI** globally:

```bash
npm install -g wrangler
```

3. **Authenticate with Cloudflare**:

```bash
wrangler login
```

4. **Create the metadata database**:

```bash
# Create the D1 database
wrangler d1 create d1-manager-metadata

# Initialize the schema
wrangler d1 execute d1-manager-metadata --remote --file=worker/schema.sql
```

**Note for existing users upgrading:** If you're upgrading from an earlier version, run the schema command again to add new tables (like `undo_history` for the rollback feature). Existing tables won't be affected:

```bash
# Safe to run on existing metadata database
wrangler d1 execute d1-manager-metadata --remote --file=worker/schema.sql
```

5. **Set up Cloudflare Access** - See [[Authentication Setup]]

6. **Configure secrets** - See [[Production Deployment]]

## Updating

### Update from Git

```bash
# Pull latest changes
git pull origin main

# Install any new dependencies
npm install

# Rebuild the application
npm run build
```

### Update Docker Image

```bash
# Pull the latest image
docker pull writenotenow/d1-manager:latest

# Restart your containers
docker compose restart  # If using docker-compose
```

## Verifying the Installation

After installation, verify everything works:

1. **Start the development servers** (see Development Setup above)
2. **Open http://localhost:5173** in your browser
3. **Check that you see**:
   - The D1 Database Manager interface
   - Sample databases (dev-database, test-database)
   - No authentication prompt (local development mode)

4. **Test basic functionality**:
   - Click on a database to view tables
   - Open the Query Console
   - Try creating a new database

## Common Installation Issues

### Node.js Version Error

**Error:** `The engine "node" is incompatible with this module`

**Solution:** Upgrade to Node.js 20 or higher:

```bash
node --version  # Check current version
# Download latest LTS from https://nodejs.org/
```

### npm Install Failures

**Error:** `npm ERR! peer dependency errors`

**Solution:** Clear npm cache and reinstall:

```bash
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

### Port Already in Use

**Error:** `Port 5173 is already in use`

**Solution:** Kill the process using the port or use a different port:

```bash
# Kill process on port 5173 (Linux/Mac)
lsof -ti:5173 | xargs kill -9

# Or specify a different port
npm run dev -- --port 3000
```

### Wrangler Not Found

**Error:** `wrangler: command not found`

**Solution:** Install Wrangler globally:

```bash
npm install -g wrangler
```

Or use npx to run it without global installation:

```bash
npx wrangler dev
```

## System Requirements

### Minimum Requirements

- **CPU:** 1 core
- **RAM:** 512MB
- **Storage:** 500MB for installation
- **OS:** Windows 10+, macOS 10.15+, or Linux (any modern distro)
- **Browser:** Chrome 90+, Firefox 88+, Safari 14+, Edge 90+

### Recommended Requirements

- **CPU:** 2+ cores
- **RAM:** 2GB+
- **Storage:** 1GB+
- **Browser:** Latest version of Chrome, Firefox, Safari, or Edge

## Next Steps

After successful installation:

1. **[[Quick Start Guide]]** - Learn the basics
2. **[[Configuration]]** - Customize your setup
3. **[[Local Development]]** - Start developing
4. **[[Production Deployment]]** - Deploy to production

## Uninstallation

If you need to remove D1 Manager:

```bash
# Remove the project directory
rm -rf d1-manager

# Remove global Wrangler (optional)
npm uninstall -g wrangler

# Clean up Cloudflare resources (if deployed)
wrangler d1 delete d1-manager-metadata  # Delete metadata database
wrangler delete  # Delete Worker
```

---

**Need Help?** See [[Troubleshooting]] or [open an issue](https://github.com/neverinfamous/d1-manager/issues).
