# usage_display.py internals (maintainer reference)

How the plugin works end-to-end, why it is designed this way, and the edge-case catalog with the
covering tests. `:NNN` line numbers refer to plugin v2.5.2 (1959 lines) and have drifted since; treat
them as anchors, not gospel. Entries added in v2.6.0 cite function names instead.

## Pipeline

### `inlet()` — `usage_display.py:894-928`

Runs before the LLM call. Computes a timing key `f"{chat_id}:{message_id}"` from `__metadata__`
(falling back to `f"fallback:{id(body)}"` when both ids are absent, line 903), stores
`time.time()` in module-level `_request_timings`, and captures a `num_ctx` hint from
`body["num_ctx"]` / `body["options"]["num_ctx"]` / `body["params"]["num_ctx"]` (the `options` path
is the live one for Ollama; `params` is a dead-path safety net — OWUI pops it before inlet).
The key, start time and hint are mirrored into both `body["metadata"]` and `__metadata__`
(`_tud_timing_key`, `_tud_start`, `_tud_num_ctx`) so outlet can recover them even if the module
dict was lost (server restart, multi-worker).

### `request()` — v2.10.0, issue #39

OWUI 0.11.2+ calls a filter's `request(body, ...)` after RAG, web search and tool resolution, right before
the model call, and again before every tool-loop round (`middleware.py` `process_chat_payload` and the tool
loop; checked in v0.12.5), with the same `__metadata__` dict the outlet gets. The plugin writes
`_tud_model_start` there once (`setdefault`: the first call) and counts `_tud_model_calls`. Older OWUI never
calls it, so the inlet stamp and no count remain. Known slack: a tool-approval resume is a new request whose
`resume_tool_calls` runs the hook once more before the regular call, so its count can be one too high.

### `outlet()` — `usage_display.py:932-1009`

Orchestration order (each step degrades gracefully, never raises out):

0. `_resolve_wall_clock` runs first, on every path (v2.9.1): it pops the inlet's `_request_timings` entry
   and purges stale ones, so the early returns below cannot leak entries.
1. **UserValves kill-switch** (`_turn_skipped`, since v2.9.0) — `enabled=False` returns the body untouched.
2. **Nowhere to show** (`_can_show`, v2.9.1, issue #38) — no `__event_emitter__` (OWUI builds none for a
   request without `chat_id`, i.e. raw API calls; the outlet still runs because `ENABLE_API_OUTLET_FILTERS`
   defaults on, and on the non-streaming path the HTTP response waits for it) or a `channel:` chat (its
   emitter drops `status` and `citation` — true since channel chats appeared in OWUI 0.10.0, checked in
   0.10.0, 0.11.0, 0.12.0 and 0.12.5; 0.9.x has no `channel:` chat ids) → return before any resolver, so no
   probe, balance or models.dev request is made for nothing. `debug_mode` still runs in a `channel:` chat for
   its stdout copy; without an emitter it prints nothing, as before (the debug output was always gated on it).
3. **Background-task guard** (`_turn_skipped`) — skips the 7 `metadata["task"]` values
   (`title_generation`, `tags_generation`, `follow_up_generation`, `emoji_generation`,
   `query_generation`, `autocomplete_generation`, `moa_response_generation`). Defensive only: task
   requests never run filter functions at all, through v0.12.0 (see `docs/owui-map.md`). The guard
   list is a subset: OWUI's `TASKS` enum gained `image_prompt_generation` and `function_calling`,
   so it now has 9 members — harmless while the requests never reach filters.
4. **Message gates** (`:957-962`) — empty `messages` or no assistant message → return.
5. `_extract_tokens` (`:969`) → `_resolve_timing` (`:970`).
6. `_resolve_context` (`:971-974`) and `_resolve_cost` (`:977-980`) — each wrapped in its own
   `try/except Exception` with a sentinel fallback (`source="error"` / all-`None` cost), so a
   resolver bug can never kill the response pipeline. `_resolve_balance` (v2.9.0) follows under the
   same guard (`status="error"`).
7. `_build_stats` (`:982`) joins the parts with `valves.separator`; `debug_mode` appends `(debug)`.
   The `_Stats` it gets also carries the message's `finish_reason` (a string, else `None`; OWUI 0.12.0+).
8. Emits `{"type": "status", "data": {"description": ..., "done": True}}` (`:986-992`), then in
   debug mode `_emit_debug` (`:994-1007`) emits a `citation` event (copyable modal, persisted) and
   mirrors the pretty JSON to server stdout as `[TUD debug]`.

## The OWUI contract (NOTE block) and its verification status

The NOTE block at `usage_display.py:14-56` is the source-verified contract with OWUI. Re-verified
against OWUI v0.11.0 + a `v0.11.0...v0.11.1` diff check (2026-08):

- Normalized triple guaranteed on every save path — **confirmed** through 0.12.4
  (`utils/response.py:14-51,105`); **no longer true since 0.12.5** (a missing counter is left out, a
  streamed call without usage leaves `{"incomplete": True}`) — the NOTE block says so since v2.9.0.
- `info` is a redundant mirror of `usage` — **confirmed** (`models/chat_messages.py:370-371`).
- Detail keys differ per API shape, passed through untouched — **confirmed**.
- `merge_usage` sums tokens/cost/details but last-wins for Anthropic top-level cache and Ollama
  durations — **confirmed** (they are in none of the merge key sets).
- `content` is still not **persisted** at 0.11.x for either mode (every save path writes `output`
  only) — **confirmed**. What changed: the **outlet body** now carries a non-empty `content`,
  synthesized per message as `content or get_output_text(output)` while the body is assembled
  (`middleware.py:3479`). The NOTE block was updated accordingly — a content-first reader must
  still fall through to `output`, which is the only source on 0.10.x.
- Only saved chats carry history `usage` into outlet; unsaved chats rebuild history as
  role+content — **confirmed** in v0.11.0 and v0.11.3 (`outlet_filter_handler`, added to the NOTE
  block in v2.6.0 for the chat totals).
- Whole block re-checked against a `v0.11.4...v0.12.0` diff (2026-10): none of the above changed.
  0.12.0 adds `finish_reason` to the current outlet message (added to the NOTE block in v2.8.0).
- Re-checked against a `v0.12.0...v0.12.5` diff (2026-11-03, v2.9.0): 0.12.5 drops the guaranteed
  triple (above), sums the top-level Anthropic cache fields across calls, and stops summing usage chunks
  within one call (`update_usage_snapshot`). The NOTE block and `_last_round_context` say so; the cache
  change left a gap in `📐`, closed approximately in v2.10.0 (see "Context used" below). Details:
  `docs/owui-map.md`, "What changed in v0.12.1-v0.12.5".
- Re-checked against a `v0.12.5...v0.13.0` diff (2026-11-03, v2.10.1, issue #42): the usage core did not
  change. Non-streaming Responses replies now carry a real `finish_reason` and both detail-key families
  (`input_*` copied to `prompt_*`), and a truncated Responses stream keeps its usage; the NOTE block says so,
  and no reader counts a family twice. Details: `docs/owui-map.md`, "What changed in v0.13.0".
- Usage merging re-checked in v0.14.3 (2026-12-28, v2.11.2, issue #62): since 0.14.1 the whole-turn detail sums are
  only in `input_*`/`output_tokens_details`, the other pair is the last call's. The NOTE block says so. Details:
  `docs/owui-map.md`, "Usage details across model calls".

Any change to token/cost/context reading must be reconciled against this block AND re-verified
against real OWUI source of the version being targeted — never against memory or docs.

## Valves

Grouped inventory (`Valves` at `:755-884`, `UserValves` at `:886-887`). Defaults in parentheses
when non-obvious:

- **Visibility** — `show_input_tokens`, `show_output_tokens`, `show_finish_reason` (True, v2.8.0),
  `show_total_tokens`,
  `show_cumulative_tokens` (True, v2.6.0),
  `show_generation_time`, `show_tokens_per_second`, `show_prefill_tokens_per_second` (True, v2.11.0),
  `show_reasoning_tokens`, `show_cached_tokens`,
  `show_audio_tokens` (False), `show_model_name`, `show_data_source` (False),
  `show_context_window`, `show_cumulative_cost`, `show_balance` (False, v2.9.0). Message cost has **no** `show_*` — its visibility
  is `cost_mode` itself.
- **Presentation** — `display_order` (pre-filled full 17-key order), `separator` (`" · "`),
  `icon_style` (`emoji`/`simple`/`off`), `compact_numbers` (False).
- **Prefill** — `prefill_min_tokens` (64 new tokens, v2.11.0; 0 disables the threshold).
- **Estimation** — `fallback_to_tiktoken` (True), `count_all_messages_for_input` (True).
- **Context** — `context_size_override` (0 = auto), `context_size_map` (JSON string),
  `fetch_context_from_modelsdev` (**False** — privacy: no network without consent),
  `modelsdev_url`, `modelsdev_ttl` (86400), `context_warn_percent` (30),
  `context_critical_percent` (70), `llamacpp_url`, `llama_swap_url` (both ""), `context_probe_ttl`
  (600).
- **Cost** — `cost_mode` (`auto`; Literal `off`/`auto`/`estimate`), `cost_min_display` (0.0),
  `price_map` (JSON string), `fetch_prices_from_modelsdev` (True — but only reachable in
  `estimate` mode, which is itself an explicit choice), `modelsdev_api_url`.
- **OpenRouter balance** (v2.9.0) — `show_balance` (False), `openrouter_api_key` ("", a password
  input; masked in the debug snapshot), `balance_for_all_users` (False), `balance_on_every_model` (False).
- **Misc** — `priority` (10), `debug_mode` (False).
- **UserValves** — `enabled` (True). Per-user display customization was deliberately rolled back:
  everything else is admin-only.

**Compatibility rule (OWUI 0.12.0+).** Saving new function code validates the valves an admin already
stored against the new `Valves`, and refuses the save on anything but a "missing" error (see
`docs/owui-map.md`, "What changed in v0.12.0"). So a release must never narrow a `Literal`, change a
field's type, tighten a constraint, or forbid extra keys: every install that stored the old value could
not update. Adding a field or dropping one is safe. A rollback runs the same check the other way
(history snapshots carry no valves, so restoring or pasting older code validates today's stored valves
against it): once an admin picks a value a newer release added, going back is blocked. Nothing in 2.8.0
does that. `tests/test_valves_compat.py` enforces the forward direction: it loads `usage_display.py` from
every release tag and validates, against the current `Valves`, its defaults plus every sample value that
release accepted — every `Literal` option, both booleans, a few ints, floats and strings (`Literal | None`
unwrapped). CI checks out with `fetch-depth: 0` and fails when no tag is present; locally a clone without
tags skips (`git fetch --tags`). Not covered: a tightened bound for a value outside those samples.

## Renderer dispatch

`_STATS_RENDERERS` (`:737-751`) maps 17 keys (`input`, `output`, `finish`, `total`, `tokens_total`,
`reasoning`, `cached`, `audio`, `context`, `time`, `prefill`, `tps`, `cost`, `cost_total`, `balance`, `model`, `source`)
to `_render_*`
functions with one signature `(s: _Stats) -> str | None`. `_Stats` is a frozen dataclass bundling
`valves`, `tokens`, `timing`, `ctx`, `cost`, `model`, plus `finish_reason` (default `None`, added in
v2.8.0) and `balance` (default `None`, v2.9.0). It arrived in v2.6.0 and replaced a fixed 6-positional-arg
signature that forced suppressing `PLR0913`/`PLR0917` and left every renderer with unused
arguments. `_build_stats` walks the resolved order, drops `None` results, and suppresses a line
consisting solely of `source` parts. `_emit_debug` takes the same `_Stats` plus a `_Turn` (task,
messages, assistant message, usage, metadata).

Rules: **`show_*` valves gate visibility; `display_order` only sorts.** `_resolve_display_order`
(`:451-458`) always returns a full 17-key permutation — removed keys move to the end, unknown keys
are ignored (surfaced only in the debug payload). To add a metric: add a `show_*` valve, write a
`_render_*(s: _Stats)`, register it in `_STATS_RENDERERS`, append the key to `_DEFAULT_ORDER`, add
an icon to `_ICON_EMOJI`/`_ICON_SIMPLE`.

### Truncation marker — `_render_finish` (v2.8.0) — design decisions

- **Source:** the `finish_reason` OWUI 0.12.0 puts on the current outlet message (`docs/owui-map.md`, "What
  changed in v0.12.0"). Taken only when it is a string, so junk reads as unknown.
- **Only `length` (and, since v2.11.1, `incomplete`) is shown** (owner's choice). `stop` is the norm and
  would be noise on a one-line status; `tool_calls` ends a turn paused for tool approval or stopped at the
  tool-call limit; `content_filter` was offered and declined (rare, provider-specific). Absence means
  "unknown" — OWUI < 0.12 sends none, and Responses API streams sent none before 0.13.1 — so it is never
  read as "stopped normally". Plain
  pipes (and, before OWUI 0.13.0, non-streaming Responses replies) get a synthesized `stop`/`tool_calls`,
  never `length`, so the marker cannot show there; a pipe passing an upstream response through keeps its
  real value. Since 0.13.0 a non-streaming Responses reply reports `length` from `status: incomplete`. Rejected: also matching
  `max_tokens` (Anthropic-native wording): OWUI passes the upstream's OpenAI-shaped
  `choices[0].finish_reason` as sent and maps no native `stop_reason` into it (`utils/anthropic.py`
  maps only the other way, for OWUI's own Anthropic-compatible API), so only a non-conforming proxy
  could send `max_tokens` — not worth a guess.
- **`incomplete` from a Responses API stream (v2.11.1, OWUI 0.13.1+).** OWUI sets `finish_reason` to its
  own `incomplete` when a Responses stream ends on `response.incomplete`, `response.failed` or `error`,
  and to the final `status` (`completed`) on `response.completed` (`middleware.py:5008-5011` in v0.13.3).
  `response.incomplete` carries the token-limit cut and the content-filter stop alike, and the
  `incomplete_details.reason` that would tell them apart never reaches the outlet. Owner's choice: flag
  every `incomplete` as `✂️ truncated` — nearly always the token limit, and in the other cases the answer
  is still cut short. Accepted: a content-filter stop or a failed stream on this path is flagged too,
  which the `content_filter` decision above declines elsewhere. Rejected: leaving `incomplete` unflagged
  (a Responses stream cut at the limit would stay unmarked), and a separate `✂️ incomplete` wording (a
  second marker to learn, for a distinction OWUI does not pass on).
- **Own key `finish` + valve `show_finish_reason` (on by default), not a suffix on `⬇︎`:** keeps the
  rule that every fact has its own `show_*` gate and `display_order` slot. Rejected: a `✂︎` suffix on
  the output count (could not be hidden separately).
- **Placed right after `output`:** the status line is `line-clamp-1`, so the right end is what gets cut
  on a narrow screen; a warning must not sit there. Saved custom orders get it at the end, as usual.
- **Last request of the turn:** on a tool turn it is the final model call's reason — the call whose
  text the user reads.
- **Debug:** top-level `finish_reason` (`null` when absent).

### OpenRouter balance — `_resolve_balance` / `_render_balance` (v2.9.0, issue #36) — design decisions

`💳` shows OpenRouter's `total_credits - total_usage` from `GET /api/v1/credits`, signed when the account
is below zero. `_resolve_balance` returns `{usd, status, key_source, on_openrouter}`; the whole dict is
the debug payload's top-level `balance`. Status values: `off`, `admins_only`, `not_openrouter`, `no_key`,
`ok`, `aiohttp_unavailable`, `malformed_response`, `error: <ExceptionType>`, `error <code>: <message>`
(OpenRouter's own refusal, message cut to 200 chars).

- **Any account key works (measured 2026-11-03, contradicting OpenRouter's docs).** The reference page
  says "Management key required" and shows a 403 for other keys. Tested with two keys of one account: a
  regular inference key (`is_management_key: false`) and a management key both got `200` with identical
  `total_credits`/`total_usage`; the issue reporter saw the same. So a management key is never asked for,
  and the valve description says not to use one (it can create and delete every key on the account).
  Accepted risk: OpenRouter may start enforcing its docs; the debug status then shows the `403` and an
  admin can paste a management key into `openrouter_api_key` with no code change.
- **Rejected: `GET /api/v1/key`** (works with any key). It reports the key's own credit cap
  (`limit_remaining`, `null` without a cap) and budgets, not the account balance — the reporter tried it
  and found re-adjusting a cap after every top-up a chore.
- **Key: the model's own openrouter.ai connection, else `openrouter_api_key`; a filled valve wins**
  (owner's choice: no source selector and no key-type selector — for the plugin both key types are the same
  bearer string, and an explicit selector only adds a way to misconfigure). The connection is found like
  tier 4 of the context chain (`urlIdx` of the model or of a workspace model's base entry,
  `_owui_connection`). Only a bearer-auth connection gives a key; a session/OAuth/Entra one has none to
  reuse (`no_key`), so the admin sets `openrouter_api_key` there.
- **Valves are named an unsafe place for a key** (owner's requirement): every OWUI admin reads valves back
  in clear text (`GET /functions/id/{id}/valves`; encrypted at rest with `WEBUI_SECRET_KEY` only), and any
  other function or tool runs in the same process. The field is a `password` input (OWUI 0.8.0+), which
  only masks it on screen.
- **Sent to one fixed URL, `https://openrouter.ai/api/v1/credits`**, never to the connection's URL, and the
  connection counts as OpenRouter only by host (`openrouter.ai` or a subdomain) — OWUI's own check is a
  substring (`'openrouter.ai' in url`, `utils/headers.py`), which a proxy URL mentioning it would pass.
- **Off by default; admins only by default** (`__user__["role"] == "admin"`; `balance_for_all_users`
  widens it). It is the account owner's money, and the status line is persisted in `statusHistory` and
  re-broadcast to shared chats (0.12.0+). A missing role counts as non-admin. Nothing is fetched for a
  viewer who would not see it.
- **Only under models on an openrouter.ai connection**, unless `balance_on_every_model` (for OpenRouter
  behind a proxy such as LiteLLM, where the connection URL is the proxy's). With that valve and a valve key
  the connection is not looked up at all.
- **No cache, one request per response** (owner's choice). A TTL cache would show the same number under
  consecutive messages that each cost something. Cost: up to 2 s (timeout) before the status line, and
  OWUI's `background_tasks_handler` (title, tags, follow-ups) runs after outlet, so it waits as well; the
  reply itself is already on screen (`chat:completion` done precedes `outlet_filter_handler`, v0.12.5).
  OpenRouter settles a charge shortly after completion, so the number may not include the message it sits
  under — said in the valve description and the README.
- **Placed after `cost_total`**: it belongs with the costs; saved custom orders get it at the end, as usual.
- **Not done:** reporting the key type (`/key` → `is_management_key`) in the debug payload — a second
  request per response for a hint; can be added if admins paste management keys anyway. Other providers'
  balance endpoints (DeepSeek, Moonshot) — no source abstraction until a second one is asked for.

## Resolution chains

### Context size — `_context_size_for` (v2.6.0 order)

1. `context_size_override` valve → 2. `num_ctx` hint from inlet → 3. user `context_size_map` →
4. **live window through the OWUI connection** (`_connection_context_size`, v2.6.0) →
5. **backend-advertised size** (`_backend_context_size`) → `_ctx_size_cache` hit →
6. probe row **matched** to the called model → 7. live models.dev (opt-in) → 8. `_STATIC_CONTEXT_SIZES` →
9. probe row **unmatched** (a backend's only running model under another id). Tiers 1–3 and 5 return
**uncached** on purpose (valve edits and a relisted model take effect immediately); tier 4 caches only hits
under its own key `connection:{urlIdx}:{listed id}`, and 6–9 results are cached under the model id (both
`max(60, context_probe_ttl)`). The user map was promoted above models.dev in v2.5.1 — an explicit user entry
must never lose to a live lookup. Tiers 1–3 live in `_explicit_context_size`, 6–9 in
`_automatic_context_size`.

**Tier 4 — the live window, asked through the model's OWUI connection (v2.6.0, issue #14).**
`_live_backend` reads the raw listing row under `__model__["openai"]` (a workspace model's comes from its base
entry in `app.state.MODELS`, `_base_model_entry`): `owned_by: llama-swap` (alias rows name their real model in
`meta.llamaswap.modelID`; `peer`/selector rows are skipped) or `owned_by: llamacpp` **with** a `status` block (a
llama.cpp router; a single llama-server has no `status` and already lists its live `meta.n_ctx`, tier 5).
`_owui_connection(urlIdx)` returns the base URL without `/v1`, a bearer header (only when the key is set and
`auth_type` is empty or `bearer`) and `prefix_id`, via `open_webui.routers.openai.get_openai_connection` (OWUI
0.10+) or `request.app.state.config.OPENAI_API_*` (0.9.x). `_ask_live_backend` then asks: llama-swap —
`_probe_llama_swap` (`/running` → `_llama_swap_ready_id` → `/props?model=`, else `--ctx-size`); router —
`/props?model=<id>&autoload=false`. `_props_n_ctx` reads `n_ctx` / `default_generation_settings.n_ctx` (the
per-slot window, the same number as `meta.n_ctx`). Every failure returns `None` → tier 5.

**Tier 5 — what the backend advertises.** OWUI keeps each OpenAI-connection model's raw `/v1/models` row
under `__model__["openai"]` *and* spreads it at the top level of the model dict (`routers/openai.py`
`get_all_models`: `{**model, 'openai': model, 'urlIdx': idx}`). `_advertised_context` reads
`meta.n_ctx` (llama.cpp since PR ggml-org/llama.cpp#22683, 2026-05-08 — the per-slot window
`n_ctx_slot()`, capped by `n_ctx_train`; llama-swap when `capabilities.context` is configured,
`internal/server/api.go`) and `max_model_len` (vLLM `ModelCard`). Non-positive values are ignored (llama.cpp
router mode lists `n_ctx: 0` for an unloaded model). A workspace/preset model has no row of its own, so its
`info.base_model_id` row is read from `__request__.app.state.MODELS` (a dict or OWUI's `RedisDict`, both
with `.get`), guarded by `except Exception`. The value reflects OWUI's model list at the time it was fetched
(base-model cache), not a live query.

**The probe** (`_probe_context`) asks llama-swap `/running` first (and, since v2.6.0, `/props?model=` for the
called model when its row is `ready`); unless that yields a matched row, it asks
llama.cpp `/v1/models` (id or `aliases` → `meta.n_ctx`) and, unless *that* matches, `/props` (older builds;
named by `model_alias`, `model_path` or the GGUF file name). Each returns `(size, matched_id | None)` via
`_match_running`: a row matches when its id equals the called id or ends it after `.` (OWUI connection
`prefix_id`) or `/`; a single unmatched row is returned with `None`, several unmatched rows return nothing. A
matched row ranks above models.dev/static (tier 6), an unmatched one below them (tier 9).

### Design decisions (v2.6.0, issue #6)

Issues #6 and #14 were built as 2.7.0 and 2.8.0 but never released separately: both were folded into the
re-cut v2.6.0 (see the release note in `CLAUDE.md`). The two sections below keep their order of design.

- **Root cause, not symptom:** the probe was below the static table, so for every family the table knows it
  never ran; the fix reorders by *what the number means* — a running server's window beats a model's trained
  maximum — instead of adding a per-model map entry.
- **Backend-advertised size (tier 4) ranks above the probe:** it arrives with the request (no network) and is
  tied to the exact model OWUI called, so it has neither the probe's cost nor its identity ambiguity.
- **Fields:** `meta.n_ctx` + `max_model_len` only. Rejected: `context_length` (OpenRouter lists the
  provider's model maximum there, not a served setting — its meaning is too loose to outrank the tables).
- **Workspace models read `__request__.app.state.MODELS`** (OWUI internals, guarded). Accepted risk: the
  attribute may move in a future OWUI; the failure mode is falling back to the tables, never an error.
- **The probe is split by match, not moved wholesale:** `/props` and a single llama-swap row describe *a*
  loaded model, not necessarily the called one. Moving an unmatched result above the tables would stamp a
  local window on cloud models (GPT-4o showing 16k). Unmatched rows keep their pre-2.6.0 rank (last), so an
  alias setup that worked before still works.
- **Probe id matching tightened** (exact / `prefix.id` / `org/id`, no substring): once a match outranks the
  tables, a substring match (`qwen` in `qwen3-max`) becomes a wrong-number bug instead of a harmless fallback.
- **Superseded by issue #14 (same release):** "no auto-discovery of the backend URL from the OWUI connection"
  (`urlIdx`) — it would have silently added network calls to every configured provider. That reason is removed
  by detecting the backend from the listing row; see below.
- **Not fixed here:** the screenshot's `211ms · 23.7 t/s` next to 645 output tokens (5 tokens / 0.211 s =
  23.7 t/s) suggests the llama.cpp timings cover only the last round or chunk — OWUI's `merge_usage` keeps
  the last `predicted_ms`/`predicted_per_second` while summing tokens. Needs a debug payload to confirm.
  OWUI 0.12.5 stopped summing repeated usage chunks within one call (`update_usage_snapshot`), which
  may change these numbers; not re-checked.

### Design decisions (v2.6.0, issue #14)

- **Root cause:** llama.cpp's `--fit` (default on) picks the window at load time, so neither llama-swap's
  `/running` command (`--ctx-size` absent) nor its listing (`capabilities.context`, a config number) carries it;
  only the running llama-server knows, and llama-swap reaches it only through the model-dispatched
  `/props?model=` (a bare `/props` is refused). The reporter's patch (`/props?model=` on the valve URL) was the
  right endpoint but broke on an OWUI `prefix_id` and still needed the API key in a valve.
- **URL and key come from the OWUI connection** (owner's choice: reuse, don't duplicate). The URL valves stay
  as a manual fallback for backends not reached through a connection. Accepted risk: `get_openai_connection` /
  `app.state.config` are OWUI internals; failure only means falling back to the next tier.
- **On by default, but only for detected llama-swap / llama.cpp-router rows** (owner's choice). Detection from
  `owned_by` means cloud connections are never contacted — the privacy reason behind the issue #6 "no
  auto-discovery" decision does not apply. Rejected: an opt-in toggle (the reporter would have had to find it).
  Known gap: a connection with hand-typed `model_ids` has no listing row (`openai: {id}` only) → not detected.
- **Live beats listed** (owner's choice): tier 4 sits above tier 5, so a live `/props` answer wins over
  llama-swap's `capabilities.context`. A plain llama-server is not probed — its listing already is live.
- **Never trigger a load.** A model-dispatched request makes llama-swap start (and evict for) a model that is
  not running, and a llama.cpp router autoloads by default. llama-swap is asked `/props?model=` only when
  `/running` shows the model `ready`; the router is asked with `autoload=false`. Accepted residual race: a swap
  between the two requests (milliseconds, right after the model answered).
- **Key handling:** bearer only, and only for `auth_type` empty/`bearer` — session/OAuth/Entra tokens are
  per-user and are not reused; custom connection `headers` are not replayed. The URL and key never enter the
  debug payload; `model.live_backend` shows only the detected kind and listed id.
- **Cache hits only** (`connection:{urlIdx}:{id}`): a miss (model swapped out, auth refused) is asked again on
  the next response instead of pinning a wrong fallback for `context_probe_ttl`. Keyed by connection index so
  the same id on two connections cannot share an entry.
- **Out of scope:** Ollama connections (they send `num_ctx`, tier 2), LM Studio, and `/props?model=` for the
  `llamacpp_url` valve on a router (its `/v1/models` already lists a loaded model's `meta.n_ctx`).

### Context "used" — `_last_round_context` → `_resolve_context` (v2.7.0, issue #26)

The numerator of `📐` is `tokens["context_used"]` (filled by `_extract_tokens`), else `tokens["total"]`, else
`input + output`; `ctx["used_source"]` (`last_round` / `total` / `input+output`, `None` when nothing is known)
records which one, and `context_debug.used_source` shows it. `_last_round_context` returns
`prompt_tokens + completion_tokens` (falling back to `input_tokens` / `output_tokens` for a single round),
plus cache read/write when `input_has_cache` is false (Anthropic-native), or `None` when the provider reported
no tokens (the tiktoken path → `total`).

Design decisions:

- **Root cause:** one response with tool calls is several LLM requests, and OWUI's `merge_usage` sums
  `input/output/total_tokens` over them — the right number for `⬆︎`/`Σ`/cost (processed and billed), the
  wrong one for window occupancy, which is only the last request plus its answer. The plugin used the sum
  for both; reported as 4 rounds on an 8k window reading ~300%.
- **Source: `prompt_tokens` / `completion_tokens`.** Since OWUI 0.11.0 `merge_usage` rewrites them from
  the last round ("provider aliases keep the latest value"), and OWUI's own context indicator
  (`utils/context_compaction.py`) reads the same pair. No other per-round usage exists: neither `usage`
  nor the `output` array keeps one.
- **OWUI 0.10.x is knowingly not fixed:** there `prompt_tokens`/`completion_tokens` are in the summed
  `USAGE_TOKEN_KEYS`, so `context_used` equals the summed total — no regression, no improvement.
  Rejected: re-estimating the last request with tiktoken on 0.10.x (approximate, wrong for non-OpenAI
  tokenizers, for a version being phased out).
- **Anthropic-native cache is added back** (its `input` excludes cache); through OWUI 0.12.4 the
  top-level cache fields are in none of `merge_usage`'s summed sets, so they are last-round too and the
  sum stays consistent. **Since 0.12.5** those two fields are summed across calls, and no per-call value
  reaches the outlet (per-call usage only goes into the next request's tool messages). v2.10.0 (issue
  #39) adds the **per-call average** instead: the sum divided by the call count from the `request` hook,
  marked `≈` (`ctx["used_est"]`). `_summed_native_cache` detects the case: native cache plus an
  `incomplete` key, which 0.12.5's `merge_usage` writes (True or False) on every merge of several calls
  and no earlier version writes. Single-request turns and proxies that fold cache into `*_tokens_details`
  (LiteLLM) are unaffected; a 0.12.0-0.12.4 usage (last-call cache, no key) is left as is.
  Owner's choice among three: the average (runs a little low - later calls read a longer cached prefix -
  and lower when `incomplete` is True: the count then includes calls that sent no usage, and the
  middleware's `{**usage, "incomplete": True}` can leave one call's cache unsummed);
  rejected: keeping the sum with `≈` (the #26 symptom again: 200-300% on a free window) and dropping the
  cache with `≈` (what OWUI's own indicator does; a lower bound that can read 5% at a real 80% and miss
  the warning). Rejected too: counting calls from the `output` array (depends on item structure the
  hook makes unnecessary). Without a count (hook not called) the sum stays, with `≈`.
- **The other counters are untouched** (`⬆︎`, `⬇︎`, `Σ`, `🧮`, cost keep summing every round), so on
  a tool turn `⬆︎` can be far above `📐` — documented in the README rather than "aligned".
- Contributed in PR #27, released as 2.7.0 (owner's choice): 2.6.1 is skipped because a withdrawn
  release carried it; 2.7.0 had only sat in `main` for hours on 2026-09-15, never released.

### Cost — `_resolve_cost` (`:1429-1494`)

- `off` — nothing computed, fetched or shown.
- `auto` (default) — **only** `_native_cost(usage)`: the provider/proxy-reported cost that survives
  OWUI's `USAGE_COST_KEYS` merge (OpenRouter, LiteLLM). Never estimates, never touches the network.
- `estimate` — native first, else `_estimate_cost(tokens, price)` marked `≈`.
- **Cumulative** (`💰Σ`, `_cumulative_cost`): recomputed each turn by summing per-message `usage` over
  `body["messages"]` — deliberately NOT a module-level accumulator (survives restarts, follows the
  active branch on regenerate/edit). Suppressed when equal to the message cost. Caveat: historical
  messages without native cost are estimated at the *current* model's price (history carries no
  per-message model), hence the `≈`. Since v2.10.2 (issue #49) a turn with token counts but no cost (no
  native cost and no price) also marks the total `≈`, and `cost_debug.cumulative_unpriced_messages` counts
  such turns (`null` when the total was not computed); a turn without counters is skipped silently, as in
  `🧮`, so an unsaved chat (no history usage) does not mark it.
- Cost math honors cache semantics: OpenAI-style cache is a **subset** of input
  (`(input−cached)·in + cached·cache_read`), Anthropic-native cache is **additive on top**
  (`input·in + cache_read·rate + cache_write·rate`). See `_cache_and_fresh` below.

### Price — `_resolve_price` (`:1617-1635`)

`price_map` valve (substring, `_longest_key_match`) → live models.dev `api.json` (per-provider prices) →
`_STATIC_PRICES`; the last two match by `_price_key` (v2.10.2): the exact id, else the id with a provider
prefix cut off one at a time at `/` or at a `.` followed by a letter (`openai/x`, OWUI `prefix_id.x`,
`au.anthropic.x`), never by substring. `_STATIC_PRICES` is generated by `scripts/refresh_tables.py` (`make
tables`) between its `# BEGIN/END generated static prices` markers: first-party models.dev providers
(`VENDORS`), not deprecated, priced input and output, a context window, released in the last 4 months;
an id two vendors list keeps the first vendor's (owners are listed before hosts). Rates are models.dev's
base tier with its own `cache_read`/`cache_write` — so OpenAI entries carry `cache_write` too, which only
matters once the plugin reads OpenAI cache-write tokens (it does not; see the decisions below). Free local
hosts and resellers are out by construction (first-party only), which also keeps a `$0` Llama price out:
Meta's own API is free but the same ids are paid on Groq/Together.

`cost_debug.modelsdev` / `context_debug.modelsdev` (`_modelsdev_status`) give the last fetch of each live
table: `status` (`not_fetched`, `ok`, `empty`, `http <code>`, `error: <ExceptionType>`,
`aiohttp_unavailable`), `entries`, `age_s`. Both fetches share `_fetch_modelsdev`: 30 s total, 5 s to connect
(`_MODELSDEV_TIMEOUT_S`, `_MODELSDEV_CONNECT_TIMEOUT_S`; aiohttp's `connect` covers DNS, TCP and TLS,
`connector.py` in 3.14.5). `api.json` is ~6 MB, `models.json` ~0.5 MB (2026-11): the reporter's second
payload fetched context from `models.json` while the first one got no price from `api.json` under the old 5 s
total — the slow-link case. Owner's choice over a flat 10 s.

### Built-in prices and matching — design decisions (v2.10.2, issue #49)

- **Root cause of the report:** in the reporter's deployment the models.dev price fetch returned nothing
  (`price.source: static` although models.dev lists `gpt-6.1-terra`; the payload could not say why), and the
  hand-kept table had nothing newer than `gpt-5.5`, so no estimate. Two more defects showed on the way: a
  substring match turned a missing model into a confidently wrong price (`deepseek-v4-1-flash` → `deepseek-v4`,
  ~4x low; measured against live models.dev, the old 34-key table substring-matched 657 of 2593 ids and agreed
  on input/output rates with only 136, part of it legitimate host variance), and the live models.dev match
  fell back to a substring over ~4400 keys the same way.
- **Kept a small generated table, exact match (owner's choice, after a second opinion from Codex
  `gpt-6.1-sol`).** Rejected: removing the table (README promised an offline estimate; a major release for a
  fallback), keeping substring matching and refreshing (a treadmill that keeps the mispricing mechanism —
  what the reporter asked for). Codex also flagged the live substring fallback and the unmarked partial
  `💰Σ`; both are fixed here.
- **Window: 4 months of releases (owner's choice), knowingly.** Every model of the previous table fell out
  (`gpt-4o`, `o3`, `gpt-5.5`, `claude-opus-4-8`, `claude-sonnet-5`, ...): they are priced by models.dev or
  `price_map`. Rejected: 12 months (~120 rows), every non-deprecated model (~170 rows), a hand-picked list
  (the way the old table fell behind).
- **The prefix cut** keeps the matches that are the same model (an OWUI `prefix_id`, `org/`, a Bedrock region
  and vendor prefix — 240 such dotted pairs in models.dev are the same model); a `.` counts only before a
  letter so a version dot (`gpt-6.1`, `qwen3.8`) is not a cut. A dated snapshot (`gpt-6.1-terra-2026-10-01`)
  no longer matches its base id: accepted, `price_map` covers it.
- **The context table stays hand-written with family keys** (owner's choice): `fetch_context_from_modelsdev`
  is off by default for privacy, so it is the default source of `📐`, and a family key keeps future members
  covered. The script prints where it disagrees with models.dev; specialised variants (TTS, image, live,
  OCR) are left on their family size on purpose.
- **Not done:** reading `input_tokens_details.cache_write_tokens` / `prompt_tokens_details.cache_write_tokens`
  (in the reporter's payload, a subset of `input_tokens`; OWUI's own analytics reads it,
  `models/analytics_sessions.py`, v0.13.0). Whether OpenAI bills those tokens at models.dev's `cache_write`
  rate (1.25x input) is unverified, so they are still priced as input. Long-context tier prices
  (models.dev `tiers`) and picking the models.dev provider that matches the model's connection host (the
  first vendor wins) stay out too.

### Model identity — `_resolve_model_id` (`:387-407`)

`model["info"]["base_model_id"]` → `model["id"]` → `body["model"]`. Workspace/"agent" models thus
resolve context and price via the real underlying LLM, so one map entry covers every agent on it.

**Arena models are left on the arena wrapper on purpose (v2.9.1 decision, issue #38).** OWUI picks the
sub-model before inlet but builds the outlet's context from the arena wrapper, so `__model__` is the wrapper
and `body["model"]` the arena id; the model actually called is in `__metadata__["selected_model_id"]` (checked
in v0.12.5). The plugin does not read it (owner's choice): arena is a blind comparison and OWUI's UI never shows
the chosen model, while the stats line would reveal it directly (model name) or indirectly (window size, price).
So under an arena response the model metric shows the arena name and `📐`/`💰` stay empty unless a map entry
matches the arena id. Rejected: reading the sub-model for the metrics only (window and price still identify it);
an opt-in valve (not asked for).

### Matching semantics

`_longest_key_match`: case-insensitive substring, longest key wins (`gpt-4o` beats `gpt-4`) — used for
`_STATIC_CONTEXT_SIZES` and both user maps (`context_size_map`, `price_map`). `_modelsdev_match`: exact id →
bare last path segment (`openai/gpt-4o` → `gpt-4o`) → substring — used only for the live models.dev
context table. `_price_key` (v2.10.2): exact id → the id with a provider prefix cut off, never a substring —
used for the live models.dev prices and `_STATIC_PRICES` (see Price above). Classic failure: `claude-opus-4.8` (dot) does not substring-match key
`claude-opus-4-8` (dash); `matched_key: null` in the debug payload is the primary signal for this.

## Token extraction — `_extract_tokens` (`:1013-1072`)

- Key priority: `input_tokens` → `prompt_tokens` → `prompt_eval_count` (Ollama) → `prompt_n`
  (llama.cpp); analogous for output.
- **Details — `_turn_detail_num(usage, side, key)`** (v2.11.2, issue #62): reasoning, audio (in + out), cached and
  `cache_creation_tokens` are each the **larger** of the two detail families. See "Whole-turn details" below.
- **Cache — `_cache_and_fresh` (`:1103-1142`), the subtlest logic.** `native_anthropic` = top-level
  `cache_read_input_tokens`/`cache_creation_input_tokens` present AND no `*_tokens_details` cache
  keys → cache is *on top* of reported input. Otherwise (OpenAI, or a proxy that folded Anthropic
  cache into details) cache is a *subset*: `fresh_input = max(input − cached − cache_write, 0)`.
  Getting this wrong double-counts behind LiteLLM (fixed in v2.2.0). A detail key counts when it is
  present, **zero included**: until v2.9.1 an `or`-chain turned `cached_tokens: 0` into "absent", so a
  cache-write-only turn behind such a proxy read as native and counted the write twice (issue #38).
  One exception keeps the pre-2.9.1 reading: a zero detail beside a **positive** top-level read is an
  OpenAI-shaped skeleton, not a fold (a fold copies the read into the detail), so that shape stays native.
- `_compute_total` (`:1144-1158`): `fresh_input + cached + cache_write + output`.
- `context_used` (v2.7.0, `_last_round_context`): the last request's tokens for the `📐` numerator — see
  "Context used" above. Unlike `total`, it does not sum the rounds of a tool turn.
- **Running chat total — `_cumulative_tokens`** (v2.6.0, called at the end of `_extract_tokens`):
  fills `tokens["cumulative"]` / `tokens["cumulative_est"]`, rendered as `🧮` by
  `_render_tokens_total`. Past assistant turns: `_compute_total(_usage_token_bag(usage))`, i.e. the
  same cache-aware `Σ` each of them displayed; the current turn: the already-resolved `total` (so a
  tiktoken-estimated `Σ` counts as shown and sets `cumulative_est` → `≈`). Past turns without usage
  (and a current turn with no `total`) are counted in `messages_skipped_no_usage`, never re-estimated,
  so `messages_counted + messages_skipped_no_usage` equals the number of assistant messages. Also re-run by `_emit_debug` as
  `cumulative_tokens_debug`, so the debug provenance cannot drift from the displayed number.
- **tiktoken fallback** (`:1066-1101`): only when no API-reported tokens AND
  `fallback_to_tiktoken` AND tiktoken importable. `_message_text` (`:291-306`) prefers `content`,
  falls through to walking the structured `output` array (`_extract_output_text:268-288` — only
  `type=="message"` items; `reasoning` items excluded so they are not double-counted). Input is
  estimated over all non-assistant messages (or just the last user message).
- **Prefill timing (v2.11.0)** — `stream` runs before usage capture (verified against OWUI
  v0.13.0/v0.13.3) and records vLLM's matched new-token count and milliseconds in
  `__metadata__["_tud_prefill"]`. `request` clears it before **every** model call, including
  calls that later send no usage. The same metadata dict reaches outlet, so tool-turn token
  sums cannot be divided by one call's duration. The stream hook returns the original event,
  never changes usage, and catches all exceptions to keep OWUI from dropping the usage chunk.
  Native vLLM timing is scheduling-to-first-token (queue excluded); cache counts are subtracted
  only when known. llama.cpp's `prompt_n` / `prompt_ms` already describe new tokens; its native
  `prompt_per_second` is also accepted. Ollama prefill is intentionally not read: OWUI's count
  includes cache hits but its duration does not, and the separate cached count is not passed on.
  Incomplete llama.cpp usage is suppressed conservatively to avoid reusing stale timing.
  Missing/invalid/zero-compute rates are hidden. `_render_prefill` suppresses known counts below
  `prefill_min_tokens` (64 by default, 0 disables; rate-only reports are unaffected), and omits
  decimals at ≥1000 t/s. No wall-clock estimate or global metrics request is used.
- **Timing — `_resolve_timing` (`:1198+`)**: provider-reported wins (Ollama
  `eval_duration`/`response_token/s`, llama.cpp `predicted_ms`/`predicted_per_second`), else
  wall-clock marked `~`. Since v2.10.0 (issue #39) the wall clock starts at the **first model call**
  (`_tud_model_start` from the `request` hook, OWUI 0.11.2+), else at inlet as before, so RAG and web
  search are left out. Owner's choice: from the first call, not the last — tokens are summed over every
  round, so timing only the last round would inflate t/s on tool turns; the price is that tool execution
  between rounds counts as generation time.
- **Partial usage — `tokens["incomplete"]` (v2.10.0, issue #39)**: OWUI 0.12.5 writes `incomplete: true`
  when a call of the turn reported no input or output count (`merge_usage`, and the middleware's
  `{**usage, "incomplete": True}` for a later call with no usage). A Responses API stream cut by the token
  limit was one such call until OWUI 0.13.0, which reads the usage of `response.incomplete`. With counters present, every token
  counter renders with `≈` (`_approx`: `⬆︎`, `⬇︎`, `Σ`; `📐` via `context_est`; `🧮` via
  `cumulative_est`, also when a past turn carries the flag). Owner's choice: all token counters, not only
  the totals (`⬆︎`/`⬇︎` are the partial ones) and not debug-only. Cost is not marked: it is not a token
  counter, and an estimate already carries `≈`. Without counters the usage is "no usage" (tiktoken) as before.

### Chat token total — design decisions (v2.6.0)

Ported from the idea in fork `ArtyCooL/openwebui-token-usage-display@f73c618` and redesigned:

- **What is summed: the per-response `Σ` (cache included), not fresh-only input or output only.**
  The number is then verifiable by hand against the lines already on screen, and it matches what
  the provider processed. Rejected: excluding cache reads (no longer equals the sum of visible `Σ`,
  confusing); output only (says nothing about load/context).
- **It measures processed tokens, not chat size.** Every turn re-reads the history, so it grows
  roughly quadratically; the valve description says so to avoid confusion with `📐`.
- **On by default**, like `show_cumulative_cost` — the owner chose discoverability over an
  unchanged line (accepted risk: the `line-clamp-1` status line gets one item longer after the
  update).
- **Deduped against the message `Σ`**, like `💰Σ` against `💰`: no repeated number on the first turn
  or in unsaved chats.
- **Placed right after `total`** so all token counters stay grouped. Saved custom orders get it at
  the end (standard `display_order` semantics), noted in the CHANGELOG.
- **Key `tokens_total`, valve `show_cumulative_tokens`, bag keys `cumulative`/`cumulative_est`** —
  mirrors `cost_total` / `show_cumulative_cost` / `cost["cumulative"]`.
- **No re-estimation of history without usage**: unsaved chats carry no history usage at all, and
  re-tokenizing the whole history on every response would be quadratic.
- **The current turn comes from the resolved bag, not from `usage`** — the fork read only
  persisted usage, so a tiktoken-estimated current turn silently fell out of the sum.
- **Computed unconditionally** (not gated on the valve, unlike cumulative cost, whose gate exists to
  avoid a price fetch): it is a pure O(n) walk and the debug block needs it regardless.

## Module state

| Name | TTL | Purpose |
|---|---|---|
| `_request_timings` | self-cleaning | inlet→outlet wall clock; used entry popped, stale (>600s) purged on every call (`:1186-1194`) |
| `_ctx_size_cache` | `max(60, context_probe_ttl)` | resolved sizes for the modelsdev/static/probe tiers only |
| `_modelsdev_cache` | `modelsdev_ttl` (24h); `min(300, ttl)` on failure | live context table; `status`/`fetched_at` of the last fetch (debug) |
| `_modelsdev_prices_cache` | same | live price table; same fields |

`_STATIC_CONTEXT_SIZES` (hand-written family keys) and `_STATIC_PRICES` (generated) are offline tables from
models.dev, refreshed before every release with `make tables` (see Price above) — between releases they go
stale. All aiohttp fetchers catch broad `Exception` and degrade to `{}`/`None`.

## Debug payload — `_emit_debug` (`:1903+`)

- Ships as a `citation` event (copyable Markdown modal, persisted with the message) + stdout
  mirror, because the status line is `line-clamp-1` plain text under a toggle button and
  `content` is invisible when `output` is non-empty (see `docs/owui-map.md`, frontend constraints).
- **Provenance-first**: `source`/`matched_key`/rates come from the real resolvers
  (`_resolve_price`, `_context_size_for` return provenance), so debug can never drift from the
  actual logic. `matched_key: null` = table-matching miss, the #1 support diagnosis.
- **Sanitization is a whitelist, not a blacklist** (`_sanitize_model:1784-1823`): `__metadata__`
  carries the raw prompt (`user_message`), `user_id`, `session_id`, `chat_id` — raw dicts are
  never included. `llamacpp_url`/`llama_swap_url`/`openrouter_api_key` are masked `******` in the valves
  snapshot; the `balance` block carries no key or URL.
- Includes a `web_search` hint (server-side web citations detected via http(s)-host URL check) —
  flags that a provider's search surcharge may be billed outside `usage.cost`.
- v2.10.0 (issue #39): `model.capabilities` (`status_updates`, `citations`, `usage` from
  `info.meta.capabilities`, whitelisted; `null` = not set) and `model.loaded` (the listing's bool) for "nothing
  shows" reports; top-level `model_calls` (the `request` hook count, `null` when it never ran — then timing
  started at inlet); `context_debug.used_est`. A payload with 15 entries in each map plus OpenRouter
  `cost_details` measured 7.2k characters; OWUI's modal cuts at 10,000 behind "Show all", so no cap was
  added (README notes it; stdout stays complete).
- v2.10.2 (issue #49): `cost_debug.modelsdev` and `context_debug.modelsdev` (`{status, entries, age_s}` of the
  last models.dev fetch — a failed fetch used to look exactly like an unlisted model) and
  `cost_debug.cumulative_unpriced_messages`.

### Whole-turn details: the larger family — design decisions (v2.11.2, issue #62)

- **Root cause:** the plugin read `prompt_*`/`completion_tokens_details` first and the NOTE block called the order
  irrelevant, which held only while OWUI summed both families. 0.14.1 stopped doing that (`docs/owui-map.md`,
  "Usage details across model calls"). The 0.13.0 test had equal numbers in both families, so it passed in any
  order. Rule since then: **test data for a merged turn has different numbers in every call and family.**
- **Wider than the report** (`💾`, `🧠`): `🔊` was wrong too; `_cost_components` priced the earlier calls' cache as
  fresh input (about 9x too high on the reporter's numbers at `gpt-6.1-sol` prices), `💰Σ` with it; and a proxy
  that repeats the cache read at the top level looked Anthropic-native when the last call missed the cache, which
  doubled the cache in `Σ`/`🧮`/`📐`. No real sender of that last shape was found: LiteLLM always sends a write
  count next to it for Anthropic and Bedrock, and `null` instead of `0` for Gemini.
- **`max` of the two families.** Whatever version merged the usage, each family holds the sum of some of the turn's
  calls, so neither can exceed the real count and the larger one is the closest. A stored message does not say
  which version merged it, so no rule can tell the cases apart exactly. On 40,000 random turns through the real
  merge code of five versions it was never above the real count and never worse than the rules below.
- **Rejected:** `input_*`/`output_*` first, the other pair as fallback (the reporter's suggestion): wrong when a
  gateway sends a zero placeholder there, or when a turn mixes a Responses and a Chat Completions call on
  0.13.0-0.14.0. The same with a fallback on zero: still wrong for the mixed turn. Adding the families up: doubles
  every single-call Responses reply on 0.13.0+. Branching on the OWUI version: stored messages carry none.
- **Rejected: collecting each call's usage in the `stream` hook.** It would restore the sum OWUI loses on
  `input_tokens_details: null` and give `📐` the exact last-call cache for Anthropic-native usage (`≈` today). But
  it sees no non-streaming reply, no stored message and no usage from before a "Continue Response", so it becomes
  a second source of truth: the chat totals, recomputed from stored usage, would disagree with the line above
  them. Look again if a debug payload shows `≈` in `📐` far off; then collect only the last call's cache.
- **The `stream` hook still reads with `_detail_num`:** it sees one call's raw chunk.
- **Found on the way, not fixed here:** new-api sends `output_tokens: 0` beside a real `completion_tokens` (Claude;
  for Gemini `input_tokens: 0` as well). OWUI 0.12.5+ keeps the zero as measured, so `⬇︎` (`⬆︎`) reads 0. Taken
  from new-api's source and golden files, not from a live reply.

### Design decisions (v2.11.0, PR #51)

- **Per-call metadata, not usage or module-global state.** OWUI's request/stream/outlet hooks
  share a metadata dict in v0.13.0/v0.13.3. This isolates concurrent requests, keeps the last
  call's count/time paired, and leaves API chunks, persisted usage, and OWUI's usage tooltip
  unchanged. Rejected: custom `tud_prefill_*` usage fields (persisted/leaked to clients), and
  clearing them with nulls in the next usage chunk (a later call may send no usage at all).
- **Reset in `request`, fail open in `stream`.** The reset occurs before every tool round;
  a missing final usage chunk cannot resurrect the previous round's timing. An unexpected
  stream failure returns the original event because OWUI otherwise drops that chunk.
- **Only native llama.cpp/vLLM prefill.** No wall-time estimate or global throughput snapshot.
  Ollama is deliberately excluded: it counts cached+new prompt tokens against new-token time,
  and OWUI omits the cached count needed to correct it. Its existing generation-speed path stays.
- **Small-count threshold is a presentation choice.** Default 64 new tokens avoids reporting
  fixed per-request overhead as a throughput regression after a warm-cache hit. Admins can
  disable/tune it; rate-only reports cannot be thresholded without inventing a token count.
  High rates use whole t/s, smaller rates one decimal, to avoid distracting false precision.

## Edge-case catalog

Every guard, with its trigger, handling and covering test (`tests/test_usage_display.py`).

| Trigger | Handling | Code | Test |
|---|---|---|---|
| `UserValves.enabled=False` | outlet no-op | `:940-942` | `test_outlet_skips_when_user_disabled` |
| no `__event_emitter__` (raw API, no `chat_id`) / `channel:` chat (v2.9.1) | return before any resolver; `channel:` with `debug_mode` still runs for stdout | `_can_show` | `test_outlet_does_no_work_where_nothing_can_be_shown` |
| `prompt_tokens_details.cached_tokens: 0` + top-level `cache_creation_input_tokens` (v2.9.1) | detail dict present → cache is a subset, no double count | `_cache_and_fresh` | `test_cache_and_fresh_zero_cache_read_keeps_proxy_subset_semantics` |
| `incomplete: true` beside counters, current or past turn (OWUI 0.12.5, v2.10.0) | `≈` on `⬆︎` `⬇︎` `Σ` `📐`, and `🧮` | `_approx`, `_cumulative_tokens` | `test_outlet_marks_owui_0125_incomplete_usage_approximate` |
| multi-call Anthropic-native usage, cache summed (OWUI 0.12.5, v2.10.0) | `📐` adds cache / call count from the `request` hook, `≈`; no count → sum, `≈`; no `incomplete` key (≤0.12.4) → unchanged | `_last_round_context`, `_summed_native_cache` | `test_outlet_splits_summed_anthropic_native_cache_per_model_call` |
| `request` hook called (OWUI 0.11.2+) / never called | wall clock from the first model call / from inlet | `request`, `_resolve_wall_clock` | `test_request_hook_times_from_the_first_model_call` |
| outlet returns early (stats off, nowhere to show, no reply) (v2.9.1) | inlet timing entry still popped | `outlet` → `_resolve_wall_clock` | `test_outlet_releases_the_inlet_timing_entry_on_every_early_return` |
| any of the 7 background tasks | early return | `:945-955` | `test_outlet_skips_every_background_task_string` |
| empty `messages` / no assistant msg | early return | `:957-962` | `test_outlet_no_messages_or_no_assistant` |
| `usage` `None`/`{}`/non-numeric/negative | all-`None` bag, no crash | `:1036`, `:230-247` | `test_outlet_survives_malformed_usage` |
| `usage == {"incomplete": True}` (OWUI 0.12.5+: a streamed call reported no usage), current or past | read as no usage: tiktoken estimate, skipped by the chat totals | `_extract_tokens`, `_cumulative_tokens` | `test_outlet_reads_owui_0125_incomplete_usage_as_no_usage` |
| `NaN`/`±inf` in current or past `usage` (v2.6.0) | rejected by `_num` → field omitted, no `int()` crash | `_num` | `test_outlet_survives_non_finite_usage_in_history_and_current`, `test_num_rejects_bool_and_nonnumbers` |
| `Infinity` value in `context_size_map` | entry skipped (`OverflowError` caught) | `_context_size_map_table` | `test_context_size_map_table_skips_infinite_entry` |
| streaming: no `content`, text in `output` | content-first, fall through to output walk | `:291-306` | `test_message_text_prefers_content_then_output` |
| `output` malformed (non-list, non-dict items, non-str text) | items skipped / coerced | `:268-288` | `test_extract_output_text_*` (4 tests) |
| `reasoning` items in `output` | excluded from token estimate | `:278` | `test_extract_output_text_only_message_output_text` |
| tiktoken missing | fallback silently off | `:42-48, :309-312, :1067` | `test_count_tokens_tiktoken_unavailable` |
| unknown model for tiktoken | `cl100k_base` fallback | `:309-317` | (group A tiktoken tests) |
| aiohttp missing | all 3 fetchers short-circuit | `:50-57, :1317, :1345, :1658` | `test_*_aiohttp_unavailable_*` (3 tests) |
| models.dev fetch fails (ctx/price) | `{}` + short retry TTL `min(300, ttl)` | `:1309-1338, :1650-1671` | `test_modelsdev_*_network_error_*` |
| probe: llama-swap fails | falls back to llama.cpp `/v1/models` → `/props`; outer except → `None` | `_probe_context` | `test_probe_context_*` |
| `_resolve_context`/`_resolve_cost` raise | sentinel dicts, response survives | `:971-980` | `test_outlet_survives_network_resolver_exception` |
| malformed JSON in `context_size_map`/`price_map` | `{}`; bad entries dropped per-entry | `:1393-1416, :1637-1648` | `test_context_size_map_table_parsing`, `test_price_map_table_*` |
| map entry value `0` | skipped, falls through to auto sources | `:1274-1275` | `test_context_size_map_zero_value_falls_through` |
| user map vs live models.dev both match | user map wins (own tier, v2.5.1) | `:1268-1275` | `test_context_size_map_beats_modelsdev` |
| `num_ctx` non-positive / non-int | rejected | `:1265-1267` | `test_context_num_ctx_hint_rejected_when_not_positive` |
| workspace model | tables keyed on `base_model_id` | `:387-407` | `test_context_workspace_model_matches_via_base_model_id` |
| no `__model__` at all | falls back to `body["model"]` | `:405-406` | `test_outlet_falls_back_to_body_model_when_no_model_dict` |
| no ids for timing key | `fallback:{id(body)}` key | `:903` | `test_inlet_no_metadata_falls_back_to_id_keyed_entry` |
| module dict lost (restart) | key rebuilt from `chat_id:message_id`; popped after use | `:1181-1190` | `test_resolve_wall_clock_reconstructs_key_from_chat_and_message_id` |
| stale timing entries | purged >600s on every call | `:1191-1194` | `test_resolve_wall_clock_purges_stale_entries` |
| `wall_seconds == 0.0` | no div-by-zero (falsy guard) | `:1225-1226` | `test_resolve_timing_zero_wall_seconds_no_divide_by_zero` |
| provider-reported tps present | beats computed `output/seconds` | `:1214-1221` | `test_resolve_timing_ollama_reported_tps` |
| native vLLM prefill + cached tokens + queue wait | matched new-token count / scheduled-to-first-token time; original chunk unchanged | `stream`, `_resolve_prefill_timing` | `test_prefill_stream_to_outlet_excludes_cached_tokens_and_queue` |
| next tool call reports no usage at all | request clears metadata; old timing cannot reappear in retained/incomplete usage | `request`, `stream` | `test_prefill_new_tool_call_without_usage_cannot_reuse_previous_timing` |
| tool usage sums several calls | last call's count and duration stay paired | `_resolve_prefill_timing` | `test_prefill_last_tool_call_uses_its_own_count_not_merged_usage` |
| concurrent chats use one cached filter instance | timing isolated in each request's metadata | `stream` | `test_prefill_concurrent_request_metadata_is_isolated` |
| unexpected stream parsing failure | original final usage chunk returned, never dropped | `stream` exception guard | `test_prefill_stream_error_preserves_final_usage_chunk` |
| unknown backend, missing metadata, disabled valve | original chunk and usage unchanged; no custom persisted keys | `stream` | `test_prefill_unrecognized_provider_chunks_are_unchanged`, `test_prefill_disabled_or_missing_metadata_leaves_chunk_unchanged` |
| Ollama warm cache (8000 cached + 50 new in 50 ms) or old `tud_prefill_*` usage | prefill hidden; never use inflated count/rate or stale saved fields | `_resolve_prefill_timing` | `test_prefill_ollama_and_old_persisted_custom_fields_are_not_used` |
| llama.cpp prompt_n=1000, cache_n=8000 | only the 1000 new tokens counted | `_resolve_prefill_timing` | `test_prefill_llamacpp_counts_only_new_tokens` |
| missing vLLM cache count, malformed/non-finite timing, fully cached prompt | prefill hidden instead of estimated | `stream`, `_resolve_prefill_timing` | `test_prefill_missing_cache_detail_is_not_assumed_zero`, `test_prefill_invalid_or_fully_cached_measurement_is_hidden` |
| single output token, no inter-token latency | prefill still captured from native timing | `stream` | `test_prefill_single_output_token_has_no_inter_token_latency` |
| fewer than 64 new tokens or high t/s | configurable threshold hides tiny prefills; whole t/s above 1000 | `_render_prefill` | `test_render_prefill_minimum_new_token_count`, `test_render_prefill_precision` |
| proxy folds Anthropic cache into details | treated as subset (no double count) | `:1127-1134` | `test_cache_and_fresh_openai_subset` / `_anthropic_native_on_top` |
| tool turn merged by OWUI 0.14.1+: sums only in `input_*`/`output_tokens_details` (v2.11.2, #62) | the larger family; same line as for the turn merged by 0.14.0, cost and chat totals included | `_turn_detail_num` | `test_outlet_reads_whole_turn_details_whichever_family_owui_sums_them_into` |
| detail families that disagree, are zero, `null` or absent | larger one; a measured zero stays 0 | `_turn_detail_num` | `test_turn_detail_num_takes_the_larger_family` |
| non-streaming Responses usage with both detail families (OWUI 0.13.0) | never added up; one call and a merged two-call turn | `_cache_and_fresh`, `_extract_tokens` | `test_outlet_reads_owui_0130_responses_usage_with_both_detail_families_once` |
| `auto` mode, no native cost key | never estimates/fetches | `:1442-1446` | `test_resolve_cost_auto_no_native_key_never_estimates` |
| zero-value token bag | cost `None` | `:1583-1584` | `test_cost_components_zero_token_bag_returns_none` |
| price missing `input`+`output` rates | cost `None` | `:1561-1564` | `test_cost_components_none_price_or_no_rates` |
| cache rates missing | default to `input` rate | `:1567-1572` | `test_cost_components_cache_defaults_to_input_rate` |
| cost below `cost_min_display` | hidden | `:681, :698` | `test_render_cost_estimate_marker_and_threshold` |
| chat token total == message `Σ` | `🧮` suppressed | `_render_tokens_total` | `test_render_tokens_total_dedupes_and_marks_estimate` |
| `finish_reason` `length` (v2.8.0, OWUI 0.12.0+) or `incomplete` (v2.11.1, Responses API stream, OWUI 0.13.1+) | `✂️ truncated` right after `⬇︎` | `_render_finish` | `test_render_finish_flags_only_a_cut_off_answer`, `test_outlet_flags_truncated_response_next_to_output` |
| `finish_reason` `stop`/`tool_calls`/`content_filter`/`completed`/absent/non-string | nothing shown; debug reports it (`null` when absent) | `_render_finish`, `outlet` | `test_render_finish_flags_only_a_cut_off_answer`, `test_outlet_flags_truncated_response_next_to_output`, `test_outlet_debug_payload_reports_finish_reason` |
| a release narrows a valve type (OWUI 0.12+ would refuse the code save) | gate fails | `tests/test_valves_compat.py` | `test_stored_valves_of_every_release_validate_against_current`, `test_rejection_mirrors_owui_validate_valves` |
| compat test finds no release tags (shallow clone, archive) | fails in CI, skips locally | `_release_tags` | `test_release_tags_fail_in_ci_and_skip_locally` |
| tool/agent turn: `usage` merged over several requests (v2.7.0, #26) | `📐` uses the last request (`prompt_tokens + completion_tokens`, Anthropic-native cache added back) | `_last_round_context` | `test_outlet_context_reads_last_round_of_owui_merged_usage`, `test_last_round_context_helper`, `test_context_used_is_last_round_not_cross_round_sum` |
| OWUI 0.10.x merged usage (prompt/completion summed too) | `📐` keeps the summed total, as before | `_last_round_context` | `test_outlet_context_on_owui_010_merged_usage_stays_summed` |
| no per-request numbers (tiktoken estimate / hand-built bag) | `used` falls back to `total`, then `input+output`; `used_source` says which | `_resolve_context` | `test_context_used_falls_back_to_total_without_per_round_prompt` |
| past turns without/with malformed usage (unsaved chats) | skipped + counted in debug | `_cumulative_tokens` | `test_cumulative_tokens_skips_history_without_usage` |
| current turn tiktoken-estimated | included, `🧮 ≈` | `_cumulative_tokens` | `test_cumulative_tokens_estimated_current_turn_and_empty`, `test_outlet_chat_token_total_marks_estimated_current_turn` |
| cumulative == message cost | `💰Σ` suppressed | `:695-699` | `test_render_cost_total_dedupes_when_equal_to_message` |
| mixed native/estimated history | summed; `≈` if any estimated | `:1459-1479` | `test_resolve_cost_cumulative_mixes_native_and_estimated_messages` |
| a turn with tokens but no cost in the chat total (v2.10.2, #49) | `💰Σ ≈`, counted in `cumulative_unpriced_messages`; a turn without counters skipped silently | `_cumulative_cost` | `test_cumulative_cost_marks_a_total_that_misses_unpriced_turns` |
| model id related to a priced one (`deepseek-v4-1-flash` / `deepseek-v4`) (v2.10.2, #49) | no models.dev or built-in price; `price_map` still substring-matches | `_price_key` | `test_price_key_matches_whole_ids_never_families`, `test_resolve_price_modelsdev_no_longer_matches_a_family` |
| models.dev unreachable, model in the built-in table (v2.10.2, #49) | built-in price, `≈`; `cost_debug.modelsdev.status` says why | `_fetch_modelsdev`, `_modelsdev_status` | `test_outlet_issue_49_prices_from_the_table_when_modelsdev_fails_and_says_why`, `test_modelsdev_fetch_reports_why_it_failed` |
| malformed models.dev `api.json` | tolerant per-entry parse | `:1673-1704` | `test_parse_prices_malformed_input_yields_empty_map` |
| malformed llama-swap `/running` | regex miss → `None` | `:1376-1391` | `test_parse_llama_swap_malformed_input_returns_none` |
| several llama-swap models running (v2.6.0) | row matched to the called model id; no match → `None` → llama.cpp | `_parse_llama_swap` | `test_parse_llama_swap_picks_the_called_model_among_several`, `test_probe_context_llama_swap_unmatched_model_falls_back_to_llamacpp` |
| one llama-swap model, id differs (alias) | that row is used, flagged unmatched → ranked after the tables | `_parse_llama_swap` | `test_parse_llama_swap_single_row_is_used_despite_id_mismatch` |
| backend lists `meta.n_ctx` / `max_model_len` (v2.6.0) | beats models.dev/static/probe; uncached | `_backend_context_size` | `test_context_backend_n_ctx_beats_static_table`, `test_context_backend_vllm_max_model_len` |
| backend lists `n_ctx: 0` (llama.cpp router, unloaded) or malformed fields | ignored → next tier | `_advertised_context` | `test_context_backend_ignores_non_positive_and_malformed` |
| workspace model on a llama.cpp base | base row read from `__request__.app.state.MODELS` | `_backend_context_size` | `test_context_workspace_model_reads_backend_row_of_its_base_model`, `test_outlet_passes_request_for_workspace_backend_context` |
| model registry missing/raising | guarded → tables | `_backend_context_size` | `test_context_workspace_model_registry_failure_falls_through` |
| llama-swap model started with `--fit` (no `--ctx-size`) (v2.6.0) | `/props?model=` of the `ready` row | `_probe_llama_swap` | `test_probe_llama_swap_reads_fit_window_from_props_of_ready_model` |
| llama-swap row not `ready` | `/props` never asked (it would load the model); `--ctx-size` only | `_llama_swap_ready_id` | `test_probe_llama_swap_never_asks_props_for_a_model_that_is_not_ready`, `test_llama_swap_ready_id_needs_a_ready_matched_row` |
| llama-swap upstream without `/props` (vLLM) / `/props` error | falls back to `--ctx-size` | `_probe_llama_swap` | `test_probe_llama_swap_props_failure_falls_back_to_ctx_size` |
| model served by llama-swap via an OWUI connection (issue #14) | connection URL/key/prefix reused; live beats listed; hit cached, user map still wins | `_connection_context_size` | `test_connection_probe_llama_swap_uses_owui_url_key_and_prefix` |
| connection probe miss (model swapped out) | next tier; not cached | `_connection_context_size` | `test_connection_probe_miss_falls_through_to_listing_and_is_not_cached` |
| llama.cpp router, model not loaded | `autoload=false` refusal → next tier | `_ask_live_backend` | `test_connection_probe_llamacpp_router_never_autoloads` |
| workspace model / OWUI 0.9.x config / non-bearer auth | base entry; `app.state.config`; no key sent | `_owui_connection` | `test_connection_probe_workspace_model_on_owui_09_config_without_bearer` |
| connection lookup raises/junk, cloud row, bool `urlIdx`, aiohttp missing | no request at all / next tier | `_live_backend`, `_connection_context_size` | `test_connection_probe_degrades_silently`, `test_live_backend_detects_only_llama_swap_and_llamacpp_router` |
| probe row matched vs unmatched | matched outranks the tables, unmatched ranks after them | `_automatic_context_size` | `test_context_matched_probe_beats_tables_unmatched_loses` |
| short local id vs longer cloud id (`qwen` / `qwen3-max`) | no match (no substring) | `_match_running` | `test_parse_llama_swap_no_loose_substring_match` |
| llama.cpp `/v1/models` lacks `meta.n_ctx` (pre-May-2026) | `/props`, matched by alias / GGUF name | `_probe_llamacpp` | `test_probe_context_llamacpp_old_build_matches_via_props`, `test_parse_llamacpp_props_names_the_loaded_model` |
| llama.cpp `/v1/models` or `/props` down | the other endpoint's result is kept | `_probe_llamacpp` | `test_probe_context_llamacpp_unmatched_*` |
| `display_order` unknown/dup/empty | ignored+debug / dedup / default | `:432-458` | `test_normalize_order_dedups_and_flags_unknown` |
| reasoning/cached/audio == 0 | hidden (truthiness); context `used=0` still renders | `:597-636` | `test_render_reasoning_hidden_when_zero_or_none`, `test_render_context` |
| only `source` parts rendered | whole line suppressed | `:1734-1735` | (build_stats tests) |
| `show_balance` off (default) | no request, `status: off` | `_resolve_balance` | `test_balance_is_off_by_default_and_asks_nothing` |
| model on an openrouter.ai connection (v2.9.0, #36) | that connection's bearer key → `/credits`; asked every response | `_resolve_balance` | `test_balance_reuses_the_openrouter_connection_key_on_every_response` |
| `openrouter_api_key` set (stray whitespace stripped) | valve key wins | `_resolve_balance` | `test_balance_valve_key_beats_the_connection_key` |
| workspace model on an OpenRouter base | base entry's `urlIdx` | `_openrouter_connection` | `test_balance_workspace_model_finds_the_connection_of_its_base_model` |
| other provider, proxy URL mentioning openrouter.ai, no/bool `urlIdx`, lookup raising | `not_openrouter`, no request even with a valve key | `_openrouter_connection` | `test_balance_never_sends_a_key_for_a_model_not_served_by_openrouter` |
| OpenRouter behind a proxy | `balance_on_every_model` + valve key, connection not looked up | `_resolve_balance` | `test_balance_on_every_model_serves_openrouter_behind_a_proxy` |
| viewer not an admin / no role | `admins_only`, no request, unless `balance_for_all_users` | `_resolve_balance` | `test_balance_is_shown_to_admins_only_unless_widened` |
| OpenRouter connection without a bearer key | `no_key`, no request | `_resolve_balance` | `test_balance_needs_a_bearer_key_on_the_connection` |
| `/credits` refuses / errors / junk / below zero / aiohttp missing | `error <code>: <message>`, `error: <Type>`, `malformed_response`, signed value, `aiohttp_unavailable` | `_fetch_openrouter_balance`, `_render_balance` | `test_fetch_openrouter_balance_reports_why_it_failed`, `test_render_balance_signs_a_negative_balance` |
| balance resolver raises | no `💳`, response survives | `outlet` | `test_outlet_survives_a_balance_resolver_bug` |
| end to end | `💳` right after `💰Σ`; key masked, never in debug | `outlet`, `_valves_snapshot` | `test_outlet_shows_balance_after_chat_cost_and_keeps_the_key_out_of_debug` |
| `valves.model_dump()` raises | `{}` snapshot | `:1825-1830` | `test_valves_snapshot_returns_empty_dict_on_dump_failure` |
| debug `json.dumps` raises | error-string fallback | `:1940-1943` | `test_emit_debug_json_dumps_failure_falls_back_to_error_string` |
| secret-bearing model/metadata dicts | whitelist copy-out only | `:1784-1823` | `test_sanitize_model_whitelist_only_no_secrets` |
| RAG/file sources in web-search detect | non-http sources excluded | `:1836-1878` | `test_web_search_debug_ignores_non_web_sources` |

Not handled by design: non-persistent chats (`temporary:` at 0.11.x and legacy `local:`) are not
branched on — the plugin works purely on what inlet/outlet receive, persistence differences don't affect
it. `channel:` is the one exception (v2.9.1): not for persistence, but because its emitter discards the
plugin's events (`_can_show`).

**Not detectable from inside the plugin's own logic — the #1 "it runs but nothing shows" cause.**
OWUI's frontend gates the whole status line on the model's **Status Updates** capability and the
debug citation on **Citations** (`ResponseMessage.svelte:683,882`). With either off, the plugin
emits normally, the backend persists normally, and the user sees nothing — only the stdout
`[TUD debug]` mirror survives. Workspace/preset models are the ones affected (they store an
explicit `info.meta.capabilities`; plain connection models have no `info` and default to on).
`__model__["info"]["meta"]["capabilities"]` **is** readable in outlet, so the debug payload shows it
as `model.capabilities` (since v2.10.0) — but only where the citation itself can render, i.e. with
Citations on; with it off, the stdout copy carries it. See `docs/owui-map.md` → frontend constraints.
