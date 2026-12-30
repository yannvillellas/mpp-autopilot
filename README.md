# MPP Autopilot

[![ci](https://github.com/yannvillellas/mpp-autopilot/actions/workflows/ci.yml/badge.svg)](https://github.com/yannvillellas/mpp-autopilot/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Predicts Ligue 1 exact scores for [Mon Petit Prono](https://mpp.football) and
submits them to the `general` contest. Market odds from
[The Odds API](https://the-odds-api.com) become expected goals and a score
matrix, where the outcome with the lowest quotation wins and its most probable
exact score is the pick. When no usable odds exist, the same model runs on Elo
ratings built from [Football-Data](https://www.football-data.co.uk) Ligue 1
results.

## Install

```bash
git clone https://github.com/yannvillellas/mpp-autopilot.git
cd mpp-autopilot
cp .env.example .env   # fill MPP_TOKEN and ODDS_API_KEY
docker compose up -d --build
docker compose logs -f
```

The image is distroless, so there is no shell inside the container. Read the
logs with `docker compose logs` and run a command with
`docker compose run --rm mpp-autopilot <command>`. Without Docker, Rust 1.85 or
newer builds it from source. `cargo run` starts the service, `cargo run -- once`
runs a single pass and `cargo run -- list` prints the fixtures.

## Credentials

`MPP_TOKEN` is the Auth0 token the MPP web app sends. Sign in at mpp.football,
open the developer tools, reload, and copy the `authorization` header of any
request to `api.mpp.football`, without `Bearer`.

That token expires. The bot reads its `exp`, logs the date at startup, warns
three days ahead, and refuses to start once it has passed, so a dead token stops
the service instead of looking like a quiet run. Copy a new one and restart.

`ODDS_API_KEY` comes from the [The Odds API](https://the-odds-api.com)
dashboard, and the free tier is enough for a season.

## Configuration

| Variable       | Default        | Description                                  |
| -------------- | -------------- | -------------------------------------------- |
| `MPP_TOKEN`    | none           | Auth0 token for the MPP app API.             |
| `ODDS_API_KEY` | none           | The Odds API key for Ligue 1 odds.           |
| `WRITE`        | `false`        | Set to `true` to submit predictions.         |
| `DAILY_HOUR`   | `7`            | Hour of the daily MPP fetch (Europe/Paris).  |
| `STATE_PATH`   | `./state.json` | State file (Docker uses `/data/state.json`). |
| `LOG_LEVEL`    | `INFO`         | `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`.   |

`ODDS_API_KEY` is required for the service, `once` and `check`. `list` and
`score` only need `MPP_TOKEN`, and writing is opt-in.

## Commands

| Command               | Description                                        |
| --------------------- | -------------------------------------------------- |
| `mpp-autopilot`       | Run continuously.                                  |
| `mpp-autopilot once`  | One daily fetch, results refresh and due triggers. |
| `mpp-autopilot list`  | Print the Ligue 1 fixtures and quotations.         |
| `mpp-autopilot check` | Validate the configuration and exit.               |
| `mpp-autopilot score` | Print the season score and refresh results.        |

`once` shares the state file with a running service, so stop it first. `score`
only reads the ledger and can run alongside.

## Results

The daily pass keeps a season ledger next to the forecasts, with the pick, the
final score, the MPP points, the quotation, the source and the most probable
score. `score` prints one line per match plus the season total.

## Documentation

- [Operations](docs/operations.md) covers the state file and its backup, the
  Odds API quota, updates and troubleshooting.
- [MPP API reference](docs/mpp-api.md)
- [Architecture and behaviour](docs/architecture.md)

## Development

```bash
cargo fmt
cargo clippy --all-targets -- -D warnings
cargo test
cargo doc --no-deps
```

`AGENTS.md` holds the code conventions.

## Disclaimer

Automated submissions may violate MPP's terms of service. Use at your own risk.

## License

MIT, see [LICENSE](LICENSE).
