# Operations

## State and backup

Everything the bot knows lives in `STATE_PATH`: the schedule of past triggers,
the season ledger with results and MPP points, and the last Elo snapshot.
Docker keeps it in the named volume `mpp-autopilot-state`, mounted at `/data`.

Back it up by copying the file, or with:

```bash
docker run --rm -v mpp-autopilot-state:/data -v "$PWD":/backup \
  alpine tar czf /backup/mpp-state.tar.gz -C /data .
```

A missing state file is not an error. The bot starts fresh, rebuilds the season
ledger from the MPP history, and backfills the Elo ratings from 2020/21 once, on
the first pass that reaches the Elo path.

## The Odds API quota

One trigger pass costs 2 credits, one per market per region, since the request
asks for `markets=h2h,totals` in `regions=eu`. A pass is shared by every fixture
whose trigger is due, so credits follow kickoff times rather than matches. One
pass publishes the whole round, then each kickoff hour costs three more (T-60,
T-5, T-1). A month of Ligue 1 stays under 150 credits, inside the free 500, and
a daily pass with no due trigger makes no odds request at all. Each call logs the
remaining quota from the `x-requests-remaining` header.

The free tier serves most bookmakers, so Pinnacle is not guaranteed. Without it
the model uses the median of the complete books, which is a normal path, but the
picks are not the Pinnacle-priced ones.

## Updates

```bash
git pull
docker compose up -d --build
```

The state format is backward compatible, because new fields default when
absent, so an upgrade over an existing `state.json` keeps the ledger.

## Troubleshooting

**`MPP_TOKEN is expired`** copy a fresh token from the browser and restart.
Docker reads `.env` when the container starts, so run `docker compose up -d`
after editing it. Until then the container exits on start and Docker retries it
with its own backoff, so the log repeats the same error once a minute.

**`MPP_TOKEN is required` or `ODDS_API_KEY is required`** `.env` is missing or
the variable is blank. When `.env` does not exist at all, `docker compose` fails
earlier with `env file ... not found`.

**`MPP authentication failed (401)`** the token was revoked or renewed by the
app. Copy a new one.

**A T-1 trigger logs `403 matchForecastsNotAllowed`** expected. MPP locks the
forecast at kickoff and a pass can cross it, so the score written at T-5 stays in
place. Any other 403 fails the pass and leaves the trigger pending, which keeps a
permission problem visible.

**`source=elo_cached` in the logs** the Football-Data download failed and the
last snapshot was reused, with its age in the log. This is normal at the start of
a season, when the current-season CSV is not published yet.

**Nothing is submitted** `WRITE` is still `false`. The `configuration loaded`
line at startup shows `write=false`.

**`configuration OK: 0 state matches`** normal before the first daily pass.
