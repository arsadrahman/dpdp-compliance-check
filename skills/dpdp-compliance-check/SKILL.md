---
name: dpdp-compliance-check
description: Audit an app or backend codebase against India's DPDP Act 2023 and DPDP Rules 2025 (consent, notices, children's data, security safeguards, breach readiness, retention/erasure, data principal rights, processors, cross-border). Use when reviewing Android/iOS/web apps or APIs that handle personal data of people in India, or when asked for a DPDP gap analysis. Not legal advice.
---

# DPDP Compliance Check

Technical gap analysis of a codebase against India's Digital Personal Data Protection Act, 2023 and the DPDP Rules, 2025. Output is an engineering findings report, not a legal opinion.

## Ground rules

- Say up front: this is a technical review, not legal advice; recommend a qualified Indian privacy lawyer for sign-off.
- Do not quote statute text from memory as authoritative. Cite section/rule only when sure; otherwise describe the obligation and mark `verify`.
- Check current status before reporting dates (web search the MeitY / official gazette or a reputable law-firm update). Baseline as last known: Rules notified 13 Nov 2025; rules 1, 2, 17-21 effective immediately; consent manager rule 4 at 12 months (13 Nov 2026); notice, security safeguards, breach reporting, retention/erasure, children's data, SDF duties, rights and grievance rules (3, 5-16, 22, 23) effective 13 May 2027. Treat these as the baseline to confirm, not as fact.
- Never read, print or store real user data, secrets or keys found in the repo. Report their location only.

## Workflow

1. **Scope (ask only what the code cannot answer, max 3 questions)**
   - Role: Data Fiduciary (decides purpose/means) or Data Processor (processes for someone else)?
   - Do users include children (under 18) or persons with a lawful guardian? Any ads/analytics/profiling?
   - Scale and data type (could it be a Significant Data Fiduciary: volume, sensitivity, risk)? Any cross-border flows (cloud region, LLM APIs, analytics SDKs)?
   If unanswered, assume Fiduciary, no children, and state the assumption in the report.

2. **Build a personal-data inventory from code** (search, don't guess)
   - Models/schemas/DTOs/migrations: name, email, phone, DOB, address, location, device IDs, advertising ID, photos, voice, biometrics, payment refs, government IDs.
   - Android: `AndroidManifest.xml` permissions, SDK dependencies (Firebase, Crashlytics, Analytics, AdMob, Meta, Gemini/OpenAI), `SharedPreferences`/Room/DataStore contents, backup rules, WebView use.
   - Backend: API request/response bodies, DB tables, object storage, queues, caches, logs, third-party calls (LLMs, email, SMS, analytics), cloud regions.
   For each item record: field, purpose, where stored, who receives it, retention.

3. **Run the checklist below**, marking each item `PASS / FAIL / PARTIAL / UNKNOWN` with file:line evidence.

4. **Report** using the output format at the end. Fix quick wins directly only if the user asks.

## Checklist

### A. Notice and consent
- Notice shown before or at collection, itemised: what data, why (specific purpose), how to exercise rights, how to complain to the Data Protection Board; available in English and Eighth Schedule languages where users need it.
- Consent is free, specific, informed, unconditional, unambiguous, by clear affirmative action: no pre-ticked boxes, no bundling unrelated purposes, no "accept all or leave" for non-essential data.
- Only data necessary for the stated purpose is requested (e.g. no contacts/location/storage permission without a feature that needs it).
- Withdrawing consent is as easy as giving it (in-app toggle, not email-only); withdrawal actually stops processing and propagates to processors/SDKs.
- Consent records stored: who, when, which notice version, which purposes. Consent state checked server-side, not only in the client.
- Legitimate-use bases (e.g. legal obligation, medical emergency, employment) are used deliberately and documented, not as a catch-all.
- Consent-manager integration points (if used) do not break when a consent manager revokes.

### B. Children and persons with disabilities
- Age gate or other signal to identify users under 18.
- Verifiable parental/guardian consent before processing a child's data; method is reliable and logged.
- No tracking, behavioural monitoring or targeted advertising directed at children; ad/analytics SDKs disabled for child accounts.
- No processing likely to cause detrimental effect on a child's well-being.

### C. Security safeguards (highest penalty tier; treat gaps as high severity)
- Encryption in transit (TLS everywhere, no cleartext, cert pinning where warranted) and at rest (DB, backups, object storage); or masking/obfuscation/tokenisation.
- Secrets not in code/repo/app bundle; API keys for LLM/third parties kept server-side behind a gateway with auth and rate limits.
- Access control: least privilege, RBAC, admin access protected by MFA, service accounts scoped, no shared credentials.
- Logging and monitoring to detect unauthorised access; logs retained at least the minimum period the Rules require (verify; one year was the notified figure) while keeping personal data in logs minimal.
- Backups and recovery tested; continuity of access if systems are compromised.
- No PII in crash reports, analytics events, URLs/query strings, or debug logs.
- Android: `allowBackup` and data extraction rules reviewed, `android:usesCleartextTraffic=false`, EncryptedSharedPreferences/Keystore for tokens, no sensitive data in logcat or screenshots where it matters, release build obfuscation, exported components locked down.
- Processor contracts require equivalent safeguards (see F).

### D. Breach readiness
- Detection: alerts for anomalous access/exfiltration.
- A written incident runbook: triage, containment, evidence preservation, who decides.
- Ability to notify affected users without delay (need contact channel + list of affected records) and the Data Protection Board immediately, with a detailed report within 72 hours (or any longer period the Board allows). Verify current wording.
- Ability to answer: what data, how many users, when, likely impact, mitigation, who to contact.

### E. Retention and erasure
- Defined retention period per data category; automated deletion/anonymisation job exists and is tested.
- Erase when purpose is served or consent withdrawn, unless law requires retention; erasure covers DB, replicas, caches, search indexes, object storage, analytics and processors, with backups handled on a documented schedule.
- Inactive-account policy and user-facing notice before erasure where the Rules require it (verify thresholds for e-commerce, gaming, social media).
- Statutory retention exceptions (logs, tax/finance) documented and segregated.

### F. Processors, vendors and cross-border
- Inventory of every processor/SDK/API that receives personal data (cloud, LLM providers, analytics, email/SMS, crash reporting, ad networks), with a contract or DPA binding them to safeguards and to act only on instructions.
- Fiduciary remains accountable for processors; confirm sub-processor visibility.
- Cross-border transfers: list destination countries/regions; check no transfer to a country the Government restricts and no sector law (e.g. RBI payment-data localisation) is violated; note that stricter requirements may be prescribed (verify).
- Prompts sent to LLM APIs are minimised/redacted; users informed that AI processing occurs.

### G. Data principal rights
- Access: user can obtain a summary of personal data processed and the identities of recipients.
- Correction and completion; erasure on request.
- Grievance redressal: published contact (DPO or designated person), working channel, acknowledgement and resolution within the prescribed period (verify; a 90-day outer limit was notified).
- Right to nominate another person to exercise rights on death or incapacity.
- Identity verification before honouring requests, without collecting more data than needed.
- Request log with timestamps to prove timely response.

### H. Governance and Significant Data Fiduciary (only if scope suggests)
- Published business contact of DPO/representative in the app and notice.
- If SDF: India-based DPO, independent data auditor, periodic DPIA and audit, algorithmic due diligence, and any data-localisation direction.
- Privacy-by-design: data-flow diagram, record of processing, change review that asks "does this add personal data or a new purpose?".

## Output format

```
# DPDP Compliance Report: <project>
Date | Commit/branch | Assumptions (role, children, SDF, cross-border)
Disclaimer: technical review, not legal advice.

## Summary
Score by area (A-H): PASS/PARTIAL/FAIL counts. Top 5 risks.

## Data inventory
| Field | Purpose | Stored where | Shared with | Retention | Notes |

## Findings
| ID | Severity (Critical/High/Medium/Low) | Area | Evidence (file:line) | Obligation (section/rule, mark `verify` if unsure) | Fix |

## Roadmap
Before 13 May 2027 deadline: must-fix / should-fix / nice-to-have, with effort estimates.

## Items needing legal or business decision
```

Severity guide: Critical = plaintext sensitive data, exposed secrets, no way to delete data, children tracked. High = missing consent record, no breach process, unvetted processor. Medium = vague notice, no retention job. Low = documentation gaps.

## Boundaries

- Do not declare an app "DPDP compliant"; report gaps found and areas not checked.
- Legal interpretation questions (whether an exemption applies, SDF classification, localisation rules) go to the Items-needing-decision section.
- If the repo is not accessible or the user has not shared code, offer a questionnaire-based review instead and say findings are self-reported.
