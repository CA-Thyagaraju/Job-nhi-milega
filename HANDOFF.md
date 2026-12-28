# Career OS — LLM Handoff Protocol

Use this document when a different LLM, agent or operator takes over Career OS. The goal is to continue from the latest durable state, not to replay a previous run from memory.

## 1. Start from the repository, not the conversation

Repository: https://github.com/CA-Thyagaraju/Job-nhi-milega

Read the current default-branch versions of these files before every fresh run, in this order:

1. `BOOTSTRAP.md`
2. `CANDIDATE_PROFILE.md`
3. `CANDIDATE_BACKGROUND.md`
4. `instructions/CAREER_OS_TRACKING_INSTRUCTIONS.md`
5. `companies/vlsi-semiconductor/vlsi-semiconductor.md`
6. `companies/embedded-electronics/embedded-electronics.md`
7. `companies/controls-robotics/controls-robotics.md`
8. `sources/job-boards-ats/job-boards-ats.md`

Use the current default branch. Do not rely on chat history, copied prompts, cached files or previous model summaries. If a required file cannot be read, stop the affected work and report the exact blocker.

## 2. Connect to the same operational database

Airtable base: Career OS  
Base ID: `appcp6u2HcfqUg3SZ`  
URL: https://airtable.com/appcp6u2HcfqUg3SZ

The six active tables are:

| Table | ID | Role in the system |
|---|---|---|
| Job Tracker | `tblqFrgg7EniDUdEB` | Verified active vacancies only |
| Applications | `tbl3Hq2YlbzAIbugk` | Candidate-confirmed submissions only |
| Run Logs | `tblmWyEZwMaul0XQr` | One audit record per actual run |
| Watchlist | `tblfRgvV2cwc8wozK` | Unverified leads and their evidence gaps |
| Search Coverage | `tblT3Dzd9eB06IVSM` | Actual source inspections, cadence and access health |
| Company Intel | `tblThj9ViukwHg7LF` | Sourced company-level engineering and hiring intelligence |

A GitHub URL does not grant Airtable access. The incoming operator must have authorised Airtable connector/API access and the required read/write permissions. If access is unavailable, do not pretend the system has been resumed; report that the operational state could not be loaded.

## 3. Reconstruct the latest state before searching

Read all pages of the six tables, or retrieve sufficient complete records using pagination:

- **Run Logs:** identify the latest completed, partial or failed runs, their timestamps, scope, blockers and confirmed writes.
- **Search Coverage:** identify sources actually inspected, last check dates, access status, cadence and due sources.
- **Watchlist:** identify leads awaiting verification, their exact evidence gaps and watch status.
- **Job Tracker:** identify currently tracked vacancies, their official URLs, last checked dates and user-managed statuses.
- **Applications:** identify only submissions confirmed by the candidate.
- **Company Intel:** identify existing sourced company research and its last-researched dates.

Use GitHub directories to define the employer/source universe and priorities. Use Airtable Search Coverage and Run Logs to determine what was actually inspected and when. Do not infer a successful check from a planned query or from a source merely appearing in a directory.

## 4. Decide where to resume

1. Apply the cadence rules in the operating instructions: daily top-tier pass, every-three-days startup/next-tier pass and Sunday full sweep.
2. Select due sources from the GitHub directories, Search Coverage and Run Logs.
3. If the last run was partial or failed, inspect its recorded scope and blockers. Continue with work that remains incomplete.
4. If it is unclear whether a write succeeded, inspect Airtable before retrying.
5. If a source's prior check cannot be established, treat it as unchecked and inspect it afresh rather than guessing.

Do not repeat already completed work solely because the model or platform has changed. Equally, do not skip a source merely because a previous run claimed it was checked; the evidence and timestamp must be present.

## 5. Execute using the operating instructions

Search the three technical lanes independently. Discover roles using permitted sources, then verify shortlisted vacancies on official employer careers pages or employer-specific ATS pages. Check explicit degree and 2027 graduation eligibility. Apply scoring only after eligibility review.

Write data to the correct table:

- Verified active vacancy → Job Tracker.
- Promising but unverified lead → Watchlist, with discovery URL and exact evidence gap.
- Actual source inspection → update Search Coverage.
- Material, attributable company-level finding → update Company Intel with source URLs.
- Candidate-confirmed application → Applications.
- Actual run audit → exactly one Run Logs record.

Preserve historical records, deduplicate before writing and do not overwrite user-managed statuses. Never submit applications or contact employers/recruiters without specific permission.

## 6. Recovery after interruption

A run may stop after some writes have succeeded. Treat Airtable as the durable record of completed operations.

- Read the relevant table before retrying any write.
- Match vacancies using employer + requisition ID; where no ID exists, use employer + role + location.
- Check Watchlist and Job Tracker before promoting or recreating a lead.
- Check recent Run Logs before appending a log. Each actual run must have exactly one audit record; do not create a second log for the same run.
- Never assume a multi-table operation was atomic.
- Report what was confirmed, what remains incomplete and what could not be verified.

## 7. Finish with an auditable handoff

At the end of every run, report:

- Run status and timestamp.
- Actual sources inspected, grouped by lane/cadence.
- New or updated verified vacancies.
- Watchlist additions/promotions/closures.
- Company Intel changes.
- Search Coverage updates.
- Confirmed blockers and incomplete scope.
- Airtable write confirmation, including the Run Logs record.

The next operator should be able to start again from Airtable and this repository without needing the previous conversation.

## 8. Canonical run prompts

The exact task prompts for the two Career OS workflows are version-controlled in the repository:
- [Daily Job Tracker prompt](prompts/DAILY_JOB_TRACKER.md)
- [Weekly Career Intelligence prompt](prompts/WEEKLY_CAREER_INTELLIGENCE.md)

When running a workflow manually or recreating it on another platform, use the matching prompt verbatim as the task-level instruction, then follow the current repository operating instructions. These files are the portable equivalents of the task prompts used by the existing scheduled automations. If a prompt changes, update the corresponding scheduled automation prompt too; keep both copies aligned.

The prompts define the task and boundaries, but do not carry account-specific credentials, Airtable authorisation, browser sessions or schedules. A different person's ChatGPT account will not inherit Achutha's automations or permissions merely by receiving this repository link.

## 9. What this repository does not provide

This repository defines the system, not the runtime. It does not contain Airtable credentials, browser sessions, search subscriptions, LLM API keys or scheduler configuration. A new LLM platform must independently connect authorised tools and configure its own schedule. Do not copy secrets into this public repository.

**Core principle:** GitHub defines what to do; Airtable records what has happened; the LLM performs the work.