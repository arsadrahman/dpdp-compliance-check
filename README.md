# DPDP Compliance Check: a Claude skill for developers

A [Claude skill](https://www.anthropic.com/news/skills) that audits your **app or backend code** against India's **Digital Personal Data Protection Act, 2023** and the **DPDP Rules, 2025**, and gives you an engineering to-do list instead of a legal essay.

> **Not legal advice.** This is a technical gap analysis. It cannot certify that you are "DPDP compliant". Get a qualified Indian privacy lawyer to sign off.

## Why

The DPDP Rules were notified on 13 November 2025. The main Data Fiduciary obligations (notice, security safeguards, breach reporting, retention and erasure, children's data) are scheduled to apply from **13 May 2027**. Most DPDP material is written for lawyers. This skill is written for the person who has to change the code.

## What it does

1. Asks at most three scoping questions (fiduciary or processor, children, scale and cross-border).
2. Builds a **personal-data inventory from your code**: models, API payloads, Android manifest permissions, SDKs, logs, third-party calls.
3. Checks eight areas and marks each item PASS, FAIL, PARTIAL or UNKNOWN with `file:line` evidence:

| Area | Examples |
|---|---|
| A. Notice and consent | itemised notice, no pre-ticked boxes, easy withdrawal, server-side consent records |
| B. Children | age gate, verifiable parental consent, no tracking or targeted ads |
| C. Security safeguards | encryption, secrets handling, access control, logging, Android hardening |
| D. Breach readiness | detection, runbook, user and Board notification, 72-hour detailed report |
| E. Retention and erasure | per-category retention, deletion jobs, backups, processors |
| F. Vendors and cross-border | SDK/LLM/API inventory, contracts, transfer destinations |
| G. Data principal rights | access, correction, erasure, grievance channel, nominee |
| H. Governance | DPO contact, Significant Data Fiduciary duties, privacy by design |

4. Produces a report: data inventory, findings table with severity, a roadmap to the 2027 deadline, and a list of questions that need a lawyer.

## Install

**Claude (claude.ai / desktop):** download `dpdp-compliance-check.skill` from the Releases page, or zip the `skills/dpdp-compliance-check` folder, and add it under Settings, Skills (availability depends on your plan and organisation settings).

**Claude Code:**

```bash
mkdir -p ~/.claude/skills
cp -r skills/dpdp-compliance-check ~/.claude/skills/
```

Then ask: *"Run a DPDP compliance check on this repo."*

## Example

See [`examples/sample-report.md`](examples/sample-report.md) (fictional app, illustrative only).

## Limitations

- Rule details change. The skill tells Claude to re-check dates and thresholds, and marks uncertain citations `verify`.
- It reads code and config. It cannot see your cloud console, vendor contracts or business processes.
- It does not interpret exemptions, Significant Data Fiduciary classification or sector rules (RBI, SEBI, health). Those go to the "needs legal decision" list.

## Contributing

Corrections from privacy lawyers and DPOs are very welcome. Open an issue with the section or rule, what is wrong, and a source. Pull requests that add stack-specific checks (iOS, Flutter, Django, Spring, Node) are welcome.

## Author

Built by Arsad, [Beenet Software](https://beenetsoftwares.com), Chennai.

## License

MIT. See [LICENSE](LICENSE).
