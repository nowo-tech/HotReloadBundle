# Upgrading

## Table of contents

- [Unreleased](#unreleased)
- [To 1.8.2](#to-182)
- [To 1.8.1](#to-181)
- [To 1.8.0](#to-180)
- [To 1.7.0](#to-170)
- [To 1.7.0](#to-170-1)
- [To 1.6.2](#to-162)
- [To 1.6.1](#to-161)
- [To 1.6.0](#to-160)
- [To 1.5.6](#to-156)
- [To 1.5.5](#to-155)
- [To 1.5.4](#to-154)
- [From 1.5.2 to 1.5.3](#from-152-to-153)
  - [Notes](#notes)
- [From 1.5.1 to 1.5.2](#from-151-to-152)
  - [Notes](#notes-1)
- [From 1.5.0 to 1.5.1](#from-150-to-151)
  - [Notes](#notes-2)
- [From 1.4.2 to 1.5.0](#from-142-to-150)
  - [Checklist](#checklist)
- [From 1.4.1 to 1.4.2](#from-141-to-142)
- [From 1.4.0 → 1.4.1](#from-140--141)
- [From 1.3.2 → 1.4.0](#from-132--140)
  - [Checklist](#checklist-1)
- [From 1.3.1 → 1.3.2](#from-131--132)
- [From 1.3.0 → 1.3.1](#from-130--131)
  - [Checklist](#checklist-2)
- [From 1.2.1 → 1.3.0](#from-121--130)
  - [Checklist](#checklist-3)
- [From 1.2.0 → 1.2.1](#from-120--121)
- [From 1.1.0 → 1.2.0](#from-110--120)
  - [Checklist](#checklist-4)
- [From 1.0.0 → 1.1.0](#from-100--110)
  - [Checklist](#checklist-5)
- [From nothing → 1.0.0](#from-nothing--100)
  - [Install](#install)
  - [Checklist](#checklist-6)

## Unreleased

## To 1.8.2

From **1.8.1**:

```bash
composer update nowo-tech/hot-reload-bundle
```

## To 1.8.1

From **1.8.0**:

```bash
composer update nowo-tech/hot-reload-bundle
```

## To 1.8.0

From **1.7.0**:

```bash
composer update nowo-tech/hot-reload-bundle
```

## To 1.7.0

From **1.6.2**:

```bash
composer update nowo-tech/hot-reload-bundle
```

## To 1.7.0

From **1.6.x**: no breaking change.

```bash
composer update nowo-tech/hot-reload-bundle
```

`HotReloadInjectEvent` gets framework-free accessors (REQ-ARCH-001 rule 3); the HttpFoundation getters are deprecated
and removed in **2.0**:

| Deprecated (1.x) | Since 1.7.0 |
|---|---|
| `$event->getRequest()->getPathInfo()` | `$event->getPath()` |
| `$event->getResponse()->headers->get('Content-Type')` | `$event->getContentType()` |
| `$event->getResponse()->getContent()` / `setContent()` | `$event->getBody()` / `setBody()` |
| `$event->getResponse()->headers->set(...)` (CSP) | `csp_*` options, or your own `kernel.response` listener |
| `new HotReloadInjectEvent($request, $response, $snippet)` (tests) | `HotReloadInjectEvent::fromContent($path, $contentType, $body, $snippet)` |

Behaviour note: the snippet is now injected into the body as the listeners left it. A listener that changed the body
through `getResponse()->setContent()` used to see its change overwritten; it is now kept.

## To 1.6.2

From **1.6.1**:

```bash
composer update nowo-tech/hot-reload-bundle
```

## To 1.6.1

From **1.6.0** — CSP augment allows the same-origin bundle client when script-src is 'none'.

```bash
composer update nowo-tech/hot-reload-bundle
```

- Bundle client modes (`visibility`, `shared_worker`, `always`) with `csp_augment_script_src: true`: when the response CSP does not already allow the request origin (e.g. `default-src 'none'` or `script-src 'none'`), the augmented `script-src` / `script-src-elem` now also gets `'self'` so `/_nowo/hot-reload/client.js` loads. Dev-only; no action needed. Set `csp_augment_script_src: false` and manage the policy yourself if you do not want this.

## To 1.6.0

From **1.5.6** — CSP augment keeps same-origin scripts, nonce on every injected script, JSON_HEX_TAG.

```bash
composer update nowo-tech/hot-reload-bundle
```

- The CSP augment now builds `script-src` from `default-src` (instead of overriding it), also updates `script-src-elem` and `Content-Security-Policy-Report-Only`, and matches hosts as whole tokens.
- `composer.json` now requires PHP `>=8.2 <8.6` (8.1 was never installable with Symfony ^7.4).

## To 1.5.6

From **1.5.5** — dependency refresh and repository maintenance.

```bash
composer update nowo-tech/hot-reload-bundle
```

- No breaking changes. No application upgrade steps.

## To 1.5.5

From **1.5.4** — dependency updates.

```bash
composer update nowo-tech/hot-reload-bundle
```

No breaking changes. No application upgrade steps.

## To 1.5.4

From **1.5.3** — REQ-CS-008 Igor FrankenPHP worker audit (igor-php require-dev, igor.json, make igor).

```bash
composer update nowo-tech/hot-reload-bundle
php bin/console cache:clear
```

- No application upgrade steps for require-dev Igor tooling (REQ-CS-008). Consumers do not pull `igor-php/igor-php` transitively.

## From 1.5.2 to 1.5.3

Worker / `reset_kernel: false` hardening. **No required host changes.**

```bash
composer update nowo-tech/hot-reload-bundle
```

### Notes

1. Profiler collector now participates in Symfony `services_resetter` (`kernel.reset`).
2. Mercure URL resolution prefers the current HTTP request over process `$_SERVER`.
3. Audit write-up: [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md). Keep `worker { …; watch }` in the Caddyfile.

## From 1.5.1 to 1.5.2

Auto-inject skips Symfony WDT/profiler paths by default. **No required host changes.**

```bash
composer update nowo-tech/hot-reload-bundle
```

### Notes

1. New option `ignore_path_prefixes` defaults to `['/_wdt', '/_profiler']`.
2. Host workarounds that clear the inject snippet on `/_wdt` are redundant and can be removed.
3. To inject on those paths again: `ignore_path_prefixes: []`.

## From 1.5.0 to 1.5.1

Profiler panel UX only (tabs). **No application upgrade steps.**

```bash
composer update nowo-tech/hot-reload-bundle
```

### Notes

1. The Hot Reload profiler panel is split into **Environment checks**, **Runtime**, **Client assets**, **CSP**, and **Help** (`sf-tabs`). Multi-tab mode comparison moved under **Help**.
2. No `nowo_hot_reload` YAML keys changed.

## From 1.4.2 to 1.5.0

Optional multi-tab client modes. **Default remains `cdn`** (no required change).

```bash
composer require nowo-tech/hot-reload-bundle:^1.5 --dev
```

### Checklist

1. For HTTP/1.1 multi-tab admin, set `nowo_hot_reload.client_mode: shared_worker` (or `visibility`).
2. Ensure CSP allows `worker-src 'self'` when using `shared_worker`.
3. Open the Web Debug Toolbar **Hot Reload** panel → **Help** tab to compare multi-tab approaches.
4. Run `php bin/console nowo:hot-reload:check`.

## From 1.4.1 to 1.4.2

No breaking changes. **No application upgrade steps.**

```bash
composer update nowo-tech/hot-reload-bundle
```

## From 1.4.0 → 1.4.1

No application upgrade steps.

```bash
composer require nowo-tech/hot-reload-bundle:^1.4 --dev
```

## From 1.3.2 → 1.4.0

Adds a doctor command and profiler environment checks. No required config changes.

```bash
composer require nowo-tech/hot-reload-bundle:^1.4 --dev
```

### Checklist

1. Run `php bin/console nowo:hot-reload:check` (optional `--caddyfile=…`, `--json`, `--strict`). A **warn** on `FRANKENPHP_HOT_RELOAD` in CLI is expected — that variable is HTTP-only; confirm it on the Web Debug Toolbar **Hot Reload** panel.
2. The profiler panel now includes an **Environment checks** table (same diagnostics as the command). Long Mercure URLs are truncated in the toolbar; hover for the full value.
3. Canonical Caddy / FrankenPHP / Docker setup: [Environment setup](ENVIRONMENT.md).
4. Demo hosts that copied `web_profiler.yaml`: drop `framework.profiler.collect_serializer_data` (deprecated in Symfony 8.1, removed in 9.0). Use `profiler: true` in `dev`.
5. No `nowo_hot_reload` YAML keys changed.

## From 1.3.1 → 1.3.2

Demo smoke Composer install is more resilient (retries, `--no-dev`, GitHub token in CI). No application or config changes.

```bash
composer require nowo-tech/hot-reload-bundle:^1.3.2 --dev
```

## From 1.3.0 → 1.3.1

Adds Twig Extra as a runtime dependency (REQ-TWIG-004).

```bash
composer require nowo-tech/hot-reload-bundle:^1.3.1 --dev
```

### Checklist

1. Hosts that render `@NowoHotReloadBundle/...` templates (profiler panel or `{{ nowo_hot_reload_assets() }}`) must have `twig/extra-bundle` and `twig/string-extra` installed and `Twig\Extra\TwigExtraBundle\TwigExtraBundle` enabled (Flex usually does this).
2. No config changes.

## From 1.2.1 → 1.3.0

Twig namespace is `NowoHotReloadBundle` (REQ-TWIG-002). The Web Profiler template path is `@NowoHotReloadBundle/Collector/hot_reload.html.twig`.

Supported Symfony range is **7.4+** and **8.0–8.2** (`^7.4 || ^8.0`). Symfony 6.x and 7.0–7.3 are not supported.

```bash
composer require nowo-tech/hot-reload-bundle:^1.3 --dev
```

### Checklist

1. If you referenced `@NowoHotReload/...` (1.2.1 profiler path), switch to `@NowoHotReloadBundle/...`. The old namespace stays registered as a BC alias for this major.
2. Template overrides belong in `templates/bundles/NowoHotReloadBundle/` (see [USAGE.md](USAGE.md#overriding-templates-req-twig-001)).
3. Hosts on Symfony **8.2** (including `8.2.x-dev`) can install this bundle with the existing `^7.4 || ^8.0` constraints; Symfony 8.x still requires PHP **8.4+**.
4. No config changes.

## From 1.2.0 → 1.2.1

Fixes the Web Profiler template path (`@NowoHotReload/…`).

```bash
composer require nowo-tech/hot-reload-bundle:^1.2.1 --dev
```

No config changes.

## From 1.1.0 → 1.2.0

Adds a Symfony Web Debug Toolbar / Profiler panel for Hot Reload.

```bash
composer require nowo-tech/hot-reload-bundle:^1.2 --dev
```

### Checklist

1. Ensure `symfony/web-profiler-bundle` is enabled in `dev` (usual for Symfony apps).
2. Open any HTML page with the toolbar — look for the **Hot Reload** block (`on` / `ready` / `idle` / `off`).
3. No config changes required; collector registers automatically when Twig is available.

## From 1.0.0 → 1.1.0

CSP-aware Hot Reload client injection, safer prod defaults, and pinned CDN URLs.

```bash
composer require nowo-tech/hot-reload-bundle:^1.1 --dev
```

### Checklist

1. **Bundle envs** — ensure `config/bundles.php` registers `NowoHotReloadBundle` for **`dev` / `test` only** (Flex recipe now does this; older installs with `all` should narrow it).
2. **CSP (recommended)** — set `csp_nonce_request_attribute` to your host nonce request attribute, or rely on `csp_augment_script_src` when the response already has a CSP header. See [CSP.md](CSP.md).
3. **Optional config** — review new defaults (`preserve_selectors`, pinned `idiomorph_script_url` / `hot_reload_script_url`, `preserve_observe`, `allow_production: false`).
4. **Listeners** — optional: subscribe to `Nowo\HotReloadBundle\Event\HotReloadInjectEvent`.

No Doctrine migrations. No production runtime impact when the bundle stays out of `prod`.

## From nothing → 1.0.0

Initial public release. There are no prior versions and no migration steps.

### Install

```bash
composer require nowo-tech/hot-reload-bundle --dev
```

### Checklist

1. Register the bundle for **`dev` / `test` only** (never `prod`).
2. Add `config/packages/dev/nowo_hot_reload.yaml` (or rely on the Flex recipe).
3. Enable Mercure (`anonymous`) and `php_server { hot_reload }` in the Caddyfile (see [Environment setup](ENVIRONMENT.md)).
4. In FrankenPHP **worker** mode, add `worker { file …; watch }` so PHP code changes reload the worker.
5. Confirm `FRANKENPHP_HOT_RELOAD` on an **HTTP** page (not in `.env`) or configure `mercure_url`, then run `php bin/console nowo:hot-reload:check`.

See [Installation](INSTALLATION.md), [Environment setup](ENVIRONMENT.md), [Configuration](CONFIGURATION.md), and [Usage](USAGE.md).
