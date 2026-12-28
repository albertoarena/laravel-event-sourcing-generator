# Changelog

All notable changes to `laravel-event-sorucing-generator` will be documented in this file:

## Unreleased

### What's Changed

* Chore: drop Laravel 11 (deprecated since v1.1.0) from the test matrix and `orchestra/testbench ^9` from `require-dev`. Laravel 11 security support ended in March 2026 and Composer now refuses to install any 11.x release because of unpatched security advisories, so the Laravel 11 jobs could no longer even install dependencies. Supported and tested: Laravel 12.x and 13.x. The runtime `illuminate/*` constraints are unchanged, so installs on Laravel 11 are not blocked, only untested and unsupported
* Security (docs site only): consolidate eight separate Dependabot pull requests into a single lockfile resolution, clearing all 20 open advisories against the Astro website, including a critical Astro RCE via AVIF image optimization (fixed in 7.2.8) and 13 `undici` alerts (fixed in 8.10.2). Two of those advisories had no working fix among the open pull requests: `devalue` 5.9.2 had been overtaken by a widened advisory range (`<= 5.9.2`), and `http-cache-semantics` had no pull request at all. `website/` is excluded from the Composer `dist` and is never installed by consumers
* Chore: group Dependabot **security** updates per ecosystem with `applies-to: security-updates`. Version updates and security updates are separate flows and only the former was grouped, which is why eight advisories opened eight pull requests against the same lock file, each forcing a rebase of the others
* Chore: pin the Dependabot schedule to Monday 06:00 `Europe/Rome`, lower `open-pull-requests-limit` to 5 (3 for Actions), move Actions to a monthly interval, and label each ecosystem
* Chore(deps): bump `@astrojs/starlight` to 0.42.4 and `astro` to 7.3.x; Starlight 0.42 rebuilds the mobile menu on the native Popover API, dropping support for Chromium < 116, Safari < 17 and Firefox < 125, and gaining a menu that works without JavaScript; the rendered documentation is otherwise unchanged
* Chore(deps): bump `laravel/framework` to 13.34.0 and `league/commonmark` to 2.10.3, clearing the three remaining `composer.lock` advisories (dev-only; `composer.lock` is excluded from the Composer `dist`)
* Chore(deps): bump `larastan/larastan`, `laravel/pint`, `phpstan/phpstan`, `orchestra/testbench` and `phpunit/phpunit` (dev-only)
* CI: bump `actions/deploy-pages` to 5.0.1 (SHA-pinned; adds backoff and jitter to deployment status polling)
* Chore(deps): bump `laravel/framework` to 13.35.0, `laravel/prompts` to 0.3.25, `phpstan/phpstan` to 2.3.1 and `larastan/larastan` to 3.12.3 (dev-only). CI does not run PHPStan, so the 2.3 bump was verified locally: no errors, all 83 tests pass
* Chore(deps): bump `@astrojs/starlight` to 0.42.5 (docs site only)
* Security (docs site only): bump `postcss-selector-parser` to 7.1.7, closing CVE-2026-104844. The fix became reachable once `@expressive-code/core` 0.44.3 moved to `postcss-nested ^7.0.2`
* Security (docs site only): bump `undici` to 8.12.3 and `zod` to 4.6.7, clearing four advisories (two high), with `vite` 8.3.5 and `rolldown` 1.2.15 alongside. `website/` is excluded from the Composer `dist` and is never installed by consumers
* Chore(deps): bump `@astrojs/starlight` to 0.42.6 and `astro` to 7.3.8 (docs site only); `astro` no longer depends on `esbuild`, which drops it from the lock file
* Chore(deps): bump `larastan/larastan` to 3.13.1 and `phpstan/phpstan` to 2.3.2, which also moved `laravel/framework` to 13.38 in the lock file (dev-only). Verified locally because CI does not run PHPStan: no errors, all 83 tests pass
* Security: bump `laravel/framework` to 13.45.0 and `symfony/serializer` to 7.4.25, with the rest of the Symfony 7.4 line, `guzzlehttp/guzzle` 8.6.2 and `league/commonmark` 2.10.11 alongside, clearing six advisories (one high: the Symfony Serializer building `UploadedFile` objects from request data). Dev-only; `composer.lock` is excluded from the Composer `dist`
* Chore(deps): bump `larastan/larastan` to 3.15.0, `laravel/pint` to 1.32.3 and `phpstan/phpstan` to 2.3.7 (dev-only). Verified locally because CI does not run PHPStan: no errors, all 83 tests pass
* Security (docs site only): bump `astro` to 7.4.14, clearing two advisories (one medium, one low). `website/` is excluded from the Composer `dist` and is never installed by consumers
* CI: bump `shivammathur/setup-php` to 2.40.0 and `actions/setup-node` to 7.1.0 (SHA-pinned)
* Chore: move the Composer and npm Dependabot schedules from weekly to monthly, matching GitHub Actions, and drop the now unused `day`, `time` and `timezone` keys. Grouping, the security groups and the 7 day cooldown are unchanged; security updates still open as advisories land
* Security (docs site only): bump `postcss-selector-parser` to 7.2.1, which also drops `cssesc` from the lock file. `website/` is excluded from the Composer `dist` and is never installed by consumers
* Chore(deps): bump `@astrojs/starlight` to 0.43.3, `astro` to 7.5.2 and `sharp` to 0.35.6 (docs site only)
* CI: bump `shivammathur/setup-php` to 2.41.0, `actions/setup-node` to 7.2.0 and `actions/upload-pages-artifact` to 5.0.1 (SHA-pinned)
* Chore(deps): bump `nikic/php-parser` to 5.10.0, `larastan/larastan` to 3.16.0, `laravel/pint` to 1.33.0, `orchestra/testbench` to 11.5.0, `phpstan/phpstan` to 2.4.1 and `phpunit/phpunit` to 12.5.51, with `laravel/framework` 13.49.0 and the rest of the Symfony 7.4 line alongside (dev-only; `composer.lock` is excluded from the Composer `dist`). Verified locally because CI does not run PHPStan: no errors, all 83 tests pass
* Docs: ban em-dashes across the README, docs site and contributor guides, fixing the generated reference pages at their source in `bin/docs-sync.php`
* Docs: add a square project logo (`art/logo.svg`, `art/logo.png`) for project listings

Known: the grouped Composer update again resolved Symfony down to the 7.4 LTS line, as in v1.1.3. Symfony 8.x requires PHP `>=8.4.1` while Dependabot resolves against the `^8.3` floor, so this recurs on every grouped update; a `config.platform.php` pin would hold the lock at Symfony 8 but would break the PHP 8.3 leg of the test matrix, which runs `composer update` rather than `composer install`.

No runtime code changed: `src/`, `config/` and the `composer.json` `require` constraints are identical to v1.1.3. The changes to the Composer `dist` archive are the dropped `orchestra/testbench ^9` in `require-dev`, the Laravel 11 row removed from the README compatibility table, and punctuation in `README.md`.

**Full Changelog**: https://github.com/albertoarena/laravel-event-sourcing-generator/compare/v1.1.3...main

## 1.1.3 - 2026-09-01

### What's Changed

* Docs: add a "Stay updated" section to the README offering the free Spatie Event Sourcing cheat sheet (printable PDF)
* Docs: add the [Why PHP](https://whyphp.dev) community badge
* Chore: retire the repo-views traffic badge, its daily workflow and the `TRAFFIC_TOKEN` secret; the accumulated counts were archived before the `traffic-data` branch was deleted
* Chore(deps): bump `orchestra/testbench`, `phpstan/phpstan`, `phpunit/phpunit` and `league/commonmark` (dev-only; `composer.lock` is excluded from the Composer `dist`)
* Chore(deps): regenerate `composer.lock` on PHP 8.4 to restore Symfony 8.1.x, which a grouped Dependabot update had resolved down to the 7.4 LTS line against the `^8.3` PHP floor
* Security (docs site only): bump `nanoid` to 3.3.18 in the Astro website, resolving GHSA-2v37-7h3g-55p8; `website/` is excluded from the Composer `dist` and is never installed by consumers

No runtime code changed: `src/`, `config/` and the `composer.json` constraints are identical to v1.1.2, so consumers are unaffected — this release exists to publish the README updates.

**Full Changelog**: https://github.com/albertoarena/laravel-event-sourcing-generator/compare/v1.1.2...v1.1.3

## 1.1.2 - 2026-08-05

### What's Changed

* Security: pin all GitHub Actions to full commit SHAs (with trailing version comments) to mitigate the tag-hijack supply-chain class demonstrated by the `tj-actions/changed-files` incident
* Security: add a Dependabot `cooldown` (7-day minimum age) for Composer, npm and GitHub Actions so a freshly published release cannot propagate instantly; group minor/patch bumps to reduce PR noise
* Security: add `SECURITY.md` documenting a private vulnerability disclosure policy
* Chore: add `scripts/plumb-scan.sh` to request a package quality re-scan (dev tooling, excluded from the Composer `dist`)

No runtime code changed: `src/` and the `composer.json` constraints are identical to v1.1.1, so consumers are unaffected — this release exists to publish the supply-chain hardening.

**Full Changelog**: https://github.com/albertoarena/laravel-event-sourcing-generator/compare/v1.1.1...v1.1.2

## 1.1.1 - 2026-07-23

### What's Changed

* Chore: add `.gitattributes` with `export-ignore` rules so development-only files (CI config, docs, tests, website, tooling) are excluded from the Composer `dist` archive, dramatically shrinking the distributed package
* Chore: normalise line endings to LF via `* text=auto eol=lf`

**Full Changelog**: https://github.com/albertoarena/laravel-event-sourcing-generator/compare/v1.1.0...v1.1.1

## 1.1.0 - 2026-06-30

### What's Changed

* Feature: add support for Laravel 12 and Laravel 13
* Feature: add support for PHP 8.5
* Breaking (dev/CI only): drop Laravel 10 from the test matrix (end-of-life since February 2025)
* Deprecation: Laravel 11 is retained as a supported floor for one release but is now deprecated (security support ended March 2026); a future release will remove it
* Chore: widen `orchestra/testbench` dev constraint to `^9 || ^10 || ^11` and expand the CI matrix to PHP 8.3/8.4/8.5 × Laravel 11/12/13
* Chore: bump `larastan/larastan` to `^3.0` and `phpstan/phpstan` to `^2.0` (required for Laravel 12/13 static analysis)
* Fix: harden `preg_replace`/`Str::replaceMatches` return handling in `StubReplacer` flagged by PHPStan 2

This clears the three `laravel/framework` security advisories surfaced by `composer audit`, which were unpatchable on the end-of-life Laravel 11 branch. The runtime `require` constraints are unchanged (`illuminate/contracts` / `illuminate/support`), so consumers on any supported Laravel are unaffected.

**Full Changelog**: https://github.com/albertoarena/laravel-event-sourcing-generator/compare/v1.0.15...v1.1.0

## 1.0.15 - 2026-06-16

### What's Changed

* Fix: Slack notification label now honours the configured primary key (was hard-coded to `uuid`, so non-UUID models incorrectly displayed `uuid` in Slack messages)
* Chore: remove unused `tests/Mocks/MockFilesystem.php`
* Chore: remove `stopOnFailure="true"` from `phpunit.xml` so CI surfaces all regressions in a single run
* Chore: bump `guzzlehttp/*` transitive dev dependencies (Dependabot #18)
* Docs: add codebase review plan and unit-test scoping plan; document `composer audit` triage for transitive dev dependencies

**Full Changelog**: https://github.com/albertoarena/laravel-event-sourcing-generator/compare/v1.0.14...v1.0.15

## 1.0.14 - 2026-05-06

### What's Changed

* Chore: upgrade PHPUnit from v11 to v12 and migrate configuration
* Chore: add Claude local settings to `.gitignore`

**Full Changelog**: https://github.com/albertoarena/laravel-event-sourcing-generator/compare/v1.0.13...v1.0.14

## 1.0.13 - 2026-04-07

### What's Changed

* CI: update PHP versions to 8.3 and 8.4 (drop PHP 8.2)
* Security: upgrade PHPUnit to 11.5.50
* Docs: add CLAUDE.md guidance file, improve README structure and clarity
* Docs: add Packagist badges and fix broken anchors
* Chore: update dependencies

**Full Changelog**: https://github.com/albertoarena/laravel-event-sourcing-generator/compare/v1.0.12...v1.0.13

## 1.0.12 - 2025-03-18

### What's Changed

* Migrations, bug fix: exclude down() method from being parsed

**Full Changelog**: https://github.com/albertoarena/laravel-event-sourcing-generator/compare/v1.0.11...v1.0.12

## 1.0.11 - 2025-03-18

### What's Changed

* Migrations, support dropColumn and renameColumn
* Migrations, support excluded parameter

**Full Changelog**: https://github.com/albertoarena/laravel-event-sourcing-generator/compare/v1.0.10...v1.0.11

## 1.0.10 - 2025-03-18

### What's Changed

* Composer update (Laravel 11.44.2)

**Full Changelog**: https://github.com/albertoarena/laravel-event-sourcing-generator/compare/v1.0.9...v1.0.10

## 1.0.9 - 2025-03-16

### What's Changed

* Add database notifications

**Full Changelog**: https://github.com/albertoarena/laravel-event-sourcing-generator/compare/v1.0.8...v1.0.9

## 1.0.8 - 2025-02-16

### What's Changed

* Support update migrations

**Full Changelog**: https://github.com/albertoarena/laravel-event-sourcing-generator/compare/v1.0.7...v1.0.8

## 1.0.7 - 2024-12-31

### What's Changed

* Support PHP 8.3

**Full Changelog**: https://github.com/albertoarena/laravel-event-sourcing-generator/compare/v1.0.6...v1.0.7

## 1.0.6 - 2024-12-21

### What's Changed

* Fix Slack notifications
* Improve stub asserts

**Full Changelog**: https://github.com/albertoarena/laravel-event-sourcing-generator/compare/v1.0.5...v1.0.6

## 1.0.5 - 2024-12-21

### What's Changed

* Fix: do not add comments for Blueprint skipped methods

**Full Changelog**: https://github.com/albertoarena/laravel-event-sourcing-generator/compare/v1.0.4...v1.0.5

## 1.0.4 - 2024-12-21

### What's Changed

* Improve documentation
* Add changelog
* Change indentation option
* Improve documentation. Add Contributing page.

**Full Changelog**: https://github.com/albertoarena/laravel-event-sourcing-generator/compare/v1.0.3...v1.0.4

## 1.0.3 - 2024-12-20

### What's Changed

* Refactor aggregates to use Spatie folders
* Composer update

**Full Changelog**: https://github.com/albertoarena/laravel-event-sourcing-generator/compare/v1.0.2...v1.0.3

## 1.0.2 - 2024-12-02

### What's Changed

* Fix namespace of generated unit tests

**Full Changelog**: https://github.com/albertoarena/laravel-event-sourcing-generator/compare/v1.0.1...v1.0.2

## 1.0.1 - 2024-12-01

### What's Changed

* Infer if Carbon must be included in generated files

**Full Changelog**: https://github.com/albertoarena/laravel-event-sourcing-generator/compare/v1.0.0...v1.0.1

## 1.0.0 - 2024-11-25

### What's Changed

* first version!

