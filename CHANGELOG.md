# Changelog

## [0.1.1](https://github.com/pkcprotocol/active-page-sort/compare/v0.1.0...v0.1.1) (2026-12-19)

## [0.1.0](https://github.com/pkcprotocol/active-page-sort/compare/v0.0.8...v0.1.0) (2026-11-30)

### ⚠ BREAKING CHANGES

* code that calls `activePageSort` or `validatePageSortSettings`
directly, such as a UI re-sorting a page, must pass a `log` (a
@pkcprotocol/pkc-logger `Logger`). Communities are unaffected: pkc-js passes
its own.

### Features

* require log, follow pkc-js 0.0.167 ([#7](https://github.com/pkcprotocol/active-page-sort/issues/7)) ([3eab50a](https://github.com/pkcprotocol/active-page-sort/commit/3eab50a305dda67ef3a022bf0f455c23c44c4035))

## [0.0.8](https://github.com/pkcprotocol/active-page-sort/compare/v0.0.7...v0.0.8) (2026-11-13)

### Features

* find the sort under an owner-chosen wire key, follow pkc-js 0.0.143 ([#4](https://github.com/pkcprotocol/active-page-sort/issues/4)) ([d96ebb3](https://github.com/pkcprotocol/active-page-sort/commit/d96ebb36fa63215f2baedbf02690fad3333e27c7))

## [0.0.7](https://github.com/pkcprotocol/active-page-sort/compare/v0.0.6...v0.0.7) (2026-10-18)

## [0.0.6](https://github.com/pkcprotocol/active-page-sort/compare/v0.0.5...v0.0.6) (2026-10-18)

### Features

* add a bumpLimit option, replies past a thread's first N do not bump it ([767f7ac](https://github.com/pkcprotocol/active-page-sort/commit/767f7ac7c59f15dc498239968d80a526f709d14d)), closes [#3](https://github.com/pkcprotocol/active-page-sort/issues/3)

## [0.0.5](https://github.com/pkcprotocol/active-page-sort/compare/v0.0.4...v0.0.5) (2026-10-18)

### Features

* follow pkc-js's tombstone rule, a dropped reply no longer hides the replies under it ([8986a6e](https://github.com/pkcprotocol/active-page-sort/commit/8986a6eb50c50b1c6f3e9320249b8cb901933719)), closes [pkc-js#407](https://github.com/pkcprotocol/pkc-js/issues/407) [#2](https://github.com/pkcprotocol/active-page-sort/issues/2)

## [0.0.4](https://github.com/pkcprotocol/active-page-sort/compare/v0.0.3...v0.0.4) (2026-10-18)

### Features

* apply the published exclusions to the replies inside score ([284e212](https://github.com/pkcprotocol/active-page-sort/commit/284e212cf054304600a75367abe2b625a35ae07f))

## [0.0.3](https://github.com/pkcprotocol/active-page-sort/compare/v0.0.2...v0.0.3) (2026-10-17)

## [0.0.2](https://github.com/pkcprotocol/active-page-sort/compare/v0.0.1...v0.0.2) (2026-10-17)

### Build System

* **deps:** require pkc-js 0.0.110 and use its named page sort type exports ([8b8ee99](https://github.com/pkcprotocol/active-page-sort/commit/8b8ee99b9631500e6aac6db295034385305363fe)), closes [pkcprotocol/pkc-js#397](https://github.com/pkcprotocol/pkc-js/issues/397)

## 0.0.1 (2026-10-17)

### Features

* implement the keyword no-bump active page sort with unit and e2e tests ([5fb65c7](https://github.com/pkcprotocol/active-page-sort/commit/5fb65c78d6e21b8fcef368cce681729673d7cbb2))
