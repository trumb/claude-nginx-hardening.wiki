# Threat Feeds

The plugin integrates with 10 built-in threat intelligence feeds to enrich findings and enable proactive IoC response. All feeds are active and operational.

---

## Built-in Feeds

| # | Feed | Auth Required | Data Type | Default Polling | Status |
|---|------|--------------|-----------|----------------|--------|
| 1 | **CISA KEV** | No | CVEs (actively exploited) | Daily | Active |
| 2 | **URLhaus** | No | Malware URLs | Every 4 hours | Active |
| 3 | **ThreatFox** | No | IoCs (multi-malware) | Every 6 hours | Active |
| 4 | **OpenPhish** | No | Phishing URLs | Every 12 hours | Active |
| 5 | **Blocklist.de** | No | Attacker IPs | Every 6 hours | Active |
| 6 | **Feodo Tracker** | No | C2 IPs (botnet) | Every 6 hours | Active |
| 7 | **AlienVault OTX** | Yes (`NH_OTX_TOKEN`) | Multi-type (IPs, domains, URLs) | Every 6 hours | Active |
| 8 | **Emerging Threats** | Yes (`NH_ET_TOKEN`) | Suricata rules | Daily | Active |
| 9 | **PhishTank** | Optional (`NH_PHISHTANK_TOKEN`) | Phishing URLs | Every 12 hours | Active |
| 10 | **NVD/CVE API** | Optional (`NH_NVD_TOKEN`) | CVE details with CVSS | Daily | Active |

Feeds 1-6 require no authentication and work out of the box. Feeds 7-8 require API tokens. Feeds 9-10 work without tokens but have higher rate limits with authentication.

---

## How to Use Built-in Feeds

### Check a specific feed

```
/harden-nginx ioc --feed cisa-kev
/harden-nginx ioc --feed urlhaus
/harden-nginx ioc --feed threatfox
/harden-nginx ioc --feed openphish
/harden-nginx ioc --feed blocklist-de
/harden-nginx ioc --feed feodo
/harden-nginx ioc --feed alienvault-otx
/harden-nginx ioc --feed emerging-threats
/harden-nginx ioc --feed phishtank
/harden-nginx ioc --feed nvd
```

### Check all configured feeds

```
/harden-nginx ioc --feed all
```

### Check feeds with staging

```
/harden-nginx ioc --feed all --apply
```

### Check feeds in a recipe

```yaml
steps:
  - action: "check-ioc-feeds"
    params:
      feed_urls:
        - "cisa-kev"
        - "urlhaus"
        - "threatfox"
        - "blocklist-de"
      match_fields:
        - "path_class"
        - "scanner_family"
        - "remote_addr_class"
```

---

## Authentication

Feed authentication is configured exclusively through environment variables. The plugin never prompts for credentials or stores them in config files (Invariant 18).

| Variable | Feed | Required |
|----------|------|----------|
| `NH_OTX_TOKEN` | AlienVault OTX | Yes |
| `NH_ET_TOKEN` | Emerging Threats | Yes |
| `NH_PHISHTANK_TOKEN` | PhishTank | Optional (higher rate limit) |
| `NH_NVD_TOKEN` | NVD/CVE API | Optional (higher rate limit) |

Example:
```bash
export NH_OTX_TOKEN="your-otx-api-key-here"
export NH_ET_TOKEN="your-et-api-key-here"
export NH_NVD_TOKEN="your-nvd-api-key-here"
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

## Polling Intervals

| Interval | Use Case | Feeds |
|----------|----------|-------|
| Every 4 hours | High-volume feeds with frequent updates | URLhaus |
| Every 6 hours | Active threat feeds | ThreatFox, Blocklist.de, Feodo Tracker, AlienVault OTX |
| Every 12 hours | Moderate-frequency feeds | OpenPhish, PhishTank |
| Daily | Reference databases | CISA KEV, Emerging Threats, NVD |
| Custom | User-defined intervals | Custom feeds |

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
