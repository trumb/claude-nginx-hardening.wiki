# Rule Classes

Every nginx hardening rule is categorized into one of four classes (A, B, C, D) based on its function, risk profile, and emergency eligibility.

---

## Overview

| Class | Name | Emergency Eligible | Auto-Generate | Blast Radius Constraint |
|-------|------|--------------------|---------------|------------------------|
| **A** | Containment Controls | Yes (if narrow scope) | Yes | Prefer exact-location |
| **B** | Request Handling Controls | No (default) | Yes | Requires precedence checks |
| **C** | Baseline Hardening Controls | No | Yes | Requires compatibility checks |
| **D** | Behavioral/Routing Controls | No | Recommendation only | Blocked from emergency mode |

---

## Class A -- Containment Controls

**Purpose:** Block known-malicious traffic as close to the edge as possible. These are reactive, targeted rules designed to stop active threats.

**When to use:** When the recommended action is blocking or rate-limiting active threats -- malicious IPs, known scanner User-Agents, exploit paths.

**Examples:**
- IP/CIDR deny rules for known-malicious sources
- `deny` directives for malicious path classes (e.g., `.env`, `.git/config`)
- Rate limiting for identified scanner sources
- User-Agent blocking for known scanner families (nmap, zgrab, censys, etc.)
- Geographic or ASN-based restrictions

**Emergency eligible:** Yes, provided the rule has narrow scope (exact-location or server-block blast radius). Rules with global-http or vhost-group blast radius require confirmation even in emergency mode.

**Auto-generate:** Yes. The plugin can generate Class A rules automatically from findings and sanitized events.

**Constraints:**
- Prefer `exact-location` scope to minimize blast radius
- Broader scope requires documented justification and TTL recommendation
- IP-based blocks default to 30-day TTL unless marked permanent
- Must not conflict with allowlisted paths or sources

**Deployment notes:** Class A rules are typically added to location blocks or included via `security-hardening.conf`.

---

## Class B -- Request Handling Controls

**Purpose:** Enforce correct HTTP request handling. These rules define what requests are acceptable and how they are processed.

**When to use:** When restricting HTTP methods, blocking specific paths by exact match, or enforcing request constraints.

**Examples:**
- HTTP method restrictions (e.g., only allow GET/HEAD/POST on static locations)
- Exact-path deny rules for known dangerous endpoints
- Hardened location blocks with explicit `internal` or `deny all` directives
- Request body size limits
- URI normalization and duplicate-slash handling

**Emergency eligible:** No. Class B rules change request handling semantics and can break legitimate functionality if deployed without testing.

**Auto-generate:** Yes, but requires precedence checks before deployment.

**Constraints:**
- **Precedence checks mandatory:** Before deploying a Class B rule, the plugin verifies it does not shadow or conflict with existing location blocks. Nginx location matching priority (exact > prefix > regex) must be respected.
- **Live test recommended:** Class B rules that restrict methods or block paths should be validated against known-good traffic patterns.
- Method restrictions must account for CORS preflight (OPTIONS) if applicable.
- Exact-path denies should use `= /path` for precision.

---

## Class C -- Baseline Hardening Controls

**Purpose:** Establish and maintain security baselines for headers, TLS configuration, timeouts, and logging.

**When to use:** When adding security headers, adjusting TLS settings, tuning timeouts, or configuring logging.

**Examples:**
- Security headers: `X-Content-Type-Options`, `X-Frame-Options`, `Content-Security-Policy`, `Strict-Transport-Security`, `Referrer-Policy`, `Permissions-Policy`
- TLS/protocol settings: `ssl_protocols`, `ssl_ciphers`, `ssl_prefer_server_ciphers`
- Timeout tuning: `client_body_timeout`, `client_header_timeout`, `keepalive_timeout`
- Logging configuration: access log format, error log level
- `server_tokens off`

**Emergency eligible:** No. Baseline changes require careful testing and rollout.

**Auto-generate:** Yes, but requires compatibility checks.

**Constraints:**
- Header additions must not conflict with application-set headers
- TLS changes must be validated against client compatibility requirements
- Must respect the immutable header list (Invariant 3)
- TLS changes should be validated against SSL Labs or equivalent

**Deployment notes:** Class C rules are typically placed in `security-hardening.conf` (shared include) or the `http{}` block.

---

## Class D -- Behavioral/Routing Controls

**Purpose:** Modify application routing, authentication flows, or upstream behavior. Highest potential for unintended side effects.

**When to use:** When the recommended change involves upstream routing, authentication configuration, rewrite rules, or load balancer modifications.

**Examples:**
- Upstream routing changes (`proxy_pass` target modifications)
- Authentication flow changes (auth_request, auth_basic configuration)
- Broad rewrite rules (`rewrite` directives affecting multiple paths)
- Redirect chains
- Load balancer upstream modifications

**Emergency eligible:** No. **Class D rules are blocked from emergency mode entirely.** They affect application behavior in ways that require thorough testing and coordination with application teams.

**Auto-generate:** Recommendation only. The plugin may recommend Class D changes in findings but must never generate enforceable Class D rules.

**Constraints:**
- **Manual review mandatory.** Class D recommendations are clearly marked as "recommendation only -- requires manual implementation."
- **Application team coordination required.** Changes to upstream routing or auth flows must involve the application team.
- **Rollback plan required.** Any Class D change must have a documented rollback procedure.
- The plugin will never write Class D rules to config files.
- Class D items in audit reports are marked with a distinct visual indicator.

---

## Emergency Mode

| Class | Emergency Mode | Conditions |
|-------|---------------|------------|
| A | Allowed | Narrow scope only (exact-location or server-block) |
| B | Not allowed | -- |
| C | Not allowed | -- |
| D | Blocked | Cannot be used under any circumstances |

Emergency mode is a time-limited state (max 24 hours, extended to 48 hours for `high-risk-lockdown` profile) where Class A containment rules can be deployed with reduced confirmation requirements. After the emergency window, all emergency rules must be reviewed and either promoted to permanent rules or removed.

---

## Rule Class Selection Guide

When a finding is produced, the rule class is determined by:

1. **Is the recommended action blocking/rate-limiting active threats?** --> Class A
2. **Is it restricting HTTP methods or blocking specific paths?** --> Class B
3. **Is it adding headers, TLS settings, or logging?** --> Class C
4. **Does it change routing, auth, or upstream behavior?** --> Class D

If ambiguous, prefer the lower class (A < B < C < D) to minimize blast radius.
