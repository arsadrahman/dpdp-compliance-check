# DPDP Compliance Report: ExampleNotes (FICTIONAL, illustrative only)

Date: example | Branch: main | Assumptions: Data Fiduciary, no child users, not an SDF, backend on a non-India cloud region
Disclaimer: technical review, not legal advice.

## Summary

| Area | PASS | PARTIAL | FAIL | UNKNOWN |
|---|---|---|---|---|
| A Notice and consent | 1 | 2 | 3 | 1 |
| B Children | 0 | 0 | 1 | 0 |
| C Security | 3 | 2 | 2 | 1 |
| D Breach readiness | 0 | 1 | 3 | 0 |
| E Retention and erasure | 0 | 1 | 3 | 0 |
| F Vendors and cross-border | 1 | 1 | 2 | 1 |
| G Rights | 0 | 1 | 3 | 0 |

Top risks: (1) third-party API key shipped in the app; (2) no way to delete an account; (3) analytics SDK starts before consent; (4) no breach runbook; (5) email addresses written to server logs.

## Data inventory

| Field | Purpose | Stored where | Shared with | Retention | Notes |
|---|---|---|---|---|---|
| email | login | users table | email provider | undefined | no deletion path |
| note text | core feature | notes table | LLM API | undefined | sent unredacted to LLM |
| advertising ID | analytics | analytics SDK | analytics vendor | vendor default | collected at first launch |
| IP address | security | access logs | none | indefinite | no rotation |

## Findings

| ID | Severity | Area | Evidence | Obligation | Fix |
|---|---|---|---|---|---|
| F-01 | Critical | C | `app/build.gradle:41` API key in BuildConfig | Reasonable security safeguards (verify rule) | Move calls behind an authenticated backend proxy; rotate the key |
| F-02 | Critical | E, G | no `DELETE /account` route | Erasure and rights (verify) | Add account deletion with cascade to storage, caches, processors |
| F-03 | High | A | `MainApplication.kt:18` analytics initialised before consent screen | Consent before processing | Initialise SDK only after opt-in; gate on stored consent |
| F-04 | High | D | no incident docs in repo | Breach notification (verify) | Write runbook; assign owner; template for user and Board notice |
| F-05 | Medium | C | `logger.info(req.body)` in `auth.js:77` | Safeguards | Remove PII from logs; mask email |
| F-06 | Medium | F | prompts to LLM include full note text | Processor and minimisation | Redact identifiers; add vendor terms; disclose in notice |

## Roadmap (before 13 May 2027)

- Must fix: F-01, F-02, F-03, F-04
- Should fix: F-05, F-06, retention job, consent log table
- Nice to have: in-app data export, localised notice

## Items needing legal or business decision

- Is cross-border transfer to the current cloud region acceptable for this data?
- Which retention periods apply to logs and billing records?
