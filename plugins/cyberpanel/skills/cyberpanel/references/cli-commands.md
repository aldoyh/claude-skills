# CyberPanel CLI — full command reference

All commands run as root (or via sudo) on the server itself, no panel login required. This is what makes the CLI scriptable for `deploy.sh`-style automation. Run `cyberpanel -h` on the box for the live, version-matched list — this file is the day-to-day cheat sheet, not a substitute for that.

Output for `list*` commands supports both a JSON mode and a tabular mode — check `-h` on the specific subcommand for the exact flag, since it varies slightly by CyberPanel version.

## Websites

```bash
# Create a website. package/owner/domainName/email/php are the required set.
cyberpanel createWebsite --package Default --owner admin \
  --domainName example.com --email admin@example.com --php 8.3

# Optional flags on create: --ssl 1, --dkim 1, --openBasedir 1
# Giving 1 enables the feature, 0 (or omitting) disables it.

# Delete a website (must be a master domain, not a child domain)
cyberpanel deleteWebsite --domainName example.com

# Create a child domain under an existing master
cyberpanel createChild --masterDomain example.com \
  --childDomain child.example.com --owner admin --php 8.3

# List all websites
cyberpanel listWebsites          # tabular
cyberpanel listWebsitesJson      # JSON, if your version supports it — else use listWebsites with a flag
```

## Packages (resource limits/quotas applied to a set of websites)

```bash
cyberpanel createPackage --owner admin --packageName MyPackage \
  --diskSpace 1000 --bandwidth 10000 --emailAccounts 100 \
  --dataBases 100 --ftpAccounts 100 --allowedDomains 100
# diskSpace/bandwidth are in MB — don't append "MB" yourself.
# allowedDomains = allowed child domains under this package.

cyberpanel deletePackage --packageName MyPackage
cyberpanel listPackages           # tabular
cyberpanel changePackage --domainName example.com --packageName MyPackage
# changePackage targets the master domain — child domains inherit, they don't need their own package.
```

## Users

```bash
cyberpanel createUser --firstName Hassan --lastName AlDoy \
  --email admin@doy.tech --userName doy --password '...' \
  --websitesLimit 10 --selectedACL user --securityLevel HIGH

cyberpanel editUser --userName doy --firstName Hassan --lastName AlDoy \
  --email admin@doy.tech --password '...' --securityLevel HIGH

cyberpanel listUsers              # shows ACL, disk usage, website count, suspended state
```

`--selectedACL` controls the permission tier (e.g. `user`, `reseller`, `admin` depending on what ACLs exist on the box). `--securityLevel HIGH` enables the panel's stricter session/2FA-adjacent behavior for that account.

## Databases

```bash
cyberpanel createDatabase --databaseWebsite example.com \
  --dbName appdb --dbUsername appuser --dbPassword '...'

cyberpanel deleteDatabase --dbName appdb
cyberpanel listDatabases           # scoped to a website in most versions — check -h
```

MySQL/MariaDB root credentials for the box itself (not per-app databases) live at `/etc/cyberpanel/mysqlPassword`.

## SSL

```bash
# Issue/renew Let's Encrypt SSL for a website (master or child domain)
cyberpanel issueSSL --domainName example.com

# SSL for the panel's own hostname (so :8090 doesn't show a self-signed warning)
cyberpanel hostNameSSL --domainName panel.example.com

# SSL for the mail server component
cyberpanel mailServerSSL --domainName example.com
```

Prerequisite for all three: the domain must already resolve (via public DNS, not just `/etc/hosts`) to the server's IP, or the ACME HTTP-01 challenge fails silently-ish. If a domain sits behind Cloudflare's orange-cloud proxy, either grey-cloud it during issuance or switch to a DNS-01 flow — HTTP-01 through Cloudflare's proxy is a common cause of "issued but browser still shows self-signed."

## FTP

```bash
cyberpanel createFTPAccount --domainName example.com \
  --userName ftpuser --password '...' --owner admin
# --owner must be an existing CyberPanel user, not an arbitrary string.
# Some versions support a -path flag to set a custom FTP root other than the site's default.
```

## PHP

PHP version changes are per-website and are typically done via `changePackage`-adjacent website-edit calls or directly in the panel's PHP tab — the CLI surface for this is thinner than the web UI. If scripting a PHP version bump for many sites, prefer editing via the panel's bulk tools or confirm the exact CLI subcommand with `cyberpanel -h` on the target box's installed version before relying on it in an automation script.

## A note on scripting against this CLI

The CLI has no dry-run mode and fails ungracefully on typo'd flags — a bad flag name can silently no-op a step (e.g., site created but SSL step skipped because the SSL command errored and the script didn't check the exit code). Any `deploy.sh` that chains these commands should:

- Check the exit code (and ideally parse the JSON `status` field, when available) after every `cyberpanel` call before proceeding to the next step.
- Run `listWebsites` first to confirm you're not re-creating something that already exists — `createWebsite` on an existing domain errors, but cleanly recovering from that mid-script is easier if you checked first.
- Log every CLI invocation and its output — this is the only audit trail you get, since there's no separate CyberPanel action log for CLI-originated changes in most versions.
