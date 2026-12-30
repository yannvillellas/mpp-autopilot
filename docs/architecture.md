# Architecture and behaviour

## Runtime flow

1. Once a day, fetch the Ligue 1 clubs and matches from MPP.
2. Read one page of the authenticated user's forecast history, merge every
   finished match into the season ledger, and keep matches still listed by the
   snapshot. Results are read-only: they never feed a forecast or a write.
3. Schedule four triggers per match: publication, T-60 minutes, T-5 minutes
   and T-1 minutes.
4. At each trigger, fetch every upcoming Ligue 1 event from The Odds API with
   one request. A fixture whose event has usable `h2h` and 2.5-goal `totals`
   odds is predicted from the market; otherwise the Football-Data Elo path
   answers, falling back to the last successful ratings when the fetch fails.
   The best exact score is then written when needed.

The last trigger is T-1 because it is the closest line to kickoff. A pass gets
60 seconds before the lock while its theoretical worst case takes about 100
seconds (odds request, Elo refresh, forecast read-back and PATCH), so it can
cross kickoff. This is now an expected outcome: the kickoff lock answers HTTP
403 with `matchForecastsNotAllowed`; the trigger is marked without a write and
the forecast written at T-5 stays in place. T-1 is acceptable only because
that lock is handled as an expected result. Any other 403 is not a lock: the
pass fails and the trigger stays pending, so a revoked token or a permission
error is never silently consumed.

## Prediction sources

The source chain is evaluated per fixture:

1. market odds from The Odds API;
2. live Elo ratings computed from Football-Data results;
3. the last successfully fetched Elo snapshot, read from disk without network.

The market answers when the API returned an event for that fixture with at
least one complete bookmaker (both `h2h` and the 2.5-goal `totals` line). A
missing event, a failed request or an unusable book never fails the pass: the
fixture falls back to Elo. A failed Elo fetch still uses the cache; when
neither source can answer, the trigger stays pending and the normal retry
policy applies. A missing market therefore never costs a bet.

Every trigger log carries the source and its provenance:

| Field             | Meaning                                                         |
| ----------------- | --------------------------------------------------------------- |
| `source`          | `market`, `elo` or `elo_cached`.                                |
| `observed_at`     | Market observation time, or the time of the Elo fetch/snapshot. |
| `elo_age_seconds` | Age of the cached Elo snapshot; `0` for fresh or market data.   |

Market `observed_at` is the oldest market-level `last_update` among the selected
bookmakers. The market is fetched during the pass; its freshness is carried by
`observed_at`, and `source=market` says nothing about the price age. Cached Elo
is explicit in `source=elo_cached`; a fresh Elo fetch is `source=elo`. For a
fresh Elo fetch, `observed_at` is the pass time; for the cache it is the time of
the fetch that produced the snapshot.

## Market odds

The source is [The Odds API v4](https://the-odds-api.com/liveapi/guides/v4/):
one `GET /v4/sports/soccer_france_ligue_one/odds` request per trigger pass
with `regions=eu`, `markets=h2h,totals` and `oddsFormat=decimal`. The response
contains every upcoming Ligue 1 event, so a pass never makes one request per
match. The key is read from `ODDS_API_KEY`; the service refuses to start
without it. It is never logged or persisted, and request errors are stripped of
their URL before they reach a log line. Each response also carries
`x-requests-remaining` and `x-requests-used`; the client logs at info, once per
request, whichever of the two headers is present.

For each event, complete books are used as follows:

- Pinnacle is preferred when it provides both `h2h` and the 2.5-goal `totals`
  line.
- Otherwise the median of the margin-normalised probabilities across all
  complete books is used. Books without totals, without a 2.5 line or without
  complete `h2h` are ignored.
- An event must match the fixture's canonical clubs and be within six hours of
  its MPP kickoff; otherwise the fixture falls back to Elo.

The bookmaker margin is removed by dividing each implied probability by the
sum of the three implied probabilities. The over probability uses the same
normalisation for two outcomes:

```text
p_home = (1 / home) / (1 / home + 1 / draw + 1 / away)
pOver2.5 = (1 / over) / (1 / over + 1 / under)
```

The over probability pins the expected-goal total, because the sum of two
independent Poisson variables is Poisson:

```text
P(total > 2.5) = 1 - exp(-total) * (1 + total + total^2 / 2)
total = lambda_home + lambda_away        (1D solve)
```

The home share is then solved from the independent-Poisson home-win
probability at that fixed total:

```text
P(home win) = sum over h > a of Poisson(h; total * share) * Poisson(a; total * (1 - share))
lambda_home = total * share
lambda_away = total * (1 - share)
```

The resulting lambdas feed the score model unchanged: they give the probability
matrix whose most probable score becomes the pick. The outcome itself is not
chosen from those probabilities but from the quotations, where the lowest one
wins, because the market is the only probability estimate worth trusting. The
Dixon-Coles adjustment is identical for market and Elo inputs.

## Elo ratings

When the market cannot answer, ratings are computed by the bot from the Ligue 1
results published by [Football-Data](https://www.football-data.co.uk), the
ratings source. The MPP quotations remain the scoring layer; they are not a
probability source. There is no third-party rating service: the rating is
deterministic and owned by this project. On 612 out-of-sample matches it
scored a 1X2 log-loss of 0.9909 against 0.9950 for ClubElo.

The update rule is ClubElo's published method:

```text
expected = 1 / (1 + 10^(-((R_home + HFA - R_away) / SCALE)))
K        = BASE_K x margin(d)
R_home  += K x (S - expected)
R_away  -= K x (S - expected)
```

with `S = 1` for a home win, `0.5` for a draw and `0` for an away win, and
`d` the absolute goal difference. The margin multiplier is `1` for one goal,
`1.5` for two, and `(11 + d) / 8` from three goals up.

Every parameter is a named constant in `src/elo.rs` with its origin:

| Constant    | Value                  | Origin                                                          |
| ----------- | ---------------------- | --------------------------------------------------------------- |
| `SCALE`     | 400                    | Fixed by the Elo system: 400 points give 10:1 odds.             |
| `START`     | 1500                   | Elo convention for a club with no history.                      |
| `HFA`       | 65                     | ClubElo's published home advantage; the literature gives 60-80. |
| `BASE_K`    | 20                     | ClubElo's published adaptation rate.                            |
| goal margin | 1, 1.5, `(11 + d) / 8` | ClubElo's published margin multipliers.                         |

`HFA` and `BASE_K` were checked on Ligue 1 rather than tuned:

- Every home advantage from 40 to 90 gives a 0.9908-0.9910 log-loss because
  the calibration layer absorbs the shift; it only changes the rating scale.
- `K=10` gives 0.9902 against 0.9909 for `K=20`, a paired difference of
  0.0007 with a standard error of 0.0028 (noise). `K=30` (1.0033) and `K=40`
  (1.0800) degrade badly.

A club with no history starts at `START`; a relegated club keeps its rating so
it is still there if it comes back.

The rating-to-goals conversion was fitted on 2020/21-2023/24 and evaluated on
2024/25-2025/26: 612 matches, log-loss 3.1090 -> 3.0371. Its `BASE_TOTAL`,
`TOTAL_SLOPE` and `SHARE_SCALE` constants live in `src/model.rs`, each carrying
the measurement that produced it. The tuning harness was removed because no
source serves the historical odds it needs.

### Backfill and incremental updates

The first successful fetch backfills the archive from 2020/21 (about 2100
matches). The ratings, the applied matches and the last downloaded season are
persisted in the state. Later passes download the current season (and any
season missed while the service was down), apply only results that are not
already applied, and keep the rest of the history untouched. A restart
therefore resumes instead of replaying the backfill.

Results are sorted by their real match date before the ratings move, because
postponed fixtures are not in chronological order in the CSV. Applied matches
are identified by season, date and clubs, so a re-run of a matchday or a
restart in the middle of an update does not double count.

The CSV is a third-party file with quirks handled by the parser:

- the first header may carry a UTF-8 BOM;
- columns moved between seasons, so they are located by name;
- dates are `dd/mm/yyyy` (or `dd/mm/yy` in newer files);
- postponed fixtures have empty scores and are skipped, never treated as 0-0.

The current season's file is published a day or two after the matchday. That
only delays the newest results; it never fails a pass. A missing current-season
file is tolerated during the one-time backfill, where the archived seasons
still produce ratings. Once a backfill exists, the same 404 fails the fetch and
the Elo cache answers with `source=elo_cached` and its real age.

## Elo cache

Every successful ratings fetch is persisted in the state file. When a fetch
fails, fixtures without market odds reuse the last snapshot instead of
failing:

- The snapshot is replaced after each successful fetch.
- Cached ratings are still used to compute and write predictions, and the
  trigger is marked as done.
- For Elo answers, every trigger log carries `elo_age_seconds`, in addition
  to `source` (`elo` or `elo_cached`) and `observed_at`. The fallback also
  logs the fetch error, `fetched_at` and the snapshot age.
- If the cached snapshot misses a club, that trigger stays pending so a later
  fetch can retry it; the other matches still run.
- Without a cached snapshot (first run), the Elo path fails the pass and the
  normal retry policy applies, while any fixture served by market odds is
  still written.

There is no maximum age: Elo moves only when matches are played, and the age
stays visible in the logs.

## Results and season score

The daily pass reads one page of
`GET /user-match-forecasts/championship/1/history` (three days) after the
snapshot. The route returns the final score, `period`, `matchStatus`, the
quotations and the user forecast with MPP's own `points` breakdown. The bot
caches the MPP user id in the state after the first `GET /user` call.

For every finished match with a forecast, the bot stores one row in
`season_matches`:

- the pick actually scored (MPP history wins over the local record);
- the final score and MPP status;
- the MPP points total and breakdown;
- the points recomputed from the stored quotation, base only: the rarity bonus
  is not modelled;
- the source and the daily-snapshot quotation used by the model, when the
  local forecast is still available;
- the modal score.

The local `MatchState.forecast` is written on a successful PATCH, and also when
a read-back confirms the model pick but no record exists yet. The modal score
and its probability are persisted with it.

The season ledger is independent of the daily snapshot: `purge_missing` removes
only matches absent from the snapshot, while `season_matches` survives. A
finished match that is still listed keeps its write record instead of being
recreated blank.

MPP's `points.total` is authoritative. The bot recomputes the base from the
stored quotation and the result and compares it with MPP's `base`; any
difference is logged as a scoring mismatch, which means the stored quotation is
not the one MPP scored with. `extra` and `bonus` are MPP additions the model
does not price: the rarity bonus depends on the share of winners who picked the
exact score, unknown before kickoff, so it is recorded for analysis only.

`mpp-autopilot score` loads the state without applying the current mode (so a
read-only report never resets triggers), refreshes up to
`MAX_REPORT_HISTORY_PAGES` pages (30 days) of history, and prints one line per
match with the recorded modal score plus the season total. Matches without a
result are printed with their MPP status instead of being silently omitted.

## Idempotence

In write mode, every trigger reads the `general` forecast back from MPP
before writing:

- If MPP already holds the model pick, the trigger is marked as done without
  a write.
- If the remote forecast differs, the bot writes the model pick. A manual
  edit in the app is therefore corrected at the next trigger.
- If the read fails, the bot writes anyway. A wrong or missing score is worse
  than a redundant write.
- A match with a result in the season ledger is finished: pending triggers are
  closed without a write, even if the snapshot or kickoff looks inconsistent.
- Dry-run never reads the forecast and never writes.

The local state is the scheduler memory, an audit trail, and the season ledger.
It is not the source of truth for idempotence.

## Persisted state

State is written atomically to `STATE_PATH` with a temporary file and rename.

```json
{
  "mode": "write",
  "user_id": "user_...",
  "matches": {
    "mpp_championship_match_2640624": {
      "kickoff": "2026-10-23T18:45:00+00:00",
      "triggers": {
        "publish": "2026-10-19T05:00:00+00:00",
        "t60": "2026-10-23T17:45:00+00:00",
        "t5": "2026-10-23T18:40:00+00:00",
        "t1": "2026-10-23T18:44:00+00:00"
      },
      "last_written_score": "1-1",
      "last_written_at": "2026-10-19T05:00:01+00:00",
      "forecast": {
        "pick": { "home": 1, "away": 1 },
        "odds": { "home": 81.0, "draw": 117.0, "away": 112.0 },
        "source": "market",
        "observed_at": "2026-10-19T04:55:00+00:00",
        "lambdas": { "home": 1.4178, "away": 1.3481 },
        "modal": { "home": 1, "away": 2 },
        "modal_probability": 0.09
      },
      "result_status": "decided"
    }
  },
  "season_matches": {
    "mpp_championship_match_2640624": {
      "match_id": "mpp_championship_match_2640624",
      "kickoff": "2026-10-23T18:45:00+00:00",
      "season": 2026,
      "home": "Paris SG",
      "away": "OL",
      "pick": { "home": 2, "away": 0 },
      "result": { "home": 2, "away": 0 },
      "points": { "base": 48, "exact": 78, "extra": 30, "total": 78 },
      "computed_points": 48.0,
      "source": "market",
      "odds": { "home": 48.0, "draw": 155.0, "away": 30.0 },
      "modal": { "home": 2, "away": 1 },
      "status": "decided",
      "observed_at": "2026-10-30T06:00:00+00:00"
    }
  },
  "elo": {
    "fetched_at": "2026-10-19T05:00:00+00:00",
    "ratings": {
      "marseille": 1670.9520303480226,
      "psg": 1684.0983240112262
    },
    "applied": ["2026|2026-10-17|psg|marseille"],
    "backfilled_through": 2026
  }
}
```

`last_written_score` and `last_written_at` are an audit trail. Legacy keys
`score` and `written_at` are still read. `forecast` keeps the pick, the MPP
quotations used by the model, the source, the lambdas and the modal score;
`result_status` is the last MPP status seen for the match. `season_matches` is
the season ledger and is independent of the snapshot: `purge_missing` removes
only matches that the snapshot no longer lists, so a finished match still
listed keeps its write record instead of being recreated blank. `user_id` is
cached after the first `GET /user`. Old state files load because every new field
defaults; `season_matches`, `user_id` and `elo` are omitted while empty.
Changing the write mode resets triggers but keeps the audit trail and the
season ledger.
