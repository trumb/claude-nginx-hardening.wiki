# Contributing

Guidelines for contributing to the `claude-nginx-hardening` plugin.

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/trumb/claude-nginx-hardening.git
   cd claude-nginx-hardening
   ```

2. Ensure Python 3.8+ is available (for running tests and scripts)

3. Review the project structure:
   ```
   commands/     Command definitions (markdown)
   agents/       Agent definitions (markdown)
   skills/       Skill documents and schemas (markdown)
   scripts/      Deterministic scripts (Python, stdlib only)
   learnings/    Learnings index and changelog
   outputs/      Run artifacts (gitignored)
   tests/        Test fixtures and validation tests
   ```

---

## Adding New Attack Categories

The plugin currently tracks 35 attack categories. To add a new one:

1. **Define the category** in `skills/nginx-hardening/SKILL.md`:
   - Assign the next sequential number (36+)
   - Provide a category name, threat description, and example paths
   - Map to an appropriate finding family

2. **Add a path classifier** in `scripts/sanitizer.py`:
   - Add a regex tuple to the `PATH_CLASSIFIERS` list
   - Place it before the `"unknown"` catch-all entry
   - The regex should match the characteristic paths for this category
   - Add a corresponding entry to `safe_note()` templates

3. **Add a mitigation type** in `scripts/sanitizer.py`:
   - Add the category to the `mitigation_type()` mapping
   - Most new categories will map to `"location_block"`

4. **Add test fixtures** in `tests/fixtures/`:
   - Create sample log entries that would trigger the new category
   - Create expected sanitized output for validation

5. **Update documentation:**
   - Update the wiki [Attack Categories](Attack-Categories) page
   - Update the README if the category count changes

---

## Adding New Scanner Signatures

To add a new scanner family:

1. **Add a UA classifier** in `scripts/sanitizer.py`:
   - Add a regex tuple to the `SCANNER_FAMILIES` list
   - The regex should match the scanner's User-Agent string
   - Place it in alphabetical order or by priority

2. **Add test cases** covering the new scanner UA

3. **Update documentation** with the new scanner family name

---

## Improving the Sanitizer

The sanitizer (`scripts/sanitizer.py`) is the critical security boundary. Changes must be reviewed carefully.

### Guidelines

- **Stdlib only.** No external dependencies. The sanitizer must work with a bare Python 3.8+ installation.
- **Fail-closed.** Any error must cause exit code 1. Never produce partial or potentially unsafe output.
- **No LLM involvement.** The sanitizer is purely deterministic. Do not add any API calls or model invocations.
- **Test thoroughly.** Every change to the sanitizer must include test cases covering:
  - Normal input (expected classification)
  - Edge cases (empty fields, maximum length, unicode)
  - Adversarial input (prompt injection attempts, shell metacharacters, template injection)

### Adding prompt injection patterns

Add new patterns to `PROMPT_INJECTION_STRINGS` or `PROMPT_INJECTION_TOKENS` in `sanitizer.py`. Test that the pattern is stripped from both paths and User-Agent strings.

### Adding character allowlist changes

Modify `ALLOWED_CHARS_RE` cautiously. Any character added to the allowlist increases the attack surface. Document why the character is needed.

---

## Writing Tests

### Test fixture format

Test fixtures are markdown files with YAML frontmatter in `tests/fixtures/`:

```
tests/fixtures/
  exceptions/
    valid-exception.md
    invalid-exception-missing-fields.md
    invalid-exception-expired.md
  learnings/
    valid-learning.md
    invalid-learning.md
  recipes/
    valid-recipe.md
    invalid-recipe.md
  findings/
    valid-finding.md
    invalid-finding.md
```

### What to test

- **Schema validation:** Ensure `schema-validator.py` accepts valid fixtures and rejects invalid ones
- **Invariant checking:** Ensure `invariant-checker.py` catches violations
- **Sanitizer classification:** Ensure paths and UAs are classified correctly
- **Edge cases:** Empty input, maximum-length input, unicode, null bytes

---

## Reporting Issues

### Security issues

If you discover a security vulnerability in the plugin (e.g., a sanitizer bypass, invariant circumvention, or prompt injection vector), please report it privately. Do not open a public issue.

### Bug reports

For non-security bugs, open a GitHub issue with:
- Steps to reproduce
- Expected behavior
- Actual behavior
- Plugin version and environment details
- Relevant log output (sanitized -- do not include raw attacker data)

### Feature requests

Open a GitHub issue with:
- Use case description
- Proposed behavior
- Which components would be affected
- Any security implications

---

## Code Style

### Python scripts

- **Stdlib only.** No pip dependencies.
- **Type hints** on all function signatures.
- **Docstrings** on all public functions.
- **Exit code 1** on any error (fail-closed).
- Follow PEP 8 naming conventions.
- Maximum line length: 100 characters.

### Markdown documents

- **Skills, commands, agents** are defined as markdown files with YAML frontmatter.
- Use ATX-style headers (`#`, `##`, `###`).
- Use tables for structured data.
- Use fenced code blocks with language identifiers.
- Keep documents focused -- one concept per file.

### Commit messages

- Use category labels and aggregate counts only.
- Never include raw attacker-controlled strings (Invariant 7).
- Format: `type: brief description`
- Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`

---

## Pull Request Guidelines

1. **One concern per PR.** Keep changes focused.
2. **Include tests** for any new functionality or bug fixes.
3. **Update documentation** if behavior changes.
4. **Run the test suite** before submitting.
5. **Describe security implications** if the change touches the sanitizer, invariant checker, or pipeline architecture.
6. **No secrets in PRs.** Use environment variable references only.
