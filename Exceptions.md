# Exceptions

The exception system allows operators to suppress specific findings when a legitimate business reason exists and a compensating control is in place.

---

## Why Exceptions Exist

Not every finding requires immediate remediation. Some findings may be:
- **Intentional:** A legacy application requires a specific header configuration
- **Mitigated:** A compensating control addresses the risk through other means
- **Deferred:** The fix is planned but requires coordination with other teams

Exceptions provide a formal, auditable mechanism to document these decisions without silencing the finding permanently.

---

## What Exceptions Can Do

- Suppress a specific finding (by finding ID) from audit reports
- Document the business reason and compensating control
- Set a review date to ensure periodic reassessment
- Track ownership and approval

## What Exceptions CANNOT Do

- **Override invariants 1-11.** An exception cannot authorize rule removal (inv 1), header weakening (inv 3), TLS downgrade (inv 4), sanitizer bypass (inv 5), or any other core invariant violation. Invariant 13 enforces this.
- **Suppress findings permanently.** All exceptions must have a `review_by` date no more than 365 days from creation.
- **Apply without documentation.** Both a `reason` and a `compensating_control` are required.

---

## Creating an Exception

### Interactive Flow

When reviewing findings, select **Exception** for a finding:

```
Finding NH-AUDIT-HEADERS-0004: X-Frame-Options not set to SAMEORIGIN
Severity: medium | Confidence: 0.95 | Scope: server-block

[Accept] [Reject] [Exception]

> Exception

Creating exception for NH-AUDIT-HEADERS-0004...

Reason (why this exception is needed):
> Legacy app requires X-Frame-Options: ALLOW-FROM for embedded iframe support

Compensating control (what mitigates the risk):
> CSP frame-ancestors directive restricts framing to same-origin and partner.example.com

Owner (person or team responsible):
> platform-team

Severity tier [critical/high/low]:
> low

Review by date (max 365 days, YYYY-MM-DD):
> 2026-09-23

Approval reference (ticket, PR, or document):
> SEC-2026-0145

Exception EXC-0012 created successfully.
```

---

## Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `exception_id` | string | Unique ID in `EXC-{NNNN}` format |
| `finding_id` | string | The `NH-*` finding this exception suppresses |
| `reason` | string | Why this exception exists (non-empty, non-placeholder) |
| `compensating_control` | string | What mitigates the risk (non-empty, non-placeholder) |
| `severity_tier` | enum | `critical`, `high`, or `low` |
| `owner` | string | Person or team responsible |
| `scope` | enum | `exact-directive`, `location`, `server-block`, `include-file`, `hostname`, or `global` |
| `linked_config_path` | string | Absolute path to the config file |
| `approval_reference` | string | Ticket, PR, or document reference |
| `created_at` | string | ISO 8601 date |
| `last_reviewed_at` | string | ISO 8601 date |
| `review_by` | string | ISO 8601 date (max 365 days from creation) |

---

## Severity Tiers and Nag Behavior

| Tier | Review Cadence | Nag Starts | Escalation |
|------|---------------|------------|------------|
| `critical` | Every 30 days | 7 days after `review_by` | Blocks new deployments after 14 days overdue |
| `high` | Every 90 days | 14 days after `review_by` | Warning in every audit report after 21 days overdue |
| `low` | Every 180 days | 30 days after `review_by` | Info-level reminder in audit reports |

---

## Renewal Process

When a `review_by` date approaches:

1. The plugin displays a nag message during audit and deploy runs
2. The exception owner reviews whether the exception is still needed
3. If still needed: update `last_reviewed_at` to today and set a new `review_by` date
4. If no longer needed: delete the exception file; the finding will resurface in audit reports

---

## Dual Persistence

Exceptions are stored in two places:

1. **Exception file:** A markdown file in `learnings/exceptions/` with YAML frontmatter containing all fields
2. **Inline comment:** A comment in the linked config file referencing the exception ID

This ensures the exception is visible both in the plugin's data store and when manually reviewing config files.

---

## Exception Lifecycle

```
Created  -->  Active  -->  Review Due  -->  Renewed or Expired
                                      -->  Revoked (manual)
```

1. **Created:** Filed with all required fields. Validation runs immediately.
2. **Active:** Suppresses the linked finding in audit reports. Nag timer starts based on `review_by`.
3. **Review due:** Owner is notified per the severity tier nag schedule.
4. **Renewed:** Owner updates `last_reviewed_at` and `review_by`. Exception continues.
5. **Expired:** Exception expires and the finding resurfaces. Critical exceptions block deploys.
6. **Revoked:** Manually deleted or the linked finding is resolved.

---

## Validation Rules

1. `reason` must be non-empty. Placeholder text is rejected.
2. `compensating_control` must be non-empty. Placeholder text is rejected.
3. `review_by` must be no more than 365 days after `created_at`.
4. `review_by` must be in the future at creation time.
5. `last_reviewed_at` must be on or after `created_at`.
6. `finding_id` must reference a valid `NH-*` finding ID.
7. Exceptions targeting invariant-protected findings are rejected (Invariant 13).
8. `scope: "global"` exceptions require `severity_tier: "critical"` and explicit approval reference.

---

## Example Exception File

```markdown
---
exception_id: "EXC-0012"
finding_id: "NH-AUDIT-HEADERS-0004"
reason: "Legacy application requires X-Frame-Options ALLOW-FROM for embedded iframe support in partner portal"
compensating_control: "CSP frame-ancestors directive restricts framing to same-origin and partner.example.com only"
severity_tier: "low"
owner: "platform-team"
scope: "server-block"
linked_config_path: "/etc/nginx/sites-enabled/legacy-app.conf"
approval_reference: "SEC-2026-0145"
created_at: "2026-03-23"
last_reviewed_at: "2026-03-23"
review_by: "2026-09-23"
---

## Context

The legacy partner portal embeds pages via iframe and requires `X-Frame-Options: ALLOW-FROM`.
This is scheduled for migration to CSP-only framing by Q3 2026.

## Review History

- **2026-03-23:** Initial exception created. Compensating control verified via CSP header audit.
```
