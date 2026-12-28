# Career OS — Bootstrap & Handover

This file is the entry point for any LLM, agent, or human operator taking over the Career OS workflow. It is designed to make a fresh run possible without access to previous ChatGPT conversations or previous run context.

## 1. Start here

Repository: https://github.com/CA-Thyagaraju/Job-nhi-milega

Before doing any work:

1. Read `instructions/CAREER_OS_TRACKING_INSTRUCTIONS.md` in full. It contains the candidate profile, search strategy, eligibility rules, scoring, Airtable schema, write safeguards, and reporting requirements.
2. Read all four authoritative directory files from the default branch:
   - `companies/vlsi-semiconductor/vlsi-semiconductor.md`
   - `companies/embedded-electronics/embedded-electronics.md`
   - `companies/controls-robotics/controls-robotics.md`
   - `sources/job-boards-ats/job-boards-ats.md`
3. Consult directory-specific README files when the directory structure or classifications need clarification.
4. Treat the latest committed GitHub contents as authoritative. Do not rely on cached copies, previous chat summaries, or Airtable legacy directory tables.

If any required file cannot be read, report the exact failure and do not silently substitute stale data.

## 2. Candidate profile and personalisation

The authoritative search profile is in Section 1 of `instructions/CAREER_OS_TRACKING_INSTRUCTIONS.md`. Read it before searching or scoring roles.

Do not assume that the operator has access to the candidate's CV, LinkedIn profile, previous conversations, or any additional personal information. Do not invent skills, experience, projects, eligibility, preferences, or achievements. Use only facts present in the current repository, user-provided material, or explicitly authorised connected sources.

If more detailed resume evidence is needed to assess a role, ask the user to provide or connect the relevant CV/profile source. Do not infer a complete skills profile from the degree or the company directories.

## 3. System architecture and sources of truth

The system has two persistent sources of truth:

- **GitHub:** employer and discovery-source universe, directory classifications, official careers URLs, and operating instructions.
- **Airtable:** live operational state, including vacancy records, applications, watchlist leads, source inspection history, company intelligence, and run logs.

The LLM is the execution layer. It reads the current configuration and operational state, performs searches and verification, and writes only permitted changes.

Never treat a previous conversation or previous run as required state. Previous run history is useful only when it is present in Airtable or explicitly supplied by the user.

## 4. Airtable connection

Base: Career OS  
Base ID: `appcp6u2HcfqUg3SZ`  
Base URL: https://airtable.com/appcp6u2HcfqUg3SZ

Operational tables:

| Table | ID | Purpose |
|---|---|---|
| Job Tracker | `tblqFrgg7EniDUdEB` | Officially verified active vacancies |
| Applications | `tbl3Hq2YlbzAIbugk` | User-confirmed applications only |
| Company Intel | `tblThj9ViukwHg7LF` | Company and market intelligence |
| Run Logs | `tblmWyEZwMaul0XQr` | One audit record per run |
| Watchlist | `tblfRgvV2cwc8wozK` | Unverified discovery leads |
| Search Coverage | `tblT3Dzd9eB06IVSM` | Source inspection ledger and cadence state |

The operator must have an authorised Airtable connector or equivalent API access to read and write the operational tables. A GitHub link alone does not grant Airtable access.

Do not use these retired Airtable directory tables as source inputs:
- `tblC0K4rlx1AzZHCE`
- `tblwZxIUvDtA3hUDb`
- `tblKDfY1TOYmf6z82`
- `tblGWF7MPDsfmawtv`

## 5. Required capabilities

A complete execution environment needs:

- Read access to the GitHub repository.
- Web search and/or browser access for discovery.
- Browser or direct HTTP access to official employer careers pages and employer-specific ATS pages.
- An authorised Airtable connection for operational reads and writes.
- A scheduler if recurring daily/weekly runs are required.

Tool names and connector implementations may differ across LLM products. Use equivalent capabilities, but preserve the verification and write rules in the operating instructions. Never claim a tool or integration was used unless it was actually available and used.

## 6. Fresh-run procedure

For every run:

1. **Bootstrap configuration:** read this file, the complete operating instructions, and all four directory files.
2. **Read persistent state:** inspect relevant Airtable records, including Search Coverage and existing Job Tracker records. Read Watchlist and Applications when the run may affect them. Read Run Logs as needed for audit context.
3. **Determine scope:** use the operating instructions and Search Coverage cadence/priority fields to identify due sources. Run the three technical lanes independently. Include daily priority sources and any due three-day or weekly tier.
4. **Discover:** search the relevant employer careers pages and approved discovery sources. Respect the source hierarchy and exclusions.
5. **Verify:** verify each candidate vacancy on the official employer careers page or employer-specific ATS. Confirm active status, exact title, location, requisition ID, degree and graduation eligibility, experience, dates, and application route where published.
6. **Assess:** score only after checking eligibility. Keep technical relevance, gap severity, and overall match score distinct. Apply the recommendation thresholds in the operating instructions.
7. **Deduplicate:** compare against Job Tracker by Company + Job ID, or Company + Role + Location when no ID exists. Check Watchlist to avoid duplicate leads.
8. **Write conservatively:** add only verified active vacancies to Job Tracker; use Watchlist for unverified leads; create an Applications record only after the candidate confirms submission. Preserve user-managed statuses and existing useful notes.
9. **Reconcile coverage:** update only Search Coverage rows for sources actually attempted. Do not mark an entire registry checked when only a subset was inspected. Follow the batch limit and all success/partial/error rules in the operating instructions.
10. **Audit:** append exactly one Run Logs record for the run, including partial or failed runs. Report actual source coverage and write outcomes.
11. **Report:** distinguish verified facts, unverified leads, inference, blockers, and actions completed. Never claim a write succeeded without confirmation from Airtable.

## 7. Recovery and interrupted runs

- Treat Airtable as the persistent record of completed writes and source inspection state.
- If a run is interrupted, first inspect Airtable to determine which writes actually succeeded. Do not blindly replay the entire write sequence.
- Re-run searches or verification where evidence is missing or stale. Do not mark an inspection successful based only on a prior URL or search snippet.
- If a write response is ambiguous, read the relevant record before retrying.
- Preserve user-managed lifecycle statuses and never create duplicate vacancy, application, or run-log records.
- If the operator cannot determine whether a run was already logged, inspect Run Logs before creating another record.
- Report partial completion accurately. Do not convert an incomplete run into a successful one merely to make the audit look tidy.

## 8. User-control and safety boundaries

The workflow is for discovery, verification, assessment, and recordkeeping. It does not authorise the operator to:

- Submit job applications.
- Create external accounts or complete application forms.
- Send emails or contact recruiters.
- Send LinkedIn messages.
- Change user-managed application statuses.
- Invent candidate facts or claim eligibility that the official listing does not establish.

These actions require explicit, specific user permission.

## 9. Recurring schedule

The current ChatGPT automations are documented in Section 12 of the operating instructions. Their task IDs and schedules are platform-specific and are not automatically recreated by importing this repository into another LLM.

A new platform must configure its own scheduler and credentials. Recommended cadence:
- Daily: top-tier MNC/employer pass.
- Every three days: high-quality startups and next-tier MNCs.
- Weekly: full employer and discovery-source sweep, in addition to the daily pass.

Use the exact current cadence and due-source rules in the operating instructions and Airtable Search Coverage registry.

## 10. Completion checklist

A run is not complete merely because searches returned results. Before reporting completion, confirm:

- [ ] Operating instructions and all four directory files were read.
- [ ] Relevant Airtable state was read.
- [ ] Three search lanes were handled independently.
- [ ] Vacancy eligibility and official status were checked.
- [ ] Duplicates and existing user-managed statuses were protected.
- [ ] Search Coverage reflects only sources actually attempted.
- [ ] Airtable write outcomes were confirmed.
- [ ] Exactly one Run Logs record was appended.
- [ ] Any incomplete scope, blockers, or failed writes were disclosed.

**Primary rule:** when uncertain, preserve existing data, avoid unsupported claims, and report the uncertainty rather than guessing.
