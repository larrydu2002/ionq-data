# ionq-data

Daily first-hand market snapshots for the IonQ buy plan. **Data only** — the
generator (`market_data_daily_v1.py`) lives in `~/projects/ionq_data` and is
kept out of this repo on purpose.

- `snapshots/market_snapshot_YYYY-MM-DD_v1.json` — one file per US trading day
- `latest.json` — a copy of the most recent snapshot, for a stable URL

Written by `run_daily.sh` at 08:15 Australia/Sydney, Tuesday–Saturday, after
each US trading day. Every field carries `value`, `as_of`, `source` and
`grade`; a field that could not be fetched first-hand is `null` with an
`error`, never a substituted or stale value.

No credentials are stored here. See `.gitignore`.

## Invalid snapshots — `snapshots/_invalid/`

Two files were written by runs that reached **no data source at all** (this
machine's DNS was down), and are kept here rather than deleted, as a record:

| file | what actually happened |
|---|---|
| `market_snapshot_2026-12-05_v1.json` | the 12/05 08:40 run covering the 12/04 US session; every yfinance and FRED call failed (`DNSError`), so the file is all-`null`. The push failed too, so this one never reached a reader. |
| `market_snapshot_2026-12-08_v1.json` | the 12/08 08:16-08:37 run covering the 12/07 US session; same all-`null` result, but the network came back before `git push`, so it **was** published and overwrote a good `latest.json`. |

Both carry a date that is **not** the US trading day they claim: with no price
data the generator used to fall back to the *run* date, which is why one is
named for a Saturday and the other for the day it ran. They are not snapshots of
those dates and must not be read as such.

Fixed on 2026-12-08: `snapshot_date` is now taken only from the data (the newest
price `as_of`). A run that gets no price data writes `snapshot_date: null` into a
`market_snapshot_pending_<run date>.json` file that is **never published**, so
`latest.json` keeps the last good snapshot. The retry window
(`run_window.sh`, every 10 minutes until 10:00 Sydney) also refuses to publish an
incomplete snapshot while the window is still open. See
`state/last_run.json` for what each attempt did.

## Credit-spread history

- `credit_history.csv` — daily, `date` + `BAMLH0A3HYC, BAMLH0A2HYB, BAMLH0A1HYBB,
  BAMLH0A0HYM2, BAMLC0A4CBBB, BAMLC0A0CM, DGS10` (CCC → B → BB → HY total → BBB
  → IG, then the 10-year yield), then `BAMLH0A0HYM2EY, BAMLC0A0CMEY` — see
  *Effective yields* below.
- `credit_history_longrun.csv` — `date` + `BAA10Y, AAA10Y`.
- `credit_episodes.json` — per-episode peak / value at window start / max
  5-observation widening / trading days to peak, plus `current` with each
  series' latest 5-observation change and its percentile against the trailing
  year.

Source: FRED API (`api.stlouisfed.org/fred/series/observations`), fetched
first-hand on every run. Gaps are written as `null` with a reason and are never
filled from another vendor or from memory.

**Known limit, measured 2026-11-22:** FRED serves the six ICE BofA OAS series
only for a rolling ~3-year window (earliest available `2023-11-21`), and ALFRED
holds no vintages for them at all — a vintage request returns *"The series does
not exist in ALFRED"*. Pre-2023 ICE history is therefore **not obtainable** from
FRED/ALFRED. Only the 2025 episode has ICE data; every earlier episode falls
back to `BAA10Y`/`AAA10Y`, which are Moody's **yield spreads, not
option-adjusted spreads**, and so are kept in separate columns and never merged
into an ICE column.

Because FRED's ICE window rolls forward (~1 trading day lost per day), each run
merges fresh observations with what is already committed here, so first-hand
rows once captured are retained. Fresh FRED values win on overlapping dates.

### Effective yields — `BAMLH0A0HYM2EY`, `BAMLC0A0CMEY`

Added 2026-12-12. Two further columns in `credit_history.csv`: the ICE BofA US
High Yield and US Corporate index **effective yields**, in percent, and one
field each in the daily snapshot (`hy_eff_yield`, `ig_eff_yield`, carrying
`value` / `as_of` / `source` / `grade` like every other field).

**They are not spreads.** An effective yield is an absolute level and contains
the risk-free rate; an OAS is the option-adjusted spread over Treasuries. So a
yield is never compared with, ranked against, or used to fill a gap in an OAS
column — the same rule that keeps Moody's `BAA10Y` out of the ICE columns. They
are recorded only: no red light, no yellow light, no batch trigger and no part
of the publish decision reads them.

FRED serves them on the same rolling ~3-year window as the OAS series (earliest
`2023-12-12`, measured 2026-12-12), and the same merge rule applies. Dates older
than that window — including the pre-2023 rows seeded from Lei's manual FRED
downloads, and every `DGS10`-only row back to 1962 — carry **empty** effective-
yield cells. Empty means FRED does not serve it; it is never back-filled.

`credit_episodes.json` carries their latest reading under `current`. The
per-episode statistics (peak, value at window start, max 5-observation
widening) stay spread-only: that vocabulary describes widening, so it is not
applied to a yield level.

### `current.BAMLH0A0HYM2` — this round's peak and how much has been retraced

Added 2026-12-12, for reading a rebound. Two derived values, HY OAS only:

- `peak_since_2026_10_06` — the highest value and its date from 2026-10-06
  (inclusive), with the 10/6 value itself and the widening from it in points.
- `retracement_from_peak.ratio` — `(peak − latest) ÷ (peak − value on 10/6)`.
  `0` when the latest value *is* the peak (nothing given back). `null` with a
  reason when nothing since 10/6 ever exceeded the 10/6 value, so the
  denominator would be zero or negative — it is never divided by zero.
  `exceeded_prior_peak` records separately whether the latest value has matched
  or passed that peak, because a rebound needs both readings: how much came
  back, and whether a new high was set.

## 10-year Treasury — the `treasury` block and the 10Y yellow light

From the snapshots of 2026-12-10 onwards.

`treasury` carries the **US Treasury Daily Par Yield Curve**, read first-hand
from Treasury's own monthly XML feed (no key; public-domain US government data,
and `robots.txt` is `Allow: /`):

```json
"treasury": {
  "source": "US Treasury Daily Par Yield Curve",
  "as_of": "2026-12-09", "y5": 4.78, "y10": 4.92, "y30": 5.31,
  "covers_snapshot_date": true, "grade": "一手", "error": null
}
```

- `as_of` is **the date of the data**, never the run date.
- `covers_snapshot_date` says whether the curve already includes this snapshot's
  session.

**Why it exists.** FRED's `DGS10` is the same series — measured 2026-12-01..07,
Treasury's and FRED's 5Y/10Y/30Y agree to the last digit — but FRED publishes it
a full business day later. Measured on 2026-12-10 by sampling every 10 minutes:
Treasury published the session's own curve at **16:00 New York**, while FRED's
newest observation was still the previous session's. On 2026-12-09 that mattered:
Treasury had 10Y = **4.92**, FRED still showed **5.01**, and the yellow light's
threshold is 5.0%.

**Which value the 10Y yellow light uses** (`yellow_lights.dgs10`):

1. `treasury.covers_snapshot_date == true` → Treasury's `y10`;
2. otherwise → FRED `DGS10`, rebuilt from that field's own value and `as_of`.

The **threshold and the rule are unchanged** (`10 年期美债 ≥ 5.0%`); only which
copy of the same series supplies the number moves. Every entry records which was
used:

```json
"value_source": "treasury" | "fred",
"treasury_as_of": "2026-12-09", "fred_as_of": "2026-12-08"
```

When Treasury has not yet published this session, `missing_optional` gains
`treasury_y10_not_published`. That is an **observation item**: it never blocks
publication and never makes a snapshot "incomplete".

`fields.dgs5 / dgs10 / dgs30` keep carrying FRED's values unchanged, so the FRED
series stays visible beside Treasury's rather than being replaced.

`ref.tnx` is yfinance's `^TNX`, kept **purely for reference** — it is in percent
(5.00 = 5.00%), it is CBOE's on-the-run index rather than the par curve, it ran
−0.6 to +1.2 bp away from Treasury over 2026-12-01..08, and on 12-02/12-03 it
returned identical closes while Treasury moved 1 bp. It takes part in no light
and no trigger.

## A-shares — `ashare_history.csv` and the derived `ashare` block

From the snapshots of 2026-12-10 onwards. Four codes, all from yfinance:
`688027` (国盾量子), `688256` (寒武纪), `000688` (科创50), `399006` (创业板指).

**Prices live in `ashare_history.csv`** — `date` plus one close per code — and
nowhere else. The two stocks were backfilled from 2026-11-20; the two **index**
codes start accumulating from 2026-12-10, because yfinance returns a single row
for `000688.SS` and `399006.SZ` (measured on both a laptop and a GitHub runner),
so there is no history to backfill and no previous close to read.

**The `ashare` block stores no prices.** It carries only what is derived:

- `index_pct_change` for 000688 and 399006, computed against **our own previous
  row** in `ashare_history.csv`. Null on the first day, by construction.
- `ratios.gd_over_hwj` (688027 ÷ 688256, A-share closes) and
  `ratios.ionq_over_nvda` (US closes), each with `consecutive_up_days`: how many
  rows in a row the ratio rose, counting back from the latest. A gap in either
  input makes it **null** — never skipped, never filled in. Each market counts
  its own trading days; the two are not aligned to each other.
- `ratios.both_up_3d`: both counts ≥ 3. Null if either count is null.
- `decoupling_flag`: `gd_up` (国盾 up), `star50_down` (科创50 down),
  `ionq_beats_ndx` (IonQ's % change above the Nasdaq-100's), and `all_true`,
  which is **null if any input is missing**. `ref_cyb_down` (创业板指) is kept
  for reference and deliberately does **not** feed `all_true`.

Failures are observation-only: they land in `missing_optional`
(`ashare_<code>_failed`, `ashare_history_not_written`) and never make a snapshot
incomplete or hold up publication.

**Why not AKShare / Eastmoney**, which would also give turnover and turnover
rate: measured 2026-12-09, from a GitHub runner the first Eastmoney call
succeeded and the second, eight seconds later, was rate-limited
(`Push2RateLimitError`), and the index endpoint refused from both a residential
and a datacentre IP. Separately, Eastmoney's own terms (法律声明 §10) forbid
redistributing its 行情信息, and these snapshots are published here. So turnover
and turnover rate are not collected at all.

`global_indices` keeps its existing entries unchanged, including the 创业板指
**ETF proxy** (159915.SZ); `000688.SS` was added there as a real index
(`spot_only: true`, so its window statistics are null). For A-share index
levels, read `ashare_history.csv` and the `ashare` block, not the ETF proxy.

## Stored state

- `state/ndx_reference_peak.json` — the Nasdaq-100 **reference closing high**
  that B-list item 6 anchors to: `peak_date`, `peak_close`, `source`, `set_at`,
  `set_as_of_data_date` and a `history` array of every peak it has replaced.

Before 2026-11-23 that anchor was recomputed on every run as the maximum of a
rolling 260-row ^NDX window, which meant the anchor silently depended on when
the script happened to run: once the window's start date rolled past the real
peak, the window's own first row became the "peak". Lei ruled on 2026-11-23
that it must be stored state instead.

It moves only when ^NDX closes **strictly above** `peak_close`; the old entry is
appended to `history` and item 6's state clears by construction, because only
breadth readings dated after the anchor count. Every run cross-checks the
stored close against first-hand yfinance data. If the file is missing or
corrupt, if the fetched window does not reach `peak_date`, or if the stored
close disagrees with the data by more than 0.1%, item 6 is written as
`triggered: null` with an `error` and listed in `missing`. **The script never
re-creates or repairs this file** — doing so would reset item 6 without anyone
noticing. Initialise it by hand and re-run.

## Labour market — jobless claims and the unemployment rate

- `labor_history.csv` — `date,icsa,ic4wsa,ccsa,unrate` from 2000-01-01, one row
  per date any of the four series publishes. ICSA, IC4WSA and CCSA are weekly;
  **UNRATE is monthly and is left BLANK on the weekly dates it does not cover.**
  It is never forward-filled: a carried-forward rate would be an observation
  nobody published.
- `fields.labor` in each snapshot and in `latest.json` carries the four series
  with `as_of`, the previous and year-earlier readings, CCSA's `yoy_pct`,
  UNRATE's `low_12m` and `sahm_style_gap_pp`, and four flags.

**Source.** FRED series ICSA, IC4WSA, CCSA and UNRATE, fetched first-hand on
every run with the same key handling as the credit spreads. A failure writes
`null` plus an `error`; no value is carried over or taken from another source.

**Observation only** (`in_force: false`). Added 2026-11-26. These never trigger
a buy and never count as a red or yellow light — the snapshot validator asserts
that none of `labor`, `icsa`, `ic4wsa`, `ccsa`, `unrate`, `sahm` or `claims`
appears anywhere in the lights or the triggers. A gap here goes to
`missing_optional`, never to `missing`, which is reserved for the core fields
the plan depends on (prices, HY OAS, VIX, ^NDX).

**Two things to read carefully.**

A flag whose input is unavailable is `null`, not `false`. Reporting "not
triggered" on data we do not have would be a wrong-but-plausible reading, so
the block distinguishes "we checked and it is below the line" from "we do not
know".

`sahm_style_gap_pp` is the current 3-month average of UNRATE minus the lowest
3-month average among the twelve windows ending in the previous twelve months.
It is a reading in the *shape* of the Sahm rule, not an official recession
call. Its windows are built on calendar-month continuity, not on list
positions, because UNRATE genuinely has holes — 2025-10 is absent from FRED —
and a positional window would average three observations spanning four calendar
months and label it a 3-month average. When fewer than twelve complete windows
exist the field is `null` rather than a minimum taken over the windows that do
exist: a skipped window might have been the lowest one, and leaving it out can
only make the gap look smaller, which is the dangerous direction for a
deterioration reading. As of 2026-11-25 it is `null` for exactly that reason.

`value_1y_ago` on the weekly series is the observation 52 rows back, published
alongside its own date; if the step is not 357–371 days the field is `null`
with a reason rather than a change measured over the wrong interval.

## FINRA margin debt — observation item F

- `finra_margin_history.csv` — monthly, `month` (YYYY-MM), `debit_mn`,
  `free_credit_cash_mn`, `free_credit_margin_mn`, in $ millions, every month the
  source provides (currently 1997-01 onward).
- `finra_raw/margin-statistics_YYYY-MM-DD.xlsx` — a dated copy of exactly what
  FINRA served on that snapshot date, kept so any number here can be audited
  back to the file it came from.
- `fields.finra_margin` in each snapshot and in `latest.json` carries
  `latest_month`, `debit_mn`, `mom_pct`, `yoy_pct`, `peak_month`,
  `peak_debit_mn`, `from_peak_pct`, `net_credit_mn` (plus its `_mom_mn`,
  `_yoy_mn`, `_min_mn`, `_min_month` and `_rule`), the two flags
  `flag_mom_drop_gt_10` / `flag_yoy_negative`, and
  `new_month_since_last_snapshot`.

**Net credit balance.** `net_credit_mn = free_credit_cash_mn +
free_credit_margin_mn − debit_mn`, in $ millions, so a **negative** number is
net leverage. Lei replaced `debit_to_cash_ratio` with it on 2026-11-23 because
this is the standard published measure. Any month missing a component is `null`
rather than a partial sum, and FINRA only reports `free_credit_margin_mn` from
2010-02, so 1997-01 … 2010-01 carry no net credit at all. Its month-on-month
and year-on-year figures are absolute changes in $ millions, not percentages:
the series is signed and currently far below zero, which makes a percentage
change meaningless. That choice is the script's (`脚本口径`) and is flagged for
Lei to confirm.

**Source.** FINRA's own margin statistics page and the workbook linked on it:
<https://www.finra.org/rules-guidance/key-topics/margin-accounts/margin-statistics>.
FINRA states it does not distribute this data outside that page and offers no
feed, so nothing else is consulted — no news site, no YCharts, no aggregator.
If both the workbook and the page table fail, the block is written as `null`
with an `error`; a value is never estimated or carried over.

**Publication timing.** FINRA publishes the previous month around the third week
of the following month, so `latest_month` normally trails the current month by
one to two months. That lag is expected, not staleness.

**It is an observation item only** (`in_force: false`, note
`观察项 F，只记录，不触发`). It feeds no light, no batch and no trigger, and the
snapshot validator asserts that it has not leaked into any of them.
