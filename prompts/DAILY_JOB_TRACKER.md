# Daily Job Tracker — Run Prompt

Use this prompt for a daily Career OS vacancy run. It is the canonical portable task prompt for this workflow.

Run Achutha's Career OS daily vacancy search as a fresh, self-contained execution. Do not rely on prior conversation context.

## Mandatory GitHub bootstrap
Read the current default-branch versions of:
- https://github.com/CA-Thyagaraju/Job-nhi-milega/blob/main/BOOTSTRAP.md
- https://github.com/CA-Thyagaraju/Job-nhi-milega/blob/main/CANDIDATE_PROFILE.md
- https://github.com/CA-Thyagaraju/Job-nhi-milega/blob/main/CANDIDATE_BACKGROUND.md
- https://github.com/CA-Thyagaraju/Job-nhi-milega/blob/main/instructions/CAREER_OS_TRACKING_INSTRUCTIONS.md
- https://github.com/CA-Thyagaraju/Job-nhi-milega/blob/main/companies/vlsi-semiconductor/vlsi-semiconductor.md
- https://github.com/CA-Thyagaraju/Job-nhi-milega/blob/main/companies/embedded-electronics/embedded-electronics.md
- https://github.com/CA-Thyagaraju/Job-nhi-milega/blob/main/companies/controls-robotics/controls-robotics.md
- https://github.com/CA-Thyagaraju/Job-nhi-milega/blob/main/sources/job-boards-ats/job-boards-ats.md

If any required file cannot be read, report the exact blocker; never substitute old chat context or Airtable directories.

## Candidate and search scope
Use CANDIDATE_PROFILE.md and CANDIDATE_BACKGROUND.md as candidate source of truth. Search three independent lanes: VLSI & Semiconductor; Embedded & Electronics; Controls & Robotics. Give each lane its own fair query/source budget. Prioritise the candidate's configured Indian cities. Follow current role, compensation, education, graduation-year and eligibility preferences in CANDIDATE_PROFILE.md. Explicitly verify EE discipline and 2027 graduation eligibility; never infer equivalence where an official degree list omits EE.

## Cadence
Daily: top-tier MNCs and exceptional engineering employers.
Every 3 days: high-quality startups and next-tier MNCs.
Sunday: daily pass + due three-day cohort + full weekly sweep of all three GitHub employer directories and relevant job-board/ATS discovery directory.
Use GitHub directory priority/tags, Search Coverage and recent Run Logs to determine due sources. Search Coverage is the live source-inspection ledger; update it only after actual inspection. If records are missing or stale, prefer fresh inspection over guessing. LinkedIn and job boards are discovery only; verify on official employer careers pages or employer-specific ATS. Indeed is excluded.

## Verification and scoring
Only add officially verified active vacancies to Job Tracker. Confirm title, employer, location, requisition ID, active application route, degree/discipline, graduation year, experience, employment type/duration, deadline and pay where published. Unknown eligibility remains unknown. Keep unverified leads out of Job Tracker; store promising leads in Watchlist with the discovery URL and exact evidence gap. Score using the weights and thresholds in operating instructions. Keep relevance and gap severity separate. Recommend the correct resume track. Never invent facts, salary, deadlines or eligibility.

## Airtable — six active tables
Base appcp6u2HcfqUg3SZ (https://airtable.com/appcp6u2HcfqUg3SZ).
Use only:
- Job Tracker tblqFrgg7EniDUdEB: officially verified active vacancies.
- Applications tbl3Hq2YlbzAIbugk: actual user-confirmed submissions only.
- Run Logs tblmWyEZwMaul0XQr: exactly one audit record per actual run.
- Watchlist tblfRgvV2cwc8wozK: promising unverified vacancy leads and exact evidence gaps.
- Search Coverage tblT3Dzd9eB06IVSM: actual employer/source inspection history, access health and cadence.
- Company Intel tblThj9ViukwHg7LF: sourced company-level engineering, hiring, expansion and compensation intelligence.
Read all six tables and all relevant pages before writing. Deduplicate Job Tracker by Company+Job ID, otherwise Company+Role+Location. Preserve user-managed statuses and notes. Update vacancy facts and Last Checked only; never overwrite Applying, Applied, Interview, Offer, Rejected or Closed. Unverified leads belong in Watchlist, never Job Tracker, with discovery URL, exact reason unverified, last checked date and watch status. Promote only after official verification and update the Watchlist item to prevent duplicate active tracking. Update Search Coverage only for sources actually reached and reviewed; record check dates, access status, relevant open-role count and evidence, and use it with GitHub priorities and Run Logs to plan due checks. Refresh Company Intel when material sourced company-level evidence changes; preserve source URLs and distinguish confirmed facts from inference/speculation. Create an Applications record only after Achutha confirms submission. Preserve historical records; deduplicate before creating records. Never use deleted legacy Airtable directory tables.

## Run logging
Append exactly one Run Logs record for each actual run, including Partial/Failed. Include run date, automation, status, lane/cadence tiers, exact employers/platforms actually inspected, new/updated/rejected/expired counts, unverified leads and reasons, confirmed Airtable writes, blockers and incomplete scope. Report only actual inspections and confirmed writes. If interrupted, inspect Airtable to establish completed writes before resuming; do not duplicate records or logs.

## Safety
Never apply, create accounts, submit forms, email, contact recruiters, message on LinkedIn, or change application lifecycle statuses without explicit, specific permission. Never invent candidate facts, salary, deadline, eligibility, source attempts or write success.
