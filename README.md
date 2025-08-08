# Stealth Mint Sniffer (Solana)

Catch stealth token mints early and act first.

## What it does
- Listens to Solana via Yellowstone gRPC at processed commitment
- Detects new token mints from Pump.fun, Raydium v4/CLMM, SPL Token & Token‑2022 (incl. CPI)
- Extracts names, symbols, decimals, hidden hints from logs
- Emits clean one‑line events ready for trading bots, webhooks, or logs

## Why traders use it
- Early visibility: see emerging mints before they show up on popular dashboards
- Built for speed: multiple streams, tuned windows, and wide‑first subscribe to cut tail latency
- Clean signal: Bloom + per‑mint TTL dedupe and adaptive thresholding
- Simple setup: one binary, env‑based config

## Output example
```
STEALTH_MINT sig=1a2b3c4d program=spl mint=Fg...9P name="Example" symbol="EXM" dec=6 score=0.42 ts=1700000000
```

## Quick start
Windows (PowerShell):
```
$env:GRPC_ENDPOINT="<host:port>"; $env:GRPC_BACKUP="<host:port>"; $env:DEBUG="0"; go run cmd/main.go
```
Linux (bash):
```
GRPC_ENDPOINT="<host:port>" GRPC_BACKUP="<host:port>" DEBUG=0 go run cmd/main.go
```
Tip: for best latency, run on a Linux VPS close to your provider.

## Key settings (env)
Core
- GRPC_ENDPOINT, GRPC_BACKUP, GRPC_ENDPOINTS (comma list)
- WORKERS, BLOOM_CAPACITY, MIN_SCORE_THRESHOLD
- CHANNEL_BUFFER_MULTIPLIER, OUTPUT_BUFFER_MULTIPLIER
- KEEPALIVE_INTERVAL, RECONNECT_DELAY_MS, MAX_MESSAGE_SIZE_MB, STATS_INTERVAL_SEC

Speed knobs
- WIDE_MODE (0/1), WIDE_FIRST (0/1)
- GRPC_STREAMS_PER_CONN, GRPC_DUP_CONNS
- GRPC_INITIAL_WINDOW, GRPC_INITIAL_CONN_WINDOW
- LOG_SCAN_BUDGET_BYTES

Dedupe & learning
- MINT_DEDUP_TTL_SEC
- DEDUPE_FILE (empty disables), DEDUPE_CAPACITY, DEDUPE_FLUSH_MS
- PATTERN_FILE (empty disables), PATTERN_FLUSH_MS

Scoring & safety
- SUCCESS_PATTERN_BONUS, SUPPLY_RANGE_BONUS, HIDDEN_DATA_BONUS, BASE_SCORE
- RUG_ENABLE (0/1), RUG_DROP_BAD_AUTH (0/1), RUG_KNOWN_FREEZERS
- RUG_CREATOR_REUSE_THRESHOLD, RUG_PENALTY

## Recommended low‑latency preset
```
DEBUG=0 WIDE_FIRST=1 GRPC_STREAMS_PER_CONN=2 GRPC_DUP_CONNS=2 \
GRPC_INITIAL_WINDOW=4194304 GRPC_INITIAL_CONN_WINDOW=8388608 \
LOG_SCAN_BUDGET_BYTES=16384
```
Set WORKERS to the number of CPU cores.

## Contact
Discord: `@hamzah.bluetide` — DM to license or request a demo. 