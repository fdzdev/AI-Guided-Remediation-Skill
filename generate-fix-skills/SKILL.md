---
name: generate-fix-skills
description: Parse a security assessment report (markdown) and generate one targeted fix skill per finding (or group of related findings). Each generated skill auto-fixes the specific vulnerability with exact file paths, sinks, taint flows, and safe alternatives — ready for a developer to run and review the diff. Use when the user says "generate fix skills", "create fix skills from report", "turn findings into skills", or has a completed security review they want to hand off to developers.
---

# Generate Fix Skills from Security Findings

Parse a pentest/security review report and produce self-contained fix skills that developers run to remediate each finding. The generated skills apply code changes automatically — the developer reviews the diff.

## STOP — Gather Inputs

Present these questions and WAIT:

1. **Report path** — where is the security report? (markdown file path)
2. **Target repo path** — where is the codebase the findings reference? (defaults to cwd)
3. **Output directory** — where to write generated skills? (defaults to `.security/fix-skills/` in the target repo)

After the user answers, read the entire report file.

## Step 1: Parse and Classify Findings

Extract every finding from the report, then classify each into one of two types:

### 1a. Extract fields

| Field | Required | Fallback |
|-------|----------|----------|
| Finding number / ID | Yes | Assign sequentially |
| Title | Yes | — |
| Severity | Yes | — |
| CWE | No | Omit |
| File:Line | Yes | Cannot generate skill without this |
| Sink function | No | Not applicable for secrets findings |
| Source (user input origin) | No | Note as "unknown source — verify manually" |
| Taint flow | No | Reconstruct from file + sink |
| Vulnerable code snippet | No | Read from file:line |
| Remediation guidance | No | Derive from vulnerability class |
| OWASP category | No | Omit |
| Confidence level | No | Default to MEDIUM |

If a finding lacks `File:Line`, skip it and warn the user: "Finding #N has no file reference — cannot generate a fix skill. Include it manually or re-run the assessment."

### 1b. Classify each finding

| Type | Criteria | Template |
|------|----------|----------|
| **CODE-FIX** | Vulnerability is in application logic — a code change fixes it. Examples: SQLi, XSS, SSRF, RCE, IDOR, broken validation, missing auth checks. | Use [skill-template.md](skill-template.md) (auto-fix) |
| **MANUAL-REMEDIATION** | Fix requires actions outside the codebase that an LLM cannot perform. Examples: secret revocation, git history rewriting, vault/CI variable setup, infrastructure config, credential rotation, service account changes. | Use [manual-template.md](manual-template.md) (guided checklist) |

**Classification rules:**

- Hardcoded secrets/tokens/keys → **MANUAL-REMEDIATION** (must revoke, rewrite history, set up CI variables or vault — we cannot do this for them)
- Credentials in config files (docker-compose defaults, .env committed) → **MANUAL-REMEDIATION** (requires infra access to set up proper secret injection)
- JWT/session tokens committed to repo → **MANUAL-REMEDIATION** (must rewrite git history, rotate credentials)
- Code that validates/processes input incorrectly → **CODE-FIX** (we can rewrite the validation)
- Missing auth check on an endpoint → **CODE-FIX** (we can add the middleware/check)
- Information disclosure via API response → **CODE-FIX** (we can strip the response)
- **Mixed findings** (e.g., a Docker build-arg leaking a secret AND the code that consumes it) → generate BOTH a MANUAL-REMEDIATION skill for the secret and a CODE-FIX skill for the code, cross-referenced

## Step 2: Group Findings

Apply these grouping rules in order:

1. **Same file + same vulnerability class + same type** → merge into one skill (e.g., 3 SQLi in `api/users.py` = 1 CODE-FIX skill)
2. **Same sink function across 2-3 files in the same module** → merge if the fix pattern is identical
3. **Multiple secrets in the same file** (e.g., 3 tokens in `.npmrc`) → merge into 1 MANUAL-REMEDIATION skill
4. **Everything else** → one skill per finding

Never merge CODE-FIX and MANUAL-REMEDIATION findings into the same skill.

Name each skill: `fix-{N}-{short-slug}` where N is the finding number (or group ID) and slug is a 2-4 word kebab-case summary. Examples: `fix-1-revoke-artifactory-token`, `fix-2-host-header-injection`, `fix-5-ssrf-sharepoint-proxy`.

## Step 3: For Each Skill, Read the Vulnerable Code and Assess Impact

Before generating the skill, read the actual source files and think through what could break:

1. Read the file at the referenced path
2. Read at least 20 lines of context around the vulnerable line
3. Identify the exact vulnerable pattern
4. Determine the safe replacement based on the vulnerability class
5. If the finding references multiple locations, read all of them
6. **Search for all callers** of the vulnerable function — `rg "function_name("` across the repo
7. **Identify breakage risks**: does the fix change signatures, data formats, API contracts, or behavior that callers depend on?
8. **Pre-write 2-5 impact questions** specific to what you observed (see `skill-template.md` for guidance). These get embedded in the generated skill so the LLM asks the developer before applying changes if it's not fully confident.

This is critical — generated skills must reference real code, not hypothetical patterns. The impact questions are equally critical — they prevent the LLM from applying a fix that breaks production.

## Step 4: Generate the Skill

For each group, create `{output_dir}/{skill-name}/SKILL.md` using the appropriate template:

- **CODE-FIX findings** → use [skill-template.md](skill-template.md) (auto-fix with impact analysis)
- **MANUAL-REMEDIATION findings** → use [manual-template.md](manual-template.md) (guided checklist with required questions)

Key rules for ALL generated skills:

- **Embed the exact file paths, line numbers, and code from the finding** — the developer should not need the original report
- **Include the liability disclaimer** — every generated skill MUST include the disclaimer block
- **Keep each generated skill under 250 lines** — concise, actionable, one job
- **Never invent findings** — only generate skills for what's in the report
- **Never fabricate code paths** — only reference files/lines you've verified exist

Additional rules for **CODE-FIX** skills:

- **Include the impact analysis section** — the "STOP — Impact Analysis" block that forces the LLM to think through breakage before editing files
- **Include the pre-written impact questions** — embed questions from Step 3 so the LLM asks the developer when confidence is MEDIUM or LOW
- **Include the auto-fix logic** — the skill reads the file and applies the safe replacement, but only AFTER the impact analysis clears
- **Include verification steps** — grep/test commands to confirm the fix

Additional rules for **MANUAL-REMEDIATION** skills:

- **Always start with mandatory questions** — the LLM cannot proceed without developer answers (vault provider, CI platform, who has admin access, etc.)
- **Never attempt the manual steps** — the skill guides, it does not execute revocations, history rewrites, or infra changes
- **Include code-level cleanup** the LLM CAN do — e.g., adding `.gitignore` entries, removing the hardcoded value from source (but NOT the git history rewrite)
- **Cross-reference related CODE-FIX skills** — if a secret is also used in code that needs a code change (e.g., reading from env var instead of hardcoded), note the dependency

## Step 5: Generate Index

Create `{output_dir}/README.md` with:

```markdown
# Security Fix Skills

Generated from: {report_path}
Generated on: {date}
Target repository: {repo_path}

## IMPORTANT — READ BEFORE USING

These skills were auto-generated from a security assessment. They apply code
changes to fix identified vulnerabilities. **You are responsible for reviewing
every change before committing.**

See the disclaimer in each skill for full details.

## Findings → Skills

| # | Skill | Type | Severity | Finding | File(s) | Status |
|---|-------|------|----------|---------|---------|--------|
| 1 | fix-1-revoke-artifactory-token | MANUAL | CRITICAL | Hardcoded Artifactory token | .npmrc | [ ] Not started |
| 2 | fix-2-host-header-injection | CODE-FIX | HIGH | Host header injection in CLI install | route.ts | [ ] Not started |
| ... | ... | ... | ... | ... | ... | ... |

## Skill Types

- **CODE-FIX**: The skill auto-applies code changes. Run it, review the diff, run tests, commit.
- **MANUAL**: The skill asks you questions and walks you through steps that require human action (revoking tokens, rewriting git history, configuring vault/CI variables). The LLM assists where it can but cannot perform the critical steps for you.

## Usage

**For CODE-FIX skills:**
1. Read the skill: it explains the vulnerability and what it will change
2. Run the skill: it analyzes impact, asks questions if unsure, then applies the fix
3. Review the diff: verify the change is correct for your codebase
4. Run tests: confirm nothing broke
5. Commit when satisfied

**For MANUAL skills:**
1. Read the skill: it explains what was found and what needs to happen
2. Run the skill: it asks you required questions (vault provider, CI platform, admin access, etc.)
3. Follow the checklist: the skill guides you through each step, doing what it can (gitignore, removing hardcoded values) and telling you what you must do yourself (revoke, rotate, configure)
4. Verify: confirm each step is complete before moving on

## Priority Order

Fix in this order (highest risk first):
1. {critical findings}
2. {high findings}
3. {medium findings}
4. {low findings}
```

## Step 6: Summary

After generation, tell the user:

- How many findings were processed
- How many **CODE-FIX** skills were generated (auto-fixable)
- How many **MANUAL-REMEDIATION** skills were generated (require human action)
- How many findings were skipped and why
- The output directory path
- Remind them: "Each skill includes a liability disclaimer. Developers must review all changes before committing. MANUAL skills require infrastructure access and cannot be fully automated."
