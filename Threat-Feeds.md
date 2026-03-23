# Threat Feeds

The plugin integrates with threat intelligence feeds to enrich findings and enable proactive IoC response.

---

## Built-in Feeds

The plugin includes support for 10 built-in threat intelligence feeds:

| # | Feed Name | Description | Default Polling |
|---|-----------|-------------|----------------|
| 1 | **NVD** | NIST National Vulnerability Database -- CVE data with CVSS scores and affected products | Daily |
| 2 | **ExploitDB** | Exploit Database -- public exploits and corresponding vulnerable software | Daily |
| 3 | **Abuse IPDB** | AbuseIPDB -- community-reported malicious IP addresses | Every 6 hours |
| 4 | **AlienVault OTX** | Open Threat Exchange -- community-sourced threat indicators (IPs, domains, URLs) | Every 6 hours |
| 5 | **Emerging Threats** | Proofpoint Emerging Threats -- Snort/Suricata rules with IP/domain indicators | Daily |
| 6 | **CISA KEV** | CISA Known Exploited Vulnerabilities Catalog -- actively exploited CVEs | Daily |
| 7 | **URLhaus** | abuse.ch URLhaus -- malicious URLs used for malware distribution | Every 4 hours |
| 8 | **Feodo Tracker** | abuse.ch Feodo Tracker -- botnet C2 IP addresses | Every 6 hours |
| 9 | **PhishTank** | Community-verified phishing URLs | Every 12 hours |
| 10 | **ThreatFox** | abuse.ch ThreatFox -- IoCs from various malware families | Every 6 hours |

---

## How to Use Built-in Feeds

### Check a specific feed

```
/harden-nginx ioc --feed nvd
/harden-nginx ioc --feed abuse-ipdb
/harden-nginx ioc --feed cisa-kev
```

### Check all configured feeds

```
/harden-nginx ioc --feed all
```

### Check feeds in a recipe

```yaml
steps:
  - action: "check-ioc-feeds"
    params:
      feed_urls:
        - "nvd"
        - "abuse-ipdb"
        - "cisa-kev"
      match_fields:
        - "path_class"
        - "scanner_family"
```

---

## Adding Custom Feeds

Custom feeds are configured via environment variables and/or recipe parameters.

### Environment variable configuration

```bash
# Custom feed URL
export NH_FEED_CUSTOM_1_URL="https://feeds.example.com/nginx-threats.json"
export NH_FEED_CUSTOM_1_NAME="internal-threat-intel"
export NH_FEED_CUSTOM_1_FORMAT="json"
export NH_FEED_CUSTOM_1_POLL="3600"  # seconds

# Multiple custom feeds
export NH_FEED_CUSTOM_2_URL="https://other-feed.example.com/indicators.csv"
export NH_FEED_CUSTOM_2_NAME="partner-feed"
export NH_FEED_CUSTOM_2_FORMAT="csv"
```

### Recipe configuration

```yaml
steps:
  - action: "check-ioc-feeds"
    params:
      feed_urls:
        - "https://feeds.example.com/nginx-threats.json"
        - "https://other-feed.example.com/indicators.csv"
      match_fields:
        - "path_class"
        - "scanner_family"
        - "remote_addr_class"
```

---

## Authentication

Feed authentication is configured exclusively through environment variables. The plugin never prompts for credentials or stores them in config files.

| Variable Pattern | Purpose |
|-----------------|---------|
| `NH_FEED_{NAME}_API_KEY` | API key for authenticated feeds |
| `NH_FEED_{NAME}_TOKEN` | Bearer token for OAuth-protected feeds |
| `NH_FEED_{NAME}_USERNAME` | Basic auth username |
| `NH_FEED_{NAME}_PASSWORD` | Basic auth password |

Example:
```bash
export NH_FEED_ALIENVAULT_API_KEY="your-otx-api-key-here"
export NH_FEED_ABUSE_IPDB_API_KEY="your-abuseipdb-key-here"
```

Invariant 18 ensures credentials never appear in chat, learnings, changelog, recipes, commits, or artifacts.

---

## Polling Intervals

| Interval | Use Case |
|----------|----------|
| Every 4 hours | High-volume feeds with frequent updates (URLhaus) |
| Every 6 hours | Active threat feeds (Abuse IPDB, AlienVault OTX, Feodo, ThreatFox) |
| Every 12 hours | Moderate-frequency feeds (PhishTank) |
| Daily | Reference databases (NVD, ExploitDB, CISA KEV, Emerging Threats) |
| Custom | User-defined intervals for custom feeds |

Polling state is persisted locally to avoid re-processing indicators. If a feed is unavailable, the pipeline continues without it and marks results as `partial` (Failure Policy, state 1).

---

## Feed Format Support

| Format | Description | Parsing |
|--------|-------------|---------|
| **STIX 2.x** | Structured Threat Information Expression -- industry standard for threat intel sharing | Full indicator extraction (IPs, domains, URLs, file hashes) |
| **JSON** | Array of objects with `type` and `value` fields | Direct parsing |
| **CSV** | Columnar data with type, value, and optional metadata | Column mapping |
| **Text/plaintext** | One indicator per line | Line-by-line parsing with type detection |
| **YARA** | YARA rules for pattern matching | Indicator extraction from strings and metadata |

### JSON format example

```json
[
  {"type": "ip", "value": "198.51.100.42", "confidence": 0.95, "source": "honeypot"},
  {"type": "path", "value": "/actuator/env", "confidence": 0.99, "source": "exploit-db"},
  {"type": "ua", "value": "zgrab/0.x", "confidence": 0.98, "source": "scanner-catalog"}
]
```

### Text format example

```
198.51.100.42
203.0.113.17
/wp-login.php
/actuator/health
zgrab/0.x
```

The plugin auto-detects indicator types from text files:
- Lines matching IP address patterns are treated as IP indicators
- Lines starting with `/` are treated as path indicators
- Other lines are treated as User-Agent indicators
