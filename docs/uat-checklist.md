# Owner UAT checklist

Time needed: about 10 to 15 minutes. Tick each box as you go. Write down anything odd next to the item.

Dashboard: https://wihogan.github.io/PEC/

## 1. Access

- [ ] The page opens on your desktop browser.
- [ ] The page opens on your phone.
- [ ] The timestamp next to the title "Preston Economic Console" shows today's date and a Pacific Time (PT) time.

## 2. Sections and KPI tiles

- [ ] All five sections show on the left rail and render: 1 Equities, 2 Rates, 3 FX & Commodities, 4 Fundamentals, 5 Valuation.
- [ ] The KPI tiles (S&P 500, Dow, Nasdaq and the other tiles) show numbers, not dashes.
- [ ] Range tabs work: click 6M, 12M, 18M, 3Y, 5Y, 10Y on a chart (for example Equities) and the chart changes its time span.
- [ ] Series toggles work: in Equities, click the S&P, Dow, R2K, EFA and EEM chips and the lines appear and disappear. Try the EUR, JPY, CAD and BTC chips in FX & Crypto too.
- [ ] Yield-curve scrubber (Rates section, "Yield Curve" panel): drag the slider and the curve changes with the date shown next to it. The curve currently ends at 2026-11-30 because of the Treasury feed problem (see Known open items). That is expected until the fix is approved.
- [ ] Recession bands: grey bands show on the long-range charts (for example Equities at 10Y) and line up with the NBER recession periods.

## 3. Valuation (section 5)

- [ ] The "CAPE & Trailing P/E" chart shows monthly history running through December 2026, and the Shiller CAPE and Trailing P/E tiles are populated.
- [ ] The "DDM Fair Value" panel shows the S&P 500 spot, the DDM fair value and the premium versus fair value, plus the S&P 500 versus fair value chart.
- [ ] There is no ERP slider. It was removed, so you should not see one.
- [ ] Forward EPS is 419.64 as of 2026-11-20 (FactSet 11-20 report). This is stored in the data rather than shown as a tile, so confirm it in https://wihogan.github.io/PEC/health.json or ask for a check if you want it verified.

## 4. Spot checks against an independent source

Compare these with Yahoo Finance, FRED or another source you trust. Small differences are expected for the reasons below.

- [ ] S&P 500 closing value matches the independent source (tolerance: tiny differences intraday, since prices refresh roughly hourly).
- [ ] 10-year Treasury yield is within a few basis points. Note: FRED rates lag one business day, so compare with the previous business day's value.
- [ ] Fed funds rate matches. Same one-business-day FRED lag applies.

## 5. Refresh and alerts

- [ ] Trigger a refresh from the GitHub app: open wihogan/PEC, Actions, refresh, Run workflow (leave the defaults), Run. After about 3 to 5 minutes, reload the dashboard and confirm the timestamp changed.
- [ ] You confirm you received Telegram alerts earlier during testing (the failed-run message from the failure test).
- [ ] Optional: try the EPS update. In Run workflow, fill `eps_value` and `eps_date` together (a number between 200 and 600, and a date in YYYY-MM-DD form that is not in the future). Only do this if you actually want to enter a new value; a newer manual entry overrides FactSet until a later FactSet report arrives.

## 6. Intraday behaviour

- [ ] During market hours (6:30 AM to 1:00 PM PT), the equity prices update roughly hourly, at about :45 past the hour (the Mac trigger fires at 6:45, 7:45, ... 12:45 PT). Reload the page after :45 and see the timestamp advance.

## Sign-off

- [ ] I have completed this checklist and accept the dashboard as the replacement for the laptop process.

Name: ______________________  Date: ______________  Notes: ____________________________________________

## Known open items

- Treasury retired its machine-readable yield-curve feed (all XML and CSV endpoints return 404). The yield curve currently ends 2026-11-30 and is carried forward. The proposed fix (switch to FRED DGS* series, with a one-day lag) is waiting for your approval.
- multpl.com has been down since 2026-11-23. The Shiller dataset is serving the valuation series, so there is no visible effect.
- The cron-job.org handoff has not started.
- Follow-ups N1, m3 and R1 remain open (see `docs/plan.md`).
- The terms of use of shillerdata.com have not been verified.
