# Token Usage & Cost Display

> Copy the **Description** into the Open WebUI "Description" field, and the **Full text** into the post body.

Community page, comments and feedback: https://openwebui.com/posts/token_usage_display_a94ea72f

---

## Description

Shows token counts, reasoning/cached breakdowns, context-window utilization, generation time, tokens/sec, a truncation marker when a response hits its output-token limit, message/chat cost and (opt-in) the remaining OpenRouter balance below each AI response. Reads provider-reported usage across OpenAI (Chat & Responses API), Anthropic, Gemini, Ollama and llama.cpp, with an optional tiktoken fallback. Cost is shown when your provider/proxy reports it (OpenRouter, LiteLLM) and can optionally be estimated from models.dev prices.

---

## Full text

> **GitHub:** [github.com/SmetDenis/openwebui-token-usage-display](https://github.com/SmetDenis/openwebui-token-usage-display) - source code, full documentation, changelog and issue tracker. Please, star it.

**Token Usage & Cost Display** is a filter plugin for Open WebUI that shows detailed token usage statistics below each AI response - rebuilt around Open WebUI's **0.10.x** data model (structured output + normalized usage), compatible back to **0.9.0**, and covering both of OpenAI's APIs, Anthropic, Gemini, Ollama and llama.cpp.

### What it displays

- **Input / output / total** token counts
- **Running chat token total** (`🧮`) - the sum of every response's `Σ` in the chat, the token twin of the `💰Σ` cost total and the only chat-wide number for local/free models that report no cost. The model re-reads the history on every turn, so it counts *processed* tokens and grows much faster than the context window. Hidden on the first turn (it equals `Σ`) and in temporary chats, whose history carries no usage
- **Reasoning / thinking** tokens - OpenAI o3/o4-mini & GPT-5, Gemini 2.5/3 thinking, DeepSeek R1, Claude thinking, etc. (read from both the Chat Completions and the newer Responses API shapes)
- **Cached prompt** tokens - OpenAI prompt cache and Anthropic `cache_read` / `cache_creation` (Anthropic cache is correctly counted as *additional* to input)
- **Context-window utilization** - how much of the model's window you've used, e.g. `8.8k/200k (4%)`; the icon turns 🟠 at 30% and 🔴 at 70% by default (configurable via `context_warn_percent` / `context_critical_percent`). On a response with tool calls (several requests to the model) it shows the last request, while `⬆︎`/`Σ`/cost add up all of them (Open WebUI 0.11+)
- **Generation time** and **tokens/second**
- **Truncation marker** (`✂️ truncated`, next to `⬇︎`) - shown only when the model stopped because it hit its output-token limit, so a cut-off answer is not mistaken for a complete one (Open WebUI 0.12.0+ for Chat Completions / OpenAI-compatible and Ollama models; 0.13.0+ for the Responses API, 0.13.1+ for its streams, where a content-filter stop or a failed stream is flagged too)
- **Cost** - the cost of the message and a running total for the chat: the provider's own reported cost when available (OpenRouter, LiteLLM, ...), or an optional estimate from models.dev prices (always marked `≈`)
- **OpenRouter balance** (`💳`, off by default) - what is left on your OpenRouter account, asked from OpenRouter after each response (see below)
- **Audio** tokens (off by default) and the **base model name** for workspace models

**Example output:**

`⬆︎ 8,204 · ⬇︎ 586 · Σ 8,790 · 🧮 31,460 · 🧠 412 · 💾 4,096 · 📐 8.8k/200k (4%) · ⏱ 3.1s · ⚡ 189.0 t/s · 💰 $0.0284 · 💰Σ $0.1120`

Each metric only appears when it has a value, so the line stays clean for models that don't report detailed breakdowns.

### How it works

The filter reads Open WebUI's **normalized usage** attached to the response, so it works consistently across providers and response types:

- **Providers:** OpenAI (Chat Completions **and** Responses API), Anthropic, Google Gemini, Ollama, llama.cpp, and any OpenAI-compatible endpoint.
- **Token counts** come straight from the reported usage. When a provider reports no usage, the plugin falls back to **tiktoken** estimation over the response text (extracted from the 0.10.x structured `output`).
- **Timing / tokens-per-second** prefer the provider's own numbers where available (Ollama `eval_duration`, llama.cpp `timings`). Otherwise a wall-clock measurement is shown, prefixed with `~` to indicate it's approximate - on Open WebUI 0.11.2+ it starts at the first request to the model, so web search and RAG before it are left out (tools that run between requests still count); older versions start it when the message is sent.

### Context-window detection

The context window size is resolved in this order:

1. **Manual override** valve (if set)
2. **`num_ctx`** captured from the request (Ollama / local models)
3. **Your `context_size_map`** - an explicit user override, so it wins over the automatic sources below (mirrors how `price_map` beats models.dev for cost)
4. **The running window, asked through the model's own Open WebUI connection** - automatic, for llama-swap and a llama.cpp router only (detected from the model listing, so cloud providers are never asked). The plugin reuses that connection's URL, API key and prefix - nothing to configure. llama-swap: `/running` must show the model loaded, then `/props?model=` reports the real window, including one picked by llama.cpp's `--fit`; llama.cpp router: `/props?model=&autoload=false`. A model that is not loaded is never asked, so a probe cannot trigger a model swap
5. **What the serving backend reports for the model** - automatic, no network: llama.cpp (builds since May 2026) and llama-swap (with `capabilities.context` set) list the running window as `meta.n_ctx` in `/v1/models`, vLLM as `max_model_len`, and Open WebUI hands that listing to the plugin. This is your server's real `--ctx-size`, not the model's trained maximum
6. **llama.cpp / llama-swap probe** - optional, opt-in via URL valves, for backends not reached through an Open WebUI connection; asks llama.cpp `/v1/models` (then `/props` on older builds) or llama-swap `/running` (then `/props?model=` for a loaded model), and wins over the tables only when the row matches the called model's id
7. **Live models.dev lookup** - optional, opt-in; fetches current sizes and caches them (default off, for privacy)
8. **Built-in table** - from [models.dev](https://models.dev), refreshed before every release, covers the popular OpenAI / Anthropic / Gemini / Llama / DeepSeek / Grok / Mistral / Qwen / Kimi / GLM / MiniMax / Cohere families
9. **A probed backend's only running model, when its id differs from the called one** (an alias) - last, because with a cloud model called it would be another model's window

**Workspace models resolve via their base model.** For a custom model / "agent" built on a base model, matching (context size **and** cost) uses the model's **`base_model_id`** - the real underlying LLM - not your custom model id, which is an arbitrary label (e.g. `research`) that carries no provider token. So a single `context_size_map` entry keyed on the base model (or a models.dev match on it) covers every agent built on it - you don't need to map each custom id separately. Direct base models are unaffected: they have no `base_model_id`, so their own id is used.

Because vendors ship new versions with different context sizes constantly, enable the **live models.dev fetch** valve if you want always-current numbers; the built-in table is the offline default.

### Cost

Cost has three modes, set by the **`cost_mode`** valve:

1. **`auto`** (default) - show cost **only when your provider or proxy reports it** in the usage payload (e.g. OpenRouter's `usage.cost`, a LiteLLM proxy). Nothing is fetched or estimated - this is always the real, billed number.
2. **`estimate`** - additionally *approximate* the cost from [models.dev](https://models.dev) prices whenever the provider reports none. Estimates are always marked `≈`.
3. **`off`** - never show, compute or fetch anything cost-related.

In `estimate` mode the price is resolved as: your manual **`price_map`** valve → live models.dev `api.json` (per-provider prices, cached ~24h, on by default in this mode) → a built-in offline price table. Cached and reasoning tokens are priced correctly (cached input at the discounted cache-read rate; Anthropic cache-read/write counted on top of input). `price_map` matches any part of the model id; models.dev and the built-in table match only the model's own id, also behind a provider prefix (`openai/…`, a connection's `prefix.`), so a related model never borrows its neighbour's price. The built-in table is rebuilt from models.dev before every release with the vendors' own models of the last 4 months - a fallback for when models.dev cannot be reached.

Both the **message** cost (`💰`) and a running **chat total** (`💰Σ`) are shown; the total is summed from each message's own reported/estimated cost.

> **Estimates are approximate on purpose.** models.dev lists *published* per-provider prices - your real bill can differ, sometimes by a large multiple. A gateway like OpenRouter routes the same model id to different upstream providers (primary / fallback / BYOK) at different prices and applies cache, tier and long-context adjustments a static table can't see, so a token×price estimate can drift several-fold on tier-priced models; matching an arbitrary model id to a provider is also best-effort. When you need the exact figure, use a provider/proxy that reports `cost` in usage - `auto` mode is then the **authoritative billed number** (it can't be reconstructed from tokens), so prefer it over `estimate`; treat any `≈` number as a ballpark.

### Does the cost include tool / function / MCP calls?

**Yes - for the tools Open WebUI runs itself.** A tool / function / MCP call is just extra tokens across several LLM round-trips: the provider bills the tool schema and results as ordinary input/output tokens (there is no separate "function-calling fee"), and Open WebUI **sums the reported `cost` across every round** of a multi-round tool turn. So `💰` and `💰Σ` already cover the whole turn, not just the final call - the line simply mirrors the provider's own `usage.cost`.

What no client-side display can capture is a surcharge the provider charges *on top of* tokens and does **not** put into `usage.cost`. The main example is a gateway's **own server-side** web search / tools - OpenRouter's `web` plugin / `openrouter:web_search`, the `:online` suffix - which add a per-request fee; a BYOK search engine (e.g. Firecrawl) is billed entirely outside the generation. When such a surcharge is folded into the response's `usage.cost`, it's shown; when the provider bills it separately (BYOK, or only on your Activity page), it isn't. Turn on `debug_mode` to see a `web_search` hint (did the response carry web citations?) and the provider's `cost_details` split under `cost_debug`.

### OpenRouter balance

Turn on **`show_balance`** to see the remaining OpenRouter account balance (`💳 $17.05`, or `-$3.10` below zero) right after the chat cost - the account's `total_credits - total_usage` from OpenRouter's `GET /api/v1/credits`.

- **No key to configure** for a model served through an Open WebUI connection to `openrouter.ai`: the plugin reuses that connection's key and sends it to `https://openrouter.ai/api/v1/credits` and nowhere else. Models on other connections are never asked about. Only a bearer-auth connection has a key to reuse; for a session/OAuth one, set `openrouter_api_key`.
- **`openrouter_api_key`** - an optional key that replaces the connection's. An ordinary API key is enough: OpenRouter's docs say a management key is required, but any key of the account gets the same numbers (checked 2026-11-03). Don't use a management key - it can create and delete every key on the account. **Valves are not a safe place for a key**: the field is masked on screen, but every Open WebUI admin can read it back and any other function or tool on the server can read it. Use it at your own risk.
- **Admins only by default** - it is the account owner's money, and the stats line stays in the chat history and in shared chats. `balance_for_all_users` shows it to everyone.
- **OpenRouter behind a proxy** (e.g. LiteLLM): set `openrouter_api_key` and `balance_on_every_model`; the balance then appears under every model's responses.
- **Asked on every response, not cached**, so consecutive messages never show a frozen number; the stats line waits for it (up to 2 s). OpenRouter settles a charge shortly after a response ends, so the balance may not include the message it is shown under yet.

### Configuration

- Every metric can be toggled on/off via admin **Valves**.
- Users can disable the display entirely through **UserValves**.
- **Native prefill speed** (`⏩ prefill … t/s`, `show_prefill_tokens_per_second`) is separate from output speed. Reads llama.cpp prompt timings; vLLM streamed Chat Completions need `--enable-per-request-metrics --enable-prompt-tokens-details` and the Open WebUI model's Usage capability. vLLM timing is held only in per-call metadata, never written into response chunks or saved usage. Cached tokens and queue wait are excluded; each model call resets the measurement, even if no usage arrives. Ollama prefill is hidden because Open WebUI omits its cached-token count. `prefill_min_tokens` defaults to 64 (set 0 to disable); missing timing hides the field. See the README's [prefill setup](https://github.com/SmetDenis/openwebui-token-usage-display#prompt-processing-speed-prefill).
- **Metric order is configurable** via the admin `display_order` valve (comma-separated keys: `input, output, finish, total, tokens_total, reasoning, cached, audio, context, time, prefill, tps, cost, cost_total, balance, model, source`). The field comes **pre-filled with the default order** — just reorder or trim it (empty also means default). It only *reorders*: visibility stays governed by the `show_*` toggles, so removing a key does **not** hide it — the metric just moves to the end, like any enabled-but-unlisted one.
- **Line appearance is configurable** (admin): `separator` (string between items, default ` · `), `icon_style` (`emoji` default / `simple` monochrome unicode / `off` bare values), and `compact_numbers` (abbreviate the seven token counters as `k`/`M`, e.g. `12,345 → 12.3k`, matching the context style).
- Context detection is configurable: manual size override, a custom `{"model-substring": tokens}` map, the live models.dev fetch toggle, and optional llama.cpp / llama-swap URLs.
- Cost is configurable: `cost_mode` (`off` / `auto` / `estimate`), a running chat-total toggle, a `cost_min_display` threshold that hides negligible amounts (default `0.0` shows everything), a manual `price_map`, and the live models.dev price-fetch toggle.
- OpenRouter balance: `show_balance`, `openrouter_api_key`, `balance_for_all_users`, `balance_on_every_model` (see above).
- Audio tokens are off by default since few models use them.

### Troubleshooting

The fastest way to find out *why* a metric is missing is to turn on the **`debug_mode`** valve and open the **"Token Usage & Cost Display - Debug info"** source under the message (it's also mirrored to the server log). The `cost_debug`, `context_debug`, `model` and `valves` blocks name the exact broken link — the cases below map those fields to a fix.

**Nothing shows below the response at all (no tokens).**
The provider returned no `usage`. In streaming — Open WebUI's default — most OpenAI-compatible endpoints only send a usage chunk when the request explicitly asks for one. Enable the model's **Usage** capability (Workspace → Models → *your model* → Capabilities → **Usage**); it is **off by default** and is what makes Open WebUI send `stream_options: {include_usage: true}`. Behind a LiteLLM proxy you can instead force it globally with `general_settings: { always_include_stream_usage: true }`. Non-streaming responses carry `usage` regardless. Also confirm the filter is active and attached to the model, and that Functions are not switched off server-wide: `ENABLE_FUNCTIONS=false` (Open WebUI 0.12.0+) or the master switch `ENABLE_PLUGINS=false` disables every filter - then `debug_mode` prints nothing to the server log either.

**Tokens show but cost is blank, and `cost_mode` is `auto`** (`cost_debug.native.found: false`).
In `auto`, cost appears only when your provider/proxy reports it **inside the response body** `usage`. The important gotcha: **a LiteLLM proxy returns its cost in the `x-litellm-response-cost` HTTP header by default, and Open WebUI does not read that header** — so `auto` never sees it. Move the cost into the body with `litellm_settings: { include_cost_in_streaming_usage: true }`. That is the only flag of its kind and it applies to **streaming only** — a non-streaming `/chat/completions` body never carries cost. Once set, `auto` shows the exact billed number. Otherwise switch to `cost_mode: estimate` for an approximation (always marked `≈`).

**`cost_mode` is `estimate` but cost is still blank** (`cost_debug.price.matched_key: null`).
The model id matched no price entry. This is common when Open WebUI exposes a **display name** (e.g. `Anthropic - Opus`) instead of a canonical id (`claude-opus-4-…`) — there is no recognizable token to substring-match. Add a `price_map` keyed to a substring of that id, e.g. `{"anthropic - opus": {"input": 5.00, "output": 25.00, "cache_read": 0.50, "cache_write": 6.25}}` — or rename the model / set the LiteLLM `model_name` to a canonical id, which makes prices, context sizes **and** models.dev all match automatically. For a **workspace/custom model** the id matched is its `base_model_id` (since v2.5.0), so key the `price_map` on the **base** model, not the agent id.

**Context shows the model's maximum, not your local server's `--ctx-size`** (`context_debug.source: static_table`, e.g. `131.1k` for Qwen3 on a llama.cpp started with `--ctx-size 16384`).
The backend did not advertise its running window. Behind llama-swap or a llama.cpp router the connection probe needs the model listed through Open WebUI's connection to it (a connection restricted to hand-typed model ids has no listing to detect it from) and bearer or no auth. Otherwise update llama.cpp (its `/v1/models` lists `meta.n_ctx` since May 2026) and refresh Open WebUI's model list, set `capabilities.context` in llama-swap, set the `llamacpp_url` / `llama_swap_url` valve, or add a `context_size_map` entry. `model.backend_context` in the debug payload shows the running (`n_ctx`) and trained (`n_ctx_train`) windows the listing carries.

**Context % is missing or wrong** (`context_debug.matched_key: null`, `size: null`).
Same id-matching problem, for the context table. Add a `context_size_map` (e.g. `{"anthropic - opus": 1000000}`), enable the `fetch_context_from_modelsdev` valve, or use a canonical id. For a **workspace/custom model** matching uses its `base_model_id` (since v2.5.0), so key any map on the **base** model, not the agent id. Note: a connection `prefix_id` (which prepends `prefix.`) does **not** break matching — the original slug is still a substring; only a rename that alters the model-family token (e.g. `claude-opus-4.8` vs a `claude-opus-4-8` table key) does.

**`show_balance` is on but no `💳`** (`balance.status` in the debug payload).
`admins_only` - you are not an admin (see `balance_for_all_users`); `not_openrouter` - the model's connection is not `openrouter.ai` (behind a proxy, set `openrouter_api_key` and `balance_on_every_model`); `no_key` - the connection has no bearer key and `openrouter_api_key` is empty; `error <code>: <message>` - OpenRouter's own refusal. `balance.key_source` shows which key was used; the key itself is never in the payload.

**Anthropic cost or token totals look roughly doubled behind a proxy.**
Fixed in **v2.2.0** — upgrade. Some proxies (LiteLLM) fold Anthropic's cache tokens into `prompt_tokens` while still reporting the top-level cache fields, and older versions counted them twice.

**Found a bug, or none of the above helped?** Please [open an issue on GitHub](https://github.com/SmetDenis/openwebui-token-usage-display/issues) and attach the `debug_mode` payload — it is sanitized (no prompts, ids or secrets) and names the exact broken link, which makes most reports fixable from a single paste.

### Notes & limitations

- For providers that **don't** report a generation duration (OpenAI, Anthropic), time and t/s are measured as wall-clock and marked `~`; it starts at the first request to the model on Open WebUI 0.11.2+ (before that, at send time, so web search / RAG are included), and tools that run between requests count. Local providers (Ollama, llama.cpp) report real generation time and are unaffected.
- When Open WebUI (0.12.5+) reports that a request of the turn sent no token count, every token number of that response is marked `≈`: the real counts are higher.
- On Open WebUI 0.12.5+, a response with tool calls whose usage comes in Anthropic's own format (from a pipe or a pass-through proxy; LiteLLM and OpenRouter convert it) gets its cache summed over all requests. `📐` then adds the average cache per request, marked `≈` - a close estimate that runs a little low.
- On Open WebUI 0.14.1+, a gateway that sends `input_tokens_details: null` with its usage (new-api does) makes Open WebUI drop the whole-response cache count, so on a response with tool calls `💾` shows the last request only and an estimated cost comes out too high.
- In multi-round tool turns, Open WebUI only carries the last round's timing fields (Ollama, llama.cpp), so those can reflect the final round rather than the whole turn. The truncation marker likewise reflects the last request of the turn.
- Open WebUI 0.13.0 can compact a long chat more cheaply by replaying it to the provider's prompt cache, but only for models with no filter function attached. On a model with this plugin (or any other filter) compaction works as in 0.12.x; Open WebUI decides this, the plugin cannot change it.
- Side chats (`/side`, `/btw`, Open WebUI 0.13.0+) are temporary chats: the chat totals (`🧮`, `💰Σ`) equal the current message there and are hidden.
- In a Realtime voice call (Open WebUI 0.12.0+), replies the voice model speaks on its own never pass through filters, so they get no stats line; questions it hands to the chat model are ordinary responses and do.
- Estimated cost (`≈`) is a ballpark from published models.dev prices, not your invoice; long-context tier pricing isn't modelled and, when the model can't be mapped to a provider, no estimate is shown. Provider-reported cost (`auto` mode) is exact.

### Changelog

The full version history is maintained on GitHub: [CHANGELOG.md](https://github.com/SmetDenis/openwebui-token-usage-display/blob/main/CHANGELOG.md)
