# btop LMS Window — Development Branch

## Purpose

Add an **LMS (LM Studio) monitoring window** to btop, displaying real-time information about a locally running LM Studio server:
- Server status, port, and uptime
- Active request tracking — up to 4 concurrent requests shown one per line (id + phase detail), folding to an `Nx concurrent` summary beyond 4
- Loaded models with **configured context window** (`[ctx: NK]`) and TTL (time-to-live) countdown
- Duplicate model instances collapsed into one line with a `×N` count
- Request queue status

## Verification Protocol (REQUIRED after every functional change)

Do not consider a change done until **all** steps below pass. The LMS collector runs HTTP calls, log tailing, and `/proc` scans on a timer — bugs frequently surface only at runtime, not at compile time.

1. **Build cleanly** — `make` must succeed with **zero new warnings**. The build uses `-Wall -Wextra -pedantic` plus hardened libc++ (`_GLIBCXX_ASSERTIONS`, `_LIBCPP_HARDENING_MODE_DEBUG`), so out-of-bounds access and failed assertions surface early.

2. **Run the fresh binary in the dev tmux session** — `btop-fork:1.1` (session `btop-fork`, window 1, pane 1) already runs btop:
   ```bash
   tmux send-keys -t btop-fork:1.1 q          # quit the old instance
   # then, in that pane:
   ASAN_OPTIONS=abort_on_error=0:detect_leaks=0:log_path=/tmp/asan_log ./bin/btop 2>/tmp/btop_stderr.log
   tmux capture-pane -t btop-fork:1.1 -p      # read back the rendered screen
   ```

3. **Confirm the changed behavior** renders correctly — verify the exact values, formatting, and colors for the feature you touched (e.g. `[ctx: 256K]`, `×N`, status icons).

4. **Check for runtime errors / crashes** — `cat /tmp/btop_stderr.log` must be empty. (A past regression was a segfault in the slot-expire loop; see commit 6183988.)

5. **Check for regressions and newly introduced bugs** — verify explicitly, not just the line you changed:
   - **Adjacent features still work**: server status/port/uptime, active-request tracking, TTL countdown, and the other panels (CPU/MEM/NET/PROC).
   - **Edge cases of the changed code**: empty model list → `(none)`; a missing field → graceful fallback (e.g. `max_context == 0` renders `[ctx: ?]`); multiple instances of one model → grouping + `×N`; **narrow terminal widths** → no overflow into the next column, no broken borders.
   - **Layout integrity**: the LMS box right border stays aligned with Net's right border (shared column — see Bug Fix #3).
   - **Let it run several update cycles** — the LMS panel refreshes periodically; intermittent bugs (races, iterator invalidation) only appear over time.

Only after all steps pass may the change be marked complete.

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

- **Models**: `~/.lmstudio/bin/lms ps --json` — parsed for model name, status, TTL, and `maxContextLength` (configured context window)
- **Active requests**: `~/.lmstudio/server-logs/YYYY-MM/YYYY-MM-DD.N.log` — incremental tail parse; the highest-numbered rotated file for today is used
- **Server PID**: `~/.lmstudio/.internal/llmster-pid.lock` or `/proc` scan for `llmster`
- **Port**: defaults to 1234
- **Uptime**: `ps -o etime= -p <pid>`

## API Key

Stored in `.env` at project root: `LMS_API_KEY=sk-lm-5lD5yahH:mXzbAP5SDVc2LtoSMv1s`

## Bug Fixes Applied

1. **"No active requests"** — Two-layer detection: (a) log parsing for `Received request: POST to /v1/` and timing/stop patterns, with persistent state across update cycles; (b) model-status fallback from `lms ps --json` (`status != "idle"` or `queued > 0`).
2. **Model name residual text** — Added `string(width, ' ')` line clearing after each model entry in draw function.
3. **Border gap** — LMS box x-position aligned to `Net::x + Net::width - 1` (same column as Net's right border), so the two boxes share a single border column instead of having adjacent `││` / `╯╰`.
4. **Duplicate model instances** — LM Studio may report multiple loaded instances of one model (distinct entries with a `:N` identifier suffix). Instances are grouped by name and shown once with a `×N` count; status is busy if any instance is busy, TTL shows the longest remaining, queued sums all instances. (commit 12c6754)
5. **Concurrent request tracking** — per-slot state keyed by LM Studio slot id (0..N) supports concurrent in-flight requests; eval-time lines (which carry no slot id) are attributed to the next releasing slot. (commit 248ffb2)
6. **Segfault in slot-expire loop** — guarded the slot-expiry iteration against iterator invalidation. (commit 6183988)
7. **Completed request lingering** — completed requests are cleared after a short delay instead of remaining on screen. (commit e590c56)
8. **Expanded active-request display** — up to 4 concurrent requests are shown one line each (id + prefill/generate/done detail); beyond 4 they fold to an `Nx concurrent` summary. Requests are sorted by id before rendering, since the request list is rebuilt from an unordered_map each cycle. The box height reserves one line per expanded request. (commit d8794e2)
9. **Stale content on box height change** — expanding/collapsing the request list resizes the LMS box; btop only clears the lines it draws, so a height change left stale border/content outside the new bounds. A full redraw (`Global::resized`) is now triggered when the active-request display count changes, mirroring the model-count resize trigger. (commit bb4f2f7)
