# Phase 7: Parallel run evidence

Period: 2026-11-24 to 2026-12-01 (Pacific Time, PT). Snapshot taken 2026-12-01 15:51 PT (run 46773444002). Run data comes from the GitHub Actions run list for `refresh.yml` (63 runs; 60 production runs titled `refresh [state]`, plus 3 test runs titled `refresh [state-test]` on 2026-11-24 that are excluded here).

## 1. Summary

- 60 production runs between 2026-11-24 and 2026-12-01. All 60 concluded `success` and deployed.
- The Mac launchd trigger (actor PV996, `gh` on the iMac) produced 47 of the 60 runs. It fired at all nine weekday slots (06:45, 07:45, 08:45, 09:45, 10:45, 11:45, 12:45, 13:20, 15:50 PT) on every weekday from 11-26 to 12-01. On 11-25 it fired at eight of nine slots (07:45 did not fire). On 11-24 it fired only at 12:45, 13:20 and 15:50, because the Mac jobs were reinstalled that day.
- The GitHub `schedule` backup produced 10 runs. They fired late every day (see section 3), which confirms Amendment A: the Mac is the primary trigger and the GitHub schedule is only a backup.
- 3 runs were manual dispatches by the owner (wihogan): 11-24 11:05, 11-25 11:56 and 11-25 12:59 PT.
- No failure alerts were sent for production runs, because none failed.

## 2. Production runs per day (PT)

| Date (PT) | Runs | Mac trigger (PV996, `workflow_dispatch`) | GitHub `schedule` (wihogan) | Manual (wihogan, `workflow_dispatch`) | Conclusions |
|---|---|---|---|---|---|
| Tue 2026-11-24 | 6 | 3 (12:45, 13:20, 15:50) | 2 (20:56, 21:41) | 1 (11:05) | 6 success |
| Wed 2026-11-25 | 12 | 8 (06:45, 08:45, 09:45, 10:45, 11:45, 12:45, 13:20, 15:50) | 2 (20:12, 21:28) | 2 (11:56, 12:59) | 12 success |
| Thu 2026-11-26 (Thanksgiving) | 11 | 9 (06:45 to 15:50, all slots) | 2 (20:18, 21:21) | 0 | 11 success |
| Fri 2026-11-27 (early close) | 11 | 9 (all slots) | 2 (19:58, 20:57) | 0 | 11 success |
| Mon 2026-11-30 | 9 | 9 (all slots) | 0 | 0 | 9 success |
| Tue 2026-12-01 | 11 | 9 (all slots) | 2 (02:57, 04:12) | 0 | 11 success |
| Total | 60 | 47 | 10 | 3 | 60 success |

Notes on the table:

- Runs are assigned to the Pacific calendar day on which they started. The schedule runs at 20:56 and 21:41 on 11-24 are 04:56 and 05:41 UTC on 11-25.
- The 12-01 schedule runs at 02:57 and 04:12 PT are Monday 11-30's backup runs, delivered after midnight PT.
- No schedule runs occurred on 11-28 (Saturday) or 11-29 (Sunday) PT. The Mon-Fri crons for 11-27 PT evening landed on 11-28 UTC and are counted under 11-27.
- Mac slot count by day: 3 + 8 + 9 + 9 + 9 + 9 = 47.

By event and actor:

| Event | Actor | Runs |
|---|---|---|
| `workflow_dispatch` | PV996 (Mac) | 47 |
| `schedule` | wihogan (GitHub) | 10 |
| `workflow_dispatch` | wihogan (manual) | 3 |

## 3. Trigger behaviour

Mac primary trigger:

- Full weekday coverage from 11-26 onward (nine of nine slots each day: 11-26, 11-27, 11-30, 12-01).
- 11-25: eight of nine slots. The 07:45 PT run is absent from the run list; the other eight fired. (Cause not investigated.)
- 11-24: first Mac-triggered run at 12:45 PT, after the Mac jobs were reinstalled that day. Slots before 12:45 did not exist yet.
- Each Mac run fired within a few seconds of its slot (created_at 14:45:01 to 14:45:03 UTC for the 06:45 PT slot, and the same pattern for the others).

GitHub `schedule` backup:

- Intended time: about 14:17 and 15:47 PT (22:17 and 23:47 UTC).
- Actual time, 11-24 to 11-27: between 19:58 and 21:41 PT, roughly 5.5 to 6 hours late.
- Monday 11-30's two backups fired at 02:57 and 04:12 PT on 12-01, roughly 12 to 13 hours late.
- Because these runs arrive after the Mac runs have already refreshed the data, they do little (overlapping runs skip series that are already current). They are not reliable enough to act as the primary trigger.
- Conclusion: confirms Amendment A (Mac primary, GitHub schedule as backup only).

Special days:

- Thanksgiving, Thursday 11-26: all nine Mac slots and both backups ran and succeeded. The market calendar module treats the day as an NYSE holiday, so no intraday market fetches are expected. Nothing anomalous appears in the run list (all `success`, normal cadence). This document does not independently re-verify the per-series fetch decisions for that day.
- Friday 11-27 (early close): the nine Mac slots and both backups ran and succeeded; the early close is handled by the market calendar.

## 4. Production state at 2026-12-01 15:51 PT (run 46773444002)

- 42 series present. 1 failure: `yield_curve`.
- `yield_curve` has been failing since about 13:21 PT on 12-01 with HTTP 404. Last good fetch: 2026-11-30 13:27 PT (that fetch took about 5 minutes). Last observation: 2026-11-30. The series is carried forward and is within the 7-day healthcheck limit, so runs still succeed and deploy.
- Probe run (branch `probe-treasury`): every Treasury XML and CSV yield-curve endpoint returned 404 for every year tried (2010, 2024 to 2026, and monthly variants). Only the HTML TextView page returned 200. Conclusion: Treasury has retired the machine-readable feed.
- Proposed fix, pending owner approval: switch `yield_curve` to the FRED DGS* series (the same Treasury constant-maturity data, with a one-business-day FRED lag).

Release polling (checked on 12-01, month end):

- `cpi_yoy` and `nber_recession` were fetched at 02:59 PT on 12-01. The last observation is October 2026, so they keep polling daily for November (the CPI release is scheduled for 2026-12-10).
- `gdp_growth` is present with last observation Q3 (2026-07-01).
- The delinquency series have last observation Q2 (2026-04-01) and are polling daily for Q3.

Forward EPS:

- Value 419.64, source `override`, as_of 2026-11-20 (the FactSet 11-20 report).
- The FactSet automation fetched daily. The latest report is still EarningsInsight_112026A; no new report was published in Thanksgiving week.
- The FactSet cache shows `notified: {stale: True}`, so the owner should have received one Telegram info notice "FactSet report > 10 days old" around 12-01.
- `fwd_pe_history` now runs to 2026-12-01 (17.66).

Valuation series:

- Served by Shiller (primary) on every run. `shiller_health`: fail_days 0, source shiller. December first-of-month provisional points are present.
- multpl.com is still down; the fallback has not been used.

## 5. Acceptance criteria status (migration handoff section 11)

| Criterion | Status | Evidence |
|---|---|---|
| Unattended weekday refresh for 5 consecutive business days | Met | Business days 11-24, 11-25, 11-27, 11-30, 12-01 (11-26 was the Thanksgiving market holiday; runs fired and succeeded that day too). All runs succeeded; Mac trigger only. |
| Manual refresh works from a browser | Met earlier | Manual dispatches (for example 11-24 11:05, 11-25 11:56 and 12:59 PT) |
| 42 series present; data parity with baseline | Met earlier | `docs/test-report.md` |
| All dashboard features in the UAT list work | Pending | Owner UAT: `docs/uat-checklist.md` |
| A failed run does not replace the live page and notifies the owner | Met | Phase 5 gate test plus owner-confirmed Telegram message |
| No secret in repo, logs or zip | Met | Leak scan on each run |
| Repo does not grow by megabytes per run | See `docs/test-report.md` | |
| Evidence written to `docs/`; docs updated to the new process | Partial | Phase 8 still to do |

## 6. Open items from this period

- Treasury yield-curve feed retired; fix to FRED DGS* awaiting owner approval.
- multpl.com down since 2026-11-23; Shiller is serving the valuation series.
- Mac 07:45 PT slot on 11-25 did not fire; no recurrence in the following days.
