# Career OS — Bootstrap Guide

This is the entry point for any LLM, agent or human operator taking over Career OS. A fresh operator must be able to execute without prior conversation context.

For cross-platform takeover and interrupted-run recovery, read [HANDOFF.md](HANDOFF.md) as part of onboarding. It explains how to reconstruct live state from Airtable and resume safely.

Canonical run prompts are stored in [`prompts/DAILY_JOB_TRACKER.md`](prompts/DAILY_JOB_TRACKER.md) and [`prompts/WEEKLY_CAREER_INTELLIGENCE.md`](prompts/WEEKLY_CAREER_INTELLIGENCE.md). Use the matching prompt for the workflow being executed; do not assume another platform has imported this account's scheduled automations.

## 1. Read configuration in this order

Read the current default-branch versions of:

1. [Candidate Profile](CANDIDATE_PROFILE.md) — identity, education, eligibility and preferences.
2. [Candidate Background](CANDIDATE_BACKGROUND.md) — technical and project evidence.
3. [Operating Instructions](instructions/CAREER_OS_TRACKING_INSTRUCTIONS.md) — execution, scoring, verification, Airtable and safety rules.
4. [VLSI & Semiconductor directory](companies/vlsi-semiconductor/vlsi-semiconductor.md).
5. [Embedded & Electronics directory](companies/embedded-electronics/embedded-electronics.md).
6. [Controls & Robotics directory](companies/controls-robotics/controls-robotics.md).
7. [Job Boards & ATS directory](sources/job-boards-ats/job-boards-ats.md).

Repository: https://github.com/CA-Thyagaraju/Job-nhi-milega

Do not rely on a previous chat, cached copy, old summary or previous run's in-memory context. If a required file cannot be read, report the exact blocker and do not substitute stale data.

## 2. Source-of-truth hierarchy

- **GitHub:** candidate profile, candidate background, workflow configuration, employer universe, source directories and classifications.
- **Airtable:** only live vacancy records, confirmed application records and run audit records.
- **Official employer careers pages / employer-specific ATS:** vacancy verification authority.
- **LinkedIn and job boards:** discovery leads only, subject to source exclusions and operating instructions.

The LLM is the execution layer. It reads current configuration and operational state, performs discovery and verification, then writes permitted changes. No prior conversation is required.

## 3. Airtable operational model

Base: Career OS — `appcp6u2HcfqUg3SZ`  
URL: https://airtable.com/appcp6u2HcfqUg3SZ

| Table | ID | Purpose |
|---|---|---|
| Job Tracker | `tblqFrgg7EniDUdEB` | Officially verified active vacancies |
| Applications | `tbl3Hq2YlbzAIbugk` | Actual user-confirmed submissions |
| Run Logs | `tblmWyEZwMaul0XQr` | One audit record per actual run |
| Watchlist | `tblfRgvV2cwc8wozK` | Unverified vacancy leads awaiting recheck |
| Search Coverage | `tblT3Dzd9eB06IVSM` | Employer/source inspection history, cadence and access health |
| Company Intel | `tblThj9ViukwHg7LF` | Company-level engineering, hiring, expansion and compensation intelligence |

All six tables are active in the operating architecture. Job Tracker remains restricted to officially verified active vacancies; unverified leads go to Watchlist with their evidence gap. Search Coverage records actual employer/source inspections and is used to plan due checks. Company Intel stores sourced company-level research and is refreshed when meaningful evidence changes. Run Logs remains the audit trail, with exactly one record per actual run. Preserve historical records and deduplicate before writing.

Do not use the former Airtable directory tables as source inputs:
- `tblC0K4rlx1AzZHCE`
- `tblwZxIUvDtA3hUDb`
- `tblKDfY1TOYmf6z82`
- `tblGWF7MPDsfmawtv`

A GitHub link does not grant Airtable access. The operator needs its own authorised connector/API access.

## 4. Required capabilities

A complete run needs:
- GitHub read access.
- Web search and/or browser access for discovery.
- Browser access to official employer careers pages and employer-specific ATS.
- Airtable read/write access to the three active tables.
- A scheduler for recurring runs.

Tool names differ between LLM products. Use equivalent capabilities without claiming unavailable integrations.

## 5. Fresh-run execution sequence

1. Read all seven configuration files listed in Section 1.
2. Read current Job Tracker, Applications, Watchlist, Search Coverage, Company Intel and recent Run Logs records. Retrieve all pages.
3. Determine daily, three-day and weekly cohorts from GitHub directory tags/priorities, Search Coverage and recent Run Logs. If history is insufficient, prefer a fresh inspection over guessing.
4. Search the three technical lanes independently with fair query/source budgets.
5. Use job boards/LinkedIn only for discovery; verify each vacancy on official employer careers or employer-specific ATS.
6. Check active status, title, location, requisition ID, degree and 2027 eligibility, experience, employment type/duration, deadline and application route where published.
7. Score only after eligibility review. Keep relevance and gap severity separate.
8. Deduplicate against Job Tracker. Preserve user-managed status and notes.
9. Add only verified active vacancies to Job Tracker. Store promising unverified leads in Watchlist with the exact evidence gap and discovery URL; update or close existing leads when rechecked.
10. Update Search Coverage only for sources actually inspected, recording check outcome, access status, relevant open-role count and evidence. Refresh Company Intel when new, material company-level evidence is found; retain source URLs and research date. Create Applications records only after confirmed submission.
11. Append exactly one Run Logs record for the actual run, including partial/failed runs, actual sources checked, confirmed writes and blockers.
12. Report verified vacancies, unverified leads, rejections, coverage actually achieved and limitations.

## 6. Recovery and interrupted runs

Treat Airtable as the persistent record of completed writes. If interrupted:
- Read Airtable first to determine which writes succeeded.
- Inspect recent Run Logs to determine whether this run was already logged.
- Do not blindly replay writes or create duplicate vacancy/application/log records.
- Re-run verification where evidence is missing or stale.
- Report partial completion accurately.

## 7. User-control and safety boundaries

Never submit applications, create external accounts, complete forms, send emails, contact recruiters, message on LinkedIn or change user-managed application statuses without explicit, specific permission.

Never invent candidate facts, eligibility, salary, deadlines, source attempts or write success.

## 8. Recurring schedule

Schedules are platform-specific and are not recreated by importing this repository. A new platform must configure its own scheduler and credentials. Use daily top-tier pass, every-three-days startup/next-tier pass and Sunday full weekly sweep as described in the operating instructions.

## 9. Privacy

This repository is public and contains candidate-specific professional information. Do not add phone numbers, email addresses, home address, government identifiers, credentials, private application answers or other sensitive data. If the candidate no longer wants this profile public, move candidate files to a private configuration store and update these references.
