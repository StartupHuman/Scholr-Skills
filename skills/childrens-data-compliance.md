# Children's Data Compliance — Edtech Reference

Use this skill when building features, writing data flows, reviewing code, or designing schemas that involve users under 18. This covers Australian Privacy Act 1988, GDPR-K (Article 8), and COPPA.

---

## Age Thresholds — What They Trigger

| Age | Jurisdiction | What Changes |
|-----|-------------|--------------|
| Under 13 | US (COPPA) | Verifiable parental consent required before any personal data collection |
| Under 16 | Australia (Privacy Act), EU (GDPR default) | Parental consent required; data minimisation; no behavioural advertising |
| Under 18 | General best practice | Higher duty of care; no profiling; age-appropriate design |

**In practice for Australian edtech:** Treat under-16 as the operative threshold. If you handle US users, apply COPPA for under-13 on top.

---

## What Requires Parental Consent (Australia, under 16)

- Creating an account for a child
- Collecting any personal information (name, photo, school, location, learning data)
- Storing learning portfolios, progress records, or assessment results
- Sharing any data with third parties (including AI providers)
- Any profiling, even for personalisation

**Consent must be:**
- Explicit (not bundled into terms of service)
- Informed (plain language, not legal jargon)
- Specific (one consent per purpose, not blanket)
- Revocable at any time with immediate effect
- Recorded with timestamp, method, and parent identity

---

## Data Minimisation for Children

Collect only what is genuinely necessary for the educational function.

**Do collect:**
- Year level (not date of birth)
- First name (for personalisation)
- Learning progress data (tied to the platform function)
- Teacher/parent association (for oversight)

**Do NOT collect:**
- Full date of birth (collect birth year for age-gating only)
- Home address
- Photos (unless the feature genuinely requires them — then require separate consent)
- Behavioural data beyond what the educational function needs
- Device fingerprints or persistent advertising identifiers

---

## Parental Consent Email — Required Elements

When sending a parental consent email, it must include:

1. **Who you are** — organisation name, contact details
2. **What data you are collecting** — plain list, no legal jargon
3. **Why you are collecting it** — specific educational purpose
4. **Who you share it with** — name every third party (AI provider, cloud host, analytics)
5. **How long you keep it** — specific retention period
6. **How to consent** — single clear action (click a link, not reply email)
7. **How to revoke consent** — equally prominent, one-click where possible
8. **Child's rights** — right to access, correct, and delete

The consent link must be single-use, time-limited (72 hours max), and tied to the specific child record.

---

## Data Rights Centre — Required Features (AU Privacy Act)

Every edtech platform handling children's data must provide:

| Right | What You Must Provide |
|-------|----------------------|
| Access | Export of all data held about the child, in readable format |
| Correction | Ability to correct inaccurate records |
| Deletion | Deletion of all personal data on request, within 30 days |
| Portability | Structured export (JSON or CSV) that can be imported elsewhere |
| Restriction | Ability to pause processing while a dispute is resolved |
| Objection | Ability to object to specific uses (e.g. AI processing) |

For deletion: severable identity is the right architecture. The learning signal (anonymised progression data) can be retained for aggregate research with consent; the identity (name, account) must be fully erasable without destroying the signal.

---

## Third-Party Data Transfers

Before sending any child's data to a third party, you need:

1. A **Data Processing Agreement (DPA)** with that party
2. Confirmation they are **GDPR-K/COPPA compliant**
3. The transfer disclosed in the parental consent email

**Common edtech third parties and their compliance status:**
- **Anthropic (Claude API)** — Has a DPA; does not train on API calls by default; check their current data processing terms for under-13 use
- **Clerk (Auth)** — Has a DPA; processes auth tokens only, not content
- **Stripe** — Has a DPA; PCI-DSS certified; never store raw card data
- **Google (any service)** — Requires Google Workspace for Education agreement for under-18 users; consumer Gmail/Drive/Analytics cannot be used for children's data

---

## Code Review Checklist — Children's Data

When reviewing a PR that touches user data, check:

- [ ] Does the endpoint accept requests from unauthenticated users? If so, can children's data be reached?
- [ ] Is school mode (`mode: 'school'`) enforced server-side, not client-side?
- [ ] Does the response include children's PII in fields not needed by the caller?
- [ ] Is `parental_consent_required` checked before processing a child's record?
- [ ] Are error messages sanitised (no PII in stack traces)?
- [ ] Are AI API calls scoped to exclude children's data unless explicitly consented?
- [ ] Does the deletion flow actually delete all tables, not just mark `deletedAt`?

---

## Incident Response — Data Breach Involving Children

Under the Australian Notifiable Data Breaches scheme:
- Notify OAIC within **30 days** of becoming aware of an eligible breach
- Notify affected individuals (parents/guardians for children) as soon as practicable
- Children's data breaches are higher severity — assess and act faster than the standard timeline

Document: what data was involved, who was affected, how it happened, what you did to contain it, what you changed to prevent recurrence.
