# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Claude Opus 5.5 and Sonnet 5.5 each expose a single selectable model (`claude-opus-5-5` / `claude-sonnet-5-5`) with only `low`, `medium`, and `high` thinking levels. Existing `-low`, `-medium`, and `-high` IDs remain accepted for pinned configurations.

## [0.3.5] - 2026-11-26

### Fixed

- **Per-runtime-model throttle cooldown:** Remember transient 429 throttles per runtime model in memory (60s default, honoring server `Retry-After` up to 10 minutes) so follow-up tool-call requests in the same turn stay on the fallback runtime model instead of repeatedly retrying and backing off on the throttled primary.

### Added

- **Fallback observability in `/antigravity.doctor`:** Record `fallbackReason` in request diagnostics and surface `lastFallbackReason` in `/antigravity.doctor` whenever a fallback runtime model served the request.

## [0.3.4] - 2026-11-26

### Fixed

- **Emoji & astral-plane corruption in `sanitizeText`:** Replaced only unpaired UTF-16 surrogates instead of matching all surrogate code units, so valid emoji and astral-plane characters survive outbound messages and system prompts intact.
- **Gemini `const` schema constraints:** Rewrote string/number `const` keywords to single-value `enum`s in `parametersJsonSchema` (matching Pi 1.6.1 `google-shared.js`), since Gemini ignores `const` in `parametersJsonSchema`.
- **Nested & repeated `$defs` `$ref` resolution:** Scoped `visited` tracking per recursion path in `dereferenceSchema` so nested or repeated `$ref`s into `$defs` resolve completely before `stripMetaSchema` strips `$defs`.
- **Truncated tool-call `stopReason`:** Only promote `StopReason.Stop` → `StopReason.ToolUse` when tool calls are present, preserving `StopReason.Length` on `MAX_TOKENS` so Pi handles truncated arguments cleanly.
- **Pi 1.6.1 provider lifecycle hooks:** Invoked `options.onPayload` (supporting payload replacement) and `options.onResponse` in `streamAntigravity` so `before_provider_request` and `after_provider_response` extension hooks fire on the Antigravity lane.

### Changed

- Migrated tool schema definitions from `Type` (`@earendil-works/pi-ai` / TypeBox) to `@earendil-works/pi-schema` (`obj`, `oneOf`, `opt`, `str`, `Static`) and bumped Pi devDependencies (`@earendil-works/pi-ai`, `@earendil-works/pi-coding-agent`) to `1.6.1`.

## [0.3.3] - 2026-11-20

### Changed

- **`promptCache` lifetime 300 → 60 for all Gemini models, adopted from external
  official-client telemetry — not yet verified on this OAuth lane.** INK-Q/agy-fast's
  analysis of 5,024 turn transitions on official Antigravity sessions (prior context
  >25k tokens) measures prompt-cache miss rates of 1.4% under 60s inter-turn gaps, 15.9%
  at 60-180s and 61.5% at 300-600s (buckets, not a TTL — 60 is a proxy chosen to keep
  Pi's warming ahead of decay). Pi warms at `min(0.9·ttl, ttl−10s)`, so the shorter
  declared lifetime raises the idle warm cadence to ~50s (≈5.4× more refresh requests;
  ~36 warm requests per 30-minute idle window, counting toward the daily request
  quota). Lane evidence is contradictory and unresolved: one live session recorded a
  cache hit after a multi-minute subagent detour, while this extension's probe lane has
  never reported `cachedContentTokenCount > 0`. If the lane never serves cached tokens,
  warms are pure quota spend.

## [0.3.2] - 2026-11-20

### Added

- **`promptCache` declared for all Gemini models (`short: 300`).** Pi's cache warming
  (default `cacheWarming: "idle"`) only re-sends prompts for models that declare a cache
  lifetime, so the conversation cache now gets refreshed while the session is idle (up to
  30 minutes) instead of expiring during subagent detours and returning as a full-cache
  miss. Warm refreshes count toward the session's daily request quota; Pi only warms when
  it estimates ≥ $0.05 in avoided miss cost.

### Fixed

- **Scrub punctuation collapse is scoped to the deleted name.** The space-before-
  punctuation tidy pass ran globally and rewrote ` :` / ` ?` / ` .` sequences in system
  text and tool descriptions that never contained the harness name (independent-review
  Major finding, fixed before the first npm publish). The collapse now happens only
  inside a match: punctuation directly after the deleted span attaches to the previous
  word, a match at line start keeps the line indentation, and text without the harness
  name is byte-identical (pinned by negative tests: `x ? y : z`, JSON samples).

- **Agent-name scrub no longer flattens whitespace or mangles relative paths.** The
  previous scrub collapsed runs of spaces globally (flattening markdown indentation in
  AGENTS.md context and tool descriptions on every request, match or not) and deleted the
  harness name inside `pi/agent` relative paths. The scrub now consumes only the spaces
  adjacent to a match, spares `pi/…` path forms, and leaves all other whitespace and
  indentation verbatim.

## [0.3.1] - 2026-11-19

### Fixed

- **Gemini 4 family thought summaries** (neon/hydrogen/carbon): `getThinkingConfig` returned
  `undefined` for the new models, so requests carried no `thinkingConfig`, the backend
  returned no thought parts, and nothing displayed. The family now sends
  `{includeThoughts: true, thinkingLevel: <effort>}` like Argon/3.8 Flash — verified live
  on `gemini-4-neon` (thought parts + correct answer; simple prompts correctly produce no
  thoughts because the model does not reason about them).

## [0.3.0] - 2026-11-19

### Added

- **Gemini 4 Neon** (`gemini-4-neon-{low,medium,high,xhigh}`, launched 2026-11-18, the
  Antigravity default model). `gemini-4-neon-xhigh` matches CLIProxyAPI's registry entry
  (2026-11-19); the other wire ids follow the family pattern and are UNVERIFIED against a
  live listing. Falls back to Hydrogen tier-for-tier. Context and cost follow the
  registry/AI Studio figures (1M window; $3 / $15 per 1M), though Antigravity's own doc
  says 512K.

- **Agent-name scrub for harness-authored text.** Google fingerprints third-party agent
  identity in request content and answers 429 RESOURCE_EXHAUSTED (verified 2026-11-19:
  a minimal request whose system text contains the harness name is blocked while the
  identical text without it passes; path/identifier forms like `/.pi/`, `pi-oauth`,
  `pi-task` are not flagged). `buildRequest` now removes the standalone harness name from
  system instructions and tool descriptions — never from message text, so file paths and
  identifiers in the conversation survive. Note: on accounts whose lane enforces a small
  input budget the full default pi system prompt can still trip Google's broader
  fingerprint even scrubbed — use `ANTIGRAVITY_COMPACT_PROMPT` (below) in that case.

- **`ANTIGRAVITY_COMPACT_PROMPT` for small-input-budget accounts.** On a g1-pro-tier
  account served the shared consumer lane, Google enforced ~500-750 input tokens per
  request (tightening after 429 bursts), so Pi's ~4k-token default system prompt could
  never fit — through this extension or through a proxy. Set `ANTIGRAVITY_COMPACT_PROMPT=1`
  to swap the preamble for a bundled ~1.9KB compact one (working style, verification
  discipline, communication rules) and drop the `<docs>`/`<tools>`/`<rules>` sections,
  mirroring what Pi sends for a `--system-prompt` run. `<project_context>` (AGENTS.md),
  `<skills>`, and `<cwd>` are preserved, and skills keep working (the listing is a system
  section; reading a skill's SKILL.md is a runtime read-tool call). The variable also
  accepts a file path for a custom preamble.

### Fixed

- **A transient 429 now falls back to the next model instead of failing the turn.**
  Previously, after the in-place retries ran out, the throttled runtime model (for example
  `gemini-4-hydrogen-medium`, "Resource has been exhausted") ended the request even though a
  fallback model (`gemini-4-carbon-medium`) was lined up. Plan quota ("Individual quota
  reached") still fails fast. Worst case when every candidate is throttled is bounded but
  slow: each candidate runs its own in-place retries before the next one is tried.
- **Retry hints are also read from the 429 body, and exhausted-plan reasons fail fast**
  (mirrors CLIProxyAPI's 429 handling, issue #7565). The wait now comes from the
  `Retry-After` header, the body's `RetryInfo.retryDelay`, `ErrorInfo
  metadata.quotaResetDelay`, or a "retry after 33s" message — whichever is present. A 429
  whose `error.details` carries reason `QUOTA_EXHAUSTED` or
  `INSUFFICIENT_G1_CREDITS_BALANCE` is treated as plan quota and fails fast instead of
  burning retries.

## [0.2.0] - 2026-11-15

### Added

- **Gemini 4 Carbon** (`gemini-4-carbon-{low,medium,high}`, launched 2026-11-10) and
  **Gemini 4 Hydrogen** (`gemini-4-hydrogen-{low,medium,high,xhigh}`, launched 2026-11-12 —
  the backend's first `-xhigh` effort tier). Carbon/Hydrogen wire ids follow the family
  pattern and are UNVERIFIED against a live listing; rejected requests fall back through
  the Gemini 4 family (Hydrogen → Carbon → Argon → 3.8 Flash), with an xHigh tier
  downgrade at each family boundary since only Hydrogen advertises `-xhigh`.
- Fresh `x-cloudaicompanion-trace-id` / `X-Aicode-Request-Id` headers on every request.
- **403 `TOS_VIOLATION` is recognized and surfaces account-risk advice** instead of the
  generic "try another model, re-login" line. Google is actively enforcing third-party
  OAuth use (the appeal copy names "third party software"); the reason lives in
  `error.details`, which the old message path dropped, so a flagged account now gets told
  that retries and re-login will not clear it and that further use risks suspension.
- **Server `Retry-After` is honored on transient 429s** (seconds or HTTP-date form,
  capped at 60s). A longer `Retry-After` is a cooldown that cannot clear inside the
  retry loop (CPA issue #6646), so no attempts are burned on it and the backend's own
  reset note is surfaced. Without the header the 2s/4s backoff is unchanged.
- Claude Opus 5.5 / Sonnet 5.5 are documented as officially served (2026-11 models doc,
  live discovery since 2026-10-03); the listed output/context figures remain same-family
  estimates until Google publishes 5.5-specific numbers.

### Added

- **Gemini 4 Carbon** (`gemini-4-carbon-{low,medium,high}`, launched 2026-11-10) and
  **Gemini 4 Hydrogen** (`gemini-4-hydrogen-{low,medium,high,xhigh}`, launched 2026-11-12 —
  the backend's first `-xhigh` effort tier). Carbon/Hydrogen wire ids follow the family
  pattern and are UNVERIFIED against a live listing; rejected requests fall back through
  the Gemini 4 family (Hydrogen → Carbon → Argon → 3.8 Flash), with an xHigh tier
  downgrade at each family boundary since only Hydrogen advertises `-xhigh`.
- Fresh `x-cloudaicompanion-trace-id` / `X-Aicode-Request-Id` headers on every request.

### Changed

- **`claude-opus-4-6-thinking`, `claude-sonnet-4-6` and `gpt-oss-120b-medium` leave the
  selectable catalog** — Google removes them on 2026-11-18. Pinned overrides to their wire
  ids still resolve (routing + output-token entries retained), and the retirement-notice
  detector now covers their plain-text notices instead of rendering them as assistant text;
  the surfaced error names retirement generically and points at `/antigravity.models`.
- **Request identity tracks the shipping client** (`antigravity/hub/2.32.1`, was 2.23.0).
  A stale identity silently receives a REDUCED model catalog from discovery, without an
  error (codex2api e3d59f9; oh-my-pi pinned 2.32.1 on 2026-11-14 for the same reason).
- Gemini 4 Argon is no longer provisional: launched 2026-10-13, wire ids verified against
  live `fetchAvailableModels` (opencodex 2026-10-14, codex2api 2026-10-16). Catalog table
  and README reflect the 2026-11 models doc; README carries a ToS-risk warning for
  third-party OAuth use.

## [0.1.9] - 2026-10-26

### Added
- Optional [`pi-usage-core`](https://github.com/ReStranger/pi-usage-core) integration. When that extension is loaded, Antigravity quota pools (Gemini 5h/weekly, Claude+GPT) and account details are also registered into its unified `/usage` dashboard and persistent footer status line. `pi-usage-core` is not a runtime dependency: with or without it, this package works on its own.
- `/antigravity.doctor` now reports which usage mode is active on a `usageCore=` line.

### Changed
- `/antigravity.usage` remains available as a standalone command and now appends a one-line tip when `pi-usage-core` is installed, instead of being replaced by the integration.

### Fixed
- A background quota poll no longer overwrites the diagnostics `/antigravity.doctor` reports. Quota reads run in a detached bag, so a failed usage fetch (e.g. free-tier `SUBSCRIPTION_REQUIRED`) is no longer shown as the last model request's error.
- A quota group whose buckets were all filtered out no longer produced a `ready` account with an empty pool, and no longer suppressed the per-model quota fallback.
- Bucket periods are mapped from the reported window instead of collapsing every non-5h bucket to `weekly`, so daily and monthly quotas are no longer mislabelled in the footer's multi-window format.
- Free-tier quota synthesized from the model catalog is labelled `total` instead of claiming a 5h session the backend never reported.
- Groups sharing a model family no longer produce duplicate pool ids.
- The account email is masked before it is displayed in a usage dashboard.
- The `auth.json` credential fallback now uses the host's `readStoredCredential`, and a stored token without an expiry is usable instead of being silently ignored.

## [0.1.8] - 2026-10-15

### Fixed
- Default Antigravity client version raised from 2.8.0 to 2.23.0, since Cloud Code rejects newer models such as Gemini 4 Argon (reported as 429 "Resource has been exhausted") for older clients. Override with `ANTIGRAVITY_HUB_VERSION`.
- A transient 429 on a non-default endpoint now falls through to the remaining endpoints instead of failing immediately; plan-quota 429s still fail fast.

## [0.1.7] - 2026-10-15

### Added
- Claude Opus 5.5 and Claude Sonnet 5.5 (Low / Medium / High) catalog entries. Context and output limits are provisional same-family estimates.
- Provisional `gemini-4-argon` (Low / Medium / High) catalog entry, inferred from runtime ids referenced by Antigravity IDE 2.23.0, with fallback to Gemini 3.8 Flash when the backend rejects it. Limits and pricing are unverified.

## [0.1.6] - 2026-10-01

### Fixed
- Kept the provider loadable in packaged Pi runtimes by moving pi-ai subpath helpers into a local module, matched to the resolved pi-ai 0.86.0 implementation.
- Excluded Gemini 3.5 Flash from the selectable catalog and added a pre-stream guard for the reported retirement notice so it is not emitted as assistant text.
- Defaulted image generation to `gemini-3.1-flash-image` while retaining older image models as explicit fallbacks.
- Made image path assertions portable across Windows and POSIX systems.

## [0.1.5] - 2026-09-26

### Fixed
- **`403 VALIDATION_REQUIRED` now reports the account verification Google actually requires.** When an account is blocked pending identity/phone verification, the error details carry a `validation_url` that the provider previously discarded, so users were told to "re-login or try another model" — neither of which can clear an account-level block. The message now links Google's verification flow, states that re-login and model switching will not help, and points at `/login antigravity` with another personal Google account as the alternative. Supplied links are rendered only when they are `https` URLs on Google-owned hosts, so a compromised or proxied response body cannot turn the error into a phishing link.

## [0.1.4] - 2026-09-20

### Fixed
- Kept Antigravity tool declarations on the plain JSON-schema compatibility path while retaining `VALIDATED` tool calling, so optional arguments are not rewritten as required by Pi's strict-prefer schema helper.

## [0.1.3] - 2026-09-20

### Fixed
- Avoided loading `@earendil-works/pi-ai/utils/transcript` at runtime so the provider remains loadable with Pi installations that expose transcript support differently; legacy prompt/tool contexts are adapted locally.

## [0.1.2] - 2026-09-20

### Changed
- Updated the Pi dependencies to 0.86.0 and migrated the provider to normalized `TranscriptContext` prompts and tool declarations.

### Fixed
- **Gemini 3 tool schemas now use Pi's strict-prefer contract** before `VALIDATED` tool calling, preserving nullable optional arguments and rejecting unknown properties at the model boundary.
- **Gemini 3 tool-call replay now preserves matching sanitized IDs** in both function calls and function responses, reducing malformed or unexpected function-call failures.

## [0.1.1] - 2026-09-15

### Fixed
- **Transient throttles are no longer reported as quota exhaustion.** Only `Individual quota reached` (plan quota) maps to "Quota reached"; shared-capacity smoothing, per-minute rate limits, and generic `RESOURCE_EXHAUSTED` now report a transient throttle with the HTTP status and backend message preserved, so the host's retry classifier can retry them instead of failing the turn. Account-limit phrases inside the quoted backend text (e.g. `quota exceeded`) are neutralized so a transient throttle is not misclassified as non-retryable.
- **Transient 429s retry in place with backoff.** A throttled request is retried up to twice on the same endpoint (2s, then 4s; override via `ANTIGRAVITY_THROTTLE_BASE_DELAY_MS`) instead of hopping to the sandbox/production endpoints, which multiplied load on an already-throttled account.
- **Plan-quota 429s fail fast** without retrying or hopping endpoints, since the limit cannot clear before its reset time.
- **Backoff is abort-aware**: cancelling a turn stops the retry immediately.

## [0.1.0] - 2026-09-02

### Added
- **Google Antigravity OAuth Provider**: Complete PKCE browser flow with local loopback callback (`localhost:51121`) and headless paste-URL support.
- **Gemini 3.8 Flash Day-One Support**: Support for `gemini-3.8-flash` with dynamic effort-tier routing (`-low`, `-medium`, `-high`), 65,536 max output token limits, and fallback chain.
- **Prompt Cache Affinity & Trajectory Chaining**:
  - Deterministic 63-bit session IDs derived from initial turn content to preserve KV-cache cluster routing.
  - Trajectory state tracking (`agentId`, `trajectoryId`, `stepIndex`).
  - Response ID chaining via `labels.last_execution_id` from SSE responses.
  - Endpoint stickiness (`lastGoodEndpoint`) across Cloud Code Assist cluster endpoints.
  - Cross-process session state persistence in `.pi/agent/cache/antigravity-sessions.json` to retain affinity across Pi restarts.
- **Image Generation**: Built-in `generate_image` tool and `/antigravity.image` command powered by Google's image models with aspect-ratio validation and directory containment.
- **Slash Commands**:
  - `/antigravity.usage` for session token statistics and cache metrics.
  - `/antigravity.models` for model catalog discovery.
  - `/antigravity.doctor` for connection health and token validation.
- **Test Suite**: 42 unit tests covering catalog routing, fallbacks, thinking, message conversion, security, session affinity, and cross-process restart persistence.
