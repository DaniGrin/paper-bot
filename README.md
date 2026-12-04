# paper-bot
DOGE 4h step-trail paper-trading bot, runs free on GitHub Actions.

## Fix log

**2026-11-27: closed bars only, and all of them.** The live loop only handled the **latest** closed 4h bar. GitHub runs the hourly schedule just a few times a day, so about 23% of bars were skipped (44% in November): no stop check and no entry signal on them. It now processes every closed bar since the last run.

Trading rules are unchanged. Results recorded **before** this date were produced with the defect and have not been rewritten; treat 2026-11-27 as the start of the clean data.
**2026-12-04: a stop never fills better than the bar's open.** When a bar opened beyond the stop (mostly after the step-trail ratcheted above the current price) the exit was booked at the stop price, which no order could have achieved. Over three years and 32 coins this touched 2% of exits, booked 2.5R better each, and lowered the measured edge from +0.175R to +0.113R per trade. It is still positive (t = 3.9). The live accounts since 31 July: +11.0% booked, +9.6% achievable.

Trading rules are unchanged. Accounts were not reset and history was not rewritten: results recorded **before** 2026-12-04 carry this assumption, so judge the strategy on what follows.
