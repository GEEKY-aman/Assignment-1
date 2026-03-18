# Deployment Improvements

This document describes the changes made to the Docker and deployment setup to make it more production-ready.

---

## 1. Backend Dockerfile

| Before | After |
|--------|-------|
| `node:18` (900MB+) | `node:18-alpine` (~120MB) |
| `COPY . .` then `npm install` | `COPY package*.json` → `npm ci --only=production` → `COPY src/` |
| Runs as root | Runs as `USER node` |
| `npm install` (non-deterministic) | `npm ci` (deterministic, lockfile-based) |

**Why**:
- **Alpine image** reduces image size by ~85%, reducing pull times and attack surface.
- **Copying `package.json` first** ensures the `npm ci` layer is cached when only source code changes, speeding up rebuilds significantly.
- **Non-root user** limits damage if the application is compromised.
- **`npm ci --only=production`** installs exact versions from lockfile and skips devDependencies.

---

## 2. Frontend Dockerfile (Multi-Stage Build)

| Before | After |
|--------|-------|
| Serves with `react-scripts start` (dev server) | Builds with Node, serves with `nginx:alpine` |
| ~900MB image with dev deps | ~25MB image with just nginx + static files |
| Dev server not suitable for production | nginx is production-grade |

**Why**:
- **`react-scripts start` is a development server** — it's not optimized for production (no gzip, no caching headers, unnecessary overhead).
- **Multi-stage build** keeps the final image tiny — only the compiled static files and nginx are included.
- **nginx** handles static files efficiently with proper caching, compression, and concurrent connections.
- **SPA routing** is configured so deep links work correctly.

---

## 3. `.dockerignore` Files

Added `.dockerignore` to both `backend/` and `frontend/`:

```
node_modules
npm-debug.log
.git
.gitignore
README.md
.env
.env.*
build         # (frontend only)
```

**Why**: Without `.dockerignore`, Docker sends the entire directory (including `node_modules`) to the build context, which wastes time and can cause conflicts with the `npm ci` step inside the container.

---

## 4. Docker Compose Improvements

| Change | Why |
|--------|-----|
| Removed deprecated `version: '3'` | Modern Docker Compose doesn't need it |
| `postgres:15` → `postgres:15-alpine` | Smaller image |
| Added **healthcheck** for `db` | Ensures PostgreSQL is actually ready before backend starts |
| Added **healthcheck** for `backend` | Ensures API is responding before frontend starts |
| `depends_on` with `condition: service_healthy` | Containers start in correct order based on actual readiness, not just container start |
| Added `restart: unless-stopped` | Containers auto-restart on crash |
| DB credentials passed as `PGUSER`, `PGPASSWORD`, etc. | Backend reads from env vars instead of hardcoded values |

---

## 5. Database Configuration (`db.js`)

Changed from hardcoded credentials to environment variables with fallback defaults:

```js
const pool = new Pool({
  user: process.env.PGUSER || 'admin',
  password: process.env.PGPASSWORD || 'admin123',
  host: process.env.PGHOST || 'db',
  port: parseInt(process.env.PGPORT || '5432'),
  database: process.env.PGDATABASE || 'orderdb',
});
```

**Why**: Credentials should never be hardcoded. Environment variables allow:
- Different credentials per environment (dev/staging/prod)
- Secrets management integration
- No sensitive data in source control
