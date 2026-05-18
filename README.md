# generate-fix-skills

Turn security assessment findings into runnable fix skills that developers execute one-by-one to remediate vulnerabilities. The AI applies the code changes; the developer reviews the diff.

## The Problem

Security reviews produce reports. Reports produce tickets. Tickets sit in backlogs. Months pass. Vulnerabilities stay open.

The gap between "finding identified" and "finding fixed" is where risk lives. This skill eliminates that gap by converting each finding into a self-contained, executable remediation unit that an AI coding assistant runs directly in the developer's IDE.

## The Idea

A security report is structured data: file paths, line numbers, vulnerability classes, taint flows, and remediation patterns. That's everything an LLM needs to apply a targeted fix — if you give it the right instructions.

`generate-fix-skills` bridges the two sides:

1. **Security team** runs an assessment and produces a report (markdown)
2. **This skill** parses the report and generates one fix skill per finding (or group of related findings)
3. **Developer** runs each fix skill in their IDE — the AI reads the vulnerable code, analyzes impact, asks questions when unsure, applies the fix, and verifies it worked

The developer never needs to read the full security report. Each skill is self-contained: it explains what's wrong, shows the vulnerable code, applies the safe replacement, and confirms the fix.

## How It Works

```
┌─────────────────┐     ┌──────────────────────┐     ┌─────────────────────┐
│ Security Report │────▶│  generate-fix-skills  │────▶│  Fix Skills (1 per  │
│   (markdown)    │     │   (this skill)        │     │   finding/group)    │
└─────────────────┘     └──────────────────────┘     └─────────────────────┘
                                                              │
                                                              ▼
                                                     ┌─────────────────────┐
                                                     │  Developer runs     │
                                                     │  each skill in IDE  │
                                                     │  → reviews diff     │
                                                     │  → runs tests       │
                                                     │  → commits          │
                                                     └─────────────────────┘
```

### Two Skill Types

| Type | What it does | Example findings |
|------|-------------|-----------------|
| **CODE-FIX** | Reads the vulnerable code, analyzes breakage risk, applies the safe replacement automatically | SQLi, XSS, SSRF, RCE, IDOR, missing auth, broken validation |
| **MANUAL-REMEDIATION** | Guides the developer through steps that require human action — the AI helps where it can but cannot perform the critical steps | Hardcoded secrets, credential rotation, git history rewriting, vault setup |

### Safety Mechanisms

Every generated CODE-FIX skill includes:

- **Impact analysis gate** — the AI must analyze callers, signatures, and data formats before touching any file
- **Confidence classification** — HIGH (proceed), MEDIUM/LOW (ask the developer first)
- **Pre-written context questions** — specific to what was observed in the code, not generic
- **Verification commands** — grep patterns that should return zero matches after the fix
- **Liability disclaimer** — the developer is responsible for reviewing all changes

## Usage

### Prerequisites

- A completed security assessment report in markdown format
- The report must reference specific file paths and line numbers for each finding
- The target codebase must be accessible

### Running the Skill

Trigger with any of these phrases:
- "generate fix skills"
- "create fix skills from report"
- "turn findings into skills"

The skill will ask for:
1. **Report path** — where is the security report?
2. **Target repo path** — where is the codebase?
3. **Output directory** — where to write generated skills? (defaults to `.security/fix-skills/`)

### Output Structure

```
.security/fix-skills/
├── README.md                          # Index of all generated skills
├── fix-1-revoke-api-token/
│   └── SKILL.md                       # MANUAL-REMEDIATION skill
├── fix-2-sql-injection-users/
│   └── SKILL.md                       # CODE-FIX skill
├── fix-3-ssrf-webhook-proxy/
│   └── SKILL.md                       # CODE-FIX skill
└── fix-4-missing-auth-admin/
    └── SKILL.md                       # CODE-FIX skill
```

### Running Generated Skills

**CODE-FIX skills:**
1. Open the skill in your IDE
2. Run it — the AI reads the code, checks impact, and applies the fix
3. Review the diff
4. Run your test suite
5. Commit

**MANUAL-REMEDIATION skills:**
1. Open the skill in your IDE
2. Run it — the AI asks required questions (vault provider, CI platform, admin access)
3. Follow the checklist: AI handles code-level cleanup, you handle infra/revocation
4. Verify each step

## File Structure

```
generate-fix-skills/
├── SKILL.md              # Main orchestration logic (what you run)
├── skill-template.md     # Template for CODE-FIX skills
├── manual-template.md    # Template for MANUAL-REMEDIATION skills
└── README.md             # This file
```

## Design Decisions

**Why one skill per finding (or small group)?**
Atomic fixes. If one fix breaks something, you revert that one skill's changes without affecting the rest.

**Why separate CODE-FIX from MANUAL-REMEDIATION?**
An LLM can rewrite a SQL query to use parameterized statements. It cannot revoke an API token from a third-party service. Mixing these creates confusion about what's automated and what's not.

**Why embed impact analysis in each skill?**
Security fixes that break production are worse than no fix at all. The impact gate forces the AI to think through callers, signatures, and data formats before editing. When confidence is low, it asks the developer instead of guessing.

**Why pre-write impact questions during generation?**
The person generating the skills (the security reviewer) has context about risk that the developer running the skill might not. Pre-written questions transfer that context forward.

**Why group related findings?**
Three SQL injections in the same file using the same pattern should be one fix, not three identical skills.

## Requirements for Input Reports

The skill works best with reports that include:

- Severity per finding (CRITICAL / HIGH / MEDIUM / LOW)
- Exact file paths and line numbers
- Vulnerable code snippets
- Taint flows (source → sink)
- CWE references (optional but helpful)

Findings without file:line references will be skipped with a warning.

## Limitations

- Cannot fix vulnerabilities that require architecture changes (e.g., "redesign the auth system")
- Cannot perform infrastructure actions (token revocation, vault setup, DNS changes)
- Generated skills reference specific file paths — if the codebase changes significantly between report and fix, paths may be stale
- The quality of generated skills depends on the quality of the input report
