# Learnings System

The plugin captures reusable knowledge from analysis runs, building an evolving knowledge base of attack patterns, scanner signatures, and infrastructure observations.

---

## What Gets Captured

| Learning Type | Description | Source |
|---------------|-------------|--------|
| `attack-pattern` | A recurring attack pattern (e.g., path traversal variant, JNDI probe) | Log analysis |
| `scanner-signature` | A newly identified scanner User-Agent or behavioral fingerprint | Log analysis |
| `exception` | A learning derived from exception review | Exception management |
| `infrastructure` | An observation about nginx configuration or deployment topology | Config audit |
| `ioc-response` | A learning from responding to an IoC alert | IoC feed integration |

---

## Learning File Format

Learnings are stored as markdown files with YAML frontmatter:

```markdown
---
type: "scanner-signature"
status: "active"
discovered: "2026-03-23"
source: "log-analysis"
run_id: "run-20260323-1900"
finding_ids:
  - "NH-LOG-SCANNER-0018"
  - "NH-LOG-SCANNER-0019"
hit_count: 142
---

## Summary

New scanner signature identified: requests with path class "spring-actuator"
combined with UA family "zgrab" showing a distinctive 3-request burst pattern.

## Pattern Details

- **Path class:** spring-actuator
- **UA family:** zgrab
- **Behavioral signature:** Sequential requests to /actuator/health, /actuator/env,
  /actuator/info within a 2-second window
- **Rate signal:** burst
- **First seen:** 2026-03-23T19:00Z
- **Confidence:** 0.91

## Recommended Action

Add zgrab spring-actuator burst pattern to scanner detection rules.
```

### Required frontmatter fields

| Field | Type | Description |
|-------|------|-------------|
| `type` | enum | Category of learning |
| `status` | enum | Lifecycle state (`draft`, `active`, `promoted`) |
| `discovered` | string | ISO 8601 date of discovery |
| `source` | enum | How discovered (`log-analysis`, `manual`, `upstream`, `ioc-feed`) |
| `run_id` | string | Identifier of the analysis run |
| `finding_ids` | array | Linked `NH-*` finding IDs |
| `hit_count` | integer | Number of times the pattern was observed |

---

## Status Lifecycle

```
draft  -->  active  -->  promoted
  |                         |
  +-- (rejected/deleted) <--+ (if superseded)
```

### draft

Created automatically by an analysis run. Not yet used for decision-making. Requires human or agent review before promotion.

**Transition to active:** Requires review confirming the pattern is valid and the content is safe.

### active

Validated and incorporated into the current analysis pipeline. Used to enrich findings and improve detection accuracy.

**Transition to promoted:** Requires the learning to be encoded as a concrete rule or config change.

### promoted

Merged into upstream hardening rules (e.g., `security-hardening.conf`) or shared to a community feed. The learning is archived but retained for provenance.

---

## Compaction

The learnings index (`LEARNINGS.md`) is kept under 150 lines. When this limit is exceeded, compaction runs automatically.

### Compaction rules

- Duplicate learnings (same `type` + `path_class` + `scanner_family`) are merged
- **Total hit count must be the sum of all merged entries** (Invariant 16)
- **First-seen date must be the earliest date from all merged entries** (Invariant 16)
- Deduplication strategies: `merge`, `newest`, `highest-confidence`
- Promoted learnings are archived, not deleted
- Compaction is validated by `schema-validator.py` before and after

### Example compaction

Before:
- Learning A: zgrab + dotfile, 47 hits, discovered 2026-03-01
- Learning B: zgrab + dotfile, 89 hits, discovered 2026-03-15

After:
- Learning C: zgrab + dotfile, 136 hits, discovered 2026-03-01

---

## CHANGELOG.md

The changelog is an append-only log of all learning system changes. It is governed by Invariant 15.

**Properties:**
- New entries are prepended to the top of the file
- Existing content is never modified or deleted
- Entries record: date, action (created, promoted, compacted, deleted), learning type, and summary
- The git diff check confirms all changes are pure additions

---

## Content Safety

Learnings may reference attacker behavior but must never contain raw attacker-controlled strings (Invariant 8):

1. **No raw attacker-controlled strings.** Paths, query strings, headers, and payloads must be normalized or categorized, never quoted verbatim.
2. **No secrets or shell fragments.** No API keys, passwords, tokens, or strings containing shell metacharacters.
3. **Hex-encoded examples only.** When a specific payload must be referenced, hex-encode it and prefix with: `ATTACKER-CONTROLLED DATA (hex-encoded)`.
4. **Max 200 characters per `safe_notes` field.**
5. **No executable content.** No code blocks that could be executed.

---

## Files

| Path | Purpose |
|------|---------|
| `learnings/LEARNINGS.md` | Main index, auto-loaded on every plugin invocation |
| `learnings/CHANGELOG.md` | Append-only change log |
| `learnings/attack-patterns/` | Attack pattern learning files |
| `learnings/scanner-signatures/` | Scanner signature learning files |
| `learnings/exceptions/` | Exception-derived learning files |
