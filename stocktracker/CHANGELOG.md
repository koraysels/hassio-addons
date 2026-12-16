# 1.1.4

- Uses less memory: one web process with four threads instead of two processes.

# 1.1.3

- "Open web UI" button on the add-on page.
- Read-only MCP server on port 8001 for assistants such as Hermes; it needs a
  personal API token from the Account page.

# 1.1.1

- Keytrade import, brokers switched on and off independently.
- The 24-hour chart counts funds at their last daily price, so it matches the
  total.
- One-time database restore: put `db.sqlite3` in
  `/addon_configs/<slug>/restore/` and restart; the old database is kept.
- Assistant options: `llm_base_url`, `llm_model`, `llm_api_key`.

# 1.0.1

- New options: `allow_registration` (default off), `price_refresh_hour`,
  `log_level`.
- Daily refresh now runs at the configured local hour instead of a rolling
  24-hour timer.
- Watchdog: Home Assistant restarts the add-on if the app stops responding.
- Fixed: `allow_registration: false` was silently read as true (jq treats
  `false` as absent with the `//` operator).

# 1.0.0

First release: PDF import with dedup, derived positions and history, live
quotes, intraday and daily charts, realised earnings, fees, sectors, watchlist,
market hours, multi-currency with EUR reporting.
