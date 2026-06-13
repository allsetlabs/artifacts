# Artifacts

Non-project repository for infrastructure configs, static sites, reverse proxy settings, and other operational files that don't belong to a specific application module.

## What belongs here

- Reverse proxy configs (nginx, Caddy, etc.)
- Static sites and one-off HTML pages
- Infrastructure-as-code snippets (homelab, VPN, DNS)
- Any artifact that supports the allsetlabs ecosystem but isn't a standalone app

## Structure

Organize by concern:

```
nginx/          — reverse proxy configs
static-sites/   — one-off HTML/static deployments
infra/          — infrastructure scripts and configs
```

## Rules

1. Each config should include a short comment or companion README explaining what it proxies/serves and why.
2. Keep secrets out — no API keys, passwords, or tokens. Reference environment variables or secret managers instead.
3. Test configs locally before committing (e.g. `nginx -t` for nginx files).
