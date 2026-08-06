# Deploying Laravel / single-file PHP apps to a CyberPanel (OpenLiteSpeed) box

OpenLiteSpeed is LSAPI-based, not Apache or nginx — most Laravel deployment tutorials assume one of those two, and their instructions don't map 1:1. This is the delta.

## Single-file PHP apps (Doy's default stack)

These need almost nothing beyond the website itself:

1. `cyberpanel createWebsite ...` (see `references/cli-commands.md`)
2. Drop the single `.php` file (plus any SQLite file) into the site's webroot.
3. Make sure the SQLite file's directory is writable by the site's Linux user, not root — this is the #1 cause of a silent 500 on single-file apps that worked fine locally.
4. `cyberpanel issueSSL --domainName ...`

No build step, no queue worker, no rewrite rules beyond the default — this is exactly why it's first in the stack hierarchy.

## Laravel 13 apps

### 1. Website + document root

Create the website first, then fix the document root — CyberPanel's `createWebsite` points docRoot at the site's `public_html/` by default, but Laravel's public entry point is `public/` *inside* the project. Two ways to reconcile this:

- **Preferred**: deploy the whole Laravel project into `public_html/`, then in the panel (Websites → List Websites → Manage → vhost conf, or by editing `/usr/local/lsws/conf/vhosts/<domain>/vhost.conf` directly) change `docRoot` to `$VH_ROOT/public_html/public`.
- **Alternative**: symlink `public_html` to the project's `public/` directory and keep the rest of the project one level up, outside the webroot entirely (more secure — `.env` and `app/` are never web-reachable even by misconfiguration).

### 2. Rewrite rules

Laravel's stock `.htaccess` (Apache `mod_rewrite` syntax) works under OLS *only* if the vhost's PHP context has "Allow Override" enabled for that directory. It's more reliable to set the rewrite directly in the vhost's own Rewrite tab using OLS's rule syntax, which for Laravel's standard front-controller pattern is:

```
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^ index.php [L]
```

This is the same rule Laravel ships, and OLS's rewrite engine understands standard Apache-style rewrite syntax in this context — the difference is *where* it needs to live (vhost config vs. relying purely on `.htaccess`), not the syntax itself.

### 3. PHP version and extensions

Set via the panel's PHP tab per-website, or `--php` at `createWebsite` time. Laravel 13 requires PHP 8.2+; Doy's stack targets 8.5+. Verify what's actually active for the site — OLS runs a distinct LSPHP binary per configured version (e.g. `/usr/local/lsws/lsphp85/bin/php`), separate from whatever `php` resolves to at the system shell. A `php -v` in an SSH session can show a different version than what the site is actually running under.

Required/typical Laravel extensions (`ctype`, `curl`, `dom`, `fileinfo`, `filter`, `hash`, `mbstring`, `openssl`, `pcre`, `pdo`, `session`, `tokenizer`, `xml`) are usually bundled with CyberPanel's LSPHP builds — confirm any that aren't (e.g. `redis`, `imagick`) are enabled in that PHP version's `php.ini` under `/usr/local/lsws/lsphp<version>/etc/php.ini`, since they're not always on by default.

### 4. Permissions

```bash
chown -R <site-user>:<site-user> /home/<domain>/public_html
find /home/<domain>/public_html/storage -type d -exec chmod 775 {} \;
find /home/<domain>/public_html/bootstrap/cache -type d -exec chmod 775 {} \;
```

Root-owned `storage/` or `bootstrap/cache/` (common after a manual `scp`/`rsync` deploy run as root) is the most common cause of a fresh Laravel deploy 500ing immediately with a "permission denied" in the log that never surfaces to the browser.

### 5. Queue workers and the scheduler

OLS has no Supervisor-equivalent process manager bundled. For `php artisan queue:work`, create a systemd unit rather than relying on `nohup` or a screen session that dies on reboot:

```ini
# /etc/systemd/system/laravel-queue-<app>.service
[Unit]
Description=Laravel queue worker for <app>
After=network.target mariadb.service

[Service]
User=<site-user>
WorkingDirectory=/home/<domain>/public_html
ExecStart=/usr/local/lsws/lsphp85/bin/php artisan queue:work --sleep=3 --tries=3
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now laravel-queue-<app>
```

For the scheduler, a single cron entry per app is simpler than a systemd timer:

```
* * * * * cd /home/<domain>/public_html && /usr/local/lsws/lsphp85/bin/php artisan schedule:run >> /dev/null 2>&1
```

Point cron and the systemd unit at the *site's* LSPHP binary, not system `php` — otherwise the worker runs under a different PHP version/extension set than the one actually serving requests, and bugs won't reproduce between them.

## `deploy.sh` template

Matches Doy's `./deploy.sh up|check|reset` convention — wraps the CyberPanel CLI and artisan rather than being a bare rsync+ssh script, so the same script is the source of truth for both first deploy and redeploy.

```bash
#!/usr/bin/env bash
set -euo pipefail

DOMAIN="app.doy.tech"
PHP_VERSION="8.5"
SITE_PATH="/home/${DOMAIN}/public_html"
SITE_USER="${DOMAIN//./}"   # adjust to match CyberPanel's actual generated username

up() {
  if ! cyberpanel listWebsites | grep -q "$DOMAIN"; then
    cyberpanel createWebsite --package Default --owner admin \
      --domainName "$DOMAIN" --email admin@doy.tech --php "$PHP_VERSION"
    cyberpanel issueSSL --domainName "$DOMAIN"
  fi

  rsync -az --delete --exclude='.env' --exclude='storage' ./ "root@server:${SITE_PATH}/"

  ssh root@server "cd ${SITE_PATH} && \
    chown -R ${SITE_USER}:${SITE_USER} . && \
    /usr/local/lsws/lsphp${PHP_VERSION//./}/bin/php artisan migrate --force && \
    /usr/local/lsws/lsphp${PHP_VERSION//./}/bin/php artisan config:cache && \
    /usr/local/lsws/lsphp${PHP_VERSION//./}/bin/php artisan route:cache && \
    /usr/local/lsws/lsphp${PHP_VERSION//./}/bin/php artisan view:cache && \
    systemctl restart laravel-queue-${SITE_USER}"

  check
}

check() {
  local code
  code=$(curl -s -o /dev/null -w '%{http_code}' "https://${DOMAIN}")
  if [ "$code" = "200" ]; then
    echo "✅ ${DOMAIN} healthy (HTTP ${code})"
  else
    echo "❌ ${DOMAIN} returned HTTP ${code}" >&2
    exit 1
  fi
}

reset() {
  ssh root@server "cd ${SITE_PATH} && \
    /usr/local/lsws/lsphp${PHP_VERSION//./}/bin/php artisan cache:clear && \
    /usr/local/lsws/lsphp${PHP_VERSION//./}/bin/php artisan config:clear && \
    /usr/local/lsws/lsphp${PHP_VERSION//./}/bin/php artisan queue:restart"
  check
}

case "${1:-}" in
  up) up ;;
  check) check ;;
  reset) reset ;;
  *) echo "usage: $0 {up|check|reset}"; exit 1 ;;
esac
```

Adjust `SITE_USER`, the SSH target, and the LSPHP path fragment to match the actual box — CyberPanel's generated Linux username for a site isn't always a clean transform of the domain, so verify with `cyberpanel listUsers` or the panel UI rather than assuming the `${DOMAIN//./}` guess above is correct.
