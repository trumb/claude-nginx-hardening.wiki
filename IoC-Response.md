# IoC Response

The plugin responds to indicators of compromise (IoCs) from multiple sources, generating containment rules and enriching findings with threat intelligence. Supports 3 response modes, 10 built-in feeds, and 6 indicator source types.

---

## Overview

IoC response workflows:
1. Ingest indicators from a source (local file, built-in feed, or custom feed)
2. Match indicators against current log data and configuration
3. Generate containment rules (Class A) for matched indicators
4. Present findings for human review
5. Deploy accepted rules through the standard pipeline

---

## Response Modes

### Advisory (default)

Read-only analysis. Matches indicators against logs and config, produces findings and recommendations. No files modified.

```
/harden-nginx ioc /path/to/indicators.json
/harden-nginx ioc --feed cisa-kev
```

### Stage

Matches indicators and stages containment rules for review. Rules are written to the staging area but not deployed.

```
/harden-nginx ioc /path/to/indicators.json --apply
/harden-nginx ioc --feed all --apply
```

### Emergency

For active attacks. Deploys Class A containment rules with narrow scope immediately after human confirmation. Reduced confirmation requirements but all invariants still enforced.

```
/harden-nginx ioc /path/to/indicators.json --deploy --emergency
/harden-nginx ioc --feed urlhaus --deploy --emergency
```

Emergency mode constraints:
- Only Class A rules with narrow scope (exact-location or server-block)
- Maximum 24-hour duration (48 hours for `high-risk-lockdown` profile)
- All emergency rules require post-incident review
- Invariants 1-18 are still fully enforced

---

## Supported Sources

### YARA Rules

Parse YARA rules to extract indicators (string patterns, IP addresses, URL patterns from metadata):

```
/harden-nginx ioc /path/to/rules.yar
/harden-nginx ioc /path/to/rules.yar --apply
```

YARA rules are parsed for indicator extraction only -- the plugin does not execute YARA scans.

### CVE Lookup

Reference a CVE ID to look up affected software, exploit paths, and recommended mitigations:

```
/harden-nginx ioc --cve CVE-2024-12345
/harden-nginx ioc --cve CVE-2024-12345 --apply
/harden-nginx ioc --cve CVE-2024-12345 --deploy --emergency
```

Uses the NVD feed (if available) and generates findings for any matching paths observed in logs.

### Text Files

One indicator per line. Auto-detects type (IP, path, User-Agent):

```
/harden-nginx ioc /path/to/indicators.txt
```

### CSV Files

Columnar data with type, value, and optional metadata:

```
/harden-nginx ioc /path/to/indicators.csv
```

### JSON Files

Array of objects with `type` and `value` fields:

```
/harden-nginx ioc /path/to/indicators.json
```

```json
[
  {"type": "ip", "value": "198.51.100.42", "confidence": 0.95},
  {"type": "path", "value": "/actuator/env", "confidence": 0.99},
  {"type": "ua", "value": "zgrab/0.x", "confidence": 0.98}
]
```

### STIX 2.x

Full indicator extraction (IPs, domains, URLs, file hashes) from STIX bundles:

```
/harden-nginx ioc /path/to/stix-bundle.json
```

### Built-in Feeds

10 pre-configured threat intelligence feeds (see [Threat Feeds](Threat-Feeds)):

```
/harden-nginx ioc --feed cisa-kev
/harden-nginx ioc --feed urlhaus
/harden-nginx ioc --feed all
/harden-nginx ioc --feed all --apply
```

### Custom Feeds

User-defined feeds configured via environment variables:

```
/harden-nginx ioc --feed custom --url https://feeds.example.com/nginx-threats.json
```

---

## Emergency Containment Rules

When an active threat is confirmed, the plugin can generate:

| Rule Type | Example | Scope |
|-----------|---------|-------|
| IP deny | `deny 1.2.3.0/24;` | server-block |
| Path block | `location ~* /exploit-path { return 404; }` | exact-location |
| UA block | `if ($http_user_agent ~* "malicious-scanner") { return 444; }` | server-block |
| Rate limit | `limit_req zone=emergency burst=5 nodelay;` | exact-location |

All emergency rules include:
- Comment with the IoC source and timestamp
- TTL recommendation (default 24 hours)
- Link to the finding that triggered the rule

---

## Example: Advisory Mode with Feed

```
/harden-nginx ioc --feed cisa-kev

Checking CISA KEV feed...
Retrieved 12 CVEs relevant to nginx/web server stacks

Matching against logs in /var/log/nginx/...
Found 3 matches:

  1. CVE-2024-12345 — Path /cgi-bin/vulnerable.cgi
     47 hits in last 7 days from 8 unique IPs
     Recommendation: Block path (Class A, exact-location)

  2. CVE-2024-67890 — Spring Actuator endpoint
     132 hits in last 7 days from 23 unique IPs
     Recommendation: Block path (Class A, exact-location)

  3. CVE-2025-11111 — JNDI injection attempt
     9 hits in last 24h from 2 unique IPs
     Recommendation: Block pattern (Class A, server-block)

Advisory complete. Run with --apply to stage rules.
```

## Example: Emergency Mode with YARA

```
/harden-nginx ioc /tmp/active-threat.yar --deploy --emergency

Parsing YARA rule: APT_WebShell_Generic...
Extracted 5 indicators (3 paths, 2 UAs)

Matching against logs in /var/log/nginx/...
Found 2 active matches:

  1. Path /uploads/shell.php.jpg — 4 hits in last 1h
     Proposed: location = /uploads/shell.php.jpg { return 404; } (Class A, exact-location)

  2. UA "Mozilla/5.0 (compatible; CustomBot/1.0)" — 18 hits in last 1h
     Proposed: UA block (Class A, server-block)

EMERGENCY MODE: Rules will deploy immediately after confirmation.
TTL: 24 hours (auto-expire 2026-03-24T14:30:00Z)

[Deploy 2 emergency rules?] [y/n]
```

## Example: Stage Mode with JSON

```
/harden-nginx ioc /tmp/indicators.json --apply

Loading indicators from /tmp/indicators.json...
Found 47 indicators (32 IPs, 15 paths)

Matching against logs in /var/log/nginx/...
Found 8 matches:

  1. IP 198.51.100.42 — 312 hits in last 24h
     Categories: dotfile (89), wordpress (142), cve_probe (81)
     Proposed: deny 198.51.100.42; (Class A, server-block)

  2. IP 203.0.113.17 — 87 hits in last 24h
     Categories: actuator (45), swagger (42)
     Proposed: deny 203.0.113.17; (Class A, server-block)

  ...

[Accept All] [Review Each] [Reject All]

> Accept All

Staging 8 containment rules to outputs/run-20260323-193000/proposed-rules/
Validating against invariants... PASS
Rules staged. Run /deploy-nginx to apply.
```
