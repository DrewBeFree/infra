# Card Link Checker

**Script:** `/home/drew/GitHub/infra/scripts/check-card-links.sh`  
**Cron:** `0 * * * *`  
**Logs:** `/home/drew/backups/card-link-checks/`

## Purpose

Hourly verification that public-facing card/launcher links return HTTP 200.

## Monitored URLs

- `https://world.drewbefree.com/launcher.html`
- `https://world.drewbefree.com/`
- `https://wiki.drewbefree.com/wiki/`

## Status

- Created: 2026-07-30
- First run will appear in the backup logs directory after the next hourly tick.