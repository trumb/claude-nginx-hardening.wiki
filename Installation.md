# Installation

## Prerequisites

- [Claude Code](https://claude.ai/code) CLI installed and authenticated
- Python 3.8+ (for deterministic scripts: `sanitizer.py`, `invariant-checker.py`, `schema-validator.py`)
- nginx installed on the target system (for deployment features)
- Git (for version-controlled config management)

---

## Install from Git

Clone the repository into your Claude Code plugins directory:

```bash
git clone https://github.com/trumb/claude-nginx-hardening.git
```

The plugin is self-contained. All scripts use Python stdlib only -- no `pip install` required.

---

## Verify Installation

Run the main command to verify the plugin loads correctly:

```
/harden-nginx
```

You should see the interactive menu:

```
What would you like to do?

1. Full lifecycle -- analyze logs, audit config, review findings, deploy
2. Analyze logs -- find new attack patterns in nginx logs
3. Audit config -- check nginx config for security compliance
4. Deploy -- apply staged changes (requires prior analyze/audit)
5. Respond to IoC -- process threat intelligence indicators
6. Manage recipes -- create, run, list, edit saved workflows
7. Manage exceptions -- review, create, renew security exceptions
8. Review learnings -- check what the plugin has learned over time
```

---

## First Run

For your first run, start with a read-only config audit:

```
/audit-nginx
```

This will:
1. Auto-detect nginx config files in `/etc/nginx/sites-enabled/`
2. Check for the `security-hardening.conf` snippet
3. Analyze all 35 attack categories for coverage
4. Report findings with severity ratings

No files are modified in the default Recommendation mode.

---

## Environment Setup

### Optional Environment Variables

These are only needed for specific features:

| Variable | Purpose | Required For |
|----------|---------|-------------|
| `NGINX_LOG_DIR` | Custom log directory path | Log analysis with non-standard paths |
| `NH_SSH_HOST` | Remote deployment target | `--remote` deploys |
| `NH_SSH_USER` | SSH username | `--remote` deploys |
| `NH_SSH_KEY` | SSH key path | `--remote` deploys |
| `CF_API_TOKEN` | Cloudflare API token | Cloudflare integration |

Secrets are always referenced by environment variable name -- the plugin never prompts you to paste credentials.

---

## File Permissions

For full functionality, the plugin needs:

| Path | Permission | Purpose |
|------|-----------|---------|
| `/etc/nginx/` | Read | Config auditing |
| `/var/log/nginx/` | Read | Log analysis |
| `/etc/nginx/snippets/` | Read+Write | Deploying hardening rules (enforcement mode only) |
| `/etc/nginx/sites-enabled/` | Read+Write | Deploying server block changes (enforcement mode only) |

Read-only operations (Recommendation mode) only need read access.
