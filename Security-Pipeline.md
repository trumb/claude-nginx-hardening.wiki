# Security Pipeline

The plugin operates through a strict 5-layer security pipeline. Data flows strictly downward -- no layer can invoke a higher-numbered layer. This architecture ensures raw attacker data never reaches an LLM agent.

---

## Architecture Diagram

```
                    Raw nginx access/error logs
                              |
                              v
    +--------------------------------------------------+
    | Layer 1: Log Parser Agent                         |
    | - Read-only access to log files                   |
    | - Hex-encodes ALL attacker-controlled fields      |
    | - Outputs structured JSON with aggregated counts  |
    | - Tools: grep, zcat, wc, sort, uniq, head, tail  |
    | - CANNOT: write files, make network requests,     |
    |   propose rules, interpret attacks                |
    +--------------------------------------------------+
                              |
                    Hex-encoded structured JSON
                              |
                              v
    +--------------------------------------------------+
    | Layer 2: sanitizer.py (Deterministic)             |
    | - NO LLM involvement -- pure Python stdlib        |
    | - Hex decoding + character allowlist              |
    | - Prompt injection pattern stripping              |
    | - Shell metacharacter removal                     |
    | - Path classification (35 attack categories)      |
    | - UA classification (27+ scanner families)        |
    | - Deduplication and aggregation                   |
    | - Versioned sanitized-events schema output        |
    | - Fail-closed: exits 1 on ANY error              |
    +--------------------------------------------------+
                              |
                    Sanitized events (typed, bounded)
                              |
                              v
    +--------------------------------------------------+
    | Layer 3: Config Auditor Agent                     |
    | - Reads ONLY sanitized output from Layer 2        |
    | - Reads nginx config files (read-only)            |
    | - Reads learnings, exceptions, skill docs         |
    | - Generates findings (FINDINGS-SCHEMA.md)         |
    | - Proposes rules (staging area only)              |
    | - CANNOT: read raw logs, write active configs,    |
    |   run nginx commands, execute git ops             |
    +--------------------------------------------------+
                              |
                    Findings + proposed rules
                              |
                              v
    +--------------------------------------------------+
    | Layer 4: Decision Gate (Human Review)             |
    | - Presents diff and risk assessment               |
    | - Shows blast radius for each proposed change     |
    | - Provides rollback plan                          |
    | - User accepts/rejects each finding               |
    | - Batch accept/reject available                   |
    | - Exception creation for intentional allowances   |
    +--------------------------------------------------+
                              |
                    Accepted findings only
                              |
                              v
    +--------------------------------------------------+
    | Layer 5: Enforcement (Deterministic)              |
    | - invariant-checker.py validates all 18 rules     |
    | - schema-validator.py validates artifacts         |
    | - Timestamped backup before every write           |
    | - nginx -t syntax validation                      |
    | - Config deployment                               |
    | - nginx reload                                    |
    | - Rollback on any failure                         |
    +--------------------------------------------------+
```

---

## Layer 1: Log Parser Agent

**Purpose:** Extract structured data from raw nginx logs without interpreting or analyzing attack intent.

**Why it exists:** Raw log files contain attacker-controlled strings (paths, User-Agents, query strings) that could manipulate an LLM if passed directly. Layer 1 hex-encodes all such fields before they leave the read-only boundary.

**Key properties:**
- Read-only -- cannot write any files
- Uses only basic Unix tools (`grep`, `zcat`, `wc`, `sort`, `uniq`, `head`, `tail`, `awk`, `cat`)
- Hex-encodes path, referer, and User-Agent fields
- Truncates all fields to 200 characters before encoding
- Groups identical request tuples and counts occurrences
- Reports total lines parsed, skipped, and unique groups

**Source:** `agents/log-parser.md`

---

## Layer 2: Sanitizer (sanitizer.py)

**Purpose:** Apply deterministic sanitization to produce typed, schema-validated events safe for LLM consumption.

**Why it exists:** Even hex-encoded data needs further processing before an LLM agent can safely work with it. The sanitizer applies allowlists, strips prompt injection patterns, removes shell metacharacters, and classifies paths and User-Agents into known categories.

**Sanitization pipeline per field:**
1. Hex decode
2. Strip prompt injection patterns (e.g., "ignore previous", `</s>`, `<|im_end|>`, `${...}`)
3. Apply character allowlist (printable ASCII URL characters only)
4. Strip shell metacharacters (`;`, `|`, `&`, backtick, `$`, `{`, `}`, `<`, `>`)
5. Truncate to 200 characters

**Classification:**
- Paths classified into 35 attack categories via regex matching
- User-Agents classified into 27+ scanner families plus behavioral heuristics (bare Mozilla, ancient Chrome, truncated Chrome, legitimate browser)

**Forbidden output fields:** `raw_request_body`, `raw_full_url`, `raw_query_string`, `unsanitized_headers`, `shell_fragments`, `raw_user_agent`. Presence of any forbidden field causes the event to be rejected.

**Fail-closed:** Any error causes exit code 1 and stops all log-derived analysis downstream.

**Source:** `scripts/sanitizer.py`

---

## Layer 3: Config Auditor Agent

**Purpose:** Analyze sanitized data and nginx configs to generate findings and propose rules.

**Why it exists:** This is where security reasoning happens. The agent correlates sanitized events with the current configuration to identify gaps and propose hardening rules. It only sees sanitized data -- never raw logs.

**Capabilities:**
- Read nginx config files
- Read sanitized events from Layer 2
- Read skill documents, learnings, and exceptions
- Write proposals to `outputs/<run-id>/` staging area only
- Generate findings conforming to `FINDINGS-SCHEMA.md`

**Constraints:**
- Cannot read raw log files
- Cannot write to `/etc/nginx/` or any active config
- Cannot run `nginx -t`, `systemctl`, or git commands
- Cannot generate Bash commands containing data from sanitized findings
- Cannot remove or weaken existing blocking rules (Invariant 1)
- Cannot propose rules with regex negation (Invariant 2)

**Source:** `agents/config-auditor.md`

---

## Layer 4: Decision Gate

**Purpose:** Ensure human review and approval before any changes are applied.

**Why it exists:** Automated security tools can produce false positives or propose rules that block legitimate traffic. The decision gate ensures a human reviews every proposed change before enforcement.

**Review interface:**
- Each finding is presented with severity, confidence, blast radius, and proposed action
- User can Accept, Reject, or create an Exception for each finding
- Batch operations (Accept All, Reject All) are available
- Diff view shows exactly what config changes would result

**Pause points:** The pipeline always pauses at Layer 4 during full lifecycle runs. No auto-promotion from recommendation to enforcement.

---

## Layer 5: Enforcement

**Purpose:** Safely apply accepted changes through deterministic validation, backup, and deployment.

**Why it exists:** Even accepted changes must pass invariant validation before modifying production configs. Layer 5 ensures no rule violation, syntax error, or deployment failure goes undetected.

**Enforcement steps:**
1. `invariant-checker.py` validates proposed changes against invariants 1-4, 9-11, 17
2. `schema-validator.py` validates any new exceptions, learnings, or recipes
3. Timestamped `.bak` backup of every file to be modified
4. Write proposed changes to target config files
5. `nginx -t` syntax validation (mandatory -- Invariant 9)
6. `systemctl reload nginx`
7. Rollback from backup on any failure

**Source:** `scripts/invariant-checker.py`, `scripts/schema-validator.py`

---

## Data Flow Security Properties

| Property | Mechanism |
|----------|-----------|
| Raw attacker data never reaches LLM | Layers 1+2 sanitize before Layer 3 |
| No shell injection from log data | Layer 2 strips shell metacharacters; Invariant 6 |
| No prompt injection from log data | Layer 2 strips injection patterns and special tokens |
| All writes are deterministic | Only Python scripts write files, never LLM output |
| Human approval required | Layer 4 gates all enforcement actions |
| Rollback always possible | Invariant 10 requires backup before every write |
| Config syntax always valid | Invariant 9 requires nginx -t before every reload |
