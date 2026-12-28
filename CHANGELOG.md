# Changelog

All notable changes to this project are documented here. The format loosely follows
[Keep a Changelog](https://keepachangelog.com/). The authoritative version is the
`version:` field in the `usage_display.py` docstring.

## [2.11.2]

Cached, reasoning and audio tokens cover the whole response again on Open WebUI 0.14.1+ ([#62](https://github.com/SmetDenis/openwebui-token-usage-display/issues/62)). No metric or valve changed.

- **Fixed: `💾`, `🧠` and `🔊` showed only the last request of a response with tool calls.** Open WebUI 0.14.1 moved the whole-response sums of these counts to other fields and left the last request's in the old ones, which the plugin read first. In the reported 22-request response `💾` said 122,752 instead of 2,384,868, and `🧠` 425 instead of 9,083. Open WebUI 0.14.0 and older were not affected, and responses with a single request never were.
- **Fixed: the estimated cost (`≈`) of such responses was several times too high**, and so was the chat total `💰Σ`: the cached tokens of the earlier requests were priced as full-price input. This only concerns `cost_mode` `estimate` where the provider reports no cost of its own; a reported cost was always right.
- **Fixed: a doubled cache in `Σ`, `🧮`, `📐` and the estimate** when a proxy reports the cache read both in the token details and in Anthropic's top-level field, and the last request missed the cache.
- Stats lines already shown under old responses stay as they were saved. The chat totals (`🧮`, `💰Σ`) are right again from the next response on.
- **Known limit:** a gateway that sends an empty `input_tokens_details: null` with its usage (new-api does) makes Open WebUI 0.14.1+ lose the sum, so `💾` still shows the last request there. The plugin has nothing to restore it from.
- **Built-in prices refreshed from models.dev:** new in the offline table are `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6.3-astra`, `claude-opus-5-6`, `claude-sonnet-5-6`, `gemini-4-neon`, `gemini-4-hydrogen`, `glm-5.4`, `minimax-m4`, `mistral-5-flash`, `qwen4-max` and others. `gemini-3.8-flash` and `gemini-4-carbon` now cost twice as much there. `claude-opus-5`, `gemini-3.6-flash`, `gemini-3.7-flash`, `deepseek-v4-pro`, `grok-4.6`, `kimi-k3`, `glm-5.3`, `qwen3.8-max` and others are older than the table's 4-month window and fall out of it; the live models.dev table or `price_map` still prices them.
- **Built-in context sizes** added for `glm-5.4`, `minimax-m4`, `mistral-5`, `mistral-large-latest`, `qwen4-max` and `qwen4-35b-a3b`; they used to fall back to an older, smaller family size.

## [2.11.1]

The truncation marker now works for Responses API streams on Open WebUI 0.13.1+. No metric or valve changed.

- **`✂️ truncated` for streamed Responses API replies.** Since Open WebUI 0.13.1 a Responses API stream that ends early reports `finish_reason: "incomplete"`, and the plugin now flags it like a Chat Completions `length`. Open WebUI uses the same value for a stream that stopped on a content filter or failed, and does not say which it was, so those replies get the marker too: the answer is cut short either way. On older Open WebUI versions nothing changes.
- **Built-in prices refreshed from models.dev:** `claude-fable-5-2` and `gemini-4-carbon` get an offline estimate; `gpt-5.6` (with `-luna`, `-sol`, `-terra`), `gpt-realtime-2.1` and `grok-4.5` are now older than the table's 4-month window and fall out of it. They are still priced by the live models.dev table or by `price_map`.
- README: the prefill example now shows the real format (`⏩ prefill 3,056 t/s`).

## [2.11.0]

- Add native prompt-processing speed (`⏩ prefill … t/s`) separately from output speed,
  with a `show_prefill_tokens_per_second` valve (on by default) and `prefill` display-order key.
- Read llama.cpp's new-token count and duration. For streamed vLLM Chat Completions, enable
  `--enable-per-request-metrics --enable-prompt-tokens-details`; cached tokens and queue wait
  are excluded. Timing is kept only in per-call metadata: chunks and usage are never modified.
- Reset the measurement in `request` before every model call, including a later tool call that
  sends no usage. Stream-handler errors return the original chunk so final usage is not lost.
- Do not display Ollama prefill speed: its prompt count includes cached tokens but Open WebUI
  omits the separate cached count, making the reported rate unreliable on follow-up turns.
- Hide missing/invalid measurements and fully cached prompts. The new `prefill_min_tokens`
  valve defaults to 64 new tokens to suppress overhead-dominated tiny prefills; set 0 to disable.
  Native rate-only reports without a count are unaffected. Rates ≥1000 t/s omit decimal places.
- Rebase on 2.10.2 and verify the shared metadata/stream-before-usage contract against Open
  WebUI 0.13.0 and 0.13.3. Existing output-speed behavior and provider usage payloads are unchanged.

## [2.10.2]

Cost estimates for new models, and no more wrong prices from a related model ([#49](https://github.com/SmetDenis/openwebui-token-usage-display/issues/49)). No metric or valve changed.

- **The built-in price table is now generated, and covers new models.** Before every release it is rebuilt from models.dev with the models the vendors themselves sell (OpenAI, Anthropic, Google, DeepSeek, xAI, Moonshot, Z.ai, MiniMax, Cohere, Mistral, Alibaba) that came out in the last 4 months, so `gpt-6.x`, `claude-opus-5`, `kimi-k3` and others get an estimate even when models.dev cannot be reached. The table is only a fallback for `cost_mode` `estimate` when the live models.dev prices are unavailable.
- **Prices from models.dev and the built-in table now need the model's own id.** A model id matches when it is the same id, or the same id behind a provider prefix (`openai/gpt-6.1-terra`, a connection prefix `openai.gpt-6.1-terra`, `au.anthropic.claude-opus-4-8`). Before, a model also took the price of any id contained in its own name: `deepseek-v4-1-flash` was priced as `deepseek-v4`, about 4 times too low, and `claude-opus-4-8-fast` as `claude-opus-4-8`, half its price. Such models now show no estimate until models.dev lists them or you add them to `price_map`, which still matches by any part of the id.
- **Older models are no longer in the built-in price table** (`gpt-4o`, `o3`, `gpt-5.5`, `claude-sonnet-5` and the rest of the previous list): without access to models.dev, add the ones you use to `price_map`. With models.dev reachable nothing changes for them.
- In `cost_mode` `auto` (the default) a direct OpenAI, Anthropic or Google connection shows no cost: they do not report one. README now says so; use `estimate` there.
- **The chat total `💰Σ` shows `≈` when it misses a turn.** A turn that reports tokens but has no cost (no cost from the provider and no price for it) used to drop out of the sum silently.
- The built-in context-window table got the new families too (`gpt-6`, `gpt-5.6`, `claude-opus-5`, `claude-haiku-5`, `kimi-k3`, `glm-5.3`, `grok-4.5`-`4.7`, `mistral-large-4`, newer Qwen lines) and corrected sizes (DeepSeek V4, MiniMax M3, Mistral Small).
- **The models.dev price download no longer gives up after 5 s.** The price file is about 6 MB now, 12 times the context file, so on a slower link the context sizes arrived and the prices did not. It may now take up to 30 s (once a day, after the reply is shown); connecting still gives up after 5 s, so an unreachable models.dev does not hold the stats line longer than before.
- `debug_mode`: `cost_debug.modelsdev` and `context_debug.modelsdev` show whether the last models.dev download worked and why not (`http 503`, `error: TimeoutError`, ...); `cost_debug.cumulative_unpriced_messages` counts the turns `💰Σ` could not price.
- For maintainers: `make tables` (`scripts/refresh_tables.py`) regenerates the price table and reports where the context table differs from models.dev; it is a step of every release.

## [2.10.1]

Checked against Open WebUI 0.13.0 ([#42](https://github.com/SmetDenis/openwebui-token-usage-display/issues/42)): the plugin works there unchanged. This release only updates the source-verified notes inside `usage_display.py`; no behaviour, metric or valve changed.

- Open WebUI 0.13.0 sends real stop reasons for non-streaming Responses API replies, so the truncation marker `✂️` now also shows there when a reply hits its output-token limit.
- Open WebUI 0.13.0 gives non-streaming Responses API usage in both naming schemes (`input_tokens_details` and `prompt_tokens_details`). The plugin reads each count once; a new test checks it.
- A Responses API stream cut by the token limit now keeps its token counts in Open WebUI 0.13.0, so it shows real numbers instead of a `≈` estimate.
- README: side chats (`/side`, `/btw`) behave like temporary chats for the chat totals, and Open WebUI 0.13.0's cheaper prompt-cache compaction only runs on models with no filter attached, this plugin included.

## [2.10.0]

Improvements from the re-check against Open WebUI 0.12.5 ([#39](https://github.com/SmetDenis/openwebui-token-usage-display/issues/39)). No valve was added, removed or changed.

- **Partial token counts are marked `≈`.** Open WebUI 0.12.5 reports when a request of a turn (say, one round of a tool call) sent no token count. The counts of such a response are lower than what was really used, so `⬆︎`, `⬇︎`, `Σ` and `📐` now show `≈`, and so does `🧮` for the rest of the chat. Older Open WebUI versions do not report this, and nothing changes there.
- **Fixed: too high a context window `📐` on tool turns with Anthropic's own usage format** (the known gap from 2.9.0). Open WebUI 0.12.5 adds up Anthropic's cache over all requests of the turn and keeps no per-request value, so the plugin now counts the requests itself and adds the average cache per request, marked `≈`. Example: three requests reading 9,000 / 9,500 / 9,800 cached tokens now show `≈9.9k` instead of `29.4k` (the real last request: 10.1k). This applies to usage in Anthropic's format from a pipe or a pass-through proxy; LiteLLM and OpenRouter convert it and were never affected.
- **Generation time no longer includes RAG and web search** (Open WebUI 0.11.2+). The wall-clock time (`~`) and the tokens/second computed from it now start at the first request to the model instead of when the message was sent. Tools that run between requests still count. Times the provider reports itself (Ollama, llama.cpp) are unchanged.
- `debug_mode`: `model.capabilities` shows the model's `status_updates`, `citations` and `usage` switches (the usual reasons nothing shows, or tokens are only estimated) and `model.loaded` the backend's loaded flag; `model_calls` shows how many requests the turn made; `context_debug.used_est` whether `📐` is an estimate.
- README: why the plugin's `📐` differs from Open WebUI's own context indicator, what another filter's status does to the line, and what a shared chat shows of `debug_mode`.
- Not done, on purpose: reading llama.cpp's `cache_n`. llama.cpp builds since March 2026 report cached tokens in the standard `prompt_tokens_details`, which the plugin already reads.

## [2.9.1]

Fixes from an independent re-check against Open WebUI 0.12.5 ([#38](https://github.com/SmetDenis/openwebui-token-usage-display/issues/38)). No valve was added or removed and none changed its type or default (two descriptions were corrected), so the update saves over any 2.x install, and rolling back stays possible.

- **Fixed: doubled token counts and cost on a cache-write-only response behind a proxy.** When a proxy such as LiteLLM reported `cached_tokens: 0` together with Anthropic's `cache_creation_input_tokens`, the plugin took the response for a native Anthropic one and added the cache write on top of an input that already contained it: `Σ`, `📐` and the estimated cost (`≈`) came out about twice too high. A reported zero now counts as reported.
- **No more wasted requests where the line cannot be shown.** For an API call without a chat (no `chat_id`) Open WebUI gives the plugin no way to show anything, and in a channel it drops the plugin's status line and debug source. The plugin used to work out context, cost and balance there anyway - up to 2 s per network lookup, which on a non-streaming API call delayed the response itself. It now stops right away; in a channel, `debug_mode` still writes the payload to the server log.
- **Arena models are left as they are, on purpose.** Under an arena response the line keeps the arena's name and shows no context window or price: the model Open WebUI picked is known to the plugin, but showing it (or its window and price, which give it away) would break the blind comparison.
- `debug_mode`: a model on a connection marked "local" that is not Ollama (llama.cpp, LM Studio) is no longer reported as `ollama/local` in `provider_guess`; it shows its listed provider, else the family its id names, else `local`.
- Valve descriptions: `debug_mode` now says what it does (a "Debug info" source plus the server log, not an extra status line); `context_warn_percent` / `context_critical_percent` no longer show `%%`.

## [2.9.0]

- **Checked against Open WebUI 0.12.5.** The plugin runs unchanged, with one known gap: **on a response with tool calls from an Anthropic model reached natively (not through a proxy like LiteLLM), the context window `📐` reads too high.** Open WebUI 0.12.5 started adding up Anthropic's cache tokens over all requests of the turn, while `📐` expects the last request's cache only, so it counts the earlier requests' cache as well. Responses without tool calls are unaffected. A fix will follow. Other 0.12.5 changes the plugin already handles: a streamed reply whose provider sent no token counts is now stored as `{"incomplete": true}` - the line then shows the tiktoken estimate (`[est.]`), and the chat totals skip such past replies.
- **OpenRouter balance (`💳`)** ([#36](https://github.com/SmetDenis/openwebui-token-usage-display/issues/36), requested and tested by [@mmustra](https://github.com/mmustra)). The line can now show what is left on your OpenRouter account, right after the chat cost: `💰 $0.0200 · 💰Σ $0.0300 · 💳 $17.05` (`-$3.10` when the account is below zero). It is OpenRouter's `total_credits - total_usage` from `GET /api/v1/credits`, asked after every response. Details:
    - New admin valve `show_balance` (**off by default**) and metric key `balance`, placed right after `cost_total`. If you saved a custom `display_order`, the new key is appended at the end - add `balance` where you want it. Icons: `💳` (emoji) / `¤` (simple).
    - **No key to configure** for models served through an Open WebUI connection to `openrouter.ai`: the plugin reuses that connection's key and sends it to `https://openrouter.ai/api/v1/credits` only. Models on other connections are never asked about. Only a bearer-auth connection has a key to reuse; for a session/OAuth one, set `openrouter_api_key`.
    - New valve `openrouter_api_key` replaces the connection's key, e.g. for OpenRouter behind a proxy. An ordinary API key is enough: OpenRouter's docs ask for a management key, but any key of the account gets the same numbers (checked 2026-11-03), and a management key can create and delete every key on the account. **Valves are not a safe place for a key** - every Open WebUI admin can read it back and any other function or tool on the server can read it; the field is only masked on screen. Use it at your own risk.
    - **Admins only by default**, because it is the account owner's money and the stats line stays in the chat history and in shared chats. New valve `balance_for_all_users` shows it to everyone.
    - New valve `balance_on_every_model` shows it under every model's responses, for setups where the Open WebUI connection is a proxy (LiteLLM, ...) rather than `openrouter.ai`.
    - **Not cached**, so consecutive messages never show a frozen number. The stats line waits for the answer (up to 2 s; the reply itself is already on screen). OpenRouter settles a charge shortly after a response ends, so the balance may not include the message it is shown under yet.
    - `debug_mode`: new top-level `balance` block - `usd`, `status` (why nothing is shown: `off`, `admins_only`, `not_openrouter`, `no_key`, or OpenRouter's own `error <code>: <message>`), `key_source` (`connection` / `valve`) and `on_openrouter`. The key is never in the payload, and `openrouter_api_key` is masked in the valves snapshot.

## [2.8.0]

- **Checked against Open WebUI 0.12.0: no change needed.** Usage merging, the outlet body (apart from the new `finish_reason` below), the model listing and connection settings the context probe reads, status/citation persistence and the frontend render gates are as in 0.11.x. The plugin loads and runs in 0.12.0's rewritten function loader.
- **Truncation marker (`✂️ truncated`).** Open WebUI 0.12.0 tells filters why the model stopped. When it stopped because it hit its output-token limit, the line now says so next to the output count: `⬇︎ 4,096 · ✂️ truncated · Σ ...`, so a cut-off answer is not mistaken for a complete one. Details:
    - New admin valve `show_finish_reason` (**on by default**) and metric key `finish`, placed right after `output` in the default order so it survives the one-line clamp of the status line. If you saved a custom `display_order`, the new key is appended at the end, as with any unlisted metric - add `finish` where you want it. Icons: `✂️` (emoji) / `✂︎` (simple); with `icon_style: off` it reads `truncated`.
    - Shown only for the `length` stop reason. A normal stop, a turn that ended on a tool call (paused for approval, or stopped at the tool-call limit) and a provider content filter show nothing.
    - **Needs Open WebUI 0.12.0+ and a Chat Completions (OpenAI-compatible) or Ollama model**, or a pipe function that passes such a response through. Not shown for the Responses API: Open WebUI passes no stop reason for its streams and a made-up `stop` for its non-streaming replies (as it does for pipes returning plain text). Older Open WebUI versions pass none at all. On a tool turn it is the stop reason of the last request.
    - `debug_mode`: new top-level `finish_reason` field (`null` when Open WebUI sent none).

## [2.7.0]

- **Version note.** `2.6.1` is skipped: it belonged to a build released on 2026-09-14 and withdrawn (see `2.6.0`), and reusing it would hide this update from anyone who installed that build. `2.7.0` was never released - it only appeared briefly in the repository on 2026-09-15, before the `2.6.0` re-cut.
- **Fixed: the context window `📐` read far too high on tool / agent turns** ([#26](https://github.com/SmetDenis/openwebui-token-usage-display/issues/26), [#27](https://github.com/SmetDenis/openwebui-token-usage-display/pull/27) by [@jtoland11](https://github.com/jtoland11)). One response with tool calls is several requests to the model, and Open WebUI stores their usage summed. The `📐` "used" side took that sum, although only the last request (plus its answer) is in the window - so a 4-round agent on an 8k window could show ~300%. It now reads the last request's `prompt_tokens + completion_tokens` (with Anthropic-native cache added back, since that `input` excludes it) - the same numbers Open WebUI's own context indicator uses. Details:
    - **Needs Open WebUI 0.11.0+.** Only since 0.11.0 does Open WebUI keep `prompt_tokens` / `completion_tokens` per last request; 0.10.x sums them like everything else, so there `📐` still shows the summed number (nothing changes, nothing breaks).
    - `⬆︎`, `⬇︎`, `Σ`, `🧮` and cost still cover every request of the turn - that is what was processed and billed. On a tool turn `⬆︎` can therefore be far larger than `📐`.
    - Single-request responses and the tiktoken estimate are unaffected.
    - `debug_mode`: `context_debug.used_source` tells where "used" came from - `last_round`, `total` (no per-request numbers, e.g. the tiktoken estimate) or `input+output`; the `tokens` block carries `context_used`.

## [2.6.0]

- **Re-released on 2026-09-15.** The first `2.6.0` and `2.6.1` builds (published 2026-09-14) were replaced by this single release, which also contains the context-window work below. If you installed either of them, paste this file again - the version number did not change.
- **Running chat token total (`🧮`).** A new metric shows how many tokens the chat has consumed so far: the sum of every response's `Σ` on the current branch - the token twin of the `💰Σ` cost total, and the only chat-wide number for models that report no cost (Ollama, llama.cpp, other local or free models). Because the model re-reads the whole history on every turn, it counts *processed* tokens and grows much faster than the context window - it is not the size of the chat (that is `📐`). Details:
    - New admin valve `show_cumulative_tokens` (**on by default**) and metric key `tokens_total`, placed right after `total` in the default order. If you saved a custom `display_order`, the new key is appended at the end, as with any unlisted metric - add `tokens_total` where you want it. Icons: `🧮` (emoji) / `ΣΣ` (simple); `compact_numbers` applies to it.
    - Hidden when it equals the message `Σ` (the first turn), like `💰Σ`. Marked `≈` when the current turn's `Σ` is a tiktoken estimate.
    - Past responses are summed from their stored `usage` with the same cache-aware total as `Σ`; responses without usage are skipped, not re-estimated.
    - **Temporary chats (and API requests without a chat id):** Open WebUI hands the filter their history without per-message usage, so both `🧮` and `💰Σ` collapse to the current message there (and are hidden). Verified against Open WebUI v0.11.0 and v0.11.3.
    - `debug_mode`: new `cumulative_tokens_debug` block (`total`, `estimated`, `messages_counted`, `messages_skipped_no_usage`); the `tokens` block carries `cumulative` / `cumulative_est`.
- **Fixed: a non-finite token count (`NaN` / `Infinity`) in `usage` no longer breaks the stats line.** Python's JSON parser accepts these values, and the plugin converted them with `int()` on a path that is not exception-guarded, so such a value in the current response aborted the line - and, with the new chat total walking the history, one bad stored response would have aborted it for every later response in the chat. Non-finite numbers are now treated as "not a number" at the single numeric intake (`_num`), so the affected field is simply omitted. The same class of value in the `context_size_map` valve (`Infinity`) is now skipped per entry instead of disabling the whole map.
- **Fixed: a local model showed its trained maximum instead of the server's real context window** ([#6](https://github.com/SmetDenis/openwebui-token-usage-display/issues/6): Qwen3.6 on `llama-server --ctx-size 16384` showed `7.2k/131.1k (6%)` instead of `7.2k/16.4k (44%)`; [#14](https://github.com/SmetDenis/openwebui-token-usage-display/issues/14): a llama.cpp model started by llama-swap with `--fit` showed no real context size). The size came from the built-in table (`qwen3` = 131072), and the opt-in llama.cpp / llama-swap probe was ranked *below* that table, so it never ran for any model family the table knows - setting `llamacpp_url` could not fix it either. Behind llama-swap three more things stood in the way: llama.cpp's `--fit` (on by default) picks the window at load time, so the `--ctx-size` the probe looked for is not in the launch command; llama-swap refuses a plain `/props` without `?model=`; and the probe URL needed the API key typed into a valve. The context size is now resolved in this order: `context_size_override` -> `num_ctx` -> your `context_size_map` -> live connection window -> backend listing -> matched probe -> models.dev -> built-in table -> unmatched probe. Changes:
    - **New automatic source: the running window asked through the model's own Open WebUI connection.** For a model listed by llama-swap (`owned_by: llama-swap`) or a llama.cpp router (`owned_by: llamacpp` with a `status` block), the plugin reuses that connection's base URL, API key and `prefix_id` from Open WebUI - no valve, no key copied. Cloud connections are never contacted: they are not detected. Debug `context_debug.source: connection_probe`, `matched_key` names the backend and model id. A hit is cached for `context_probe_ttl`; a miss is not.
    - **New automatic source, no configuration and no network: the size the serving backend lists for the model** in its `/v1/models` row, which Open WebUI already passes to the plugin. llama.cpp lists the running window as `meta.n_ctx` (builds since May 2026), llama-swap does the same when `capabilities.context` is set in its config, and vLLM lists `max_model_len`. A live connection answer beats it, because llama-swap's `capabilities.context` is a config number that may not be the window `--fit` picked. Debug `context_debug.source: backend`, `matched_key` names the field. Workspace/"agent" models read it from their base model's listing entry. It is not cached, so a relisted model applies at once.
    - **A probe never loads a model.** A model-dispatched request makes llama-swap start the model if it is not running, evicting whatever is. llama-swap is therefore asked `/running` first and `/props?model=` only for a model in state `ready`; a llama.cpp router is asked with `autoload=false`, which refuses instead of loading. The API key is sent only as a bearer token, and only when the connection itself uses bearer auth; session / OAuth / Entra ID connections are probed without it. Not detected: a connection restricted to hand-typed model ids (Open WebUI keeps no listing row for those) - use the valves or `context_size_map` there.
    - **The valve probe (`llamacpp_url` / `llama_swap_url`) now outranks models.dev and the built-in table when its row matches the called model** (debug `matched_key` names the row). llama-swap can run several models at once, and the probe used to take the first `/running` row regardless of which model Open WebUI called; it now picks the matching row, asks `/props?model=` for it when it is `ready`, and falls back to the `--ctx-size` of its command (e.g. a vLLM upstream without `/props`). With several running models and no match it reports nothing and falls through to `llamacpp_url`, if set. llama.cpp is asked `/v1/models` first (id or alias -> `meta.n_ctx`), then `/props` for older builds (matched by the model alias or GGUF file name). A backend's only running model under a different id (an alias) is still used, but only after the tables, so a cloud model is never given a local server's window.
    - **Strict probe id matching:** a row matches when its id equals the called id or ends it after a connection prefix (`prefix.id`) or a path (`org/id`) - no substring match, so a local `qwen` never claims a cloud `qwen3-max`.
    - `debug_mode`: new `model.backend_context` block with the listing's `n_ctx` (running), `n_ctx_train` (trained) and `max_model_len`, and `model.live_backend` (`[kind, listed id]` or `null`) showing whether the model was recognized as a live-probe candidate.
    - `outlet` now also accepts `__request__` (needed for the workspace-model and connection lookups); its dunder parameters became keyword-only, which is how Open WebUI passes them.
    - Verified against Open WebUI v0.11.3 (connection lookup `routers/openai.py:get_openai_connection`, 0.10.0+; `app.state.config` on 0.9.x), llama.cpp `master` (2026-09-15), llama-swap `main` (2026-09-13) and vLLM `main`.
- **Internal (no behavior change):** stricter linting (ruff with every rule enabled), the stats-line renderers take a single `_Stats` object instead of six positional arguments, and the most branchy resolvers were split into helpers. Development tooling moved from `requirements-dev.txt` to uv with a committed `uv.lock`, so CI runs exactly the locally locked ruff/mypy/pytest versions (see CONTRIBUTING.md).
- Idea credit for the chat token total: the fork [ArtyCooL/openwebui-token-usage-display](https://github.com/ArtyCooL/openwebui-token-usage-display/commit/f73c618555ca36c15564a1a79fa0df5bd61e30d9).


## [2.5.2]

- **Metadata refresh (no behavior changes).** The docstring frontmatter gains `author_url`, `git_url` and `license`, so the pasted file carries its own provenance, and the description now mentions that workspace/custom ("agent") models resolve context and cost via their base model. The NOTE assumption block was re-verified against Open WebUI v0.10.2 and one stale clause corrected: `message["content"]` is not persisted for *non-streaming* completions either — at 0.10.x both save paths write only the structured `output` array. Comment-only: the content-first / `output`-fallback extraction order already handled this correctly.

## [2.5.1]

- **`context_size_map` now takes precedence over the live models.dev fetch.** It was previously merged into the built-in table, which is consulted *after* the models.dev lookup — so with `fetch_context_from_modelsdev` enabled, an automatic remote match silently overrode your explicit manual entry. It's now resolved in its own tier, right after `override`/`num_ctx` and **before** models.dev and the static table (source `user_map` in the debug payload), matching how `price_map` already beats models.dev for cost. Consequences: a map entry now wins outright on any substring match (even against a longer static/models.dev key — the same semantics as `price_map`); a falsy size (`0`) is skipped and falls through; parsing is per-entry tolerant (one bad value drops only that entry). It's returned uncached, so edits take effect immediately.

## [2.5.0]

- **Workspace/custom models now infer context size and cost from their base model.** Context-window and cost matching previously keyed on the top-level model id, which for a custom model / "agent" is an arbitrary label (e.g. `research`) that matches no context/price table — so context % and estimated/native cost silently went blank unless you mapped the agent id by hand. Both now resolve the model's **`base_model_id`** (the real underlying LLM — the same id the model-name metric shows and the one Open WebUI itself calls) and fall back to the top-level id only when there is no base. A single `context_size_map` / `price_map` entry keyed on the base model now covers every agent built on it; direct base models are unaffected (no `base_model_id` → their own id is used). The `debug_mode` payload's `model.resolved_id` and provider guess now reflect the id actually used for matching.

## [2.4.0]

- **`debug_mode`: provider `cost_details`.** When the provider reports a cost breakdown next to the total (OpenRouter's `usage.cost_details` — `upstream_inference_cost`, `cache_discount`), it's now surfaced under the `cost_debug` block. The displayed cost still uses the authoritative top-level `cost`; this is diagnostics only (the provider-vs-upstream split and any cache discount).
- **`debug_mode`: web-search usage hint.** A new `web_search` block flags whether the response carried server-side web-search citations (`url_citation` → OWUI `sources`), with a citation count and the domains. It's a heads-up that a provider-side search/tool surcharge may not be fully reflected in `usage.cost` (and BYOK engines bill outside the gateway entirely) — cross-check the Activity page. Detection only; the visible stats line is byte-identical.
- **Docs:** added a "Does the cost include tool / function / MCP calls?" section (Open-WebUI-orchestrated tool turns are summed across rounds into the shown cost; only a provider's own server-side tool surcharge outside `usage.cost` is invisible), and strengthened the `estimate`-mode caveat — a token×price estimate can drift several-fold under a gateway's routing / tier / cache pricing, so `auto` (native, authoritative) is preferred.

## [2.3.0]

- **Configurable metric order.** New admin `display_order` valve sets the order of the stats line via a comma-separated list of metric keys (`input, output, total, reasoning, cached, audio, context, time, tps, cost, cost_total, model, source`). The field is **pre-filled with the full default order** for discoverability — reorder or trim it (empty also means default, so it stays fully backward-compatible). Ordering only — the existing `show_*` toggles still decide visibility (removing a key does not hide it, it moves to the end), and enabled-but-unlisted metrics are appended in the default order. Unknown / misspelled keys are ignored and surfaced under a new `display_order` block in the `debug_mode` payload.
- **Configurable line appearance.** New admin valves: `separator` (string between items, default ` · `); `icon_style` — `emoji` (default), `simple` (monochrome unicode, e.g. `↑ ↓ Σ`, context severity `○ ◐ ●`), or `off` (bare values, no icons); and `compact_numbers` (abbreviate the six token counters as `k`/`M`, matching the context-window style). All default to the previous behavior, so the line is byte-identical out of the box.
- **Cost display threshold.** New `cost_min_display` valve hides message/cumulative cost below a USD threshold (default `0.0` shows everything, including `$0.00`).
- Metric order is now **admin-only** — the earlier per-user override was dropped as unnecessary; `UserValves.enabled` (hide the whole line for yourself) is unchanged.

## [2.2.0]

- **Fixed Anthropic cache double-counting behind a proxy (LiteLLM, etc.).** Some proxies fold Anthropic's cache tokens *into* `prompt_tokens` while still reporting the top-level `cache_read_input_tokens` / `cache_creation_input_tokens`; the plugin previously treated those as *additional* to input, inflating both the total token count and the estimated cost (roughly doubling the cached portion). Cache accounting is now unified around an uncached `fresh_input`: cache is detected as a subset of input (OpenAI / DeepSeek / Gemini / Anthropic-via-proxy) or on top of it (native Anthropic), so totals and estimated cost match regardless of how the same call is routed. Provider-reported (`auto`) cost was never affected.
- **Richer `debug_mode` payload for troubleshooting model/cost issues** (still copyable via the "Token Usage & Cost Display - Debug info" source + server log; the visible stats line is unchanged). Four new blocks:
    - **`model`** — sanitized, safe-to-share identity of the selected model: `id`/`name`/`base_model_id`, `owned_by`, `connection_type`, `provider`, `preset`/`is_pipe`/`has_url_idx`, a best-effort `provider_guess`, the `function_calling` mode and other OWUI params. Uses a strict whitelist, so no prompt text, user/session ids, access grants, base URLs or API keys ever appear. Generation params (temperature/top_p/…) are marked unavailable on purpose — Open WebUI strips them before the filter runs.
    - **`cost_debug`** — why the cost came out the way it did: the `cost_mode`, whether a native provider cost was found (and from which key), the resolved **price source** (`price_map`/`models.dev`/`static`/`none`) with the exact **matched key** (`null` is the tell-tale for an id that matches no price entry), the applied per-1M rates, and a full per-component breakdown (billable input, cached, cache-write, output → USD each).
    - **`context_debug`** — how the context-window size was resolved (`override`/`num_ctx`/`user_map`/`models.dev`/`static_table`/`probe`) and which key matched, plus size/used/percent.
    - **`valves`** — a snapshot of the current admin configuration to reproduce issues from a single payload; the two optional local-backend URLs (`llamacpp_url`, `llama_swap_url`) are masked.

## [2.1.0]

- **Message & chat cost.** New `cost_mode` valve: `auto` (default) shows the provider's own reported cost only (OpenRouter `usage.cost`, LiteLLM, ...) and never fetches or guesses; `estimate` additionally approximates cost from models.dev prices (always marked `≈`), with correct cached/reasoning and Anthropic cache-read/write pricing; `off` disables cost entirely. Shows the per-message cost (`💰`) and a running chat total (`💰Σ`) in USD.
- Optional live **models.dev price fetch** (`api.json`, exact per-provider prices, cached ~24h, on by default in estimate mode) with a built-in offline price table as fallback and a manual `price_map` override that always wins.
- **`debug_mode` is now copyable in-chat:** the stats line just gets a small `(debug)` marker, and the full diagnostic payload is attached as a "Token Usage & Cost Display - Debug info" source whose modal renders it as a JSON block with a Copy button and persists with the message (still mirrored to the server log). The previous status line was clamped to one line and couldn't be selected.
- **Minimum lowered to Open WebUI 0.9.0** (was 0.10.0+): the data contracts the plugin relies on - per-message `usage` in the outlet (since 0.9.0) and normalized usage (since 0.8.0) - predate 0.10, so it runs on 0.9.x with graceful degradation; only provider-reported cost in `auto` mode needs 0.10.0+ (use `estimate` on older versions).
- `debug_mode` now writes the full payload to the server/container logs (copyable, never truncated) and shows only a short summary in the chat status line - the previous status-only output was clamped to one line and couldn't be selected.

## [2.0.0] - full rebuild for Open WebUI 0.10.x (breaking: requires 0.10.0+)

- Reworked around 0.10.x **structured output** and **normalized usage**; fixes the "nothing shows" regression on newer Open WebUI.
- **Responses API** support - reasoning and cached tokens are now read from `output_tokens_details` / `input_tokens_details`, not only the Chat Completions shape.
- Correct **Anthropic cache** semantics (`cache_read` / `cache_creation` counted as additional to input).
- **Context-window utilization** display with warning/critical thresholds.
- **Provider-reported timing** (Ollama / llama.cpp) with a labeled wall-clock fallback.
- Token-estimation fallback now reads text from the structured `output` (fixes empty estimates on streaming responses).
- **`tiktoken` is now optional** (soft import; the `requirements:` line was removed) - fixes install failures under uvx / LXC.
- Internal timing-store cleanup fixed (no more unbounded growth).
- Context-window sizes seeded from **models.dev** with an optional **live fetch** (cached ~24h) for always-current values.
- Added current-generation models to the built-in table (Gemini 3.x, GPT-5.x, Claude Opus 4.6+/Sonnet 5 at 1M, Llama 4, DeepSeek V4, GLM 5.x, Qwen3, Kimi K2, MiniMax M3, etc.).
- llama.cpp / llama-swap context-size probing (opt-in).
