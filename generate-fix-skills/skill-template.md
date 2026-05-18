# Generated Fix Skill Template

When generating a fix skill, produce a `SKILL.md` file following this structure exactly. Replace all `{{PLACEHOLDERS}}` with values from the parsed finding.

---

## Generated SKILL.md Format

```markdown
---
name: {{SKILL_NAME}}
description: "Fix {{VULN_CLASS}} vulnerability in {{PRIMARY_FILE}}. Applies the remediation automatically — developer reviews the diff. Generated from security assessment finding #{{FINDING_ID}}."
---

# Fix: {{FINDING_TITLE}}

> **DISCLAIMER — READ BEFORE RUNNING**
>
> This skill was auto-generated from a security assessment finding. It applies
> code changes that the assessment team believes will remediate the identified
> vulnerability. However:
>
> - **You must review every change** before committing. The auto-generated fix
>   may not account for all business logic, edge cases, or integration points
>   specific to your environment.
> - **You are responsible** for verifying the fix is correct, complete, and does
>   not break existing functionality.
> - **Run your test suite** after applying changes. If tests fail, the fix needs
>   adjustment for your codebase.
> - **This is remediation guidance, not a guarantee.** The security assessment
>   team identified the vulnerability and provided a fix pattern. The final
>   implementation is your responsibility.
>
> By running this skill, you acknowledge that you will review all changes
> before merging them into any branch.

## What Was Found

**Severity**: {{SEVERITY}}
**CWE**: {{CWE}}
**Confidence**: {{CONFIDENCE}}
**File(s)**: {{FILE_LIST}}

### Vulnerability

{{VULN_DESCRIPTION_SHORT}}

### Taint Flow

```
{{TAINT_FLOW}}
```

### Vulnerable Code

```{{LANGUAGE}}
// {{FILE_PATH}}:{{LINE_NUMBER}}
{{VULNERABLE_CODE_SNIPPET}}
```

## The Fix

### What Changes

{{FIX_DESCRIPTION}}

### Safe Pattern

```{{LANGUAGE}}
{{SAFE_CODE_PATTERN}}
```

## STOP — Impact Analysis (before making any changes)

**Do NOT edit any files yet.** First, read the vulnerable code and its surrounding
context, then work through this checklist. Answer every question internally before
proceeding.

### 1. Understand the current behavior

- Read the full function/method containing the vulnerable code, not just the flagged line
- Read all callers of this function — search for every call site in the codebase
- Read any tests that exercise this code path
- Identify: what does this code do for the application? What data flows through it?

### 2. Evaluate breakage risk

For each proposed change, answer:

| Question | Your assessment |
|----------|----------------|
| Does the fix change the function's return type or signature? | |
| Does the fix change the data format (serialization, encoding, output shape)? | |
| Are there callers that depend on the current behavior (even if insecure)? | |
| Does the fix require a new dependency or import? Is it available? | |
| Could the fix break existing tests? Which ones? | |
| Does the fix affect an API contract (request/response shape, status codes)? | |
| Is there a database migration or schema change needed? | |
| Does the fix affect other services that consume this output? | |
| Is this code in a hot path where the fix could affect performance? | |

### 3. Confidence gate

After the analysis, classify your confidence:

- **HIGH** — The fix is a clean drop-in replacement. Same inputs produce safe outputs. No callers break. Proceed to auto-fix.
- **MEDIUM** — The fix is likely correct but there are aspects only the developer can confirm. **You MUST ask questions before proceeding** (see below).
- **LOW** — The fix pattern may not apply here, or the surrounding code is too complex to be sure. **You MUST ask questions before proceeding.**

### 4. Questions for the developer (if confidence is MEDIUM or LOW)

**Do NOT apply any changes until the developer answers these questions.**

Present ONLY the questions relevant to this specific finding. Do not ask generic
questions — every question must reference a specific line, function, or behavior
you observed in the code.

{{IMPACT_QUESTIONS}}

Example question formats (adapt to the actual finding):
- "The function `process_query()` at `src/db.py:45` is called from both the API handler and a CLI script. The CLI usage passes hardcoded values (safe), but the API handler passes `request.args['q']` (vulnerable). Should I fix only the API path, or refactor the shared function to be safe for both callers?"
- "The current code uses `f-string` SQL in `get_users()` and the response is cached in Redis for 60s. After switching to parameterized queries, the cache key generation will change. Should I invalidate the cache as part of this fix, or is that handled separately?"
- "Replacing `eval()` with `json.loads()` at `config.py:88` will reject the current config format that uses Python dict syntax (`{'key': 'value'}` with single quotes). Do your config files use JSON format or Python literal format?"

Wait for answers. Incorporate them into the fix. If the developer's answer reveals
the recommended fix is wrong or incomplete, adapt the approach — do not force the
original pattern.

## Auto-Fix Instructions

**Only proceed here after the impact analysis is complete and any required questions
have been answered.**

Apply the fix by editing the following file(s). For each location:

1. Read `{{FILE_PATH}}` (re-read — the file may have changed since analysis)
2. Find the vulnerable pattern (shown above)
3. Replace it with the safe pattern (adjusted for any developer answers)
4. If the fix requires new imports, add them at the top of the file
5. If the analysis identified callers that need updating, update them too

{{REPEAT_FOR_EACH_LOCATION}}

## After Fixing

### Verify the Fix

Run this command to confirm the vulnerable pattern is gone:
```bash
{{VERIFICATION_GREP}}
```

Expected: zero matches in non-test code.

### Run Tests

```bash
{{TEST_COMMAND}}
```

If no test command is known, at minimum:
- Compile/lint the changed files
- Verify the application starts
- Test the affected endpoint manually

### Write a Regression Test

Add a test that:
1. Attempts the exploit payload → expects rejection
2. Sends legitimate input → expects success

## Context From the Assessment

- **Finding ID**: #{{FINDING_ID}}
- **Assessment date**: {{ASSESSMENT_DATE}}
- **Report**: {{REPORT_PATH}}
```

---

## Placeholder Reference

| Placeholder | Source |
|-------------|--------|
| `{{SKILL_NAME}}` | `fix-{N}-{slug}` from Step 2 |
| `{{FINDING_ID}}` | Finding number from the report |
| `{{FINDING_TITLE}}` | Title from the report finding |
| `{{SEVERITY}}` | CRITICAL / HIGH / MEDIUM / LOW |
| `{{CWE}}` | CWE-XXX from the finding, or "N/A" |
| `{{CONFIDENCE}}` | CODE-CONFIRMED / HIGH / MEDIUM / LOW from the finding |
| `{{FILE_LIST}}` | Comma-separated file paths |
| `{{FILE_PATH}}` | Primary file path |
| `{{LINE_NUMBER}}` | Line number of the vulnerable code |
| `{{LANGUAGE}}` | Language for syntax highlighting (python, javascript, java, etc.) |
| `{{VULN_CLASS}}` | Vulnerability class (SQLi, RCE, XSS, SSRF, etc.) |
| `{{VULN_DESCRIPTION_SHORT}}` | 2-3 sentence description of the specific vulnerability instance |
| `{{TAINT_FLOW}}` | Source → [transform] → sink chain from the finding |
| `{{VULNERABLE_CODE_SNIPPET}}` | Exact code from the file (read during Step 3) |
| `{{FIX_DESCRIPTION}}` | What the fix does in plain language |
| `{{SAFE_CODE_PATTERN}}` | The fixed version of the code |
| `{{VERIFICATION_GREP}}` | rg command that should return 0 matches after fix |
| `{{TEST_COMMAND}}` | Project's test runner command (detect from CI config or package.json/Makefile) |
| `{{ASSESSMENT_DATE}}` | Date from the report header |
| `{{REPORT_PATH}}` | Path to the original report |
| `{{IMPACT_QUESTIONS}}` | Pre-written questions specific to this finding's context (see below) |
| `{{REPEAT_FOR_EACH_LOCATION}}` | If multiple locations, repeat the read-find-replace block for each |

## Grouping Logic for Multi-Location Skills

When a skill covers multiple findings (grouped in Step 2):

- List ALL affected locations in the `File(s)` field
- Show each vulnerable code snippet separately with its file:line
- The auto-fix section should have one read-find-replace block per location
- The verification grep should cover all patterns
- Use a single "What Was Found" section that explains the common vulnerability, then a subsection per location

## Generating Impact Questions

When creating each fix skill (Step 4 of the main skill), pre-generate 2-5 context-specific
questions based on what you observed when reading the vulnerable code in Step 3. These
questions go into `{{IMPACT_QUESTIONS}}` and are the ones the LLM presents to the developer
if its confidence is MEDIUM or LOW.

Good impact questions come from actual code observation:

| What you observed in Step 3 | Question to embed |
|-----------------------------|-------------------|
| Function has multiple callers | "This function is called from X, Y, and Z. Should all paths be fixed or just the one receiving user input?" |
| Data format change (e.g., pickle→JSON) | "Existing serialized data in [location] uses [old format]. Do you need a migration for stored data, or is it safe to switch the format going forward?" |
| Shared utility used across modules | "This utility is imported by N files. The fix changes its behavior. Have you tested the downstream consumers?" |
| Code is behind a feature flag or config | "This code only runs when [config value] is set. Is this path active in production?" |
| Fix removes functionality (e.g., removing eval) | "The current code uses eval() to support [specific feature]. What should replace this functionality?" |
| No tests exist for this code path | "There are no existing tests for this function. Can you describe the expected behavior so I can write a regression test?" |

If the code is straightforward (e.g., a simple `f-string` SQL → parameterized query with
no callers depending on the format), set `{{IMPACT_QUESTIONS}}` to:

```
No pre-identified concerns for this fix. If the LLM's impact analysis raises
new questions based on the current state of the code, ask them here before proceeding.
```

## What NOT to Include in Generated Skills

- The full original report (too much noise)
- Findings from other vulnerability classes (one job per skill)
- Generic vulnerability education (the dev can look up CWEs)
- Exploit payloads or PoCs (this is a fix skill, not an attack skill)
- Any information that could increase attack surface if the skill file is leaked
