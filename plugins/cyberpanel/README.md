# cyberpanel

Claude Code skill for administering, troubleshooting, and deploying to [CyberPanel](https://github.com/usmannasir/cyberpanel) — the free, OpenLiteSpeed-based hosting control panel.

## What's inside

- **[skills/cyberpanel/SKILL.md](skills/cyberpanel/SKILL.md)** — core architecture, CLI fast-path, and routing to the reference files below.
- **references/cli-commands.md** — every `cyberpanel` CLI subcommand (websites, packages, users, databases, SSL, FTP).
- **references/laravel-ols-deployment.md** — deploying Laravel or single-file PHP apps onto OpenLiteSpeed specifically, plus a `deploy.sh` template.
- **references/troubleshooting.md** — panel-down / site-down / SSL / bandwidth / runaway-cron playbooks with exact commands.

## Install

```
/plugin marketplace add aldoyh/claude-skills
/plugin install cyberpanel@doytech-skills
```

or

```
npx skills add aldoyh/claude-skills --skill cyberpanel --agent claude-code
```

---

Made with Love ❤️ in Bahrain 🇧🇭 · Architect By Doy
