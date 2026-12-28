# Open WebUI source map (maintainer reference)

A navigation map of the Open WebUI codebase covering everything this plugin depends on: the filter
machinery, the request lifecycle, usage normalization, persistence, events, and the frontend pieces
that constrain the plugin's UX. Paths are relative to the Open WebUI repo root.

**Verified against Open WebUI `v0.11.0`** (commit `01f4282f1`) plus a diff check of `v0.11.0...v0.11.1`
(released 2026-08-25): the one mechanism below that changed in `v0.11.1` is `normalize_usage`, which since then
adds llama.cpp's `cache_n` to `prompt_n` for `input_tokens` (missed by that check, found in 2026-12). A diff check of
`v0.11.4...v0.12.0` (released 2026-10-10) re-walked every mechanism below; what moved is listed
under "What changed in v0.12.0", and the line numbers cited elsewhere are still those of v0.11.0. A
`v0.12.0...v0.12.5` diff (released 2026-10-29, so it covers 0.12.1-0.12.4 too) re-checked the files the
plugin reads; what moved is under "What changed in v0.12.1-v0.12.5". A `v0.12.5...v0.13.0` diff
(released 2026-11-03) re-walked every mechanism below; what moved is under "What changed in v0.13.0". Of
`v0.13.3...v0.14.3` (released 2026-12-18) only selected paths were checked: "Usage details across model calls".
OWUI internals shift between versions — before relying on any claim, re-check it against a current
checkout (the local clone path and freshness-check commands live in `CLAUDE.local.md`).

## Usage details across model calls (v0.14.1-v0.14.3)

Checked for issue #62 in `v0.14.3` (2026-12-18, the latest release), with the real `utils/response.py` of ten
releases from v0.10.2 on run through the plugin. Not a re-walk of this map.

**Since v0.14.1 (`800d01eb`, OWUI issue #36023) the two detail families mean different things after a merge of
several calls** (`utils/response.py:112-164`, `merge_usage`):

| Family | Through v0.14.0 | Since v0.14.1 |
|---|---|---|
| `input_tokens_details`, `output_tokens_details` | sum over the calls that sent it | **whole-turn sum**; a call without it is read from its alias |
| `prompt_tokens_details`, `completion_tokens_details` | sum over the calls that sent it | **the last call's**, removed when the last call sent none |

- Deliberate and in the release notes: the aliases now match `prompt_tokens`/`completion_tokens`, which have been
  the last call's since 0.11.0. A single call's usage is stored as sent, so both readings agree there.
- `input_tokens_details: null` defeats it: `record.get(canonical, record.get(alias))` returns the `null`, so
  nothing is summed and only the last call's alias is left. new-api sends that key as `null` (no `omitempty` in
  `relaykit/dto/openai_response.go`, seen in its golden files). No whole-turn count reaches the outlet then.
- A merge also happens outside the tool loop: "Continue Response" and a resumed tool approval start from the
  stored usage (`utils/middleware.py:5145`; non-streaming `:4684-4688`).
- Unchanged: the token, cost and top-level Anthropic cache sums, the `incomplete` key, and OWUI's own order in
  `models/analytics_sessions.py:99-108` (`input_tokens_details` before `prompt_tokens_details`).

Also looked at in v0.14.3, nothing that breaks the plugin: `utils/filter.py` (stream filters skip a router's
`selected_model_id` event), `outlet_filter_handler` (`info` is now rebuilt from `usage` when absent), the order
stream filter → usage capture, one `__metadata__` dict from `request` to outlet, `status`/`citation` persistence,
the `status_updates`/`citations` render gates, `get_openai_connection`. **Since v0.14.0 function hooks must be
`async def`** (`utils/plugin.py`: plain ones are converted on load or refused); the plugin's four are. Pins:
pydantic `2.13.4`, aiohttp `3.14.5` (both unchanged).

Unreleased (`dev`, 2026-12-27, `d69601cb8`): Ollama's `prompt_eval_cached_count` will arrive as `cached_tokens` in
both detail families. `💾` will then show for native Ollama, and the reason Ollama prefill is not displayed (no
cached count) has to be looked at again.

## Prefill hook contract (v0.13.0 and v0.13.3, PR #51)

The additional prefill path was checked directly against these release tags (selected files,
not a blanket re-verification of this entire map): `v0.13.0` (`c38885a1a737`) and `v0.13.3`
(`b0e6098e9409`). The references below are **v0.13.3** line numbers under
`backend/open_webui/` unless a frontend path is given. The same ordering, object identity,
and usage-conversion behavior were checked in v0.13.0. Extracted copies of the actual
`get_filter_params`, `run_filter_handler`, normalization, snapshot and merge helpers were
also executed with the plugin's request → stream → outlet sequence; both versions preserved
metadata identity and left the serialized chunk/usage unchanged.

| Contract | Source anchor | Plugin consequence |
|---|---|---|
| `get_filter_params` supplies `event` to stream hooks and forwards declared dunder parameters by reference | `utils/filter.py:135-145`; `run_filter_handler:161-164` awaits the hook | Declare `stream(event, __metadata__)`; return the original event object |
| The request hook gets the payload's metadata; `process_chat_payload` returns that dict without copying it | `utils/middleware.py:2219-2227, 2980-2989, 3050` | Reset the prefill record before each model call, not on a later usage event |
| The caller carries that metadata into the response context | `main.py:1694-1711` (`process_chat_payload`, `build_chat_response_context`, `ctx.update`) | Request/stream/outlet can share ephemeral measurement state |
| Stream/outlet extra parameters use `ctx['metadata']` | `utils/middleware.py:4293, 4302-4311, 4933`; outlet parameters at `:4001-4008` | No module-global per-chat cache or custom provider usage keys |
| Stream filters run **before** usage capture | `utils/middleware.py:4974-4982`, then usage+llama.cpp timings at `:5103-5108` | Read top-level native vLLM metrics while present; never edit the chunk |
| Unexpected stream exceptions skip the chunk | `utils/middleware.py:5637-5644` (`except Exception` → `continue`) | Catch `Exception` and return the original event, especially for final usage chunks |
| Raw-API filters run before serialized chunks are returned | `utils/middleware.py:6638, 6672-6676` | Usage mutations would also leak into external clients; metadata avoids this |
| Unknown usage keys survive normalization, snapshots and multi-call merging | `utils/response.py:22-48, 103-159` | No `tud_prefill_*` fields: they would persist and a no-usage round could retain them |
| OWUI's usage tooltip serializes the entire usage dict | `src/lib/components/chat/Messages/ResponseMessage.svelte:1233` | Extra usage fields are user-visible, not private plugin storage |
| Ollama's cached-count field is not passed through, and OWUI computes its rate from `prompt_eval_count` | `utils/response.py:178-233`, especially `:205-213` | Ignore Ollama prefill counts, durations and `prompt_token/s`; its generated-token timing is unchanged |

Current Ollama's llama-server backend computes prompt evaluation count as `CacheN + PromptN`
(`llm/llama_server.go`, `llamaServerTimings.promptEvalCount`), while prompt duration is only
new-token `prompt_ms`. Thus 8000 cached + 50 new tokens in 50 ms become OWUI's **161000 t/s**,
not the roughly **1000 t/s** new-token rate. Without the dropped cached count there is no safe
correction. llama.cpp's native `prompt_n` excludes `cache_n` and can be paired with `prompt_ms`.

The plugin stores a vLLM record only when its own `request` hook has stamped the shared metadata.
Older OWUI paths without that hook, no shared metadata, missing cache details, invalid timing,
and a later tool call that sends no usage all hide vLLM prefill. Legacy `tud_prefill_*` keys already
present in chat history are ignored, not rewritten or deleted. Non-streaming vLLM top-level metrics
are not currently available in outlet usage; no wall-clock estimate is substituted.

## Responses API stream `finish_reason` (v0.13.1-v0.13.3)

One finding from the `v0.13.0...v0.13.3` diff, checked on its own (not a re-walk of this map; the rest of
that diff is not checked yet). Since **v0.13.1** (commit `d87837372`) the streaming handler sets
`finish_reason` for Responses API events too (`utils/middleware.py:5008-5011` in v0.13.3): OWUI's own value
`incomplete` when the stream ends on `response.incomplete`, `response.failed` or an `error` event, and the
response's final `status` (`completed`) on `response.completed`. It reaches the outlet on the current message
like the Chat Completions value (`ctx['assistant_message']`, `:6555`; outlet body `:3984`), still from the last
model call (`finish_reason = None` at the start of every round, `:4827`). `incomplete_details.reason`
(token limit vs content filter) is not kept on this path; only the non-streaming converter reads it
(`utils/response.py:244-248`, unchanged). The raw-API path (`update_assistant_message_from_stream`) sets no
`finish_reason` for `response.*` events. The plugin flags `incomplete` like `length` since v2.11.1.

## What changed in v0.13.0 (plugin-relevant)

Checked against `v0.12.5...v0.13.0` (2026-11-03, issue #42). Nothing here breaks the plugin. The usage core
in `utils/response.py` (`usage_counter`, `normalize_usage`, `merge_usage`, `update_usage_snapshot`, the
`USAGE_*` key sets, how `incomplete` is written) did not change; what moved is on the Responses API path,
around temporary chats and in context compaction. `utils/filter.py` and `utils/plugin.py` changed only in
comments (plus `Tools.get_tools(active_only=True)` when installing tool requirements); `utils/valves.py` did
not change.

1. **Non-streaming Responses API replies carry a real `finish_reason`.** `routers/openai.py:1398` sets
   `get_responses_finish_reason(response, bool(tool_calls))` (`utils/response.py:244-248`): `length` for
   `status: incomplete` (`content_filter` when `incomplete_details.reason` says so), else `tool_calls`/`stop`.
   In 0.12.5 it was always `'tool_calls' if tool_calls else 'stop'`. The plugin's `✂️` now shows on this path.
   Responses **streams** on the chat path still set none (`middleware.py:4905-4917`, usage only).
2. **Non-streaming Responses usage carries both key families.** `routers/openai.py:1401` passes it through
   `convert_responses_usage_to_chat_completions` (`utils/response.py:235-241`): `normalize_usage`, then
   `input_tokens`/`input_tokens_details`/`output_tokens`/`output_tokens_details` are copied to
   `prompt_tokens`/`prompt_tokens_details`/`completion_tokens`/`completion_tokens_details`. `merge_usage` sums
   each detail dict on its own, so after a tool turn both copies hold the same sums (**until 0.14.1**, see
   "Usage details across model calls"). In 0.12.5 the raw Responses shape went to the middleware as is. The
   plugin never adds the two families up, so nothing is counted twice (`test_outlet_reads_owui_0130_responses_usage_with_both_detail_families_once`).
3. **A truncated Responses stream keeps its usage.** `handle_responses_streaming_event` handles
   `response.incomplete` like `response.completed` (`utils/response.py:838`, PR #33619). Before, a stream cut
   by the token limit or a content filter reported no usage and left `{'incomplete': True}` (tiktoken `≈` in
   the plugin); now its counters are provider-real.
4. **Temporary-chat events go to the owner session only.** `socket/main.py:1635-1640` sends the events of a
   `temporary:` chat to the socket session that owns it and drops them silently when that session is gone;
   0.12.5 sent them to the room `user:{user_id}` (every tab). A request without a live owner session is
   refused with 404 before any filter runs (`main.py:1303-1313`). Temporary ids may now be
   `temporary:<sid>[:<uuid>]`; `is_saved_chat_id` and the prefixes are unchanged.
5. **Side chats** (`/side`, `/btw`; `src/lib/components/chat/ChatTabs/SideChat.svelte`, behind the
   `chat.side_chat` permission) are temporary chats with a normal streaming completion, so filters run. The
   side chat handles `status` and `citation` itself and renders through the same `ResponseMessage` gates, so
   the stats line and the debug citation show there. As in every unsaved chat, past messages carry no
   `usage` (`🧮`/`💰Σ` count only the current turn).
6. **Cache-replay compaction runs only without Function filters.** New: the summary call can replay the chat
   request so the provider reads the history from its prompt cache (`utils/context_compaction.py:471-506`,
   needs a non-empty `form_data`, `:473`). At turn start, with any Function filter (or pipe, pipeline,
   resumed tool call) OWUI compacts before inlet with `form_data=None` (`middleware.py:2191-2213`), as in
   0.12.5; only without filters is compaction deferred until after the `request` hook (`:3001-3044`). In the
   tool loop `summary_form_data` stays `None` when filters exist (`:6033-6037`). So with this plugin attached
   OWUI compacts the 0.12.5 way, the replayed summary never happens, and the plugin's timing and call count
   are unaffected (the summary is still a separate task call with no filters and no `request` hook).
7. **The status line sits under an overlay button**, no longer inside one: `StatusHistory.svelte:33-45` puts
   a full-size `absolute inset-0` `<button>` over a `pointer-events-none` wrapper holding `StatusItem`.
   `StatusItem.svelte` did not change: still plain text, `line-clamp-1` collapsed.
8. **Renames** the docs used to cite: `convert_ollama_usage_to_openai` → `convert_ollama_usage_to_chat_completions`
   (`utils/response.py:178`), `openai_chat_*_template` → `chat_completion_*_template` (`utils/misc.py:778-818`),
   and the other Ollama converters (`*_ollama_*_to_chat_completions`). The plugin imports none of them.
9. The default `CHAT_RESPONSE_MAX_TOOL_CALL_ITERATIONS` went from 256 to 1024 (`env.py:1085-1091`), so a tool
   turn can merge usage over more calls.
10. Unchanged and re-checked: the inlet/`request`/outlet call sites and their kwargs (`request` at
    `middleware.py:2988, 3216, 6089, 6305`), the same `__metadata__` dict from `request` to outlet,
    `outlet_filter_handler` (`:3769`, no diff hunk: body shape, `finish_reason` on the current message, saved
    vs unsaved history), end-of-stream order (`:6377-6393`), no emitter without `chat_id` + `message_id`
    (`:3049-3064`) — the new raw-API stream wrapper `convert_responses_stream_to_chat_completions` sits on
    that no-emitter branch (`if event_emitter:` `:4192`, else `:6444`); `channel:` emitter dropping
    `status`/`citation` (`socket/main.py:1490`), the `TASKS` enum, the listing row and `urlIdx`
    (`routers/openai.py:748-756`), `get_openai_connection(idx)` (`:249-254`), `auth_type` values,
    `app.state.MODELS` `.get`, `public_model_params()`, `num_ctx` → `options` for Ollama
    (`utils/payload.py:136-137`), the render gates (`ResponseMessage.svelte:728, 950`), the `citation`
    persistence rule (`socket/main.py:1774-1776`), `validate_valves`, the frontmatter regex
    (`utils/plugin.py:160`), the password valve input, the client-side version check. Automations run the
    plugin in a saved chat; sub-agents run in their own chat on their own model and do not merge into the
    parent's usage; inbox, comments, MCP apps and terminals never call the chat pipeline. OWUI's own context
    indicator (`src/lib/utils/contextUsage.ts`, a refactor) still exposes no real context window. Pins:
    pydantic `2.13.4`, aiohttp `3.14.5` (both unchanged).

## What changed in v0.12.1-v0.12.5 (plugin-relevant)

Checked against `v0.12.0...v0.12.5` (2026-11-03) in `utils/response.py`, `utils/middleware.py`,
`routers/openai.py`, `socket/main.py`, `utils/misc.py`, `models/chat_messages.py` and the status/response
components; the release each item first appears in is given. `utils/filter.py`, `utils/plugin.py` and
`utils/valves.py` did not change.

1. **Anthropic cache is summed across model calls (0.12.5).** `USAGE_TOKEN_KEYS` now holds
   `cache_read_input_tokens` and `cache_creation_input_tokens` (`utils/response.py:48-54`), so on a tool
   turn they cover every round, like `input_tokens`. **This breaks an assumption of the plugin's `📐`**:
   `_last_round_context` adds Anthropic-native cache back to the last round's `prompt + completion`,
   expecting last-round cache — on 0.12.5 it adds the whole turn's cache and over-counts. Known gap, not
   fixed yet. `Σ`, `🧮` and the cost estimate become consistent (summed input with summed cache).
2. **Usage within one model call is a snapshot (0.12.5).** New `update_usage_snapshot`
   (`utils/response.py:149-157`) overlays repeated usage chunks of one provider call and recomputes
   `total_tokens = input + output`; `merge_usage` now runs only across calls (`middleware.py:4914-4917,
   4959-4960`; `update_assistant_message_from_stream:3476,3482`). In 0.12.0 every usage/timings chunk went
   through `merge_usage`, so a stream that repeated usage was over-counted; numbers can be lower now.
3. **The normalized triple is no longer guaranteed (0.12.5).** `normalize_usage` (`:21-47`) keeps measured
   zero apart from missing: an input/output/total counter with no valid source is left out instead of
   becoming 0, and `usage_counter` (`:11-18`) drops bool, negative and non-integer values (also from
   `prompt_tokens`/`completion_tokens`). `merge_usage` sets `incomplete: True` when a call lacked input or
   output (`:117-123`), and a streamed call that reported no usage leaves `usage = {'incomplete': True}`
   (`middleware.py:5603`) — a truthy dict without counters, on the current message and persisted on past
   ones. The plugin reads it as "no usage" (tiktoken estimate, skipped by the chat totals). OWUI's own usage
   tooltip hides such a usage too (`ResponseMessage.svelte:1208`).
4. **`prompt_tokens`/`completion_tokens` come from the incoming call's `input_tokens`/`output_tokens`**
   (`:141-144`), and only when that key is present — still the latest call's size.
5. **Persisted usage is the caller's snapshot (0.12.5).** `models/chat_messages.py:_apply` stores the
   incoming usage as given (`:279-281`) instead of merging it with the stored one; it is normalized on save.
6. **A context-compaction marker in `output` (0.12.1).** When compaction runs between tool rounds,
   `{'type': 'open_webui:context_compaction', 'id', 'call_id', 'summary'}` is appended to the message's
   `output` (`middleware.py:6046`), so the turn's persisted `output` records it. `get_output_text` reads only
   `type == "message"` items, and so does the plugin's text walk.
7. **The status line wraps when expanded (0.12.4).** `StatusItem.svelte` takes a `clamp` prop (default
   true): `StatusHistory.svelte` passes `clamp={!showHistory || history.length > 1}` to the top item and
   `clamp={false}` to the expanded list, so collapsed it is still one line, expanded it shows in full. Still
   plain text.
8. Unchanged and re-checked: `outlet_filter_handler` (byte-identical; body shape, `finish_reason` on the
   current message, saved vs unsaved history, dunder kwargs), end-of-stream order (`chat:completion` done →
   outlet → `background_tasks_handler`, `:6371-6387`), `USAGE_COST_KEYS` and the deep-summed
   `*_tokens_details`, last-wins durations/timings and `cost_details`, `get_openai_connection(idx)` and the
   listing row (`routers/openai.py:255-260, 750-761`), the `info` mirror (`chat_messages.py:440-441`),
   append-only `statusHistory` and the `citation` persistence rule (`socket/main.py:1680-1684, 1749-1764`),
   `get_output_text`, the `status_updates`/`citations` render gates (`ResponseMessage.svelte:727, 944`).
   Pins: pydantic `2.13.4` (unchanged), aiohttp `3.14.3 → 3.14.5`.

## What changed in v0.12.0 (plugin-relevant)

Checked file by file against `v0.11.4...v0.12.0` (2026-10). Nothing here breaks the plugin; items
1–2 are new data or constraints, the rest is context.

1. **The current outlet message carries `finish_reason`** (`#32079`). `outlet_filter_handler` adds
   `ctx['assistant_message']['finish_reason']` to the message whose id is the current `message_id`.
   It is the value from the **last** model call of the turn (`stream_body_handler` runs once per tool
   round and each round's final chunk overwrites it), taken from the chunk's `choices` (`choices[0]` on
   the main path; the raw-API stream path loops over all choices). Where it comes from:
   - **provider-real** for Chat Completions streaming and non-streaming replies, for Ollama
     (`done_reason` now maps to it, so a token-limit cut reports `length`), and for pipes that return a
     `StreamingResponse` or a dict (passed through, `functions.py:293-298,332-333`);
   - **synthesized, never `length`**: other pipes get a closing chunk with `stop`
     (`functions.py:318-319`) or `tool_calls`/`stop` from `openai_chat_completion_message_template`
     (`chat_completion_message_template` since 0.13.0); non-streaming Responses API replies get
     `tool_calls`/`stop` (`routers/openai.py:1399`) — **until 0.13.0**, which reads the response status
     and can report `length` (see "What changed in v0.13.0");
   - **absent** for Responses API streams (`response.*` events `continue` before the `choices` loop) —
     **until 0.13.1**, which sets OWUI's own `incomplete` or the final status (see "Responses API stream
     `finish_reason` (v0.13.1-v0.13.3)").

   It is **never persisted** — past messages never have it. A turn can end on `tool_calls` when it is
   paused for approval or stopped at the tool-call iteration limit.
2. **Saving function code validates the stored valves** (`utils/valves.py:validate_valves`, called from
   `models/functions.py` on insert/update/version restore). The *function instance* (`Filter()`) is
   passed, so the nested `Valves` is found; the stored values minus `None` are fed to `Valves(**…)`.
   Any error but `missing` is an HTTP 400 "Current Valves are incompatible with this code" — the admin
   cannot save the new version. Unknown (removed) keys pass (pydantic ignores extras by default). The
   same check guards a rollback: history snapshots carry no valves (`models/function_history.py`), so
   restoring an older version validates today's stored valves against the older code.
3. **The loader was rewritten** (`utils/plugin.py`). Module names are `function_<id>_<uuid>`, the module
   is popped from `sys.modules` in `finally` and re-registered (`set_function_module_in_cache`) only
   after a successful load; `replace_imports` no longer writes the rewritten source back to the DB; the
   force-deactivate on a load error moved from the loader to `get_function_module_from_cache`.
4. **`ENABLE_FUNCTIONS` gates filters**, `ENABLE_PLUGINS` stays the master switch over it,
   `ENABLE_TOOLS` and `ENABLE_TOOL_SERVERS` (`env.py`: `ENABLE_FUNCTIONS = ENABLE_PLUGINS and …`).
5. **`__model__["info"]["params"]` is no longer deleted** but replaced by `public_model_params()`:
   only `model_controls` survives (the new "Model controls" knobs: each control's `label`,
   `description`, `default`, `display` and its options' labels), or `{}`. Generation
   params (`num_ctx`, temperature, system prompt) stay hidden from filters.
6. **orjson is the default JSON codec** (`ENABLE_ORJSON=True`, `utils/json_codec.py`). Anything orjson
   refuses (non-str keys, oversized ints) falls back to the stdlib codec, so event payloads are safe.
7. **Shared chats can take replies.** `status`, `source`/`citation`, `files` and a filtered
   `chat:completion` (incl. `usage`, `finish_reason`) are re-broadcast live to the `chat:{chat_id}` room,
   so every participant sees the stats line and the debug citation as it is emitted.
8. **Context compaction now also runs between tool rounds** (`middleware.py` tool loop →
   `compact_messages_for_request`). The summary is a separate task call (no filters, not merged into the
   reply's `usage`); later rounds send a shorter prompt, so the last-round `prompt_tokens` read by `📐`
   reflects the compacted window. The server persists a checkpoint only at a user-message boundary
   (`recent_messages[0].get('role') == 'user'`), so a mid-turn compaction leaves none in the DB. Since
   0.12.1 the turn's `output` carries an `open_webui:context_compaction` marker instead (see above).
9. **Realtime voice calls** hand real questions to the chat model through the normal `submitHandler`
   (filters run); the voice model's own small-talk replies never reach the pipeline.
10. Unchanged and re-checked: `merge_usage`/`normalize_usage`, `get_message_list`, the `info` mirror,
    `Chats.add_message_status_to_chat_by_id_and_message_id` (append-only `statusHistory`), the `TASKS`
    enum (9), `apply_params_to_form_data` before inlet, `get_openai_connection(idx)` and the listing row
    (`{**model, 'openai': model, 'urlIdx': idx}`), the `status_updates`/`citations` render gates and
    `line-clamp-1`. Pins: pydantic `2.13.4` (unchanged), aiohttp `3.13.5 → 3.14.3`.

## What changed since v0.10.2 (plugin-relevant)

The five things a maintainer must know before touching token/context/UX code:

1. **`content` is no longer empty in the outlet body.** OWUI now synthesizes it from `output`:
   `middleware.py:3479` builds every outlet message as `m.get('content') or get_output_text(m.get('output'))`.
   The **DB** still stores `output` only — the synthesis happens when the outlet body is assembled.
2. **Temporary chats gained a new prefix.** `local:` is now legacy; the current one is `temporary:`,
   and `channel:` chats are non-persistent too (`utils/chat_id.py`). Prefix checks must use
   `is_saved_chat_id()` semantics, not a bare `startswith('local:')`.
3. **`TASKS` grew two members** — `image_prompt_generation` and `function_calling`
   (`constants.py:129-142`), for a total of nine.
4. **OWUI ships its own context-usage indicator and context compaction**
   (`utils/context_compaction.py`, `Chat.svelte:243,270-305`) — a native feature overlapping this
   plugin's context-window metric, plus a new `context_compaction` event type and a `contextSummary`
   message field that truncates the effective history.
5. **`pip install` of frontmatter `requirements:` is now gated** by
   `ENABLE_PIP_INSTALL_FRONTMATTER_REQUIREMENTS` (default `True`, `env.py:1114`) and `OFFLINE_MODE`.
   The default is still "install", so this plugin's no-`requirements:` rule stands unchanged.

## Repo layout

- `backend/open_webui/main.py` (2878 lines) — FastAPI app; top-level routes (`/api/chat/completions`,
  `/api/chat/completed`, `/api/tasks/*`); builds the request `metadata` dict.
- `backend/open_webui/utils/` — cross-cutting logic: `middleware.py` (~5670 lines, the request
  lifecycle brain), `filter.py`, `plugin.py`, `chat.py`, `chat_id.py`, `models.py`, `payload.py`,
  `response.py`, `context_compaction.py`.
- `backend/open_webui/routers/` — one file per REST resource: `functions.py`, `models.py`,
  `openai.py`, `ollama.py`, `chats.py`, `tasks.py`, `analytics.py`, ...
- `backend/open_webui/models/` — DB layer: `functions.py`, `chats.py` (legacy JSON blob),
  `chat_messages.py` (normalized message table, dual-written), `models.py`.
- `backend/open_webui/socket/main.py` — Socket.IO server, event emitter/caller.
- `src/lib/components/chat/` — chat UI: `Chat.svelte` (frontend mirror of middleware),
  `Messages/ResponseMessage.svelte` and friends.
- `src/lib/apis/` — thin fetch wrappers per backend resource.

## Filter-plugin machinery

- `utils/plugin.py` — `extract_frontmatter:151` parses the docstring frontmatter, strictly one
  `key: value` per line (regex `^\s*([a-z_]+):\s*(.*)\s*$` — this is why frontmatter lines must
  never be wrapped). `load_function_module_by_id:259` `exec()`s the source into a fresh module;
  a `Filter` class makes it type `filter`; a load error force-deactivates the function (`:312`).
  `install_frontmatter_requirements:422` pip-installs anything in a `requirements:` frontmatter
  line — the reason this plugin must never declare one; it is now skipped when
  `ENABLE_PIP_INSTALL_FRONTMATTER_REQUIREMENTS=false` or `OFFLINE_MODE` is set, and it only runs on
  the code path where `content` is passed in explicitly (save/preview), not on a DB reload.
  `get_function_module_from_cache:375` caches modules per app state; the `stream` hook uses
  cache-only loads for performance. **The whole module is inert when `ENABLE_PLUGINS=false`**, and
  since 0.12.0 also when `ENABLE_FUNCTIONS=false` — `load_function_module_by_id` raises and
  `process_filter_functions` returns the body untouched. 0.12.0 rewrote the loader and added valve
  validation on save — see "What changed in v0.12.0".
- `utils/filter.py` — restructured in 0.11 around `resolve_filter_pipeline:56`, which merges global
  filters + the model's `info.meta.filterIds` (`get_model_filter_ids:47`), keeps only filters that
  are active (a `toggle` filter must additionally be enabled for the request), reads
  `Valves.priority` and sorts by `(priority, filter_id)`. `get_sorted_filter_ids:97` and
  `get_filter_functions:103` are thin wrappers over it.
  `process_filter_functions:197` → `process_filter_function:153` dispatches `inlet`/`outlet`/`stream`:
  instantiates `Valves` from the DB (`apply_filter_valves:108`), injects `__user__["valves"]` from
  `UserValves` (`apply_user_valves:135`), and passes **only the dunder kwargs the handler's
  signature declares** (`get_filter_params:123`, `inspect.signature`). Each filter's return value
  becomes the next filter's input. `FilterContext:11` is a new per-request memo for valve
  instantiation (passed as `None` from the chat paths, so valves are still built per filter call).
- `models/functions.py` — `Function` table: `valves` is JSON, encrypted (`utils/valves.py`);
  per-user valves live inside `User.settings.functions.valves[id]`, not a separate table
  (`get_user_valves_by_id_and_user_id:354`).
- `routers/functions.py` — admin API: `POST /id/{id}/toggle:287` (active),
  `POST /id/{id}/toggle/global:341` (run-on-every-chat). Per-model attachment is stored on the
  *model* (`info.meta.filterIds`), not on the function.
- `required_open_webui_version` is enforced **only client-side** at save time
  (`src/routes/(app)/admin/functions/create/+page.svelte:23` and `edit/+page.svelte:24`); the
  backend never checks it.

## The `request` filter hook (0.11.2+)

`process_filter_functions(filter_type='request')` runs right before a model call: at the end of
`process_chat_payload` (after RAG, web search, tool resolution and the inlet filters; `middleware.py:3036` in
v0.12.5), before every tool-loop round (`:6082`, `:6303`), and in `resume_tool_calls` (`:3219`) before approved
tools run on a tool-approval resume. Its `extra_params` carry the same `__metadata__` dict that the outlet later
gets (`:2238`, `:4169`, `:3869`), so a value written there reaches the outlet. The handler is looked up as
`getattr(function_module, 'request')` (`utils/filter.py`) and gets `body` (the form data) plus the dunder kwargs
it names; its return value becomes the request body. First in `v0.11.2` (absent in `v0.11.1`). The
`function_calling` task (default tool mode) and context-compaction summaries are separate task calls, not
preceded by it and not merged into the reply's usage. Since 0.13.0 compaction can also run after this hook,
replaying the request for the provider's prompt cache — but only when no Function filter is attached, so a
model with this plugin never takes that path (see "What changed in v0.13.0", item 6).

## Dunder kwargs available to filter hooks

A handler receives only the subset its signature names. Built at `middleware.py:2401-2411` (inlet),
`:3505-3512` (outlet), `:3766-3774` (stream). Same set in 0.12.0.

| kwarg | inlet | outlet | stream | notes |
|---|---|---|---|---|
| `__event_emitter__`, `__event_call__`, `__user__`, `__metadata__`, `__request__`, `__model__` | yes | yes | yes | `__metadata__` and `body["metadata"]` are the same dict object |
| `__oauth_token__` | yes | no | yes | |
| `__chat_id__`, `__message_id__` | yes | no | no | duplicated inside `__metadata__` anyway |
| `__id__` | yes | yes | yes | the filter's own function id (`filter.py:123-133`) |
| `__body__` | no | no | yes | full form_data alongside the chunk (`middleware.py:4218`) |

**`__model__` caveats:** raw (non-customized) models have **no `info` key** at all
(`utils/models.py:34-75`) — always `.get("info") or {}`. `info.params` (temperature, num_ctx, ...)
is **stripped before filters see the model** (`utils/models.py:180-181, 221-223`, "Remove params to
avoid exposing sensitive info") — generation params and base URLs are unavailable in outlet. Since
0.12.0 the key is kept but replaced by `public_model_params()` (only the `model_controls` UI metadata, or `{}`),
so the generation params are still hidden.
What *is* visible on a workspace/preset model is `info.meta`, including
**`info.meta.capabilities`** — the frontend render gates (see below) can therefore be read from
inside the plugin.

**`__model__` carries the backend's raw model-listing row** for OpenAI-connection models: `routers/openai.py`
`get_all_models` builds each entry as `{**model, 'name': …, 'owned_by': 'openai', 'openai': model, 'connection_type': …, 'urlIdx': idx}`,
so every field of the upstream `/v1/models` row (llama.cpp `meta.n_ctx`/`n_ctx_train`, vLLM `max_model_len`,
OpenRouter `context_length`) is readable both at the top level and under `openai`. A **workspace/preset**
model dict (`utils/models.py`, custom model with `base_model_id`) carries none of it — only the base
model's entry in `request.app.state.MODELS` (a plain dict, or `socket/utils.py:RedisDict` with `.get`) does.
`__request__` is passed to outlet (`middleware.py`, outlet `extra_params`). Checked in v0.11.3.

**Arena models: inlet and outlet see different models.** `process_chat_payload` swaps an arena wrapper
(`owned_by: 'arena'`) for a randomly chosen sub-model before inlet and records it as
`metadata['selected_model_id']` (`middleware.py:2064-2088`, present since 0.9.0), but `main.py` builds the
response context from the wrapper (`build_chat_response_context(..., model, ...)`), so outlet's `__model__` is
the wrapper and `body["model"]` the arena id. `selected_model_id` survives in the per-model metadata the outlet
gets (`generate_chat_completion` pops it from a merged copy and from `request.state.metadata`, a different dict
since the per-model split). The frontend never displays the chosen model (blind comparison). Checked in v0.12.5.

**Connection settings are reachable from a filter** (used by the v2.6.0 connection probe). A connection model's
`urlIdx` indexes OWUI's OpenAI connections; `routers/openai.py:get_openai_connection(idx)` (async, **0.10.0+**,
reads `Config.get_many('openai.api_base_urls', 'openai.api_keys', 'openai.api_configs')`) returns
`(url, key, api_config)`, where `api_config` is keyed `str(idx)` or, legacy, by URL and carries `prefix_id`,
`auth_type` (`bearer`/None → the key as bearer; `none`; `session`; `system_oauth`; `azure_ad`/`microsoft_entra_id`),
`headers`, `model_ids`, `provider`. On 0.9.x the same data lives on `request.app.state.config.OPENAI_API_BASE_URLS`
/ `OPENAI_API_KEYS` / `OPENAI_API_CONFIGS`. Prefixing mutates the raw row in place (`model['id'] = f'{prefix_id}.{id}'`),
so `__model__["openai"]["id"]` carries the prefix too; `utils/model_ids.py:strip_provider_model_prefix` is how
OWUI removes it. A connection with manual `model_ids` lists `{'id', 'name', 'owned_by': 'openai', 'openai': {'id'}}`
only — no upstream row. Checked in v0.11.3 and v0.10.0/v0.9.6.

**`__user__` is `user.model_dump()`** (`middleware.py`, every filter call site), or `{}` when the request
has no `UserModel`. Its `role` is a plain string — `admin`, `user` or `pending` (`models/users.py`) — so a
filter can tell admins apart (the v2.9.0 balance is admin-only by default). `__user__["valves"]` holds the
`UserValves` instance. Checked in v0.12.5.

**Valve form inputs.** A valve declared with `json_schema_extra={"input": {"type": "password"}}` renders as a
masked `SensitiveInput` (`src/lib/components/common/Valves.svelte`, since v0.8.0); `select`, `multiselect`,
`range`, `color` and `map` exist too. `resolve_valves_schema_options` (`utils/plugin.py`) rewrites only
`input.options`. Masking is UI-only: `GET /functions/id/{id}/valves` (admin) returns the decrypted values,
and valves are encrypted at rest with a Fernet key derived from `WEBUI_SECRET_KEY` (`utils/valves.py`).
Checked in v0.12.5.

**`__metadata__` is sensitive:** it carries `user_message` (the raw prompt), `user_id`,
`user_agent`, `session_id`, `chat_id`, `variables`, `chat_variables`, `files`, and the full `model`
dict (`main.py:1180-1209`). Never dump it raw into anything user-shareable — whitelist fields
instead.

## Request lifecycle

1. Frontend `Chat.svelte:2548`-ish → `POST /api/chat/completions`. `stream_options.include_usage` is
   set **only when the model's `capabilities.usage` flag is on** — by the backend (`main.py:1178-1180` in
   v0.13.0, already there in v0.12.5; earlier by the frontend, `Chat.svelte:3185-3189`) — the root cause
   of most "no tokens shown in streaming" reports.
2. `main.py:chat_completion:1054` builds `metadata` (`:1180-1209`), resolves arena/custom models,
   generates ids and sets `metadata["message_id"]` (`:1784`); `process_chat(...)` then runs the
   pipeline.
3. `middleware.py:process_chat_payload:2248` — `apply_params_to_form_data:1947` runs **before**
   inlet filters and, for Ollama-owned models, moves the whole params dict into
   `form_data["options"]` (`:1980-1982`), `num_ctx` included. Inlet filters run at `:2513-2525`
   (guarded by `ENABLE_PLUGINS`; `ENABLE_FUNCTIONS` since 0.12.0). `features` is popped into `extra_params["__features__"]` only
   *after* inlet (`:2528-2529`).
4. Provider routers substitute `base_model_id` right before the upstream call
   (`routers/openai.py`, `routers/ollama.py` and siblings) and apply model params. Ollama usage is
   converted to OpenAI shape by `utils/response.py:convert_ollama_usage_to_openai:168`
   (`convert_ollama_usage_to_chat_completions:178` since 0.13.0)
   (`eval_count` → tokens, duration fields, `response_token/s`).
5. **Outlet filters run inline** in `middleware.py:outlet_filter_handler:3412`: for a saved chat it
   reloads the message map from the DB, builds the outlet body
   (`{model, messages, chat_id, session_id, id}`, messages carrying `content` — real **or
   synthesized from `output`** — plus `info`, `output`, `usage`, `sources`, `:3473-3489`, and since
   0.12.0 `finish_reason` on the current message only; v0.12.5 also adds `filter_ids` and has **no
   `metadata` key**, so data an inlet wrote to `body["metadata"]` reaches outlet only via `__metadata__`), runs
   `process_filter_functions(filter_type="outlet")`, persists any message whose content/output the
   filter actually changed (`:3534-3559`, also writing `originalContent`) and emits `chat:outlet`.
   **Unsaved chats (`temporary:`/`local:`/`channel:`, and an empty `chat_id` — raw API requests,
   since `is_saved_chat_id` requires a non-empty id) take a different branch**: the history is
   rebuilt from the request `form_data` as `{role, content}` only, plus the current assistant
   message — so past messages carry **no `usage`**, and chat-wide sums (`💰Σ`, `🧮`) see only the
   current message. Saved chats walk the active branch via `utils/misc.py:get_message_list`
   (parentId chain up to `message_id`). Verified in v0.11.0 and v0.11.3
   (`outlet_filter_handler`, `is_unsaved_chat`).
   At end of stream the `chat:completion` done event (reply, usage) is emitted **before**
   `outlet_filter_handler`, and `background_tasks_handler` (title, tags, follow-ups) runs **after** it — so
   a network call in an outlet filter delays only the status line and those background tasks, not the reply
   (checked in v0.12.5, `middleware.py:6371-6387`).
   Called from both the non-streaming handler (`:3703`) and end-of-stream (`:5551`); the raw-API
   path is gated by `ENABLE_API_OUTLET_FILTERS` (`:3735`, default on).
   `POST /api/chat/completed` still exists (`main.py:1976` → `utils/chat.py:chat_completed:313`,
   which runs outlet filters with a minimal `__metadata__` carrying no `task`) but is
   **deprecated** — the frontend no longer calls it.
6. **Task requests never reach filter functions.** Title/tags/follow-up/image-prompt/etc. generation
   (`routers/tasks.py`, marks `metadata["task"]`) calls `generate_chat_completion()` directly
   (`utils/chat.py:151`), which runs no Function-filter inlet/outlet at all. The plugin's task
   guard is defensive belt-and-suspenders. Full enum (`constants.py:129-142`): `title_generation`,
   `follow_up_generation`, `tags_generation`, `emoji_generation`, `query_generation`,
   `image_prompt_generation`, `autocomplete_generation`, `function_calling`,
   `moa_response_generation`.
7. **Usage capture:** streaming accumulates `merge_usage(...)` per chunk (Responses API and Chat
   Completions paths in `middleware.py:4100-4300`, where llama.cpp `timings` are folded into
   usage); non-streaming normalizes once. The final `usage` rides the `chat:completion` "done"
   event and is persisted with the message (`:5505-5545`).
8. **Structured `output` arrays** are built by `handle_responses_streaming_event:478` (Responses
   API), inline tag handlers (reasoning/solution tags), or synthesized from `choices[0].message`
   for non-streaming. `utils/misc.py:get_output_text:183` is the canonical output→text converter
   (**only `type == "message"` items**, their `content[].text` joined); `convert_output_to_messages:257`
   rebuilds full messages.

## Usage normalization (`utils/response.py`)

- `normalize_usage:14` — derives `input_tokens`/`output_tokens`/`total_tokens` (from
  `prompt_tokens`/`completion_tokens`, Ollama `prompt_eval_count`/`eval_count`, llama.cpp
  `prompt_n`/`predicted_n`), **preserving** all original provider keys alongside. Through 0.12.4 always
  (a missing counter became 0); since 0.12.5 only from a valid counter, else the key is left out (see
  "What changed in v0.12.1-v0.12.5").
- `merge_usage:105` — multi-round tool turns: sums `USAGE_SUMMABLE_KEYS` = `USAGE_TOKEN_KEYS:55`
  ∪ `USAGE_COST_KEYS:61` (`cost, total_cost, input_cost, output_cost, prompt_cost, completion_cost`
  — how proxy-reported cost survives normalization) and deep-sums the four `USAGE_DETAIL_KEYS:72`
  `*_tokens_details` dicts (since 0.14.1 the sums go to the `input_*`/`output_*` pair only, see "Usage details
  across model calls"). Ollama duration fields (and, through 0.12.4, the top-level Anthropic cache
  fields) are in none of those sets → **last round wins** for timing (and, before 0.12.5, cache). This is
  the OWUI limitation the plugin documents rather than fixes. Since 0.12.5 the two Anthropic cache fields
  are in `USAGE_TOKEN_KEYS` and summed. Since **0.11.0** (`df94268e8`) the merge then rewrites
  `prompt_tokens`/`completion_tokens` from the incoming round (`incoming.prompt_tokens or
  incoming.input_tokens or current.prompt_tokens`, same for completion) — the only per-request numbers
  left after a tool turn, read by the plugin's `📐` and by OWUI's own `context_compaction`. On **0.10.x**
  both were in `USAGE_TOKEN_KEYS` and summed. Through 0.12.4 `merge_usage` also ran per streaming chunk
  that carries `usage` or llama.cpp `timings`, not only per round; since 0.12.5 chunks of one call are
  overlaid by `update_usage_snapshot` and `merge_usage` runs only across calls. Checked in v0.11.4 and
  v0.10.2; the 0.12.5 changes against v0.12.5.

## Events (`socket/main.py`)

`get_event_emitter:968` needs `user_id` + `chat_id` + `message_id`; emits over Socket.IO and — when
`is_saved_chat_id(chat_id)` — writes DB side effects by `data["type"]`:

- `status` → **appended** to `statusHistory` (`models/chats.py:add_message_status_to_chat_by_id_and_message_id:1065`);
  the UI shows only the latest entry collapsed, but the full history persists and is expandable.
- `source` / `citation` → appended to `message.sources` (`socket/main.py:1073-1092`), **only when
  `data.type` is absent** — the persistence trick the plugin's debug citation relies on.
- `message` / `replace` → append to / overwrite `message.content`.
- Non-persistent chats — `temporary:` (current), `local:` (legacy) and `channel:` — skip all
  persistence (`utils/chat_id.py:is_saved_chat_id`). A `channel:` chat routes the emitter to
  channel-message updates entirely (`_make_channel_emitter`), which handles only `chat:completion`,
  `response:completion`, `files` and `chat:message:error` — **`status` and `citation` are dropped**
  (`socket/main.py:1532-1599`, v0.12.5).
- **Temporary chats deliver to the owner session only (0.13.0).** A `temporary:` chat's events go to the
  socket session that owns it, not to the room `user:{user_id}`, and are dropped silently when that session
  is gone (`socket/main.py:1635-1640`); the user's other tabs no longer get them. The 0.13.0 side chats
  (`/side`, `/btw`) are temporary chats and handle `status`/`citation` in their own component.
- **No emitter at all without a chat id:** `get_event_emitter_and_caller` builds one only when
  `chat_id` and `message_id` are both set (`middleware.py:3054-3056`, v0.12.5), so a raw API request
  passes `__event_emitter__=None` to the outlet — which still runs (`ENABLE_API_OUTLET_FILTERS`).

`get_event_call:1100` — request/response calls into a live WS session (dialogs, client-side JS); it
now verifies the target session belongs to the requesting user.

## Persistence and the message data model

- `models/chats.py:upsert_message_to_chat_by_id_and_message_id:969` — the single message-write
  path; dual-writes the normalized `chat_message` table (`ChatMessages.upsert_message`, non-fatal).
- `models/chat_messages.py` — `usage` is a **first-class column**.
  `get_messages_map_by_chat_id:331` reconstructs message dicts from columns (renaming via
  `DB_TO_JSON_KEY_MAP:322`) and is the `info` mirror writer (`:370-371`):
  `if 'usage' in msg: msg['info'] = {'usage': msg['usage']}` — `info` and `usage` are the *same
  data*; reading both double-counts. This is why the plugin ignores `info`.
- **`content` is still not persisted at 0.11.x for either mode.** Every save path writes
  `output`/`usage` only (`middleware.py:5513-5535` streaming, `:3685-3693` non-streaming); the
  assistant placeholder starts as `''`. What changed is that the **outlet body** now fills `content`
  in from `output` on the way out (`:3479`), so an outlet filter sees text in `content` even though
  the DB row has none. A content-first reader must still fall through to `output` — it is the only
  source on 0.9.x/0.10.x, and inside `stream`/other paths.
- Aggregate token analytics (independent of this plugin):
  `chat_messages.py:get_token_usage_by_model:555`, exposed via `routers/analytics.py`.

## Context compaction — OWUI's own context metric (new in 0.11)

`utils/context_compaction.py` gives OWUI a native version of this plugin's context-window metric:

- `get_chat_context_usage:237` walks the branch backwards for the newest message carrying `usage`,
  takes `prompt+completion+cache_n` from it, adds a heuristic estimate for everything after it, and
  returns `{tokens, estimated_tokens, threshold, percent, source: 'estimated'}`
  (`_build_context_usage:290`). Exposed on chat reads (`routers/chats.py:1288,1337`).
- The `threshold` is **not** the model's real context window: it is the compaction threshold
  (`compact_token_threshold` param, capped by admin config), so its percentage and this plugin's
  are different numbers by design.
- When the threshold is crossed OWUI summarizes the older half into a `contextSummary` /
  `context_summary` field on a message and emits a `context_compaction` status action, which the
  frontend renders as a toast rather than a status entry (`Chat.svelte:920,973`). Effective history
  is then truncated at that checkpoint — relevant to the plugin's cumulative-cost sum, which walks
  all of `body["messages"]`.
- The whole feature is behind `config.features.enable_context_compaction` (`Chat.svelte:243`).

## Frontend constraints that shaped the plugin

- **Two per-model render gates decide whether the plugin's output is visible at all**
  (`ResponseMessage.svelte:683` and `:882`):
  ```svelte
  {#if model?.info?.meta?.capabilities?.status_updates ?? true}   <StatusHistory ... />
  {#if (message?.sources || …) && (model?.info?.meta?.capabilities?.citations ?? true)}  <Citations ... />
  ```
  With **Status Updates** off the stats line never renders, and with **Citations** off the
  `debug_mode` payload never renders — while the plugin runs normally and the backend persists both.
  Plain connection models have no `info`, so they fall through to the `?? true` default; a
  **workspace/preset model stores an explicit `info.meta.capabilities` object**, so this is a
  preset-only failure mode. Defaults live in `constants.ts:DEFAULT_CAPABILITIES:100-113`
  (`status_updates: true`, `citations: true`), the toggles in
  `workspace/Models/Capabilities.svelte:50`. The gates date back to v0.6.27, not to 0.11.
- `Chat.svelte:chatEventHandler:949` — `status` pushes onto `message.statusHistory` (`:967-972`);
  `chat:completion` sets `message.usage` (`chatCompletionEventHandler:2377`, `:2431-2432`).
- `Messages/ResponseMessage/StatusHistory/StatusItem.svelte` — status text renders plain-text,
  `line-clamp-1` when collapsed, inside a `<button>` that toggles the history (since 0.13.0 under a
  full-size overlay button, in a `pointer-events-none` wrapper, `StatusHistory.svelte:33-45`) → **multi-line
  / markdown / conveniently-copyable debug output in the status line is impossible**. Through 0.12.3 the clamp was
  hardcoded in every branch; since 0.12.4 a plain description is clamped only collapsed (the `clamp` prop)
  and wraps in the expanded history — still plain text, and the collapsed line still cuts the right end.
- `ContentRenderer.svelte:282-302` — `output` wins; `content` renders **only when `output` is
  empty**. On 0.10.x/0.11.x responses `output` is non-empty → appending debug text to `content` is
  invisible.
- `Citations.svelte` → `CitationModal.svelte` — sources render as Markdown with a Copy button on
  code blocks (`CodeBlock.svelte:519`) → the reason `debug_mode` ships its payload as a `citation`
  event (copyable, persisted) with stdout as fallback.
- `ResponseMessage.svelte:1182-1186` — OWUI's own built-in usage tooltip (pretty-printed
  `message.usage`) — the native UI this plugin complements.
