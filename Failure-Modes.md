# Failure Modes

Every failure state the pipeline can encounter, with prescribed behavior. No failure is silently ignored.

---

## Summary Table

| # | Failure State | Severity | Pipeline Continues? | Rollback? |
|---|--------------|----------|-------------------|-----------|
| 1 | Feed unavailable | Low | Yes (partial) | N/A |
| 2 | Sanitizer failure | Critical | No | N/A |
| 3 | Schema validation failure | High | Partial | N/A |
| 4 | Invariant failure | Critical | Falls back to R0+R1 | N/A |
| 5 | Compatibility failure (9 checks) | Medium-Critical | Depends | N/A |
| 5a | Blast-radius warning | Medium | Yes (with confirmation) | N/A |
| 6 | nginx -t failure | Critical | No | Yes |
| 7 | Reload failure | Critical | No | Yes |
| 8 | Partial remote failure | Critical | No (stops fanout) | Offered |
| 9 | Git push failure | Medium | Local preserved | N/A |
| 10 | Backup creation failure | Critical | No | N/A |
| 11 | Log file permission denied | Low | Yes (partial) | N/A |
| 12 | Disk space low | Critical | No | N/A |

---

## Detailed Failure States

### 1. Feed Unavailable

**Trigger:** Threat intelligence feed (NVD, ExploitDB, RSS, or custom) is unreachable or returns an error.

**Behavior:** Continue the current operation without enrichment from that feed. Mark the result as `partial` with a clear indicator of which feed(s) were unavailable. Do not block the pipeline. Do not retry automatically.

**Recovery:** Informational warning. Operator may re-run with feed available for full enrichment.

---

### 2. Sanitizer Failure

**Trigger:** `sanitizer.py` crashes, times out, or returns malformed output when processing log data.

**Behavior:** Stop ALL log-derived rule generation immediately. Preserve any artifacts generated before the failure. Do not deploy any rules derived from the failed sanitization run. Do not fall back to unsanitized data. This enforces Invariant 5.

**Recovery:** Sanitizer must be fixed before log-derived analysis can resume. Check `sanitizer.py` exit code and stderr output for diagnostics.

**Why this is critical:** If the sanitizer is bypassed, raw attacker-controlled strings could reach the LLM agent, enabling prompt injection or data exfiltration.

---

### 3. Schema Validation Failure

**Trigger:** `schema-validator.py` rejects a learning, exception, recipe, or compaction operation due to schema or content violations.

**Behavior:** Stop promotion and deploy of the invalid artifact. Emit the exact validation error(s) with field path and expected vs. actual values. Preserve the invalid artifact in staging for operator review.

**Recovery:** Fix the schema violation and re-run. No override mechanism -- schema compliance is mandatory.

---

### 4. Invariant Failure

**Trigger:** `invariant-checker.py` detects a violation of any of the 18 invariants.

**Behavior:** Block enforcement (W1/W2/X1 operations). Fall back to recommendation mode (R0+R1) only. Emit the specific invariant ID, rule statement, and the violating content. Preserve the proposed changes in staging for review.

**Recovery:** Resolve the invariant violation. No exception can override invariants 1-11 (Invariant 13). The R0+R1 output remains available for manual review.

---

### 5. Compatibility Failure (Phase 2 — Compatibility Checker)

**Trigger:** The compatibility checker detects an issue with the proposed configuration. The checker runs 9 pre-deployment safety checks:

| # | Check | What It Validates |
|---|-------|-------------------|
| 1 | Nginx version compatibility | Directives supported by the target nginx version |
| 2 | Directive support | No deprecated or unknown directives |
| 3 | Module availability | Required modules (e.g., `ngx_http_ssl_module`) are loaded |
| 4 | Upstream health | Referenced upstreams are defined and reachable |
| 5 | SSL certificate validity | Cert files exist, are not expired, chain is complete |
| 6 | Rate limit sanity | Rate limit values are within reasonable bounds |
| 7 | Include path resolution | All `include` paths resolve to existing files |
| 8 | Worker connection capacity | `worker_connections` sufficient for expected load |
| 9 | Shared memory zones | `limit_req_zone` / `limit_conn_zone` sizes are adequate |

**Behavior:**
- **Critical incompatibility** (would cause nginx -t failure): Block deploy entirely. Emit the incompatible directive(s) and the required minimum nginx version.
- **Non-critical incompatibility** (directive ignored but nginx starts): Stage the config with a warning. Do not auto-deploy. Let operator decide.

**Recovery:** Upgrade nginx, install missing modules, or adjust the generated config manually.

### 5a. Blast-Radius Warning (Phase 2)

**Trigger:** The blast-radius analyzer scores a proposed change above the warning threshold.

**Behavior:** The blast-radius score is computed from four factors:
- **Scope** — exact-location (low) vs. server-block (medium) vs. global (high)
- **Traffic exposure** — estimated percentage of requests affected
- **Reversibility** — whether the change can be cleanly rolled back
- **Dependency count** — number of other configs or includes affected

High blast-radius changes (score >= 7.0) trigger an explicit confirmation prompt at the decision gate (Layer 4). The score and breakdown are displayed alongside the proposed change. This is a warning, not a hard block -- the operator can proceed after review.

**Recovery:** Consider narrowing the scope (Invariant 17) or splitting the change into smaller, lower-risk steps.

---

### 6. nginx -t Failure

**Trigger:** `nginx -t` returns a non-zero exit code after a config write.

**Behavior:** Do NOT reload nginx. Immediately restore the config file from the timestamped `.bak` backup (Invariant 10). Mark the run as failed. Preserve the failing config in staging for diagnosis. Emit the full `nginx -t` error output.

**Recovery:** Review the failing config in the staging directory. Fix the issue and re-run the deploy.

**Why this is critical:** Reloading with invalid config could take nginx offline entirely.

---

### 7. Reload Failure

**Trigger:** `systemctl reload nginx` or `nginx -s reload` returns a non-zero exit code despite `nginx -t` passing.

**Behavior:** Immediately attempt rollback: restore the `.bak` backup and run `nginx -t` + reload with the restored config. Mark the entire run as failed. Preserve all artifacts (proposed config, backup, logs). Do not retry the original config.

**Recovery:** Investigate why reload failed despite passing syntax check (e.g., resource limits, permission issues, SELinux). The plugin does not attempt to fix this automatically.

---

### 8. Partial Remote Failure

**Trigger:** During a multi-host deploy (X1), one or more hosts fail while others succeed.

**Behavior:** Stop the fanout immediately -- do not continue deploying to remaining hosts. Record host-level results: which hosts succeeded, which failed, and the failure reason for each. Offer a rollback plan for the hosts that received the update. Do not auto-rollback succeeded hosts.

**Recovery:** Review per-host status. Decide whether to rollback succeeded hosts or fix and retry failed hosts.

---

### 9. Git Push Failure

**Trigger:** `git push` returns a non-zero exit code (network error, auth failure, rejected push, etc.).

**Behavior:** Preserve the local commit -- do NOT discard or amend it. Warn the operator with the exact git error message. Do not retry automatically. Do not attempt `git push --force` (Invariant 11).

**Recovery:** Resolve the push issue (auth, network, upstream conflict) and push manually or re-run.

---

### 10. Backup Creation Failure

**Trigger:** Cannot create a `.bak` copy of a config file (permission denied, disk full, path error).

**Behavior:** Abort ALL writes for this run. No config file is modified. Emit the backup failure reason. This enforces Invariant 10 -- no write without a confirmed backup.

**Recovery:** Fix the backup path permissions or disk space, then re-run.

---

### 11. Log File Permission Denied

**Trigger:** The pipeline cannot read one or more log files due to filesystem permissions.

**Behavior:** Skip the inaccessible log file(s). Continue processing any remaining accessible logs. Emit a warning listing the skipped file(s) and the permission error. Mark the analysis result as `partial`.

**Recovery:** Fix file permissions or run the pipeline with appropriate privileges for full coverage.

---

### 12. Disk Space Low

**Trigger:** Available disk space falls below the threshold required for backups and staged output (checked before write operations).

**Behavior:** Abort all writes. Do not create backups, configs, learnings, or any other files. Emit the current available space and the required minimum. This is a hard stop -- no partial writes.

**Recovery:** Free disk space and re-run. Consider archiving old backups and learnings.

---

## Rollback Procedures

### Automatic rollback (nginx -t failure or reload failure)

1. Restore all config files from their `.bak` copies
2. Run `nginx -t` to verify the restored config
3. Reload nginx with the restored config
4. Report full failure details including the original error
5. Do NOT attempt to fix the issue automatically

### Manual rollback (operator-initiated)

```
/harden-nginx rollback

Available backups:
  1. /etc/nginx/snippets/security-hardening.conf.20260323-193000.bak
  2. /etc/nginx/sites-enabled/example.conf.20260323-193000.bak

Restore which backup? [1/2/all]: all

Restoring... done.
Running nginx -t... PASS
Reloading nginx... OK
```

### When the plugin aborts vs continues

| Condition | Behavior |
|-----------|----------|
| Invariant violation | Abort enforcement, fall back to R0+R1 |
| Sanitizer failure | Abort all log-derived analysis |
| nginx -t failure | Abort + rollback |
| Reload failure | Abort + rollback |
| Backup failure | Abort all writes |
| Disk space low | Abort all writes |
| Feed unavailable | Continue with partial results |
| Log permission denied | Continue with partial results |
| Schema validation failure | Abort promotion of invalid artifact |
| Git push failure | Local state preserved, warn operator |
