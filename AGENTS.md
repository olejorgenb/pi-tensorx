# AGENTS.md

## Project overview

This repository is `@czottmann/pi-tensorx`, a Pi extension package that registers a `tensorx` provider for the [TensorX](https://tensorx.ai/) API (`https://api.tensorx.ai/v1`).

On startup the extension fetches the TensorX model catalog, keeps the tool-capable models, and registers them with Pi using the `openai-completions` API adapter. When no API key is available to fetch the catalog it falls back to the last catalog persisted in Pi's provider store, and failing that registers no models and lets Pi's `refreshModels()` hook populate them once a credential exists.

## Important files

- `extensions/tensorx.ts` — the extension. Fetches the catalog and registers the provider and the `/tensorx-models` command.
- `README.md` — user-facing install, auth, and usage docs.
- `CHANGELOG.md` — per-release notes, shipped in the npm package.
- `package.json` — npm package metadata, Pi manifest, scripts, peer/dev dependencies.
- `.github/workflows/publish.yml` — publishes to npm on a GitHub Release via Trusted Publishing.

## How the extension works

On load it fetches `GET https://api.tensorx.ai/v1/model/info` (on a reduced timeout/retry budget, since pi awaits the extension factory and a stalled endpoint would otherwise hang startup), keeps models with `supports_function_calling: true`, and registers them under the `tensorx` provider via `pi.registerProvider()` with the `openai-completions` adapter. Model metadata is derived from each entry's `model_info` (see `mapCatalog()`): `max_input_tokens` (falling back to `max_tokens`) becomes the context window, `max_output_tokens` becomes the max output, the `*_cost_per_token` fields become pi cost metadata (multiplied to per-million-token cost), `supports_vision` adds image input, and `supports_reasoning` marks a model as reasoning-capable (with a `thinkingLevelMap` from `MODEL_THINKING_LEVELS` for the models that need one — see below). Duplicate model IDs in the catalog are de-duplicated, keeping the first; IDs that differ only in case are folded to one entry, keeping the all-lowercase spelling (the catalog has shipped both `moonshotai/Kimi-K2.6` and `moonshotai/kimi-k2.6`).

The TensorX catalog endpoint requires an API key. Catalog fetches have a per-attempt timeout and retry transient failures (timeouts, network errors, HTTP 429/5xx, invalid responses) with backoff; permanent errors such as a bad key fail fast. At load the extension is still being constructed — there is no `ctx` yet, so no session-scoped way to resolve a saved credential — and `TENSORX_API_KEY` from the environment is the only key source available: when it is set the catalog is pre-fetched on a tighter timeout/retry budget, needed because pi gives extension providers no networked refresh in one-shot modes (`pi -p`, `pi --list-models`). Without it `readCachedModels()` seeds the registration from the last-known-good catalog in pi's provider store; failing that the provider registers with an empty `models` array, and `refreshModels()` fills the catalog in once a credential exists.

Earlier versions shipped a bundled catalog snapshot (`FALLBACK_CATALOG`) on the theory that pi only lists providers with at least one registered model under `/login`. That is not true as of pi 0.84: `getLoginProviderOptions()` in `interactive-mode.ts` iterates `modelRuntime.getProviders()` and filters on `provider.auth.apiKey` / `provider.auth.oauth` only, with no model-count check, and `registerProvider()` accepts an empty `models` array. Verified end to end against 0.84.1 with an emptied snapshot: TensorX still appears under `/login` → API Keys, and the catalog populates a moment after the key is saved, because the login flow fires a networked `refresh({ providers: [providerId] })`. The snapshot was therefore removed — it had already drifted from the live catalog (it claimed a `cache_creation_input_token_cost` for `deepseek/deepseek-r1-0528` that the API reports as `null`).

Note that `GET /v1/model/info` is undocumented. TensorX's public docs cover `GET /v1/models`, which returns only `id`/`object`/`created`/`owned_by` and none of the cost or capability metadata this extension needs. `/model/info` is LiteLLM proxy's built-in route — the response carries LiteLLM's schema (`supported_openai_params`, `mode`, `supports_assistant_prefill`) — so treat it as something that can change without notice. Failure is quiet: `fetchModels()` warns to the console and the catalog stays as-is.

After load, the catalog comes from the `refreshModels(context)` hook passed to `pi.registerProvider()` (pi 0.84.0+). This is how the extension reaches a credential at all after load: pi passes the effective credential to the hook as `context.credential`, and the list the hook returns replaces the registered models. Note that this is a convenience, not a security boundary — extensions run in-process with full Node privileges, and a session-scoped handler can read the same key via `ctx.modelRegistry.getProviderAuth("tensorx")`. `context.credential` is already resolved, so it carries a `/login`-stored key or the `$TENSORX_API_KEY` fallback declared in the registration; do not re-read `process.env` in the hook. `context.allowNetwork` is false while a session is being created and during the credential-sync refresh. It is true in the background refresh pi starts once interactive or RPC mode is up, when the user opens `/model`, and after a `/login` (which fires its own networked refresh for the provider) — unless `PI_OFFLINE` is set; see `allowNetwork: options.allowNetwork ?? this.modelNetworkEnabled` in pi's `ModelRuntime.refresh()`. `pi update --models` does **not** reach this hook: it builds a bare `ModelRuntime` without loading extensions, so it reports success without touching the TensorX catalog (true of both 0.84.1 and 1.12.0). Because session creation and one-shot modes never get the network, a successful fetch is persisted with `context.publish({ persist })` into pi's `models-store.json`; `context.stored` restores it on the next cold start, and `readCachedModels()` reads the same file directly at load. `currentModels` holds the list pi last accepted, and the hook returns it unchanged whenever a refresh cannot improve on it — returning a shorter list would drop models pi already offers. Both the restore from `context.stored` and the post-fetch update assign `currentModels` inside `context.publish({ update })`, never directly: publication is generation-checked, so a superseded refresh cannot overwrite a newer list.

Model IDs are the reason this matters: TensorX renames and retires models, and a stale ID surfaces as a request-time `403 key not allowed to access model` rather than a selection-time error. The live catalog is also key-scoped, so it lists only models the key may use.

Inference uses a saved API key from `/login` or `TENSORX_API_KEY`. The extension also registers `/tensorx-models`, which lists `currentModels` so it reflects refreshes.

## Thinking levels

`MODEL_THINKING_LEVELS` maps pi thinking levels to the `reasoning_effort` values a model accepts. pi derives the levels it offers from `getSupportedThinkingLevels()` (`packages/ai/src/models.ts`): with no `thinkingLevelMap` a reasoning model gets `off`/`minimal`/`low`/`medium`/`high`, `xhigh` and `max` appear only when the map has a (non-null) entry for them, and a `null` entry removes a level. `clampThinkingLevel()` then rewrites a requested level that isn't available to the nearest one that is, scanning up first — which is what keeps a setting carried over from another model from failing the request.

The backends disagree, and only the request tells you: `qwen/qwen3.8-*` accepts `low`, `medium`, `xhigh` and answers anything else with `400 Unexpected reasoning effort <x>. Supported types are xhigh (default), medium, and low.`; `qwen/qwen3.8-2.4t-a95b` additionally rejects `"none"` with `Disabling thinking is not supported`; `z-ai/glm-5.1` rejects `minimal` and `xhigh`. Everything else in the catalog accepted `minimal` through `xhigh` when probed. Note that "accepted" only means no 400 — whether a backend honors `xhigh` is not observable this way, which is why models that merely tolerate a level are left on pi's defaults rather than being given an `xhigh` mapping.

The table is hardcoded because the catalog carries nothing to derive it from: `model_info` has `supports_reasoning` and nothing else about reasoning, `supported_openai_params` does not even list `reasoning_effort` for the qwen3.8 models that clearly accept it, and duplicate entries for the same `model_name` disagree with each other. The 400 text is upstream passthrough, so a backend can change its accepted values without the catalog changing at all.

This is deliberately not the mistake `FALLBACK_CATALOG` was. That snapshot asserted which models exist and what they cost, and drifted silently into wrong prices. This table asserts nothing about the catalog: entries are matched by lowercased ID prefix against whatever the live catalog returns, a renamed model simply stops matching and reverts to pi's defaults, and the worst drift is offering one level too few or too many for a model that changed. `off: "none"` on qwen3.8 is the one entry probed only as "accepted", not verified to disable thinking — the alternative was the status quo, where `off` sent no field at all and the model reasoned at its `xhigh` default.

`fromStoredModel()` re-derives the map from the model ID instead of reading it back from `models-store.json`, so a catalog persisted by an older version of the table picks up the current one.

## Rate-limit errors

The extension registers a `streamSimple` handler whose only job is to inject a `fetch` wrapper (`withRateLimitDetail()`) and hand the call to pi's own `openai-completions` implementation, imported as `openAICompletionsApi()` from `@earendil-works/pi-ai/compat` — the specifier pi's extension loader aliases to its bundled copy (`VIRTUAL_MODULES` / `getAliases()` in `core/extensions/loader.ts`), and the same one pi's own `agent-session.ts` uses.

`completionsApi` is cast to the `ProviderConfig["streamSimple"]` shape on purpose. At runtime there is a single pi-ai — the loader aliases both this package's import and pi-coding-agent's to its bundled copy — but at build time npm may hoist a second copy for this package's devDependency (it currently resolves 0.84.2 while pi-coding-agent pins 0.84.1), and `AssistantMessageEventStream` has a private field, so the two declarations are nominally incompatible and `tsc` rejects the assignment. The cast drops pi-ai's own signature and keeps the one pi actually calls.

A fetch wrapper is the only place a 429 can be explained. The OpenAI SDK raises an `APIError` for any non-2xx, and pi builds the user-visible message from that error alone, so `retry-after` / `x-ratelimit-*` are lost. The `after_provider_response` extension event does not help: before pi 1.6.1 it never ran for error responses, and since then it runs but carries only the status and headers — no body, and no way to change the message. pi renders the failure with `formatProviderError()` (`packages/ai/src/utils/error-body.ts`), which prefers the parsed body over the SDK's message, producing the raw `429: {"message":...}` dump.

Two details in `withRateLimitDetail()` are load-bearing:

- The replacement body is **plain text**, not JSON. `formatProviderError()` prints `<status>: <JSON body>` when the SDK parsed a body object, but returns the SDK's own message when it did not — and for a non-JSON body the SDK folds the text into that message verbatim. Plain text is what turns the output into a sentence instead of a blob.
- The wording must keep "rate limit" and must avoid billing/quota vocabulary. `isRetryableAssistantError()` (`packages/ai/src/utils/retry.ts`) classifies a failed turn by regex over the error text: `NON_RETRYABLE_PROVIDER_LIMIT_ERROR_PATTERN` (`billing`, `quota exceeded`, `out of budget`, `available balance`, `insufficient_quota`) is tested first and wins, then `RETRYABLE_PROVIDER_ERROR_PATTERN` (`rate.?limit`, `429`, ...). Wording the message as a spend problem would silently disable pi's retry of a transient throttle.

The original response headers are preserved on the replacement `Response` (minus `content-length` / `content-encoding`, which described the body that was replaced) so pi's provider-level retry can still read `retry-after` when `retry.provider.maxRetries` is raised above its default of `0`.

Note that pi routes `provider.stream()` through the extension's `streamSimple` too (`composeModelProvider()` in `core/provider-composer.ts`); nothing in pi calls it today — `sdk.ts` streams via `streamSimple` — so the option shapes cannot diverge in practice.

## Development commands

```bash
npm run check          # tsc --noEmit
npm pack --dry-run     # for package/release-sensitive changes
```

`npm run build` is an alias for `tsc --noEmit`. This package ships TypeScript source loaded by pi's jiti runtime; there is no compiled `dist/`.

## Coding conventions

- TypeScript is strict, ESM, NodeNext (`tsconfig.json`).
- Keep code simple and explicit. Avoid abstractions without multiple call sites.
- Pi core imports (`@earendil-works/*`) belong in `peerDependencies` with `"*"`; pinned development versions go in `devDependencies`. Do not add runtime dependencies.

## Packaging and releases

- The package ships the source files listed in `files` (`extensions`, `README.md`, `CHANGELOG.md`), not a build. `npm` also includes `package.json` and `LICENSE.md` automatically.
- Releases run through GitHub Releases: add a `CHANGELOG.md` entry, bump the version, commit, tag `vX.Y.Z`, and create a matching GitHub Release. `publish.yml` triggers on `release: published` and runs `npm publish --provenance` via Trusted Publishing.
- Publish a given version either manually or via a GitHub Release, never both — a duplicate publish fails.

## Git hygiene

- Check `git status --short` before committing or broad edits.
- Do not overwrite unrelated user changes.
- Commit only when explicitly asked.
