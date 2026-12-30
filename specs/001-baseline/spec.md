# Hot Reload Bundle — Baseline product specification

**Package**: `nowo-tech/hot-reload-bundle`  
**Last audited**: 2026-12-30  
**Inventory**: [`code-inventory.md`](code-inventory.md)  
**Integrator specification**: [`docs/SPEC-DRIVEN-DEVELOPMENT.md`](../../docs/SPEC-DRIVEN-DEVELOPMENT.md) (integrator docs: [installation](../../docs/INSTALLATION.md), [configuration](../../docs/CONFIGURATION.md), [usage](../../docs/USAGE.md))

## Overview

HotReloadBundle injects [FrankenPHP Hot Reload](https://frankenphp.dev/docs/hot-reload/) client assets (meta Mercure URL, optional Idiomorph, frankenphp-hot-reload ESM or bundle-served multi-tab clients) into Symfony HTML responses in development. Auto-inject via `HotReloadResponseSubscriber` or Twig `{{ nowo_hot_reload_assets() }}`. Supported runtimes: PHP `>=8.2 <8.7`, Symfony **7.4+** and **8.0–8.2**. Compatible with FrankenPHP **worker** mode including **`reset_kernel: false`** (long-lived kernel, no reboot between requests).

## Functional requirements

| ID | Requirement |
| --- | --- |
| FR-01 | Config alias is **`nowo_hot_reload`** with keys: `enabled`, `auto_inject`, `require_frankenphp_env`, `allow_production`, `mercure_url`, `client_mode` (`cdn` \| `visibility` \| `shared_worker` \| `always`), `idiomorph`, `idiomorph_script_url`, `hot_reload_script_url`, `preserve_selectors`, `preserve_observe`, `csp_nonce_request_attribute`, `csp_augment_script_src`, `csp_script_src_hosts`, `ignore_path_prefixes`. |
| FR-02 | **`HotReloadAssets::shouldRender()`** is true only when `enabled` and (`mercure_url` or `FRANKENPHP_HOT_RELOAD` is non-empty, or `require_frankenphp_env` is false). |
| FR-03 | **`renderHtml()`** emits meta `frankenphp-hot-reload:url`, optional Idiomorph script, Hot Reload client (`cdn` ESM or bundle client/worker for other modes), and optional preserve boot script; all marked with **`data-nowo-hot-reload`**. |
| FR-04 | Preserve selectors (default `[id^="sfwdt"]`, `.sf-toolbar`, `.sf-minitoolbar`) receive **`data-frankenphp-hot-reload-preserve`** via the boot script. |
| FR-05 | With **`auto_inject: true`**, `HotReloadResponseSubscriber` injects the snippet before `</head>`, else `</body>`, else appends; only HTML main responses; skips if marker already present; skips paths under **`ignore_path_prefixes`** (default `/_wdt`, `/_profiler`). |
| FR-06 | Twig exposes **`{{ nowo_hot_reload_assets() }}`** (HTML-safe) returning the same snippet or empty when the gate fails. |
| FR-07 | Non-HTML responses are never modified by the subscriber. |
| FR-08 | **`nowo:hot-reload:check`** reports pass/fail/warn for enabled, kernel environment, env gate, `FRANKENPHP_HOT_RELOAD`, `mercure_url`, render gate, auto-inject, `client_mode` / HTTP protocol guidance, optional Caddyfile (`mercure`, `hot_reload`, worker `watch`), CSP, and prints fixes for failures/warnings. |
| FR-09 | **`HotReloadDataCollector`** stores the same diagnostic checks (serializable). The profiler panel uses Symfony **`sf-tabs`**: **Environment checks**, **Runtime**, **Client assets**, **CSP**, and **Help** (multi-tab modes comparison). Environment checks lists status, detail, and what to do (badge when fail/warn). The toolbar truncates long Mercure URLs (`/.well-known/mercure?...`) with the full value in the hover `title`. |
| FR-10 | **`client_mode`** selects the browser Mercure strategy. Non-`cdn` modes serve same-origin scripts at `/_nowo/hot-reload/client.js` and (for `shared_worker`) `/_nowo/hot-reload/shared-worker.js` via `HotReloadAssetSubscriber`. Default remains `cdn`. |
| FR-11 | **FrankenPHP worker / `reset_kernel: false`:** shared services hold no mutable request state except the profiler collector. `HotReloadAssets` resolves `FRANKENPHP_HOT_RELOAD` from the current `Request` (via `RequestStack`) before falling back to `$_SERVER`. `HotReloadDataCollector` implements `ResetInterface`, is tagged `kernel.reset`, and `collect()` fully replaces prior request data so no leak occurs even if reset is skipped. |
| FR-12 | **`HotReloadInjectEvent`** (1.7.0) exposes scalars only: `getPath()`, `getContentType()`, `getBody()` / `setBody()`, `getSnippet()` / `setSnippet()` (`''` cancels the injection) and is built with `HotReloadInjectEvent::fromContent()`. The constructor with a `Request` and a `Response`, `getRequest()` and `getResponse()` are deprecated (removed in 2.0). `HotReloadInjectEventState` keeps the HTTP objects and the body in a `WeakMap` keyed by the event, so a dump of the event shows no cookies, session or response body and nothing outlives the response in a worker. |

## User scenarios

### US-01 — Auto-inject under FrankenPHP Hot Reload (P1)

**Given** `enabled` and `auto_inject` are true and `FRANKENPHP_HOT_RELOAD` is set  
**When** the app returns an HTML page  
**Then** the response contains meta + scripts with `data-nowo-hot-reload` before `</head>` (or `</body>`).

### US-02 — Gate closed without env (P1)

**Given** `require_frankenphp_env: true` and no `mercure_url` / `FRANKENPHP_HOT_RELOAD`  
**When** any HTML response is sent  
**Then** no Hot Reload assets are injected.

### US-03 — Manual Twig inject (P2)

**Given** `auto_inject: false` and the layout calls `{{ nowo_hot_reload_assets() }}` with the gate open  
**When** the page renders  
**Then** the same asset HTML appears where the helper was placed.

### US-04 — Preserve Web Debug Toolbar (P2)

**Given** default `preserve_selectors`  
**When** assets render  
**Then** the preserve boot script marks `[id^="sfwdt"]` / `.sf-toolbar` / `.sf-minitoolbar` with `data-frankenphp-hot-reload-preserve`.

### US-05 — Idempotent injection (P1)

**Given** the layout already includes assets with `data-nowo-hot-reload`  
**When** the response subscriber runs  
**Then** it does not inject a second copy.

### US-06 — Diagnose the stack from CLI (P3)

**Given** the bundle is installed and Symfony Console is available  
**When** the integrator runs `php bin/console nowo:hot-reload:check` (optionally `--caddyfile`, `--json`, `--strict`)  
**Then** each environment check is reported as pass/fail/warn/info/skip with a fix line when something is missing. CLI cannot see HTTP-only `FRANKENPHP_HOT_RELOAD`; that row may warn until confirmed in the profiler.

### US-07 — See environment checks in the profiler (P3)

**Given** `kernel.debug` is true and the Web Profiler is enabled  
**When** the integrator opens an HTML page and the Hot Reload profiler panel  
**Then** the panel tabs show Environment checks (same checklist as the CLI), Runtime, Client assets, CSP, and Help, plus toolbar status / truncated Mercure URL.

### US-08 — Multi-tab client on HTTP/1.1 (P2)

**Given** several admin tabs open on HTTP/1.1 and `client_mode: shared_worker`  
**When** Hot Reload assets render  
**Then** a SharedWorker holds a single Mercure EventSource and fans out updates; the doctor / profiler report the active mode and requirements.

### US-09 — Worker mode without kernel reboot (P1)

**Given** FrankenPHP worker mode with `reset_kernel: false` (same kernel for many requests)  
**When** two consecutive HTML requests run with different `FRANKENPHP_HOT_RELOAD` values  
**Then** inject / profiler state for request N+1 does not retain request N data; Mercure URL resolution uses the current request.

## Out of scope

- Writing FrankenPHP / Caddy Mercure / `hot_reload` / worker `watch` configuration (integrator-owned). The check command may **inspect** a Caddyfile when `--caddyfile` is given; it does not generate or modify one.
- Enabling Hot Reload in production.
- Injecting into JSON/API responses.

## Key entities

- **Snippet**: the meta tag and scripts that `HotReloadAssets` renders, marked with `data-nowo-hot-reload`.
- **Client mode** (`client_mode`): `cdn`, `visibility`, `shared_worker` or `always`.
- **Diagnostic check**: one entry of the check command and the profiler panel, with status `pass`, `fail`, `warn`, `info` or `skip`.

## Assumptions

- The host application runs under FrankenPHP with Mercure and `hot_reload` configured by the integrator.
- The bundle is used in development and is installed as a development dependency.
- Twig is available for the Twig function and the profiler panel.

## Success criteria

| ID | Criterion |
| --- | --- |
| SC-001 | [`code-inventory.md`](code-inventory.md) maps **23/23** files under `src/` to at least one FR. |
| SC-002 | PHPUnit line coverage is 100% (`make test-coverage` fails below `COVERAGE_MIN=100`). |
| SC-003 | PHPStan, PHP-CS-Fixer, Rector (dry run) and Igor report no errors. |

## Validation commands

```bash
git ls-files src | wc -l   # 23, must equal SC-001
make test-coverage         # PHPUnit and the coverage gate (SC-002)
make phpstan
make cs-check
make rector-dry
make igor
make release-check         # full pre-release chain
```

## Traceability

- FR-01: `tests/Unit/DependencyInjection/ConfigurationTest.php`, `tests/Integration/DependencyInjection/HotReloadExtensionIntegrationTest.php`
- FR-02 … FR-04: `tests/Unit/HotReloadAssetsTest.php`
- FR-05, FR-07: `tests/Unit/EventSubscriber/HotReloadResponseSubscriberTest.php`
- FR-12: `tests/Unit/Event/HotReloadInjectEventTest.php`
- FR-06: `tests/Unit/Twig/HotReloadTwigExtensionTest.php`
- FR-08: `tests/Unit/Command/HotReloadCheckCommandTest.php`, `tests/Unit/Diagnostics/HotReloadDiagnosticsTest.php`
- FR-09: `tests/Unit/DataCollector/HotReloadDataCollectorTest.php`
- FR-10: `tests/Unit/Client/ClientModeGuideTest.php`, `tests/Unit/EventSubscriber/HotReloadAssetSubscriberTest.php`, `tests/Unit/HotReloadAssetsTest.php`
