# Career OS — Job Tracking Instructions

This document is the operating specification for the Career OS vacancy-search workflow and its Airtable records. It is intended to be reusable by ChatGPT, an agent, or a human operator.

## 1. Candidate profile and search objective

- Candidate: Achutha Thyagaraju.
- Degree / institution: B.Tech Electrical Engineering, NIT Rourkela.
- Graduation: 2027.
- Current CGPA: 8.33.
- Search objective: worthwhile fresher/new-graduate engineering opportunities and eligible internships/PPO pathways across three separate lanes:
  1. VLSI & Semiconductor.
  2. Embedded & Electronics.
  3. Controls & Robotics.

### Role scope

Include full-time roles and internships/apprenticeships that are genuinely suitable for a 2027 graduate. Search graduate engineer, GET, trainee, new-grad, entry-level, junior and 0–2 year roles. Include 6-month-or-longer internships and PPO-linked roles. Shorter internships may be included only when unusually strong and explicitly eligible.

Exclude roles with hard eligibility barriers the candidate cannot meet, including mandatory prior full-time experience, degree/discipline restrictions, graduation-year restrictions, or mandatory exams/qualifications not held. Do not confuse an attractive technical match with actual eligibility. Distinguish immediate-start internships from roles that begin after graduation.

## 2. Search geography and compensation

Prioritise locations in this order:
1. Bengaluru.
2. Chennai.
3. Hyderabad.
4. Pune.
5. Other locations in India.

Search international roles separately. Include only exceptional opportunities where the employer or official job description supports eligibility for an Indian applicant and credible visa/work-authorisation sponsorship. Never infer sponsorship from generic company policy. Remote roles count only when India-based applicants can genuinely apply.

Compensation preference:
- Preferred minimum: ₹13 LPA.
- Ideal: ₹20 LPA or higher.
- Do not discard a strong, eligible role solely because compensation is not published.
- Never invent or estimate a salary as if it were official.

## 3. Search cadence and source rules

Run three independent search lanes. Give each lane its own planned query/source budget; do not allow one lane's large result set to consume another lane's coverage. Search the lanes independently, then deduplicate cross-track vacancies and retain the best-fitting track/resume.

### Daily priority pass

Every day, search official employer career pages and LinkedIn Jobs for top-tier, globally recognised MNCs and exceptionally strong engineering employers across all three lanes. LinkedIn is a discovery source only. Verify every shortlisted vacancy on the employer's official careers page or employer-specific ATS.

### Every-three-days pass

Every three days, expand to recognised high-quality startups and the next tier of strong MNCs in all three lanes. Use the Search Coverage registry's cadence and priority fields to determine which sources are due.

### Full weekly sweep

Once a week, sweep the complete employer universe in the three domain directories and the relevant job-board/ATS discovery directory in the GitHub repository (see Section 5). Include sources not covered in the daily or three-day passes and retry blocked/partial sources where sensible. The weekly sweep is not replaced by the daily top-employer pass.

On days when a three-day or weekly pass is due, include those sources in addition to the daily priority pass. Use last-check dates and cadence records to avoid unnecessary repeat checks, unless a new lead or deadline justifies rechecking.

### Source hierarchy

1. Employer's official careers page.
2. Employer-specific official ATS listing (Workday, Greenhouse, Lever, SmartRecruiters, iCIMS, SAP SuccessFactors, Oracle Recruiting, Ashby, etc.).
3. LinkedIn and other legitimate job boards/specialist engineering or startup sites as discovery leads only.

Indeed is excluded from active Career OS vacancy sourcing. LinkedIn is permitted for daily discovery but is never the final verification source. Gmail job alerts may be searched for leads, but every lead must be independently verified. Do not rely on search snippets, old listings, email alerts, or third-party copies as proof that a vacancy is active.

Use connected browser/search capabilities where available. Use Apify only if an Apify integration is actually connected and available; never claim it was used otherwise.

## 4. Vacancy verification and assessment

Before a vacancy is marked verified, confirm from the official employer careers page or official ATS:
- The vacancy is active and has a usable application route.
- Exact role title, company, location and requisition/job ID (if published).
- Degree, discipline, graduation-year, experience and other eligibility requirements.
- Posting date and deadline only when officially stated.
- Salary only when officially published.
- The official job URL and direct apply URL.

Mark inaccessible, expired, ambiguous or unverified listings clearly. Do not put unverified leads in Job Tracker; place them in Watchlist.

### Fit score and recommendation

Use a 10-point overall match score and keep technical relevance and gap severity separate:
- Technical alignment: 30%.
- Fresher / eligibility fit: 20%.
- Employer quality: 20%.
- Compensation: 20%.
- Location: 10%.

Use these recommendations:
- **APPLY / HIGH PRIORITY:** 8.0 or higher.
- **CONSIDER:** 6.5–7.9.
- **SKIP:** below 6.5 or hard-ineligible.

Apply the rubric thoughtfully. Do not use keyword overlap as a substitute for experience/eligibility review. Stretch roles may be surfaced if gaps are explicit. Record technical relevance out of 10 and gap severity out of 10; higher gap severity means larger gaps.

Recommend the correct resume track:
- VLSI / Semiconductor.
- Embedded / Controls / Robotics.

Report why the role fits, gaps/risks, experience and eligibility, location, official pay/deadline when published, score, recommendation and direct application URL.

## 5. GitHub — authoritative source for search directories

Repository: `CA-Thyagaraju/Job-nhi-milega`  
Repository URL: https://github.com/CA-Thyagaraju/Job-nhi-milega

The GitHub repository is the single source of truth for the employer and discovery-source directories. **Do not use Airtable directory tables as the source of employer names, official career URLs, priority classifications, domain membership or job-board/ATS source details. Do not regenerate or overwrite the GitHub directories from Airtable.**

Read these files from the repository's default branch before each relevant search run, and use their current committed contents:

| Directory | Authoritative GitHub file |
|---|---|
| VLSI & Semiconductor companies | [`companies/vlsi-semiconductor/vlsi-semiconductor.md`](https://github.com/CA-Thyagaraju/Job-nhi-milega/blob/main/companies/vlsi-semiconductor/vlsi-semiconductor.md) |
| Embedded & Electronics companies | [`companies/embedded-electronics/embedded-electronics.md`](https://github.com/CA-Thyagaraju/Job-nhi-milega/blob/main/companies/embedded-electronics/embedded-electronics.md) |
| Controls & Robotics companies | [`companies/controls-robotics/controls-robotics.md`](https://github.com/CA-Thyagaraju/Job-nhi-milega/blob/main/companies/controls-robotics/controls-robotics.md) |
| Job boards & ATS discovery sources | [`sources/job-boards-ats/job-boards-ats.md`](https://github.com/CA-Thyagaraju/Job-nhi-milega/blob/main/sources/job-boards-ats/job-boards-ats.md) |

The corresponding README files provide directory-specific context and should be consulted when needed. Treat the committed Markdown files as authoritative even if Airtable contains older, incomplete or conflicting directory records. If a GitHub file cannot be accessed, report the access problem; do not silently fall back to an Airtable directory snapshot. Preserve the directory's classifications and official-URL rules when planning searches.

GitHub is authoritative for directory configuration only. Airtable remains the operational system of record for vacancies, applications, company intelligence, run logs, watchlist leads and source-inspection coverage, as defined below.

## 6. Airtable — operational system of record

Base: **Career OS**  
Base ID: `appcp6u2HcfqUg3SZ`  
Base URL: https://airtable.com/appcp6u2HcfqUg3SZ

### Core tables

| Table | Table ID | Purpose |
|---|---|---|
| Job Tracker | `tblqFrgg7EniDUdEB` | Canonical, officially verified active vacancies |
| Applications | `tbl3Hq2YlbzAIbugk` | User-confirmed applications and next actions |
| Run Logs | `tblmWyEZwMaul0XQr` | One audit record for each scheduled search run |
| Watchlist | `tblfRgvV2cwc8wozK` | Discovery leads not yet officially verified |
| Search Coverage | `tblT3Dzd9eB06IVSM` | Source inspection ledger and cadence registry |
| Company Intel | `tblThj9ViukwHg7LF` | Company research maintained by the weekly intelligence workflow |

Do not use the former Airtable directory tables (`tblC0K4rlx1AzZHCE`, `tblwZxIUvDtA3hUDb`, `tblKDfY1TOYmf6z82`, `tblGWF7MPDsfmawtv`) as directory inputs. They are legacy copies and may be stale. Directory changes must be made in the GitHub Markdown files, not in Airtable. For Airtable operational tables, always read existing records before writing. Deduplicate and preserve existing information and user-managed state. Use the Airtable connector and exact table/field names or IDs. Never claim a write succeeded until Airtable confirms it.

## 7. Job Tracker rules

Table: `Job Tracker` — `tblqFrgg7EniDUdEB`

Create or update only officially verified, active vacancies. Use these fields where supported:
- Role
- Company
- Location
- Track
- Job ID
- Official Job URL
- Apply URL
- Source / ATS
- Posted Date
- Verified Date
- Status
- Match Score
- Salary (LPA)
- Eligibility / Fit Notes
- Skills / Gaps
- First Seen
- Last Checked
- Deadline
- Deadline Type
- Relevance Score
- Gap Severity
- Recommendation
- Applications (linked application record)

Track values:
- `VLSI / Semiconductor`
- `Embedded / Controls / Robotics`
- `Adjacent Electrical / Electronics`

Deduplication:
1. Primary key: Company + Job ID.
2. If Job ID is unavailable: Company + Role + Location.

For an existing record, update vacancy facts and Last Checked. Never overwrite a user-managed lifecycle status of Applying, Applied, Interview, Offer, Rejected or Closed. New verified vacancies may be set to New or Consider. Mark a vacancy Closed only when the official source confirms closure. Do not delete records.

Do not create multiple records for the same requisition because it appears in multiple sources or lanes. Preserve the best-fitting track and link related application records.

## 8. Watchlist rules

Table: `Watchlist` — `tblfRgvV2cwc8wozK`

Use Watchlist for leads that have not yet cleared official verification. Record:
- Lead
- Company
- Role
- Location
- Discovery URL
- Reason Unverified
- Last Checked
- Watch Status

New unverified leads should normally use Watch Status = `Recheck`. Update to Verified only after official verification; use Discarded when the lead is invalid, expired or unsuitable. Do not promote a lead to Job Tracker until official verification is complete.

## 9. Applications rules — strict user control

Table: `Applications` — `tbl3Hq2YlbzAIbugk`

Applications is a record of actual, user-confirmed submissions, not a list of jobs the candidate might apply to.

Create an Applications record only after Achutha confirms that an application was submitted. Never infer submission from a Job Tracker status, a saved link, an application plan, or an agent recommendation.

Use fields:
- Application
- Company
- Role
- Job ID
- Status
- Applied Date
- Next Action
- Follow-up Date
- Notes
- Job URL
- Resume Version
- Tracked Vacancy (link to canonical Job Tracker record)
- Assessment / OA Date
- Interview Date

Application status choices:
- Planned
- Resume Tailoring
- Applied
- OA
- Interview
- Offer
- Rejected
- Withdrawn

Keep the Application record linked to its canonical Job Tracker vacancy using Tracked Vacancy. Record the exact resume version used. Add assessment/interview dates only when confirmed. Keep next actions and follow-up dates factual and actionable.

**Never** submit an application, create an account, complete an external form, send an email, contact a recruiter, send a LinkedIn message, or change a user's application status without explicit permission for that specific action. The search workflow is discovery, verification, analysis and recordkeeping only.

## 10. Search Coverage registry — mandatory source-level audit

Table: `Search Coverage` — `tblT3Dzd9eB06IVSM`

This is the operational inspection ledger: 243 employer-track entries across the three lanes plus 20 cross-track job-board/ATS entries (263 total in the current registry). Match records by exact Employer / Source name and Track. Do not create duplicates.

For every employer careers page, employer-specific ATS page or job-board/ATS source actually attempted in a run, update its existing record:
- Last Checked: today's date, including failed attempts.
- Access Status:
  - Working only when the page and relevant listings/results were actually inspectable.
  - Blocked for explicit denial/bot block.
  - Temporary error for timeout/server failure.
  - Partial / incomplete when only part could be inspected.
  - Unverified URL when missing or demonstrably not official.
  - Not checked only when no attempt was made.
- Last Successful Check: update to today only after a genuinely successful inspection. Never overwrite it on failed attempts.
- Relevant Open Roles: set a count only when the source was sufficiently inspected. Set 0 only after a successful, adequately scoped inspection finds none. Leave unchanged when blocked, partial or inconclusive.
- Last New Vacancy: today only when a genuinely new relevant vacancy is confirmed on the official employer careers page or official ATS. Aggregator-only leads do not qualify.
- Last Run / Evidence: concise exact source/page, result, blockers and requisition IDs where relevant.

Update in batches of no more than 50 records. Only mark sources actually attempted; never bulk-mark the registry as checked. Preserve cadence, priority and other fields. If an employer appears under multiple tracks, update only the matching track rows actually relevant to the inspection. For job-board entries, record access/discovery evidence but do not count aggregator listings as verified open roles. An employer-specific ATS inspection should update the employer's coverage row as well as the platform row only if the platform directory source itself was inspected.

Record counts of attempted, successful, blocked/errored/partial and updated coverage rows in Run Summary or Errors / Blockers. If synchronisation fails, state exactly what failed. Never infer success from snippets, email alerts, known URLs or prior runs.

## 11. Run Logs — one record per run

Table: `Run Logs` — `tblmWyEZwMaul0XQr`

Append exactly one audit record for each scheduled run, including runs with zero new vacancies or partial/failed execution.

Fields:
- Run
- Run Date
- Automation
- Status
- Sources Checked
- New Vacancies
- Updated Vacancies
- Rejected / Expired
- Errors / Blockers
- Run Summary

Daily Job Tracker status values:
- Completed
- Partial
- Failed
- No New Jobs

Weekly Career Intelligence status values:
- Completed
- Partial
- Failed

Use No New Jobs when no new vacancy was found but the search and any required rechecks completed; report existing-record updates separately. Use Partial when some planned sources or writes could not be completed. Use Failed when the run could not meaningfully execute. Enter zero counts rather than leaving counts ambiguous.

The Run Summary should include:
- Search lanes and cadence tier(s) covered.
- Sources and source types actually checked.
- New, updated and rejected/expired vacancy counts.
- Watchlist changes.
- Search Coverage attempted/successful/blocked/partial/updated counts.
- Eligibility or deadline findings worth noting.
- Any tool, access, source or Airtable blockers.

Do not append duplicate audit rows for retries unless the system has actually performed a separate run. Do not claim that the whole registry was checked if only a subset was inspected.

## 12. Scheduled routines and current run references

### Daily Job Tracker
- Task ID: `6b2c0720c1c48191ab92fa7c5da6a136`
- Cadence: daily, 09:00 Asia/Kolkata.
- Purpose: daily top-tier MNC/employer pass; include the every-three-days and weekly tiers when due.
- Last recorded run known at document creation: 27 December 2026, partial completion.
- Latest run result: https://chatgpt.com/c/6b2de440-b124-83e8-89c7-4a71f38de382

### Weekly Career Intelligence
- Task ID: `6b2c07f3c11c8191850606ee41b83531`
- Cadence: Monday, 09:00 Asia/Kolkata.
- Purpose: market and career intelligence (hiring cycles, company expansion/R&D, investment, compensation evidence, technology shifts, skill gaps, learning priorities, portfolio recommendations and companies to watch). This is not a substitute for the vacancy-source weekly sweep.

### Latest Daily Job Tracker run — 27 December 2026

Recorded result: **Partial completion**.

- No new vacancy cleared all official verification and eligibility requirements.
- One existing vacancy was rechecked/updated: Texas Instruments — Test Engineer, Job ID 25021009, Bengaluru; reported match 8.4/10, APPLY / HIGH PRIORITY.
- Three unverified leads were placed in Watchlist: HARMAN Embedded Software Intern (R-57757-2026), Agnikul Cosmos Power Electronics Engineer, and Micron India Campus Team (JR116010).
- 133 distinct employer-careers URLs and 18 ATS/job-board platform URLs were attempted (151 total).
- Four Search Coverage records were synchronised: TI, Synopsys, Qualcomm and Micron. Two were Working and two Partial / incomplete.
- The report stated that the remaining source-inspection results could not be synchronised due to the tool-call limit; those records were not falsely marked successful.
- Reported Airtable actions: 0 new vacancies, 1 updated vacancy, 3 Watchlist leads, 4 Search Coverage records updated, and one Run Logs record appended.
- Applications table was inspected and contained 0 records at that run.
- The run was correctly reported as Partial, not as a complete registry synchronisation.

Run chat: https://chatgpt.com/c/6b2de440-b124-83e8-89c7-4a71f38de382

### Airtable snapshot at instruction-file creation

- Job Tracker: 13 records.
- Applications: 0 records.
- The latest completed daily report is the 27 December 2026 partial run described above. Refresh these counts and run details from Airtable/automation run data on future use; do not treat this snapshot as live state.

## 13. Reporting and integrity rules

- Report only what was actually found and verified.
- Cite official sources for vacancy claims and include dates.
- Distinguish verified facts, inference and speculation.
- Never invent job IDs, salary, deadlines, eligibility, sponsorship, source attempts or application progress.
- Never present an aggregator lead as a confirmed vacancy.
- Never claim Airtable or GitHub writes succeeded without a confirmed tool result.
- If there are no qualifying jobs, say so clearly; do not pad the report with weak matches.
- Return all genuinely worthwhile matches; do not impose an arbitrary result cap.
- Do not apply, create accounts, contact recruiters or send messages.
- Preserve user-managed statuses and existing useful notes.
- When a source or tool is unavailable, record the limitation and continue only where safe and useful.
