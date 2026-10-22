# EVHunter

**A quantitative sports-betting research platform that finds positive expected value (+EV) bets on [Kalshi](https://kalshi.com) prediction markets, sizes them like a portfolio, and learns from its own settled results.**

![Next.js](https://img.shields.io/badge/Next.js-15-black) ![React](https://img.shields.io/badge/React-19-61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-5-blue) ![Prisma](https://img.shields.io/badge/Prisma-PostgreSQL-2D3748) ![Vitest](https://img.shields.io/badge/tests-71%20passing-brightgreen)

EVHunter pulls live Kalshi markets (MLB, NFL, NBA, soccer, tennis), prices every player prop and moneyline with its own statistical model using real player stats from the MLB Stats API and ESPN, and keeps only the bets where the model's probability beats the market's price. It then builds a diversified portfolio, sizes positions with fractional Kelly, tracks every recommendation until it settles, and feeds those results back into the next day's picks.

## How it works

```mermaid
flowchart LR
    A[Kalshi markets<br/>props + moneylines] --> B[Prop parser<br/>title → player, stat, line]
    S[MLB Stats API / ESPN<br/>recent game logs] --> C
    B --> C[Model scoring<br/>rolling-average model<br/>→ true probability, EV%]
    C --> D[Portfolio selection<br/>filter → score → diversify → Kelly]
    E[Learned exclusion rules] --> D
    D --> F[Dashboard picks]
    F --> G[Pick tracker<br/>settles vs. Kalshi results]
    G --> H[Trend analysis<br/>1d / 2d / all-time]
    H --> E
    G --> I[Calibration model]
    I --> J[Parlay analyzer]
```

1. **Ingest.** Pages through Kalshi game and player-prop series in parallel (with a concurrency limit) and keeps markets on today's slate.
2. **Parse.** Turns free-text market titles like `"Trea Turner: 3+ hits?"` and tickers like `...DENKC` into structured player/stat/line/matchup data ([`prop-parser.ts`](src/services/kalshi/prop-parser.ts)).
3. **Model.** Pulls each player's recent game log and estimates P(over line) with a normal-CDF rolling-average model, then converts that to fair odds and EV% against the Kalshi ask ([`model-scoring.ts`](src/services/kalshi/model-scoring.ts)).
4. **Select a portfolio** ([`portfolio-select.ts`](src/services/kalshi/portfolio-select.ts)):
   - *Hard filters:* model probability and price both ≥ 50%, EV ≥ 3%, injury/sample-size uncertainty caps, and a minimum expected innings for pitcher strikeout props.
   - *Quality score:* a weighted blend of probability, EV, and confidence, minus a volatility penalty.
   - *Diversification:* at most one prop per player and two bets per game, at most 20% of the bankroll on any one game, and a correlation penalty against bets already selected.
   - *Sizing:* half-Kelly stakes.
5. **Close the loop.** Every recommended pick is recorded and settled against Kalshi's result once its market expires ([`pick-tracker.ts`](src/services/kalshi/pick-tracker.ts)).
   - [`pick-trends.ts`](src/services/kalshi/pick-trends.ts) finds segments that keep losing (e.g. "MLB strikeout props", or a particular edge band) over 1-day, 2-day, and all-time windows, and turns them into **exclusion rules** for the next portfolio.
   - [`calibration.ts`](src/services/kalshi/calibration.ts) shrinks raw model probabilities toward empirical hit rates, weighted by sample size (`n / (n + K)`).
6. **Parlay analyzer.** Paste a parlay in plain text (`"Aaron Judge 2+ hits, Yankees ML"`).
   - Each leg is fuzzy-matched to a live market, and its probability is calibrated.
   - Pairwise correlation is estimated between legs.
   - It returns correlation-aware EV, a quality grade (Excellent/Good/Fair/Poor), and a correlation-risk label ([`parlay-scoring.ts`](src/services/kalshi/parlay-scoring.ts)).

## Engineering highlights

- **Pure, tested core.** The pricing, selection, calibration, trend, and parlay logic are pure functions with no I/O, covered by **71 Vitest tests**. I/O (Kalshi, stats APIs, Redis) lives only at the edges.
- **Tunable by design.** Scoring coefficients live in one weights object (`DEFAULT_PARLAY_SCORING_WEIGHTS`, `DEFAULT_CALIBRATION_WEIGHTS`) and can be overridden per call, so a future backtest can tune them without touching the logic.
- **Swappable models.** Prediction goes through a `PredictiveModel` interface and a model registry ([`src/models`](src/models)), so an ML model can be added next to the rolling-average baseline.
- **Graceful degradation.** Redis caching falls back to in-memory storage, Postgres is optional, and a full mock-data mode runs the app with no keys and no network.
- **Learning guardrails.** Excluding a whole sport has a large blast radius, so it is only allowed on a large all-time sample. Narrower segments can be excluded on short windows.

## Features

| Page | What it does |
|------|--------------|
| **Dashboard** | Today's Kalshi portfolio: props and moneylines with model probability, EV%, Kelly stake, plus live pick hit rate (all-time, 24h, 48h) |
| **Explorer** | Sportsbook +EV opportunities as detailed bet cards |
| **Players** | Search any player with active Kalshi props; see recent game logs, hit rate vs. line, and charts |
| **Parlays** | Free-text parlay analyzer with calibrated, correlation-aware scoring |
| **Watchlist** | Saved bets |
| **Models** | Model performance and calibration charts |
| **Settings** | Bankroll, Kelly fraction, and preferences |

Also includes CSV export, a server-sent-events odds stream, steam-move and sharp/public indicators, Discord webhook alerts, light/dark themes, and keyboard navigation (**⌥ + D/E/P/Y/W/M/S**).

## Tech stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 4 |
| UI | Radix primitives (shadcn-style), Recharts, TanStack Virtual, Lucide |
| State | Zustand |
| Backend | Next.js route handlers, Vercel Cron |
| Data | Kalshi public API, MLB Stats API, ESPN, The Odds API (optional) |
| Database / cache | PostgreSQL + Prisma, Redis (ioredis) with in-memory fallback |
| Auth | NextAuth v5 |
| Validation / tests | Zod, Vitest |

## Project structure

```
src/
├── app/
│   ├── (app)/             # Dashboard, Explorer, Players, Parlays, Watchlist, Models, Settings
│   └── api/               # Route handlers (bets, kalshi, players, cron, export, SSE)
├── components/            # UI primitives + betting components (tables, cards, sparklines)
├── hooks/                 # Data fetching, keyboard shortcuts
├── lib/                   # betting-math (EV, Kelly, no-vig), env, redis, prisma
├── models/                # PredictiveModel interface + rolling-average model
├── services/
│   ├── kalshi/            # Parsing, scoring, portfolio, tracking, trends, calibration, parlays
│   ├── stats/             # MLB Stats API + ESPN clients
│   ├── odds/              # Sportsbook odds ingestion
│   └── mock/              # Offline sample data
├── stores/                # Zustand stores
└── types/
prisma/                    # Normalized schema (games, teams, players, props, odds, predictions)
```

## Quick start

**Prerequisites:** Node.js 20+. Postgres and Redis are optional.

```bash
npm install
cp .env.example .env      # no keys needed; Kalshi + stats APIs are public
npm run dev
```

Open **http://localhost:3003/dashboard**. The app runs on port 3003 so it doesn't collide with other Next.js apps on 3000.

To run fully offline, set `USE_MOCK_DATA="true"` in `.env`.

<details>
<summary>Optional: Postgres + Redis via Docker</summary>

```bash
docker compose up -d postgres redis
npm run db:push
npm run db:seed
```
</details>

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start dev server on :3003 |
| `npm run build` | Production build |
| `npm test` | Run the Vitest suite |
| `npm run lint` | ESLint |
| `npm run db:push` / `db:seed` / `db:studio` | Prisma utilities |

## API

| Route | Method | Description |
|-------|--------|-------------|
| `/api/kalshi/bets` | GET | Today's Kalshi portfolio and pick hit-rate stats (cached) |
| `/api/kalshi/parlays` | POST | Analyze a free-text parlay |
| `/api/players/search?q=` | GET | Player prop markets and recent stats |
| `/api/bets` | GET | Filtered sportsbook +EV opportunities |
| `/api/odds/stream` | GET | Server-sent events for real-time updates |
| `/api/export/csv` | GET | CSV export |
| `/api/cron/odds` | GET | Odds ingestion (every 15 min) |
| `/api/cron/kalshi-settle` | GET | Settle tracked picks (hourly) |

Cron routes require `Authorization: Bearer $CRON_SECRET`.

## Betting math

Implemented and unit-tested in [`src/lib/betting-math.ts`](src/lib/betting-math.ts):

| Quantity | Formula |
|----------|---------|
| American → decimal | `odds/100 + 1` (positive), `100/\|odds\| + 1` (negative) |
| Implied probability | `1 / decimal` |
| No-vig fair probability | multiplicative normalization across the market |
| EV% | `(p_true × decimal − 1) × 100` |
| Kelly fraction | `(bp − q) / b`, scaled by a fractional multiplier |
| Closing line value | `closingImplied − betImplied` |

## Deployment

The app is ready to deploy on Vercel, with cron jobs defined in [`vercel.json`](vercel.json). Set the variables from `.env.example`, and add `DATABASE_URL` / `REDIS_URL` for persistence. A `Dockerfile` and `docker-compose.yml` are also included.

## Disclaimer

For research and educational purposes only. Betting involves risk. Follow local laws.

## License

MIT
