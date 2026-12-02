# Docker Compose Gateway Pattern

## Project layout
Organize config files by domain, not flat:
- `observer/` — monitoring stack (alloy, loki, prometheus, grafana)
- `database/` — database-related (postgres, redis, cloudbeaver, provision scripts)
- `apps/` — application configs and gateways (nginx)

## Port binding security
- All services bind to `127.0.0.1` (loopback). No `0.0.0.0` bindings.
- Only nginx (the gateway) is the external entry point.
- Services without direct host ports (database UIs, admin tools) are reachable only via nginx `proxy_pass`.
- Verify: `curl http://127.0.0.1:<port>/` should return 000 (connection refused) for non-exposed services.

## Nginx gateway config
- Listen on port 80 inside the container, map to host port 80 (loopback) for VPS parity. Use 8080 only for local macOS dev where port 80 requires root.
- Define upstreams for each backend service using Docker DNS names.
- Add `proxy_set_header Upgrade` and `Connection "upgrade"` for WebSocket support.
- Health check endpoint at `/health` returning JSON.
- Route pattern: `/service-name/` → `proxy_pass http://upstream/;`
- **proxy_pass trailing slash rule**: A trailing slash in `proxy_pass` strips the matched location prefix before forwarding. No trailing slash passes the full original URI. Match this to what the backend expects:
  - If the backend serves at a sub-path (e.g., CloudBeaver with `ROOT_URI=/cloudbeaver/`), use `proxy_pass http://upstream;` (no trailing slash) so the full `/cloudbeaver/...` URI reaches the backend.
  - If the backend serves at root and you want to strip the prefix, use `proxy_pass http://upstream/;` (trailing slash).
  - Getting this wrong causes "No route matched" or 404 errors because the backend receives the wrong path.

## Adding a new service
1. Create config under the appropriate domain folder.
2. Add service to compose.yaml with `networks: [obs]`.
3. If it needs external access, add an nginx upstream + location block.
4. If it's UI-only, do NOT expose a host port — access via nginx only.
5. Add to CI build matrix and smoke test.
6. Update README services table.

## Redis
- Single instance per project. Use DB indices (0-15) or key prefixes for separation.
- Expose on alternate host port (6380) to avoid local Homebrew Redis (6379).
- Config: maxmemory + maxmemory-policy, AOF persistence.

## CloudBeaver
- Image: `dbeaver/cloudbeaver:24.3.0`
- No host port — accessible only via nginx.
- Set `CLOUDBEAVER_ROOT_URI=/cloudbeaver/` in compose to match the nginx path.
- nginx: `proxy_pass http://cloudbeaver;` (NO trailing slash) — passes full `/cloudbeaver/...` URI.
- Health check: `wget -qO- http://localhost:8978/cloudbeaver/` (must include the sub-path).
- Data volume: `cloudbeaver_data:/opt/cloudbeaver/workspace`
- First-run requires admin setup wizard in browser.

### CloudBeaver security configuration
- `cloudbeaver.conf`: set `anonymousAccessEnabled: false`, `supportsCustomConnections: false`, `enabledAuthProviders: ["local"]`.
- Mount `cloudbeaver.conf` and `initial-data-sources.conf` as read-only volumes.
- Preconfigure one database connection in `initial-data-sources.conf` with a read-only DB credential. Set `savePassword: true` and omit the password field — CloudBeaver prompts on first use.
- Never store database passwords in committed config files. The `initial-data-sources.conf` and `data-sources.json` are committed; passwords are entered at runtime and stored in CloudBeaver's encrypted H2 database.
- CloudBeaver CE requires at least one admin account for management. Tradeoff: to have exactly one normal-access (read-only) account, you also need an admin account. The admin account should be secured and not used for routine DB access. Disable or restrict the admin account if only one login is required.
- `app_ro` DB user should have SELECT-only on the target database tables. Verify with `\du` and `information_schema.role_table_grants`.
- **Password policy**: CloudBeaver's default policy requires mixed case + number. Simple passwords like `change_me` are rejected. Relax via env vars `CLOUDBEAVER_POLICY_REQUIRE_MIXED_CASE=false` and `CLOUDBEAVER_POLICY_MIN_NUMBER_COUNT=0` in compose, or adjust config defaults. Runtime conf (`.cloudbeaver.runtime.conf`) caches the policy — delete it to regenerate from config.

## Redash via nginx
- Redash generates redirects to `/login` (absolute path, no `/redash/` prefix). Path-based routing (`/redash/`) breaks because redirects bypass the prefix — UNLESS you set `SCRIPT_NAME` as an environment variable.
- **Working solution with `/redash/` prefix**: set `SCRIPT_NAME=/redash` in the Redash service's `environment` in compose.yaml. Gunicorn reads `SCRIPT_NAME` from the process environment and sets it in the WSGI environ, making Redash generate all URLs with the `/redash/` prefix (redirects, asset URLs, API calls). Use `proxy_pass http://redash;` (NO trailing slash) so the full `/redash/...` path reaches gunicorn (gunicorn requires the request path to start with SCRIPT_NAME, and strips it to get PATH_INFO). No `proxy_redirect` or `sub_filter` needed.
- **Do NOT use** `proxy_set_header SCRIPT_NAME /redash` — gunicorn does not convert HTTP headers to WSGI environ variables. Only the process environment variable works.
- Set `REDASH_HOST=http://127.0.0.1/redash` (external URL with prefix) so Redash generates correct external links (emails, notifications).
- Set `REDASH_PROXIES_COUNT=1` so ProxyFix trusts `X-Forwarded-Host`. Redash's ProxyFix uses `x_for=PROXIES_COUNT, x_host=1` but does NOT set `x_proto` or `x_port`. `X-Forwarded-Host` (including port) is the reliable way to pass the host.
- Set `proxy_set_header X-Forwarded-Host $http_host;` in nginx so Redash's ProxyFix reconstructs the correct host.
- Alternative: put Redash at root `/` in nginx if the prefix approach proves unstable. `/redash/` can redirect to `/` for backward compat.
- This applies to any WSGI service (Flask/Django) that generates absolute-path URLs without respecting the configured base path.

## Notion MCP
- Rate-limits after repeated failed `update_content` calls. Batch updates into a single well-formed call.
- If `update_content` fails to match, fetch the page and compare rendered vs typed text (escaped characters, link-wrapped paths) before retrying.
- Do not brute-force retries — wait for the rate limit to clear.
