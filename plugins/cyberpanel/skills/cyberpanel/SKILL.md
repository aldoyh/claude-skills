---
name: cyberpanel
description: "Comprehensive reference for administering, troubleshooting, and deploying to CyberPanel — the free OpenLiteSpeed hosting control panel (source repo: usmannasir/cyberpanel on GitHub). Covers the `cyberpanel` CLI (websites, users, packages, databases, SSL, PHP versions, FTP), the OpenLiteSpeed/lscpd service layer, config and log file locations, and deploying Laravel or single-file PHP apps onto a CyberPanel-managed VPS. Use this whenever the user mentions CyberPanel, OpenLiteSpeed, OLS, lscpd, lshttpd, deploying to a VPS or CyberPanel-hosted domain, creating a website/database/SSL cert via the CyberPanel CLI, or troubleshooting a CyberPanel/OpenLiteSpeed server (502s, panel not loading, SSL not renewing, PHP version mismatches, bandwidth not resetting) — even if they just say 'push this to the server,' 'set up SSL on the domain,' or 'the panel's down' and the target box is known to run CyberPanel."
---

# CyberPanel

CyberPanel is a free, OpenLiteSpeed-based hosting control panel — the open-source alternative to cPanel. It's two systems working together: **CyberPanel** (a Django app that gives you the admin UI + CLI) and **OpenLiteSpeed** (the actual web server serving traffic). They run as separate services and can fail independently, which is the single most useful thing to keep in mind when anything goes wrong.

This skill is a router. Read the sections below for the mental model and fast-path commands; go to the reference files for exhaustive detail so this file stays short enough to actually hold in context.

- **references/cli-commands.md** — every `cyberpanel` CLI subcommand grouped by domain (websites, packages, users, databases, SSL, FTP), with real flags.
- **references/laravel-ols-deployment.md** — deploying Laravel or single-file PHP apps onto OpenLiteSpeed specifically: vhost/document-root setup, rewrite rules, queue workers, permissions, and a `deploy.sh` template.
- **references/troubleshooting.md** — panel-down / site-down / SSL / bandwidth / runaway-cron playbooks with exact log paths and recovery commands.

## Core architecture (know this before touching anything)

| Component | What it is | Lives at | Controlled by |
|---|---|---|---|
| CyberPanel panel app | Django app, admin UI + API | `/usr/local/CyberCP` | `systemctl restart lscpd` |
| Panel daemon | Serves the :8090 UI | — | `lscpd.service` (older installs: `/usr/local/lscp`) |
| OpenLiteSpeed | The actual web server | `/usr/local/lsws` | `systemctl restart lshttpd` (some installs register it as `lsws`) **or** `/usr/local/lsws/bin/lswsctrl restart` |
| Per-site vhost config | Apache-style but OLS-flavored | `/usr/local/lsws/conf/vhosts/<domain>/` | edited via panel, or directly if scripting |
| Site webroot | — | `/home/<domain>/public_html` by default — **verify against the vhost's actual docRoot, don't assume** | — |
| MySQL/MariaDB | Panel's own DB + hosts app DBs | root password at `/etc/cyberpanel/mysqlPassword` | `systemctl restart mariadb` |
| SSL certs | Let's Encrypt via acme.sh | `/etc/letsencrypt/live/<domain>/` | `cyberpanel issueSSL` / `hostNameSSL` |

One important distinction: CyberPanel's *own* database is always MySQL/MariaDB — that has nothing to do with what database engine a hosted app uses. Don't let "SQLite for simple projects" (Doy's stack preference) bleed into assumptions about the panel itself.

**systemctl vs `lswsctrl` split-brain**: if OpenLiteSpeed was started via one mechanism, restarting it via the other can leave the PID untracked and the service looking "stopped" when it's actually running (or vice versa). If `systemctl status` and reality disagree, check `references/troubleshooting.md` before restarting blind.

## The `cyberpanel` CLI

Runs as root, no login/session needed — this is what makes it scriptable for deploys. Full flag reference in `references/cli-commands.md`; `cyberpanel -h` also self-documents. The commands you'll reach for on every new project:

```bash
# 1. create the website (do this once per project domain)
cyberpanel createWebsite --package Default --owner admin \
  --domainName app.doy.tech --email admin@doy.tech --php 8.3

# 2. issue SSL — domain must already resolve to the server's IP or this fails
cyberpanel issueSSL --domainName app.doy.tech

# 3. create the app database (skip for single-file PHP apps using SQLite)
cyberpanel createDatabase --databaseWebsite app.doy.tech \
  --dbName appdb --dbUsername appuser --dbPassword '...'

# check what's already on the box before creating something new
cyberpanel listWebsites
```

Don't guess a flag name under time pressure — the CLI fails ungracefully on a typo'd flag and can leave partial state behind (vhost created but SSL step silently skipped, etc.). Check the reference file first.

## Deploying Laravel or single-file PHP apps

Full walkthrough in `references/laravel-ols-deployment.md`. The gotchas that don't show up in generic Apache/nginx tutorials, because OpenLiteSpeed does things its own way:

- **Document root must point at `public/`**, not the project root — set this when creating the website, or fix the vhost's docRoot after.
- **Rewrite rules live in the vhost's own "Rewrite" tab**, not purely in `.htaccess` — Laravel's stock `.htaccess` still works if the context has "Allow Override" on, but for anything beyond the default it's worth setting the rewrite rule at the vhost level directly.
- **No built-in Supervisor equivalent.** `php artisan queue:work` and the scheduler need their own systemd unit or cron entry — OLS won't manage long-running processes for you.
- **PHP version is per-website**, chosen in the panel's PHP tab (or `--php` at creation). Laravel 13 needs 8.2+; Doy's stack targets 8.5+. Confirm with the site's actual LSPHP binary (`/usr/local/lsws/lsphp85/bin/php -v` style path), not bare `php -v`, since system PHP and the per-site LSPHP version are often different.
- **`storage/` and `bootstrap/cache/` need write access for the site's Linux user** (usually the domain-derived account CyberPanel created), not root — a `chown -R` to root during manual deploys is the most common cause of a Laravel 500 right after going live.

## Troubleshooting fast triage

Full detail and exact commands in `references/troubleshooting.md`. The order that saves the most time:

1. **Panel or site?** Panel = port 8090 (`lscpd`). Site = OpenLiteSpeed (7080 admin, 80/443 web). They fail independently — check both before assuming it's one or the other.
2. **Read logs before restarting anything.** OLS error log: `/usr/local/lsws/logs/error.log`. Per-site logs live under that vhost's own logs folder. The panel's own log is visible in the UI under Server Status → cyberCPMainLogFile, or via journalctl for `lscpd`.
3. **SSL showing self-signed / not renewing** is almost always stale cert files or a DNS/Cloudflare-proxy mismatch, not a CyberPanel bug — see the reference for the clean-and-reissue sequence.
4. **A default CyberPanel cron can restart OpenLiteSpeed every few minutes** on some installs (watching for stale `.htaccess` files), causing intermittent brief 502s across every hosted site. If restarts are happening on a suspiciously regular interval, check `crontab -l` and `/etc/crontab` before chasing a phantom application bug.

## Applying Doy's deployment conventions

When this is Doy's own deploy (not a general CyberPanel question), fold in his standing preferences rather than treating this as a from-scratch decision each time:

- Stack order: single-file PHP first, then vanilla PHP, then Laravel 13 + Livewire/Filament only once the project outgrows a single file.
- `./deploy.sh up|check|reset` should be a real wrapper around the CyberPanel CLI + artisan calls (create/verify the website, run migrations, clear/cache config, then health-check the domain over HTTPS) — not a bare `rsync`+`ssh`. See the template in `references/laravel-ols-deployment.md`.
- Bilingual EN/AR, Tajawal, RTL, dark-mode-default, and the "Made with Love ❤️ in Bahrain 🇧🇭" footer are app-level concerns that live in the codebase — this skill only covers getting the app onto the box, not what the app looks like once it's there.

## Platform support (verify before promising a feature)

CyberPanel targets **x86_64 only**: Ubuntu 24.04 / 22.04 / 20.04, AlmaLinux 8 / 9 / 10, RockyLinux 8 / 9, RHEL 8 / 9, CloudLinux 8, CentOS 9. PHP 7.4–8.5 natively; anything else via Ondrej's PPA (Ubuntu/Debian) or Remi (RHEL-family). Debian and ARM are community-supported at best — flag it explicitly if a target box is either, rather than assuming parity.

Install: `sh <(curl https://cyberpanel.net/install.sh || wget -O - https://cyberpanel.net/install.sh)`
Upgrade: `sh <(curl https://raw.githubusercontent.com/usmannasir/cyberpanel/stable/preUpgrade.sh || wget -O - https://raw.githubusercontent.com/usmannasir/cyberpanel/stable/preUpgrade.sh)`
