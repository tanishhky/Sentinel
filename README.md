<p align="center">
  <img src=".github/readme/banner.svg" width="100%" alt="Sentinel. One read-only terminal for PinSight and DriftEdge: option chains, flagged flow, the paper-trader race and live logs. It does not trade and produces no signals.">
</p>

<p align="center">
  <img src="https://img.shields.io/static/v1?label=backend&message=FastAPI&color=2A2140&labelColor=0B0A11&style=flat-square" alt="FastAPI">
  <img src="https://img.shields.io/static/v1?label=frontend&message=vanilla%20JS%20%2B%20Chart.js&color=2A2140&labelColor=0B0A11&style=flat-square" alt="Vanilla JS and Chart.js">
  <img src="https://img.shields.io/static/v1?label=mode&message=read%20only&color=2A2140&labelColor=0B0A11&style=flat-square" alt="Read only">
  <img src="https://img.shields.io/static/v1?label=install&message=PWA&color=2A2140&labelColor=0B0A11&style=flat-square" alt="Installable as a PWA">
</p>

<p align="center">
  <a href="https://www.tanishkyadav.me/projects/pinsight">PinSight</a> ·
  <a href="https://www.tanishkyadav.me/projects/driftedge">DriftEdge</a> ·
  <a href="./ARCHITECTURE.md">Architecture</a> ·
  <a href="./CONTRACT-SPEC.md">Contract spec</a>
</p>

Sentinel is a thin viewing layer over the data that [PinSight](https://github.com/tanishhky/PinSight) (0DTE options) and [DriftEdge](https://github.com/tanishhky/DriftEdge) (prediction markets) accumulate. It reads their Parquet stores and JSONL log streams and shows everything in one amber-on-black terminal.

**Sentinel does not trade. Sentinel does not produce signals. Sentinel only shows.**

## How it works

<p align="center"><img src=".github/readme/pipeline.svg" width="100%" alt="Architecture: PinSight and DriftEdge write files in their own repos; Sentinel finds them through environment variables, serves them through read-only FastAPI routes, and renders a terminal that refreshes every 5 seconds."></p>

Sentinel contains **no code from PinSight or DriftEdge.** Both live in their own repos; Sentinel finds their data and logs through environment variables and reads only their artifacts. [`ARCHITECTURE.md`](./ARCHITECTURE.md) states the contract that keeps the three repos separate.

## Views

```
DASHBOARD     cross-system KPIs and the paper-trader equity curve
PINSIGHT
  CHAIN       latest SPY chain snapshot, IV, volumes
  FLAGS       informed-flow candidates (vol/OI at least 1)
  LOGS        live PinSight JSONL stream
DRIFTEDGE
  PAPER       trader race: equity curve, open and closed positions, per-agent risk cards
  RETURNS     four return modes: absolute, % of bankroll, closed-on-closed, open-on-open
  MARKETS     top Polymarket and Kalshi markets, yes-price histogram
  BOOKS       orderbook polling liveness per market
  LOGS        live DriftEdge JSONL stream
SENTINEL
  HEALTH      process status, log and data sizes, recent events
```

Every tab refreshes every 5 seconds. Readers are schema-tolerant and NaN-safe: a missing column or a NaN quote never breaks a tab.

| Route | Returns |
|---|---|
| `GET /api/health` | static config and paths |
| `GET /api/pinsight/chain` | latest PinSight chain snapshot |
| `GET /api/pinsight/flags?top=N` | flagged contracts |
| `GET /api/driftedge/markets?top=N` | top DriftEdge markets by volume |
| `GET /api/driftedge/books` | orderbook polling liveness |
| `GET /api/driftedge/paper` | multi-trader summary: open, closed, by trader, by venue |
| `GET /api/driftedge/paper/equity-history` | per-trader equity series |
| `GET /api/driftedge/price-distribution` | yes-price histogram across active markets |
| `GET /api/sentinel/health` | system health: launchd status, log and data sizes |
| `GET /api/logs/pinsight` | tail of PinSight events |
| `GET /api/logs/driftedge` | tail of DriftEdge events |

## Run it

```bash
cp .env.example .env     # point it at the PinSight and DriftEdge data and log folders
cd backend
python3 -m venv .venv
.venv/bin/pip install -e .
.venv/bin/python -m sentinel.server     # http://127.0.0.1:8765
```

```
PINSIGHT_DATA_DIR=/path/to/PinSight/data
PINSIGHT_LOG_DIR=/path/to/PinSight/logs
DRIFTEDGE_DATA_DIR=/path/to/DriftEdge/data
DRIFTEDGE_LOG_DIR=/path/to/DriftEdge/logs
SENTINEL_PORT=8765
```

`./scripts/launchd/install.sh` starts the server at login. Sentinel also ships a web app manifest and service worker: open it in Chrome, click the install icon in the address bar, and it runs as a standalone app from Launchpad or Spotlight.

## Design

Charts use Chart.js from a CDN (no npm): a stepped equity curve per trader, the four-mode returns chart, and a yes-price histogram in 0.05 bins.

| Token | Value |
|---|---|
| Background | `#0a0a0a` near black, cards `#111111` |
| Primary | `#ff9000` amber |
| Positive / negative | `#00ff88` / `#ff4444` |
| Muted | `#666666` |

Symbols are consistent everywhere: currency `$X.XX`, percentages `+/-X.XXX%`, prediction prices `0.XXX`, times in ET.

<details>
<summary><b>Versions and repository layout</b></summary>

- **v0.5** two-level tabs, multi-trader race, equity curve, health page, price distribution.
- **v0.6** NEWS tab with VADER sentiment, market detail modal, BY CATEGORY panel, ET timestamps.
- **v0.7** RETURNS tab with four modes, per-agent risk cards, single-line logs, near-certain market filter, PWA install. DriftEdge's Resolution trader was later retired after an audit; it stays in the schema and colors.
- **Next:** server-sent events in place of log polling, and a searchable log filter.

```
Sentinel/
├── backend/
│   ├── pyproject.toml
│   └── src/sentinel/
│       ├── config.py
│       ├── server.py        FastAPI app and routes
│       ├── readers.py       Parquet and log readers
│       └── static/          index.html, theme.css, app.js, manifest.json, sw.js, icons/
├── scripts/launchd/         install.sh, uninstall.sh, plist
├── ARCHITECTURE.md          the three-repo contract
└── CONTRACT-SPEC.md
```

</details>

License: not yet chosen.

<br>

<p align="center"><sub>Tanishk Yadav · MS Financial Engineering, New York University · <a href="https://www.tanishkyadav.me">tanishkyadav.me</a></sub></p>
