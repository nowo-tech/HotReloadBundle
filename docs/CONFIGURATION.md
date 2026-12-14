# Configuration

All options live under `nowo_hot_reload`:

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Master switch. When `false`, nothing is injected even if `FRANKENPHP_HOT_RELOAD` is set. |
| `auto_inject` | `true` | When `true`, `HotReloadResponseSubscriber` injects assets into HTML responses. |
| `ignore_path_prefixes` | `['/_wdt', '/_profiler']` | Request path prefixes that skip auto-inject (Symfony Web Debug Toolbar / profiler fragments). Set to `[]` to disable. |
| `client_mode` | `cdn` | Mercure browser client: `cdn` (upstream ESM), `visibility` (SSE while tab visible), `shared_worker` (one SSE for all tabs), `always` (SSE per tab). |
| `require_frankenphp_env` | `true` | When `true`, inject only if `mercure_url` is set or `$_SERVER['FRANKENPHP_HOT_RELOAD']` is present. When `false`, assets may render with an empty Mercure URL. |
| `allow_production` | `false` | When `false`, `enabled: true` in the `prod` environment raises `InvalidConfigurationException`. |
| `mercure_url` | `null` | Optional Mercure hub URL. When `null`, uses `$_SERVER['FRANKENPHP_HOT_RELOAD']` when present. |
| `idiomorph` | `true` | When `true`, include the Idiomorph classic script for DOM morphing. |
| `idiomorph_script_url` | `https://cdn.jsdelivr.net/npm/idiomorph@0.7.4` | URL of the Idiomorph script (version-pinned). |
| `hot_reload_script_url` | `https://cdn.jsdelivr.net/npm/frankenphp-hot-reload@1.0.1/+esm` | URL of the frankenphp-hot-reload ESM module (version-pinned). |
| `preserve_selectors` | `['[id^="sfwdt"]', '.sf-toolbar', '.sf-minitoolbar']` | CSS selectors that receive `data-frankenphp-hot-reload-preserve`. |
| `preserve_observe` | `true` | When `true`, the preserve boot uses `MutationObserver` for late-injected toolbar nodes. |
| `csp_nonce_request_attribute` | `null` | Request attribute holding the CSP nonce added to every injected `<script>` (e.g. `_csp_nonce`). When unset or empty, the nonce already present in the response CSP `script-src-elem` / `script-src` (also `-Report-Only`) is used, e.g. the one the Web Profiler adds in dev. |
| `csp_augment_script_src` | `true` | When `true`, append hosts to `script-src` / `script-src-elem` of an existing `Content-Security-Policy` (and `-Report-Only`) header after injection; a missing `script-src` is seeded from `default-src`. |
| `csp_script_src_hosts` | `['https://cdn.jsdelivr.net']` | Hosts used by CSP augment. Empty list → derive origins from the script URLs. |

## Table of contents

- [Render gate](#render-gate)
- [CSP](#csp)
- [HTML detection](#html-detection)
- [Web Debug Toolbar](#web-debug-toolbar)
- [Runtime settings (REQ-RUNTIME-004)](#runtime-settings-req-runtime-004)

## Render gate

Assets are rendered only when **all** of the following hold:

1. `enabled` is `true`
2. Either `mercure_url` / `FRANKENPHP_HOT_RELOAD` resolves to a non-empty URL, **or** `require_frankenphp_env` is `false`

Injected markup is marked with `data-nowo-hot-reload` so the subscriber does not inject twice.

How to open that gate in FrankenPHP / Caddy (Caddyfile, Docker, `FRANKENPHP_HOT_RELOAD`): [Environment setup](ENVIRONMENT.md).

## CSP

See [CSP.md](CSP.md) for nonce + CDN / self-host guidance.

## HTML detection

`HotReloadResponseSubscriber` treats a response as HTML when `Content-Type` contains `text/html` or `application/xhtml+xml`, **or** when `Content-Type` is missing/empty and the body starts with markup containing `<html`.

By default it also **skips** paths under `ignore_path_prefixes` (`/_wdt`, `/_profiler`) so toolbar/profiler HTML fragments are not rewritten. The WDT client evals every `<script>` in those fragments; injecting the hot-reload JSON config script would throw `SyntaxError`. Set `ignore_path_prefixes: []` if you need injection on those paths.

Performance implications (one HTML rewrite when the gate is open; zero body work when not) are described in [Performance](PERFORMANCE.md).

## Web Debug Toolbar

When Twig is available, `HotReloadDataCollector` registers as profiler id `nowo_hot_reload`. No extra configuration is required. The panel reports whether assets were injected on the request (`lateCollect` reads `_nowo_hot_reload_injected`) and tabs for **Environment checks** (same diagnostics as `php bin/console nowo:hot-reload:check`), **Runtime**, **Client assets**, **CSP**, and **Help**. How to interpret those checks and fix Caddy/env: [Environment setup](ENVIRONMENT.md#validate-the-setup). Templates use `@NowoHotReloadBundle/...`; overrides live under `templates/bundles/NowoHotReloadBundle/` — see [USAGE.md](USAGE.md#overriding-templates-req-twig-001).

## Runtime settings (REQ-RUNTIME-004)

**None DB-capable; every setting is env-only, so the bundle has no settings port, no Instance Settings section and no
`runtime_settings` option.** This is the documentation-only path of REQ-RUNTIME-004 (rule 6).

HotReloadBundle is a **development** aid (it refuses `enabled: true` in `prod` unless `allow_production` is set) whose
gate depends on the server environment (`FRANKENPHP_HOT_RELOAD`, `FRANKENPHP_MODE`). It must work before and without a
database, and the values below either decide whether anything is injected, or put a URL into a `<script src>` that the
browser executes.

| Key | Type | Default | Secret | Env-only | Why env-only |
| --- | --- | --- | --- | --- | --- |
| `enabled`, `auto_inject`, `require_frankenphp_env`, `allow_production` | bool | `true`, `true`, `true`, `false` | no | yes | the render gate and the production guard: whether the bundle injects at all (security control and compile-time wiring) |
| `mercure_url` | string\|null | `null` | no | yes | the Mercure hub the browser opens an event stream to (a DSN-like endpoint, rule 6); it also unlocks injection when `FRANKENPHP_HOT_RELOAD` is absent. The bundle does not call it. |
| `idiomorph_script_url`, `hot_reload_script_url` | string | version-pinned jsDelivr URLs | no | yes | **security control**: each becomes a `<script src>` executed by the browser, so a value from the database would allow script injection into every page; they stay in configuration, together with the CSP settings that allow their hosts |
| `client_mode`, `idiomorph` | enum / bool | `cdn`, `true` | no | yes | choose which browser scripts are rendered (wiring of the injected markup) |
| `ignore_path_prefixes`, `preserve_selectors`, `preserve_observe` | list / list / bool | see above | no | yes | development toolbar compatibility, read when the subscriber is built |
| `csp_nonce_request_attribute`, `csp_augment_script_src`, `csp_script_src_hosts` | string\|null / bool / list | see above | no | yes | **security control**: Content-Security-Policy handling for the injected scripts |

The bundle owns no secret and makes no outbound request (the browser loads the scripts).
