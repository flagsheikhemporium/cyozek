> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# bitunix-trader

[![CI](https://github.com/marcrr79907/bitunix-trader/actions/workflows/ci.yml/badge.svg)](https://github.com/marcrr79907/bitunix-trader/actions/workflows/ci.yml)

A read-only CLI for the [BitUnix](https://www.bitunix.com/api-docs/) futures API:
a funding and price monitor, a positions dashboard, its own SQLite journal, and Telegram alerts.

**This iteration does NOT automate orders.** It does not call any order creation or cancellation endpoint.

## Requirements

- Python 3.12+ (verified on 3.12.3)

## Installation

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # editar solo si vas a usar paneles privados
```

## Usage

```bash
python -m src.monitor          # monitor en vivo (funding, precios, posiciones)
python -m src.journal sync     # sincroniza historial de trades a SQLite
python -m src.journal report   # win rate y PnL neto por par
```

Without an API key, it runs in public mode: it shows funding and prices for BTC/ETH/SOL/1000PEPE.
The journal and positions require a read-only API key.
Ctrl+C to exit.

## Configuration

Everything is configured via `.env` (see `.env.example`). Without `BITUNIX_API_KEY`, private panels
are disabled with a warning, and the monitor keeps running.

| Variable | Default | Purpose |
|---|---|---|
| `BITUNIX_API_KEY` / `BITUNIX_API_SECRET` | empty | Private panels (read-only) |
| `BITUNIX_SYMBOLS` | `BTCUSDT,ETHUSDT,SOLUSDT,1000PEPEUSDT` | Monitored pairs |
| `TELEGRAM_TOKEN` / `TELEGRAM_CHAT_ID` | empty | Alerts (Stage 6) |

## Security

- `.env` never goes into the repo (it is in `.gitignore`).
- The API key must have **no withdrawal permission** and an **IP whitelist**.
- Stages 0-3 run without a key. Stages 4-5 require a read-only key. Stage 6 requires a Telegram token.

## Risk

Suggested leverage to start: 5-10x. Risk per trade ≤ 1-2% of capital.
(Recommendation, not enforcement.)

## Status

- [x] Stage 0 — scaffold
- [ ] Stage 1 — API client + signing
- [ ] Stage 2 — public monitor
- [x] Stage 3 — SQLite persistence
- [x] Stage 4 — positions dashboard
- [x] Stage 5 — journal / metrics
- [x] Stage 6 — Telegram alerts

---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
