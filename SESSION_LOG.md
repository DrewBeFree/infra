## 2026-12-09 03:20 — vault-mcp v1.2.0: save-chat skill and instructions

**What we did:**
- Added `vault-mcp/clients/`: Claude skill `save-chat-to-vault`, paste-in custom instructions for ChatGPT/Grok, setup README; one shared note format for `inbox/ai-chats/`.
- Dry-ran the format through `vault_write_note` (frontmatter OK, existing path refused); sample deleted.
- Regenerated `internal-portal/changelog.html` (missed after the earlier vault-mcp merges).

**Where we stopped:**
- Draft PR open, not merged. Skill zip and instructions not yet installed in the apps.

**Next up:**
- Upload the skill to Claude, paste instructions into ChatGPT and Grok, set vault_write_note to Always allow; merge the PR.

## 2026-12-09 03:10 — vault-mcp AI chat inbox shipped and verified

**What we did:**
- vault-mcp v1.1.0: `/home/drew/wiki/inbox/ai-chats` bind-mounted read-write over the read-only vault; `READONLY_MODE=false`, `MEMORY_ENABLED=false`, `DISABLED_TOOLS` leaves `vault_write_note` as the only write tool; private/personal/backup masks kept.
- Backed up `.env` and `docker-compose.yml` first (`~/backups/vault-mcp/*-before-write`).
- Verified over the public URL: 18 tools; a write to the inbox landed on disk; writes to other folders, the vault root, `private/` and a `../` path refused (`EROFS`).
- End to end: Claude, ChatGPT and Grok each wrote a note to `inbox/ai-chats/` after refreshing their connectors; all test notes deleted.
- Added `vault-mcp/CHANGELOG.md` (v1.0.0, v1.1.0); PR #53 merged to main.

**Where we stopped:**
- No open items. Connector live at `https://atlas.tail401605.ts.net/mcp`, writing to `inbox/ai-chats/` only.

**Next up:**
- No pending work.

## 2026-12-08 — vault-mcp published (read-only Obsidian connector)

**What we did:**
- Added `vault-mcp/`: Vault Cortex v1.3.0 pinned by digest, vault `:ro`, READONLY_MODE=true, MEMORY_ENABLED=false, 127.0.0.1:8765.
- Hid `private/`, `personal/`, `wiki-external-backups/` with read-only tmpfs mounts; 727 notes readable.
- Moved Hermes's tailnet-only Serve from :443 to :9443, routed through the mobile-proxy nginx (it rewrites Host), so the dashboard now loads; browser-tested Chat WebSockets. `dashboard.public_url` left empty (setting it would break World Atlas).
- Turned on Funnel 443 → vault-mcp. Public checks pass: no-auth 401, token works, 17 read-only tools, OAuth issuer https, :9443 not public.
- Backups: `.env` plus pre-move and post-publish Serve snapshots in `~/backups/vault-mcp/`. Mission-control README now points at :9443 (branch `docs/hermes-serve-9443`).

**Where we stopped:**
- Connector live at `https://atlas.tail401605.ts.net/mcp`. claude.ai connected and verified 19:58 (OAuth consent + 17 tools); ChatGPT and Grok not added yet.

**Next up:**
- Add the connector in ChatGPT and Grok.

## 2026-07-29 17:20 — Obsidian wiki backup ownership moved into infra

**What we did:**
- Verified Atlas `/home/drew/wiki` and Alienware `C:\Users\drewb\Documents\Obsidian\wiki` are synchronized through Syncthing.
- Cleaned up Atlas Syncthing user-service supervision so `syncthing.service` is active instead of failed-with-orphaned-process.
- Moved Obsidian backup ownership into `infra/obsidian/` instead of leaving the real script as a random `/home/drew/bin` one-off.
- Added hourly hardlink snapshots for `/home/drew/wiki` under `/home/drew/backups/obsidian-wiki` with retention and a restore runbook.
- Updated cron to call `/home/drew/GitHub/infra/obsidian/scripts/backup-obsidian-wiki.sh`; `/home/drew/bin/backup-obsidian-wiki.sh` is now only a compatibility wrapper.

**Where we stopped:**
- Latest verified snapshot: `/home/drew/backups/obsidian-wiki/snapshots/20260729-171736`.
- Cron has exactly one `obsidian-wiki-backup` entry and `cron` is active.
- Handoff log: `logs/session-2026-07-29-obsidian-wiki-sync-backups.md`.

**Next up:**
- Add off-box encrypted backup with `restic` or `borg` if Atlas disk-loss protection is required.

## 2026-07-28 20:02 — Atlas P40 Grafana no-data triage

**What we did:**
- Restored `atlas-nvidia-smi-exporter.service` by pointing its `ExecStart` at `/home/drew/GitHub/infra/monitoring/nvidia-smi-exporter.py` instead of stale `/home/drew/monitoring/nvidia-smi-exporter.py`.
- Verified Prometheus now scrapes `nvidia_gpu` successfully and the `Atlas P40 Benchmark Summary` dashboard has live metric inputs again.
- Documented the separate Hermes/Ollama model-list config issue observed during the Qwen session.
- Added GPU `No data` triage commands to `monitoring/MONITORING_DEPLOYMENT_GUIDE.md`.

**Where we stopped:**
- GPU exporter is active; `up{job="nvidia_gpu"}=1`.
- Current observed values: temperature `89`, memory used `162529280`, utilization `0`.
- Handoff log: `logs/session-2026-07-28-atlas-p40-grafana-no-data.md`.

**Next up:**
- Fix `/home/drew/.hermes/config.yaml` so `providers.ollama.models` is a YAML list, start a fresh Hermes session, then run a Qwen prompt while watching GPU utilization.

﻿## 2026-06-25 19:20 — Logoff and Hermes testing guidance

**What we did:**
- Completed first logoff checklist and pushed infra SESSION_LOG.md
- Researched Hermes infrastructure (mobile proxy, websocket routing)
- Documented three recommended tests: basic HTTP (401 auth check), authenticated access (HTML response), and websocket realtime (/api/events with token)
- Provided guidance on verifying the recent websocket proxy fix

**Where we stopped:**
- No open items; session ready to wrap

**Next up:**
- No pending work
## 2026-06-25 19:16 — Session wrap-up

**What we did:**
- Ran logoff checklist

**Where we stopped:**
- Clean working tree, all changes committed

**Next up:**
- No pending work
## 2026-06-08 17:56 â€” Fix raw issue import 404 for experimental

**What we did:**
- Root cause: receive-task-sync.yml used ${{ secrets.GITHUB_TOKEN }} (infra-repo scoped only) for the inline "Import ALL GitHub issues" python and the dispatch/scheduled sync steps; github_request to /repos/DrewBeFree/trading-scanner-experimental/... (and fetch_issues etc.) returned 404.
- Updated receive-task-sync.yml: all GITHUB_TOKEN envs now ${{ secrets.DISPATCH_PAT || secrets.GITHUB_TOKEN }}; dispatch + scheduled run blocks now write /tmp/task-sync/github.env + leantime.env from the 1P-loaded values + PAT at runtime, then pass --env to the sync-* and project-items commands (so they consume fresh runtime creds instead of ~/services/task-sync/ host files on atlas).
- Committed + pushed the receiver fix to DrewBeFree/infra@main (5ec48e4).
- Also synced trading-scanner-experimental's .github/workflows/trigger-task-sync.yml to the canonical template (was hardcoding short "trading-scanner-experimental" in source_repo payload + missing backlog.md path; now uses ${{ github.repository }} and matches the good version in trading-scanner).
- Expanded the rollout comment in the receiver yml to document the infra-side DISPATCH_PAT requirement for cross-repo reads.

**Where we stopped:**
- Fix is live on main. The next repository_dispatch (or workflow_dispatch / schedule) will run the updated receiver on atlas; the import step should now get 200 on the first github_request and create/update Leantime tickets carrying the "task-sync-id: gh-issue:DrewBeFree/trading-scanner-experimental#N" marker + GitHub link in description.
- The "Run ecosystem task sync..." steps in dispatch will also feed correct Leantime creds (previously may have been using stale or missing host .env).
- trading-scanner-experimental trigger change is only local (in /home/drew/GitHub/apps/trading-scanner-experimental clone); not yet pushed.
- Any pre-existing blank/duplicate Leantime ticket without a gh-issue: marker in its desc will remain (import only dedupes on marker presence).

**Next up:**
- Trigger a test: edit or comment on an open issue in DrewBeFree/trading-scanner-experimental (or manually `gh api ... repository-dispatch`), then check Leantime for the new/updated ticket under the correct project.
- In GitHub: confirm DrewBeFree/infra has a secret "DISPATCH_PAT" whose value is a PAT with repo read access (or the "Github All Repo" one).
- (If desired) cd /home/drew/GitHub/apps/trading-scanner-experimental && git add .github/workflows/trigger-task-sync.yml && git commit -m "ci: use canonical task-sync trigger (full repo in payload)" && git push
- Optional follow-up: hoist the per-issue getAllTickets out of the loop in the import heredoc (N full scans today).

## 2026-06-05 02:41 â€” AI Dashboard Activity and Settings views

**What we did:**
- Added Activity view: 30-day stacked token chart (full-width), summary cards (sessions/messages/API value), daily breakdown table with per-model color badges
- Added Settings view: editable form for display name, per-subscription monthly costs, API keys (OpenAI/xAI/Gemini with show/hide toggle), Ollama host, GCP project ID
- Added GET /api/config endpoint to app.py â€” returns current config.json
- Added POST /api/config endpoint â€” merges and saves updates (handles subscriptions list and api_keys dict separately to avoid clobbering unlisted fields)
- Extracted _send_json() helper in Handler to eliminate duplication
- Wired nav links (Activity, Settings) with switchView() JS; all three views fully functional
- Rewrote MANUAL.md to reflect current architecture (generate-stats.py, atlas deployment, all providers, new views)
- Deployed to atlas; service healthy

**Where we stopped:**
- All three dashboard views working at http://atlas:7474
- Settings saves to ~/services/ai-dashboard/config.json on atlas; Overview picks up changes on next Refresh

**Next up:**
- GCP credits editing in Settings (currently manual config.json edits only)
- Long-term SQLite history to extend beyond the 30-day session file window

## 2026-06-05 00:24 â€” Atlas backend gateway live for LDU

**What we did:**
- Built FastAPI backend (`backend/main.py`) with unified `/api/llm` endpoint and `/api/health`
- Implemented Gemini (gemini-2.5-flash) server-side; OpenAI, Claude, Grok stubbed
- Added `backend/requirements.txt`, `.env.example`, `start.sh` (auto-venv), `ldu-gateway.service` (systemd)
- Updated `app-config.js` to point gatewayUrl at Atlas (`10.0.0.145:8001`)
- Updated `app.js` hybrid mode to route all cloud providers through `callGateway()` â€” no API keys in browser
- Resolved merge conflict with app-factory branch, corrected Atlas IP, fixed port conflict (moved to 8001)
- Restored index.html (overwritten by app-factory branch), added app-config.js script tag
- Fixed Gemini model name (gemini-2.5-flash), fixed thinkingConfig placement in API payload
- Added Private Network Access CORS header for browser-to-private-IP requests
- Installed `ldu-gateway` as a persistent systemd service on Atlas (auto-starts on reboot)
- Set up SSH key auth on Atlas for GitHub, added `ldu-update` alias for one-command redeploy
- Bumped version to v0.4.0, updated MANUAL.md with architecture section

**Where we stopped:**
- Gateway live and confirmed working â€” Gemini turns hitting Atlas with 200 OK
- OpenAI, Claude, Grok return stub text â€” keys not yet added to Atlas .env

**Next up:**
- Add API keys for OpenAI, Claude, Grok to Atlas `backend/.env` and implement provider functions
- Consider serving frontend from Atlas instead of WSL start_server.py

## 2026-06-01 20:30 â€” Phase A App Factory wrap-up

**What we did:**
- Cleaned up Phase A E2E test scaffolding (TEST_BASE_BRANCH override, test-only alerts, transcript injection).
- Added lightweight success toast for GitHub blueprint push (feed was not visible in Verdict state).
- Merged feat/app-factory-phase-a into main and deleted the feature branch.
- Confirmed the reliable value is the client-side architecture blueprint push from Engineering Assembly; full remote factory (Action-generated PRs) deprioritized after testing showed no visible results.
- Noted ongoing WSL networking friction for browser access to local services (PocketBase, etc.).

**Where we stopped:**
- Phase A changes merged and cleaned. Blueprint push flow is solid.
- No generated app PRs from the Action after multiple attempts.
- Test code and feature branch removed.

**Next up:**
- Add real LLM provider API keys for live hybrid mode.
- Continue other priorities.

# Session Log

## 2026-05-30 16:41 â€” Fixed telemetry report persistence bug

**What we did:**
- Identified root cause: `loadHistorySession()` restored stats, but `handleMotionSelect()` called `resetState()` which cleared them
- Fixed by saving stats before `resetState()` and restoring them after (lines 2081-2091 in app.js)
- Verified fix with code simulation: stats now preserve through session load (turns: 15 â†’ 0 â†’ 15)
- Confirmed pre-populated test session has complete telemetry (15 turns, 1,774 tokens, detailed logs)
- Committed fix with detailed message explaining bug and solution

**Where we stopped:**
- Clarification needed: Previous session apparently planned to deploy to Atlas (PowerEdge server), but deployment method/scope was unclear
- Current state: Fix is committed to main, app running locally on http://localhost:8080/, awaiting deployment plan clarification

**Next up:**
- Check with Codex about Atlas deployment plan (Docker container? Persistent backend storage? Accessibility requirements?)
- Once plan is confirmed, set up appropriate deployment infrastructure (docker-compose, reverse proxy, etc.)

## 2026-05-30 - Track workspace cleanup notes

**What we did:**
- Tracked AI workspace cleanup and Atlas wiki deploy issue notes under `docs/`.
- Ignored local wiki `.claude` settings so machine-specific permissions do not stay as untracked noise.

**Where we stopped:**
- Changes are on branch `docs/track-workspace-notes`.

**Next up:**
- Open and merge the follow-up PR.
## 2026-05-30 - Update wiki docs for homelab split

**What we did:**
- Updated wiki docs for `/update-atlas` to point at the `homelab` repo dashboard path.
- Updated workflow conventions to list `infra/` and `homelab/` as separate top-level repos.
- Checked that old `infra/homelab-status-dashboard` references no longer appear in the edited docs.

**Where we stopped:**
- Changes are ready to commit on branch `fix/separate-homelab-repo`.
- Local wiki build was not run because WSL bash was blocked and the wiki venv is Linux-style.

**Next up:**
- Commit/push the wiki doc cleanup.
- Run wiki build/deploy from WSL or Atlas-capable environment later.
## 2026-05-30 - Move homelab status dashboard to homelab repo

**What we did:**
- Moved `homelab-status-dashboard/` out of `infra` and into the sibling `homelab` repo.
- Kept `infra` focused on workspace/repo/wiki tooling rather than homelab service assets.

**Where we stopped:**
- The folder removal is committed and pushed on `infra` branch `fix/separate-homelab-repo`.
- The dashboard folder is committed and pushed in `homelab` branch `feat-lead-gen-agent-v2`.

**Next up:**
- Close the session; later, remove the old ignored `infra\homelab` copy after handles are released.

## 2026-05-30 - Split homelab into sibling repo

**What we did:**
- Created a sibling `C:\Users\drewb\Documents\GitHub\homelab` copy of the nested homelab repo because Windows would not move the active Codex working directory.
- Removed `homelab` as a submodule from the `infra` repo by deleting `.gitmodules` and removing the gitlink from the index.
- Updated `repos.json` so clone scripts treat `homelab` as its own top-level sibling repo.
- Updated `STRUCTURE.md` to distinguish `infra` as workspace/wiki/clone tooling and `homelab` as Alienware + Atlas docs/maps/service plans.
- Added `/homelab/` to `infra/.gitignore` so the old nested folder can sit ignored until it is safe to delete after this session releases its file handle.

**Where we stopped:**
- `infra` is on pushed branch `fix/separate-homelab-repo` with the sibling-repo cleanup committed.
- `homelab` exists as a sibling repo and remains on branch `feat-lead-gen-agent-v2`.
- The old nested `infra/homelab` folder still exists physically because Windows reported it was in use.

**Next up:**
- Push `fix/separate-homelab-repo`.
- After closing this Codex/browser session, delete the old ignored `infra/homelab` folder if no process is using it.

## 2026-05-30 02:50 â€” camera rotation fix, v0.14.2

**What we did:**
- Diagnosed camera rotation breaking after centering: root cause was missing interpolated newX/newY/newZ values in animateCamera()
- Fixed camera.js to restore position interpolation during animation (lines 76-78)
- Added camera.lookAt() to keep camera aligned with shifting target
- Explicitly disable controls during animation, re-enable + sync spherical coords at end
- Added regression test in camera.test.js to verify interpolation
- Bumped version from v0.14.1 to v0.14.2 (patch for bug fix)
- Updated Command Center (index.html) and state.html to v0.14.2 Â· 2026-05-30
- Updated terminal scan line with new version
- Regenerated wiki catalog and pushed

**Where we stopped:**
- All version numbers updated, Command Center synced, wiki catalog pushed
- Ready for final commit

**Next up:**
- Commit version + Command Center changes to main
- Deploy wiki to atlas

---

## 2026-05-29 18:37 â€” UHaul Planner v0.14.1 test & fixes

**What we did:**
- Tested UHaul Load Planner v0.14.0 features from overnight session checklist
- Found 4 UX issues: items spawning inside truck, missing capacity % display, confusing weight warning, camera rotation disabled post-centering
- Fixed all 4 issues and committed to dev/overnight-improvements
- Merged branch to main, bumped version to v0.14.1
- Updated Command Center, state.html, and testing documentation

**Where we stopped:**
- Testing complete, all fixes merged to main, version bumped

**Next up:**
- No pending work

---

## 2026-05-29 17:28 â€” Game status badge with host cancel control

**What we did:**
- Added prominent status badge to signup page: "âœ“ Game On" (6+ signups), "â³ Pending Seat Count" (<6), or "âŒ Cancelled"
- Added "ðŸš« Cancel Game" button to host panel to toggle game cancellation state
- Added `is_cancelled` column to `poker_games` table in Supabase
- Fixed version numbering to v0.7.0 across all files (signup page, host panel, Command Center, state.html)
- Created CLAUDE.md with deployment checklist to prevent missed version/footer updates
- Reserved v1.0 for after first full game playtest with user approval

**Where we stopped:**
- Live on main. v0.7.0 deployed.

**Next up:**
- Play through first complete game and approve for v1.0 release

---

## 2026-05-29 (overnight session 2) â€” Ollama monitoring + lead gen agent plan

**What we did:**

### Ollama Monitoring Stack (Complete, Production-Ready)
- Created comprehensive monitoring setup guide: `ollama-monitoring-setup.md` (5 approaches analyzed)
- Built custom Prometheus exporter (`ollama-exporter/exporter.py`) collecting model metrics
- Created complete Docker Compose stack: Ollama + Prometheus + Grafana + Node Exporter
- Pre-configured Grafana dashboard "Ollama Overview" (auto-loads on startup)
- Included pre-built alerts, config templates, standalone exporter option
- Comprehensive README with quick-start, troubleshooting, metrics reference

### Facebook/Monday.com Lead Gen Agent (Implementation Plan)
- Created detailed 12-16 hour implementation plan: `facebook-monday-lead-gen-agent.md`
- 4 phases documented: POC (4-6h), Testing (2-3h), Automation (2-4h), Scaling (4-6h)
- Tech stack: Playwright + Claude API + SQLite + homelab cron
- 4 detailed implementation tasks with code sketches (scraper, classifier, state mgmt, agent loop)
- 3 deployment options analyzed (homelab cron recommended, cost-free)
- Risk mitigation: bot detection, privacy, quality assurance
- Success metrics and future enhancements outlined

**Where we stopped:**
- Ollama monitoring: Production-ready, can deploy immediately (`cd ollama-exporter && docker-compose up -d`)
- Lead gen agent: Implementation plan complete, ready for Phase 1 execution

**Next up:**
- Deploy Ollama stack to homelab
- Clarify 6 refinement questions on lead gen agent, start Phase 1 POC
- Monitor Ollama metrics in Grafana, tune dashboard

## 2026-05-29 03:50 â€” autonomous overnight UHaul improvements setup

**What we did:**
- Set up autonomous work permissions: .claude/settings.json in project root configured to allow Read/Write/Edit/Bash and safe git operations (blocks merges to main, force pushes)
- Created reusable /autonomous-work skill for future autonomous sessions on any project
- Created dev/overnight-improvements branch for accumulated UHaul improvements
- Implemented PWA install banner: iOS Safari users see share-to-home-screen prompt on first visit, dismissible via localStorage
- Recovered and corrected SESSION_LOG.md after accidental overwrite (preserved full history)

**Where we stopped:**
- PWA banner committed and tested; branch pushed to origin
- Permissions configured and tracked in git (will auto-load next session)
- Ready for next session to continue: keyboard shortcuts, modal improvements, performance optimizations, then merge to main as v0.14.0

**Next up:**
- Add keyboard shortcuts (? for help, Ctrl+N for new item, etc.)
- Enhance ModalAddEdit with better input hints and validation feedback
- Optimize Sidebar's uniqueSqFt calculation
- Polish truck recommendation algorithm
- Test, merge, and bump version to v0.14.0

## 2026-05-28 23:12 â€” CRLF line-ending normalization cleanup

**What we did:**
- Ran logoff on llm-debate-union; discovered 8 files had CRLF â†’ LF line-ending drift (.gitignore, CONTEXT.md, SESSION_LOG.md, app.js, index.html, start_server.py, style.css, sw.js)
- Confirmed via `git diff -w` that no functional code was changed â€” pure whitespace normalization

**Where we stopped:**
- No open items; pending commit of the line-ending cleanup

**Next up:**
- Commit the CRLF cleanup and push to main
- Optional: add `.gitattributes` with `* text=auto eol=lf` to prevent recurrence

## 2026-05-28 â€” daily-planner: Ideas, voice dictation, task categories

**What we did:**
- Added Ideas tab: full CRUD (add, delete, timestamp display), Supabase-backed with demo mode support
- Added voice dictation via Web Speech API â€” mic button on task and idea inputs, toggles `.recording` state
- Added task categories with colored badge rendering (Personal, Urgent, Work); category stored in Supabase `tasks` table

**Where we stopped:**
- All features committed and pushed (a4f2af1)

**Next up:**
- Trips tab RLS fix (trip_lists INSERT/UPDATE policies) still pending user confirmation in Supabase

---

## 2026-05-28 04:06 â€” monitoring stack live, all exporters up

**What we did:**
- Deployed Prometheus + Grafana monitoring stack to Atlas via scp + docker compose
- Fixed port conflicts: cAdvisor remapped to 8085 (8080 taken by Portainer), Grafana to 3001 (3000 taken by open-webui)
- Fixed Grafana datasource UID mismatch: dashboard JSONs referenced uid "prometheus" but Grafana assigned "PBFA97CFB590B2093" â€” patched dashboards and restarted
- Fixed Prometheus scrape targets: all exporters used localhost (unreachable from inside container) â€” changed to Docker service names (node-exporter:9100, smartctl-exporter:9633, cadvisor:8080, ollama-exporter:9642)
- All 6 monitoring containers healthy: Prometheus, Grafana, node-exporter, smartctl-exporter, cAdvisor, ollama-exporter
- All 4 exporters confirmed up=1 in Prometheus; dashboards populating with live data
- Saved all fixes back to homelab/docs/528/ and pushed to GitHub

**Where we stopped:**
- Stack live at http://100.71.165.80:3001 â€” both dashboards loading with real data
- Ephemeral volumes (data lost on container restart) â€” persistent volume migration pending

**Next up:**
- Convert to persistent Docker volumes to retain metric history across restarts
- Change Grafana admin password from default (atlas_admin)
- Watch SMART dashboard for sdh/sdi error trends on the WD Reds
- Future: email/Slack alerts, GPU metrics (K80), Plex/UPS stats

## 2026-05-28 03:24 â€” monitoring stack deployment guide for Atlas

**What we did:**
- Designed and built a complete Prometheus + Grafana monitoring stack for Atlas
- Created homelab/docs/528/ with 10 ready-to-deploy config files: docker-compose.yml, prometheus.yml, prometheus-scrape.yml, alert.rules.yml, grafana-datasource.yml, dashboards.yml, atlas-overview.json, atlas-storage.json, ollama-exporter.js
- Built 2 pre-built Grafana dashboards: Atlas Overview (CPU, RAM, load, Docker, Ollama) and Storage & SMART Health (SMART pass/fail, disk temps, UDMA CRC errors, I/O)
- Stack includes 6 exporters: node-exporter, cAdvisor, process-exporter, SMART disk health exporter (privileged), Ollama custom Node.js exporter
- Context: Atlas WD Reds showing concerning SMART data (sdh UDMA CRC errors, sdi reallocated sectors) â€” dashboards surface these in real-time
- Created deployment docs: QUICK_SUMMARY.md, COPY_PASTE_DEPLOY.md, MONITORING_DEPLOYMENT_GUIDE.md, DASHBOARD_PREVIEW.md, 00_START_HERE.txt
- Committed and pushed to homelab repo; infra submodule pointer updated

**Where we stopped:**
- All 10 config files and docs committed in homelab/docs/528/
- Stack not yet deployed on Atlas â€” user runs COPY_PASTE_DEPLOY.md steps (15â€“20 min)
- Ephemeral volumes for initial deploy; persistent volume migration is next session

**Next up:**
- SSH into Atlas, follow COPY_PASTE_DEPLOY.md to stand up the stack
- Verify both dashboards load at http://[tailscale-ip]:3000
- Next session: convert to persistent Docker volumes, change Grafana password
- Future: email/Slack alerts when thresholds breach, GPU metrics (K80), Plex/UPS stats

## 2026-05-26 12:27 â€” repo sync and uhaul delete button

**What we did:**
- Cleaned up CRLF/LF line-ending noise in golf, poker, daily-planner (git restore, no real changes)
- Committed and pushed answering-agent fix: removed erroneous "Rim Jobs" from A Couple Two Trees services prompt
- Merged uhaul-load-planner feature/delete-button-edit-modal â†’ main and pushed (delete button in edit modal, v0.13.1)
- Confirmed Command Center and state.html already at v0.13.1 Â· 2026-05-26 (version bump was in the feature branch)
- Diagnosed 3D camera angle concern as pre-existing change (42c02e4) â€” not caused by merge; confirmed working on phone

**Where we stopped:**
- All repos clean and in sync with origin

**Next up:**
- No pending work

## 2026-05-26 12:01 â€” logoff only, no session work

**What we did:**
- No development work this session â€” ran /logoff immediately after session start
- Identified leftover uncommitted/unpushed state across repos from prior sessions

**Where we stopped:**
- Unpushed commits (ahead of origin): golf, poker, daily-planner, uhaul-load-planner (feature/delete-button-edit-modal)
- Uncommitted local changes: answering-agent (clients/a-couple-two-trees/prompt.txt)

**Next up:**
- Review and push pending changes in golf, poker, daily-planner
- Decide on uhaul-load-planner feature branch (merge or continue)
- Commit or discard answering-agent prompt.txt change

## 2026-05-26 09:16 â€” fix atlas wiki conflict after deploy

**What we did:**
- Fixed atlas wiki conflict: stashed local M wiki/docs/index.md on atlas, git pull succeeded
- Restored 18 project pages (git checkout -- wiki/docs/projects/) after erroneous gen_catalog.py run had zeroed them out
- Rebuilt wiki on atlas (gen_catalog.py --timestamp-only + mkdocs build) â€” http://atlas/wiki/ confirmed working

**Where we stopped:**
- Atlas wiki fully rebuilt; all 18 project pages restored and live

**Next up:**
- No pending work

## 2026-05-26 00:40 â€” 3D feedback fixes + wiki sync, v0.13.1

**What we did:**
- Identified post-v0.13.0 commits not captured in previous session log: PR #47 (wiki sync) and PR #48 (3D feedback fixes)
- PR #47: added wiki sync GitHub Action, docs/Home.md landing page for GitHub Wiki
- PR #48: 3D visual fixes â€” cab clipping into attic floor, troika text rendering crash, z-fighting on wheel wells/decals/grid, wheel offset corrections for all trucks, grid/camera/zoom polish; double-click to edit on 3D items added; MANUAL.md + README updated
- Bumped version to v0.13.1 Â· 2026-05-26 in Command Center card-meta, terminal scan line, and state.html

**Where we stopped:**
- Command Center and state.html updated to v0.13.1; untracked agent artifacts (.agentrules, tests/, json files) left uncommitted

**Next up:**
- Commit Command Center update and push
- Continue 3D roadmap (weight distribution view, stacking UI refinement)
- Phase 2 features from GitHub issues backlog

## 2026-05-25 11:41 â€” logoff: 3D scene launch, bump to v0.13.0

**What we did:**
- Captured 14 unlogged commits since v0.11.2
- Full Svelte 5 migration: 2D canvas and 3D scene both ported to Svelte components
- Implemented Threlte (Three.js/Svelte) 3D scene: truck model, item boxes, floating labels, orbit camera
- 3D drag-and-drop via raycasting plane, Svelte 5 prop-based pointer events
- 3D physical stacking: item list order determines vertical position
- CI: GitHub Actions workflow for Vite build + GitHub Pages deployment
- Layout UX: sidebar collapses on mobile, empty new layouts prompt truck selection
- Truck size persisted per layout and restored on load
- Fixed layout name overwriting, race conditions on creation, hardcoded truck dims, empty layouts loading as defaults
- Bumped to v0.13.0 Â· 2026-05-25 in Command Center card-meta, terminal scan line, and state.html
- Rewrote MANUAL.md to document Svelte + Threlte tech stack and 3D scene controls

**Where we stopped:**
- All clean: documentation, Command Center, and state.html at v0.13.0

**Next up:**
- Continue 3D roadmap (weight distribution view, stacking UI refinement)
- Phase 2 features from GitHub issues backlog

## 2026-05-25 09:52 â€” diagnose trips RLS write permission bugs

**What we did:**
- Investigated "archive list doesn't persist" and "create new list does nothing" in Trips tab
- Root cause: `trip_lists` table has RLS enabled but anon role lacks INSERT and UPDATE policies
- Same pattern as v0.9.3/v0.9.5 fixes (tasks, trip_items got write policies; trip_lists was missed)
- Provided SQL to add anon insert + update policies on `trip_lists` â€” no code changes needed

**Where we stopped:**
- Fix identified, SQL provided to user; not yet confirmed applied in Supabase

**Next up:**
- User runs the two-policy SQL in Supabase SQL editor to unblock trips create/archive

---

## 2026-05-24 22:36 â€” pushed vite migration, cleaned up branch

**What we did:**
- Deleted stale feat/vite-migration branch (local and confirmed remote didn't exist)
- Pushed 3 unpushed commits to origin/main: configure svelte plugin for vite, complete phase 1 features and fixes, add testing and 3d svelte libraries
- Bumped version to v0.11.2 in Command Center card, state.html, and terminal scan line
- Updated MANUAL.md to document phase 1 features (furniture presets, door fit check, weight/payload indicator) and Vite build instructions

**Where we stopped:**
- All clean: working tree empty, origin/main up to date at v0.11.2

**Next up:**
- Continue 3D roadmap (rendering layer, stacking logic)
- Phase 2 features from GitHub issues backlog

## 2026-05-24 20:40 â€” Vite migration merged, version bumped

**What we did:**
- Reviewed `feat/vite-migration` branch (1 commit ahead of main â€” Issue #31: monolithic index.html â†’ Vite ES modules)
- Merged `feat/vite-migration` into `main` via fast-forward; pushed to origin
- Bumped version to v0.11.1 (patch: catches up missed v0.11.0 Command Center update + Vite refactor)
- Updated Command Center card-meta, terminal scan line, and state.html to v0.11.1 Â· 2026-05-24

**Where we stopped:**
- Version files updated; final commit + push pending (logoff step 7)

**Next up:**
- Continue 3D roadmap (rendering layer, stacking logic)
- Review MANUAL.md for Vite migration changes

## 2026-05-24 20:07 â€” confirm_slot, booking fallback, dashboard UI

**What we did:**
- Diagnosed voicemail not appearing: calendar booking failure caused early return with no draft; fixed to always continue to Claude and draft SMS even when booking fails (status â†’ escalated)
- Added POST /retell/confirm-slot custom function â€” agent calls it mid-call when caller agrees to a slot, stores structured slot (start/end/tech_id/label) server-side by call_id; post-call webhook prefers this over text analysis field
- Fixed availability offering: when no preferred day given, now spreads one slot per calendar day instead of filling all 3 from the same day
- Added transcript accordion (collapsed by default) with pill label on main dashboard modal; structured summary always visible above it
- Matched all-leads expanded row to main modal: structured summary always visible, Transcript pill accordion below
- Fixed mobile header layout on both pages; transcript key-value grid stacks vertically on narrow screens
- Cleaned up Retell global prompt â€” removed Scheduling section (workflow handles it), removed duplicate closing line
- Updated MANUAL.md to reflect confirm_slot pipeline, workflow agent setup, custom functions, slot logic

**Where we stopped:**
- All changes merged and deployed on Atlas (v0.5.2)
- confirm_slot registered in Retell workflow but not yet end-to-end tested on a real call

**Next up:**
- Test a real call end-to-end: slot offered â†’ caller agrees â†’ confirm_slot fires â†’ calendar booked
- A2P 10DLC carrier approval (outbound SMS still blocked)
- client_id multi-tenancy

## 2026-05-24 13:13 â€” uhaul 3D model + multi-truck features

**What we did:**
- Merged feat/3d-data-model branch (5 Codex commits) into main
- 3D-native data model foundation: migrateItem() backfills hIn, weightLbs, fragility, z, rotation on all items (load, default, new)
- Basic multi-truck support in 2D view
- Improved layout management UX
- Polish pass on multi-truck support before handoff
- Service worker: removed empty no-op fetch handler
- Bumped app to v0.10.0; updated Command Center card, terminal scan line, and state.html

**Where we stopped:**
- Branch merged to main, version bumped, housekeeping committed
- No open items in this feature set

**Next up:**
- Continue 3D roadmap (rendering layer, stacking logic)
- Multi-truck UX polish as needed

## 2026-05-24 12:42 â€” calendar booking fix + booked pill UI

**What we did:**
- Fixed 400 Bad Request from Google Calendar freeBusy/event insert: naive confirmed-slot datetimes now localized to BUSINESS_TZ before API calls
- Added Booked pill to dashboard cards (index.html + all.html): glowing green pill with appointment tooltip when confirmed_slot is set
- Merged fix/confirmed-slot-calendar-booking to main; auto-deploy landed on Atlas at v0.5.1
- Verified end-to-end: fake Retell webhook with open slot â†’ freeBusy check passes â†’ Calendar event created â†’ confirmed_slot persisted â†’ lead drafted
- Updated MANUAL.md: noted Booked pill, removed resolved pending item

**Where we stopped:**
- All changes merged, deployed, and verified on Atlas (v0.5.1)
- No uncommitted changes

**Next up:**
- A2P 10DLC carrier approval (outbound SMS still blocked)
- client_id multi-tenancy (orchestrator hardcoded to a-couple-two-trees)
- Push Codex commits (user has pending work)

## 2026-05-24 07:35 â€” Fix: Retell call_analyzed gate (verified live)

**What we did:**
- Fixed empty-lead bug: /retell/post-call now only processes the call_analyzed event (call_started/call_ended lack transcript + custom_analysis_data, and dedup was dropping the analyzed event) â€” v0.5.1, deployed to atlas
- Verified a live VM call end to end: lead captured name "Johnny", intent new_job, confirmed_slot "Tuesday June 2 at 11 AM", draft SMS pinned to that time
- Confirmed Supabase confirmed_slot column exists; Retell get_availability function + confirmed_slot analysis field are registered and firing

**Where we stopped:**
- Full pipeline verified on the live VM: live calendar offer â†’ caller agrees â†’ call_analyzed â†’ captured â†’ draft pinned + saved to Supabase
- Old empty lead 98de750d (from the pre-fix call) can be trashed in the dashboard

**Next up:**
- Revisit multi-tenant calendar auth (issue #24) when adding more technicians/clients
- Optional cleanup: root kb.yaml is unused on the VM (.env points to clients/ KB), so the repo's pending root-kb.yaml deletion is safe to commit

## 2026-05-24 07:03 â€” Live calendar availability + confirmed slot

**What we did:**
- Added POST /retell/get-availability so the Retell agent can pull real open slots mid-call (offer-only); returns spoken phrase + structured slots
- Wired real Google Calendar free/busy into compute_candidate_slots() (was mocked): honors business hours, buffer, lead time, busy blocks in America/New_York
- Fixed service-account creds to request calendar.readonly scope; fixed drew's google_cal_id typo (drew.befree â†’ drewbefree)
- Added OAuth fallback to calendar creds (service account if present, else calendar_token.json) â€” single-owner runs on OAuth, SA deferred to multi-tenant
- Verified live against the real calendar end-to-end on atlas (v0.5.0): VM reflects real busy times (Monday OOO/league correctly skipped)
- Removed placeholder tech billy from prefer_tech_order (fake calendar would mask real conflicts)
- Wired confirmed_slot: /retell/post-call reads it, Claude pins the draft SMS to the agreed time, persisted to leads.confirmed_slot (guarded write)
- Deployed to atlas; copied calendar_token.json to the VM, repointed VM .env KB_PATH to clients/ KB
- Filed GitHub issue #24 (multi-tenant calendar auth) and added it to the Answering Agent project board

**Where we stopped:**
- Calendar availability live on the VM via OAuth; confirmed_slot code deployed (v0.5.0)
- Pending manual steps: run `alter table leads add column confirmed_slot text;` in Supabase; register Retell custom function get_availability + post-call analysis field confirmed_slot

**Next up:**
- Register the Retell get_availability custom function + confirmed_slot analysis field so offer â†’ capture â†’ draft flows end to end
- Add the Supabase confirmed_slot column
- Revisit multi-tenant calendar auth (issue #24) when adding more technicians/clients
- Optional: root kb.yaml is now unused on the VM, so the repo's pending root-kb.yaml deletion is safe to commit

## 2026-05-24 05:25 â€” U-Haul product roadmap + GitHub backlog

**What we did:**
- Wrote docs/PRODUCT_ROADMAP.md â€” U-Haul acquisition pitch + phased roadmap (3D-native data model, 2D top-down as first render mode) + Appendix A with web-verified truck specs (cargo van â†’ 26')
- Wrote docs/TASKS.md â€” 30-issue breakdown across 5 milestones
- Created 10 labels, 5 milestones, 30 GitHub issues (#1â€“30 aligned to TASKS.md)
- Created GitHub Projects board #5 "U-Haul Load Planner Roadmap" with all 30 issues
- Committed docs on feat/product-roadmap-tasks, merged to main (ff), pushed, deleted branch
- Resolved gh auth (missing project scope); user regenerated a minimal-scope PAT after a token leak + device-flow rate limits

**Where we stopped:**
- All complete on main; board live with 30 items; auth locked to project/read:org/repo/workflow
- Pre-existing uncommitted WIP (CNAME, README, index.html, manifest.json, sw.js) left untouched

**Next up:**
- Issue #1 â€” refactor to 3D-native data model (foundation)
- Research issues #27â€“30 (trailer/U-Box specs, furniture preset data, supplyâ†’SKU mapping, U-Haul app architecture)

## 2026-05-24 03:56 â€” Dashboard UI polish + dark theme

**What we did:**
- Formatted transcript in modal: structured summary grid + styled Agent/Caller conversation turns
- Card snippets now show extracted data (service Â· urgency Â· address) instead of raw transcript
- Reverted to dark slate theme (#1a2236 background) on both index.html and all.html
- Replaced Remove button with SVG trash icon positioned in card footer
- Added confirmation modal before removing any lead (Cancel / Remove)
- Applied same dark theme + confirm modal to all.html
- Bumped app version to 0.4.0

**Where we stopped:**
- Dashboard polished and deployed; full Retell pipeline still live
- A2P 10DLC approval still pending
- Google Calendar slots still mocked

**Next up:**
- Wire real Google Calendar free/busy into compute_candidate_slots()
- client_id multi-tenancy (orchestrator hardcoded to a-couple-two-trees)
- Connect ElevenLabs to Retell for Grandma Rachel voice

## 2026-05-24 03:27 â€” Retell AI integration + client KB structure

**What we did:**
- Integrated Retell AI as the live voice agent (replaces Twilio passive voicemail)
- Added POST /retell/post-call webhook endpoint â€” receives Retell's post-call payload, short-circuits on out-of-area or no-appointment calls, hands off to orchestrator
- Added call_id dedup to prevent double processing when Retell fires multiple webhook events
- Built generate_prompt.py â€” generates Retell global prompt from kb.yaml (knowledge only, no collection logic)
- Reorganized KB into clients/a-couple-two-trees/ folder structure for multi-client support
- Generated ElevenLabs Grandma Rachel voicemail greeting (old-lady-vm2.mp3), served at api.kybernet.tech
- Bumped app version to 0.3.0
- Closed GitHub issues #11, #14, #15, #16, #19, #20, #21
- Rewrote MANUAL.md to reflect Retell pipeline

**Where we stopped:**
- Full pipeline working end-to-end: Twilio â†’ Retell AI conversation â†’ webhook â†’ Claude â†’ Supabase â†’ dashboard
- A2P 10DLC approval still pending on Twilio
- Google Calendar slots still mocked

**Next up:**
- Wire real Google Calendar free/busy into compute_candidate_slots()
- client_id multi-tenancy (orchestrator hardcoded to a-couple-two-trees)
- Connect ElevenLabs to Retell for Grandma Rachel voice in the agent

## 2026-05-23 20:17 â€” SMS compliance + wiki pipeline update + logoff automation

**What we did:**
- Added SMS opt-in checkbox and full consent disclosure to kybernet-tech contact form
- Added validation: phone number requires SMS consent checkbox before submit
- Pushed kybernet-tech (A2P 10DLC compliance gap closed)
- Updated wiki agents.md â€” answering agent section rewritten for Twilio pipeline
- Discovered MANUAL.md in each repo is the source gen_catalog.py pulls into wiki project pages
- Rewrote MANUAL.md in answering-agent repo to reflect current Twilio pipeline
- Added git-revision-date-localized plugin to mkdocs.yml (last-updated timestamp on every wiki page)
- Installed plugin on atlas venv, added to wiki requirements.txt
- Deployed wiki successfully â€” answering-agent page now current
- Added step 8 (update MANUAL.md) and step 9 (deploy wiki) to /logoff skill
- Updated CLAUDE.md via claude-config with same steps, pushed to claude-config repo

**Where we stopped:**
- All repos committed and pushed
- Wiki live and current at http://atlas/wiki/
- A2P 10DLC carrier approval still pending on Twilio

**Next up:**
- Once A2P approved, test outbound SMS end-to-end with a real number
- Stop/disable answering-poller on atlas (gmail poller, now deprecated)
- Wire real Google Calendar free/busy into compute_candidate_slots()

## 2026-05-23 19:02 â€” Twilio pipeline + dashboard + auto-deploy

**What we did:**
- Replaced Gmail/Google Voice ingestion with Twilio end-to-end (inbound voice, recording, transcription)
- Built /twilio/voice, /twilio/recording, /twilio/transcription, /send endpoints in app.py
- Fixed caller number: Twilio includes From in transcription callback â€” no API lookup needed
- Added caller_name extraction from Claude agent output, written back to Supabase
- Redesigned dashboard to 4-column status board (New/Drafted/Sent/Escalated), each showing 3 most recent cards
- Added modal on card click with full voicemail, draft reply, slots, and action buttons
- Added Remove button on all leads (index.html and all.html)
- Added CORS middleware (answer.kybernet.tech â†’ api.kybernet.tech)
- Set up GitHub Actions auto-deploy: push to main triggers /webhook/deploy â†’ git pull + systemctl restart
- Added STARTED_AT and updated /health endpoint (version + started_at)
- Added "last updated" deploy-info header to index.html and all.html (fetches /health on load)

**Where we stopped:**
- Last updated indicator committed and pushed (bdc6aa1)
- A2P 10DLC approval still pending on Twilio â€” outbound SMS to real customers blocked until approved
- Gmail poller (answering-poller systemd service) should be stopped/disabled on atlas

**Next up:**
- Verify auto-deploy fires on next push
- Stop/disable answering-poller on atlas: systemctl --user stop answering-poller && systemctl --user disable answering-poller
- Add Cloudflare CNAME: answer â†’ drewbefree.github.io (DNS only) if not already done
- Once A2P approved, test outbound SMS to a real customer number

## 2026-05-22 21:50 â€” Cloudflare tunnel + Twilio outbound SMS

**What we did:**
- Installed cloudflared on atlas, created Tunnel for api.kybernet.tech (issue #9 âœ“)
- Added /twilio/voice and /twilio/recording endpoints for inbound calls (issue #10)
- Added /send endpoint for outbound SMS via Twilio (issue #11 âœ“)
- Updated dashboard UI: Send button now calls /send instead of copying to clipboard
- Served static dashboard from FastAPI at api.kybernet.tech
- Tested Gmail poller: working end-to-end (voicemail â†’ Claude draft â†’ Supabase)
- Confirmed Twilio credentials in .env, basic webhook structure in place

**Where we stopped:**
- Issue #11 (outbound SMS) complete and deployed
- Issue #10 (Twilio inbound) closed/backlogged â€” transcription config too complex
- Gmail poller confirmed working as primary ingestion
- Dashboard live at https://api.kybernet.tech
- User wants unified Twilio number with transcription next

**Next up:**
- Issue #10 revisited: simplify Twilio inbound transcription (fetch via API instead of webhook)
- Issue #2: wire Google Calendar free/busy into slot computation

## 2026-05-22 19:05 â€” kybernet-tech privacy/terms pages + footer fix

**What we did:**
- Created privacy.html and terms.html for Twilio A2P campaign registration
- Both pages match the site's design (same fonts, colors, nav, footer)
- Privacy policy covers SMS opt-in/out, data collection, sharing, and retention
- Terms covers SMS messaging terms, scheduling links, liability, and governing law
- Added Privacy Policy and Terms of Service links to the footer of index.html
- Fixed root cause bug: global `nav { position: fixed }` CSS was pulling the footer `<nav>` out of the footer and rendering it at the top of the page â€” fixed by changing footer nav to a `<div>`
- Fixed secondary CSS bug: `flex-wrap: gap` was invalid, changed to `flex-wrap: wrap; gap: 16px`
- All changes committed and pushed to main

**Where we stopped:**
- Live site deployed successfully (GitHub Pages build confirmed via gh CLI)
- CDN cache propagation may still be in progress for some users

**Next up:**
- Verify footer links are visible on live site after CDN propagates
- Twilio A2P submission is already in â€” await carrier approval

## 2026-05-22 02:40 â€” Add Agents & Skills wiki section

**What we did:**
- Created `wiki/docs/agents-and-skills/` with three pages: index.md, agents.md, skills.md
- index.md: differentiator table (agents vs skills) + quick reference for all agents and skills
- agents.md: detailed entries for Bob, Answering Agent, Recap Agents, Interactive Setup â€” pipelines, design choices, project links
- skills.md: detailed entries for /log-session, /logoff, /update-atlas â€” step-by-step breakdowns and when-to-use
- Added "Agents & Skills" section to mkdocs.yml nav and wiki home page
- Deployed via ./wiki/deploy.sh; built in 1.02s

**Where we stopped:**
- Wiki live at http://atlas/wiki/ with new Agents & Skills section; no open items

**Next up:**
- Make all URLs clickable in wiki
- Upgrade wiki UI

## 2026-05-22 02:32 â€” Bob session log backfill

**What we did:**
- Noticed bob SESSION_LOG.md hadn't been updated after devâ†’main merge and MANUAL.md addition
- Backfilled bob/SESSION_LOG.md with the 2026-05-22 01:59 entry covering those changes
- Pushed bob repo to origin/main

**Where we stopped:**
- Bob fully deployed on Atlas; repo up to date on main; session logs accurate

**Next up:**
- Consider conversation history / multi-turn context in bot.py
- Optionally re-enable Alienware OpenClaw for non-Slack use cases

## 2026-05-22 02:29 â€” Alienware specs added to wiki machines page

**What we did:**
- Updated `wiki/docs/infrastructure/machines.md` with detailed Alienware hardware specs from Speccy report
- Added CPU (i9-14900F, 24c/32t), RAM (32 GB DDR5-5600), GPU (RTX 4070 Ti SUPER 16 GB), display (5120Ã—1440 Odyssey G95C), storage, networking, peripherals, and services tables
- Committed to feat branch, merged to main, deployed via `./wiki/deploy.sh`
- Wiki rebuilt on atlas in 0.58s

**Where we stopped:**
- Wiki live at http://atlas/wiki/ with updated machines page; no open items

**Next up:**
- Make all URLs clickable in wiki
- Upgrade wiki UI

## 2026-05-21 20:46 â€” Atlas OpenClaw to custom Bob Slack bot

**What we did:**
- Diagnosed duplicate Ollama runtimes on Atlas (Docker + systemd conflict); killed stuck runner with `docker restart ollama`
- Confirmed local llama3.2:3b and 1b both too slow for OpenClaw's 6800-token system prompt on CPU
- Pulled llama3.2:1b to Atlas Docker Ollama
- Built lightweight Python Slack bot (bob) using Slack Bolt + Ollama /api/chat directly â€” tiny system prompt, fast responses
- Deployed as `bob.service` systemd user service on Atlas
- Diagnosed competing socket mode conflict: Alienware's OpenClaw (Windows scheduled task, pid 18004) was intercepting all Slack events
- Stopped Alienware OpenClaw (gateway stop + taskkill)
- Fixed `app_mention` event handler so @mentions in channels work alongside DMs
- Added dynamic date injection to system prompt to fix hallucinated dates
- Created `github.com/DrewBeFree/bob` repo with bot.py, requirements.txt, bob.service

**Where we stopped:**
- Bob is live on Atlas, responding to DMs and @mentions using llama3.2:1b
- Alienware OpenClaw disabled (service stopped, process killed)
- Bob repo exists on dev branch â€” not yet merged to main

**Next up:**
- Merge bob dev â†’ main
- Consider conversation history / multi-turn context in bot.py
- Optionally re-enable Alienware OpenClaw for other use cases (non-Slack)

## 2026-05-20 22:29 â€” Twilio path C backlog + Slack notification

**What we did:**
- Added Slack notification to orchestrator (fires after draft created, uses Bob webhook)
- Deployed notification to atlas via rsync + systemd restart
- Decided to replace Google Voice + Gmail poller with Twilio end-to-end (Path C)
- Opened GitHub Issues #9 (Cloudflare Tunnel), #10 (Twilio inbound TwiML), #11 (Twilio outbound click-to-send), all assigned to 0.2.0 milestone
- User signed up for Twilio, has live credentials (SID + Auth Token), chose a Twilio number over porting GV

**Where we stopped:**
- Issue #1 (Slack notifications) shipped
- Twilio credentials in hand, no number purchased yet
- Issues #9â€“11 written and ready for next session

**Next up:**
- #9: Install cloudflared on atlas, create tunnel for api.kybernet.tech
- #10: Add /twilio/voice and /twilio/recording endpoints to app.py
- #11: Add /send endpoint + update UI Send button to call it
- User to buy a Twilio number before next session

## 2026-05-20 20:42 â€” answering-agent ingestion pipeline + deploy

**What we did:**
- Wrote gmail_poller.py: polls Gmail every 60s for GV voicemail emails, parses caller number/name and transcript, calls process_voicemail() directly
- Fixed orchestrator validate_agent_output: handle None draft_sms gracefully
- Fixed process_email: mark_read in finally block so it always fires on error
- Updated Gmail query to in:anywhere (GV emails were landing in Trash due to a filter)
- Fixed caller name parsing: handles "New voicemail from Bob Smith" format (contact name) in addition to phone number format
- Deployed answering-poller as user systemd service on atlas (100.71.165.80) with linger enabled â€” always-on
- Moved ui/ to docs/ for GitHub Pages; added CNAME for answer.kybernet.tech
- Enabled GitHub Pages on private repo (GitHub Pro); UI is live at answer.kybernet.tech
- Opened GitHub Issues #1â€“7 with semantic version milestones (0.2.0, 0.3.0, 1.0.0)
- Added Slack notification (Bob webhook) when a draft is ready â€” fires after draft written to Supabase
- Tested full end-to-end: real voicemail from friend â†’ Gmail â†’ atlas poller â†’ Claude â†’ Supabase â†’ UI â†’ Slack notification

**Where we stopped:**
- Issue #1 (Slack notifications) complete and deployed
- Issue #2 (Google Calendar real free/busy) is next in 0.2.0 milestone
- Atlas deploy is still rsync-based (Issue #3 auto-deploy not done yet)

**Next up:**
- #2: Wire real Google Calendar free/busy into compute_candidate_slots()
- #3: Auto-deploy on atlas (git clone + webhook or cron pull)
- #4: 72h no-response escalation cron

## 2026-05-20 05:13 â€” Centralize Claude Code config in claude-config repo

**What we did:**
- Fixed Mac statusline rendering ANSI codes as literal text (switched to bash + `$'...'` syntax)
- Added 5h/7d rate limit usage to statusline via `rate_limits.*.used_percentage`
- Audited Claude config across Mac, Alienware Windows, Alienware WSL, and atlas â€” only Alienware Windows and atlas had full setups
- Created `claude-config` private GitHub repo as single source of truth: shared CLAUDE.md, statusline, skills (logoff, log-session, update-atlas), commands (kybernet-prep, recap-agents), per-machine settings under machines/{mac,alienware-windows,alienware-wsl,atlas}
- Deployed via setup.sh (Mac/WSL/atlas) and setup.ps1 (Windows) â€” all four use symlinks (Developer Mode on Windows)
- Added SessionStart hook to all four machine configs to auto-pull on session start

**Where we stopped:**
- All four environments running off the repo, auto-pulling on startup
- No open items

**Next up:**
- No pending work

## 2026-05-20 01:19 â€” Fix atlas dashboard deploy + session accordion

**What we did:**
- Diagnosed /update-atlas failure: deploy.sh was pointing to /opt/homelab-status-dashboard which wasn't a git repo; infra repo lives at ~/infra on atlas
- Fixed deploy.sh to git pull from ~/infra, then rsync files to /opt/homelab-status-dashboard (where nginx serves from)
- Diagnosed session accordion not showing older entries: browser had cached old data.js which returned `fallback` (single session) instead of `previous` (array)
- Traced the root cause: nginx config was never actually updated (sed command didn't save), so /opt was still being served
- Restored config.js to /opt after rsync wiped it; added explicit cp to deploy.sh so config.js is always preserved
- Committed and pushed all deploy.sh fixes to infra main

**Where we stopped:**
- Dashboard accordion now working; deploy pipeline fully functional
- deploy.sh: git pull â†’ rsync â†’ cp config.js

**Next up:**
- Verify /update-atlas end-to-end in next session
- Consider using sudo to point nginx root directly at ~/infra/homelab-status-dashboard to eliminate the rsync step

---

## 2026-05-20 00:43 â€” WSL statusLine fix + log-session skill

**What we did:**
- Diagnosed why `/statusline` kept saying "not set up" â€” the statusline-setup skill checks `.zshrc` for PS1 and always gives a false negative; the real setup is a standalone bash script
- Root cause: WSL uses `/home/drew/.claude/settings.json` (was missing `statusLine`); PowerShell uses `/mnt/c/Users/drewb/.claude/settings.json` (had it)
- Fixed WSL statusLine by adding the config to `/home/drew/.claude/settings.json`
- Saved memory so we never run statusline-setup again for this
- Designed and built `/log-session` skill: auto-generates session entry, pushes to infra `SESSION_LOG.md` (atlas dashboard), memory log, and current project log
- Updated `/logoff` skill to call `/log-session` as its final logging step
- Updated `CLAUDE.md` logoff checklist to match (steps 6 & 7 collapsed into one)
- Pushed infra repo (spec, plan, this entry)

**Where we stopped:**
- `/log-session` skill is live but requires a new Claude Code session to be discoverable

**Next up:**
- Open a new session and run `/log-session` to confirm it shows up on atlas

---

## 2026-05-19 â€” Dashboard redesign + deploy to atlas

**What we did:**
- Verified dashboard was not deployed to atlas; fixed WSL SSH using Windows key
- Merged infra dev â†’ main and pushed to GitHub
- Cloned infra repo on atlas; confirmed nginx already configured at /opt/homelab-status-dashboard
- Redesigned dashboard with Pro Blue theme: Space Grotesk font, navy header, blueâ†’purpleâ†’cyan gradient divider, white cards on light blue-gray bg
- Added live indicator: pulsing dot (amber=fetching, green=live, red=error)
- Added session timestamp support (YYYY-MM-DD HH:MM format) with same-day session stacking
- Grouped backlog by type: Infrastructure / Apps / Sites / Agents
- Added +N remaining badge to Up Next; infra sorted to top
- Added hosting machine indicator (â¬¡ atlas) in header eyebrow
- Added XSS-safe esc() helper in render.js

**Where we stopped:**
- Mobile browser may need hard refresh to pick up sort order change
- `http://atlas` shortname not resolving on Windows (hosts file fix pending)

**Next up:**
- Verify mobile shows infra first after hard refresh
- Add `100.71.165.80 atlas` to Windows hosts file for shortname access
- Use `## YYYY-MM-DD HH:MM â€” context` format for all future session log entries

---

## 2026-05-19 â€” homelab-status-dashboard build + housekeeping

**What we did:**
- Designed and built homelab-status-dashboard (data.js, render.js, index.html) inside infra repo
- Wrote design spec and implementation plan to docs/superpowers/
- Fixed UTF-8 decode bug and session log date parsing in data.js
- Redesigned dashboard with Command Center-inspired dark aesthetic (single index.html)
- Partially deployed to atlas â€” data loads, backlog accordion not expanding yet
- Moved interactive-setup/ from infra/ to agents/interactive-setup/, inited as own git repo
- Added interactive-setup to repos.json
- Added 4 new backlog items (unified terminal, dashboard redesign, clone strategy, Docker strategy)

**Where we stopped:**
- infra dev branch not yet merged to main or pushed
- interactive-setup not yet pushed to GitHub
- Dashboard backlog accordion expand/collapse still broken
- Dashboard redesign not fully verified on atlas

**Next up:**
- Fix backlog accordion expand/collapse
- Verify redesigned index.html on atlas
- Merge infra dev â†’ main and push
- Create interactive-setup GitHub repo and push
- Tackle unified terminal / cross-machine access

---

## 2026-05-18

**What we did:**
- Created STRUCTURE.md with directory standards and naming conventions
- Created repos.json manifest (14 cloneable repos)
- Created clone-all.ps1 and clone-all.sh scripts for multi-system setup
- Reorganized: extracted ai-dog-trainer from DrewBeFree, converted DrewBeFree to profile-only
- Created BACKLOG.md for persistent infrastructure task tracking
- Built update-session-logs wrapper scripts (PowerShell & Bash) for multi-repo SESSION_LOG updates
- Updated scripts to read baseDirectory from repos.json for cross-system compatibility

**Where we stopped:**
- Wrapper scripts tested and committed, ready for WSL setup

**Next up:**
- Set up WSL development environment, test scripts in bash, then proceed to Task 2 (project templates)

# Session Log

## 2026-05-18 Ã¢â‚¬â€ Repository reorganization: Extract ai-dog-trainer from DrewBeFree

**What we did:**
- Created new `ai-dog-trainer` repository under `apps/`
- Extracted dog trainer code from DrewBeFree: app.py, requirements.txt, static/, etc.
- Initialized git repo locally and pushed to GitHub
- Converted DrewBeFree to profile-only repository (GitHub profile README)
- Updated `repos.json` to add ai-dog-trainer and remove DrewBeFree from cloning manifest
- Result: cleaner organization with ai-dog-trainer as standalone app

**Where we stopped:**
- Repository reorganization complete
- All repos committed and pushed
- repos.json updated with new structure

**Next up:**
- Task 1 still in progress: update SESSION_LOG and close out

---

## 2026-05-18 Ã¢â‚¬â€ Task 1: Audit & document directory structure + naming conventions

**What we did:**
- Scanned entire GitHub directory structure across all 7 categories (apps/, sites/, agents/, infra/, notes/, DrewBeFree/, _worktrees/)
- Analyzed project patterns: 9 web apps, 3 sites, 1 agent, infra, backend
- Documented directory structure templates for 4 project types (PWA, static site, Python, Docker)
- Identified naming conventions: kebab-case projects, lowercase standard dirs, git branch patterns (main/dev/feat/fix/claude)
- Created `STRUCTURE.md` Ã¢â‚¬â€ comprehensive reference documenting all standards, templates, and documentation requirements
- Created `repos.json` Ã¢â‚¬â€ manifest listing all 15 repositories with GitHub URLs and target directories
- Created `clone-all.ps1` Ã¢â‚¬â€ PowerShell script to clone entire structure on Windows
- Created `clone-all.sh` Ã¢â‚¬â€ Bash script to clone entire structure on Linux/macOS

**Where we stopped:**
- Task 1 complete and all deliverables committed
- Multi-machine setup now supported: any machine can run clone script to replicate folder structure

**Next up:**
- Task 2: Create project templates for apps and sites (blocked by Task 1 Ã¢Å“â€¦ now unblocked)

---

## 2026-05-18 Ã¢â‚¬â€ Infrastructure repo creation and backlog setup

**What we did:**
- Created new `infra` GitHub repository (separate from `homelab`)
- Moved broad infrastructure docs from homelab to infra root:
  - `infrastructure-tools.md` Ã¢â‚¬â€ tools reference for Alienware + PowerEdge
  - `alienware-vs-poweredge.md` Ã¢â‚¬â€ workload split decision rule
- Created `INFRASTRUCTURE.md` Ã¢â‚¬â€ strategic backlog and task list
- Established priority order for infrastructure work:
  1. Directory structure + naming conventions
  2. Project templates
  3. Multi-system sync strategy (deadline: 2026-06-02)
  4. Automation of recurring tasks

**Where we stopped:**
- Infra repo initialized and pushed to GitHub
- Infrastructure backlog documented and prioritized
- Task list created (internal tracking)

**Next up:**
- Task #1: Audit and document directory structure + naming conventions
- Define directory hierarchy standards
- Establish file naming conventions
- Document project organization strategy


## 2026-05-30 - Internal ecosystem portal design handoff

**What we did:**
- Decided the internal projects page should be an Atlas/Tailscale-only ecosystem portal rather than another public Command Center-style page.
- Settled on a single source of truth above the repos, wiki, Command Center, homelab, dashboards, agents, and sites.
- Chose visibility levels: `public`, `private`, and `sensitive`, with UHaul Planner moved behind a Sensitive / IP filter and removed from public Command Center until IP direction is clear.
- Agreed the portal should become a comprehensive launcher plus status/control surface, starting with launcher/status-ready foundations.

**Where we stopped:**
- No implementation started yet; we intentionally kept this as design context for a fresh implementation thread.
- Recommended placement: canonical registry in `infra/ecosystem.json`; internal portal UI/deploy assets under `infra/internal-portal`, served privately from Atlas/Tailscale.

**Next up:**
- In a fresh desktop Codex session rooted at `C:\Users\drewb\Documents\GitHub\infra`, design and implement the internal ecosystem portal around the canonical registry.
- Include UHaul Planner public visibility cleanup in the implementation plan.

## 2026-05-30 - Track lead-gen-agent as a project

**What we did:**
- Added `lead-gen-agent` to `infra/repos.json` so clone/update tooling treats it as an agent repo.
- Added `lead-gen-agent` to `ecosystem.json` and the internal portal registry contract.
- Added an Atlas wiki project page and linked it from the project and agent catalogs.
- Confirmed `DrewBeFree/lead-gen-agent` now has `main` as its GitHub default branch.
- Merged infra PR #4 and deployed the updated Atlas wiki plus internal portal registry.

**Where we stopped:**
- `infra/main` includes the lead-gen-agent project tracking docs.
- Atlas wiki verifies `http://atlas/wiki/projects/lead-gen-agent/`.
- Atlas internal portal registry verifies `lead-gen-agent` in `http://atlas/ecosystem/ecosystem.json`.

**Next up:**
- Continue lead-gen implementation from `DrewBeFree/lead-gen-agent`.

## 2026-05-30 03:05 EDT - Build internal ecosystem portal

**What we did:**
- Created `feat/internal-ecosystem-portal` in `infra` and built the canonical `ecosystem.json` registry with repos, services, dashboards, docs, deploy targets, GitHub links, local paths, live URLs, visibility levels, and status/control metadata.
- Added the Atlas/Tailscale-only static portal under `internal-portal/`, including search, visibility/category filters, launcher links, service/dashboard sections, docs links, and control-ready action buttons.
- Marked UHaul Planner as `sensitive`, added the Sensitive / IP filter requirement, and removed it from the public Command Center on its own matching branch.
- Added a Node contract test suite for the registry, portal, UHaul sensitivity, and public Command Center cleanup; verified the portal in the in-app browser.

**Where we stopped:**
- Infra branch `feat/internal-ecosystem-portal` has new uncommitted portal/registry files plus pre-existing uncommitted `SESSION_LOG.md` and `wiki/docs/index.md` changes that were already present at session start.
- Command Center branch `feat/internal-ecosystem-portal` has the UHaul public card and scan-line entry removed.

**Next up:**
- Review and commit/push the infra and Command Center branches.
- Deploy `internal-portal/` plus `ecosystem.json` to Atlas and wire nginx at `http://atlas/ecosystem/`.
- Implement the actual UHaul edge/IP restriction before exposing it anywhere public again.

## 2026-05-30 03:05 EDT - Polish portal preview and link behavior

**What we did:**
- Reworked the internal portal UI into a darker, sleeker operator-console style.
- Fixed local-preview link behavior so Atlas wiki/docs links resolve to local markdown files while previewing from `127.0.0.1`.
- Changed status/control buttons from disabled placeholders into a details drawer that shows the intended command, docs, links, and deploy targets.
- Added a Node-based `internal-portal/dev-server.mjs` preview server and started it live at `http://127.0.0.1:8765/internal-portal/`.

**Where we stopped:**
- The local preview server is running as Node process `15280`.
- HTTP checks for the portal, `ecosystem.json`, and a local wiki project doc all returned `200`.
- Browser automation transport dropped during the visual refresh, but the in-app browser is already pointed at the live preview URL and can be refreshed manually.

**Next up:**
- Visually review the redesigned portal in the in-app browser.
- Commit/push both feature branches when the look and behavior feel right.
- Deploy the same assets to Atlas under `http://atlas/ecosystem/`.

## 2026-05-30 03:05 EDT - Commit, push, and deploy ecosystem portal

**What we did:**
- Fast-forward merged `feat/internal-ecosystem-portal` into `main` for both `infra` and `drewbefree-command-center`.
- Pushed `main` for both repos to GitHub.
- Pulled `infra` on Atlas and deployed the internal portal under the existing nginx root at `/opt/homelab-status-dashboard/ecosystem/`.
- Verified `http://atlas/ecosystem/` and `http://atlas/ecosystem/ecosystem.json` both return `200`; verified deployed JSON schema is `drewbefree.ecosystem.v1`.
- Updated deploy docs and registry metadata to use the live sudo-free Atlas path.

**Where we stopped:**
- The portal is live on Atlas at `http://atlas/ecosystem/`.
- UHaul Planner is removed from public Command Center and tracked as sensitive in the portal registry.
- The actual UHaul IP/edge restriction is still future work.

**Next up:**
- Review the live Atlas portal from Tailscale.
- Open/seed GitHub Project issues for the remaining portal control hooks, UHaul restriction, and possible future Leantime evaluation.

## 2026-05-30 03:05 EDT - Add ecosystem tracking backlog item

**What we did:**
- Added a dedicated `BACKLOG.md` item for standardizing GitHub Projects + Issues across the ecosystem.
- Captured the canonical board decision, fields, labels, known unfinished portal/UHaul work, and future sync between `BACKLOG.md`, session logs, GitHub Issues, and the internal portal.

**Where we stopped:**
- The backlog now has a ready item named `Ecosystem project tracking â€” standardize GitHub Projects + Issues`.

**Next up:**
- Inventory existing GitHub Projects, choose the canonical ecosystem board, then seed issues for the known unfinished work.

## 2026-05-30 03:11 EDT - Logoff checkpoint after ecosystem portal deploy

**What we did:**
- Confirmed `infra/main` and `drewbefree-command-center/main` are pushed after the ecosystem portal work.
- Confirmed the internal portal is deployed on Atlas at `http://atlas/ecosystem/`.
- Corrected the ecosystem session-log headings to include timestamps.

**Where we stopped:**
- `drewbefree-command-center` is clean on `main`.
- `infra` is on `main` with only the pre-existing `wiki/docs/index.md` timestamp edit still uncommitted.
- Local preview on `127.0.0.1:8765` is no longer needed because Atlas is live.

**Next up:**
- Start a fresh session for GitHub Projects/Issues cleanup, Leantime evaluation planning, or UHaul IP/edge restriction work.

## 2026-05-30 â€” LLM Debate Union Atlas deployment plan

**What we did:**
- Added infra wiki workflow plan for deploying LLM Debate Union on Atlas with PocketBase, a cloud LLM gateway, and a Postgres + pgvector memory-vault path.
- Linked the workflow from the LLM Debate Union project wiki page.
- Created branch `feat/llm-debate-union-atlas-pocketbase-plan` for infra wiki changes.
- Verified Atlas identity and service context: Dell PowerEdge R720, Ubuntu 24.04, Tailscale `100.71.165.80`.

**Where we stopped:**
- Infra wiki changes are local on the feature branch and not committed yet.
- Postgres + pgvector installation on Atlas is blocked by sudo/Docker permissions.

**Next up:**
- Commit/push the infra wiki plan after final review.
- Add service documentation under homelab/infra once Postgres and the LLM gateway are live.

## 2026-05-30 17:32:00 -04:00 - Atlas Postgres pgvector memory vault

**What we did:**
- Verified Atlas Docker/Compose, PocketBase, native Postgres, and sudo state from the LLM Debate Union workspace.
- Confirmed Docker Compose is available and existing Atlas containers are healthy; native Postgres was not installed.
- Confirmed `sudo -n` still requires a password for `drew`, so provisioned Postgres through Docker without sudo.
- Created `/home/drew/services/postgres-memory-vault` with `pgvector/pgvector:pg16`, database `ai_memory`, local-only bind `127.0.0.1:5432`, and restart policy `unless-stopped`.
- Verified `vector` extension, `chat_threads`, `chat_messages`, `chat_embeddings`, a rollback smoke insert, and container health after restart.

**Where we stopped:**
- Atlas now runs `postgres-memory-vault` as the long-term AI memory/search database alongside PocketBase.
- The secret `.env` lives only on Atlas at `/home/drew/services/postgres-memory-vault/.env` with `600` permissions.

**Next up:**
- Document the repeatable schema in the app repo `memory-db/` task.
- Wire future gateway/ingestion workers to `postgres://ai_memory:<secret>@127.0.0.1:5432/ai_memory` from Atlas-local services only.

## 2026-05-30 18:18:00 -04:00 - Merge LLM Debate Union Atlas infra branch

**What we did:**
- Committed the Atlas memory vault service session-log update on `feat/llm-debate-union-atlas-pocketbase-plan`.
- Pushed the feature branch, fast-forward merged it into `main`, and pushed `infra/main` to GitHub.
- Confirmed the related app branch `feat/atlas-pocketbase-cloud-llm` was also merged and pushed to `llm-debate-union/main`.

**Where we stopped:**
- `infra/main` includes the LLM Debate Union Atlas workflow docs and memory-vault service log.
- Atlas `postgres-memory-vault` is live and verified.

**Next up:**
- Continue app-side memory schema/docs and cloud gateway work from `llm-debate-union/main`.

## 2026-05-30 18:29:00 -04:00 - Track LLM Debate Union Atlas testing in GitHub Project

**What we did:**
- Created five testing issues in `DrewBeFree/llm-debate-union` for PocketBase, Postgres/pgvector, cloud gateway, ingestion, and repeatable testing docs.
- Added issues #4-#8 to GitHub Project #7, `Infra`.
- Verified the Infra project now has six items total, including the existing wiki deploy item plus the five LLM Debate Union testing items.

**Where we stopped:**
- Atlas testing work is represented in the GitHub Project with status `To triage`.

**Next up:**
- Triage the project items and continue implementation from the LLM Debate Union memory schema/docs and gateway tasks.

## 2026-05-31 00:18:00 -04:00 - Install Leantime planning cockpit on Atlas

**What we did:**
- Installed Leantime 3.8.0 on Atlas as a Docker Compose stack at `/home/drew/services/leantime`.
- Bound the app to the Atlas Tailscale IP on port `8095` and verified it at `http://atlas:8095`.
- Completed first-run setup for `drew@atlas.local`; generated admin credentials live only on Atlas in `/home/drew/services/leantime/admin-login.txt`.
- Seeded Leantime with current projects and tasks from the Infra project, LLM Debate Union testing issues, and infra backlog/current coordination items.
- Updated `ecosystem.json` and `wiki/docs/infrastructure/services.md` to include Leantime.
- Verified login redirect, container health after restart, and seeded task counts by project.

**Where we stopped:**
- Leantime is live as the private planning cockpit.
- Local infra and app session logs have uncommitted updates from this install.

**Next up:**
- User should log in and review the first cockpit pass.
- Decide whether to add a lightweight GitHub-to-Leantime sync script.

## 2026-05-31 15:01:20 -04:00 - Accordion ecosystem sitemap

**What we did:**
- Reworked the internal portal's primary view into a sitemap/org-chart style ecosystem map.
- Added accordion branches for Public Surface, Private Workbench, Sensitive / Controlled, Atlas Operations, and Docs & Planning.
- Kept branch counts visible while collapsing detailed nodes by default; search/filter views auto-expand matching branches.
- Verified the local preview at `http://127.0.0.1:8765/internal-portal/`, including an interaction check where `uhaul` opens only the sensitive UHaul Planner branch.
- Ran `node --test internal-portal/portal.test.mjs`, `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, and `git diff --check`.
- Fast-forward merged `feat/ecosystem-portal-sitemap` into `main`, pushed `infra/main`, and deployed to Atlas.

**Where we stopped:**
- Atlas portal is live at `http://atlas/ecosystem/` with the accordion sitemap assets deployed.
- `http://atlas/ecosystem/` and `http://atlas/ecosystem/ecosystem.json` both return `200`.
- Local preview server is running on `127.0.0.1:8765` for immediate browser review.

**Next up:**
- Review the sitemap/accordion feel in the browser and tune branch labels, grouping, or default-open behavior if needed.
- Continue future backlog items: UHaul IP/edge restriction, portal control hooks/runbooks, and Leantime/GitHub planning sync.

## 2026-05-31 15:36:21 -04:00 - Portal sidebar navigation and rendered wiki links

**What we did:**
- Added a left sidebar navigator to the internal portal with expandable registry-driven groups matching the sitemap branches.
- Replaced the sitemap's native details accordions with custom expandable sections so node lists ease in smoothly as branches open.
- Updated local Atlas wiki URL mapping to use rendered `wiki/site` pages instead of raw `wiki/docs/*.md` Markdown.
- Added a dev-server rewrite so old local `/wiki/docs/.../*.md` URLs serve the corresponding rendered MkDocs page.
- Verified local preview at `http://127.0.0.1:8765/internal-portal/`; the sidebar renders, medium-width toolbar no longer overflows, and `/wiki/docs/agents-and-skills/agents.md` returns rendered HTML.
- Ran `node --test internal-portal/portal.test.mjs`, `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, and `git diff --check`.
- Fast-forward merged `feat/portal-sidebar-wiki-links` into `main`, pushed `infra/main`, and deployed to Atlas.

**Where we stopped:**
- Atlas portal is live at `http://atlas/ecosystem/` with sidebar navigation and smooth sitemap branch expansion.
- `http://atlas/ecosystem/`, `http://atlas/ecosystem/ecosystem.json`, and `http://atlas/wiki/agents-and-skills/agents/` return `200` with rendered HTML where applicable.
- Local preview server is running on `127.0.0.1:8765` with the updated dev-server rewrite active.

**Next up:**
- Review the sidebar grouping/order in the browser and decide whether sidebar item clicks should open resources directly or focus/open the matching portal detail drawer.
- Continue future backlog items: UHaul IP/edge restriction, portal control hooks/runbooks, and Leantime/GitHub planning sync.

## 2026-05-31 17:51:10 -04:00 - Structural ecosystem map and catalog density pass

**What we did:**
- Reworked the portal map columns around local GitHub workspace structure: Agents, Apps, Homelab, Infra, Notes, and Sites.
- Changed map expansion to a global expand/collapse state so clicking any map header opens or closes all columns together with eased panel motion.
- Normalized expanded map column heights across wrapped rows with CSS grid row stretching.
- Dedupe-filtered sidebar/map branch display entries by label so repeated resources like Atlas Wiki do not appear twice in the navigator.
- Replaced the Services & Dashboards card grid with compact service-catalog rows containing inline state, visibility/type badges, target text, and tight right-side actions.
- Made the UHaul sensitive banner conditional on UHaul Planner being visible under the active search/filter state.
- Added the `@DrewBeFree Ecosystem` header identity, bundled `internal-portal/assets/pixelated-drew.png`, and added a served-file last-updated indicator in the header.
- Added fade-in motion to portal surfaces and dynamic rows/cards.
- Verified locally in the in-app browser: avatar loads, structural map buckets render, all map columns expand together, heights sync, sidebar duplicates are gone, compact ops rows render, and public filtering hides UHaul Planner plus its banner.
- Ran `node --test internal-portal/portal.test.mjs`, `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, and `git diff --check`.
- Fast-forward merged `feat/portal-structural-map-density` into `main`, pushed `infra/main`, and deployed to Atlas.

**Where we stopped:**
- Atlas portal is live at `http://atlas/ecosystem/` with the structural map, compact ops rows, header avatar, fade motion, and conditional UHaul banner.
- `http://atlas/ecosystem/`, `http://atlas/ecosystem/ecosystem.json`, and `http://atlas/ecosystem/assets/pixelated-drew.png` all return `200`.
- Local preview server is still running on `127.0.0.1:8765`.

**Next up:**
- Review the portal visually on Atlas and decide whether sidebar item clicks should open external resources directly or select/focus the matching portal detail drawer first.
- Consider adding live health data from OpenObserve/Prometheus/Better Stack as a telemetry layer under the existing ecosystem catalog.

## 2026-05-31 18:16:12 -04:00 - Portal filter modal pass

**What we did:**
- Replaced the always-visible visibility and type segmented controls with a single compact `Filters` button in the toolbar.
- Added a centered filter modal containing the existing Visibility and Type controls.
- Kept the active filter state visible on the toolbar button as `Visibility / Type`.
- Wired modal open, close, Escape handling, summary updates, and existing filter behavior without changing the registry contract.
- Verified locally in the in-app browser that the modal opens, Public/Apps filters update the summary and results, and closing the modal resets `aria-expanded`.
- Ran `node --test internal-portal/portal.test.mjs`, `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, and `git diff --check`.
- Fast-forward merged `feat/portal-filter-modal` into `main`, pushed `infra/main`, and deployed to Atlas.

**Where we stopped:**
- Atlas portal is live at `http://atlas/ecosystem/` with search plus a single filter modal button.
- `http://atlas/ecosystem/` and `http://atlas/ecosystem/ecosystem.json` return `200`; deployed HTML/JS include `filterModal` and `openFilterModal`.
- Local preview server is still running on `127.0.0.1:8765`.

**Next up:**
- Review the filter modal on Atlas and decide whether filter changes should auto-close the modal after selection or stay open for multi-step filtering.
- Continue exploring live health/telemetry integration under the ecosystem catalog.

## 2026-05-31 20:28:29 -04:00 - Portal sidebar app icons

**What we did:**
- Added app icons beside each entry in the Apps sidebar group, using bundled local assets instead of remote favicon guesses.
- Added a local AI Dog Trainer SVG icon and reused the Drew avatar for the DrewBeFree Profile sidebar row.
- Included Public Command Center in the Apps icon treatment so every visible Apps sidebar row has an image icon.
- Removed the redundant descriptive subtext from sidebar entries, keeping the rows compact and launcher-like.
- Verified locally in the in-app browser that the Apps sidebar has 14 rows, 14 icon slots, 14 image icons, and 0 legacy small subtext labels.
- Ran `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, `node --test internal-portal/portal.test.mjs`, and `git diff --check`.
- Fast-forward merged `feat/sidebar-app-icons` into `main`, pushed `infra/main`, and deployed to Atlas.

**Where we stopped:**
- Atlas portal is live at `http://atlas/ecosystem/` with sidebar app icons and compact no-subtext rows.
- `http://atlas/ecosystem/` and `http://atlas/ecosystem/assets/app-icons/ai-dog-trainer.svg` both return `200`.
- Latest portal commit on `main` is `8d579ec` (`feat: add portal sidebar app icons`).

**Next up:**
- Review the icon sizing/visual rhythm on Atlas and decide whether non-app sidebar groups should get their own smaller glyph treatment too.
- Continue exploring live health/telemetry integration under the existing ecosystem catalog.

## 2026-05-31 20:45:35 -04:00 - Portal sidebar icon gradient polish

**What we did:**
- Updated the Apps sidebar icon tiles to use a blue-to-gray gradient background with a subtle light border and inset shine.
- Inset the app image glyphs so the gradient background remains visible behind each app icon.
- Verified locally in the in-app browser that the Apps sidebar still has 14 rows, 14 icon slots, 0 old subtext labels, and the computed icon background is the new `linear-gradient(145deg, ...)`.
- Ran `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, `node --test internal-portal/portal.test.mjs`, and `git diff --check`.
- Fast-forward merged `feat/sidebar-icon-gradient` into `main`, pushed `infra/main`, and deployed to Atlas.

**Where we stopped:**
- Atlas portal is live at `http://atlas/ecosystem/` with blue-to-gray gradient app icon backgrounds.
- `http://atlas/ecosystem/` returns `200`, and deployed `style.css` includes the icon gradient rule.
- Latest portal style commit on `main` is `9c672ee` (`style: add sidebar app icon gradients`).

**Next up:**
- Review the gradient strength on Atlas and tune the inset/padding if the app glyphs feel too small.
- Continue exploring live health/telemetry integration under the existing ecosystem catalog.

## 2026-05-31 20:55:31 -04:00 - Portal promoted to Atlas homepage

**What we did:**
- Updated the internal portal deploy script so `http://atlas/` becomes a lightweight redirect to `/ecosystem/`.
- Preserved the previous Homelab/Atlas status dashboard under `/status/` on first deploy.
- Updated `ecosystem.json` so the internal portal owns `http://atlas/`, while the old status dashboard points to `http://atlas/status/`.
- Updated local preview URL mapping, portal README, and tests for the new Atlas homepage behavior.
- Ran `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, `node --test internal-portal/portal.test.mjs`, `node -e` JSON parse validation for `ecosystem.json`, and `git diff --check`.
- Fast-forward merged `feat/portal-atlas-home` into `main`, pushed `infra/main`, and deployed to Atlas.

**Where we stopped:**
- Opening `http://atlas/` in the in-app browser redirects to `http://atlas/ecosystem/` and shows the portal brand.
- `http://atlas/ecosystem/` returns `200`.
- `http://atlas/status/` returns `200` and preserves the old status dashboard.
- Latest homepage commit on `main` is `d56a029` (`feat: make portal the atlas homepage`).

**Next up:**
- Review the new homepage flow on Atlas and decide whether `/ecosystem/` should remain visible or whether nginx should serve the portal directly at `/` later.
- Continue exploring live health/telemetry integration under the existing ecosystem catalog.

## 2026-05-31 21:16:42 -04:00 - UHaul banner default-homepage fix

**What we did:**
- Diagnosed why the UHaul sensitive banner still appeared on the portal homepage: `renderAttention()` treated the default `All / All` view as an active visible UHaul result.
- Changed the banner condition so it only appears when UHaul is visible and the user has explicitly surfaced it by searching `uhaul`/`u-haul` or filtering to `Sensitive`.
- Updated the portal static test contract to assert the new `uhaulIntent` behavior.
- Verified locally that the default homepage hides `#uhaulBanner`.
- Ran `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, `node --test internal-portal/portal.test.mjs`, `node -e` JSON parse validation for `ecosystem.json`, and `git diff --check`.
- Fast-forward merged `fix/uhaul-banner-intent` into `main`, pushed `infra/main`, and deployed to Atlas.

**Where we stopped:**
- Opening `http://atlas/` redirects to `http://atlas/ecosystem/` and the UHaul banner is hidden by default.
- Deployed `app.js` includes the `uhaulIntent` condition.
- Latest fix commit on `main` is `ab952ba` (`fix: hide uhaul banner until explicitly surfaced`).

**Next up:**
- Review whether the UHaul app row itself should remain visible in the default Apps sidebar, or whether sensitive apps should also require an explicit Sensitive filter.
- Continue exploring live health/telemetry integration under the existing ecosystem catalog.

## 2026-05-31 21:38:24 -04:00 - Unified portal filters and compact rows

**What we did:**
- Removed the dedicated UHaul sensitive banner from the portal entirely.
- Replaced repository cards with compact catalog rows using inline visibility/type/state badges, target text, and `Open`/`Details` actions.
- Moved deeper repository/service/dashboard info into the existing detail drawer so rows stay dense while still exposing links, docs, deploy targets, and command hooks.
- Changed filtering to use one shared `matchesItemFilters()` path across repositories, services, dashboards, docs, map nodes, and sidebar groups.
- Verified locally that the Sensitive filter leaves only sensitive rows across repo/ops/docs streams, and the Apps filter includes app repos plus app-bucket dashboard entries.
- Verified locally that rows render at compact medium-width heights with no repository cards and no UHaul banner node.
- Ran `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, `node --test internal-portal/portal.test.mjs`, `node -e` JSON parse validation for `ecosystem.json`, and `git diff --check`.
- Fast-forward merged `feat/portal-unified-filter-density` into `main`, pushed `infra/main`, and deployed to Atlas.

**Where we stopped:**
- Opening `http://atlas/` redirects to `http://atlas/ecosystem/`.
- Atlas portal has no `uhaulBanner`, no repository cards, 24 compact repo rows, 16 ops rows, and 5 docs rows in the default view.
- Deployed HTML includes `catalog-list`, and the browser check confirmed row actions are `Open` and `Details`.
- Latest feature commit on `main` is `0dd1ee2` (`feat: unify portal filters and compact directory`).

**Next up:**
- Do a dedicated mobile viewport review and tune the one-column row stacking, sidebar group behavior, and topbar density.
- Continue exploring live health/telemetry integration under the existing ecosystem catalog.

## 2026-06-02 16:41:52 -04:00 - Portal infographic map prototype

**What we did:**
- Created a visual mockup for three ecosystem map directions and chose a hybrid metro/topology direction.
- Documented the approved design and implementation plan under `docs/superpowers/`.
- Replaced the internal portal accordion sitemap with a clickable infographic-style system map.
- Added zones for Source + Repos, Atlas Core, Alienware Local Compute, Public Edge, Docs + Planning, and Sensitive Controls.
- Made Alienware visible as its own local compute/workstation zone with Ollama, Open WebUI, OpenClaw, LLM Debate Union, Lead Gen Agent, and Ollama Monitoring represented from the canonical registry.
- Preserved shared search/filter behavior and existing detail drawer launch behavior from map nodes.
- Fixed the map host classifier so GitHub repository URLs do not make private repos appear in Public Edge.
- Confirmed the `surfthewebb.com` note as a taxonomy guard: custom/public domains should not force items into the `sites` repo bucket; repo family remains based on canonical local path/category.
- Ran `node --test internal-portal/portal.test.mjs` successfully after rerunning outside the Windows sandbox spawn restriction.
- Verified locally in the in-app browser at `http://127.0.0.1:8765/internal-portal/` that the map renders, Alienware appears, clicking the Alienware zone opens Ollama details, and filtering narrows the whole portal.

**Where we stopped:**
- Work is on branch `feat/portal-infographic-map` and ready to merge after review/commit.
- The local portal preview server is running on `http://127.0.0.1:8765/internal-portal/`.

**Next up:**
- Do a dedicated mobile viewport pass for the new map and sidebar together.
- Merge to `main`, push, and deploy to Atlas when approved.

## 2026-06-02 16:59:34 -04:00 - Ollama Monitoring portal links

**What we did:**
- Traced the missing Grafana/Ollama Monitoring links to thin metadata in `ecosystem.json`.
- Updated the `Ollama Monitoring` dashboard entry to open the provisioned Grafana dashboard route at `http://localhost:3000/d/ollama-overview/ollama-overview`.
- Added Prometheus, README, setup, Grafana dashboard JSON, and docker-compose deploy metadata to the dashboard entry.
- Added `Ollama Monitoring README` and `Ollama Monitoring Setup` to the main portal Docs stream.
- Added a portal regression test for the Grafana URL, docs, and Alienware docker-compose deploy target.
- Verified locally that the portal row Open link points to the Grafana dashboard and the Docs section includes the Ollama Monitoring docs.

**Where we stopped:**
- Work is on branch `fix/ollama-monitoring-links` and ready to merge after commit.
- Local preview remains available at `http://127.0.0.1:8765/internal-portal/`.

**Next up:**
- Commit, merge to `main`, and push.
- Deploy the updated registry/portal to Atlas when ready.

## 2026-06-02 17:16:17 -04:00 - Atlas portal infographic deployment

**What we did:**
- Deployed the updated internal portal to Atlas by pulling `infra/main` and running `internal-portal/deploy.sh` on Atlas.
- Confirmed Atlas pulled through `73dee8c` (`fix: add ollama monitoring links`), including the infographic map work and Ollama Monitoring link/docs metadata.
- Verified `http://127.0.0.1/`, `http://127.0.0.1/ecosystem/`, and `http://127.0.0.1/status/` return `200` from Atlas.
- Verified the deployed portal files include the Grafana dashboard route `http://localhost:3000/d/ollama-overview/ollama-overview`, `Ollama Monitoring README`, `Ollama Monitoring Setup`, and the `Alienware Local Compute` map zone.

**Where we stopped:**
- Atlas portal files are synced to `/opt/homelab-status-dashboard/ecosystem`.
- Atlas home still redirects to `/ecosystem/`, and the old status dashboard remains preserved at `/status/`.
- Local repo is on `main`.

**Next up:**
- Review the deployed portal from the browser at `http://atlas/ecosystem/`.
- Do a dedicated mobile viewport pass for the new infographic map/sidebar layout.

## 2026-06-02 17:23:56 -04:00 - Surf The Webb Framer site tracking

**What we did:**
- Added `Surf The Webb` to `infra/ecosystem.json` as a public `site` managed externally by Framer.
- Kept Framer as the deployment/source-of-truth surface rather than inventing a GitHub checkout.
- Updated portal bucketing so explicit `category: "site"` entries appear under Sites even without a local repo folder.
- Updated launcher action labels so Ollama Monitoring now shows visible `Grafana` and `Prometheus` buttons instead of a generic `Open` button.
- Added regression coverage for external-managed site entries and Surf The Webb specifically.
- Verified locally that the Sites navigator shows 4 entries including Surf The Webb, Surf opens `https://surfthewebb.com/`, and Ollama Monitoring actions show `Grafana`, `Prometheus`, and `Details`.

**Where we stopped:**
- Work is on branch `fix/surf-the-webb-framer-site`.
- Local verification passes, but the branch is not committed, merged, pushed, or deployed yet.

**Next up:**
- Commit, merge to `main`, push, and deploy to Atlas.

## 2026-06-02 17:27:40 -04:00 - Surf The Webb portal deployment

**What we did:**
- Committed `5e2b947` (`fix: track surf the webb framer site`) and fast-forward merged it into `main`.
- Pushed `infra/main` to GitHub.
- Deployed the updated portal to Atlas by pulling `main` and running `internal-portal/deploy.sh`.
- Verified Atlas serves `http://127.0.0.1/` and `http://127.0.0.1/ecosystem/` with `200`.
- Verified deployed files include `Surf The Webb`, `https://surfthewebb.com`, and visible `Grafana` / `Prometheus` action-label logic.

**Where we stopped:**
- Local repo is clean on `main`.
- Atlas portal is deployed from `/opt/homelab-status-dashboard/ecosystem`.

**Next up:**
- Review `http://atlas/ecosystem/` visually and do the dedicated mobile pass.

## 2026-06-02 17:41:49 -04:00 - Derived portal docs index

**What we did:**
- Fixed the portal docs drift where `Docs + Planning` and the lower Docs list only read top-level `registry.docs`, while map/dashboard nodes used nested resource `docs`.
- Added a derived docs index in `internal-portal/app.js` that combines top-level docs with nested docs from repositories, services, and dashboards.
- Removed duplicated top-level Ollama Monitoring docs from `ecosystem.json`; those docs now live with the `Ollama Monitoring` dashboard entry and are surfaced automatically.
- Updated tests to assert the derived docs index exists and that Ollama Monitoring docs are not duplicated into top-level `registry.docs`.
- Verified locally that `Docs + Planning`, the lower Docs list, and Ollama Monitoring row all show the same Grafana/Prometheus/docs metadata path.

**Where we stopped:**
- Work is on branch `fix/portal-derived-doc-index`.
- Verification passes locally, but the fix is not committed, merged, pushed, or deployed yet.

**Next up:**
- Commit, merge to `main`, push, and deploy to Atlas.

## 2026-06-02 18:00:57 -04:00 - Atlas Grafana link correction

**What we did:**
- Corrected the canonical `Ollama Monitoring` dashboard entry in `ecosystem.json` so Grafana and Prometheus link to Atlas (`http://atlas:3000` and `http://atlas:9090`) instead of Alienware-local `localhost` URLs.
- Updated the monitoring deploy target host from `alienware` to `atlas` and marked the status as `live`.
- Updated portal regression coverage to assert the Atlas Grafana/Prometheus URLs and Atlas deploy host.
- Verified the local rendered portal row shows `Grafana` and `Prometheus` actions pointed at Atlas.
- Committed `d9cd0fa` (`fix: point monitoring links at atlas`), merged to `main`, pushed, and deployed the portal on Atlas.
- Verified Atlas serves `/ecosystem/` with `200`, Grafana with `200`, and Prometheus with `302`.

**Where we stopped:**
- The portal behavior fix is committed, pushed, merged, and deployed at `d9cd0fa`.
- Atlas portal files under `/opt/homelab-status-dashboard/ecosystem` include the corrected Atlas monitoring links.

**Next up:**
- Review `http://atlas/ecosystem/` visually from the browser.
- Decide whether to stop any Alienware-local Docker monitoring containers started during diagnosis.

## 2026-06-02 18:11:57 -04:00 - Atlas Grafana port correction

**What we did:**
- Corrected the `Ollama Monitoring` Grafana launcher from `http://atlas:3000` to the browser-facing Atlas Grafana port `http://atlas:3001`.
- Added the full tailnet Grafana URL `http://atlas.tail401605.ts.net:3001/d/ollama-overview/ollama-overview` as an alternate live URL in `ecosystem.json`.
- Updated the compact portal action renderer so duplicate Grafana URLs do not crowd out the Prometheus action.
- Updated portal tests to assert the `3001` Grafana dashboard URL and tailnet alternate.
- Verified locally that the rendered row shows `Grafana` -> `http://atlas:3001/d/ollama-overview/ollama-overview` and `Prometheus` -> `http://atlas:9090/`.
- Committed `23d2a53` (`fix: use atlas grafana port`), merged to `main`, pushed, and deployed to Atlas.
- Verified Atlas serves `/ecosystem/` with `200`, Grafana on `3001` with `302`, and Prometheus with `302`.

**Where we stopped:**
- The portal behavior fix is committed, pushed, merged, and deployed at `23d2a53`.
- Atlas portal files under `/opt/homelab-status-dashboard/ecosystem` include the corrected `3001` Grafana links.

**Next up:**
- Review `http://atlas/ecosystem/` visually from the browser.
- Decide whether to stop any Alienware-local Docker monitoring containers started during diagnosis.

## 2026-06-02 18:36:00 -04:00 - PowerEdge Grafana dashboard route

**What we did:**
- Corrected the Grafana dashboard route from the missing `ollama-overview` path to `http://atlas:3001/d/atlas-overview/poweredge-dashboard`.
- Updated the full tailnet alternate to `http://atlas.tail401605.ts.net:3001/d/atlas-overview/poweredge-dashboard`.
- Updated the dashboard JSON doc link to `https://github.com/DrewBeFree/homelab/blob/main/docs/528/atlas-overview.json`.
- Updated portal regression coverage for the PowerEdge dashboard route and Atlas overview JSON link.
- Verified the local rendered portal row shows `Grafana` -> `http://atlas:3001/d/atlas-overview/poweredge-dashboard` and `Prometheus` -> `http://atlas:9090/`.
- Committed `2a24fa9` (`fix: link poweredge grafana dashboard`), merged to `main`, pushed, and deployed to Atlas.
- Verified Atlas serves `/ecosystem/` with `200`, the PowerEdge Grafana route with `302`, and the deployed registry includes the corrected URLs.

**Where we stopped:**
- The portal behavior fix is committed, pushed, merged, and deployed at `2a24fa9`.
- Atlas portal files under `/opt/homelab-status-dashboard/ecosystem` include the corrected PowerEdge Grafana dashboard route.

**Next up:**
- Review `http://atlas/ecosystem/` visually from the browser and click through the Grafana launcher while authenticated.
- Consider splitting host dashboards and Ollama-specific metrics into separate portal entries if the current `Ollama Monitoring` label feels too broad.

## 2026-06-02 19:05:28 -04:00 - Atlas monitoring entry rename

**What we did:**
- Renamed the monitoring dashboard entry from `Ollama Monitoring` / `ollama-monitoring` to `Atlas / PowerEdge Monitoring` / `atlas-poweredge-monitoring`.
- Updated the summary to describe Atlas PowerEdge host, storage, and local LLM metrics instead of implying the whole dashboard is Ollama-only.
- Pointed the entry `localPath`, docker-compose deploy target, Prometheus config path, and deployment guide at the `homelab/docs/528` monitoring bundle.
- Kept the Ollama exporter README as a supporting doc link because Ollama remains one metric source.
- Updated portal tests to assert the new ID, name, docs, and dashboard route.
- Verified locally that the rendered portal row shows `Atlas / PowerEdge Monitoring` with `Grafana` and `Prometheus` actions, and no `Ollama Monitoring` row.
- Committed `f254194` (`fix: rename atlas monitoring entry`), merged to `main`, pushed, and deployed to Atlas.
- Verified Atlas serves `/ecosystem/` with `200`, and the deployed registry contains `atlas-poweredge-monitoring` / `Atlas / PowerEdge Monitoring`.

**Where we stopped:**
- The portal behavior fix is committed, pushed, merged, and deployed at `f254194`.
- Atlas portal files under `/opt/homelab-status-dashboard/ecosystem` have the corrected monitoring identity.

**Next up:**
- Review `http://atlas/ecosystem/` visually from the browser and click through the Grafana launcher while authenticated.
- Consider a future split between Atlas host monitoring and Ollama-specific metrics if they grow into separate dashboards.

## 2026-06-02 19:18:10 -04:00 - Hermes Atlas ecosystem entry

**What we did:**
- Confirmed Hermes is installed on Atlas at `/home/drew/.hermes/hermes-agent`, with CLI wrapper `/home/drew/.local/bin/hermes`.
- Confirmed the install is git-based from `git@github.com:NousResearch/hermes-agent.git` and reports `Hermes Agent v0.15.1`.
- Added `Hermes Agent` to `ecosystem.json` as a private Atlas `agent-runtime` service.
- Documented safe dashboard access through an SSH tunnel: start Hermes on Atlas with `/home/drew/.local/bin/hermes dashboard --host 127.0.0.1 --port 9119 --no-open --skip-build`, tunnel with `ssh -L 9119:127.0.0.1:9119 atlas`, then open `http://localhost:9119`.
- Added Hermes README and web dashboard README links, install/deploy metadata, and `accessCommands`.
- Updated the portal drawer command rendering to show `accessCommands`, and labeled port `9119` links as `Hermes`.
- Added regression coverage for the Hermes registry entry and access commands.
- Committed `39b56d6` (`feat: track hermes atlas install`), merged to `main`, pushed, and deployed to Atlas.
- Verified Atlas serves `/ecosystem/` with `200`, and the deployed registry includes `hermes-agent`, `Hermes Agent`, `http://localhost:9119`, and `/home/drew/.local/bin/hermes`.

**Where we stopped:**
- The Hermes portal entry is committed, pushed, merged, and deployed at `39b56d6`.
- Local `infra/main` is clean and aligned with `origin/main`.

**Next up:**
- Review `http://atlas/ecosystem/` visually and open the Hermes Details drawer to confirm the access commands are easy to follow.
- Decide whether to start a persistent Hermes dashboard service later; current recommendation is SSH tunnel only because the dashboard can expose API keys.

## 2026-06-02 19:23:05 -04:00 - Hermes dashboard runtime start

**What we did:**
- Diagnosed SSH tunnel errors (`channel open failed: connect failed`) as Atlas having no listener on `127.0.0.1:9119`.
- Confirmed `hermes dashboard --status` reported no running dashboard process.
- Started Hermes dashboard on Atlas bound to localhost only with `/home/drew/.local/bin/hermes dashboard --host 127.0.0.1 --port 9119 --no-open --skip-build`.
- Verified Atlas is listening on `127.0.0.1:9119` with Hermes PID `2692293`.

**Where we stopped:**
- Hermes dashboard is running on Atlas behind localhost-only binding.
- Alienware should connect with `ssh -L 9119:127.0.0.1:9119 atlas`, then open `http://localhost:9119`.

**Next up:**
- If the tunnel still shows connection refused, restart the SSH tunnel after the Atlas dashboard process is running.
- Decide whether Hermes dashboard should remain manual/tunneled or get a user systemd service.

## 2026-06-05 18:10 EDT - Atlas storage, task sync, portal, and Leantime handoff

**What we did:**
- Added the Documents-on-Atlas recommendation to `BACKLOG.md`: Atlas as source of truth, SMB/mapped access for Alienware and MacBook, limited offline cache only if needed, snapshots/versioning, and scheduled rclone backup to Google Drive.
- Added `docs/atlas-documents-hermes-cheap-handoff.md` and a backlog lane for an Atlas safety dashboard plus Hermes handoff/morning briefing work.
- Built `scripts/task_sync.py` and `scripts/ecosystem_task_sync.py` with tests, generated task-sync reports under `data/task-sync/`, and created `docs/task-sync.md`.
- Synced the ecosystem planning shape: 25 Leantime projects, 30 marker-managed Leantime tasks, matching GitHub Issues, matching GitHub Projects, and generated `data/task-sync/links.md`.
- Updated the internal ecosystem portal to load `sync-links.json`, expose per-project GitHub/Leantime/repo/issue links, keep sidebar and main sections collapsed by default, animate accordion opening/closing, and show one Atlas Wiki link plus relevant non-wiki docs.
- Repaired Leantime live state: Drew assigned to all expected projects, NULL project state/active values fixed, and marker-managed task statuses corrected from false Done to New/In Progress/Blocked.
- Hotfixed the running Leantime 3.8.0 container templates for milestone creation, list view, and Kanban rendering, then captured those fixes in `scripts/leantime-hotfixes/`.
- Updated the Atlas Wiki Services page with the planning/sync surfaces and runbook links.

**Where we stopped:**
- Local verification passes for sync tests and portal tests.
- The running Leantime container has the latest Kanban template patch applied, but the authenticated browser was at login, so final Kanban visual confirmation still needs Drew after login/refresh.
- GitHub still has 27 open Projects because `** Project Template **` and `U-Haul Load Planner Roadmap` remain extra boards outside the 25 expected ecosystem projects.

**Next up:**
- Refresh Leantime Kanban after login; if it still fails, capture the newest stack trace and update `scripts/leantime-hotfixes/`.
- Decide whether to archive the two extra GitHub Projects.
- Decide whether to create a dedicated `DrewBeFree/leantime-atlas` repo for durable Leantime overlays/image patches.

## 2026-06-06 01:14 EDT - Lead Desk ecosystem priority tile

**What we did:**
- Added the Lead Gen Agent Lead Desk Hub live URL to `ecosystem.json`.
- Added a top-strip `Likely Leads` tile in the internal ecosystem portal that links to `http://127.0.0.1:3027`.
- Wired the tile to read `http://127.0.0.1:8017/api/dashboard` and show the high-fit lead count when the local Lead Desk backend is running.
- Deployed the updated portal files to Atlas at `/opt/homelab-status-dashboard/ecosystem`.

**Where we stopped:**
- `http://atlas/ecosystem/` shows `3 Likely Leads` in the top dashboard strip and links to the local Lead Desk.
- The Lead Desk local backend/frontend are running on ports `8017` and `3027`.

**Next up:**
- Keep the tile dynamic once the collector/digest worker replaces the seeded review queue.

## 2026-06-06 02:05 EDT - Mobile portal navigator and priority operations links

**What we did:**
- Created branch `feat/mobile-ops-portal-links`.
- Added a real off-canvas mobile navigator to the internal ecosystem portal.
- Added first-viewport priority links for Lead Desk, AI Dashboard/Grafana, Leantime, and Hermes.
- Changed Lead Desk portal links from `127.0.0.1` to Alienware Tailscale `http://100.117.87.57:3027`.
- Changed Hermes from a broken direct `localhost:9119` phone link into a priority button that opens the Hermes details drawer and tunnel instructions.
- Deployed the updated portal files and `ecosystem.json` to Atlas.

**Where we stopped:**
- `http://atlas/ecosystem/` shows the priority links and mobile navigator.
- Browser checks confirmed the Lead Desk link points to Tailscale and Hermes opens the details drawer.
- Portal tests pass.

**Next up:**
- Keep the priority link list curated as more operator surfaces become always-on.

## 2026-06-06 02:35 EDT - Hermes mobile Tailscale proxy

**What we did:**
- Created branch `feat/hermes-mobile-proxy`.
- Set up a user-level nginx proxy on Atlas at `http://100.71.165.80:9119`.
- Kept Hermes itself bound to `127.0.0.1:9119` and forwarded to it locally.
- Added Basic Auth on the proxy and verified unauthenticated requests return `401`.
- Enabled `hermes-mobile-proxy.service` as a user systemd service; `linger=yes` is active for Drew so it can survive login sessions.
- Updated `ecosystem.json`, the internal portal Hermes priority link, and added `scripts/hermes-mobile-proxy/` runbook/templates.
- Deployed the updated internal portal files and registry to Atlas.

**Where we stopped:**
- `http://100.71.165.80:9119` returns the Hermes dashboard after Basic Auth.
- `http://atlas/ecosystem/` links Hermes directly to the Tailscale proxy.
- Tailscale Serve remains disabled at the tailnet level, so this uses user nginx instead.

**Next up:**
- Consider rotating the Basic Auth password into a password manager.
- If Tailscale Serve is later enabled, decide whether to replace the user nginx proxy with native Serve.

## 2026-06-06 02:49 EDT - Hermes mobile realtime proxy fixed

**What we did:**
- Investigated mobile Hermes repeatedly prompting for login and chat being unusable.
- Found nginx Basic Auth was challenging Safari's background realtime requests for `/api/ws`, `/api/events`, and `/api/pty`.
- Exempted those realtime endpoints from nginx Basic Auth while keeping Hermes' session-token auth and the Tailscale-only bind.
- Stripped `Origin` for those realtime endpoints so Hermes' loopback-bound WebSocket guard accepts the tokened connection forwarded by local nginx.
- Deployed the updated nginx config to Atlas and restarted `hermes-mobile-proxy.service`.

**Where we stopped:**
- WebSocket probes through `http://100.71.165.80:9119` now return `101` upgrades for `/api/events`, `/api/ws`, and `/api/pty`.
- The dashboard page still requires Basic Auth; invalid realtime tokens are rejected by Hermes without a browser Basic Auth challenge.

**Next up:**
- Reopen or hard-refresh Hermes on mobile and retry chat.
- Consider replacing the Basic Auth layer with native Tailscale Serve if tailnet Serve is enabled later.

## 2026-06-06 02:56 EDT - Hermes proxy Basic Auth password rotated

**What we did:**
- Rotated the Atlas Hermes mobile proxy Basic Auth password for user `drew`.
- Restarted `hermes-mobile-proxy.service`.
- Verified the previous generated password is rejected and the new user-provided password returns the Hermes dashboard.
- Verified the realtime `/api/events` websocket path still upgrades successfully after the rotation.

**Where we stopped:**
- Hermes mobile proxy is active at `http://100.71.165.80:9119`.
- The repo does not store the Basic Auth password or hash.

**Next up:**
- Use the updated password from the user's password manager or shared context when accessing Hermes from mobile.


## 2026-06-08 - Leantime sync receiver tracking and project visibility root cause

**What we did:**
- Confirmed Atlas has `gh` installed at `/home/drew/.local/bin/gh`; the earlier failure was a noninteractive PATH issue.
- Added a Hookify warning in the active workspace to avoid repeating PowerShell-vs-SSH syntax bugs with `ssh atlas` commands that include pipes, redirects, heredocs, shell variables, or inline `bash -lc`.
- Reviewed the Grok-built task sync receiver and created infra issue #21 for hardening the raw GitHub issue importer.
- Investigated Leantime project visibility on Atlas: Drew is role `50`, Leantime has 33 projects, Drew has 32 project memberships, and `Trading Scanner Experimental` lacks a Drew relation.
- Found root cause for the menu behavior: `Leantime\Domain\Projects\Services\Projects::getProjectHierarchyAssignedToUser()` hardcodes `accessStatus: 'assigned'`, and the menu calls that method directly.
- Created infra issue #22 for making admin/owner project lists independent from assignment rows and deciding fork vs overlay.
- Added both items to `BACKLOG.md`, pushed them to `main`, collected task-sync exports, and applied Leantime sync. The sync created 13 Infra tasks, including the two new followups.

**Where we stopped:**
- No live Leantime container source patch was applied.
- Recommended path is to stop ad hoc container edits and carry Leantime behavior changes through a fork or documented `leantime-atlas` overlay.
- Remote `main` includes the backlog and task-sync export updates through `9d6df97`.

**Next up:**
- Decide whether to create a public fork of `Leantime/leantime` or a private `leantime-atlas` overlay repo.
- Implement the admin/owner menu visibility patch in that chosen source path, then apply it to Atlas from the documented script.
- Harden the raw issue importer in `scripts/ecosystem_task_sync.py` and add duplicate-prevention tests before broad rollout.


## 2026-06-08 - Apply Leantime owner project visibility hotfix

**What we did:**
- Confirmed Drew's Leantime numeric role is `50`, which maps to `owner`; the profile "Employee Information" fields are metadata, not the app permission role.
- Confirmed the visibility bug lives in `Projects::getProjectHierarchyAssignedToUser()`, which hardcoded `accessStatus: 'assigned'` for the menu project hierarchy.
- Created infra branch `fix/leantime-owner-project-visibility`.
- Added a durable Atlas overlay under `scripts/leantime-hotfixes/`:
  - `leantime-project-visibility.patch`
  - `apply-project-visibility.sh`
  - README documentation
- Pushed the overlay to `DrewBeFree/infra` and fast-forwarded `main`.
- Applied the overlay to the live Atlas `leantime` container.
- Restarted the container, verified `Projects.php` passes `php -l`, verified the patch is present, and verified Leantime responds with the expected login redirect.
- Added a status comment to infra issue #22.

**Where we stopped:**
- Owner/admin project menu visibility is patched live on Atlas.
- Regular users still keep assignment-only menu behavior.
- Issue #22 remains open for follow-up decisions around fork vs overlay and synced/API project defaults.

**Next up:**
- Verify visually in Leantime after login that `Trading Scanner Experimental` appears for Drew without assigning Drew to the project.
- Decide whether to keep this as an infra overlay or create a dedicated Leantime fork/upstream PR.
- Harden API-created project defaults so future sync-created projects get complete `state`/`active` values.


## 2026-06-08 - Extend Leantime visibility hotfix to projects/showMy

**What we did:**
- Drew tested `http://atlas:8095/projects/showMy` and still could not see the new sync-created project.
- Found the first hotfix only covered the menu hierarchy. The `projects/showMy` route uses `Projects::getProjectsAssignedToUser()`, which still queried assigned-only projects.
- Updated the Atlas infra overlay so `getProjectsAssignedToUser()` uses `accessStatus: all` for global admin/owner roles and preserves assigned-only behavior for regular users.
- Pushed the follow-up overlay commit `0d4bc74` to `DrewBeFree/infra` and fast-forwarded `main`.
- Applied the revised overlay to the live Atlas `leantime` container, restarted Leantime, and verified both patched accessStatus code paths are present.
- Verified `/projects/showMy` returns the expected login redirect when unauthenticated.
- Added a follow-up comment to infra issue #22.

**Where we stopped:**
- Atlas Leantime now has both the menu visibility and `showMy` visibility patches applied.
- DevTools `AbortError: Transition was skipped` appears to be a frontend transition/navigation warning, not the project visibility root cause.

**Next up:**
- Drew should hard-refresh or reload `http://atlas:8095/projects/showMy` while logged in and confirm `Trading Scanner Experimental` appears.
- If it still does not show, inspect authenticated rendered HTML/API payload rather than the unauthenticated curl path.

## 2026-06-08 - Leantime CSP htmx favorite hotfix

**What we did:**
- Investigated Drew's `/projects/showMy` console errors after the Leantime owner visibility fix.
- Confirmed the favorite/unfavorite failure was a CSP problem: Leantime sent an app CSP that allowed `script-src 'unsafe-eval'`, but nginx added a second CSP header without `script-src`, so browsers fell back to `default-src` and blocked htmx JavaScript evaluation.
- Added `scripts/leantime-hotfixes/apply-csp-header.sh` to the infra repo and documented it in `scripts/leantime-hotfixes/README.md`.
- Fixed the script after the first live apply attempt showed container permission/backup-path issues; the final version backs up and validates nginx config as container root.
- Pushed commits `1e501d4` and `9a14ecb` to `DrewBeFree/infra` `main`.
- Applied the hotfix live on Atlas and verified nginx config passes.
- Verified `curl -sI http://127.0.0.1:8095/projects/showMy` now shows the nginx CSP includes `script-src 'self' 'unsafe-inline' 'unsafe-eval' unpkg.com`.
- Added the follow-up validation note to infra issue #22: https://github.com/DrewBeFree/infra/issues/22#issuecomment-4655051511

**Where we stopped:**
- Atlas Leantime has the live CSP hotfix applied.
- `DrewBeFree/infra` `main` contains the documented CSP hotfix overlay.
- The htmx `EvalError` should be fixed; the `AbortError: Transition was skipped` message may still appear as separate frontend transition noise if actions succeed.

**Next up:**
- While logged into `http://atlas:8095/projects/showMy`, favorite and unfavorite a project and confirm the CSP/htmx `EvalError` is gone.
- If `AbortError: Transition was skipped` still appears and blocks behavior, debug it separately from Leantime project visibility and CSP.
- Consider reducing duplicate CSP headers later by moving CSP ownership to one layer instead of keeping both app and nginx headers.



## 2026-06-08 - Leantime htmx View Transitions hotfix

**What we did:**
- Investigated the remaining `/projects/showMy` console error after the CSP fix: `AbortError: Transition was skipped` from htmx.
- Found Leantime 3.8.0 explicitly enables global htmx View Transitions in both `public/assets/js/app/htmx.js` and `public/dist/js/compiled-htmx.3.8.0.min.js`.
- Added `scripts/leantime-hotfixes/apply-disable-htmx-view-transitions.sh` and README documentation to the infra repo.
- Pushed `aec09e3` to disable global htmx View Transitions and `afe957d` to add a cache-busted htmx script URL because the bundle is served with a one-week cache TTL.
- Applied the hotfix live on Atlas.
- Verified the live source asset now has `window.htmx.config.globalViewTransitions = false;`.
- Verified the served compiled bundle now has `window.htmx.config.globalViewTransitions=!1`.
- Verified rendered Leantime HTML references `compiled-htmx.3.8.0.min.js?atlas=disable-vt-20260608`.
- Added the follow-up validation note to infra issue #22: https://github.com/DrewBeFree/infra/issues/22#issuecomment-4655442607

**Where we stopped:**
- Atlas Leantime has the View Transitions hotfix applied live.
- `DrewBeFree/infra` `main` contains the durable hotfix overlay.
- The browser should fetch the patched htmx bundle after a normal reload because the script URL now has a cache-busting query string.

**Next up:**
- Reload `http://atlas:8095/projects/showMy`, favorite/unfavorite a project, and confirm the `AbortError: Transition was skipped` console error is gone.
- If any favorite/unfavorite error remains, inspect the network response and console with the now-loaded `globalViewTransitions=false` bundle.



## 2026-06-08 - Confirm Leantime hotfixes merged before fork discussion

**What we did:**
- Confirmed Atlas infra checkout is clean on `main` and matches `origin/main`.
- Confirmed the recent Leantime hotfix commits are on `main`, including CSP, htmx View Transitions, and session log commits.
- Confirmed there is no active unmerged work left before discussing whether to fork Leantime.

**Where we stopped:**
- `DrewBeFree/infra` was clean on `main` at `8dff02c` before this checkpoint log commit.
- Hotfix branches still exist as branch references, but their commits are merged into `main`.

**Next up:**
- Decide whether to keep Leantime changes as infra overlays, create a private operational fork, or prepare a public fork/upstream PR path.
## 2026-06-17 - Share Codex and agent memory through Atlas

**What we did:**
- Confirmed Atlas should be the canonical source for shared agent memory/config while Alienware keeps only local GUI/runtime state.
- Seeded Atlas from the current Alienware portable Codex/agent folders: `.codex/projects`, `.codex/memories`, `.codex/rules`, `.codex/skills`, `.codex/agents`, `.codex/shared-config`, and `.agents`.
- Created an Atlas backup at `/home/drew/.codex/_pre-shared-config-backup-20260617-1938` before seeding.
- Added Syncthing folders on both machines for `codex-projects`, `codex-memories`, `codex-rules`, `codex-skills`, `codex-agents`, `codex-shared-config`, and `dot-agents`.
- Verified all seven new shared folders are idle/in-sync with zero needed items on both Alienware and Atlas.

**Where we stopped:**
- `.claude` remains synced as `claude-mem`.
- The whole `.codex` folder is intentionally not synced because it contains auth, SQLite runtime state, logs, caches, plugins, attachments, and machine-specific state.

**Next up:**
- Use `/home/drew/.codex/shared-config` as the canonical place for portable config copies, with `common/`, `windows/`, and `atlas/` variants.
- If a future tool supports config includes or explicit config-home overrides, point it directly at the Atlas-backed shared config.

## 2026-06-17 - Align Atlas Documents paths

**What we did:**
- Confirmed the organized documents structure lives at `/mnt/data/Documents` and is exposed to Windows as `\\atlas\Documents`.
- Preserved the small original `/home/drew/Documents` contents under `/home/drew/Documents.local-before-atlas-link-2026-06-17-home-documents` and copied them into `/mnt/data/Documents/_migration/2026-06-17-home-documents`.
- Replaced `/home/drew/Documents` on Atlas with a symlink to `/mnt/data/Documents` so Linux tools can use a normal home-relative Documents path.
- Mapped `I:` on Alienware to `\\atlas\Documents`.

**Where we stopped:**
- Windows should use `I:\` or `\\atlas\Documents` for the organized document library.
- `H:\Documents` does not show the symlink reliably through Samba because it points outside the home share.

**Next up:**
- If `H:\Documents` must work directly, replace the symlink with a sudo bind mount and persist it in `/etc/fstab`.

## 2026-06-17 - Push ahead repos and align Atlas workspace

**What we did:**
- Pushed the one-commit-ahead app repos from Alienware to GitHub: `ai-dog-trainer`, `recap-viewer`, `recipes`, `rv-maintenance`, and `soccer-pickup`.
- Confirmed Command Center `dev`, `main`, and `origin/main` were already the same commit, then pushed `origin/dev` forward to match.
- Fast-forwarded Atlas checkouts for the pushed app repos and fast-forwarded `recipes/dev` to `main`, then pushed `origin/dev`.
- Added a scoped Git safe-directory rule for `\\atlas\GitHub` so Alienware GUI Git tools can work against `G:\`.
- Updated active Alienware Codex/Claude config references to prefer `G:\` for repo work while leaving app state under local user config directories.
- Merged `infra/feat/morning-repo-sync-brief` into `infra/main` from a clean temporary clone, resolved the manifest/log conflicts, pushed `main`, and fast-forwarded Atlas `G:\infra`.

**Where we stopped:**
- `G:` is mapped persistently to `\\atlas\GitHub`; `H:` cannot be mapped yet because Atlas does not expose `\\atlas\drew`.
- Atlas `infra/main` is at `c16ee7f`, matching `origin/main`, with existing uncommitted Leantime/task-sync work still untouched.
- `trading-scanner-experimental` on Atlas still has dirty local work and a duplicate empty CI-trigger commit divergence, so it was intentionally left alone.

**Next up:**
- Enable a Samba home share on Atlas for `/home/drew` if we want `H:` -> `\\atlas\drew`.
- Review the remaining dirty repos on Atlas, especially `trading-scanner-experimental` and `infra` task-sync files, before pruning more Alienware copies.

## 2026-06-17 - Merge Atlas workspace manifest branch

**What we did:**
- Merged the Atlas canonical workspace branch into `main` from a clean temporary clone because the active Alienware and Atlas infra checkouts both had dirty local work.
- Resolved `repos.json` as the union of existing repos plus `yes`, `trading-scanner`, `trading-scanner-experimental`, and `luke-codex-guide`, with `/home/drew/GitHub` as the default base directory.
- Kept current `main` session history and preserved the Atlas workspace documentation and clone-manifest script from the feature branch.

**Where we stopped:**
- The merge is ready to validate and push from the temporary clone.
- `G:` is the live Alienware mapping to `\\atlas\GitHub`; `H:` cannot be mapped until Atlas exposes a home share such as `\\atlas\drew`.

**Next up:**
- Push the merge to `main`, then fast-forward the dirty local/Atlas infra checkouts later when their uncommitted work is reviewed or archived.
## 2026-06-18 (archive stale trading scanner experimental)

**What we did:**
- Removed `trading-scanner-experimental` from the active repo catalog in `repos.json`.
- Committed the catalog cleanup as `7ae8e8a` and merged it to `main` as `b69d51e`.
- Pushed infra `main` to GitHub.

**Where we stopped:**
- `DrewBeFree/infra` main is pushed at `b69d51e`.
- `trading-scanner-experimental` remains archived on GitHub and is no longer in active infra inventory.
- Other pre-existing dirty infra files were left untouched.

**Next up:**
- No immediate infra action for the archived scanner unless you want historical references cleaned from logs/docs.
## 2026-06-18 (Cloudflare-protected internal portal planning)

**What we did:**
- Confirmed the existing `infra/internal-portal` is the right private Command Center-style page for local apps, projects, Atlas services, docs, and dashboards.
- Chose Cloudflare Tunnel + Cloudflare Access as the protected hosted access path.
- Wrote and committed the design spec for a Cloudflare-protected portal, then amended it to require HTTPS protected aliases for local services such as Lead Desk, Atlas wiki, ecosystem portal, Grafana, AI Token Dashboard, Leantime, and Hermes.
- Wrote and committed the implementation plan at `docs/superpowers/plans/2026-06-18-cloudflare-protected-portal.md`.

**Where we stopped:**
- Work is on branch `feat/cloudflare-protected-portal` with commits `c7922be`, `628eaaa`, and `058bd7b`.
- No portal implementation changes have been applied yet; only spec and plan docs were committed.
- Existing unrelated dirty Leantime/task-sync files in the infra worktree were left untouched.

**Next up:**
- Choose execution mode for the implementation plan.
- Implement protected route metadata, adaptive HTTPS links, and the Cloudflare Access runbook.
- After implementation, run portal tests and set up Cloudflare routes/policies on Atlas.

## 2026-06-18 (portal baseline repair review)

**What we did:**
- Reviewed `.git/sdd/baseline-repair-report.md` and `.git/sdd/review-7a61cf1..482420a.diff`.
- Checked the one-file `ecosystem.json` repair against the Cloudflare portal constraints without rerunning tests.
- Found that `ecosystem.json` and `internal-portal/sync-links.json` now agree, but `repos.json` still lists `trading-scanner`.

**Where we stopped:**
- Review verdict is ready to report.
- Unrelated dirty worktree files were left untouched.

**Next up:**
- Decide whether to remove or explicitly archive the remaining `trading-scanner` entry in `repos.json` before continuing Cloudflare implementation.

## 2026-06-18 (trading scanner baseline re-review)

**What we did:**
- Reviewed `.git/sdd/baseline-repair-report.md` and `.git/sdd/review-7a61cf1..efb92d3-baseline-rereview.diff`.
- Confirmed the follow-up restores active `trading-scanner`, removes archived `trading-scanner-experimental` from portal registry data, and adds regression coverage plus a `sync-links.json` row.
- Used the report's passing validation evidence without rerunning tests.

**Where we stopped:**
- Review verdict is ready: spec compliance approved and task quality approved, with only minor residual notes.
- Unrelated dirty worktree files remain untouched except this required session log entry.

**Next up:**
- Continue the Cloudflare-protected portal implementation from the repaired baseline.

## 2026-06-18 (protected portal task 1 review)

**What we did:**
- Reviewed `.git/sdd/task-1-brief.md`, `.git/sdd/task-1-report.md`, and `.git/sdd/review-efb92d3..97301db-task1.diff`.
- Checked Task 1 against the Cloudflare protected-route scope without rerunning tests.
- Confirmed the change only adds `registry.protectedAccess.routes[]` metadata and matching contract coverage.

**Where we stopped:**
- Review verdict is ready: spec compliance approved and task quality approved.
- Existing unrelated dirty worktree files were left untouched except this required session log entry.

**Next up:**
- Continue with the next Cloudflare-protected portal task.

## 2026-06-18 (protected portal task 2 review)

**What we did:**
- Reviewed `.git/sdd/task-2-brief.md`, `.git/sdd/task-2-report.md`, and `.git/sdd/review-97301db..f51b81b-task2.diff`.
- Checked the adaptive protected-link implementation against the Cloudflare portal constraints without rerunning tests.
- Found that the hard-coded priority links were wired, but hosted-mode generated registry/docs/drawer links can still fall back to Atlas/Tailscale URLs or lose their target path.

**Where we stopped:**
- Review verdict is ready: spec compliance not approved and task quality not approved until the protected URL resolver handles generated links correctly.
- Existing unrelated dirty worktree files were left untouched except this required session log entry.

**Next up:**
- Fix protected URL resolution for generated registry/docs/drawer links, then continue the Cloudflare-protected portal implementation.

## 2026-06-18 (protected portal task 2 re-review)

**What we did:**
- Reviewed `.git/sdd/task-2-brief.md`, `.git/sdd/task-2-report.md`, and `.git/sdd/review-97301db..d0f8d24-task2-rereview.diff`.
- Checked the follow-up URL normalization without rerunning tests, using the implementer report evidence.
- Confirmed suffix/query/hash preservation improved, but found generated drawer/sync and some registry service links can still leave internal HTTP URLs in hosted mode.

**Where we stopped:**
- Review verdict is ready: spec compliance not approved and task quality not approved.
- Existing unrelated dirty worktree files were left untouched except this required session log entry.

**Next up:**
- Route all generated protected-service links, including sync links and alternate local/Tailscale aliases, through the protected URL resolver before continuing Task 2.

## 2026-06-18 (protected portal task 2 second re-review)

**What we did:**
- Reviewed `.git/sdd/task-2-brief.md`, `.git/sdd/task-2-report.md`, and `.git/sdd/review-97301db..e767b29-task2-rereview2.diff`.
- Checked the latest protected-link fixes without rerunning tests, using the implementer report evidence.
- Confirmed the resolver now preserves suffix/query/hash paths and covers the sync drawer Leantime project URL plus the Lead Desk `100.117.87.57` alias.
- Found remaining hosted-mode link regressions: static data-protected priority links can still drop path-specific fallbacks, and generated catalog/drawer links can still expose unmatched internal service aliases.

**Where we stopped:**
- Review verdict is ready: spec compliance not approved and task quality not approved.
- Existing unrelated dirty worktree files were left untouched except this required session log entry.

**Next up:**
- Preserve original protected-link href suffixes in `upgradeProtectedLinks()` and either normalize all protected-service aliases or filter unmatched internal URLs from hosted-mode generated links.

## 2026-06-18 (protected portal task 2 final review)

**What we did:**
- Reviewed `.git/sdd/task-2-brief.md`, `.git/sdd/task-2-report.md`, and `.git/sdd/review-97301db..0696938-task2-finalreview.diff`.
- Checked the final Task 2 protected-link implementation without rerunning tests, using the implementer report evidence.
- Confirmed the prior blockers are fixed for static path-preserving links, suffix/query/hash mapping, trailing slash handling, sync drawer Leantime links, Lead Desk aliases, and known Leantime/Hermes/Grafana/token aliases.
- Found one remaining quality issue: `http://atlas:9090` is treated as a Grafana alias even though the registry/UI identify it as Prometheus, causing hosted-mode Prometheus links to open Grafana instead.

**Where we stopped:**
- Review verdict is ready: spec compliance not approved and task quality not approved because of the Prometheus-to-Grafana link regression.
- Existing unrelated dirty worktree files were left untouched except this required session log entry.

**Next up:**
- Remove the `http://atlas:9090` Grafana alias and either add a real protected Prometheus route or suppress/filter that unmatched internal Prometheus link in hosted mode.

## 2026-06-18 (protected portal task 2 approval check)

**What we did:**
- Reviewed `.git/sdd/task-2-brief.md`, `.git/sdd/task-2-report.md`, and `.git/sdd/review-97301db..e86e328-task2-approvedcheck.diff`.
- Checked the updated Task 2 fix without rerunning tests, using the implementer report evidence.
- Confirmed the previous blockers are fixed, including static path-preserving links, suffix/query/hash and trailing slash handling, sync drawer Leantime links, protected service aliases, and Prometheus routing.

**Where we stopped:**
- Review verdict is ready: spec compliance approved and task quality approved.
- Existing unrelated dirty worktree files were left untouched except this required session log entry.

**Next up:**
- Continue with the next Cloudflare-protected portal task or Cloudflare Tunnel/Access runbook wiring.

## 2026-06-18 (protected portal task 3 review)

**What we did:**
- Reviewed `.git/sdd/task-3-brief.md`, `.git/sdd/task-3-report.md`, and `.git/sdd/review-e86e328..e5d8455-task3.diff`.
- Checked the Cloudflare Access runbook, README hosted-route notes, and docs coverage test without rerunning tests.
- Confirmed the runbook documents current protected routes, keeps origins internal, preserves the Tailscale fallback, and contains no committed secrets.

**Where we stopped:**
- Review verdict is ready: spec compliance approved and task quality approved.
- Existing unrelated dirty worktree files were left untouched except this required session log entry.

**Next up:**
- Continue with any remaining Cloudflare Tunnel/Access setup or deployment validation work.

## 2026-06-18 (Cloudflare-protected internal portal complete)

**What we did:**
- Implemented Cloudflare Access route metadata in `ecosystem.json` for the private portal and local operator surfaces.
- Updated `internal-portal` so protected hosted mode rewrites priority, registry, docs, drawer, sync, and service links to HTTPS Cloudflare aliases while local/Tailscale mode keeps Atlas fallbacks.
- Added protected routes for Portal, Wiki, Lead Desk, Grafana, Prometheus, AI Token Dashboard, Leantime, and Hermes.
- Added `docs/runbooks/cloudflare-protected-internal-portal.md` and README notes with no-secrets Cloudflare Tunnel/Access setup guidance.
- Repaired stale portal baseline data so active `trading-scanner` remains tracked while archived `trading-scanner-experimental` stays removed.
- Verified `node --test internal-portal/portal.test.mjs`, `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, `python -m json.tool ecosystem.json > $null`, and `git diff --check`.

**Subagents used:**
- Euclid: repaired the initial portal baseline test data.
- Franklin: reviewed the first baseline repair and found `trading-scanner` was removed too broadly.
- Leibniz: restored active `trading-scanner` and kept only archived experimental data removed.
- Epicurus: re-reviewed the baseline repair and approved it with a minor note about missing planning links.
- Erdos: implemented Task 1 protected route registry metadata and tests.
- Boole: reviewed Task 1 and approved it.
- Einstein: implemented Task 2 initial adaptive protected links.
- Heisenberg, Archimedes, Ramanujan, Maxwell, Russell: reviewed Task 2 iterations and found resolver, alias, sync-link, and Prometheus-routing issues.
- Mencius, Carson, Kepler, Fermat: fixed Task 2 protected URL resolver, aliases, sync drawer links, path preservation, and Prometheus routing.
- Lovelace: implemented Task 3 Cloudflare Access runbook and README notes.
- Godel: reviewed Task 3 and approved it.
- Herschel: performed the final whole-branch review and found the portal self-link and Prometheus quick-action issues.
- Beauvoir: fixed final-review findings for portal self-links and Prometheus action labels.

**Where we stopped:**
- Branch `feat/cloudflare-protected-portal` contains the implementation and docs through commit `2c70021` plus this final session-log entry.
- The Cloudflare config itself has not been created in the Cloudflare dashboard or installed on Atlas yet.
- Existing unrelated dirty infra files were left untouched.

**Next up:**
- Create the Cloudflare Tunnel and Access policies from `docs/runbooks/cloudflare-protected-internal-portal.md`.
- Deploy/refresh the internal portal on Atlas, then verify unauthenticated hosted access shows Cloudflare Access and authenticated access reaches the portal/services.

## 2026-06-18 (final protected portal branch review)

**What we did:**
- Reviewed `.git/sdd/review-884450a..8c9f248-final.diff` and the live branch diff for `feat/cloudflare-protected-portal`.
- Checked protected route metadata, hosted-mode URL rewriting, Cloudflare runbook notes, trading scanner registry state, and secret exposure risk.
- Confirmed one Important hosted-mode portal link gap and one Minor Prometheus quick-link labeling issue.

**Where we stopped:**
- Final review findings are ready to report.
- Existing unrelated dirty infra files were left untouched except this required session-log entry.

**Next up:**
- Add the Atlas root portal alias or prefer `/ecosystem/` for generated portal links.
- Preserve the Prometheus quick action label after protected URL rewriting.

## 2026-06-18 (private Command Center launcher)

**What we did:**
- Added `internal-portal/launcher.html` as a distinct private Command Center-style front door for daily Atlas/local access.
- Made Atlas local tools prominent: Lead Desk, Atlas Wiki, Ecosystem Map, Grafana, Prometheus, AI Token Dashboard, Leantime, Hermes, Trading Scanner, and the old status dashboard.
- Added protected hosted link targets for the launcher, including `scanner.drewbefree.com` and `portal.drewbefree.com/status/`, so hosted mode does not leave Atlas-only links clickable.
- Added a top-level `Launcher` link from the existing ecosystem portal nav.
- Updated the Cloudflare runbook and portal README so `https://portal.drewbefree.com/` is the intended launcher front door and `/ecosystem/` remains the deeper registry/map.
- Added portal tests for the launcher content and hosted-mode link rewriting.
- Verified `node --test internal-portal/portal.test.mjs`, `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, `python -m json.tool ecosystem.json > $null`, and `git diff --check`.

**Subagents used:**
- Schrodinger: reviewed the launcher commit, found two hosted-mode Atlas-only shortcut regressions, then re-reviewed the fix and approved it.

**Where we stopped:**
- Branch `feat/cloudflare-protected-portal` includes commit `6e208d7` for the private launcher.
- Local preview is available at `http://127.0.0.1:8765/internal-portal/launcher.html`.
- Cloudflare Tunnel/Access routes still need to be created on Atlas/Cloudflare before the hosted URLs work.
- Existing unrelated dirty Leantime/task-sync files were left untouched.

**Next up:**
- Deploy/refresh `internal-portal/` on Atlas so `http://atlas/ecosystem/launcher.html` is available there.
- Configure the Cloudflare routes and Access policy from `docs/runbooks/cloudflare-protected-internal-portal.md`.
- Point or route `https://portal.drewbefree.com/` to the launcher and verify the protected aliases after authentication.

## 2026-06-18 (launcher push and phone access handoff)

**What we did:**
- Confirmed the local launcher preview is at `http://127.0.0.1:8765/internal-portal/launcher.html`.
- Clarified phone access: use `http://atlas/ecosystem/launcher.html` from a Tailscale-connected phone after Atlas deploy, and use `https://portal.drewbefree.com/` after Cloudflare Tunnel/Access is configured.
- Prepared the protected portal branch for push/merge while leaving unrelated Leantime/task-sync worktree files untouched.

**Subagents used:**
- None in this handoff step.

**Where we stopped:**
- Branch `feat/cloudflare-protected-portal` contains the private launcher and protected route docs.

**Next up:**
- Push `feat/cloudflare-protected-portal`, merge it into `main`, push `main`, then deploy/refresh Atlas portal assets.

## 2026-06-18 (Cloudflare setup discovery)

**What we did:**
- Checked Atlas Cloudflare state and confirmed `cloudflared` is installed, current at version `2026.6.0`, and running as the user service `cloudflared.service`.
- Confirmed the active tunnel is `answering-agent` (`188e5c59-c931-49a2-84c9-6646aadcd3c9`) and currently only routes `api.kybernet.tech`.
- Confirmed Atlas local origins for the launcher, ecosystem, wiki, Grafana, Prometheus, scanner, token dashboard, Leantime, Hermes, and Lead Desk; Lead Desk is reachable via Atlas's Tailscale IP rather than `127.0.0.1`.
- Confirmed `drewbefree.com` is still using Namecheap nameservers (`dns1.registrar-servers.com`, `dns2.registrar-servers.com`), so `portal.drewbefree.com` cannot be protected by Cloudflare Access until the domain is onboarded to Cloudflare or we use an already-Cloudflare-managed domain.
- Queried Prometheus and confirmed 8/8 scrape targets are up: benchmarks, cAdvisor, IPMI, node exporter, NVIDIA GPU, Ollama, Prometheus, and SMART disk exporter.

**Subagents used:**
- None.

**Where we stopped:**
- No Atlas origins were exposed through Cloudflare. The active `cloudflared` config was left unchanged.
- Attempting to route `*.drewbefree.com` with the existing Kybernet Cloudflare cert created wrong `*.drewbefree.com.kybernet.tech` DNS records; those should be deleted from the Kybernet Cloudflare DNS page.

**Next up:**
- Choose whether to migrate `drewbefree.com` DNS to Cloudflare for `https://portal.drewbefree.com/`, or use `portal.kybernet.tech`/related Kybernet hostnames for the protected portal.
- After the domain choice, create the Cloudflare Access self-hosted app/policy before activating tunnel ingress to Atlas origins.

## 2026-06-18 (DrewBeFree DNS migration checklist)

**What we did:**
- Provided a step-by-step checklist for moving `drewbefree.com` DNS from Namecheap nameservers to Cloudflare while preserving the public GitHub Pages command center and app subdomains.

**Subagents used:**
- None.

**Where we stopped:**
- No DNS changes were made in this step.

**Next up:**
- In Cloudflare, add `drewbefree.com`, import/copy existing GitHub Pages records, then update Namecheap nameservers once the record list is verified.

## 2026-06-18 (Cloudflare access scope checkpoint)

**What we did:**
- Confirmed Namecheap nameserver migration is propagating to Cloudflare nameservers.
- Verified `drewbefree.com`, `www`, and several public app subdomains still resolve to GitHub Pages.
- Added the missing deferred public CNAMEs and accidental Kybernet-route cleanup to `BACKLOG.md`.
- Clarified that `portal.drewbefree.com` should not expose Atlas until a Cloudflare Access policy allows only Drew's approved email identity.

**Subagents used:**
- None.

**Where we stopped:**
- `portal.drewbefree.com` is not yet active for the Atlas origin.
- The existing Atlas `cloudflared` certificate/config is still associated with the Kybernet tunnel route state and needs DrewBeFree-zone routing/Access to be completed carefully.

**Next up:**
- In Cloudflare Zero Trust, create the `portal.drewbefree.com` self-hosted Access app and allow only Drew's email.
- After Access is active, update Atlas `cloudflared` ingress for `portal.drewbefree.com` to `http://127.0.0.1/ecosystem/launcher.html` and restart the user service.

## 2026-06-18 (Cloudflare protected portal wired)

**What we did:**
- Created the Cloudflare Access self-hosted app `DrewBeFree Private Portal` for `portal.drewbefree.com`.
- Attached the `Allow Drew only` Access policy, verified it includes only `drewbefree@gmail.com`, and corrected the app destination from the accidental apex `drewbefree.com` to `portal.drewbefree.com`.
- Added the DrewBeFree DNS record `portal.drewbefree.com` as a proxied Tunnel record for the `answering-agent` tunnel.
- Updated Atlas `cloudflared` ingress to route `portal.drewbefree.com` to `http://127.0.0.1`, preserved `api.kybernet.tech`, validated the config, backed it up, and restarted the user service.
- Updated the internal portal deploy redirect so `http://atlas/` and the protected portal root land on `/ecosystem/launcher.html`.
- Deployed the updated portal redirect on Atlas.
- Verified unauthenticated `https://portal.drewbefree.com/` redirects to Cloudflare Access login and public `https://drewbefree.com/` still returns GitHub Pages `200`.
- Verified `node --test internal-portal/portal.test.mjs`, `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, and `git diff --check`.

**Subagents used:**
- None.

**Where we stopped:**
- `portal.drewbefree.com` is protected by Cloudflare Access and routes to Atlas through the `answering-agent` tunnel.
- Atlas `cloudflared` backup was saved as `/home/drew/.cloudflared/config.yml.bak-20260618203837`.
- Public DrewBeFree apex remains DNS-only/GitHub Pages and is not protected by the private portal Access app.
- Existing unrelated Leantime/task-sync worktree files were left untouched.

**Next up:**
- Log in through Cloudflare Access from phone/browser and confirm the hosted launcher loads after the one-time email approval flow.
- Add the remaining protected hostnames (`wiki`, `leads`, `grafana`, `prometheus`, `tokens`, `planning`, `hermes`, `scanner`) when ready.
- Clean up the accidental Kybernet-zone `*.drewbefree.com.kybernet.tech` DNS records from the earlier CLI routing attempt.

## 2026-06-18 (Cloudflare Lead Desk route wired)

**What we did:**
- Investigated `leads.drewbefree.com` returning browser DNS failure after the protected portal login worked.
- Confirmed Lead Desk is running on Atlas at `100.71.165.80:3027` and returns `200` with `Host: leads.drewbefree.com`.
- Added `leads.drewbefree.com` as a second public hostname on the existing `DrewBeFree Private Portal` Cloudflare Access app, still protected by the `Allow Drew only` policy.
- Added the DrewBeFree DNS record `leads.drewbefree.com` as a proxied Tunnel record for the `answering-agent` tunnel.
- Updated Atlas `cloudflared` ingress to route `leads.drewbefree.com` to `http://100.71.165.80:3027`, validated the config, backed it up, and restarted the user service.
- Flushed the local Windows DNS resolver cache after it held a stale NXDOMAIN result.
- Verified `https://leads.drewbefree.com/` loads the Surf the Webb Lead Desk after Cloudflare Access.

**Subagents used:**
- None.

**Where we stopped:**
- `portal.drewbefree.com` opens the private launcher after Access login.
- `leads.drewbefree.com` opens Lead Desk after Access login.
- Atlas `cloudflared` backup was saved as `/home/drew/.cloudflared/config.yml.bak-20260618235043-leads`.
- Existing unrelated Leantime/task-sync worktree files were left untouched.

**Next up:**
- Wire the remaining launcher aliases (`wiki`, `grafana`, `prometheus`, `tokens`, `planning`, `hermes`, `scanner`) with Access, DNS, and ingress rules.
- Clean up the accidental Kybernet-zone `*.drewbefree.com.kybernet.tech` DNS records from the earlier CLI routing attempt.

## 2026-06-19 (launcher live state + alias prep)

**What we did:**
- Added live state indicators to the private Command Center launcher: Lead Desk now shows high-fit, draft-ready, and manual-reply counts; Grafana now shows `UP`/`DOWN`.
- Verified the deployed Atlas launcher renders Lead Desk as `5 high / 16 drafts` and Grafana as `UP` using the PNG beacon fallback when the browser cannot read Grafana `/api/health` because of CORS.
- Updated Atlas `cloudflared` ingress for the pending protected aliases: `wiki`, `grafana`, `prometheus`, `tokens`, `planning`, `hermes`, and `scanner`.
- Added a path-specific `leads.drewbefree.com/api/.*` ingress rule to route Lead Desk dashboard JSON to `http://100.71.165.80:8017` before the Lead Desk frontend route.
- Backed up the previous Atlas tunnel config as `/home/drew/.cloudflared/config.yml.bak-20260619001128-protected-aliases`, validated the new config, and restarted `cloudflared`.
- Documented the live indicator endpoints, required Cloudflare CNAME records, and Access-before-DNS rule in the portal README and Cloudflare runbook.
- Marked Poker and AI Dog Trainer as hidden from the public Command Center source of truth.
- Removed Poker, AI Dog Trainer, and stale UHaul visibility from the public Command Center pages/docs.
- Verified `node --test internal-portal/portal.test.mjs`, `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, and `git diff --check`.

**Subagents used:**
- None.

**Where we stopped:**
- `http://atlas/ecosystem/launcher.html` is deployed and shows the live Lead Desk and Grafana signals.
- Atlas ingress is ready for the remaining protected aliases.
- DrewBeFree DNS still returns NXDOMAIN for `wiki`, `grafana`, `prometheus`, `tokens`, `planning`, `hermes`, and `scanner` because Cloudflare dashboard automation could not type into the DNS form and the local `cloudflared` cert still creates records in the Kybernet zone.

**Next up:**
- In Cloudflare, add the remaining hostnames to the Drew-only Access application, then create proxied CNAME/Tunnel records pointing each hostname at `188e5c59-c931-49a2-84c9-6646aadcd3c9.cfargotunnel.com`.
- Re-test from iPad after DNS is active: `scanner.drewbefree.com`, `grafana.drewbefree.com`, `prometheus.drewbefree.com`, `tokens.drewbefree.com`, `planning.drewbefree.com`, `hermes.drewbefree.com`, and `wiki.drewbefree.com`.
- Clean up accidental Kybernet-zone records like `scanner.drewbefree.com.kybernet.tech` when convenient.

## 2026-06-19 (launcher signal hostname fix)

**What we did:**
- Diagnosed why the launcher screenshot showed Lead Desk `OFFLINE` and Grafana `DOWN`: the page was reachable, but the status widgets were hardcoded to fetch `http://atlas:8017` and `http://atlas:3001`, which fails from clients that open the launcher through another Atlas/Tailscale hostname or IP.
- Updated local-mode signal endpoints to use the current browser hostname, so `http://<current-host>/ecosystem/launcher.html` fetches Lead Desk from `http://<current-host>:8017/api/dashboard` and Grafana from `http://<current-host>:3001/api/health`.
- Added a regression test covering the IP/Tailscale-host case.
- Deployed the fix to Atlas and verified `node --test internal-portal/portal.test.mjs` and `git diff --check`.

**Subagents used:**
- None.

**Where we stopped:**
- The Atlas launcher no longer depends on the literal `atlas` hostname for local live indicators.
- The in-app browser could not reach `http://100.117.87.57/ecosystem/launcher.html` on port 80, so that specific IP route appears unavailable from this machine; the code now follows whichever reachable hostname/IP is used to open the launcher.

**Next up:**
- Open the launcher from iPad using the reachable Atlas/Tailscale portal URL and refresh; the indicators should populate when that hostname can reach ports `8017` and `3001`.

## 2026-06-19 (hosted launcher same-origin signals)

**What we did:**
- Diagnosed the hosted launcher console error: `portal.drewbefree.com` was fetching live state from separate Cloudflare Access apps (`leads.drewbefree.com` / `grafana.drewbefree.com`), which redirected to the Access login host and got blocked by browser CORS.
- Updated hosted launcher signal endpoints to stay same-origin on `https://portal.drewbefree.com/api/dashboard` and `https://portal.drewbefree.com/api/health`; local/Tailscale mode still follows the current Atlas hostname.
- Added a regression test proving hosted signal endpoints stay same-origin for Cloudflare Access.
- Added Atlas `cloudflared` path routes for `portal.drewbefree.com/api/dashboard` to Lead Desk API and `portal.drewbefree.com/api/health` to Grafana before the portal catch-all.
- Deployed the refreshed launcher to Atlas and verified the tunnel ingress matcher plus both local origins.
- Verified `node --test internal-portal/portal.test.mjs` and `git diff --check`.

**Subagents used:**
- None.

**Where we stopped:**
- The hosted portal is deployed with same-origin live-state calls; a hard refresh of `https://portal.drewbefree.com/` should stop the CORS login redirect noise and let Lead Desk/Grafana cards populate after Access login.
- Atlas `cloudflared` backup for this route change was saved as `/home/drew/.cloudflared/config.yml.bak-20260619010255-portal-signal-api`.

**Next up:**
- Re-check the portal from the browser/iPad after refresh.
- Finish the remaining protected alias DNS/Access records for `wiki`, `grafana`, `prometheus`, `tokens`, `planning`, `hermes`, and `scanner`.

## 2026-06-19 (private apex and public resume pivot)

**What we did:**
- Decided to make the public DrewBeFree Command Center private too and move the intentionally public professional surface to a future resume page.
- Added `drewbefree.com` to the existing Cloudflare Access app `DrewBeFree Private Portal`, still using the `Allow Drew only` policy.
- Turned Cloudflare proxy on for all four apex GitHub Pages A records so Access can challenge before GitHub Pages serves the Command Center.
- Turned Cloudflare proxy on for the `www.drewbefree.com` CNAME; it currently redirects toward the protected apex.
- Verified unauthenticated `https://drewbefree.com/` returns a Cloudflare Access login redirect instead of a GitHub Pages `200`.
- Documented the new private-apex/public-resume split in the Cloudflare runbook and backlog.

**Subagents used:**
- None.

**Where we stopped:**
- `drewbefree.com` is protected by Cloudflare Access.
- `www.drewbefree.com` is proxied and redirects toward the apex, but Cloudflare did not persist it as a separate Access app destination in the same app.
- `resume.drewbefree.com` has not been created yet; it is the intended public replacement surface.

**Next up:**
- Create and publish the public resume page, likely at `resume.drewbefree.com`.
- Add `www.drewbefree.com` as an explicit Access destination using Cloudflare custom-hostname input or a separate Access app if needed.

## 2026-06-19 (Hermes Cloudflare WebSocket fix)

**What we did:**
- Investigated Hermes chat console failures on `https://hermes.drewbefree.com/` where `/api/ws`, `/api/events`, and `/api/pty` WebSockets failed and the UI showed the events feed disconnected.
- Confirmed the same Hermes session token returned `101 Switching Protocols` through the Tailscale user nginx proxy at `http://100.71.165.80:9119`, while the Cloudflare-facing system nginx shim at `127.0.0.1:9120` returned `401` because it lacked the realtime proxy headers/Origin handling.
- Updated live Atlas `cloudflared` ingress so `hermes.drewbefree.com` routes to `http://100.71.165.80:9119` instead of `http://127.0.0.1:9120`, validated the tunnel config, and restarted `cloudflared.service`.
- Updated `ecosystem.json`, `internal-portal/portal.test.mjs`, and `docs/runbooks/cloudflare-protected-internal-portal.md` to document the Tailscale nginx proxy as Hermes' protected origin.
- Verified `cloudflared` matches `https://hermes.drewbefree.com/api/ws` to `http://100.71.165.80:9119`, the configured origin returns `101 Switching Protocols`, and `cloudflared.service` is active.
- Ran `node --test internal-portal/portal.test.mjs`, `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, and `git diff --check` successfully.
- Committed `bf87684` (`fix: route hermes access through websocket proxy`), merged it to `main`, and pushed `origin/main`.

**Where we stopped:**
- Atlas live tunnel routing and the infra repo source of truth now agree: Hermes' protected hostname uses the working WebSocket-aware nginx proxy at `100.71.165.80:9119`.
- The infra repo is on `main` at `bf87684`; unrelated untracked Leantime/task-sync files remain untouched.

**Next up:**
- Hard refresh `https://hermes.drewbefree.com/` after Cloudflare Access login and retry chat; the events feed should reconnect.
- If the browser still shows stale failures, sign out/in of Cloudflare Access or open a fresh private window to rule out cached dashboard state.

## 2026-06-19 (Hermes chat confirmed working)

**What we did:**
- Confirmed from Drew that Hermes chat is working after the Cloudflare WebSocket route fix.
- Updated status to close the retry/refresh follow-up from the prior Hermes entry.

**Where we stopped:**
- `https://hermes.drewbefree.com/` is usable for chat through Cloudflare Access.
- Atlas live tunnel routing remains pointed at the WebSocket-aware Hermes proxy at `http://100.71.165.80:9119`.

**Next up:**
- No immediate Hermes follow-up; monitor normally.

## 2026-06-20 (Hermes UI WebSocket 9120 regression)

**What we did:**
- Diagnosed recurring Hermes UI WebSocket failures on `https://hermes.drewbefree.com/` for `/api/ws`, `/api/events`, and `/api/pty`.
- Confirmed live Atlas `cloudflared` had drifted back to routing `hermes.drewbefree.com` through the system nginx shim at `http://127.0.0.1:9120`.
- Confirmed the `9120` shim forwarded browser `Origin: https://hermes.drewbefree.com`, causing Hermes' loopback WebSocket guard to reject upgrades before accepting the socket.
- Attempted to patch the `9120` nginx shim directly, but noninteractive sudo is unavailable from Codex.
- Restarted the user-owned WebSocket-aware `hermes-mobile-proxy.service` at `http://100.71.165.80:9119`.
- Updated `/home/drew/.cloudflared/config.yml` so `hermes.drewbefree.com` routes to `http://100.71.165.80:9119` again, backed it up, validated ingress, and restarted `cloudflared.service`.
- Verified the configured Cloudflare ingress rule matches `https://hermes.drewbefree.com/api/ws` to `http://100.71.165.80:9119` and the origin returns `101 Switching Protocols` for a fresh Hermes UI WebSocket token.

**Where we stopped:**
- `cloudflared.service` and `hermes-mobile-proxy.service` are active on Atlas.
- Atlas tunnel config backup: `/home/drew/.cloudflared/config.yml.bak-20260620005454-hermes-9119`.
- The system nginx `9120` shim still lacks `proxy_set_header Origin "";`, but it is no longer the Cloudflare origin for Hermes.

**Next up:**
- Hard refresh `https://hermes.drewbefree.com/chat` after Cloudflare Access login and retry Hermes chat.
- Later, either remove the stale `9120` shim from the path permanently or patch it with sudo so it also strips `Origin` for Hermes WebSocket routes.

## 2026-06-20 (Hermes venv/certifi reconnect repair)

**What we did:**
- Diagnosed Hermes reconnect failure: `agent init failed` because `certifi` pointed at a missing CA bundle under the old `/home/drew/.hermes/hermes-agent/venv` path.
- Confirmed the running dashboard/gateway processes were still using the old deleted `venv`, while the current Hermes checkout uses `/home/drew/.hermes/hermes-agent.full/.venv`.
- Reinstalled Hermes into the current `.venv` with `pip install -e .`, restoring `certifi`, `openai`, `httpx`, `pyyaml`, and the rest of the runtime dependencies.
- Repointed `/home/drew/.local/bin/hermes` from the deleted `venv` to `/home/drew/.hermes/hermes-agent/.venv/bin/hermes`.
- Repointed `~/.config/systemd/user/hermes-gateway.service` from the deleted `venv` to `/home/drew/.hermes/hermes-agent/.venv` and reloaded user systemd.
- Restarted `hermes-gateway.service` and force-stopped/restarted the stuck old `hermes-dashboard.service` process.
- Verified `hermes status` works, the dashboard API responds, Cloudflare still routes Hermes to `http://100.71.165.80:9119`, all Hermes-related services are active, and `/api/ws` returns `101 Switching Protocols` through the active proxy.

**Where we stopped:**
- Hermes dashboard and gateway are running from `.venv`, not the deleted `venv`.
- Wrapper backup: `/home/drew/.local/bin/hermes.bak-20260620011807-venv-path`.
- Gateway service backup: `/home/drew/.config/systemd/user/hermes-gateway.service.bak-20260620011807-venv-path`.

**Next up:**
- Reconnect in the Hermes UI. If a browser tab was open during the restart, hard refresh first so it gets a fresh dashboard session token.
- Later, clean up or patch the stale system nginx `9120` shim so it cannot become the broken Hermes path again.

## 2026-06-20 (Hermes 502 after Gemini Kanban attempt)

**What we did:**
- Investigated `https://hermes.drewbefree.com/` returning 502 Bad Gateway after a Gemini session tried to fix the Kanban dashboard issue.
- Found Cloudflare still routed Hermes to `http://100.71.165.80:9119`, but `hermes-mobile-proxy.service` was inactive, so Cloudflare got connection refused.
- Found `hermes-dashboard.service` was crash-looping because a manual `hermes dashboard` child process launched under the Gemini/Hermes session owned `127.0.0.1:9119`.
- Stopped the dashboard service loop, killed only the rogue manual dashboard process, restarted the managed `hermes-dashboard.service`, and restarted `hermes-mobile-proxy.service`.
- Hardened `hermes-mobile-proxy.service` from `Restart=on-failure` to `Restart=always` so a clean nginx exit does not leave Cloudflare without an origin.
- Verified local `/api/status` returns 200, tailnet `/api/status` returns 200, Cloudflare ingress still matches Hermes to `http://100.71.165.80:9119`, and `/api/ws` returns `101 Switching Protocols` through the active proxy.
- Checked the Hermes checkout: Gemini did not leave tracked application source diffs, but it did leave `package-lock.json` modified and an untracked nested `daily-planner/` repo. These were not removed or reverted yet.

**Where we stopped:**
- `hermes-dashboard.service`, `hermes-mobile-proxy.service`, `cloudflared.service`, and `hermes-gateway.service` are active.
- Port `127.0.0.1:9119` is owned by the managed dashboard service; port `100.71.165.80:9119` is owned by the user nginx mobile proxy.
- Mobile proxy service backup: `/home/drew/.config/systemd/user/hermes-mobile-proxy.service.bak-20260620044424-restart-always`.

**Next up:**
- Hard refresh `https://hermes.drewbefree.com/` and confirm the dashboard loads.
- Clean up Gemini's dirty Hermes checkout separately: decide whether to restore `package-lock.json` and remove/move the untracked nested `daily-planner/` directory.
- Resume Kanban debugging only after the dashboard is stable.

## 2026-06-20 (Hermes Kanban 404 dependency repair)

**What we did:**
- Investigated Hermes UI errors where `/api/plugins/kanban/board`, `/boards`, and `/config` returned 404 while `/api/auth/me` returned 401.
- Confirmed the dashboard session token was present and `/api/dashboard/plugins` discovered the Kanban dashboard plugin.
- Reproduced the backend mount failure by importing `plugins/kanban/dashboard/plugin_api.py` in the active Hermes venv; FastAPI refused to register routes because `python-multipart` was missing for `File`/`Form` endpoints.
- Installed `python-multipart==0.0.32` into `/home/drew/.hermes/hermes-agent.full/.venv` and restarted `hermes-dashboard.service`.
- Verified the exact Kanban endpoints now return 200 with the dashboard session token, while `/api/auth/me` still returns 401 in the current `auth_required=false` mode.
- Verified `hermes-dashboard.service`, `hermes-mobile-proxy.service`, `cloudflared.service`, and `hermes-gateway.service` are active, and the tailnet proxy returns 200 for `/api/status`.

**Where we stopped:**
- Hermes Kanban API routes are mounted and responding on the live Atlas dashboard.
- The live venv contains `python-multipart`, but the Hermes checkout still has unrelated Gemini leftovers: modified `package-lock.json` and untracked nested `daily-planner/`.

**Next up:**
- Hard refresh `https://hermes.drewbefree.com/kanban` and retry the board.
- For a more permanent upstream fix, add `python-multipart` to Hermes' declared Python dependencies so a fresh venv does not lose the Kanban API.
- Clean up Gemini's unrelated dirty checkout separately when ready.

## 2026-06-20 (Hermes analytics token sanity check)

**What we did:**
- Investigated whether the Hermes Analytics screenshot showing 13.1M 30-day tokens and 1.4M input tokens on Jun 20 was plausible.
- Confirmed `/api/analytics/usage` directly sums `input_tokens`, `output_tokens`, `cache_read_tokens`, `reasoning_tokens`, session count, and API-call count from `/home/drew/.hermes/state.db`.
- Queried raw `sessions` rows for Jun 20 without printing message content.
- Found Jun 20 totals in `state.db`: 8 sessions, 1,420,759 input tokens, 29,769 output tokens, 13,758,765 cache-read tokens, and 207 API calls.
- Found the Jun 20 spike is dominated by session `20260620_022419_2501ef`, with 1,179,996 input tokens, 28,428 output tokens, 13,362,377 cache-read tokens, 186 API calls, 208 tool calls, and 437 message rows between 06:25 and 08:45 UTC.
- Read the Codex app-server usage mapping: Hermes increments session totals from Codex `thread/tokenUsage/updated` `last` usage notifications once per API call.

**Where we stopped:**
- The chart matches Hermes' stored aggregate data, but it is best interpreted as cumulative provider/API token accounting across many calls, not unique human-entered text.
- The chart's visible input/output bars exclude the much larger `cache_read_tokens` bucket, so the terminology can be misleading.

**Next up:**
- If the analytics still feel wrong, inspect a raw Codex app-server `thread/tokenUsage/updated` stream to confirm whether `last` is truly per-call/turn rather than cumulative.
- Consider updating the Analytics UI to show cache-read tokens and label token categories more clearly.
---
## Merged from older /home/drew/infra/ copy (2026-06-08 snapshot)
## 2026-06-08 23:xx â€” Complete raw issue import for experimental + Leantime connectivity

**What we did:**
- Fixed Leantime connectivity: updated /home/drew/services/leantime/docker-compose.yml to publish port on 127.0.0.1:8095 (in addition to Tailscale 100.71.165.80:8095) and restarted the container. Verified curl to both endpoints returns 302 from the host.
- Fixed Python heredoc in the import step to use fallback `repo_full = "${{ github.event.client_payload.source_repo || 'DrewBeFree/trading-scanner-experimental' }}"` (so manual `workflow_dispatch` runs also work; the unpack error on split was because client_payload is absent in manual triggers).
- Fixed `addProject` call in the heredoc to include `"clientId": None, "state": 1, "type": "project"` (matching the logic in ecosystem_task_sync.py); this resolved the "Undefined array key 'clientId'" / server error on project creation.
- Minor: fixed heredoc indentation in scheduled section to resolve YAML syntax error on GITHUB_TOKEN line; added no-op comment change to force re-registration of workflow_dispatch after syntax issues.
- All changes committed and pushed to DrewBeFree/infra@main (recent commits: clientId fix, source_repo fallback, heredoc indent, etc.).
- The trigger yml in trading-scanner-experimental was previously updated to canonical (full `${{ github.repository }}` in payload) and committed.
- Manual "Run workflow" (workflow_dispatch on main) on the receive-task-sync now executes the raw import: fetches issues via DISPATCH_PAT, auto-creates Leantime project "Trading Scanner Experimental" if missing, creates/updates tickets with gh-issue: markers + GitHub link. The latest run (27173262549) reached "Fetched 13 issues", "Created Leantime project Trading Scanner Experimental", and the "Issue import complete" print without the previous errors.

**Where we stopped:**
- The core "import all open GitHub issues from experimental into Leantime" path is now functional (via manual trigger; automatic via issue edits should work when a repository_dispatch arrives and the atlas runner is available).
- The "Run ecosystem task sync for the triggering repo" part (BACKLOG-driven + GitHub projects sync) still fails in places: GitHub GraphQL for projects requires 'read:project' scope on infra's DISPATCH_PAT; Leantime calls in that path can still hit intermittent connection issues (though the raw import now succeeds).
- Runner (atlas) is online and picking up jobs; the temp `|| workflow_dispatch` + default repo in the import step (and env writing in steps) is still present to support manual testing.
- No new commit needed for the yml (already in recent main commits); untracked files in infra are unrelated (freshness scripts etc.).

**Next up:**
- Update the DISPATCH_PAT secret in DrewBeFree/infra to include the 'read:project' scope (for the GitHub Projects sync in the ecosystem steps).
- Test the automatic path: edit an issue in DrewBeFree/trading-scanner-experimental and confirm a fresh receive run + successful import in Leantime.
- (Optional) Clean up the temporary workflow_dispatch support in the import step once automatic dispatches are reliable.
- Re-run `/log-session` or manually append to infra/SESSION_LOG.md and the app's if desired.
- User can now verify the project "Trading Scanner Experimental" and the imported tickets (with gh-issue markers) exist in Leantime.

## 2026-06-08 17:56 â€” Fix raw issue import 404 for experimental

**What we did:**
- Root cause: receive-task-sync.yml used ${{ secrets.GITHUB_TOKEN }} (infra-repo scoped only) for the inline "Import ALL GitHub issues" python and the dispatch/scheduled sync steps; github_request to /repos/DrewBeFree/trading-scanner-experimental/... (and fetch_issues etc.) returned 404.
- Updated receive-task-sync.yml: all GITHUB_TOKEN envs now ${{ secrets.DISPATCH_PAT || secrets.GITHUB_TOKEN }}; dispatch + scheduled run blocks now write /tmp/task-sync/github.env + leantime.env from the 1P-loaded values + PAT at runtime, then pass --env to the sync-* and project-items commands (so they consume fresh runtime creds instead of ~/services/task-sync/ host files on atlas).
- Committed + pushed the receiver fix to DrewBeFree/infra@main (5ec48e4).
- Also synced trading-scanner-experimental's .github/workflows/trigger-task-sync.yml to the canonical template (was hardcoding short "trading-scanner-experimental" in source_repo payload + missing backlog.md path; now uses ${{ github.repository }} and matches the good version in trading-scanner).
- Expanded the rollout comment in the receiver yml to document the infra-side DISPATCH_PAT requirement for cross-repo reads.

**Where we stopped:**
- Fix is live on main. The next repository_dispatch (or workflow_dispatch / schedule) will run the updated receiver on atlas; the import step should now get 200 on the first github_request and create/update Leantime tickets carrying the "task-sync-id: gh-issue:DrewBeFree/trading-scanner-experimental#N" marker + GitHub link in description.
- The "Run ecosystem task sync..." steps in dispatch will also feed correct Leantime creds (previously may have been using stale or missing host .env).
- trading-scanner-experimental trigger change is only local (in /home/drew/GitHub/apps/trading-scanner-experimental clone); not yet pushed.
- Any pre-existing blank/duplicate Leantime ticket without a gh-issue: marker in its desc will remain (import only dedupes on marker presence).

**Next up:**
- Trigger a test: edit or comment on an open issue in DrewBeFree/trading-scanner-experimental (or manually `gh api ... repository-dispatch`), then check Leantime for the new/updated ticket under the correct project.
- In GitHub: confirm DrewBeFree/infra has a secret "DISPATCH_PAT" whose value is a PAT with repo read access (or the "Github All Repo" one).
- (If desired) cd /home/drew/GitHub/apps/trading-scanner-experimental && git add .github/workflows/trigger-task-sync.yml && git commit -m "ci: use canonical task-sync trigger (full repo in payload)" && git push
- Optional follow-up: hoist the per-issue getAllTickets out of the loop in the import heredoc (N full scans today).

## 2026-06-05 02:41 â€” AI Dashboard Activity and Settings views

**What we did:**
- Added Activity view: 30-day stacked token chart (full-width), summary cards (sessions/messages/API value), daily breakdown table with per-model color badges
- Added Settings view: editable form for display name, per-subscription monthly costs, API keys (OpenAI/xAI/Gemini with show/hide toggle), Ollama host, GCP project ID
- Added GET /api/config endpoint to app.py â€” returns current config.json
- Added POST /api/config endpoint â€” merges and saves updates (handles subscriptions list and api_keys dict separately to avoid clobbering unlisted fields)
- Extracted _send_json() helper in Handler to eliminate duplication
- Wired nav links (Activity, Settings) with switchView() JS; all three views fully functional
- Rewrote MANUAL.md to reflect current architecture (generate-stats.py, atlas deployment, all providers, new views)
- Deployed to atlas; service healthy

**Where we stopped:**
- All three dashboard views working at http://atlas:7474
- Settings saves to ~/services/ai-dashboard/config.json on atlas; Overview picks up changes on next Refresh

**Next up:**
- GCP credits editing in Settings (currently manual config.json edits only)
- Long-term SQLite history to extend beyond the 30-day session file window

## 2026-06-05 00:24 â€” Atlas backend gateway live for LDU

**What we did:**
- Built FastAPI backend (`backend/main.py`) with unified `/api/llm` endpoint and `/api/health`
- Implemented Gemini (gemini-2.5-flash) server-side; OpenAI, Claude, Grok stubbed
- Added `backend/requirements.txt`, `.env.example`, `start.sh` (auto-venv), `ldu-gateway.service` (systemd)
- Updated `app-config.js` to point gatewayUrl at Atlas (`10.0.0.145:8001`)
- Updated `app.js` hybrid mode to route all cloud providers through `callGateway()` â€” no API keys in browser
- Resolved merge conflict with app-factory branch, corrected Atlas IP, fixed port conflict (moved to 8001)
- Restored index.html (overwritten by app-factory branch), added app-config.js script tag
- Fixed Gemini model name (gemini-2.5-flash), fixed thinkingConfig placement in API payload
- Added Private Network Access CORS header for browser-to-private-IP requests
- Installed `ldu-gateway` as a persistent systemd service on Atlas (auto-starts on reboot)
- Set up SSH key auth on Atlas for GitHub, added `ldu-update` alias for one-command redeploy
- Bumped version to v0.4.0, updated MANUAL.md with architecture section

**Where we stopped:**
- Gateway live and confirmed working â€” Gemini turns hitting Atlas with 200 OK
- OpenAI, Claude, Grok return stub text â€” keys not yet added to Atlas .env

**Next up:**
- Add API keys for OpenAI, Claude, Grok to Atlas `backend/.env` and implement provider functions
- Consider serving frontend from Atlas instead of WSL start_server.py

## 2026-06-01 20:30 â€” Phase A App Factory wrap-up

**What we did:**
- Cleaned up Phase A E2E test scaffolding (TEST_BASE_BRANCH override, test-only alerts, transcript injection).
- Added lightweight success toast for GitHub blueprint push (feed was not visible in Verdict state).
- Merged feat/app-factory-phase-a into main and deleted the feature branch.
- Confirmed the reliable value is the client-side architecture blueprint push from Engineering Assembly; full remote factory (Action-generated PRs) deprioritized after testing showed no visible results.
- Noted ongoing WSL networking friction for browser access to local services (PocketBase, etc.).

**Where we stopped:**
- Phase A changes merged and cleaned. Blueprint push flow is solid.
- No generated app PRs from the Action after multiple attempts.
- Test code and feature branch removed.

**Next up:**
- Add real LLM provider API keys for live hybrid mode.
- Continue other priorities.

# Session Log

## 2026-05-30 16:41 â€” Fixed telemetry report persistence bug

**What we did:**
- Identified root cause: `loadHistorySession()` restored stats, but `handleMotionSelect()` called `resetState()` which cleared them
- Fixed by saving stats before `resetState()` and restoring them after (lines 2081-2091 in app.js)
- Verified fix with code simulation: stats now preserve through session load (turns: 15 â†’ 0 â†’ 15)
- Confirmed pre-populated test session has complete telemetry (15 turns, 1,774 tokens, detailed logs)
- Committed fix with detailed message explaining bug and solution

**Where we stopped:**
- Clarification needed: Previous session apparently planned to deploy to Atlas (PowerEdge server), but deployment method/scope was unclear
- Current state: Fix is committed to main, app running locally on http://localhost:8080/, awaiting deployment plan clarification

**Next up:**
- Check with Codex about Atlas deployment plan (Docker container? Persistent backend storage? Accessibility requirements?)
- Once plan is confirmed, set up appropriate deployment infrastructure (docker-compose, reverse proxy, etc.)

## 2026-05-30 - Track workspace cleanup notes

**What we did:**
- Tracked AI workspace cleanup and Atlas wiki deploy issue notes under `docs/`.
- Ignored local wiki `.claude` settings so machine-specific permissions do not stay as untracked noise.

**Where we stopped:**
- Changes are on branch `docs/track-workspace-notes`.

**Next up:**
- Open and merge the follow-up PR.
## 2026-05-30 - Update wiki docs for homelab split

**What we did:**
- Updated wiki docs for `/update-atlas` to point at the `homelab` repo dashboard path.
- Updated workflow conventions to list `infra/` and `homelab/` as separate top-level repos.
- Checked that old `infra/homelab-status-dashboard` references no longer appear in the edited docs.

**Where we stopped:**
- Changes are ready to commit on branch `fix/separate-homelab-repo`.
- Local wiki build was not run because WSL bash was blocked and the wiki venv is Linux-style.

**Next up:**
- Commit/push the wiki doc cleanup.
- Run wiki build/deploy from WSL or Atlas-capable environment later.
## 2026-05-30 - Move homelab status dashboard to homelab repo

**What we did:**
- Moved `homelab-status-dashboard/` out of `infra` and into the sibling `homelab` repo.
- Kept `infra` focused on workspace/repo/wiki tooling rather than homelab service assets.

**Where we stopped:**
- The folder removal is committed and pushed on `infra` branch `fix/separate-homelab-repo`.
- The dashboard folder is committed and pushed in `homelab` branch `feat-lead-gen-agent-v2`.

**Next up:**
- Close the session; later, remove the old ignored `infra\homelab` copy after handles are released.

## 2026-05-30 - Split homelab into sibling repo

**What we did:**
- Created a sibling `C:\Users\drewb\Documents\GitHub\homelab` copy of the nested homelab repo because Windows would not move the active Codex working directory.
- Removed `homelab` as a submodule from the `infra` repo by deleting `.gitmodules` and removing the gitlink from the index.
- Updated `repos.json` so clone scripts treat `homelab` as its own top-level sibling repo.
- Updated `STRUCTURE.md` to distinguish `infra` as workspace/wiki/clone tooling and `homelab` as Alienware + Atlas docs/maps/service plans.
- Added `/homelab/` to `infra/.gitignore` so the old nested folder can sit ignored until it is safe to delete after this session releases its file handle.

**Where we stopped:**
- `infra` is on pushed branch `fix/separate-homelab-repo` with the sibling-repo cleanup committed.
- `homelab` exists as a sibling repo and remains on branch `feat-lead-gen-agent-v2`.
- The old nested `infra/homelab` folder still exists physically because Windows reported it was in use.

**Next up:**
- Push `fix/separate-homelab-repo`.
- After closing this Codex/browser session, delete the old ignored `infra/homelab` folder if no process is using it.

## 2026-05-30 02:50 â€” camera rotation fix, v0.14.2

**What we did:**
- Diagnosed camera rotation breaking after centering: root cause was missing interpolated newX/newY/newZ values in animateCamera()
- Fixed camera.js to restore position interpolation during animation (lines 76-78)
- Added camera.lookAt() to keep camera aligned with shifting target
- Explicitly disable controls during animation, re-enable + sync spherical coords at end
- Added regression test in camera.test.js to verify interpolation
- Bumped version from v0.14.1 to v0.14.2 (patch for bug fix)
- Updated Command Center (index.html) and state.html to v0.14.2 Â· 2026-05-30
- Updated terminal scan line with new version
- Regenerated wiki catalog and pushed

**Where we stopped:**
- All version numbers updated, Command Center synced, wiki catalog pushed
- Ready for final commit

**Next up:**
- Commit version + Command Center changes to main
- Deploy wiki to atlas

---

## 2026-05-29 18:37 â€” UHaul Planner v0.14.1 test & fixes

**What we did:**
- Tested UHaul Load Planner v0.14.0 features from overnight session checklist
- Found 4 UX issues: items spawning inside truck, missing capacity % display, confusing weight warning, camera rotation disabled post-centering
- Fixed all 4 issues and committed to dev/overnight-improvements
- Merged branch to main, bumped version to v0.14.1
- Updated Command Center, state.html, and testing documentation

**Where we stopped:**
- Testing complete, all fixes merged to main, version bumped

**Next up:**
- No pending work

---

## 2026-05-29 17:28 â€” Game status badge with host cancel control

**What we did:**
- Added prominent status badge to signup page: "âœ“ Game On" (6+ signups), "â³ Pending Seat Count" (<6), or "âŒ Cancelled"
- Added "ðŸš« Cancel Game" button to host panel to toggle game cancellation state
- Added `is_cancelled` column to `poker_games` table in Supabase
- Fixed version numbering to v0.7.0 across all files (signup page, host panel, Command Center, state.html)
- Created CLAUDE.md with deployment checklist to prevent missed version/footer updates
- Reserved v1.0 for after first full game playtest with user approval

**Where we stopped:**
- Live on main. v0.7.0 deployed.

**Next up:**
- Play through first complete game and approve for v1.0 release

---

## 2026-05-29 (overnight session 2) â€” Ollama monitoring + lead gen agent plan

**What we did:**

### Ollama Monitoring Stack (Complete, Production-Ready)
- Created comprehensive monitoring setup guide: `ollama-monitoring-setup.md` (5 approaches analyzed)
- Built custom Prometheus exporter (`ollama-exporter/exporter.py`) collecting model metrics
- Created complete Docker Compose stack: Ollama + Prometheus + Grafana + Node Exporter
- Pre-configured Grafana dashboard "Ollama Overview" (auto-loads on startup)
- Included pre-built alerts, config templates, standalone exporter option
- Comprehensive README with quick-start, troubleshooting, metrics reference

### Facebook/Monday.com Lead Gen Agent (Implementation Plan)
- Created detailed 12-16 hour implementation plan: `facebook-monday-lead-gen-agent.md`
- 4 phases documented: POC (4-6h), Testing (2-3h), Automation (2-4h), Scaling (4-6h)
- Tech stack: Playwright + Claude API + SQLite + homelab cron
- 4 detailed implementation tasks with code sketches (scraper, classifier, state mgmt, agent loop)
- 3 deployment options analyzed (homelab cron recommended, cost-free)
- Risk mitigation: bot detection, privacy, quality assurance
- Success metrics and future enhancements outlined

**Where we stopped:**
- Ollama monitoring: Production-ready, can deploy immediately (`cd ollama-exporter && docker-compose up -d`)
- Lead gen agent: Implementation plan complete, ready for Phase 1 execution

**Next up:**
- Deploy Ollama stack to homelab
- Clarify 6 refinement questions on lead gen agent, start Phase 1 POC
- Monitor Ollama metrics in Grafana, tune dashboard

## 2026-05-29 03:50 â€” autonomous overnight UHaul improvements setup

**What we did:**
- Set up autonomous work permissions: .claude/settings.json in project root configured to allow Read/Write/Edit/Bash and safe git operations (blocks merges to main, force pushes)
- Created reusable /autonomous-work skill for future autonomous sessions on any project
- Created dev/overnight-improvements branch for accumulated UHaul improvements
- Implemented PWA install banner: iOS Safari users see share-to-home-screen prompt on first visit, dismissible via localStorage
- Recovered and corrected SESSION_LOG.md after accidental overwrite (preserved full history)

**Where we stopped:**
- PWA banner committed and tested; branch pushed to origin
- Permissions configured and tracked in git (will auto-load next session)
- Ready for next session to continue: keyboard shortcuts, modal improvements, performance optimizations, then merge to main as v0.14.0

**Next up:**
- Add keyboard shortcuts (? for help, Ctrl+N for new item, etc.)
- Enhance ModalAddEdit with better input hints and validation feedback
- Optimize Sidebar's uniqueSqFt calculation
- Polish truck recommendation algorithm
- Test, merge, and bump version to v0.14.0

## 2026-05-28 23:12 â€” CRLF line-ending normalization cleanup

**What we did:**
- Ran logoff on llm-debate-union; discovered 8 files had CRLF â†’ LF line-ending drift (.gitignore, CONTEXT.md, SESSION_LOG.md, app.js, index.html, start_server.py, style.css, sw.js)
- Confirmed via `git diff -w` that no functional code was changed â€” pure whitespace normalization

**Where we stopped:**
- No open items; pending commit of the line-ending cleanup

**Next up:**
- Commit the CRLF cleanup and push to main
- Optional: add `.gitattributes` with `* text=auto eol=lf` to prevent recurrence

## 2026-05-28 â€” daily-planner: Ideas, voice dictation, task categories

**What we did:**
- Added Ideas tab: full CRUD (add, delete, timestamp display), Supabase-backed with demo mode support
- Added voice dictation via Web Speech API â€” mic button on task and idea inputs, toggles `.recording` state
- Added task categories with colored badge rendering (Personal, Urgent, Work); category stored in Supabase `tasks` table

**Where we stopped:**
- All features committed and pushed (a4f2af1)

**Next up:**
- Trips tab RLS fix (trip_lists INSERT/UPDATE policies) still pending user confirmation in Supabase

---

## 2026-05-28 04:06 â€” monitoring stack live, all exporters up

**What we did:**
- Deployed Prometheus + Grafana monitoring stack to Atlas via scp + docker compose
- Fixed port conflicts: cAdvisor remapped to 8085 (8080 taken by Portainer), Grafana to 3001 (3000 taken by open-webui)
- Fixed Grafana datasource UID mismatch: dashboard JSONs referenced uid "prometheus" but Grafana assigned "PBFA97CFB590B2093" â€” patched dashboards and restarted
- Fixed Prometheus scrape targets: all exporters used localhost (unreachable from inside container) â€” changed to Docker service names (node-exporter:9100, smartctl-exporter:9633, cadvisor:8080, ollama-exporter:9642)
- All 6 monitoring containers healthy: Prometheus, Grafana, node-exporter, smartctl-exporter, cAdvisor, ollama-exporter
- All 4 exporters confirmed up=1 in Prometheus; dashboards populating with live data
- Saved all fixes back to homelab/docs/528/ and pushed to GitHub

**Where we stopped:**
- Stack live at http://100.71.165.80:3001 â€” both dashboards loading with real data
- Ephemeral volumes (data lost on container restart) â€” persistent volume migration pending

**Next up:**
- Convert to persistent Docker volumes to retain metric history across restarts
- Change Grafana admin password from default (atlas_admin)
- Watch SMART dashboard for sdh/sdi error trends on the WD Reds
- Future: email/Slack alerts, GPU metrics (K80), Plex/UPS stats

## 2026-05-28 03:24 â€” monitoring stack deployment guide for Atlas

**What we did:**
- Designed and built a complete Prometheus + Grafana monitoring stack for Atlas
- Created homelab/docs/528/ with 10 ready-to-deploy config files: docker-compose.yml, prometheus.yml, prometheus-scrape.yml, alert.rules.yml, grafana-datasource.yml, dashboards.yml, atlas-overview.json, atlas-storage.json, ollama-exporter.js
- Built 2 pre-built Grafana dashboards: Atlas Overview (CPU, RAM, load, Docker, Ollama) and Storage & SMART Health (SMART pass/fail, disk temps, UDMA CRC errors, I/O)
- Stack includes 6 exporters: node-exporter, cAdvisor, process-exporter, SMART disk health exporter (privileged), Ollama custom Node.js exporter
- Context: Atlas WD Reds showing concerning SMART data (sdh UDMA CRC errors, sdi reallocated sectors) â€” dashboards surface these in real-time
- Created deployment docs: QUICK_SUMMARY.md, COPY_PASTE_DEPLOY.md, MONITORING_DEPLOYMENT_GUIDE.md, DASHBOARD_PREVIEW.md, 00_START_HERE.txt
- Committed and pushed to homelab repo; infra submodule pointer updated

**Where we stopped:**
- All 10 config files and docs committed in homelab/docs/528/
- Stack not yet deployed on Atlas â€” user runs COPY_PASTE_DEPLOY.md steps (15â€“20 min)
- Ephemeral volumes for initial deploy; persistent volume migration is next session

**Next up:**
- SSH into Atlas, follow COPY_PASTE_DEPLOY.md to stand up the stack
- Verify both dashboards load at http://[tailscale-ip]:3000
- Next session: convert to persistent Docker volumes, change Grafana password
- Future: email/Slack alerts when thresholds breach, GPU metrics (K80), Plex/UPS stats

## 2026-05-26 12:27 â€” repo sync and uhaul delete button

**What we did:**
- Cleaned up CRLF/LF line-ending noise in golf, poker, daily-planner (git restore, no real changes)
- Committed and pushed answering-agent fix: removed erroneous "Rim Jobs" from A Couple Two Trees services prompt
- Merged uhaul-load-planner feature/delete-button-edit-modal â†’ main and pushed (delete button in edit modal, v0.13.1)
- Confirmed Command Center and state.html already at v0.13.1 Â· 2026-05-26 (version bump was in the feature branch)
- Diagnosed 3D camera angle concern as pre-existing change (42c02e4) â€” not caused by merge; confirmed working on phone

**Where we stopped:**
- All repos clean and in sync with origin

**Next up:**
- No pending work

## 2026-05-26 12:01 â€” logoff only, no session work

**What we did:**
- No development work this session â€” ran /logoff immediately after session start
- Identified leftover uncommitted/unpushed state across repos from prior sessions

**Where we stopped:**
- Unpushed commits (ahead of origin): golf, poker, daily-planner, uhaul-load-planner (feature/delete-button-edit-modal)
- Uncommitted local changes: answering-agent (clients/a-couple-two-trees/prompt.txt)

**Next up:**
- Review and push pending changes in golf, poker, daily-planner
- Decide on uhaul-load-planner feature branch (merge or continue)
- Commit or discard answering-agent prompt.txt change

## 2026-05-26 09:16 â€” fix atlas wiki conflict after deploy

**What we did:**
- Fixed atlas wiki conflict: stashed local M wiki/docs/index.md on atlas, git pull succeeded
- Restored 18 project pages (git checkout -- wiki/docs/projects/) after erroneous gen_catalog.py run had zeroed them out
- Rebuilt wiki on atlas (gen_catalog.py --timestamp-only + mkdocs build) â€” http://atlas/wiki/ confirmed working

**Where we stopped:**
- Atlas wiki fully rebuilt; all 18 project pages restored and live

**Next up:**
- No pending work

## 2026-05-26 00:40 â€” 3D feedback fixes + wiki sync, v0.13.1

**What we did:**
- Identified post-v0.13.0 commits not captured in previous session log: PR #47 (wiki sync) and PR #48 (3D feedback fixes)
- PR #47: added wiki sync GitHub Action, docs/Home.md landing page for GitHub Wiki
- PR #48: 3D visual fixes â€” cab clipping into attic floor, troika text rendering crash, z-fighting on wheel wells/decals/grid, wheel offset corrections for all trucks, grid/camera/zoom polish; double-click to edit on 3D items added; MANUAL.md + README updated
- Bumped version to v0.13.1 Â· 2026-05-26 in Command Center card-meta, terminal scan line, and state.html

**Where we stopped:**
- Command Center and state.html updated to v0.13.1; untracked agent artifacts (.agentrules, tests/, json files) left uncommitted

**Next up:**
- Commit Command Center update and push
- Continue 3D roadmap (weight distribution view, stacking UI refinement)
- Phase 2 features from GitHub issues backlog

## 2026-05-25 11:41 â€” logoff: 3D scene launch, bump to v0.13.0

**What we did:**
- Captured 14 unlogged commits since v0.11.2
- Full Svelte 5 migration: 2D canvas and 3D scene both ported to Svelte components
- Implemented Threlte (Three.js/Svelte) 3D scene: truck model, item boxes, floating labels, orbit camera
- 3D drag-and-drop via raycasting plane, Svelte 5 prop-based pointer events
- 3D physical stacking: item list order determines vertical position
- CI: GitHub Actions workflow for Vite build + GitHub Pages deployment
- Layout UX: sidebar collapses on mobile, empty new layouts prompt truck selection
- Truck size persisted per layout and restored on load
- Fixed layout name overwriting, race conditions on creation, hardcoded truck dims, empty layouts loading as defaults
- Bumped to v0.13.0 Â· 2026-05-25 in Command Center card-meta, terminal scan line, and state.html
- Rewrote MANUAL.md to document Svelte + Threlte tech stack and 3D scene controls

**Where we stopped:**
- All clean: documentation, Command Center, and state.html at v0.13.0

**Next up:**
- Continue 3D roadmap (weight distribution view, stacking UI refinement)
- Phase 2 features from GitHub issues backlog

## 2026-05-25 09:52 â€” diagnose trips RLS write permission bugs

**What we did:**
- Investigated "archive list doesn't persist" and "create new list does nothing" in Trips tab
- Root cause: `trip_lists` table has RLS enabled but anon role lacks INSERT and UPDATE policies
- Same pattern as v0.9.3/v0.9.5 fixes (tasks, trip_items got write policies; trip_lists was missed)
- Provided SQL to add anon insert + update policies on `trip_lists` â€” no code changes needed

**Where we stopped:**
- Fix identified, SQL provided to user; not yet confirmed applied in Supabase

**Next up:**
- User runs the two-policy SQL in Supabase SQL editor to unblock trips create/archive

---

## 2026-05-24 22:36 â€” pushed vite migration, cleaned up branch

**What we did:**
- Deleted stale feat/vite-migration branch (local and confirmed remote didn't exist)
- Pushed 3 unpushed commits to origin/main: configure svelte plugin for vite, complete phase 1 features and fixes, add testing and 3d svelte libraries
- Bumped version to v0.11.2 in Command Center card, state.html, and terminal scan line
- Updated MANUAL.md to document phase 1 features (furniture presets, door fit check, weight/payload indicator) and Vite build instructions

**Where we stopped:**
- All clean: working tree empty, origin/main up to date at v0.11.2

**Next up:**
- Continue 3D roadmap (rendering layer, stacking logic)
- Phase 2 features from GitHub issues backlog

## 2026-05-24 20:40 â€” Vite migration merged, version bumped

**What we did:**
- Reviewed `feat/vite-migration` branch (1 commit ahead of main â€” Issue #31: monolithic index.html â†’ Vite ES modules)
- Merged `feat/vite-migration` into `main` via fast-forward; pushed to origin
- Bumped version to v0.11.1 (patch: catches up missed v0.11.0 Command Center update + Vite refactor)
- Updated Command Center card-meta, terminal scan line, and state.html to v0.11.1 Â· 2026-05-24

**Where we stopped:**
- Version files updated; final commit + push pending (logoff step 7)

**Next up:**
- Continue 3D roadmap (rendering layer, stacking logic)
- Review MANUAL.md for Vite migration changes

## 2026-05-24 20:07 â€” confirm_slot, booking fallback, dashboard UI

**What we did:**
- Diagnosed voicemail not appearing: calendar booking failure caused early return with no draft; fixed to always continue to Claude and draft SMS even when booking fails (status â†’ escalated)
- Added POST /retell/confirm-slot custom function â€” agent calls it mid-call when caller agrees to a slot, stores structured slot (start/end/tech_id/label) server-side by call_id; post-call webhook prefers this over text analysis field
- Fixed availability offering: when no preferred day given, now spreads one slot per calendar day instead of filling all 3 from the same day
- Added transcript accordion (collapsed by default) with pill label on main dashboard modal; structured summary always visible above it
- Matched all-leads expanded row to main modal: structured summary always visible, Transcript pill accordion below
- Fixed mobile header layout on both pages; transcript key-value grid stacks vertically on narrow screens
- Cleaned up Retell global prompt â€” removed Scheduling section (workflow handles it), removed duplicate closing line
- Updated MANUAL.md to reflect confirm_slot pipeline, workflow agent setup, custom functions, slot logic

**Where we stopped:**
- All changes merged and deployed on Atlas (v0.5.2)
- confirm_slot registered in Retell workflow but not yet end-to-end tested on a real call

**Next up:**
- Test a real call end-to-end: slot offered â†’ caller agrees â†’ confirm_slot fires â†’ calendar booked
- A2P 10DLC carrier approval (outbound SMS still blocked)
- client_id multi-tenancy

## 2026-05-24 13:13 â€” uhaul 3D model + multi-truck features

**What we did:**
- Merged feat/3d-data-model branch (5 Codex commits) into main
- 3D-native data model foundation: migrateItem() backfills hIn, weightLbs, fragility, z, rotation on all items (load, default, new)
- Basic multi-truck support in 2D view
- Improved layout management UX
- Polish pass on multi-truck support before handoff
- Service worker: removed empty no-op fetch handler
- Bumped app to v0.10.0; updated Command Center card, terminal scan line, and state.html

**Where we stopped:**
- Branch merged to main, version bumped, housekeeping committed
- No open items in this feature set

**Next up:**
- Continue 3D roadmap (rendering layer, stacking logic)
- Multi-truck UX polish as needed

## 2026-05-24 12:42 â€” calendar booking fix + booked pill UI

**What we did:**
- Fixed 400 Bad Request from Google Calendar freeBusy/event insert: naive confirmed-slot datetimes now localized to BUSINESS_TZ before API calls
- Added Booked pill to dashboard cards (index.html + all.html): glowing green pill with appointment tooltip when confirmed_slot is set
- Merged fix/confirmed-slot-calendar-booking to main; auto-deploy landed on Atlas at v0.5.1
- Verified end-to-end: fake Retell webhook with open slot â†’ freeBusy check passes â†’ Calendar event created â†’ confirmed_slot persisted â†’ lead drafted
- Updated MANUAL.md: noted Booked pill, removed resolved pending item

**Where we stopped:**
- All changes merged, deployed, and verified on Atlas (v0.5.1)
- No uncommitted changes

**Next up:**
- A2P 10DLC carrier approval (outbound SMS still blocked)
- client_id multi-tenancy (orchestrator hardcoded to a-couple-two-trees)
- Push Codex commits (user has pending work)

## 2026-05-24 07:35 â€” Fix: Retell call_analyzed gate (verified live)

**What we did:**
- Fixed empty-lead bug: /retell/post-call now only processes the call_analyzed event (call_started/call_ended lack transcript + custom_analysis_data, and dedup was dropping the analyzed event) â€” v0.5.1, deployed to atlas
- Verified a live VM call end to end: lead captured name "Johnny", intent new_job, confirmed_slot "Tuesday June 2 at 11 AM", draft SMS pinned to that time
- Confirmed Supabase confirmed_slot column exists; Retell get_availability function + confirmed_slot analysis field are registered and firing

**Where we stopped:**
- Full pipeline verified on the live VM: live calendar offer â†’ caller agrees â†’ call_analyzed â†’ captured â†’ draft pinned + saved to Supabase
- Old empty lead 98de750d (from the pre-fix call) can be trashed in the dashboard

**Next up:**
- Revisit multi-tenant calendar auth (issue #24) when adding more technicians/clients
- Optional cleanup: root kb.yaml is unused on the VM (.env points to clients/ KB), so the repo's pending root-kb.yaml deletion is safe to commit

## 2026-05-24 07:03 â€” Live calendar availability + confirmed slot

**What we did:**
- Added POST /retell/get-availability so the Retell agent can pull real open slots mid-call (offer-only); returns spoken phrase + structured slots
- Wired real Google Calendar free/busy into compute_candidate_slots() (was mocked): honors business hours, buffer, lead time, busy blocks in America/New_York
- Fixed service-account creds to request calendar.readonly scope; fixed drew's google_cal_id typo (drew.befree â†’ drewbefree)
- Added OAuth fallback to calendar creds (service account if present, else calendar_token.json) â€” single-owner runs on OAuth, SA deferred to multi-tenant
- Verified live against the real calendar end-to-end on atlas (v0.5.0): VM reflects real busy times (Monday OOO/league correctly skipped)
- Removed placeholder tech billy from prefer_tech_order (fake calendar would mask real conflicts)
- Wired confirmed_slot: /retell/post-call reads it, Claude pins the draft SMS to the agreed time, persisted to leads.confirmed_slot (guarded write)
- Deployed to atlas; copied calendar_token.json to the VM, repointed VM .env KB_PATH to clients/ KB
- Filed GitHub issue #24 (multi-tenant calendar auth) and added it to the Answering Agent project board

**Where we stopped:**
- Calendar availability live on the VM via OAuth; confirmed_slot code deployed (v0.5.0)
- Pending manual steps: run `alter table leads add column confirmed_slot text;` in Supabase; register Retell custom function get_availability + post-call analysis field confirmed_slot

**Next up:**
- Register the Retell get_availability custom function + confirmed_slot analysis field so offer â†’ capture â†’ draft flows end to end
- Add the Supabase confirmed_slot column
- Revisit multi-tenant calendar auth (issue #24) when adding more technicians/clients
- Optional: root kb.yaml is now unused on the VM, so the repo's pending root-kb.yaml deletion is safe to commit

## 2026-05-24 05:25 â€” U-Haul product roadmap + GitHub backlog

**What we did:**
- Wrote docs/PRODUCT_ROADMAP.md â€” U-Haul acquisition pitch + phased roadmap (3D-native data model, 2D top-down as first render mode) + Appendix A with web-verified truck specs (cargo van â†’ 26')
- Wrote docs/TASKS.md â€” 30-issue breakdown across 5 milestones
- Created 10 labels, 5 milestones, 30 GitHub issues (#1â€“30 aligned to TASKS.md)
- Created GitHub Projects board #5 "U-Haul Load Planner Roadmap" with all 30 issues
- Committed docs on feat/product-roadmap-tasks, merged to main (ff), pushed, deleted branch
- Resolved gh auth (missing project scope); user regenerated a minimal-scope PAT after a token leak + device-flow rate limits

**Where we stopped:**
- All complete on main; board live with 30 items; auth locked to project/read:org/repo/workflow
- Pre-existing uncommitted WIP (CNAME, README, index.html, manifest.json, sw.js) left untouched

**Next up:**
- Issue #1 â€” refactor to 3D-native data model (foundation)
- Research issues #27â€“30 (trailer/U-Box specs, furniture preset data, supplyâ†’SKU mapping, U-Haul app architecture)

## 2026-05-24 03:56 â€” Dashboard UI polish + dark theme

**What we did:**
- Formatted transcript in modal: structured summary grid + styled Agent/Caller conversation turns
- Card snippets now show extracted data (service Â· urgency Â· address) instead of raw transcript
- Reverted to dark slate theme (#1a2236 background) on both index.html and all.html
- Replaced Remove button with SVG trash icon positioned in card footer
- Added confirmation modal before removing any lead (Cancel / Remove)
- Applied same dark theme + confirm modal to all.html
- Bumped app version to 0.4.0

**Where we stopped:**
- Dashboard polished and deployed; full Retell pipeline still live
- A2P 10DLC approval still pending
- Google Calendar slots still mocked

**Next up:**
- Wire real Google Calendar free/busy into compute_candidate_slots()
- client_id multi-tenancy (orchestrator hardcoded to a-couple-two-trees)
- Connect ElevenLabs to Retell for Grandma Rachel voice

## 2026-05-24 03:27 â€” Retell AI integration + client KB structure

**What we did:**
- Integrated Retell AI as the live voice agent (replaces Twilio passive voicemail)
- Added POST /retell/post-call webhook endpoint â€” receives Retell's post-call payload, short-circuits on out-of-area or no-appointment calls, hands off to orchestrator
- Added call_id dedup to prevent double processing when Retell fires multiple webhook events
- Built generate_prompt.py â€” generates Retell global prompt from kb.yaml (knowledge only, no collection logic)
- Reorganized KB into clients/a-couple-two-trees/ folder structure for multi-client support
- Generated ElevenLabs Grandma Rachel voicemail greeting (old-lady-vm2.mp3), served at api.kybernet.tech
- Bumped app version to 0.3.0
- Closed GitHub issues #11, #14, #15, #16, #19, #20, #21
- Rewrote MANUAL.md to reflect Retell pipeline

**Where we stopped:**
- Full pipeline working end-to-end: Twilio â†’ Retell AI conversation â†’ webhook â†’ Claude â†’ Supabase â†’ dashboard
- A2P 10DLC approval still pending on Twilio
- Google Calendar slots still mocked

**Next up:**
- Wire real Google Calendar free/busy into compute_candidate_slots()
- client_id multi-tenancy (orchestrator hardcoded to a-couple-two-trees)
- Connect ElevenLabs to Retell for Grandma Rachel voice in the agent

## 2026-05-23 20:17 â€” SMS compliance + wiki pipeline update + logoff automation

**What we did:**
- Added SMS opt-in checkbox and full consent disclosure to kybernet-tech contact form
- Added validation: phone number requires SMS consent checkbox before submit
- Pushed kybernet-tech (A2P 10DLC compliance gap closed)
- Updated wiki agents.md â€” answering agent section rewritten for Twilio pipeline
- Discovered MANUAL.md in each repo is the source gen_catalog.py pulls into wiki project pages
- Rewrote MANUAL.md in answering-agent repo to reflect current Twilio pipeline
- Added git-revision-date-localized plugin to mkdocs.yml (last-updated timestamp on every wiki page)
- Installed plugin on atlas venv, added to wiki requirements.txt
- Deployed wiki successfully â€” answering-agent page now current
- Added step 8 (update MANUAL.md) and step 9 (deploy wiki) to /logoff skill
- Updated CLAUDE.md via claude-config with same steps, pushed to claude-config repo

**Where we stopped:**
- All repos committed and pushed
- Wiki live and current at http://atlas/wiki/
- A2P 10DLC carrier approval still pending on Twilio

**Next up:**
- Once A2P approved, test outbound SMS end-to-end with a real number
- Stop/disable answering-poller on atlas (gmail poller, now deprecated)
- Wire real Google Calendar free/busy into compute_candidate_slots()

## 2026-05-23 19:02 â€” Twilio pipeline + dashboard + auto-deploy

**What we did:**
- Replaced Gmail/Google Voice ingestion with Twilio end-to-end (inbound voice, recording, transcription)
- Built /twilio/voice, /twilio/recording, /twilio/transcription, /send endpoints in app.py
- Fixed caller number: Twilio includes From in transcription callback â€” no API lookup needed
- Added caller_name extraction from Claude agent output, written back to Supabase
- Redesigned dashboard to 4-column status board (New/Drafted/Sent/Escalated), each showing 3 most recent cards
- Added modal on card click with full voicemail, draft reply, slots, and action buttons
- Added Remove button on all leads (index.html and all.html)
- Added CORS middleware (answer.kybernet.tech â†’ api.kybernet.tech)
- Set up GitHub Actions auto-deploy: push to main triggers /webhook/deploy â†’ git pull + systemctl restart
- Added STARTED_AT and updated /health endpoint (version + started_at)
- Added "last updated" deploy-info header to index.html and all.html (fetches /health on load)

**Where we stopped:**
- Last updated indicator committed and pushed (bdc6aa1)
- A2P 10DLC approval still pending on Twilio â€” outbound SMS to real customers blocked until approved
- Gmail poller (answering-poller systemd service) should be stopped/disabled on atlas

**Next up:**
- Verify auto-deploy fires on next push
- Stop/disable answering-poller on atlas: systemctl --user stop answering-poller && systemctl --user disable answering-poller
- Add Cloudflare CNAME: answer â†’ drewbefree.github.io (DNS only) if not already done
- Once A2P approved, test outbound SMS to a real customer number

## 2026-05-22 21:50 â€” Cloudflare tunnel + Twilio outbound SMS

**What we did:**
- Installed cloudflared on atlas, created Tunnel for api.kybernet.tech (issue #9 âœ“)
- Added /twilio/voice and /twilio/recording endpoints for inbound calls (issue #10)
- Added /send endpoint for outbound SMS via Twilio (issue #11 âœ“)
- Updated dashboard UI: Send button now calls /send instead of copying to clipboard
- Served static dashboard from FastAPI at api.kybernet.tech
- Tested Gmail poller: working end-to-end (voicemail â†’ Claude draft â†’ Supabase)
- Confirmed Twilio credentials in .env, basic webhook structure in place

**Where we stopped:**
- Issue #11 (outbound SMS) complete and deployed
- Issue #10 (Twilio inbound) closed/backlogged â€” transcription config too complex
- Gmail poller confirmed working as primary ingestion
- Dashboard live at https://api.kybernet.tech
- User wants unified Twilio number with transcription next

**Next up:**
- Issue #10 revisited: simplify Twilio inbound transcription (fetch via API instead of webhook)
- Issue #2: wire Google Calendar free/busy into slot computation

## 2026-05-22 19:05 â€” kybernet-tech privacy/terms pages + footer fix

**What we did:**
- Created privacy.html and terms.html for Twilio A2P campaign registration
- Both pages match the site's design (same fonts, colors, nav, footer)
- Privacy policy covers SMS opt-in/out, data collection, sharing, and retention
- Terms covers SMS messaging terms, scheduling links, liability, and governing law
- Added Privacy Policy and Terms of Service links to the footer of index.html
- Fixed root cause bug: global `nav { position: fixed }` CSS was pulling the footer `<nav>` out of the footer and rendering it at the top of the page â€” fixed by changing footer nav to a `<div>`
- Fixed secondary CSS bug: `flex-wrap: gap` was invalid, changed to `flex-wrap: wrap; gap: 16px`
- All changes committed and pushed to main

**Where we stopped:**
- Live site deployed successfully (GitHub Pages build confirmed via gh CLI)
- CDN cache propagation may still be in progress for some users

**Next up:**
- Verify footer links are visible on live site after CDN propagates
- Twilio A2P submission is already in â€” await carrier approval

## 2026-05-22 02:40 â€” Add Agents & Skills wiki section

**What we did:**
- Created `wiki/docs/agents-and-skills/` with three pages: index.md, agents.md, skills.md
- index.md: differentiator table (agents vs skills) + quick reference for all agents and skills
- agents.md: detailed entries for Bob, Answering Agent, Recap Agents, Interactive Setup â€” pipelines, design choices, project links
- skills.md: detailed entries for /log-session, /logoff, /update-atlas â€” step-by-step breakdowns and when-to-use
- Added "Agents & Skills" section to mkdocs.yml nav and wiki home page
- Deployed via ./wiki/deploy.sh; built in 1.02s

**Where we stopped:**
- Wiki live at http://atlas/wiki/ with new Agents & Skills section; no open items

**Next up:**
- Make all URLs clickable in wiki
- Upgrade wiki UI

## 2026-05-22 02:32 â€” Bob session log backfill

**What we did:**
- Noticed bob SESSION_LOG.md hadn't been updated after devâ†’main merge and MANUAL.md addition
- Backfilled bob/SESSION_LOG.md with the 2026-05-22 01:59 entry covering those changes
- Pushed bob repo to origin/main

**Where we stopped:**
- Bob fully deployed on Atlas; repo up to date on main; session logs accurate

**Next up:**
- Consider conversation history / multi-turn context in bot.py
- Optionally re-enable Alienware OpenClaw for non-Slack use cases

## 2026-05-22 02:29 â€” Alienware specs added to wiki machines page

**What we did:**
- Updated `wiki/docs/infrastructure/machines.md` with detailed Alienware hardware specs from Speccy report
- Added CPU (i9-14900F, 24c/32t), RAM (32 GB DDR5-5600), GPU (RTX 4070 Ti SUPER 16 GB), display (5120Ã—1440 Odyssey G95C), storage, networking, peripherals, and services tables
- Committed to feat branch, merged to main, deployed via `./wiki/deploy.sh`
- Wiki rebuilt on atlas in 0.58s

**Where we stopped:**
- Wiki live at http://atlas/wiki/ with updated machines page; no open items

**Next up:**
- Make all URLs clickable in wiki
- Upgrade wiki UI

## 2026-05-21 20:46 â€” Atlas OpenClaw to custom Bob Slack bot

**What we did:**
- Diagnosed duplicate Ollama runtimes on Atlas (Docker + systemd conflict); killed stuck runner with `docker restart ollama`
- Confirmed local llama3.2:3b and 1b both too slow for OpenClaw's 6800-token system prompt on CPU
- Pulled llama3.2:1b to Atlas Docker Ollama
- Built lightweight Python Slack bot (bob) using Slack Bolt + Ollama /api/chat directly â€” tiny system prompt, fast responses
- Deployed as `bob.service` systemd user service on Atlas
- Diagnosed competing socket mode conflict: Alienware's OpenClaw (Windows scheduled task, pid 18004) was intercepting all Slack events
- Stopped Alienware OpenClaw (gateway stop + taskkill)
- Fixed `app_mention` event handler so @mentions in channels work alongside DMs
- Added dynamic date injection to system prompt to fix hallucinated dates
- Created `github.com/DrewBeFree/bob` repo with bot.py, requirements.txt, bob.service

**Where we stopped:**
- Bob is live on Atlas, responding to DMs and @mentions using llama3.2:1b
- Alienware OpenClaw disabled (service stopped, process killed)
- Bob repo exists on dev branch â€” not yet merged to main

**Next up:**
- Merge bob dev â†’ main
- Consider conversation history / multi-turn context in bot.py
- Optionally re-enable Alienware OpenClaw for other use cases (non-Slack)

## 2026-05-20 22:29 â€” Twilio path C backlog + Slack notification

**What we did:**
- Added Slack notification to orchestrator (fires after draft created, uses Bob webhook)
- Deployed notification to atlas via rsync + systemd restart
- Decided to replace Google Voice + Gmail poller with Twilio end-to-end (Path C)
- Opened GitHub Issues #9 (Cloudflare Tunnel), #10 (Twilio inbound TwiML), #11 (Twilio outbound click-to-send), all assigned to 0.2.0 milestone
- User signed up for Twilio, has live credentials (SID + Auth Token), chose a Twilio number over porting GV

**Where we stopped:**
- Issue #1 (Slack notifications) shipped
- Twilio credentials in hand, no number purchased yet
- Issues #9â€“11 written and ready for next session

**Next up:**
- #9: Install cloudflared on atlas, create tunnel for api.kybernet.tech
- #10: Add /twilio/voice and /twilio/recording endpoints to app.py
- #11: Add /send endpoint + update UI Send button to call it
- User to buy a Twilio number before next session

## 2026-05-20 20:42 â€” answering-agent ingestion pipeline + deploy

**What we did:**
- Wrote gmail_poller.py: polls Gmail every 60s for GV voicemail emails, parses caller number/name and transcript, calls process_voicemail() directly
- Fixed orchestrator validate_agent_output: handle None draft_sms gracefully
- Fixed process_email: mark_read in finally block so it always fires on error
- Updated Gmail query to in:anywhere (GV emails were landing in Trash due to a filter)
- Fixed caller name parsing: handles "New voicemail from Bob Smith" format (contact name) in addition to phone number format
- Deployed answering-poller as user systemd service on atlas (100.71.165.80) with linger enabled â€” always-on
- Moved ui/ to docs/ for GitHub Pages; added CNAME for answer.kybernet.tech
- Enabled GitHub Pages on private repo (GitHub Pro); UI is live at answer.kybernet.tech
- Opened GitHub Issues #1â€“7 with semantic version milestones (0.2.0, 0.3.0, 1.0.0)
- Added Slack notification (Bob webhook) when a draft is ready â€” fires after draft written to Supabase
- Tested full end-to-end: real voicemail from friend â†’ Gmail â†’ atlas poller â†’ Claude â†’ Supabase â†’ UI â†’ Slack notification

**Where we stopped:**
- Issue #1 (Slack notifications) complete and deployed
- Issue #2 (Google Calendar real free/busy) is next in 0.2.0 milestone
- Atlas deploy is still rsync-based (Issue #3 auto-deploy not done yet)

**Next up:**
- #2: Wire real Google Calendar free/busy into compute_candidate_slots()
- #3: Auto-deploy on atlas (git clone + webhook or cron pull)
- #4: 72h no-response escalation cron

## 2026-05-20 05:13 â€” Centralize Claude Code config in claude-config repo

**What we did:**
- Fixed Mac statusline rendering ANSI codes as literal text (switched to bash + `$'...'` syntax)
- Added 5h/7d rate limit usage to statusline via `rate_limits.*.used_percentage`
- Audited Claude config across Mac, Alienware Windows, Alienware WSL, and atlas â€” only Alienware Windows and atlas had full setups
- Created `claude-config` private GitHub repo as single source of truth: shared CLAUDE.md, statusline, skills (logoff, log-session, update-atlas), commands (kybernet-prep, recap-agents), per-machine settings under machines/{mac,alienware-windows,alienware-wsl,atlas}
- Deployed via setup.sh (Mac/WSL/atlas) and setup.ps1 (Windows) â€” all four use symlinks (Developer Mode on Windows)
- Added SessionStart hook to all four machine configs to auto-pull on session start

**Where we stopped:**
- All four environments running off the repo, auto-pulling on startup
- No open items

**Next up:**
- No pending work

## 2026-05-20 01:19 â€” Fix atlas dashboard deploy + session accordion

**What we did:**
- Diagnosed /update-atlas failure: deploy.sh was pointing to /opt/homelab-status-dashboard which wasn't a git repo; infra repo lives at ~/infra on atlas
- Fixed deploy.sh to git pull from ~/infra, then rsync files to /opt/homelab-status-dashboard (where nginx serves from)
- Diagnosed session accordion not showing older entries: browser had cached old data.js which returned `fallback` (single session) instead of `previous` (array)
- Traced the root cause: nginx config was never actually updated (sed command didn't save), so /opt was still being served
- Restored config.js to /opt after rsync wiped it; added explicit cp to deploy.sh so config.js is always preserved
- Committed and pushed all deploy.sh fixes to infra main

**Where we stopped:**
- Dashboard accordion now working; deploy pipeline fully functional
- deploy.sh: git pull â†’ rsync â†’ cp config.js

**Next up:**
- Verify /update-atlas end-to-end in next session
- Consider using sudo to point nginx root directly at ~/infra/homelab-status-dashboard to eliminate the rsync step

---

## 2026-05-20 00:43 â€” WSL statusLine fix + log-session skill

**What we did:**
- Diagnosed why `/statusline` kept saying "not set up" â€” the statusline-setup skill checks `.zshrc` for PS1 and always gives a false negative; the real setup is a standalone bash script
- Root cause: WSL uses `/home/drew/.claude/settings.json` (was missing `statusLine`); PowerShell uses `/mnt/c/Users/drewb/.claude/settings.json` (had it)
- Fixed WSL statusLine by adding the config to `/home/drew/.claude/settings.json`
- Saved memory so we never run statusline-setup again for this
- Designed and built `/log-session` skill: auto-generates session entry, pushes to infra `SESSION_LOG.md` (atlas dashboard), memory log, and current project log
- Updated `/logoff` skill to call `/log-session` as its final logging step
- Updated `CLAUDE.md` logoff checklist to match (steps 6 & 7 collapsed into one)
- Pushed infra repo (spec, plan, this entry)

**Where we stopped:**
- `/log-session` skill is live but requires a new Claude Code session to be discoverable

**Next up:**
- Open a new session and run `/log-session` to confirm it shows up on atlas

---

## 2026-05-19 â€” Dashboard redesign + deploy to atlas

**What we did:**
- Verified dashboard was not deployed to atlas; fixed WSL SSH using Windows key
- Merged infra dev â†’ main and pushed to GitHub
- Cloned infra repo on atlas; confirmed nginx already configured at /opt/homelab-status-dashboard
- Redesigned dashboard with Pro Blue theme: Space Grotesk font, navy header, blueâ†’purpleâ†’cyan gradient divider, white cards on light blue-gray bg
- Added live indicator: pulsing dot (amber=fetching, green=live, red=error)
- Added session timestamp support (YYYY-MM-DD HH:MM format) with same-day session stacking
- Grouped backlog by type: Infrastructure / Apps / Sites / Agents
- Added +N remaining badge to Up Next; infra sorted to top
- Added hosting machine indicator (â¬¡ atlas) in header eyebrow
- Added XSS-safe esc() helper in render.js

**Where we stopped:**
- Mobile browser may need hard refresh to pick up sort order change
- `http://atlas` shortname not resolving on Windows (hosts file fix pending)

**Next up:**
- Verify mobile shows infra first after hard refresh
- Add `100.71.165.80 atlas` to Windows hosts file for shortname access
- Use `## YYYY-MM-DD HH:MM â€” context` format for all future session log entries

---

## 2026-05-19 â€” homelab-status-dashboard build + housekeeping

**What we did:**
- Designed and built homelab-status-dashboard (data.js, render.js, index.html) inside infra repo
- Wrote design spec and implementation plan to docs/superpowers/
- Fixed UTF-8 decode bug and session log date parsing in data.js
- Redesigned dashboard with Command Center-inspired dark aesthetic (single index.html)
- Partially deployed to atlas â€” data loads, backlog accordion not expanding yet
- Moved interactive-setup/ from infra/ to agents/interactive-setup/, inited as own git repo
- Added interactive-setup to repos.json
- Added 4 new backlog items (unified terminal, dashboard redesign, clone strategy, Docker strategy)

**Where we stopped:**
- infra dev branch not yet merged to main or pushed
- interactive-setup not yet pushed to GitHub
- Dashboard backlog accordion expand/collapse still broken
- Dashboard redesign not fully verified on atlas

**Next up:**
- Fix backlog accordion expand/collapse
- Verify redesigned index.html on atlas
- Merge infra dev â†’ main and push
- Create interactive-setup GitHub repo and push
- Tackle unified terminal / cross-machine access

---

## 2026-05-18

**What we did:**
- Created STRUCTURE.md with directory standards and naming conventions
- Created repos.json manifest (14 cloneable repos)
- Created clone-all.ps1 and clone-all.sh scripts for multi-system setup
- Reorganized: extracted ai-dog-trainer from DrewBeFree, converted DrewBeFree to profile-only
- Created BACKLOG.md for persistent infrastructure task tracking
- Built update-session-logs wrapper scripts (PowerShell & Bash) for multi-repo SESSION_LOG updates
- Updated scripts to read baseDirectory from repos.json for cross-system compatibility

**Where we stopped:**
- Wrapper scripts tested and committed, ready for WSL setup

**Next up:**
- Set up WSL development environment, test scripts in bash, then proceed to Task 2 (project templates)

# Session Log

## 2026-05-18 Ã¢â‚¬â€ Repository reorganization: Extract ai-dog-trainer from DrewBeFree

**What we did:**
- Created new `ai-dog-trainer` repository under `apps/`
- Extracted dog trainer code from DrewBeFree: app.py, requirements.txt, static/, etc.
- Initialized git repo locally and pushed to GitHub
- Converted DrewBeFree to profile-only repository (GitHub profile README)
- Updated `repos.json` to add ai-dog-trainer and remove DrewBeFree from cloning manifest
- Result: cleaner organization with ai-dog-trainer as standalone app

**Where we stopped:**
- Repository reorganization complete
- All repos committed and pushed
- repos.json updated with new structure

**Next up:**
- Task 1 still in progress: update SESSION_LOG and close out

---

## 2026-05-18 Ã¢â‚¬â€ Task 1: Audit & document directory structure + naming conventions

**What we did:**
- Scanned entire GitHub directory structure across all 7 categories (apps/, sites/, agents/, infra/, notes/, DrewBeFree/, _worktrees/)
- Analyzed project patterns: 9 web apps, 3 sites, 1 agent, infra, backend
- Documented directory structure templates for 4 project types (PWA, static site, Python, Docker)
- Identified naming conventions: kebab-case projects, lowercase standard dirs, git branch patterns (main/dev/feat/fix/claude)
- Created `STRUCTURE.md` Ã¢â‚¬â€ comprehensive reference documenting all standards, templates, and documentation requirements
- Created `repos.json` Ã¢â‚¬â€ manifest listing all 15 repositories with GitHub URLs and target directories
- Created `clone-all.ps1` Ã¢â‚¬â€ PowerShell script to clone entire structure on Windows
- Created `clone-all.sh` Ã¢â‚¬â€ Bash script to clone entire structure on Linux/macOS

**Where we stopped:**
- Task 1 complete and all deliverables committed
- Multi-machine setup now supported: any machine can run clone script to replicate folder structure

**Next up:**
- Task 2: Create project templates for apps and sites (blocked by Task 1 Ã¢Å“â€¦ now unblocked)

---

## 2026-05-18 Ã¢â‚¬â€ Infrastructure repo creation and backlog setup

**What we did:**
- Created new `infra` GitHub repository (separate from `homelab`)
- Moved broad infrastructure docs from homelab to infra root:
  - `infrastructure-tools.md` Ã¢â‚¬â€ tools reference for Alienware + PowerEdge
  - `alienware-vs-poweredge.md` Ã¢â‚¬â€ workload split decision rule
- Created `INFRASTRUCTURE.md` Ã¢â‚¬â€ strategic backlog and task list
- Established priority order for infrastructure work:
  1. Directory structure + naming conventions
  2. Project templates
  3. Multi-system sync strategy (deadline: 2026-06-02)
  4. Automation of recurring tasks

**Where we stopped:**
- Infra repo initialized and pushed to GitHub
- Infrastructure backlog documented and prioritized
- Task list created (internal tracking)

**Next up:**
- Task #1: Audit and document directory structure + naming conventions
- Define directory hierarchy standards
- Establish file naming conventions
- Document project organization strategy


## 2026-05-30 - Internal ecosystem portal design handoff

**What we did:**
- Decided the internal projects page should be an Atlas/Tailscale-only ecosystem portal rather than another public Command Center-style page.
- Settled on a single source of truth above the repos, wiki, Command Center, homelab, dashboards, agents, and sites.
- Chose visibility levels: `public`, `private`, and `sensitive`, with UHaul Planner moved behind a Sensitive / IP filter and removed from public Command Center until IP direction is clear.
- Agreed the portal should become a comprehensive launcher plus status/control surface, starting with launcher/status-ready foundations.

**Where we stopped:**
- No implementation started yet; we intentionally kept this as design context for a fresh implementation thread.
- Recommended placement: canonical registry in `infra/ecosystem.json`; internal portal UI/deploy assets under `infra/internal-portal`, served privately from Atlas/Tailscale.

**Next up:**
- In a fresh desktop Codex session rooted at `C:\Users\drewb\Documents\GitHub\infra`, design and implement the internal ecosystem portal around the canonical registry.
- Include UHaul Planner public visibility cleanup in the implementation plan.

## 2026-05-30 - Track lead-gen-agent as a project

**What we did:**
- Added `lead-gen-agent` to `infra/repos.json` so clone/update tooling treats it as an agent repo.
- Added `lead-gen-agent` to `ecosystem.json` and the internal portal registry contract.
- Added an Atlas wiki project page and linked it from the project and agent catalogs.
- Confirmed `DrewBeFree/lead-gen-agent` now has `main` as its GitHub default branch.
- Merged infra PR #4 and deployed the updated Atlas wiki plus internal portal registry.

**Where we stopped:**
- `infra/main` includes the lead-gen-agent project tracking docs.
- Atlas wiki verifies `http://atlas/wiki/projects/lead-gen-agent/`.
- Atlas internal portal registry verifies `lead-gen-agent` in `http://atlas/ecosystem/ecosystem.json`.

**Next up:**
- Continue lead-gen implementation from `DrewBeFree/lead-gen-agent`.

## 2026-05-30 03:05 EDT - Build internal ecosystem portal

**What we did:**
- Created `feat/internal-ecosystem-portal` in `infra` and built the canonical `ecosystem.json` registry with repos, services, dashboards, docs, deploy targets, GitHub links, local paths, live URLs, visibility levels, and status/control metadata.
- Added the Atlas/Tailscale-only static portal under `internal-portal/`, including search, visibility/category filters, launcher links, service/dashboard sections, docs links, and control-ready action buttons.
- Marked UHaul Planner as `sensitive`, added the Sensitive / IP filter requirement, and removed it from the public Command Center on its own matching branch.
- Added a Node contract test suite for the registry, portal, UHaul sensitivity, and public Command Center cleanup; verified the portal in the in-app browser.

**Where we stopped:**
- Infra branch `feat/internal-ecosystem-portal` has new uncommitted portal/registry files plus pre-existing uncommitted `SESSION_LOG.md` and `wiki/docs/index.md` changes that were already present at session start.
- Command Center branch `feat/internal-ecosystem-portal` has the UHaul public card and scan-line entry removed.

**Next up:**
- Review and commit/push the infra and Command Center branches.
- Deploy `internal-portal/` plus `ecosystem.json` to Atlas and wire nginx at `http://atlas/ecosystem/`.
- Implement the actual UHaul edge/IP restriction before exposing it anywhere public again.

## 2026-05-30 03:05 EDT - Polish portal preview and link behavior

**What we did:**
- Reworked the internal portal UI into a darker, sleeker operator-console style.
- Fixed local-preview link behavior so Atlas wiki/docs links resolve to local markdown files while previewing from `127.0.0.1`.
- Changed status/control buttons from disabled placeholders into a details drawer that shows the intended command, docs, links, and deploy targets.
- Added a Node-based `internal-portal/dev-server.mjs` preview server and started it live at `http://127.0.0.1:8765/internal-portal/`.

**Where we stopped:**
- The local preview server is running as Node process `15280`.
- HTTP checks for the portal, `ecosystem.json`, and a local wiki project doc all returned `200`.
- Browser automation transport dropped during the visual refresh, but the in-app browser is already pointed at the live preview URL and can be refreshed manually.

**Next up:**
- Visually review the redesigned portal in the in-app browser.
- Commit/push both feature branches when the look and behavior feel right.
- Deploy the same assets to Atlas under `http://atlas/ecosystem/`.

## 2026-05-30 03:05 EDT - Commit, push, and deploy ecosystem portal

**What we did:**
- Fast-forward merged `feat/internal-ecosystem-portal` into `main` for both `infra` and `drewbefree-command-center`.
- Pushed `main` for both repos to GitHub.
- Pulled `infra` on Atlas and deployed the internal portal under the existing nginx root at `/opt/homelab-status-dashboard/ecosystem/`.
- Verified `http://atlas/ecosystem/` and `http://atlas/ecosystem/ecosystem.json` both return `200`; verified deployed JSON schema is `drewbefree.ecosystem.v1`.
- Updated deploy docs and registry metadata to use the live sudo-free Atlas path.

**Where we stopped:**
- The portal is live on Atlas at `http://atlas/ecosystem/`.
- UHaul Planner is removed from public Command Center and tracked as sensitive in the portal registry.
- The actual UHaul IP/edge restriction is still future work.

**Next up:**
- Review the live Atlas portal from Tailscale.
- Open/seed GitHub Project issues for the remaining portal control hooks, UHaul restriction, and possible future Leantime evaluation.

## 2026-05-30 03:05 EDT - Add ecosystem tracking backlog item

**What we did:**
- Added a dedicated `BACKLOG.md` item for standardizing GitHub Projects + Issues across the ecosystem.
- Captured the canonical board decision, fields, labels, known unfinished portal/UHaul work, and future sync between `BACKLOG.md`, session logs, GitHub Issues, and the internal portal.

**Where we stopped:**
- The backlog now has a ready item named `Ecosystem project tracking â€” standardize GitHub Projects + Issues`.

**Next up:**
- Inventory existing GitHub Projects, choose the canonical ecosystem board, then seed issues for the known unfinished work.

## 2026-05-30 03:11 EDT - Logoff checkpoint after ecosystem portal deploy

**What we did:**
- Confirmed `infra/main` and `drewbefree-command-center/main` are pushed after the ecosystem portal work.
- Confirmed the internal portal is deployed on Atlas at `http://atlas/ecosystem/`.
- Corrected the ecosystem session-log headings to include timestamps.

**Where we stopped:**
- `drewbefree-command-center` is clean on `main`.
- `infra` is on `main` with only the pre-existing `wiki/docs/index.md` timestamp edit still uncommitted.
- Local preview on `127.0.0.1:8765` is no longer needed because Atlas is live.

**Next up:**
- Start a fresh session for GitHub Projects/Issues cleanup, Leantime evaluation planning, or UHaul IP/edge restriction work.

## 2026-05-30 â€” LLM Debate Union Atlas deployment plan

**What we did:**
- Added infra wiki workflow plan for deploying LLM Debate Union on Atlas with PocketBase, a cloud LLM gateway, and a Postgres + pgvector memory-vault path.
- Linked the workflow from the LLM Debate Union project wiki page.
- Created branch `feat/llm-debate-union-atlas-pocketbase-plan` for infra wiki changes.
- Verified Atlas identity and service context: Dell PowerEdge R720, Ubuntu 24.04, Tailscale `100.71.165.80`.

**Where we stopped:**
- Infra wiki changes are local on the feature branch and not committed yet.
- Postgres + pgvector installation on Atlas is blocked by sudo/Docker permissions.

**Next up:**
- Commit/push the infra wiki plan after final review.
- Add service documentation under homelab/infra once Postgres and the LLM gateway are live.

## 2026-05-30 17:32:00 -04:00 - Atlas Postgres pgvector memory vault

**What we did:**
- Verified Atlas Docker/Compose, PocketBase, native Postgres, and sudo state from the LLM Debate Union workspace.
- Confirmed Docker Compose is available and existing Atlas containers are healthy; native Postgres was not installed.
- Confirmed `sudo -n` still requires a password for `drew`, so provisioned Postgres through Docker without sudo.
- Created `/home/drew/services/postgres-memory-vault` with `pgvector/pgvector:pg16`, database `ai_memory`, local-only bind `127.0.0.1:5432`, and restart policy `unless-stopped`.
- Verified `vector` extension, `chat_threads`, `chat_messages`, `chat_embeddings`, a rollback smoke insert, and container health after restart.

**Where we stopped:**
- Atlas now runs `postgres-memory-vault` as the long-term AI memory/search database alongside PocketBase.
- The secret `.env` lives only on Atlas at `/home/drew/services/postgres-memory-vault/.env` with `600` permissions.

**Next up:**
- Document the repeatable schema in the app repo `memory-db/` task.
- Wire future gateway/ingestion workers to `postgres://ai_memory:<secret>@127.0.0.1:5432/ai_memory` from Atlas-local services only.

## 2026-05-30 18:18:00 -04:00 - Merge LLM Debate Union Atlas infra branch

**What we did:**
- Committed the Atlas memory vault service session-log update on `feat/llm-debate-union-atlas-pocketbase-plan`.
- Pushed the feature branch, fast-forward merged it into `main`, and pushed `infra/main` to GitHub.
- Confirmed the related app branch `feat/atlas-pocketbase-cloud-llm` was also merged and pushed to `llm-debate-union/main`.

**Where we stopped:**
- `infra/main` includes the LLM Debate Union Atlas workflow docs and memory-vault service log.
- Atlas `postgres-memory-vault` is live and verified.

**Next up:**
- Continue app-side memory schema/docs and cloud gateway work from `llm-debate-union/main`.

## 2026-05-30 18:29:00 -04:00 - Track LLM Debate Union Atlas testing in GitHub Project

**What we did:**
- Created five testing issues in `DrewBeFree/llm-debate-union` for PocketBase, Postgres/pgvector, cloud gateway, ingestion, and repeatable testing docs.
- Added issues #4-#8 to GitHub Project #7, `Infra`.
- Verified the Infra project now has six items total, including the existing wiki deploy item plus the five LLM Debate Union testing items.

**Where we stopped:**
- Atlas testing work is represented in the GitHub Project with status `To triage`.

**Next up:**
- Triage the project items and continue implementation from the LLM Debate Union memory schema/docs and gateway tasks.

## 2026-05-31 00:18:00 -04:00 - Install Leantime planning cockpit on Atlas

**What we did:**
- Installed Leantime 3.8.0 on Atlas as a Docker Compose stack at `/home/drew/services/leantime`.
- Bound the app to the Atlas Tailscale IP on port `8095` and verified it at `http://atlas:8095`.
- Completed first-run setup for `drew@atlas.local`; generated admin credentials live only on Atlas in `/home/drew/services/leantime/admin-login.txt`.
- Seeded Leantime with current projects and tasks from the Infra project, LLM Debate Union testing issues, and infra backlog/current coordination items.
- Updated `ecosystem.json` and `wiki/docs/infrastructure/services.md` to include Leantime.
- Verified login redirect, container health after restart, and seeded task counts by project.

**Where we stopped:**
- Leantime is live as the private planning cockpit.
- Local infra and app session logs have uncommitted updates from this install.

**Next up:**
- User should log in and review the first cockpit pass.
- Decide whether to add a lightweight GitHub-to-Leantime sync script.

## 2026-05-31 15:01:20 -04:00 - Accordion ecosystem sitemap

**What we did:**
- Reworked the internal portal's primary view into a sitemap/org-chart style ecosystem map.
- Added accordion branches for Public Surface, Private Workbench, Sensitive / Controlled, Atlas Operations, and Docs & Planning.
- Kept branch counts visible while collapsing detailed nodes by default; search/filter views auto-expand matching branches.
- Verified the local preview at `http://127.0.0.1:8765/internal-portal/`, including an interaction check where `uhaul` opens only the sensitive UHaul Planner branch.
- Ran `node --test internal-portal/portal.test.mjs`, `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, and `git diff --check`.
- Fast-forward merged `feat/ecosystem-portal-sitemap` into `main`, pushed `infra/main`, and deployed to Atlas.

**Where we stopped:**
- Atlas portal is live at `http://atlas/ecosystem/` with the accordion sitemap assets deployed.
- `http://atlas/ecosystem/` and `http://atlas/ecosystem/ecosystem.json` both return `200`.
- Local preview server is running on `127.0.0.1:8765` for immediate browser review.

**Next up:**
- Review the sitemap/accordion feel in the browser and tune branch labels, grouping, or default-open behavior if needed.
- Continue future backlog items: UHaul IP/edge restriction, portal control hooks/runbooks, and Leantime/GitHub planning sync.

## 2026-05-31 15:36:21 -04:00 - Portal sidebar navigation and rendered wiki links

**What we did:**
- Added a left sidebar navigator to the internal portal with expandable registry-driven groups matching the sitemap branches.
- Replaced the sitemap's native details accordions with custom expandable sections so node lists ease in smoothly as branches open.
- Updated local Atlas wiki URL mapping to use rendered `wiki/site` pages instead of raw `wiki/docs/*.md` Markdown.
- Added a dev-server rewrite so old local `/wiki/docs/.../*.md` URLs serve the corresponding rendered MkDocs page.
- Verified local preview at `http://127.0.0.1:8765/internal-portal/`; the sidebar renders, medium-width toolbar no longer overflows, and `/wiki/docs/agents-and-skills/agents.md` returns rendered HTML.
- Ran `node --test internal-portal/portal.test.mjs`, `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, and `git diff --check`.
- Fast-forward merged `feat/portal-sidebar-wiki-links` into `main`, pushed `infra/main`, and deployed to Atlas.

**Where we stopped:**
- Atlas portal is live at `http://atlas/ecosystem/` with sidebar navigation and smooth sitemap branch expansion.
- `http://atlas/ecosystem/`, `http://atlas/ecosystem/ecosystem.json`, and `http://atlas/wiki/agents-and-skills/agents/` return `200` with rendered HTML where applicable.
- Local preview server is running on `127.0.0.1:8765` with the updated dev-server rewrite active.

**Next up:**
- Review the sidebar grouping/order in the browser and decide whether sidebar item clicks should open resources directly or focus/open the matching portal detail drawer.
- Continue future backlog items: UHaul IP/edge restriction, portal control hooks/runbooks, and Leantime/GitHub planning sync.

## 2026-05-31 17:51:10 -04:00 - Structural ecosystem map and catalog density pass

**What we did:**
- Reworked the portal map columns around local GitHub workspace structure: Agents, Apps, Homelab, Infra, Notes, and Sites.
- Changed map expansion to a global expand/collapse state so clicking any map header opens or closes all columns together with eased panel motion.
- Normalized expanded map column heights across wrapped rows with CSS grid row stretching.
- Dedupe-filtered sidebar/map branch display entries by label so repeated resources like Atlas Wiki do not appear twice in the navigator.
- Replaced the Services & Dashboards card grid with compact service-catalog rows containing inline state, visibility/type badges, target text, and tight right-side actions.
- Made the UHaul sensitive banner conditional on UHaul Planner being visible under the active search/filter state.
- Added the `@DrewBeFree Ecosystem` header identity, bundled `internal-portal/assets/pixelated-drew.png`, and added a served-file last-updated indicator in the header.
- Added fade-in motion to portal surfaces and dynamic rows/cards.
- Verified locally in the in-app browser: avatar loads, structural map buckets render, all map columns expand together, heights sync, sidebar duplicates are gone, compact ops rows render, and public filtering hides UHaul Planner plus its banner.
- Ran `node --test internal-portal/portal.test.mjs`, `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, and `git diff --check`.
- Fast-forward merged `feat/portal-structural-map-density` into `main`, pushed `infra/main`, and deployed to Atlas.

**Where we stopped:**
- Atlas portal is live at `http://atlas/ecosystem/` with the structural map, compact ops rows, header avatar, fade motion, and conditional UHaul banner.
- `http://atlas/ecosystem/`, `http://atlas/ecosystem/ecosystem.json`, and `http://atlas/ecosystem/assets/pixelated-drew.png` all return `200`.
- Local preview server is still running on `127.0.0.1:8765`.

**Next up:**
- Review the portal visually on Atlas and decide whether sidebar item clicks should open external resources directly or select/focus the matching portal detail drawer first.
- Consider adding live health data from OpenObserve/Prometheus/Better Stack as a telemetry layer under the existing ecosystem catalog.

## 2026-05-31 18:16:12 -04:00 - Portal filter modal pass

**What we did:**
- Replaced the always-visible visibility and type segmented controls with a single compact `Filters` button in the toolbar.
- Added a centered filter modal containing the existing Visibility and Type controls.
- Kept the active filter state visible on the toolbar button as `Visibility / Type`.
- Wired modal open, close, Escape handling, summary updates, and existing filter behavior without changing the registry contract.
- Verified locally in the in-app browser that the modal opens, Public/Apps filters update the summary and results, and closing the modal resets `aria-expanded`.
- Ran `node --test internal-portal/portal.test.mjs`, `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, and `git diff --check`.
- Fast-forward merged `feat/portal-filter-modal` into `main`, pushed `infra/main`, and deployed to Atlas.

**Where we stopped:**
- Atlas portal is live at `http://atlas/ecosystem/` with search plus a single filter modal button.
- `http://atlas/ecosystem/` and `http://atlas/ecosystem/ecosystem.json` return `200`; deployed HTML/JS include `filterModal` and `openFilterModal`.
- Local preview server is still running on `127.0.0.1:8765`.

**Next up:**
- Review the filter modal on Atlas and decide whether filter changes should auto-close the modal after selection or stay open for multi-step filtering.
- Continue exploring live health/telemetry integration under the ecosystem catalog.

## 2026-05-31 20:28:29 -04:00 - Portal sidebar app icons

**What we did:**
- Added app icons beside each entry in the Apps sidebar group, using bundled local assets instead of remote favicon guesses.
- Added a local AI Dog Trainer SVG icon and reused the Drew avatar for the DrewBeFree Profile sidebar row.
- Included Public Command Center in the Apps icon treatment so every visible Apps sidebar row has an image icon.
- Removed the redundant descriptive subtext from sidebar entries, keeping the rows compact and launcher-like.
- Verified locally in the in-app browser that the Apps sidebar has 14 rows, 14 icon slots, 14 image icons, and 0 legacy small subtext labels.
- Ran `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, `node --test internal-portal/portal.test.mjs`, and `git diff --check`.
- Fast-forward merged `feat/sidebar-app-icons` into `main`, pushed `infra/main`, and deployed to Atlas.

**Where we stopped:**
- Atlas portal is live at `http://atlas/ecosystem/` with sidebar app icons and compact no-subtext rows.
- `http://atlas/ecosystem/` and `http://atlas/ecosystem/assets/app-icons/ai-dog-trainer.svg` both return `200`.
- Latest portal commit on `main` is `8d579ec` (`feat: add portal sidebar app icons`).

**Next up:**
- Review the icon sizing/visual rhythm on Atlas and decide whether non-app sidebar groups should get their own smaller glyph treatment too.
- Continue exploring live health/telemetry integration under the existing ecosystem catalog.

## 2026-05-31 20:45:35 -04:00 - Portal sidebar icon gradient polish

**What we did:**
- Updated the Apps sidebar icon tiles to use a blue-to-gray gradient background with a subtle light border and inset shine.
- Inset the app image glyphs so the gradient background remains visible behind each app icon.
- Verified locally in the in-app browser that the Apps sidebar still has 14 rows, 14 icon slots, 0 old subtext labels, and the computed icon background is the new `linear-gradient(145deg, ...)`.
- Ran `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, `node --test internal-portal/portal.test.mjs`, and `git diff --check`.
- Fast-forward merged `feat/sidebar-icon-gradient` into `main`, pushed `infra/main`, and deployed to Atlas.

**Where we stopped:**
- Atlas portal is live at `http://atlas/ecosystem/` with blue-to-gray gradient app icon backgrounds.
- `http://atlas/ecosystem/` returns `200`, and deployed `style.css` includes the icon gradient rule.
- Latest portal style commit on `main` is `9c672ee` (`style: add sidebar app icon gradients`).

**Next up:**
- Review the gradient strength on Atlas and tune the inset/padding if the app glyphs feel too small.
- Continue exploring live health/telemetry integration under the existing ecosystem catalog.

## 2026-05-31 20:55:31 -04:00 - Portal promoted to Atlas homepage

**What we did:**
- Updated the internal portal deploy script so `http://atlas/` becomes a lightweight redirect to `/ecosystem/`.
- Preserved the previous Homelab/Atlas status dashboard under `/status/` on first deploy.
- Updated `ecosystem.json` so the internal portal owns `http://atlas/`, while the old status dashboard points to `http://atlas/status/`.
- Updated local preview URL mapping, portal README, and tests for the new Atlas homepage behavior.
- Ran `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, `node --test internal-portal/portal.test.mjs`, `node -e` JSON parse validation for `ecosystem.json`, and `git diff --check`.
- Fast-forward merged `feat/portal-atlas-home` into `main`, pushed `infra/main`, and deployed to Atlas.

**Where we stopped:**
- Opening `http://atlas/` in the in-app browser redirects to `http://atlas/ecosystem/` and shows the portal brand.
- `http://atlas/ecosystem/` returns `200`.
- `http://atlas/status/` returns `200` and preserves the old status dashboard.
- Latest homepage commit on `main` is `d56a029` (`feat: make portal the atlas homepage`).

**Next up:**
- Review the new homepage flow on Atlas and decide whether `/ecosystem/` should remain visible or whether nginx should serve the portal directly at `/` later.
- Continue exploring live health/telemetry integration under the existing ecosystem catalog.

## 2026-05-31 21:16:42 -04:00 - UHaul banner default-homepage fix

**What we did:**
- Diagnosed why the UHaul sensitive banner still appeared on the portal homepage: `renderAttention()` treated the default `All / All` view as an active visible UHaul result.
- Changed the banner condition so it only appears when UHaul is visible and the user has explicitly surfaced it by searching `uhaul`/`u-haul` or filtering to `Sensitive`.
- Updated the portal static test contract to assert the new `uhaulIntent` behavior.
- Verified locally that the default homepage hides `#uhaulBanner`.
- Ran `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, `node --test internal-portal/portal.test.mjs`, `node -e` JSON parse validation for `ecosystem.json`, and `git diff --check`.
- Fast-forward merged `fix/uhaul-banner-intent` into `main`, pushed `infra/main`, and deployed to Atlas.

**Where we stopped:**
- Opening `http://atlas/` redirects to `http://atlas/ecosystem/` and the UHaul banner is hidden by default.
- Deployed `app.js` includes the `uhaulIntent` condition.
- Latest fix commit on `main` is `ab952ba` (`fix: hide uhaul banner until explicitly surfaced`).

**Next up:**
- Review whether the UHaul app row itself should remain visible in the default Apps sidebar, or whether sensitive apps should also require an explicit Sensitive filter.
- Continue exploring live health/telemetry integration under the existing ecosystem catalog.

## 2026-05-31 21:38:24 -04:00 - Unified portal filters and compact rows

**What we did:**
- Removed the dedicated UHaul sensitive banner from the portal entirely.
- Replaced repository cards with compact catalog rows using inline visibility/type/state badges, target text, and `Open`/`Details` actions.
- Moved deeper repository/service/dashboard info into the existing detail drawer so rows stay dense while still exposing links, docs, deploy targets, and command hooks.
- Changed filtering to use one shared `matchesItemFilters()` path across repositories, services, dashboards, docs, map nodes, and sidebar groups.
- Verified locally that the Sensitive filter leaves only sensitive rows across repo/ops/docs streams, and the Apps filter includes app repos plus app-bucket dashboard entries.
- Verified locally that rows render at compact medium-width heights with no repository cards and no UHaul banner node.
- Ran `node --check internal-portal/app.js`, `node --check internal-portal/dev-server.mjs`, `node --test internal-portal/portal.test.mjs`, `node -e` JSON parse validation for `ecosystem.json`, and `git diff --check`.
- Fast-forward merged `feat/portal-unified-filter-density` into `main`, pushed `infra/main`, and deployed to Atlas.

**Where we stopped:**
- Opening `http://atlas/` redirects to `http://atlas/ecosystem/`.
- Atlas portal has no `uhaulBanner`, no repository cards, 24 compact repo rows, 16 ops rows, and 5 docs rows in the default view.
- Deployed HTML includes `catalog-list`, and the browser check confirmed row actions are `Open` and `Details`.
- Latest feature commit on `main` is `0dd1ee2` (`feat: unify portal filters and compact directory`).

**Next up:**
- Do a dedicated mobile viewport review and tune the one-column row stacking, sidebar group behavior, and topbar density.
- Continue exploring live health/telemetry integration under the existing ecosystem catalog.

## 2026-06-02 16:41:52 -04:00 - Portal infographic map prototype

**What we did:**
- Created a visual mockup for three ecosystem map directions and chose a hybrid metro/topology direction.
- Documented the approved design and implementation plan under `docs/superpowers/`.
- Replaced the internal portal accordion sitemap with a clickable infographic-style system map.
- Added zones for Source + Repos, Atlas Core, Alienware Local Compute, Public Edge, Docs + Planning, and Sensitive Controls.
- Made Alienware visible as its own local compute/workstation zone with Ollama, Open WebUI, OpenClaw, LLM Debate Union, Lead Gen Agent, and Ollama Monitoring represented from the canonical registry.
- Preserved shared search/filter behavior and existing detail drawer launch behavior from map nodes.
- Fixed the map host classifier so GitHub repository URLs do not make private repos appear in Public Edge.
- Confirmed the `surfthewebb.com` note as a taxonomy guard: custom/public domains should not force items into the `sites` repo bucket; repo family remains based on canonical local path/category.
- Ran `node --test internal-portal/portal.test.mjs` successfully after rerunning outside the Windows sandbox spawn restriction.
- Verified locally in the in-app browser at `http://127.0.0.1:8765/internal-portal/` that the map renders, Alienware appears, clicking the Alienware zone opens Ollama details, and filtering narrows the whole portal.

**Where we stopped:**
- Work is on branch `feat/portal-infographic-map` and ready to merge after review/commit.
- The local portal preview server is running on `http://127.0.0.1:8765/internal-portal/`.

**Next up:**
- Do a dedicated mobile viewport pass for the new map and sidebar together.
- Merge to `main`, push, and deploy to Atlas when approved.

## 2026-06-02 16:59:34 -04:00 - Ollama Monitoring portal links

**What we did:**
- Traced the missing Grafana/Ollama Monitoring links to thin metadata in `ecosystem.json`.
- Updated the `Ollama Monitoring` dashboard entry to open the provisioned Grafana dashboard route at `http://localhost:3000/d/ollama-overview/ollama-overview`.
- Added Prometheus, README, setup, Grafana dashboard JSON, and docker-compose deploy metadata to the dashboard entry.
- Added `Ollama Monitoring README` and `Ollama Monitoring Setup` to the main portal Docs stream.
- Added a portal regression test for the Grafana URL, docs, and Alienware docker-compose deploy target.
- Verified locally that the portal row Open link points to the Grafana dashboard and the Docs section includes the Ollama Monitoring docs.

**Where we stopped:**
- Work is on branch `fix/ollama-monitoring-links` and ready to merge after commit.
- Local preview remains available at `http://127.0.0.1:8765/internal-portal/`.

**Next up:**
- Commit, merge to `main`, and push.
- Deploy the updated registry/portal to Atlas when ready.

## 2026-06-02 17:16:17 -04:00 - Atlas portal infographic deployment

**What we did:**
- Deployed the updated internal portal to Atlas by pulling `infra/main` and running `internal-portal/deploy.sh` on Atlas.
- Confirmed Atlas pulled through `73dee8c` (`fix: add ollama monitoring links`), including the infographic map work and Ollama Monitoring link/docs metadata.
- Verified `http://127.0.0.1/`, `http://127.0.0.1/ecosystem/`, and `http://127.0.0.1/status/` return `200` from Atlas.
- Verified the deployed portal files include the Grafana dashboard route `http://localhost:3000/d/ollama-overview/ollama-overview`, `Ollama Monitoring README`, `Ollama Monitoring Setup`, and the `Alienware Local Compute` map zone.

**Where we stopped:**
- Atlas portal files are synced to `/opt/homelab-status-dashboard/ecosystem`.
- Atlas home still redirects to `/ecosystem/`, and the old status dashboard remains preserved at `/status/`.
- Local repo is on `main`.

**Next up:**
- Review the deployed portal from the browser at `http://atlas/ecosystem/`.
- Do a dedicated mobile viewport pass for the new infographic map/sidebar layout.

## 2026-06-02 17:23:56 -04:00 - Surf The Webb Framer site tracking

**What we did:**
- Added `Surf The Webb` to `infra/ecosystem.json` as a public `site` managed externally by Framer.
- Kept Framer as the deployment/source-of-truth surface rather than inventing a GitHub checkout.
- Updated portal bucketing so explicit `category: "site"` entries appear under Sites even without a local repo folder.
- Updated launcher action labels so Ollama Monitoring now shows visible `Grafana` and `Prometheus` buttons instead of a generic `Open` button.
- Added regression coverage for external-managed site entries and Surf The Webb specifically.
- Verified locally that the Sites navigator shows 4 entries including Surf The Webb, Surf opens `https://surfthewebb.com/`, and Ollama Monitoring actions show `Grafana`, `Prometheus`, and `Details`.

**Where we stopped:**
- Work is on branch `fix/surf-the-webb-framer-site`.
- Local verification passes, but the branch is not committed, merged, pushed, or deployed yet.

**Next up:**
- Commit, merge to `main`, push, and deploy to Atlas.

## 2026-06-02 17:27:40 -04:00 - Surf The Webb portal deployment

**What we did:**
- Committed `5e2b947` (`fix: track surf the webb framer site`) and fast-forward merged it into `main`.
- Pushed `infra/main` to GitHub.
- Deployed the updated portal to Atlas by pulling `main` and running `internal-portal/deploy.sh`.
- Verified Atlas serves `http://127.0.0.1/` and `http://127.0.0.1/ecosystem/` with `200`.
- Verified deployed files include `Surf The Webb`, `https://surfthewebb.com`, and visible `Grafana` / `Prometheus` action-label logic.

**Where we stopped:**
- Local repo is clean on `main`.
- Atlas portal is deployed from `/opt/homelab-status-dashboard/ecosystem`.

**Next up:**
- Review `http://atlas/ecosystem/` visually and do the dedicated mobile pass.

## 2026-06-02 17:41:49 -04:00 - Derived portal docs index

**What we did:**
- Fixed the portal docs drift where `Docs + Planning` and the lower Docs list only read top-level `registry.docs`, while map/dashboard nodes used nested resource `docs`.
- Added a derived docs index in `internal-portal/app.js` that combines top-level docs with nested docs from repositories, services, and dashboards.
- Removed duplicated top-level Ollama Monitoring docs from `ecosystem.json`; those docs now live with the `Ollama Monitoring` dashboard entry and are surfaced automatically.
- Updated tests to assert the derived docs index exists and that Ollama Monitoring docs are not duplicated into top-level `registry.docs`.
- Verified locally that `Docs + Planning`, the lower Docs list, and Ollama Monitoring row all show the same Grafana/Prometheus/docs metadata path.

**Where we stopped:**
- Work is on branch `fix/portal-derived-doc-index`.
- Verification passes locally, but the fix is not committed, merged, pushed, or deployed yet.

**Next up:**
- Commit, merge to `main`, push, and deploy to Atlas.

## 2026-06-02 18:00:57 -04:00 - Atlas Grafana link correction

**What we did:**
- Corrected the canonical `Ollama Monitoring` dashboard entry in `ecosystem.json` so Grafana and Prometheus link to Atlas (`http://atlas:3000` and `http://atlas:9090`) instead of Alienware-local `localhost` URLs.
- Updated the monitoring deploy target host from `alienware` to `atlas` and marked the status as `live`.
- Updated portal regression coverage to assert the Atlas Grafana/Prometheus URLs and Atlas deploy host.
- Verified the local rendered portal row shows `Grafana` and `Prometheus` actions pointed at Atlas.
- Committed `d9cd0fa` (`fix: point monitoring links at atlas`), merged to `main`, pushed, and deployed the portal on Atlas.
- Verified Atlas serves `/ecosystem/` with `200`, Grafana with `200`, and Prometheus with `302`.

**Where we stopped:**
- The portal behavior fix is committed, pushed, merged, and deployed at `d9cd0fa`.
- Atlas portal files under `/opt/homelab-status-dashboard/ecosystem` include the corrected Atlas monitoring links.

**Next up:**
- Review `http://atlas/ecosystem/` visually from the browser.
- Decide whether to stop any Alienware-local Docker monitoring containers started during diagnosis.

## 2026-06-02 18:11:57 -04:00 - Atlas Grafana port correction

**What we did:**
- Corrected the `Ollama Monitoring` Grafana launcher from `http://atlas:3000` to the browser-facing Atlas Grafana port `http://atlas:3001`.
- Added the full tailnet Grafana URL `http://atlas.tail401605.ts.net:3001/d/ollama-overview/ollama-overview` as an alternate live URL in `ecosystem.json`.
- Updated the compact portal action renderer so duplicate Grafana URLs do not crowd out the Prometheus action.
- Updated portal tests to assert the `3001` Grafana dashboard URL and tailnet alternate.
- Verified locally that the rendered row shows `Grafana` -> `http://atlas:3001/d/ollama-overview/ollama-overview` and `Prometheus` -> `http://atlas:9090/`.
- Committed `23d2a53` (`fix: use atlas grafana port`), merged to `main`, pushed, and deployed to Atlas.
- Verified Atlas serves `/ecosystem/` with `200`, Grafana on `3001` with `302`, and Prometheus with `302`.

**Where we stopped:**
- The portal behavior fix is committed, pushed, merged, and deployed at `23d2a53`.
- Atlas portal files under `/opt/homelab-status-dashboard/ecosystem` include the corrected `3001` Grafana links.

**Next up:**
- Review `http://atlas/ecosystem/` visually from the browser.
- Decide whether to stop any Alienware-local Docker monitoring containers started during diagnosis.

## 2026-06-02 18:36:00 -04:00 - PowerEdge Grafana dashboard route

**What we did:**
- Corrected the Grafana dashboard route from the missing `ollama-overview` path to `http://atlas:3001/d/atlas-overview/poweredge-dashboard`.
- Updated the full tailnet alternate to `http://atlas.tail401605.ts.net:3001/d/atlas-overview/poweredge-dashboard`.
- Updated the dashboard JSON doc link to `https://github.com/DrewBeFree/homelab/blob/main/docs/528/atlas-overview.json`.
- Updated portal regression coverage for the PowerEdge dashboard route and Atlas overview JSON link.
- Verified the local rendered portal row shows `Grafana` -> `http://atlas:3001/d/atlas-overview/poweredge-dashboard` and `Prometheus` -> `http://atlas:9090/`.
- Committed `2a24fa9` (`fix: link poweredge grafana dashboard`), merged to `main`, pushed, and deployed to Atlas.
- Verified Atlas serves `/ecosystem/` with `200`, the PowerEdge Grafana route with `302`, and the deployed registry includes the corrected URLs.

**Where we stopped:**
- The portal behavior fix is committed, pushed, merged, and deployed at `2a24fa9`.
- Atlas portal files under `/opt/homelab-status-dashboard/ecosystem` include the corrected PowerEdge Grafana dashboard route.

**Next up:**
- Review `http://atlas/ecosystem/` visually from the browser and click through the Grafana launcher while authenticated.
- Consider splitting host dashboards and Ollama-specific metrics into separate portal entries if the current `Ollama Monitoring` label feels too broad.

## 2026-06-02 19:05:28 -04:00 - Atlas monitoring entry rename

**What we did:**
- Renamed the monitoring dashboard entry from `Ollama Monitoring` / `ollama-monitoring` to `Atlas / PowerEdge Monitoring` / `atlas-poweredge-monitoring`.
- Updated the summary to describe Atlas PowerEdge host, storage, and local LLM metrics instead of implying the whole dashboard is Ollama-only.
- Pointed the entry `localPath`, docker-compose deploy target, Prometheus config path, and deployment guide at the `homelab/docs/528` monitoring bundle.
- Kept the Ollama exporter README as a supporting doc link because Ollama remains one metric source.
- Updated portal tests to assert the new ID, name, docs, and dashboard route.
- Verified locally that the rendered portal row shows `Atlas / PowerEdge Monitoring` with `Grafana` and `Prometheus` actions, and no `Ollama Monitoring` row.
- Committed `f254194` (`fix: rename atlas monitoring entry`), merged to `main`, pushed, and deployed to Atlas.
- Verified Atlas serves `/ecosystem/` with `200`, and the deployed registry contains `atlas-poweredge-monitoring` / `Atlas / PowerEdge Monitoring`.

**Where we stopped:**
- The portal behavior fix is committed, pushed, merged, and deployed at `f254194`.
- Atlas portal files under `/opt/homelab-status-dashboard/ecosystem` have the corrected monitoring identity.

**Next up:**
- Review `http://atlas/ecosystem/` visually from the browser and click through the Grafana launcher while authenticated.
- Consider a future split between Atlas host monitoring and Ollama-specific metrics if they grow into separate dashboards.

## 2026-06-02 19:18:10 -04:00 - Hermes Atlas ecosystem entry

**What we did:**
- Confirmed Hermes is installed on Atlas at `/home/drew/.hermes/hermes-agent`, with CLI wrapper `/home/drew/.local/bin/hermes`.
- Confirmed the install is git-based from `git@github.com:NousResearch/hermes-agent.git` and reports `Hermes Agent v0.15.1`.
- Added `Hermes Agent` to `ecosystem.json` as a private Atlas `agent-runtime` service.
- Documented safe dashboard access through an SSH tunnel: start Hermes on Atlas with `/home/drew/.local/bin/hermes dashboard --host 127.0.0.1 --port 9119 --no-open --skip-build`, tunnel with `ssh -L 9119:127.0.0.1:9119 atlas`, then open `http://localhost:9119`.
- Added Hermes README and web dashboard README links, install/deploy metadata, and `accessCommands`.
- Updated the portal drawer command rendering to show `accessCommands`, and labeled port `9119` links as `Hermes`.
- Added regression coverage for the Hermes registry entry and access commands.
- Committed `39b56d6` (`feat: track hermes atlas install`), merged to `main`, pushed, and deployed to Atlas.
- Verified Atlas serves `/ecosystem/` with `200`, and the deployed registry includes `hermes-agent`, `Hermes Agent`, `http://localhost:9119`, and `/home/drew/.local/bin/hermes`.

**Where we stopped:**
- The Hermes portal entry is committed, pushed, merged, and deployed at `39b56d6`.
- Local `infra/main` is clean and aligned with `origin/main`.

**Next up:**
- Review `http://atlas/ecosystem/` visually and open the Hermes Details drawer to confirm the access commands are easy to follow.
- Decide whether to start a persistent Hermes dashboard service later; current recommendation is SSH tunnel only because the dashboard can expose API keys.

## 2026-06-02 19:23:05 -04:00 - Hermes dashboard runtime start

**What we did:**
- Diagnosed SSH tunnel errors (`channel open failed: connect failed`) as Atlas having no listener on `127.0.0.1:9119`.
- Confirmed `hermes dashboard --status` reported no running dashboard process.
- Started Hermes dashboard on Atlas bound to localhost only with `/home/drew/.local/bin/hermes dashboard --host 127.0.0.1 --port 9119 --no-open --skip-build`.
- Verified Atlas is listening on `127.0.0.1:9119` with Hermes PID `2692293`.

**Where we stopped:**
- Hermes dashboard is running on Atlas behind localhost-only binding.
- Alienware should connect with `ssh -L 9119:127.0.0.1:9119 atlas`, then open `http://localhost:9119`.

**Next up:**
- If the tunnel still shows connection refused, restart the SSH tunnel after the Atlas dashboard process is running.
- Decide whether Hermes dashboard should remain manual/tunneled or get a user systemd service.

## 2026-06-05 18:10 EDT - Atlas storage, task sync, portal, and Leantime handoff

**What we did:**
- Added the Documents-on-Atlas recommendation to `BACKLOG.md`: Atlas as source of truth, SMB/mapped access for Alienware and MacBook, limited offline cache only if needed, snapshots/versioning, and scheduled rclone backup to Google Drive.
- Added `docs/atlas-documents-hermes-cheap-handoff.md` and a backlog lane for an Atlas safety dashboard plus Hermes handoff/morning briefing work.
- Built `scripts/task_sync.py` and `scripts/ecosystem_task_sync.py` with tests, generated task-sync reports under `data/task-sync/`, and created `docs/task-sync.md`.
- Synced the ecosystem planning shape: 25 Leantime projects, 30 marker-managed Leantime tasks, matching GitHub Issues, matching GitHub Projects, and generated `data/task-sync/links.md`.
- Updated the internal ecosystem portal to load `sync-links.json`, expose per-project GitHub/Leantime/repo/issue links, keep sidebar and main sections collapsed by default, animate accordion opening/closing, and show one Atlas Wiki link plus relevant non-wiki docs.
- Repaired Leantime live state: Drew assigned to all expected projects, NULL project state/active values fixed, and marker-managed task statuses corrected from false Done to New/In Progress/Blocked.
- Hotfixed the running Leantime 3.8.0 container templates for milestone creation, list view, and Kanban rendering, then captured those fixes in `scripts/leantime-hotfixes/`.
- Updated the Atlas Wiki Services page with the planning/sync surfaces and runbook links.

**Where we stopped:**
- Local verification passes for sync tests and portal tests.
- The running Leantime container has the latest Kanban template patch applied, but the authenticated browser was at login, so final Kanban visual confirmation still needs Drew after login/refresh.
- GitHub still has 27 open Projects because `** Project Template **` and `U-Haul Load Planner Roadmap` remain extra boards outside the 25 expected ecosystem projects.

**Next up:**
- Refresh Leantime Kanban after login; if it still fails, capture the newest stack trace and update `scripts/leantime-hotfixes/`.
- Decide whether to archive the two extra GitHub Projects.
- Decide whether to create a dedicated `DrewBeFree/leantime-atlas` repo for durable Leantime overlays/image patches.

## 2026-06-06 01:14 EDT - Lead Desk ecosystem priority tile

**What we did:**
- Added the Lead Gen Agent Lead Desk Hub live URL to `ecosystem.json`.
- Added a top-strip `Likely Leads` tile in the internal ecosystem portal that links to `http://127.0.0.1:3027`.
- Wired the tile to read `http://127.0.0.1:8017/api/dashboard` and show the high-fit lead count when the local Lead Desk backend is running.
- Deployed the updated portal files to Atlas at `/opt/homelab-status-dashboard/ecosystem`.

**Where we stopped:**
- `http://atlas/ecosystem/` shows `3 Likely Leads` in the top dashboard strip and links to the local Lead Desk.
- The Lead Desk local backend/frontend are running on ports `8017` and `3027`.

**Next up:**
- Keep the tile dynamic once the collector/digest worker replaces the seeded review queue.

## 2026-06-06 02:05 EDT - Mobile portal navigator and priority operations links

**What we did:**
- Created branch `feat/mobile-ops-portal-links`.
- Added a real off-canvas mobile navigator to the internal ecosystem portal.
- Added first-viewport priority links for Lead Desk, AI Dashboard/Grafana, Leantime, and Hermes.
- Changed Lead Desk portal links from `127.0.0.1` to Alienware Tailscale `http://100.117.87.57:3027`.
- Changed Hermes from a broken direct `localhost:9119` phone link into a priority button that opens the Hermes details drawer and tunnel instructions.
- Deployed the updated portal files and `ecosystem.json` to Atlas.

**Where we stopped:**
- `http://atlas/ecosystem/` shows the priority links and mobile navigator.
- Browser checks confirmed the Lead Desk link points to Tailscale and Hermes opens the details drawer.
- Portal tests pass.

**Next up:**
- Keep the priority link list curated as more operator surfaces become always-on.

## 2026-06-06 02:35 EDT - Hermes mobile Tailscale proxy

**What we did:**
- Created branch `feat/hermes-mobile-proxy`.
- Set up a user-level nginx proxy on Atlas at `http://100.71.165.80:9119`.
- Kept Hermes itself bound to `127.0.0.1:9119` and forwarded to it locally.
- Added Basic Auth on the proxy and verified unauthenticated requests return `401`.
- Enabled `hermes-mobile-proxy.service` as a user systemd service; `linger=yes` is active for Drew so it can survive login sessions.
- Updated `ecosystem.json`, the internal portal Hermes priority link, and added `scripts/hermes-mobile-proxy/` runbook/templates.
- Deployed the updated internal portal files and registry to Atlas.

**Where we stopped:**
- `http://100.71.165.80:9119` returns the Hermes dashboard after Basic Auth.
- `http://atlas/ecosystem/` links Hermes directly to the Tailscale proxy.
- Tailscale Serve remains disabled at the tailnet level, so this uses user nginx instead.

**Next up:**
- Consider rotating the Basic Auth password into a password manager.
- If Tailscale Serve is later enabled, decide whether to replace the user nginx proxy with native Serve.

## 2026-06-06 02:49 EDT - Hermes mobile realtime proxy fixed

**What we did:**
- Investigated mobile Hermes repeatedly prompting for login and chat being unusable.
- Found nginx Basic Auth was challenging Safari's background realtime requests for `/api/ws`, `/api/events`, and `/api/pty`.
- Exempted those realtime endpoints from nginx Basic Auth while keeping Hermes' session-token auth and the Tailscale-only bind.
- Stripped `Origin` for those realtime endpoints so Hermes' loopback-bound WebSocket guard accepts the tokened connection forwarded by local nginx.
- Deployed the updated nginx config to Atlas and restarted `hermes-mobile-proxy.service`.

**Where we stopped:**
- WebSocket probes through `http://100.71.165.80:9119` now return `101` upgrades for `/api/events`, `/api/ws`, and `/api/pty`.
- The dashboard page still requires Basic Auth; invalid realtime tokens are rejected by Hermes without a browser Basic Auth challenge.

**Next up:**
- Reopen or hard-refresh Hermes on mobile and retry chat.
- Consider replacing the Basic Auth layer with native Tailscale Serve if tailnet Serve is enabled later.

## 2026-06-06 02:56 EDT - Hermes proxy Basic Auth password rotated

**What we did:**
- Rotated the Atlas Hermes mobile proxy Basic Auth password for user `drew`.
- Restarted `hermes-mobile-proxy.service`.
- Verified the previous generated password is rejected and the new user-provided password returns the Hermes dashboard.
- Verified the realtime `/api/events` websocket path still upgrades successfully after the rotation.

**Where we stopped:**
- Hermes mobile proxy is active at `http://100.71.165.80:9119`.
- The repo does not store the Basic Auth password or hash.

**Next up:**
- Use the updated password from the user's password manager or shared context when accessing Hermes from mobile.

## 2026-06-08 - Review Grok Leantime sync workflow

**What we did:**
- Confirmed the new Leantime sync work is infra-related, not yes-app related.
- Found the Grok-built central receiver at /home/drew/infra/.github/workflows/receive-task-sync.yml and the app trigger at /home/drew/GitHub/apps/trading-scanner-experimental/.github/workflows/trigger-task-sync.yml.
- Confirmed the trigger dispatches task-sync-request to DrewBeFree/infra with full source_repo payload.
- Confirmed the receiver runs existing ecosystem_task_sync.py paths, then adds a raw issue importer that creates Leantime tickets with task-sync-id: gh-issue:DrewBeFree/trading-scanner-experimental#N markers.
- Noted conflict risk: raw issue import can duplicate BACKLOG-derived tasks that already use task-* markers, because it dedupes only on the gh-issue: marker.

**Where we stopped:**
- The trigger side is structurally compatible with infra.
- The receiver side is useful but should be tightened before broad rollout: remove || true, do dry-run/report gating, unify marker/dedupe behavior, and avoid creating duplicate Leantime tickets for issues already mapped from BACKLOG tasks.

**Next up:**
- Decide whether raw GitHub issue import should be a separate mode or folded into ecosystem_task_sync.py with tests.
- Add tests for gh-issue: mapping and duplicate prevention before enabling this across more repos.


## 2026-06-08 - Leantime sync receiver tracking and project visibility root cause

**What we did:**
- Confirmed Atlas has `gh` installed at `/home/drew/.local/bin/gh`; the earlier failure was a noninteractive PATH issue.
- Added a Hookify warning in the active workspace to avoid repeating PowerShell-vs-SSH syntax bugs with `ssh atlas` commands that include pipes, redirects, heredocs, shell variables, or inline `bash -lc`.
- Reviewed the Grok-built task sync receiver and created infra issue #21 for hardening the raw GitHub issue importer.
- Investigated Leantime project visibility on Atlas: Drew is role `50`, Leantime has 33 projects, Drew has 32 project memberships, and `Trading Scanner Experimental` lacks a Drew relation.
- Found root cause for the menu behavior: `Leantime\Domain\Projects\Services\Projects::getProjectHierarchyAssignedToUser()` hardcodes `accessStatus: 'assigned'`, and the menu calls that method directly.
- Created infra issue #22 for making admin/owner project lists independent from assignment rows and deciding fork vs overlay.
- Added both items to `BACKLOG.md`, pushed them to `main`, collected task-sync exports, and applied Leantime sync. The sync created 13 Infra tasks, including the two new followups.

**Where we stopped:**
- No live Leantime container source patch was applied.
- Recommended path is to stop ad hoc container edits and carry Leantime behavior changes through a fork or documented `leantime-atlas` overlay.
- Remote `main` includes the backlog and task-sync export updates through `9d6df97`.

**Next up:**
- Decide whether to create a public fork of `Leantime/leantime` or a private `leantime-atlas` overlay repo.
- Implement the admin/owner menu visibility patch in that chosen source path, then apply it to Atlas from the documented script.
- Harden the raw issue importer in `scripts/ecosystem_task_sync.py` and add duplicate-prevention tests before broad rollout.

---

## 2026-06-20 - Workspace consolidation pass

**What we did:**
- Reviewed top-level folders on `/home/drew/` for duplication and sprawl.
- Deleted confirmed duplicates and stray items:
  - `/home/drew/internal-portal/` (duplicate of `GitHub/infra/internal-portal/`)
  - `/home/drew/openclaw-agents/` (old experiment)
  - `/home/drew/-n` (stray file from a bad command)
- Moved real projects into the canonical `GitHub/` structure:
  - `llm-debate-union/` â†’ `GitHub/personal/llm-debate-union/`
  - `monitoring/` â†’ `GitHub/infra/monitoring/`
  - `benchmarks/` â†’ `GitHub/infra/benchmarks/`
- Confirmed `ops/` is its own repo (`DrewBeFree/atlas-ops`) and should stay at top level.
- Created two planning artifacts in `atlas-migration-backups/`:
  - `workspace-consolidation-plan.md`
  - `workspace-consolidation-plan.html`
- Added a new wiki page: `wiki/docs/infrastructure/workspace.md` documenting the final layout.
- Created 5 new kanban cards on the `atlas-structure` board (all `ready`):
  - Review services/ folder structure
  - Decide on actions-runner/ and hermes-mobile-proxy/
  - Link workspace.md in wiki navigation
  - Reconcile old .ai/ per-project plan with current consolidation
  - Update BACKLOG.md with consolidation outcomes
- Clarified that Hermes Kanban triage is currently manual (no auto-triage from chat).

**Where we stopped:**
- Left `services/`, `actions-runner/`, `hermes-mobile-proxy/`, and `atlas-migration-backups/` at top level for now.
- Did not update `BACKLOG.md` or the old `.ai/` plan yet.

**Next up:**
- Review the 5 new kanban cards in the next session.
- Decide on the remaining top-level folders.
- Optionally reconcile the older per-project `.ai/` cleanup plan.


## 2026-06-22 - Public portal and DrewBeFree DNS triage

**What we did:**
- Confirmed Atlas is the canonical workspace; Alienware no longer has the GitHub checkout.
- Verified `drewbefree.com` still returns a Cloudflare Access redirect from Atlas, while several public app subdomains are NXDOMAIN.
- Confirmed GitHub Pages serves `food`, `soccer`, and `uhaul` correctly when DNS is forced to GitHub Pages, so the app repos/CNAME files are healthy.
- Installed and enabled `classic-inbox-redirect.service` on Atlas. It listens on `127.0.0.1:3037` and redirects to `https://leads.drewbefree.com/`, preserving the path.
- Added `classic-inbox.drewbefree.com` to the live Atlas `cloudflared` ingress and validated the rule.
- Attempted `cloudflared tunnel route dns` for `classic-inbox.drewbefree.com`; Atlas still has the Kybernet-zone cloudflared cert, so it created/targeted the wrong `classic-inbox.drewbefree.com.kybernet.tech`-style route instead of a DrewBeFree-zone record.

**Where we stopped:**
- The Atlas redirect origin and tunnel ingress are ready, but `classic-inbox.drewbefree.com` is still NXDOMAIN until the DrewBeFree Cloudflare zone gets a DNS record.
- `drewbefree.com` is still protected by Cloudflare Access from unauthenticated Atlas curl.
- Missing public DNS records: `uhaul`, `soccer`, `food`, `snap`, `recap`, and `photography` under `drewbefree.com`.

**Next up:**
- In the DrewBeFree Cloudflare zone, turn the apex and `www` back to public GitHub Pages access, preferably DNS-only, and remove `drewbefree.com` from the Access app.
- Add DNS-only CNAMEs to `drewbefree.github.io` for `uhaul`, `soccer`, `food`, `snap`, `recap`, and `photography`.
- Add `classic-inbox.drewbefree.com` as a proxied tunnel CNAME to `188e5c59-c931-49a2-84c9-6646aadcd3c9.cfargotunnel.com`, keeping the origin as the redirect-only service.
- Clean up the accidental Kybernet-zone `classic-inbox.drewbefree.com.kybernet.tech` DNS record if it appears in the Kybernet Cloudflare dashboard.

## 2026-06-22 - Local classic inbox redirect for in-app browser

**What we did:**
- Fixed the immediate in-app browser target `http://127.0.0.1:3037/anything` on Alienware by starting a persistent hidden local Node redirect helper.
- The helper listens on `127.0.0.1:3037` and redirects paths to `https://leads.drewbefree.com`, matching the Atlas redirect behavior.
- Verified a fresh `curl -I http://127.0.0.1:3037/anything` returns `308 Permanent Redirect` with `Location: https://leads.drewbefree.com/anything`.

**Where we stopped:**
- The current local browser URL should work after refresh.
- This is a local desktop helper, not the final DrewBeFree Cloudflare DNS fix.

**Next up:**
- Finish DrewBeFree Cloudflare-zone DNS/Access changes when zone credentials or dashboard access are available.

## 2026-06-22 - PowerShell SSH quoting guardrail

**What we did:**
- Added a local Hookify rule at `/home/drew/GitHub/infra/.Codex/hookify.warn-powershell-ssh-quoting.local.md`.
- The rule warns on Atlas SSH commands from Windows/PowerShell and explicitly says to avoid complex inline quoting, `$()` substitutions, awk/sed/perl quote soup, here-doc markers, and `$pid` as a loop variable.
- Added `.Codex/*.local.md` to the infra repo `.gitignore` so local Hookify guardrails do not get accidentally committed.

**Where we stopped:**
- The quoting guardrail exists locally on Atlas in the infra repo.
- `.gitignore` is modified in the dirty infra worktree; no commit was made.

**Next up:**
- For future Atlas SSH work from PowerShell, use the base64/stdin script pattern for anything beyond a trivial single command.

## 2026-06-22 - Public DrewBeFree hostname verification

**What we did:**
- Re-checked public DNS and HTTPS for `drewbefree.com`, `www`, and the app hostnames discussed.
- Confirmed `linksy`, `tasks`, `rv`, `poker`, and `homelab` resolve to GitHub Pages and return `200 OK`.
- Confirmed `drewbefree.com` still returns a Cloudflare Access `302` login challenge, and `www` redirects to that protected apex.
- Confirmed `soccer`, `food`, `uhaul`, `snap`, `recap`, and `photography` are still NXDOMAIN.

**Where we stopped:**
- Public accessibility is not fully fixed yet.
- The no-secrets Cloudflare DNS fixer script exists on Atlas at `/home/drew/GitHub/infra/scripts/make_drewbefree_public_dns.py`, but it still needs a DrewBeFree Cloudflare API token to run.

**Next up:**
- Provide/run a Cloudflare token with Zone:Read and DNS:Edit for `drewbefree.com`, or make the equivalent DNS changes in the Cloudflare dashboard.

## 2026-06-22 - Cloudflare token scope troubleshooting

**What we did:**
- User ran the DrewBeFree DNS fixer with a Cloudflare token, but Cloudflare returned zero zones for `drewbefree.com`.
- Scrubbed obvious `CLOUDFLARE_API_TOKEN` / `cfat_` lines from Atlas persistent shell history files without printing the token.
- Updated `/home/drew/GitHub/infra/scripts/make_drewbefree_public_dns.py` to support `CLOUDFLARE_ZONE_ID` as a fallback and to explain the token scope problem more clearly.

**Where we stopped:**
- The token used could not read the `drewbefree.com` zone, likely due to wrong account/scope or missing `Zone -> Zone -> Read` for the DrewBeFree zone.
- The pasted token should be revoked/rotated because it was exposed in chat/terminal.

**Next up:**
- Create a new Cloudflare token scoped to `drewbefree.com` with `Zone -> Zone -> Read` and `Zone -> DNS -> Edit`, or provide `CLOUDFLARE_ZONE_ID` from the zone overview if the token can edit DNS but cannot list zones.

## 2026-06-22 - DrewBeFree public DNS applied and mail-record side effect

**What we did:**
- Verified after the Cloudflare DNS script ran that public app hostnames now resolve to GitHub Pages and return `200 OK`: `soccer`, `food`, `uhaul`, `snap`, `recap`, `photography`, plus existing `linksy`, `tasks`, and `rv`.
- Verified `drewbefree.com` now resolves to GitHub Pages A records and returns `200 OK` over IPv4.
- Found the first version of `make_drewbefree_public_dns.py` deleted apex MX and SPF TXT records while replacing web A records.
- Patched `make_drewbefree_public_dns.py` so it only deletes conflicting web-address records (`A`, `AAAA`, `CNAME`) and preserves mail/verification records.
- Added `/home/drew/GitHub/infra/scripts/restore_drewbefree_email_forwarding_dns.py` to restore Namecheap email forwarding MX records and SPF TXT.

**Where we stopped:**
- Public website/app access is effectively fixed.
- Apex email forwarding DNS still needs restoration: MX records and SPF TXT currently return no public answer.

**Next up:**
- Run the restore helper with a valid Cloudflare token, then verify `drewbefree.com` MX/TXT records are back.
- Revoke/rotate the exposed Cloudflare token after restoration.

## 2026-06-22 - Backlog email DNS restoration instead of fixing now

**What we did:**
- Accepted the decision to leave `drewbefree.com` email forwarding DNS unrestored for now because no email is expected from the domain or subdomains.
- Updated `/home/drew/GitHub/infra/BACKLOG.md` so the DrewBeFree public DNS item reflects that public web/app DNS is restored.
- Added a separate backlog item for future apex email forwarding DNS restoration, pointing to `scripts/restore_drewbefree_email_forwarding_dns.py` if email is needed later.

**Where we stopped:**
- Public web/app DNS remains the priority state.
- Email MX/SPF restoration is intentionally deferred.

**Next up:**
- Rotate/revoke the exposed temporary Cloudflare token.
- If email forwarding is ever needed, run the restore helper with a fresh Cloudflare DNS token and verify MX/TXT.

## 2026-09-16 - Atlas Plex media drive recovery (sdh corruption diagnosis, plan pivot)

**What we did:**
- Investigated a Plex playback failure (404 on transcode) traced to I/O errors on `/dev/sdh` (5.5TB USB backup drive holding the 2.7TB Plex library).
- Set up scoped NOPASSWD sudo (`/etc/sudoers.d/atlas-recovery-readonly`) on atlas for read-only diagnostics (`du`, `wipefs -n`, `smartctl -a` on specific megaraid indices, `dmesg -T`, `crontab -l`).
- Ran read-only planning checks: confirmed sdh1 corruption is far worse than the initial "one weak sector" assessment - 568 EBADMSG/checksum-invalid errors across `media/Apps` (440) and `media/Movies` (128, ~14 distinct titles). Root cause: `ext4_lookup: iget: checksum invalid` from the aborted journal + `norecovery` mount, not ongoing physical failure (no new hardware/USB errors since the original 09:05 event).
- Found the internal disk inventory was incomplete: megaraid physical index 4 (Seagate ST91000640SS, serial 9XG0565000009129TRR1) has SMART failure prediction exceeded + 118 grown defects; an undocumented 5th volume `/mnt/data4` in fstab has been missing since the 2026-08-30 boot; at least 8 physical drives exist behind the PERC (checked to idx 7), not the 6 originally assumed.
- Confirmed iDRAC (10.0.0.38) is unreachable (ARP FAILED) - stale IP or NIC down; no storcli/perccli/lsscsi installed for authoritative slot mapping.
- Decision (user call): abandoned the migrate-off-sdh plan entirely given a seedbox copy exists. Restarted `plexmediaserver` against the existing (unmoved) `/mnt/tofino-media` symlink into the still-mounted, read-only sdh1.
- Verified clean: plex user has world-readable access to the originally-failing title ("Good Luck Have Fun Don't Die (2026)", confirmed NOT among the corrupted files), Plex started clean, played back with no new sdh errors, enabled to survive reboot.

**Where we stopped:**
- Plex is up, enabled, and serving the library from sdh in place. No writes made to sdh/sdg/sda at any point.
- ~14+ movie titles are confirmed corrupted (checksum-invalid inodes) and unplayable; likely a few more once touched. Full list not yet built from an actual Plex library scan.
- iDRAC network access is down - no out-of-band management on atlas currently.
- The internal PERC drive at megaraid index 4 has a SMART failure prediction; its physical bay/enclosure slot was never conclusively identified (iDRAC unreachable, no storcli/perccli). User said the drives have been physically inspected but didn't report which bay is failing.

**Next up:**
- Optionally scan the Plex library and grep the log for transcode failures to build a clean re-download list for the seedbox.
- Fix iDRAC network reachability (10.0.0.38) - separate, lower-priority task.
- Decide whether to replace/RMA the failing internal drive (idx 4, serial 9XG0565000009129TRR1), and whether to investigate the missing `/mnt/data4` volume.
- Consider buying one large drive to consolidate the Plex library off the aging USB enclosure, as originally intended before the plan pivoted.
