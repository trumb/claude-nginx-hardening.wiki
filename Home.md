# claude-nginx-hardening Wiki

**Claude Code plugin for full-lifecycle nginx security hardening.**

[![GitHub](https://img.shields.io/badge/repo-trumb%2Fclaude--nginx--hardening-blue)](https://github.com/trumb/claude-nginx-hardening)

---

## What is this plugin?

`claude-nginx-hardening` is a Claude Code plugin that audits nginx configurations, analyzes access logs for attack patterns, generates blocking rules, and deploys hardening changes through a gated 5-layer security pipeline. It covers 35 attack categories, enforces 18 invariants, and supports 6 environment profiles.

**Current status:** v1.1.0 — All 3 phases complete. Marketplace install supported. IoC/threat intel (10 built-in feeds), recipe system with scheduling, canary deployment, rule aging, environment profiles all active.

---

## Quick Links

| Page | Description |
|------|-------------|
| [Installation](Installation) | How to install from marketplace or manually |
| [Commands](Commands) | Full command reference with examples |
| [Security Pipeline](Security-Pipeline) | 5-layer architecture deep dive |
| [Invariants](Invariants) | All 18 invariants explained |
| [Attack Categories](Attack-Categories) | All 35 attack categories with details |
| [Rule Classes](Rule-Classes) | A/B/C/D rule classification system |
| [Environment Profiles](Environment-Profiles) | 6 profiles for different server types |
| [Exceptions](Exceptions) | Exception system for suppressing findings |
| [Recipes](Recipes) | Custom workflow creation and scheduling |
| [IoC Response](IoC-Response) | Indicator of compromise response workflows |
| [Threat Feeds](Threat-Feeds) | Built-in and custom threat intelligence feeds |
| [Learnings System](Learnings-System) | How the plugin learns over time |
| [Execution Policy](Execution-Policy) | Action classes and permission model |
| [Failure Modes](Failure-Modes) | What happens when things go wrong (includes compatibility checker) |
| [Contributing](Contributing) | How to contribute to the project |

---

## Key Design Principles

- **Preserve availability** -- never propose a rule that could block legitimate traffic without explicit human approval
- **Never expose raw attacker data to LLM** -- all log data is hex-encoded or sanitized before reaching any agent layer
- **Additive-only** -- rules are appended, never modify or remove existing directives
- **Deterministic writes** -- all file mutations happen through non-LLM scripts (`sanitizer.py`, `invariant-checker.py`), never by agent output
- **Staged recommendation by default** -- findings are presented for human review; enforcement requires explicit opt-in

---

## Operating Modes

| Mode | Permission | Description |
|------|-----------|-------------|
| **Recommendation** (default) | R0+R1 | Read-only analysis, findings, and rule proposals |
| **Enforcement** | W1/W2/X1 | Backup, write, validate, deploy, reload (requires `--apply` or `--deploy`) |

---

## Project Structure

```
claude-nginx-hardening/
  commands/           # Command definitions (harden, audit, analyze, deploy)
  agents/             # Agent definitions (log-parser, config-auditor)
  skills/             # Skill documents (core reference, schemas, policies)
  scripts/            # Deterministic scripts (sanitizer, invariant-checker, schema-validator)
  learnings/          # Learnings index, changelog, attack patterns
  outputs/            # Run artifacts (findings, proposed rules, reports)
  tests/              # Test fixtures for validation
```
