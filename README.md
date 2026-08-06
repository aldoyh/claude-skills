# doytech-skills

Claude Code skills from [Doy Tech](https://doy.tech) — broadcast engineering, deployment, and PHP/Laravel knowledge, packaged as reusable Claude skills.

This repo is both a **Claude Code plugin marketplace** and a **[vercel-labs/skills](https://github.com/vercel-labs/skills)**-compatible skill source — install it with either tool.

## Install with Claude Code (native)

```
/plugin marketplace add aldoyh/claude-skills
/plugin install cyberpanel@doytech-skills
```

## Install with `npx skills` (works across 70+ agents)

```
npx skills add aldoyh/claude-skills --skill cyberpanel --agent claude-code
```

## Skills in this catalog

| Skill | What it does |
|---|---|
| [`cyberpanel`](plugins/cyberpanel) | Administer, troubleshoot, and deploy to CyberPanel — the OpenLiteSpeed hosting control panel. CLI reference, Laravel/single-file PHP deployment on OpenLiteSpeed, and a troubleshooting playbook. |

More skills land here as they're built — this repo is structured so each new one just gets its own `plugins/<name>/` entry in `.claude-plugin/marketplace.json`.

---

Made with Love ❤️ in Bahrain 🇧🇭 · Architect By Doy
