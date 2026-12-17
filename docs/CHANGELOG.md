# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Table of contents

- [[Unreleased]](#unreleased)
- [[1.8.2] - 2026-12-16](#182---2026-12-16)
- [[1.8.1] - 2026-12-13](#181---2026-12-13)
- [[1.8.0] - 2026-11-24](#180---2026-11-24)
- [[1.7.0] - 2026-11-12](#170---2026-11-12)
- [[1.6.2] - 2026-10-21](#162---2026-10-21)
- [[1.6.1] - 2026-10-13](#161---2026-10-13)
- [[1.6.0] - 2026-10-13](#160---2026-10-13)
- [[1.5.6] - 2026-10-13](#156---2026-10-13)
- [[1.5.5] - 2026-10-09](#155---2026-10-09)
- [[1.5.4] - 2026-09-27](#154---2026-09-27)
- [[1.5.3] - 2026-09-24](#153---2026-09-24)
- [[1.5.2] - 2026-08-29](#152---2026-08-29)
- [[1.5.1] - 2026-08-28](#151---2026-08-28)
- [[1.5.0] - 2026-08-28](#150---2026-08-28)
- [[1.4.2] - 2026-08-24](#142---2026-08-24)
- [[1.4.1] - 2026-08-19](#141---2026-08-19)
- [[1.4.0] - 2026-08-18](#140---2026-08-18)
- [[1.3.2] - 2026-08-17](#132---2026-08-17)
- [[1.3.1] - 2026-08-17](#131---2026-08-17)
- [[1.3.0] - 2026-08-17](#130---2026-08-17)
- [[1.2.1] - 2026-08-17](#121---2026-08-17)
- [[1.2.0] - 2026-08-17](#120---2026-08-17)
- [[1.1.0] - 2026-08-17](#110---2026-08-17)
- [[1.0.0] - 2026-08-17](#100---2026-08-17)

## [Unreleased]

### Changed

- Inline `@phpstan-ignore` comments in `HotReloadInjectEventState` now carry the reason (comment-only, no behaviour change).

## [1.8.2] - 2026-12-16

### Fixed

- `HotReloadResponseSubscriber` now types the event dispatcher against `Symfony\Contracts\EventDispatcher\EventDispatcherInterface`; the `Symfony\Component\EventDispatcher\EventDispatcherInterface` autowiring alias is deprecated in Symfony 8.2. `symfony/event-dispatcher-contracts` is now a direct requirement.

### Documentation

- REQ-RUNTIME-004: new "Runtime settings" section in docs/CONFIGURATION.md. None of the settings is DB-capable
  (this is a development aid whose render gate, Mercure endpoint, script URLs and CSP handling are wiring or security
  controls, and it must work without a database), so the bundle has no settings port and no `runtime_settings` option.
  No code change.

## [1.8.1] - 2026-12-13

### Changed

- Dependency updates (2026-12): rector/rector 2.9.4 (fixes the make rector-dry crash after the PHPStan 2.4 update).
- Dependency updates (2026-12) and the code/test fixes the new tool versions require; no runtime change.
- PHP 8.6: `composer.json` allows PHP below 8.7 (was below 8.6). CI adds a forward-compatibility workflow with a
  PHP 8.6 cell and a Symfony 8.2 cell (stable Symfony 8.2.0).
- Demo: Symfony 8.2.

## [1.8.0] - 2026-11-24

### Added

- `HotReloadAssets::resolveRequestNonce()` is public API: it returns the CSP nonce held by the configured request attribute of the current request, or `null`. The response subscriber uses it to decide whether the response CSP nonce is needed.

### Changed

- Code style: `@PER-CS` + `@PER-CS:risky` replace `@PSR12` (REQ-CS-009), formatting only.
- Demo: runs in UiKit's demo platform shell (`nowo-tech/ui-kit-bundle` ^2.60); the demo's own header is gone and the pages use the shell page headers and section cards. The login form's submit button moved to the form card footer; a minimal Playwright suite (`make test-e2e`: layout rules, axe, sign-in) covers the demo; Hot Reload dev config turns the jsDelivr idiomorph script off (`client_mode: visibility`). Demo only, no bundle change.
- Demo uses the UiKit base style and FormKit forms (REQ-DEMO-014/015)
- `specs/001-baseline`: the code inventory maps `Event/HotReloadInjectEventState.php` (23/23) and the spec gains FR-12 for the 1.7.0 scalar event accessors and `fromContent()` (REQ-SPECKIT-001, REQ-SPECKIT-003)
- CI: a new `release-gates` job runs `make rector-dry`, `validate-phpdoc`, `validate-translations` and `check-twig-extra` (full mode only, one matrix cell each), so a gate cannot fail only at release time. CI only, no change to the shipped bundle.
- `rector.php`: `EventSubscriberToAttributeRector` is skipped for the two event subscribers (it would drop the public `getSubscribedEvents()` and `EventSubscriberInterface`). No code change.

### Fixed

- **CSP nonce from the response.** In dev the Web Profiler adds a script nonce to the response CSP (making the browser ignore `'unsafe-inline'`) after which this bundle injected its inline preserve boot script without a nonce, so the browser blocked it. When no nonce resolves from `csp_nonce_request_attribute`, the bundle now reuses the `'nonce-<base64>'` token already present in the response `Content-Security-Policy` / `-Report-Only` `script-src-elem` / `script-src` for every tag it injects. The request attribute still wins; malformed tokens are ignored; `'unsafe-inline'` is never added.
- **Profiler panel inline styles.** `templates/Collector/hot_reload.html.twig` no longer uses `style=` attributes (they broke `style-src-attr 'none'`); a class in a `<style>` block with the profiler style nonce replaces them.
- Worker mode (REQ-RUNTIME-002, Igor 0.11): the Web Debug Toolbar collector (`HotReloadDataCollector`) holds the profiled request through a `WeakReference`, so the shared service never keeps a request alive between FrankenPHP worker requests. `lateCollect()` still reads the injected flag of the request being profiled; a request already gone leaves the collected data unchanged.
- Demo forms render a CSRF token

## [1.7.0] - 2026-11-12

Target: **1.7.0** (minor). REQ-ARCH-001 rule 3: framework-free accessors on the inject event. See
[UPGRADING](UPGRADING.md#to-170).

### Added

- `HotReloadInjectEvent::getPath()`, `getContentType()`, `getBody()` / `setBody()` (scalars only) and the
  framework-free factory `HotReloadInjectEvent::fromContent($path, $contentType, $body, $snippet)`.
- The event keeps the request, the response and the body outside its properties (internal `WeakMap`,
  `HotReloadInjectEventState`): VarDumper, `var_export()`, `print_r()`, `(array)`, `json_encode()` and `serialize()`
  of the event show only the path, the content type and the snippet.
- `getPath()` documents that it returns raw, unescaped request data (escape it before writing it into HTML).
- Docs: "Inject event", "Standard Symfony host" and "DDD / hexagonal host" sections in `docs/USAGE.md`, linked from
  the README.

### Deprecated

- `HotReloadInjectEvent::getRequest()` / `getResponse()` and constructing the event with a `Request` and a `Response`
  (use `fromContent()`): removed in 2.0. Response headers: use the `csp_*` options or a `kernel.response` listener.

### Tests

- `HotReloadInjectEventTest`: new accessors equal the deprecated getters, `setBody()` and `getResponse()->setContent()`
  edit the same body, no dump shows the request cookie, the `Authorization` header or the body; clones and
  unserialized copies carry no HTTP state.
- `HotReloadResponseSubscriberTest`: a listener on the new accessors and one on the deprecated getters produce the
  same response (3 HTML shapes); an empty listener changes nothing.
- `Kernel\DddHostKernelTest`: host kernel with a framework-free listener, `lint:container`, 600 requests through one
  kept-alive `http_kernel` without the services resetter (per-path output, memory growth < 2 MiB).
- `symfony/deprecation-contracts` is now a direct requirement (it was already installed); `symfony/console` and
  `symfony/var-dumper` are dev requirements for the tests.

### Changed

- The subscriber injects the snippet into the body as the listeners left it (`setBody()`, or the deprecated
  `getResponse()->setContent()`). Before, a listener's body change through `getResponse()->setContent()` was
  overwritten by the injection. Without body changes the output is unchanged.
  When a listener empties the body, or already put the assets in it, the subscriber injects nothing (audit MW).
- FrankenPHP worker audit (igor): the per-call `$_SERVER` fallbacks of `HotReloadAssets` and `HotReloadDiagnostics` are annotated; the igor warnings were false positives (values are read per call after the request's server bag and never cached). See `docs/FRANKENPHP-WORKER-AUDIT.md`.
- CI: new standalone `igor` job runs `composer igor` (REQ-CS-008).
- Docs: USAGE section "Using it from a DDD / hexagonal application" (dev-only edge tooling, same setup for both host kinds, inject event as the extension point).
- Docs: `SECURITY.md` attack surface covers the v1.5.0 `/_nowo/hot-reload/*` asset routes, client modes and CSP augmentation; REQ-SEC-004 re-audit 2026-10-26 (v1.6.2) — Pass (good), Low, with the accepted residuals.

## [1.6.2] - 2026-10-21

Wave-2 REQ compliance: autoconfigured services, 100% coverage gate, full release-check chain, demo login fixes. See [UPGRADING](UPGRADING.md#to-162).

### Changed

- Services are autoconfigured: the response / asset subscribers and `nowo:hot-reload:check` are registered through `EventSubscriberInterface` / `#[AsCommand]` instead of manual tags (REQ-SF-003).
- PHP line coverage 100% (two defensive branches folded into covered expressions); `make test-coverage` and the CI coverage job fail below 100% (`.scripts/coverage-fail-under.sh`) (REQ-TEST-003/007).
- Makefile: canonical `help`; `release-check` starts with `ensure-up` and adds `check-open-prs` and `check-no-raw-html-form` (REQ-MAKE-001/002).
- Rector targets PHP 8.2 (the package floor) and runs with at most 2 workers (REQ-CS-003).
- Demo: login form renders its CSRF token through `LoginFormType` (`csrf_field_name` `_csrf_token`, token id `authenticate`) with the child-row loop, no raw `<input>`; successful login redirects to `homepage` (the old `demo_debug` target route did not exist and returned 500) (REQ-DEMO-001, REQ-TWIG-003/005).
- `.scripts/check-no-cursor-coauthor.sh` accepts git worktrees (REQ-GIT-001).
- Dependencies refreshed (Composer and pnpm/npm lock files of the bundle and its demos, campaign 2026-10-19).
- `.php-cs-fixer.dist.php`: `new ParallelConfig(2)` (REQ-CS-001).
- Documentation: wave-1 REQ compliance — README documentation list (plain links, extras under Additional documentation), GitHub stars and Coverage badges, canonical issue templates, CONTRIBUTING Cursor Agent queue settings, post-commit co-author check in RELEASE/CONTRIBUTING, TOCs for long docs.

## [1.6.1] - 2026-10-13

### Fixed

- CSP augment in bundle client modes (`visibility`, `shared_worker`, `always`): `'self'` is now added to the augmented `script-src` / `script-src-elem` when the policy does not already allow the request origin (e.g. `default-src 'none'` or an explicit `script-src 'none'`). Previously `'none'` was dropped but nothing allowed the same-origin `/_nowo/hot-reload/client.js`, so the client stayed blocked. Policies that already allow `'self'`, the request origin, its scheme or `*` are not changed; `cdn` mode is unaffected.

## [1.6.0] - 2026-10-13

### Security

- Injected JSON (bundle client config, preserve selectors) is encoded with `JSON_HEX_TAG | JSON_HEX_AMP`, so a configured value containing `</script>` can no longer break out of the `<script>` element.

### Fixed

- CSP augment: a policy without `script-src` (e.g. `default-src 'self'`) now gets `script-src` seeded with the `default-src` sources plus the CDN hosts, instead of `script-src <cdn>` alone, which blocked same-origin scripts including the bundle client.
- CSP augment now updates every `script-src` and `script-src-elem` directive (not only the first match), handles `Content-Security-Policy-Report-Only` and multiple CSP header values the same way, and compares hosts as whole source tokens.
- The configured CSP nonce is now added to every injected `<script>` tag (Idiomorph, CDN module / bundle client, JSON config), not only to the inline preserve script.

### Changed

- `require.php` is now `>=8.2 <8.6` (the effective floor already imposed by Symfony `^7.4`).

## [1.5.6] - 2026-10-13

### Changed

- Development: `composer.json` pins `config.platform.php` to 8.2.0 so the committed lock stays installable on the minimum PHP; CI overrides the platform per matrix cell.
- Dev lock re-resolved for PHP 8.2 (Symfony components 8.1.x -> 7.4.x; `symfony/polyfill-deepclone` dropped). `require.php` still declares `>=8.1`, but the Symfony `^7.4` requirement makes 8.2 the effective floor.

### Dependencies

- `igor-php/igor-php` 0.9.7 → 0.10.1 (require-dev constraint + development lock; #3).

## [1.5.5] - 2026-10-09

### Dependencies

- Bundle lock: Symfony 8.1 components -> v8.1.8, `twig/twig` v3.30.0, polyfills v1.43.
- Dev tooling: `phpstan/phpstan` 2.3.1, `phpstan/phpstan-symfony` 2.1.0, `rector/rector` 2.7.0, `phpunit/phpunit` 10.5.66, `nowo-tech/phpstan-frankenphp` v1.2.3.
- Demo (Symfony 8): Symfony v8.1.8, `twig/twig` v3.30.0, `twig/extra-bundle` ^3.29, PHPUnit ^13.4.1, `nowo-tech/password-toggle-bundle` ^2.2.3, `nowo-tech/twig-inspector-bundle` v1.1.7.

## [1.5.4] - 2026-09-27

### Added

- **REQ-CS-008:** `igor-php/igor-php` (require-dev only), root `igor.json`, Composer/`Makefile` `igor` target, and `release-check` wiring for FrankenPHP worker-state audit.

### Changed

- **Worker safety (Igor):** justified `// @igor-ignore` annotations and/or `ResetInterface` / request-scoped fixes so `make igor` passes on package `src/`.

[1.5.4]: https://github.com/nowo-tech/HotReloadBundle/releases/tag/v1.5.4

## [1.5.3] - 2026-09-24

### Added

- **FrankenPHP worker / `reset_kernel: false`:** full compatibility audit and hardening. `HotReloadDataCollector` implements `ResetInterface` and is tagged `kernel.reset` so `services_resetter` clears profiler state between requests when the kernel is not rebooted.
- Spec **FR-11** / **US-09** documenting worker + long-lived kernel guarantees.
- PHPStan includes `ruleset-hardening.neon` (in addition to classic + worker).

### Changed

- **`HotReloadAssets::resolveMercureUrl()`** prefers `FRANKENPHP_HOT_RELOAD` from the current request (`RequestStack`) before falling back to `$_SERVER` (safer under a long-lived worker process).
- Docs: [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md), Environment / Usage notes for worker without kernel reboot.

### Notes

- **No required host changes.** Existing Caddy `worker { …; watch }` setups keep working.

[1.5.3]: https://github.com/nowo-tech/HotReloadBundle/releases/tag/v1.5.3

## [1.5.2] - 2026-08-29

### Fixed

- **Web Debug Toolbar:** auto-inject no longer writes hot-reload scripts into Symfony `/_wdt` (and `/_profiler`) HTML fragments. The WDT client `eval`s fragment scripts; the JSON config script previously caused `SyntaxError: Unexpected token ':'`.

### Added

- **`ignore_path_prefixes`** (default `['/_wdt', '/_profiler']`) — path prefixes skipped by `HotReloadResponseSubscriber`. Set to `[]` to disable path-based skipping. Listeners can still cancel inject via `HotReloadInjectEvent::setSnippet('')`.

[1.5.2]: https://github.com/nowo-tech/HotReloadBundle/releases/tag/v1.5.2

## [1.5.1] - 2026-08-28

### Changed

- Profiler panel uses Symfony `sf-tabs`: **Environment checks**, **Runtime**, **Client assets**, **CSP**, and **Help** (multi-tab modes comparison). Environment checks tab shows a badge when fail/warn rows exist.
- Specs / inventory updated for `client_mode`, bundle client assets, and profiler tabs (FR-09, FR-10).

### Notes

- **No API or configuration changes** for integrators.

## [1.5.0] - 2026-08-28

### Added

- **`client_mode`** (`cdn` | `visibility` | `shared_worker` | `always`): multi-tab Mercure strategies. `shared_worker` keeps a single SSE for all tabs; `visibility` connects only on the focused tab.
- Bundle-served client/worker at `/_nowo/hot-reload/client.js` and `/_nowo/hot-reload/shared-worker.js`.
- Profiler **Multi-tab client modes (help)** table comparing approaches (including HTTP/2 infra) with requirements and diagnostics tied to the active mode / request protocol.

### Changed

- Diagnostics / `nowo:hot-reload:check` report `client_mode`, HTTP protocol, and mode-specific environment guidance.

## [1.4.2] - 2026-08-24

### Changed

- **Docs:** PHP-FIG PSR evaluation (REQ-CS-007).

### Notes

- **No API or configuration changes** for integrators unless noted above.

[1.4.2]: https://github.com/nowo-tech/HotReloadBundle/releases/tag/v1.4.2

## [1.4.1] - 2026-08-19

### Security

- **CI:** run `composer audit --locked` after dependency install (REQ-SEC / P3).

### Changed

- **Demos:** sync Symfony 8 lock after v1.4.0.

## [1.4.0] - 2026-08-18

### Added

- **`nowo:hot-reload:check`** — validates bundle config and the FrankenPHP environment (env gate, Mercure URL, Caddy `mercure` / `hot_reload` / worker `watch`, auto-inject, CSP). Prints pass/fail/warn with “what to do”. `--json` and `--strict` supported. CLI cannot see `FRANKENPHP_HOT_RELOAD` (HTTP-only); the same checklist is on the profiler panel.
- **Profiler environment checks** — `HotReloadDataCollector` shows what is fulfilled vs missing, plus fixes, next to the existing runtime dump.
- **Toolbar Mercure URL** — long hub URLs are truncated (`/.well-known/mercure?...`) with the full value in the hover `title`; the profiler panel wraps long URLs.
- **Environment docs** — [docs/ENVIRONMENT.md](ENVIRONMENT.md) is the canonical Caddy / FrankenPHP / Docker / troubleshooting guide.

### Fixed

- Demo: drop deprecated `framework.profiler.collect_serializer_data` (Symfony 8.1; removed in 9.0) from `web_profiler.yaml`.
- Demo Caddyfiles: add `order mercure after encode` so Mercure is registered in the HTTP chain.
- CI: GitHub token for Composer/`setup-php`, Composer cache on coverage and code-style jobs, matrix `max-parallel: 4`, and retries so GitHub 429/503 on action and zipball downloads do not fail the pipeline.
- Demo smoke: GitHub Actions Composer cache, serialized downloads, `--prefer-install=auto` source fallback, and exponential backoff after GitHub zipball 429. Install includes dev bundles (`DebugBundle` / profiler) and skips auto-scripts during `composer install` so `APP_ENV=dev` can boot.

## [1.3.2] - 2026-08-17

### Fixed

- Demo smoke: Composer install retries, `--no-dev`, and GitHub token via `COMPOSER_AUTH` so GitHub zipball 504/429 does not fail REQ-TEST-011.

## [1.3.1] - 2026-08-17

### Added

- **Twig Extra** (REQ-TWIG-004) — runtime `twig/extra-bundle` and `twig/string-extra`; `make check-twig-extra` is part of `release-check`. The Symfony 8 demo declares Extra in `composer.json` and enables `TwigExtraBundle`.

### Changed

- README compatibility blockquote and GitHub stars badge kebab-case (REQ-DOCS-019). GitHub About website/topics (REQ-DOCS-018).

## [1.3.0] - 2026-08-17

### Changed

- Declared and tested compatibility with **Symfony 7.4+** and **8.0–8.2** (`symfony/*` `^7.4 || ^8.0`). CI matrix is now `7.4`, `8.0`, `8.1`, and `8.2` (dropped leftover 6.4 / 7.0 cells that could not install). The Symfony 8 demo targets **8.2**.

### Fixed

- Twig namespace is **`NowoHotReloadBundle`** (REQ-TWIG-002). `TwigPathsPass` registers `@NowoHotReloadBundle/...` on the native loader (`addPath` after optional `prependPath` for `templates/bundles/NowoHotReloadBundle/`). The 1.2.1 Symfony-default `@NowoHotReload/...` remains a BC alias. Profiler template: `@NowoHotReloadBundle/Collector/hot_reload.html.twig`.
- PHP **8.2** parse errors from typed class constants (`public const string`); constants are untyped so the 7.4 + PHP 8.2 CI cell and coverage job pass.
- Demo smoke: install Composer dependencies with `docker compose run` **before** starting FrankenPHP worker mode, so the php service does not exit before `composer install`.

## [1.2.1] - 2026-08-17

### Fixed

- Profiler template namespace: use `@NowoHotReload/…` (Symfony Twig namespace for `NowoHotReloadBundle`) instead of `@NowoHotReloadBundle/…`, which caused "template does not exist" for the Web Debug Toolbar panel.

## [1.2.0] - 2026-08-17

### Added

- **Web Debug Toolbar / Profiler** — `HotReloadDataCollector` (`nowo_hot_reload`) shows status (active/ready/idle/disabled), Mercure URL, injection flag, preserve selectors, and CSP settings. Template: `@NowoHotReload/Collector/hot_reload.html.twig`.

## [1.1.0] - 2026-08-17

### Added

- **CSP support** — `csp_nonce_request_attribute` stamps the host CSP nonce on the inline preserve boot script; `csp_augment_script_src` / `csp_script_src_hosts` can append CDN origins to an existing response `Content-Security-Policy` `script-src`. Docs: [CSP.md](CSP.md).
- **`HotReloadInjectEvent`** — dispatched before HTML injection so hosts can mutate the snippet or headers.
- **`preserve_observe`** (default `true`) — preserve boot uses `MutationObserver` for late-injected Web Debug Toolbar nodes.
- **`allow_production`** (default `false`) — rejects `enabled: true` when `kernel.environment` is `prod`.
- HTML sniffing when `Content-Type` is missing/empty (body contains `<html>`).

### Changed

- Default CDN URLs are **version-pinned**: Idiomorph `@0.7.4`, frankenphp-hot-reload `@1.0.1/+esm`.
- Default `preserve_selectors`: `[id^="sfwdt"]`, `.sf-toolbar`, `.sf-minitoolbar`.
- Flex recipe registers the bundle for **`dev` / `test` only** (was `all`).

### Security

- Production enablement blocked by default (`allow_production: false`). See [SECURITY.md](SECURITY.md) and [CSP.md](CSP.md).

## [1.0.0] - 2026-08-17

### Added

- **Initial release** of [`nowo-tech/hot-reload-bundle`](https://packagist.org/packages/nowo-tech/hot-reload-bundle) — Symfony integration for [FrankenPHP Hot Reload](https://frankenphp.dev/docs/hot-reload/) ([dunglas/frankenphp-hot-reload](https://github.com/dunglas/frankenphp-hot-reload)).
- **`HotReloadAssets`** — builds meta `frankenphp-hot-reload:url`, optional Idiomorph, frankenphp-hot-reload ESM module, and preserve-selector boot script (`data-nowo-hot-reload`, `data-frankenphp-hot-reload-preserve`).
- **`HotReloadResponseSubscriber`** — auto-injects assets before `</head>` (else `</body>`) on HTML main responses when `auto_inject` is enabled.
- **Twig** — `{{ nowo_hot_reload_assets() }}` for manual layout inclusion when `auto_inject` is `false`.
- **Configuration** (`nowo_hot_reload`): `enabled`, `auto_inject`, `require_frankenphp_env`, `mercure_url`, `idiomorph`, `idiomorph_script_url`, `hot_reload_script_url`, `preserve_selectors` (defaults `#sfwdt`, `.sf-toolbar`).
- **Render gate** — assets render only when `enabled` and (`mercure_url` / `FRANKENPHP_HOT_RELOAD` is set, or `require_frankenphp_env: false`).
- **Demo** — FrankenPHP Docker demo for Symfony 8 (`demo/symfony8`, host port **8011**) with Mercure + `hot_reload` (+ `worker.watch` in worker mode).
- **Tooling** — PHPUnit (100% line coverage), PHPStan (+ FrankenPHP rules), PHP-CS-Fixer, Rector, GitHub Actions CI / release workflow, Spec Kit baseline.
- PHP `>=8.1` `<8.6`, Symfony `^7.4 || ^8.0`.

### Security

- Documented as **development-only**; do not enable FrankenPHP `hot_reload` or register this bundle in production. See [SECURITY.md](SECURITY.md).

[1.5.1]: https://github.com/nowo-tech/HotReloadBundle/releases/tag/v1.5.1
[1.5.0]: https://github.com/nowo-tech/HotReloadBundle/releases/tag/v1.5.0
[1.4.2]: https://github.com/nowo-tech/HotReloadBundle/releases/tag/v1.4.2
[1.4.1]: https://github.com/nowo-tech/HotReloadBundle/releases/tag/v1.4.1
[1.4.0]: https://github.com/nowo-tech/HotReloadBundle/releases/tag/v1.4.0
[1.3.2]: https://github.com/nowo-tech/HotReloadBundle/releases/tag/v1.3.2
[1.3.1]: https://github.com/nowo-tech/HotReloadBundle/releases/tag/v1.3.1
[1.3.0]: https://github.com/nowo-tech/HotReloadBundle/releases/tag/v1.3.0
[1.2.1]: https://github.com/nowo-tech/HotReloadBundle/releases/tag/v1.2.1
[1.2.0]: https://github.com/nowo-tech/HotReloadBundle/releases/tag/v1.2.0
[1.1.0]: https://github.com/nowo-tech/HotReloadBundle/releases/tag/v1.1.0
[1.0.0]: https://github.com/nowo-tech/HotReloadBundle/releases/tag/v1.0.0
[Unreleased]: https://github.com/nowo-tech/HotReloadBundle/compare/v1.8.2...HEAD
[1.8.2]: https://github.com/nowo-tech/HotReloadBundle/compare/v1.8.1...v1.8.2
[1.8.1]: https://github.com/nowo-tech/HotReloadBundle/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/nowo-tech/HotReloadBundle/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/nowo-tech/HotReloadBundle/compare/v1.6.2...v1.7.0
[1.6.2]: https://github.com/nowo-tech/HotReloadBundle/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/nowo-tech/HotReloadBundle/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/nowo-tech/HotReloadBundle/compare/v1.5.6...v1.6.0
[1.5.6]: https://github.com/nowo-tech/HotReloadBundle/compare/v1.5.5...v1.5.6
[1.5.5]: https://github.com/nowo-tech/HotReloadBundle/compare/v1.5.4...v1.5.5
