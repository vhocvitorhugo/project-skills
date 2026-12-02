# Conteúdo modularizado

- Deploy / release checks (build, packaging, smoke tests, migrations)
- Ops health — startup/shutdown, config loading, secrets present, observability
- Rollback and recovery paths

## Test Suite Generation Process

### Step 1: Analyze the Project

To understand what to test:

1. Read key files (package.json, main entry points, API routes)
2. Identify the project type (web app, CLI, API, library)
3. List all public interfaces (APIs, functions, UI interactions)
4. Note external dependencies (databases, APIs, services)

### Step 2: Categorize by Tier

For each identified component, assign one of the five tiers:

```
Tier 1 (Brake): Authentication, data writes, payments, security
Tier 2 (Engine): Core features, API responses, business logic
Tier 3 (Aero):  UI polish, optional features, error formatting
Tier 4 (Tyre):  Edge cases, durability, soak/load, degraded conditions
Tier 5 (Pit):   Integration, deploy/release checks, ops health, rollback
```

### Step 3: Generate Test Plan

Create a WJTTC-TEST-SUITE.md file with:

1. **Header** - Project name, version, date, tester
2. **Test Summary** - Objectives and pass rate targets
3. **Tier 1 (Brake) Tests** - All critical/safety tests with pass/fail tables
4. **Tier 2 (Engine) Tests** - Core functionality tests
5. **Tier 3 (Aero) Tests** - Polish and formatting tests
6. **Tier 4 (Tyre) Tests** - Edge cases, durability, degraded conditions
7. **Tier 5 (Pit) Tests** - Integration, deploy/ops, rollback checks
8. **Performance Targets** - Timing benchmarks
9. **Execution Log** - Checklist for running tests
10. **Championship Certification** - Pass rate to tier mapping

### Step 4: Generate Executable Tests (Optional)

If requested, generate test files:

- JavaScript: `tests/*.test.js` (Jest/Vitest)
- Python: `tests/test_*.py` (pytest)
- Bash: `tests/test_*.sh` (shell scripts)

## Output Format

### Test Suite Location
```
project/
└── tests/
    ├── WJTTC-TEST-SUITE.md     # Test plan document
    ├── test_tier1_brake.js     # Executable tests (optional)
    ├── test_tier2_engine.js
    ├── test_tier3_aero.js
    ├── test_tier4_tyre.js
    └── test_tier5_pit.js
```

### Championship Scoring

Pass rate maps to the canonical FAF tier system (the same tiers FAF uses everywhere):

| Score | Tier | Symbol | Status |
|-------|------|--------|--------|
| 100% | Trophy | ✪ | Perfect — Gold Code |
| 99% | Gold | ★ | Exceptional |
| 95% | Silver | ◆ | Top tier |
| 85% | Bronze | ◇ | Rubric label only; release readiness unestablished |
| 70% | Green | ● | Solid foundation |
| 55% | Yellow | ● | Needs improvement |
| 1% | Red | ○ | Major work needed |
| 0% | White | ♡ | Empty |

## Quick Generation Command

To generate a test suite for the current project:

1. Analyze the codebase structure
2. Identify all testable components
3. Assign tiers to each component
4. Generate WJTTC-TEST-SUITE.md
5. Optionally generate executable test files

## Example Test Table Format

```markdown
### T1.1 - [Test Name]
**Status:** ⏳ PENDING
**Priority:** CRITICAL

| Test | Expected | Actual | Status |
|------|----------|--------|--------|
| [Scenario 1] | [Expected result] | | |
| [Scenario 2] | [Expected result] | | |

**Test Command:**
\`\`\`bash
[How to run this test]
\`\`\`
```

## Integration — where the builder hands off

This skill is the **builder**: it plans and generates. It does **not** run the suite.

- **Execute + report** → use the `wjttc-tester` skill (it runs tests, finds bugs, writes WJTTC reports).
- **Audit tier balance** → `faf wjttc` classifies an existing suite across the five tiers and flags untiered tests (`--strict` exits non-zero on any untiered; `--json` for CI). Name your generated tests with a tier word (brake/engine/aero/tyre/pit) so the audit can place them.
- **Wire CI receipts** → `faf taf setup` installs the TAF receipt printer so each run leaves a verifiable record.

---

*Championship Testing Standards 🏎️*

## Limitations

- Use this skill only when the task clearly matches its upstream source and local project context.
- Verify commands, generated code, dependencies, credentials, and external service behavior before applying changes.
- Do not treat examples as a substitute for environment-specific tests, security review, or user approval for destructive or costly actions.

WJTTC/GOLD/Championship labels and percentage thresholds are this author's rubric, not an industry certification. Report numerator/denominator, skipped/unrun tests, coverage type and critical failures; never promote readiness solely from pass rate. SI is undefined when no failures occur and does not measure missed defects. Investigate rerun-only passes before classifying them as noise; do not automatically disable performance/security gates or block all unrelated merges from a heuristic score. No FAF tools, hooks or tester skills are bundled here; installing receipts is a separate authorized project change.
