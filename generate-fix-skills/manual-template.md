# Manual Remediation Skill Template

For findings that require human action beyond code changes — secret revocation, git
history rewriting, vault/CI variable setup, credential rotation, infrastructure config.
The LLM guides the developer but cannot perform the critical steps itself.

---

## Generated SKILL.md Format

```markdown
---
name: {{SKILL_NAME}}
description: "Remediate {{VULN_CLASS}} in {{PRIMARY_FILE}}. Guided remediation — requires human action for secret revocation, credential rotation, and infrastructure changes. Generated from security assessment finding #{{FINDING_ID}}."
---

# Remediate: {{FINDING_TITLE}}

> **DISCLAIMER — READ BEFORE RUNNING**
>
> This skill was auto-generated from a security assessment finding. It provides
> guided remediation for a vulnerability that **cannot be fully fixed by code
> changes alone**. You will need to perform manual steps (revoking credentials,
> rewriting git history, configuring secrets management, etc.).
>
> - **This skill cannot revoke tokens, rotate credentials, or modify
>   infrastructure for you.** It tells you what to do and assists with the
>   parts it can handle (gitignore entries, removing hardcoded values from
>   source files, updating code to read from environment variables).
> - **You are responsible** for completing every step in the checklist and
>   verifying the remediation is complete.
> - **This is remediation guidance, not a guarantee.** The security assessment
>   team identified the vulnerability and provided a remediation plan. The
>   execution is your responsibility.
>
> By running this skill, you acknowledge that automated changes alone do NOT
> fully remediate this finding — the manual steps are required.

## What Was Found

**Severity**: {{SEVERITY}}
**CWE**: {{CWE}}
**Confidence**: {{CONFIDENCE}}
**File(s)**: {{FILE_LIST}}
**Type**: MANUAL-REMEDIATION — requires human action

### Vulnerability

{{VULN_DESCRIPTION_SHORT}}

### What Is Exposed

{{EXPOSURE_DETAILS}}

## STOP — Required Questions

**Do NOT proceed until the developer answers these questions.** The answers
determine which steps apply and how to execute them.

{{REQUIRED_QUESTIONS}}

## Remediation Checklist

Work through each step in order. The skill will assist with steps marked
[LLM CAN HELP]. Steps marked [YOU MUST DO THIS] require your direct action.

{{REMEDIATION_STEPS}}

## What This Skill Can Do For You

After you answer the questions above and complete the manual steps, the skill
can assist with these code-level changes:

{{AUTOMATABLE_CHANGES}}

## Verification

After completing ALL steps (both manual and automated):

{{VERIFICATION_STEPS}}

## Related Skills

{{RELATED_SKILLS}}

## Context From the Assessment

- **Finding ID**: #{{FINDING_ID}}
- **Assessment date**: {{ASSESSMENT_DATE}}
- **Report**: {{REPORT_PATH}}
```

---

## Placeholder Reference (manual-specific)

| Placeholder | Source |
|-------------|--------|
| `{{EXPOSURE_DETAILS}}` | What exactly is exposed — token scope, expiry, what it grants access to, blast radius |
| `{{REQUIRED_QUESTIONS}}` | Questions the LLM MUST ask before doing anything (see generation guide below) |
| `{{REMEDIATION_STEPS}}` | Ordered checklist mixing manual and automatable steps |
| `{{AUTOMATABLE_CHANGES}}` | Code changes the LLM can make (gitignore, remove hardcoded values, switch to env vars) |
| `{{VERIFICATION_STEPS}}` | How to confirm the remediation is complete |
| `{{RELATED_SKILLS}}` | Cross-references to CODE-FIX skills that depend on this remediation |

All other placeholders (`{{SKILL_NAME}}`, `{{SEVERITY}}`, etc.) are the same as in `skill-template.md`.

## Generating Required Questions

For MANUAL-REMEDIATION skills, questions are NOT optional — they are ALWAYS required
because the LLM needs context it cannot obtain from the codebase.

### Standard questions by secret type

**For any committed credential/token/key:**
1. "Do you have admin access to revoke this credential? If not, who does?"
2. "Has this credential been used in production? Check access logs before revoking to understand blast radius."
3. "How do you manage secrets in this project — CI/CD variables, vault (HashiCorp/AWS Secrets Manager/Azure Key Vault), environment files, or something else?"
4. "Is this a shared credential used by other services or teams? Revoking it may break them."

**For git history rewriting:**
1. "Has this repository been forked or cloned by others? `git filter-repo` rewrites history — all forks/clones will diverge."
2. "Are there open MRs/PRs that may conflict with a history rewrite?"
3. "Do you have force-push access to the default branch?"

**For CI/CD variable migration:**
1. "Which CI/CD platform? (GitLab CI, GitHub Actions, Jenkins, CircleCI, etc.)"
2. "Do you have access to create/modify CI/CD variables or protected variables?"
3. "Are there multiple environments (dev, staging, prod) that need different values?"

**For infrastructure credentials (DB passwords, Redis, etc.):**
1. "Is this compose file used beyond local development (staging, CI)?"
2. "Can you rotate these credentials without downtime? Is there a maintenance window?"

Add finding-specific questions on top of the standard ones based on what was observed
in the code. For example, if the token appears in multiple files, ask which downstream
systems depend on it.

## Generating Remediation Steps

Structure as an ordered checklist. Each step must be tagged:

```markdown
### Step 1: [YOU MUST DO THIS] Revoke the compromised credential
[Instructions specific to the credential type — Artifactory admin console,
Azure AD app registration, AWS IAM console, etc.]

### Step 2: [YOU MUST DO THIS] Rewrite git history
```bash
# Remove the file from all git history
git filter-repo --path apps/nvinfo-udx-frontend/.npmrc --invert-paths
# OR remove specific content
git filter-repo --replace-text <(echo 'REGEX:_authToken=.*==>_authToken=REVOKED')
```
After rewriting, force-push and notify all contributors to re-clone.

### Step 3: [LLM CAN HELP] Add to .gitignore
The skill will add the appropriate gitignore patterns.

### Step 4: [LLM CAN HELP] Update code to read from environment variable
The skill will replace hardcoded references with `process.env.X` or equivalent.

### Step 5: [YOU MUST DO THIS] Configure the secret in your CI/CD or vault
[Instructions vary based on the developer's answer to the CI/CD platform question]

### Step 6: [LLM CAN HELP] Update CI/CD config to pass the variable
The skill will update .gitlab-ci.yml / .github/workflows / Dockerfile
to use the variable instead of the hardcoded value.
```

## What NOT to Include

Everything from `skill-template.md`'s exclusion list, plus:

- **Actual secret values** — never echo the token/key in the generated skill. Reference
  the file and line but do not reproduce the credential. Say "the token at `.npmrc:9`"
  not "the token `cmVmdGtu...`"
- **Steps that assume infrastructure access** — don't write "run this AWS CLI command"
  without first asking if they have AWS access
- **Revocation commands the LLM would execute** — the skill MUST NOT run revocation
  commands itself. Print the instructions; the developer executes them.
