# AI Guided Remediation Skill

Parses a security assessment report and generates one fix skill per finding. Each skill is a self-contained set of instructions that an AI coding assistant executes to remediate the vulnerability — the developer reviews the diff.

## How It Works

```
Security Report (markdown)
        │
        ▼
generate-fix-skills (this skill)
        │
        ▼
Fix Skills (one per finding/group)
        │
        ▼
Developer runs each skill → reviews diff → tests → commits
```

The skill classifies each finding into one of two types:

| Type | What it does | Examples |
|------|-------------|----------|
| **CODE-FIX** | Reads vulnerable code, analyzes breakage risk, applies the safe replacement | SQLi, XSS, SSRF, RCE, IDOR, missing auth |
| **MANUAL-REMEDIATION** | Guides the developer through steps requiring human action | Hardcoded secrets, credential rotation, git history rewriting |

## Usage

Trigger with:
- "generate fix skills"
- "create fix skills from report"
- "turn findings into skills"

It will ask for:
1. **Report path** — the security report (markdown)
2. **Target repo path** — the codebase the findings reference
3. **Output directory** — where to write skills (defaults to `.security/fix-skills/`)

### Output

```
.security/fix-skills/
├── README.md                        # Index with status tracking
├── fix-1-revoke-api-token/
│   └── SKILL.md                     # MANUAL-REMEDIATION
├── fix-2-sql-injection-users/
│   └── SKILL.md                     # CODE-FIX
├── fix-3-ssrf-webhook-proxy/
│   └── SKILL.md                     # CODE-FIX
└── fix-4-missing-auth-admin/
    └── SKILL.md                     # CODE-FIX
```

### Running Generated Skills

**CODE-FIX:** Run the skill → it analyzes impact, applies the fix → review the diff → run tests → commit.

**MANUAL-REMEDIATION:** Run the skill → it asks required questions (vault provider, CI platform, etc.) → follow the checklist → AI handles code cleanup, you handle infra/revocation.

## Safety

Every CODE-FIX skill includes an impact analysis gate. The AI must analyze callers, signatures, and data formats before editing. If confidence is MEDIUM or LOW, it asks the developer context-specific questions before proceeding. The developer is always responsible for reviewing changes.

## Input Report Requirements

Works best when the report includes:
- Severity per finding
- File paths and line numbers
- Vulnerable code snippets
- Taint flows (source → sink)

Findings without file:line references are skipped.

## File Structure

```
generate-fix-skills/
├── SKILL.md              # Main orchestration logic
├── skill-template.md     # Template for CODE-FIX skills
├── manual-template.md    # Template for MANUAL-REMEDIATION skills
└── README.md             # This file
```

## Design Notes

- **One skill per finding** — atomic fixes, easy to revert individually
- **CODE-FIX vs MANUAL-REMEDIATION** — an LLM can rewrite a SQL query but can't revoke an API token; keeping them separate avoids confusion
- **Impact analysis before edits** — security fixes that break production are worse than no fix
- **Pre-written questions** — the security reviewer's context transfers to the developer through embedded questions
- **Grouping** — same vuln class + same file = one skill, not three identical ones

## Limitations

- Can't fix vulnerabilities requiring architecture redesign
- Can't perform infrastructure actions (token revocation, vault setup)
- File paths go stale if the codebase changes significantly between report and fix
- Output quality depends on input report quality
