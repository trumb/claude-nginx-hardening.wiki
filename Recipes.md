# Recipes

Recipes are composable, schedulable sequences of actions that perform analysis, auditing, deployment, and maintenance tasks.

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

After completing an analysis run, you can save it as a recipe:

```
Run complete. Save this run as a recipe? [y/n]: y
Recipe name: incident-response-2026-03-23
Description: Incident response workflow from today's analysis
Schedule: manual

Recipe saved.
```

---

## Recipe Format

Recipes are stored as markdown files with YAML frontmatter:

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
        - "https://ioc.example.com/nginx-threats.json"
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

## Scheduling

### Cron

Recipes with `schedule_mode: "cron"` can be installed as cron jobs:

```
/harden-nginx recipe schedule daily-log-audit

Deployment target [local/remote/generate-only]: local
Installing cron job for 'daily-log-audit'...
Cron entry: 0 2 * * * /path/to/claude-code run recipe daily-log-audit
Installed successfully.
```

### Systemd Timer

Recipes with `schedule_mode: "systemd-timer"` generate systemd unit files:

```
/harden-nginx recipe schedule weekly-scan --target generate-only

Generated:
  outputs/systemd/weekly-scan.service
  outputs/systemd/weekly-scan.timer

Install with:
  sudo cp outputs/systemd/weekly-scan.* /etc/systemd/system/
  sudo systemctl enable --now weekly-scan.timer
```

### Remote

Recipes can be scheduled on remote hosts via SSH:

```
/harden-nginx recipe schedule daily-log-audit --target remote

Requires: NH_SSH_HOST, NH_SSH_USER, NH_SSH_KEY environment variables
```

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
