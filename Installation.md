# Installation

## Prerequisites

- [Claude Code](https://claude.ai/code) CLI installed and authenticated
- Python 3.8+ (for deterministic scripts: `sanitizer.py`, `invariant-checker.py`, `schema-validator.py`)
- nginx installed on the target system (for deployment features)
- Git (for version-controlled config management)

---

## Install from Marketplace (Recommended)

The plugin is published as a standalone Claude Code marketplace. Two commands and you're done:

```bash
# Step 1: Add the marketplace (one-time setup)
claude plugin marketplace add trumb/claude-nginx-hardening

# Step 2: Install the plugin
claude plugin install claude-nginx-hardening
```

### Scope Options

By default the plugin installs at **user** scope (available in all projects). You can also install per-project:

```bash
# User-wide (default)
claude plugin install claude-nginx-hardening --scope user

# Project-only
claude plugin install claude-nginx-hardening --scope project
```

### Updating

To pull the latest version:

```bash
claude plugin marketplace update claude-nginx-hardening
claude plugin install claude-nginx-hardening
```

---

## Install via --plugin-dir (Manual)

If you prefer not to use the marketplace, you can clone the repo and load it directly:

```bash
# Clone the repo
git clone https://github.com/trumb/claude-nginx-hardening.git ~/.claude/plugins/custom/claude-nginx-hardening

# Launch Claude Code with the plugin loaded
claude --plugin-dir ~/.claude/plugins/custom/claude-nginx-hardening
```

This approach loads the plugin for a single session only.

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

---

## Uninstall

```bash
# Remove the plugin
claude plugin remove claude-nginx-hardening

# Optionally remove the marketplace
claude plugin marketplace remove claude-nginx-hardening
```
