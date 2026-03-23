# Recipes

Recipes are composable, schedulable sequences of actions that perform analysis, auditing, deployment, and maintenance tasks. Fully operational with create, run, list, edit, install, and export support.

---

## What Are Recipes?

A recipe is a saved workflow that defines:
- What actions to perform (analyze logs, audit config, check IoC feeds, deploy, etc.)
- What profile/environment to target
- What privilege level is needed
- When and how to run (manual, cron, systemd timer)
- What confirmations are required

Recipes enable repeatable security workflows without re-specifying parameters each time.

---

## Recipe Commands

| Subcommand | Description |
|---|---|
| `recipe create` | Interactive builder for new recipes |
| `recipe run <name>` | Execute a saved recipe |
| `recipe list` | List all available recipes with status |
| `recipe edit <name>` | Edit an existing recipe |
| `recipe install <name>` | Install recipe as cron job or systemd timer |
| `recipe export <name>` | Export recipe as portable YAML |

---

## Creating a Recipe

### Interactive Builder

```
/harden-nginx recipe create

Recipe name (kebab-case): weekly-scan
Description: Weekly full config audit and log analysis
Profile [edge-public/internal-only/api-gateway/static-site/reverse-proxy-app/high-risk-lockdown]: edge-public
Schedule [manual/cron/systemd-timer]: cron

Add steps:
1. Action [analyze-logs/audit-config/check-ioc-feeds/deploy/compact-learnings/sync-repos]: audit-config
   Config paths (comma-separated, or blank for auto-detect):
   Include depth [default 3]: 3

2. Action: analyze-logs
   Log directory [/var/log/nginx]: /var/log/nginx
   Source type [access_log/error_log]: access_log
   Lookback hours [24]: 168

3. Action: compact-learnings
   Dedup strategy [merge/newest/highest-confidence]: highest-confidence

Add another step? [y/n]: n

Max privilege level [R0/R1/W1/W2/X1]: R1
Requires network? [y/n]: n
Confirmation checkpoints (comma-separated step names, or blank):
Environment variables needed (comma-separated, or blank): NGINX_LOG_DIR

Recipe 'weekly-scan' created successfully.
```

### Organic Capture ("Save This Run")

After completing any manual analysis run, the plugin offers to save it as a recipe:

```
Run complete. Save this run as a recipe? [y/n]: y
Recipe name: incident-response-2026-03-23
Description: Incident response workflow from today's analysis
Schedule: manual

Recipe saved.
```

This captures the exact sequence of actions and parameters used in the manual session for future reuse.

---

## Running a Recipe

```
/harden-nginx recipe run weekly-scan

Running recipe: weekly-scan
Profile: edge-public
Steps: 3 (audit-config, analyze-logs, compact-learnings)

Step 1/3: audit-config... PASS (4 findings: 0 high, 2 medium, 2 low)
Step 2/3: analyze-logs... PASS (147 events, 12 findings)
Step 3/3: compact-learnings... PASS (3 entries merged)

Recipe complete. 16 findings total.
```

---

## Listing Recipes

```
/harden-nginx recipe list

Available recipes:
  weekly-scan          Weekly full config audit and log analysis      cron (Sun 02:00)
  daily-log-audit      Analyze nginx access and error logs daily      cron (daily 02:00)
  incident-response    Emergency workflow for active attack           manual
  monthly-audit        Monthly compliance audit with report           systemd-timer (1st)

4 recipes found.
```

---

## Installing a Recipe (Scheduling)

### Cron

```
/harden-nginx recipe install weekly-scan --cron

Installing cron job for 'weekly-scan'...
Cron entry: 0 2 * * 0 /path/to/claude-code run recipe weekly-scan
Installed successfully.
```

### Systemd Timer

```
/harden-nginx recipe install weekly-scan --systemd

Generated:
  outputs/systemd/weekly-scan.service
  outputs/systemd/weekly-scan.timer

Install with:
  sudo cp outputs/systemd/weekly-scan.* /etc/systemd/system/
  sudo systemctl enable --now weekly-scan.timer
```

### Remote

```
/harden-nginx recipe install daily-log-audit --remote

Requires: NH_SSH_HOST, NH_SSH_USER, NH_SSH_KEY environment variables
Deploying cron job to remote host...
Installed successfully on web-prod-01.
```

---

## Exporting a Recipe

```
/harden-nginx recipe export weekly-scan

Exported to: outputs/recipes/weekly-scan.yaml
```

Exported recipes are portable YAML files that can be shared, version-controlled, and imported on other systems.

---

## Recipe Format

Recipes are stored as markdown files with YAML frontmatter in `learnings/recipes/`:

```yaml
---
name: "daily-log-audit"
description: "Analyze nginx access and error logs, produce findings and learnings"
profile: "edge-public"
execution_class: "R0+R1"
requires_network: true
requires_remote_exec: false
required_env_vars:
  - "NGINX_LOG_DIR"
confirmation_checkpoints: []
allows_emergency_mode: false
max_privilege_level: "R1"
schedule_mode: "cron"
steps:
  - action: "analyze-logs"
    params:
      log_dir: "${NGINX_LOG_DIR}"
      source_type: "access_log"
      lookback_hours: 24
  - action: "analyze-logs"
    params:
      log_dir: "${NGINX_LOG_DIR}"
      source_type: "error_log"
      lookback_hours: 24
  - action: "check-ioc-feeds"
    params:
      feed_urls:
        - "cisa-kev"
        - "urlhaus"
        - "threatfox"
      match_fields:
        - "path_class"
        - "scanner_family"
  - action: "compact-learnings"
    params:
      learnings_dir: "learnings/"
      dedup_strategy: "highest-confidence"
outputs:
  - "outputs/findings.json"
  - "outputs/learnings/"
  - "outputs/sanitized-events.json"
---
```

---

## Available Actions

| Action | Description | Typical Privilege |
|--------|-------------|------------------|
| `analyze-logs` | Parse and analyze nginx log files | R0+R1 |
| `audit-config` | Audit nginx configuration for security issues | R0+R1 |
| `check-ioc-feeds` | Query IoC feeds for known-bad indicators | R0+R1 |
| `deploy` | Deploy generated rules to nginx configuration | W1+W2+X1 |
| `compact-learnings` | Consolidate and deduplicate learnings | W1 |
| `sync-repos` | Synchronize configuration or rule repositories | W2 |

---

## Safety Rules

1. **First execution privilege summary:** The first time a recipe runs, it displays all privileges it will exercise and requires explicit confirmation.
2. **Cannot suppress invariants:** No recipe step may disable or bypass invariants 1-11.
3. **Cannot embed secrets:** Recipe definitions must not contain secrets. Use `required_env_vars` to reference secrets from the environment.
4. **Write-capable recipes require confirmation:** Any recipe with `max_privilege_level` of W1 or higher must have at least one confirmation checkpoint, unless scheduled for non-interactive execution.
5. **Emergency mode restrictions:** Only recipes with `allows_emergency_mode: true` can run in emergency mode. Emergency-eligible recipes must contain only Class A rule actions with narrow blast radius.

---

## Example Recipes

### weekly-scan

Weekly full audit with log analysis:
- Profile: `edge-public`
- Steps: audit-config, analyze-logs (access + error), compact-learnings
- Schedule: cron (every Sunday at 2:00 AM)
- Privilege: R0+R1 (read-only)

### monthly-audit

Monthly compliance audit with report generation:
- Profile: `edge-public`
- Steps: audit-config (deep, include-depth 5)
- Schedule: systemd-timer (first of each month)
- Privilege: R0+R1

### incident-response

Emergency workflow for active attack:
- Profile: `high-risk-lockdown`
- Steps: analyze-logs (1h lookback), check-ioc-feeds, deploy (emergency containment)
- Schedule: manual
- Privilege: W1+X1
- Emergency mode: enabled
- Confirmation checkpoints: deploy
