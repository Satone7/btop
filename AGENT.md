# btop LMS Window — Development Branch

## Purpose

Add an **LMS (LM Studio) monitoring window** to btop, displaying real-time information about a locally running LM Studio server:
- Server status, port, and uptime
- Active request tracking (prompt processing, token generation speed)
- Loaded models with TTL (time-to-live) countdown
- Request queue status

## Key Files

| File | Role |
|---|---|
| `src/btop_draw.cpp` (Lms namespace) | LMS box layout + draw function |
| `src/linux/btop_collect.cpp` (Lms namespace) | Data collection: `lms ps --json`, log parsing |
| `src/btop_shared.hpp` (Lms namespace) | Data structures: `lms_info`, `lms_model_info`, `lms_request_info` |
| `src/btop_theme.cpp` | Theme colors: `lms_box`, `lms_status`, `lms_idle`, `lms_busy` |
| `src/btop_config.hpp` | Box list includes `"lms"` |

## Layout

The LMS box sits **below the Proc box** on the right side:
```
CPU (full width)
MEM (left)  | PROC (right)
NET (left)  | LMS  (right, below PROC)
```

## Data Sources

- **Models**: `~/.lmstudio/bin/lms ps --json` — parsed for model name, status, TTL
- **Active requests**: `~/.lmstudio/server-logs/YYYY-MM/YYYY-MM-DD.1.log` — incremental tail parse
- **Server PID**: `~/.lmstudio/.internal/llmster-pid.lock` or `/proc` scan for `llmster`
- **Port**: defaults to 1234
- **Uptime**: `ps -o etime= -p <pid>`

## API Key

Stored in `.env` at project root: `LMS_API_KEY=sk-lm-5lD5yahH:mXzbAP5SDVc2LtoSMv1s`

## Bug Fixes Applied

1. **"No active requests"** — Two-layer detection: (a) log parsing for `Received request: POST to /v1/` and timing/stop patterns, with persistent state across update cycles; (b) model-status fallback from `lms ps --json` (`status != "idle"` or `queued > 0`).
2. **Model name residual text** — Added `string(width, ' ')` line clearing after each model entry in draw function.
3. **Border gap** — LMS box x-position aligned to `Net::x + Net::width - 1` (same column as Net's right border), so the two boxes share a single border column instead of having adjacent `││` / `╯╰`.
