# CyberPanel / OpenLiteSpeed troubleshooting playbook

Work top to bottom — most "the server is broken" reports resolve in the first two steps.

## 1. Isolate: panel or site?

They're separate services and fail independently.

```bash
systemctl status lscpd      # CyberPanel panel (port 8090)
systemctl status lshttpd    # OpenLiteSpeed (some installs register as `lsws` instead — try both)
```

If the panel is down but sites are still serving traffic fine, don't touch OpenLiteSpeed at all — restart only `lscpd`. If sites are 502ing but the panel UI loads, the problem is OpenLiteSpeed, not CyberPanel.

## 2. Read logs before restarting anything

Restarting blind hides the actual cause and just delays the next occurrence.

| What | Where |
|---|---|
| OpenLiteSpeed error log | `/usr/local/lsws/logs/error.log` |
| Per-site error/access logs | inside that vhost's own logs directory, set in the vhost config |
| CyberPanel's own error log (UI) | Server Status → cyberCPMainLogFile in the panel |
| CyberPanel's own error log (CLI) | `journalctl -u lscpd` |
| Consolidated panel-reported errors | `/home/cyberpanel/error-logs.txt` on some installs |

## 3. Panel down

```bash
systemctl restart lscpd
journalctl -u lscpd -n 50 --no-pager   # if it doesn't come back up, read why
```

If `lscpd` won't start and the log mentions the binary/directory (e.g. "is a directory" instead of a binary), the install is corrupted at the daemon level — this needs a repair install, not just a restart. Check `/usr/local/CyberCP` for an incomplete update before escalating further.

## 4. Site down / 502

```bash
systemctl status lshttpd            # or `lsws` depending on the install
/usr/local/lsws/bin/lswsctrl restart
```

**The systemctl/lswsctrl split-brain**: if OpenLiteSpeed was originally started via `systemctl`, keep using `systemctl` to control it — mixing in a direct `lswsctrl start` can leave systemd tracking a stale/wrong PID, so a subsequent `systemctl restart` looks like it worked but doesn't actually touch the running process. If `systemctl status` and actual traffic behavior disagree, check which mechanism last started it (`ps aux | grep litespeed` for the real PID vs. what systemd thinks it's tracking) before assuming a bug.

If it won't start at all, check the vhost config that changed most recently — a syntax error in one site's vhost config (often from a manual edit) can prevent the whole OpenLiteSpeed process from starting, taking every hosted site down at once, not just the misconfigured one.

## 5. SSL showing self-signed / browser cert warning despite "Issue SSL" succeeding

This is almost never a CyberPanel bug — it's stale cert files, DNS not actually pointing at the server, or a proxy (Cloudflare orange-cloud) intercepting the ACME challenge.

```bash
# confirm DNS actually resolves to this server's IP
dig +short example.com

# if stale certs are the suspect, clear and reissue
rm -rf /etc/letsencrypt/live/example.com
rm -rf /etc/letsencrypt/archive/example.com
rm -f /etc/letsencrypt/renewal/example.com.conf
cyberpanel issueSSL --domainName example.com
systemctl restart lshttpd   # OLS needs a restart to pick up the new cert, autoreload isn't always enough
```

If acme.sh itself seems broken (registration errors, thumbprint mismatches), reinstall it before troubleshooting further:

```bash
wget -O - https://get.acme.sh | sh
acme.sh --register-account -m your-email@example.com
```

## 6. Bandwidth not resetting monthly

Known issue on some versions/OS combos. Manual fix and the underlying cron:

```bash
/usr/local/CyberCP/scripts/reset_bandwidth.sh   # immediate manual reset

# should exist in root's crontab for automatic monthly reset — add if missing:
# 0 0 1 * * /usr/local/CyberCP/bin/python /usr/local/CyberCP/postfixSenderPolicy/client.py monthlyCleanup
crontab -l | grep monthlyCleanup
```

## 7. Intermittent brief 502s across every hosted site, on a regular interval

Check for a runaway default cron restarting OpenLiteSpeed on a schedule (a known default install cron watches for stale `.htaccess` files and unconditionally restarts `lshttpd`/`lsws` when it doesn't find one, which briefly drops every site on the box, not just the one it was checking):

```bash
crontab -l
cat /etc/crontab
grep -r "restart lsws\|restart lshttpd" /etc/cron*
```

If found, either fix the underlying condition it's checking for, or remove/narrow the cron so it doesn't do a full-server restart as its response.

## 8. MySQL/MariaDB root password lost or needs rotating

```bash
cat /etc/cyberpanel/mysqlPassword   # current root password
```

If rotating it manually, all of these need to stay in sync — miss one and the panel's DB features silently break:

- `/etc/cyberpanel/mysqlPassword`
- `/home/cyberpanel/.my.cnf`
- `/usr/local/CyberCP/CyberCP/settings.py` (and any duplicate `settings.py` copies some installs keep at `/usr/local/settings.py` or `/root/cyberpanel/CyberCP/settings.py`)

Prefer letting the panel's own password-change flow handle this rather than editing all of these by hand, if that flow is available on the installed version.
