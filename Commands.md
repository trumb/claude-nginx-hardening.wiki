# Commands

Full reference for all commands provided by the `claude-nginx-hardening` plugin.

---

## /harden-nginx

The main entry point for the plugin. Routes to the appropriate workflow based on arguments.

### Bare invocation

```
/harden-nginx
```

Displays the interactive menu for selecting a workflow.

### Subcommands

| Subcommand | Description | Default Mode |
|-----------|-------------|-------------|
| `audit` | Audit nginx config for security compliance | R0+R1 |
| `analyze-logs` | Analyze access logs for attack patterns | R0+R1 |
| `deploy` | Deploy staged changes | W1 (requires explicit target) |
| `full` | Complete lifecycle: analyze, audit, review, stage, deploy | R0+R1 |
| `ioc <source>` | IoC/threat intel — 3 response modes (advisory/stage/emergency), 10 built-in feeds | R0+R1 |
| `recipe <action>` | Recipe management — create, run, list, edit, install, export workflows | R0+R1 |
| `aging <action>` | Rule aging — scan for stale rules, report staleness, tag for review | R0+R1 |
| `exceptions <action>` | Manage exceptions (review, create, renew) | R0+R1 |
| `rollback` | Rollback a previous deployment | R0+R1 (preview) |
| `learnings <action>` | Manage learnings (list, promote, compact, export) | R0+R1 |

### Global Flags

| Flag | Description |
|------|-------------|
| `--json` | Machine-readable JSON output |
| `--profile <name>` | Select environment profile (edge-public, internal-only, api-gateway, static-site, reverse-proxy-app, high-risk-lockdown) |
| `--apply` | Enable local writes (W1) |
| `--deploy` | Enable full enforcement (W1+W2+X1) |

### Natural language

The plugin also responds to natural language:
- "analyze the logs" / "what's hitting my server" -- routes to log analysis
- "audit my config" / "is my nginx secure" -- routes to config audit
- "full run" / "do everything" -- routes to complete lifecycle
- "deploy the changes" / "apply it" -- routes to deployment
- "check for IoCs" / "respond to this CVE" -- routes to IoC response
- "run the weekly scan recipe" -- routes to recipe execution
- "check for stale rules" -- routes to rule aging

---

## /audit-nginx

Audit nginx configuration for security compliance.

### Usage

```
/audit-nginx                           # Auto-detect configs
/audit-nginx /path/to/nginx.conf       # Specific config file
/audit-nginx https://example.com       # Live testing (L3)
/audit-nginx --apply                   # Write findings to disk (W1)
/audit-nginx --deploy                  # Full deploy (W1+W2+X1)
```

### What it checks (Level 1 -- Static Config)

- All 6 security headers present and correctly configured
- TLS 1.2+ only with ECDHE ciphers
- `server_tokens off`, `autoindex off`
- `client_max_body_size` set
- HTTP method restriction present
- Rate limiting configured (`limit_req_zone`, `limit_req`)
- `security-hardening.conf` included
- Location block precedence conflicts
- Duplicate/shadowed directives
- Coverage of all 35 attack categories

### Level 2 -- Log Cross-Reference (automatic if logs present)

Enriches audit findings with actual traffic data from log analysis.

### Level 3 -- Live Verification (opt-in)

Activated with `--live` flag or when a URL is provided:
- Verifies security headers are returned correctly
- Tests TLS protocol/cipher negotiation
- Confirms blocked paths return 404
- Validates health endpoint responds
- Does NOT perform intrusive testing

### Output artifacts

Generated in `outputs/<run-id>/`:
- `audit-report.md` -- Human-readable compliance report
- `findings.json` -- Machine-readable findings
- `proposed-rules/` -- Recommended new rules

### Example output summary

```
Audit Summary for /etc/nginx/sites-enabled/example.conf
========================================================

Headers:           PASS (6/6 present)
TLS:               PASS (TLSv1.2 TLSv1.3)
Server Hardening:  WARN (client_max_body_size not set)
Rate Limiting:     FAIL (no limit_req_zone found)
Attack Coverage:   WARN (28/35 categories covered)

Findings: 2 high, 3 medium, 1 low
```

---

## /analyze-nginx-logs

Analyze nginx access logs to discover attack patterns, scanner signatures, and threats.

### Usage

```
/analyze-nginx-logs                        # Auto-detect logs
/analyze-nginx-logs /path/to/access.log    # Specific log file
```

### Pipeline steps

1. **Detect** -- Auto-detect logs at `/var/log/nginx/access.log` (and rotated variants `.1` through `.14.gz`)
2. **Parse (Layer 1)** -- Log-parser agent extracts structured data, hex-encodes attacker-controlled fields
3. **Sanitize (Layer 2)** -- `sanitizer.py` applies allowlist filtering, strips PII, classifies paths and UAs
4. **Analyze (Layer 3)** -- Config-auditor agent correlates sanitized events with current config
5. **Present** -- Findings displayed with hit counts, severity, proposed rules
6. **Review** -- Interactive accept/reject for each finding
7. **Learn** -- Accepted findings create learnings, update CHANGELOG.md

### Interactive review options

For each finding:
- **Accept** -- Stage the proposed rule for deployment
- **Reject** -- Discard the finding
- **Exception** -- Mark as intentionally allowed (creates exception file)
- **Accept All** -- Batch accept remaining findings
- **Reject All** -- Batch reject remaining findings

### Output artifacts

Generated in `outputs/<run-id>/`:
- `parsed-logs.json` -- Layer 1 raw parser output
- `sanitized-findings.json` -- Layer 2 sanitized events
- `findings.json` -- Layer 3 findings
- `proposed-rules/` -- Accepted rules staged for deploy
- `run-summary.md` -- Human-readable summary

---

## /deploy-nginx

Deploy previously staged and accepted changes.

### Usage

```
/deploy-nginx                    # Local write (W1)
/deploy-nginx --push             # Local + git push (W1+W2)
/deploy-nginx --remote           # Local + git push + remote deploy (W1+W2+X1)
```

### Deployment steps

1. **Identify** -- Show exactly what will change from `outputs/<run-id>/proposed-rules/`
2. **Validate** -- Run `invariant-checker.py` and `schema-validator.py`
3. **Backup** -- Create timestamped `.bak` copy of every config file
4. **Write** -- Apply proposed changes to target config files
5. **Test** -- Run `nginx -t` syntax validation
6. **Reload** -- `systemctl reload nginx`
7. **Verify** -- Re-run key checks to confirm deploy worked (optional)
8. **Git** -- Commit and push with category labels (if `--push`)
9. **Remote** -- SSH deploy to target hosts (if `--remote`)
10. **Record** -- Update CHANGELOG.md and learnings

### Rollback

If anything fails after step 4:
1. Restore all config files from `.bak` copies
2. Run `nginx -t` to verify restoration
3. Reload nginx with restored config
4. Report failure details

### Remote deployment environment variables

| Variable | Description |
|----------|-------------|
| `NH_SSH_HOST` | Target hostname |
| `NH_SSH_USER` | SSH username |
| `NH_SSH_KEY` | Path to SSH private key |
| `NH_SSH_PASS_ENV` | Name of env var containing SSH password |

---

## /harden-nginx rollback

Restore nginx configuration from timestamped backups with safety validation.

### Usage

```
/harden-nginx rollback                  # List available backups
/harden-nginx rollback --preview        # Preview diff of most recent backup
/harden-nginx rollback --apply          # Restore from most recent backup
/harden-nginx rollback --select <id>    # Restore a specific backup
/harden-nginx rollback --json           # Machine-readable backup list
```

### What it does

1. **List** -- Scans backup directories for timestamped `.bak` files
2. **Preview** -- Shows a diff between current config and selected backup
3. **Validate** -- Runs `nginx -t` on the backup config before restoring
4. **Restore** -- Copies the backup over the current config
5. **Reload** -- Runs `nginx -t` + reload after restoration
6. **Record** -- Updates CHANGELOG.md with rollback details

### Safety checks

- Pre-restore `nginx -t` validation against the backup config
- Creates a safety backup of the current (pre-rollback) config
- Aborts if backup file is missing, corrupt, or fails syntax check
- Never performs `--force` operations (Invariant 11)

---

## /harden-nginx exceptions

Manage security exceptions -- review active exceptions, create new ones, renew expiring ones.

### Usage

```
/harden-nginx exceptions                    # List all active exceptions
/harden-nginx exceptions --review           # Review with expiry status
/harden-nginx exceptions --create           # Create a new exception
/harden-nginx exceptions --renew <id>       # Renew an expiring exception
/harden-nginx exceptions --json             # Machine-readable output
```

### Exception lifecycle

1. **Create** -- Requires finding ID, reason, compensating control, owner, and approval reference (Invariant 12)
2. **Active** -- Suppresses the bound finding in audit/analysis runs
3. **Nag** -- Severity-based reminders at 90/60/30 days before expiry (critical), or at expiry (high/low)
4. **Expired** -- Critical exceptions block deploy; high/low exceptions warn only
5. **Renew** -- Extends expiry (max 365 days per Invariant 14), requires updated justification

### Tiered expiry behavior

| Severity | Nag Schedule | Deploy Block on Expiry? |
|----------|-------------|------------------------|
| Critical | 90, 60, 30 days before expiry | Yes |
| High | At expiry | No (warn only) |
| Low | At expiry | No (warn only) |

### Constraints

- Cannot override invariants 1-11 (Invariant 13)
- Both reason and compensating control are mandatory, non-empty (Invariant 12)
- Maximum lifetime: 365 days (Invariant 14)

---

## /harden-nginx learnings

Manage the learnings knowledge base -- list, promote, compact, and export entries.

### Usage

```
/harden-nginx learnings                         # List all learnings (summary)
/harden-nginx learnings list                     # List with filtering
/harden-nginx learnings list --category 5        # Filter by attack category
/harden-nginx learnings list --status active      # Filter by status
/harden-nginx learnings promote <id>             # Promote draft to active
/harden-nginx learnings compact                  # Merge related entries
/harden-nginx learnings export                   # Export as markdown
/harden-nginx learnings export --json            # Export as JSON
```

### Subcommands

| Subcommand | Description |
|-----------|-------------|
| `list` | List learnings with optional filters (category, status, date range, search) |
| `promote` | Move a learning from `draft` to `active` status |
| `compact` | Merge related learnings, preserving aggregate hit counts and earliest dates (Invariant 16) |
| `export` | Export learnings as markdown or JSON for external consumption |

### Compaction rules (Invariant 16)

- Merged hit counts must sum correctly
- `first_seen` must be the earliest date across merged entries
- `last_seen` must be the latest date across merged entries
- Compacted entries reference the IDs of their source entries

---

## --json Flag (All Commands)

All commands support `--json` for machine-readable output suitable for CI/CD pipelines, scripting, and external tool integration.

### Usage

```
/harden-nginx audit --json
/harden-nginx analyze-logs --json
/harden-nginx rollback --json
/harden-nginx exceptions --json
/harden-nginx learnings list --json
```

### Output structure

JSON output follows a consistent envelope format:

```json
{
  "version": "2.0",
  "command": "audit",
  "timestamp": "2026-03-23T19:30:00Z",
  "status": "success",
  "findings": [...],
  "summary": {...}
}
```

### Finding IDs

Every finding includes a stable finding ID (`FID-<category>-<hash>`) for traceability:

```json
{
  "id": "FID-04-a1b2c3d4",
  "category": 4,
  "severity": "high",
  "title": "Exposed .env file",
  "blast_radius": { "score": 7.2, "scope": "server-block", "reversible": true }
}
```

Finding IDs are stable across runs, enabling exception binding, trend analysis, and cross-referencing between audit and log analysis results.

---

## /harden-nginx aging

Detect and report stale blocking rules that are no longer matching traffic.

### Usage

```
/harden-nginx aging scan                # Scan deployed rules for staleness
/harden-nginx aging report              # Generate staleness report
/harden-nginx aging tag                 # Tag stale rules for human review
/harden-nginx aging scan --json         # Machine-readable output
```

### What it does

1. **Scan** -- Analyzes deployed rules against recent log data to identify rules with no hits
2. **Report** -- Generates a report with hit counts, last-seen dates, and age metrics
3. **Tag** -- Adds structured annotations to stale rules for human review

### Design constraint

Rule aging never auto-removes rules (Invariant 1 -- additive-only). Stale rules are flagged for human review only.
