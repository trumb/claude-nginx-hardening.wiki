# IoC Response

The plugin can respond to indicators of compromise (IoCs) from multiple sources, generating containment rules and enriching findings with threat intelligence.

---

## Overview

IoC response workflows:
1. Ingest indicators from a source (local file, built-in feed, or custom feed)
2. Match indicators against current log data and configuration
3. Generate containment rules (Class A) for matched indicators
4. Present findings for human review
5. Deploy accepted rules through the standard pipeline

---

## Supported Sources

### Local Files

Provide a local file containing indicators:

```
/harden-nginx ioc /path/to/indicators.json
/harden-nginx ioc /path/to/indicators.csv
/harden-nginx ioc /path/to/indicators.txt
```

Supported formats:
- **JSON:** Array of objects with `type` and `value` fields
- **CSV:** Columns for type, value, and optional metadata
- **Text:** One indicator per line (IP addresses, paths, or User-Agent strings)

### Built-in Feeds

The plugin includes 10 built-in threat intelligence feeds (see [Threat Feeds](Threat-Feeds) for details):

```
/harden-nginx ioc --feed nvd
/harden-nginx ioc --feed exploitdb
/harden-nginx ioc --feed abuse-ipdb
```

### Custom Feeds

User-defined feeds configured via environment variables:

```
/harden-nginx ioc --feed custom --url https://feeds.example.com/nginx-threats.json
```

---

## Response Modes

### Advisory (default)

Read-only analysis. Matches indicators against logs and config, produces findings and recommendations. No files modified.

```
/harden-nginx ioc /path/to/indicators.json
```

### Stage

Matches indicators and stages containment rules for review. Rules are written to the staging area but not deployed.

```
/harden-nginx ioc /path/to/indicators.json --apply
```

### Emergency

For active attacks. Deploys Class A containment rules with narrow scope immediately after human confirmation. Reduced confirmation requirements but all invariants still enforced.

```
/harden-nginx ioc /path/to/indicators.json --deploy --emergency
```

Emergency mode constraints:
- Only Class A rules with narrow scope (exact-location or server-block)
- Maximum 24-hour duration (48 hours for `high-risk-lockdown` profile)
- All emergency rules require post-incident review
- Invariants 1-18 are still fully enforced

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

## YARA Rule Parsing

The plugin can parse YARA rules to extract indicators:

```
/harden-nginx ioc /path/to/rules.yar
```

Extracted indicators:
- String patterns (converted to nginx location regex where applicable)
- IP addresses from metadata
- URL patterns from metadata

YARA rules are parsed for indicator extraction only -- the plugin does not execute YARA scans.

---

## CVE Lookup

When a CVE ID is referenced, the plugin looks up:
- Affected software and versions
- Known exploit paths
- Recommended mitigations

```
/harden-nginx ioc --cve CVE-2024-12345
```

The lookup uses the NVD feed (if available) and generates findings for any matching paths observed in logs.

---

## Example Workflow

```
/harden-nginx ioc --feed abuse-ipdb --apply

Checking abuse-ipdb feed...
Retrieved 47 indicators (32 IPs, 15 paths)

Matching against logs in /var/log/nginx/...
Found 8 matches:

  1. IP 198.51.100.42 -- 312 hits in last 24h
     Categories: dotfile (89), wordpress (142), cve_probe (81)
     Proposed: deny 198.51.100.42; (Class A, server-block)

  2. IP 203.0.113.17 -- 87 hits in last 24h
     Categories: actuator (45), swagger (42)
     Proposed: deny 203.0.113.17; (Class A, server-block)

  ...

[Accept All] [Review Each] [Reject All]

> Accept All

Staging 8 containment rules to outputs/run-20260323-193000/proposed-rules/
Validating against invariants... PASS
Rules staged. Run /deploy-nginx to apply.
```
