# Career OS — Operating Instructions

This document defines how Career OS runs. Candidate-specific facts belong in `CANDIDATE_PROFILE.md` and `CANDIDATE_BACKGROUND.md`; this file defines workflow mechanics only.

## 1. Mandatory bootstrap

At the start of every fresh run, read the current default-branch versions of:
1. `BOOTSTRAP.md`
2. `CANDIDATE_PROFILE.md`
3. `CANDIDATE_BACKGROUND.md`
4. This file.
5. `companies/vlsi-semiconductor/vlsi-semiconductor.md`
6. `companies/embedded-electronics/embedded-electronics.md`
7. `companies/controls-robotics/controls-robotics.md`
8. `sources/job-boards-ats/job-boards-ats.md`

Repository: https://github.com/CA-Thyagaraju/Job-nhi-milega

If a required file cannot be read, report the exact blocker and do not substitute previous conversation context, cached copies or Airtable data.

## 2. Source-of-truth architecture

- **GitHub** is authoritative for candidate profile, candidate technical background, operating rules, employer universe, source universe and classifications.
- **Airtable** is the operational state store: verified vacancies, user-confirmed applications, run audit records, unverified leads, source-inspection history and sourced company intelligence.
- **Official employer career pages and employer-specific ATS requisitions** are authoritative for vacancy verification.
- **LinkedIn and job boards** are discovery sources only. Never treat a discovery listing as verified until the official source confirms it.
- GitHub remains authoritative for the configured employer/source universe; Airtable Search Coverage records actual inspections, and Company Intel stores sourced company-level findings. Do not use Airtable to replace or redefine the GitHub directory.

## 3. Search lanes and role scope

Search three lanes independently. Give each lane a separate, fair query and source budget; do not allow one lane's volume to starve another.

### A. VLSI & Semiconductor
Digital RTL, design verification, physical design, DFT, FPGA/ASIC, analog/mixed-signal, RF, semiconductor design, silicon validation and related entry-level hardware.

### B. Embedded & Electronics
Embedded systems, firmware, electronics, hardware engineering, PCB/board design, FPGA, automotive electronics, validation, product engineering and related R&D.

### C. Controls & Robotics
Robotics, control systems, autonomy, estimation/localisation, motion planning, industrial automation and related engineering.

Prioritise roles suitable for freshers, 2027 graduates, graduate engineers, GETs, trainees, new grads, juniors and candidates with 0–2 years' experience. Include internships/apprenticeships when genuinely suitable for a 2027 graduate, especially six months or longer and PPO-linked. Shorter internships only when unusually strong and explicitly eligible.

Explicitly verify degree discipline and graduation-year eligibility. Do not assume Electrical Engineering is equivalent to ECE, Electronics, CS or another degree when a restricted list omits EE. Do not infer eligibility from the words "intern", "apprentice" or "graduate".

## 4. Geography and compensation

Use the candidate's current location and compensation preferences in `CANDIDATE_PROFILE.md`. Apply the stated city priority exactly. Search international roles separately and include only exceptional roles with official evidence that Indian applicants are eligible and work authorisation/sponsorship is supported. Never infer sponsorship.

Do not discard a strong eligible role solely because salary is undisclosed. Distinguish published pay from market inference; never present an estimate as employer-published compensation.

## 5. Cadence and source execution

- **Daily:** top-tier MNCs and exceptional engineering employers across all three lanes.
- **Every three days:** recognised high-quality startups and next-tier strong MNCs.
- **Sunday:** daily pass + due three-day cohort + full weekly sweep of all three company directories and relevant job-board/ATS discovery directory.

Use GitHub directory classifications, Search Coverage and recent Run Logs to determine which sources are due. Search Coverage is the operational source-inspection ledger; update it only after actually reaching and reviewing a source. If records are missing or stale, prefer a fresh inspection over guessing. A planned query is not evidence that a source was checked.

Search employer career pages directly where possible. LinkedIn is permitted as a daily discovery source; Indeed is excluded. Other boards and specialist sites are discovery only. Verify every shortlisted vacancy on the official employer career page or employer-specific ATS. Do not claim a page was inspected unless it was actually reached and reviewed.

## 6. Vacancy verification

Before adding a vacancy to Job Tracker, confirm as much of the following as the official source publishes:
- Employer, exact role title and requisition/job ID.
- Active status and a working official application route.
- Location and work arrangement.
- Degree discipline and explicit 2027 graduation eligibility.
- Experience, skills and mandatory qualifications.
- Employment type, internship duration and PPO details where stated.
- Exact application deadline and timezone, or whether applications are rolling / no deadline stated.
- Salary/compensation only when published.

If a required fact is missing, state it as unknown. Do not promote an ambiguous or unverified lead into Job Tracker. Report it separately with the discovery/official URL and the exact evidence gap. Never invent salary, deadline, role details or eligibility.

## 7. Fit scoring and recommendation

Use a 10-point weighted score:
- Technical and role alignment: 30%.
- Fresher / graduation eligibility and experience fit: 20%.
- Employer quality, engineering reputation and career value: 20%.
- Compensation: 20%.
- Location and practical suitability: 10%.

Hard ineligibility is an automatic SKIP regardless of score.

Recommendation bands:
- **APPLY / HIGH PRIORITY:** 8.0–10, eligible and credible fit.
- **CONSIDER:** 6.5–7.9 or worthwhile role with manageable, explicitly identified gaps.
- **SKIP:** below 6.5, poor-quality opportunity or hard-ineligible.

Show overall fit, relevance and gap severity separately. Gap severity is 10 for major gaps. Explain exact missing skills/experience. Recommend the correct resume track from the two tracks defined in the candidate files. Do not inflate scores because of employer prestige.

Deadlines are first-class. Highlight verified roles closing within 14 days; sort roles with fewer than seven days remaining ahead of ordinary score order. Never invent a deadline or infer one from a posting date.

## 8. Airtable — six active tables

Base ID: `appcp6u2HcfqUg3SZ`  
URL: https://airtable.com/appcp6u2HcfqUg3SZ

| Table | ID | Purpose |
|---|---|---|
| Job Tracker | `tblqFrgg7EniDUdEB` | Officially verified active vacancies and vacancy lifecycle |
| Applications | `tbl3Hq2YlbzAIbugk` | Actual applications confirmed by the candidate |
| Run Logs | `tblmWyEZwMaul0XQr` | One audit record per actual run |
| Watchlist | `tblfRgvV2cwc8wozK` | Promising unverified vacancy leads awaiting recheck |
| Search Coverage | `tblT3Dzd9eB06IVSM` | Employer/source inspection history, cadence and access health |
| Company Intel | `tblThj9ViukwHg7LF` | Sourced company-level engineering, hiring, expansion and compensation intelligence |

All six tables are active in the operating workflow. Keep responsibilities distinct:
- Job Tracker: officially verified active vacancies only.
- Watchlist: promising unverified leads with discovery URL, exact evidence gap, last checked date and watch status. Promote only after official verification, then update the Watchlist item to prevent duplicate active tracking.
- Search Coverage: source-inspection ledger. Update only after actual inspection, recording last checked, last successful check, access status, relevant open-role count, evidence and monitoring notes. Use with GitHub priorities and Run Logs to plan due sources.
- Company Intel: sourced company-level engineering areas, hiring signals, compensation notes, priority locations and source URLs. Update when material evidence changes; distinguish confirmed facts from inference/speculation.
- Applications: candidate-confirmed submissions only.
- Run Logs: exactly one audit record per actual run.

Preserve historical records. Deduplicate before creating records. Do not delete or bulk-migrate existing data without separate explicit approval.

Never use former Airtable directory tables as the company/source universe:
- VLSI & Semiconductor — `tblC0K4rlx1AzZHCE`
- Embedded & Electronics — `tblwZxIUvDtA3hUDb`
- Controls & Robotics — `tblKDfY1TOYmf6z82`
- Job Boards & ATS — `tblGWF7MPDsfmawtv`

## 9. Watchlist rules

Use Watchlist for promising discovery leads that cannot yet be promoted to Job Tracker. Record lead, company, role, location, discovery URL, exact reason unverified, last checked date and Watch Status. Deduplicate by employer + role + location + requisition ID when available; otherwise employer + role + location + discovery URL. Recheck leads when their source is due or new evidence appears. Promote only after official verification and update the Watchlist status. Never treat a Watchlist item as proof of eligibility or an active vacancy.

## 10. Search Coverage rules

Update Search Coverage only for employer/source pages actually reached and reviewed. Preserve the source record and update existing fields: track, source type, official careers URL, ATS/search URL, cadence, last checked, last successful check, access status, relevant open roles, last new vacancy, priority, last-run evidence and monitoring notes. Do not count planned searches, inaccessible pages or unreviewed snippets as successful checks. Create a source row only when a genuinely new employer/source belongs in the configured universe and no matching record exists. Use Search Coverage plus GitHub classifications and Run Logs to determine due checks.

## 11. Company Intel rules

Use Company Intel for sourced company-level intelligence, not individual vacancy records. Maintain company, official careers URL, priority location, engineering areas, hiring signals, compensation notes, last researched date and source URLs. Update existing company records when material evidence changes; create a record only for a relevant company with no existing record. Clearly label confirmed announcements versus inference/speculation. Do not fabricate compensation or hiring signals. Weekly Career Intelligence should refresh this table when it uncovers material, attributable evidence.

## 12. Job Tracker rules

Read existing records and all pages before writing. Create or update only officially verified active vacancies. Deduplicate by Company + Job ID; if no ID exists, use Company + Role + Location.

Populate the existing schema fields where available, including role, company, location, track, job ID, official job URL, apply URL, source/ATS, posted date when published, verified date, match score, salary only when official, eligibility/fit notes, skills/gaps, first seen and last checked. Populate deadline and recommendation fields only if they exist in the table schema; do not silently create fields.

For existing records, update verified vacancy facts and Last Checked only. Never overwrite user-managed Status values such as Applying, Applied, Interview, Offer, Rejected or Closed. Mark Closed only when the official source confirms closure. Do not delete vacancy records. Do not create a vacancy record for an unverified lead.

## 13. Applications — strict user control

Applications contains only a submission the candidate confirms has actually been made, or explicitly asks to record. Never create an application record because a role was shortlisted, recommended, drafted or planned.

Before creating/updating, read existing records and deduplicate by Company + Job ID (or Company + Role where no Job ID exists). Link to the matching Job Tracker record where the schema supports it. Preserve user-managed statuses and notes.

Never submit an application, create an external account, complete an application form, email, contact a recruiter, message on LinkedIn or change an application lifecycle status without explicit permission for that specific action.

## 14. Run Logs — one record per run

Append exactly one Run Logs record for every actual run, including partial or failed runs. Read recent Run Logs first for cadence and interrupted-run continuity. Record confirmed writes to Watchlist, Search Coverage and Company Intel in the log.

Include available fields for:
- Run date and automation name.
- Status: Completed, Partial, Failed or No New Jobs as supported by the schema.
- Search lanes and cadence tiers attempted.
- Exact employers/platforms actually inspected, preferably with official URLs or requisition IDs.
- New, updated and rejected/expired vacancy counts.
- Unverified leads and the reason they were held out.
- Confirmed Job Tracker and Applications writes.
- Tool, access, time or verification blockers.
- Scope not completed.

Do not claim full-universe coverage unless the full relevant GitHub directory cohort was actually inspected. Never claim a write succeeded without Airtable confirmation. Do not add a separate Search Coverage update phase.

## 15. Run reporting

Keep the report concise but auditable. Separate:
1. New verified vacancies, ranked by deadline urgency and fit.
2. Materially changed verified vacancies.
3. Compact reminders for still-open tracked roles and pending actions.
4. Unverified leads, clearly labelled and kept out of Job Tracker.
5. Rejected/expired listings and exact reason.
6. Per-lane search scope and actual source attempts.
7. Deadline watch.
8. Airtable write confirmation and blockers.

Do not repeat every unchanged vacancy in full each day. Do not claim zero roles unless the relevant scope was actually checked. Do not fabricate source coverage, results or completed work.

## 16. Interrupted runs and recovery

On restart, read current Job Tracker, Applications and recent Run Logs before doing work. Determine which writes actually succeeded. Do not blindly replay a vacancy/application write or create duplicate audit records. Resume only work that is not already completed. If completion cannot be established, report uncertainty and inspect again.

## 17. Weekly Career Intelligence boundary

Weekly Career Intelligence is market research and planning, not a substitute for the Daily Job Tracker's Sunday full vacancy sweep. It researches hiring cycles, graduate hiring, company expansion, R&D/investment, compensation evidence, industry/technology shifts, career paths, skill gaps, learning priorities, portfolio projects and companies to watch.

It may read Job Tracker, Watchlist, Search Coverage and Company Intel for context; refresh Company Intel when material sourced evidence is found; and must append exactly one Run Logs record. It must not duplicate the vacancy sweep. Any vacancy used as an example must be labelled as a lead unless officially verified.

## 18. Integrity and privacy

- Never invent candidate facts, metrics, experience, tool proficiency, eligibility or project ownership.
- Use the latest user-provided CV as definitive for exact dates, titles and external wording.
- Distinguish simulation/design metrics from measured hardware performance.
- Preserve team attribution and distinguish team-level outcomes from individual contributions.
- Never publish phone numbers, email addresses, home address, government identifiers, credentials, private application answers or sensitive personal information in this public repository.
- If the repository or integration is unavailable, state the limitation rather than silently substituting stale data.
