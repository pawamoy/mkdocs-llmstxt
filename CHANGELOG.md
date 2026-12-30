# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

<!-- insertion marker -->
## [0.5.2](https://github.com/pawamoy/mkdocs-llmstxt/releases/tag/0.5.2) - 2026-12-30

<small>[Compare with 0.5.1](https://github.com/pawamoy/mkdocs-llmstxt/compare/0.5.1...0.5.2)</small>

### Build

- Increase minimum Python version to 3.11.5 to lock more recent dependency versions ([231389e](https://github.com/pawamoy/mkdocs-llmstxt/commit/231389ee72a09fb445e450487b4f1f2f76f90fec) by Timothée Mazzucotelli).

### Dependencies

- Replace mdformat-tables with mdformat-gfm ([ec909c3](https://github.com/pawamoy/mkdocs-llmstxt/commit/ec909c319bb8c8fbb3409e2c3ab6533bfa5f9685) by Timothée Mazzucotelli).

## [0.5.1](https://github.com/pawamoy/mkdocs-llmstxt/releases/tag/0.5.1) - 2026-10-06

<small>[Compare with 0.5.0](https://github.com/pawamoy/mkdocs-llmstxt/compare/0.5.0...0.5.1)</small>

### Build

- Drop support for Python 3.10 ([53623ce](https://github.com/pawamoy/mkdocs-llmstxt/commit/53623ce83bd03b7f7045e3d8473ec10782cde570) by Timothée Mazzucotelli).

## [0.5.0](https://github.com/pawamoy/mkdocs-llmstxt/releases/tag/0.5.0) - 2025-11-20

<small>[Compare with 0.4.0](https://github.com/pawamoy/mkdocs-llmstxt/compare/0.4.0...0.5.0)</small>

### Features

- Resolve relative links to absolute ones, link to generated Markdown files ([52e0318](https://github.com/pawamoy/mkdocs-llmstxt/commit/52e0318be1965494a8d3bdc854a25e02e6f71cb8) by 권세인). [Issue-22](https://github.com/pawamoy/mkdocs-llmstxt/issues/22), [PR-26](https://github.com/pawamoy/mkdocs-llmstxt/pull/26), Co-authored-by: Timothée Mazzucotelli <dev@pawamoy.fr>

## [0.4.0](https://github.com/pawamoy/mkdocs-llmstxt/releases/tag/0.4.0) - 2025-10-03

<small>[Compare with 0.3.2](https://github.com/pawamoy/mkdocs-llmstxt/compare/0.3.2...0.4.0)</small>

### Features

- Add `base_url` config option ([718b0bc](https://github.com/pawamoy/mkdocs-llmstxt/commit/718b0bcc0183d6c64a57dc2efee93552d170e9e3) by Jo Stichbury). [PR-25](https://github.com/pawamoy/mkdocs-llmstxt/pull/25)

## [0.3.2](https://github.com/pawamoy/mkdocs-llmstxt/releases/tag/0.3.2) - 2025-09-19

<small>[Compare with 0.3.1](https://github.com/pawamoy/mkdocs-llmstxt/compare/0.3.1...0.3.2)</small>

### Code Refactoring

- Skip files not found, log warning (don't crash) ([8407d93](https://github.com/pawamoy/mkdocs-llmstxt/commit/8407d9316960d7f4713d7ab0d7c5aeb8d2ced7e8) by Timothée Mazzucotelli). [Issue-23](https://github.com/pawamoy/mkdocs-llmstxt/issues/23)

## [0.3.1](https://github.com/pawamoy/mkdocs-llmstxt/releases/tag/0.3.1) - 2025-08-05

<small>[Compare with 0.3.0](https://github.com/pawamoy/mkdocs-llmstxt/compare/0.3.0...0.3.1)</small>

### Bug Fixes

- Preserve user-defined ordering of pages ([1359e25](https://github.com/pawamoy/mkdocs-llmstxt/commit/1359e250e675f7742d18f9641136fccc26199773) by Timothée Mazzucotelli). [Issue-21](https://github.com/pawamoy/mkdocs-llmstxt/issues/21)

## [0.3.0](https://github.com/pawamoy/mkdocs-llmstxt/releases/tag/0.3.0) - 2025-07-14

<small>[Compare with 0.2.0](https://github.com/pawamoy/mkdocs-llmstxt/compare/0.2.0...0.3.0)</small>

### Features

- Support file descriptions ([33f64b3](https://github.com/pawamoy/mkdocs-llmstxt/commit/33f64b306199218dbb34cd796e59113388a6c26c) by Logan). [Issue-6](https://github.com/pawamoy/mkdocs-llmstxt/issues/6), [PR-8](https://github.com/pawamoy/mkdocs-llmstxt/pull/8), Co-authored-by: Timothée Mazzucotelli <dev@pawamoy.fr>

### Bug Fixes

- Support formatting Markdown tables ([f1fc875](https://github.com/pawamoy/mkdocs-llmstxt/commit/f1fc8757dcab95af7b645331ddc5f1f01888bc88) by Timothée Mazzucotelli). [Issue-13](https://github.com/pawamoy/mkdocs-llmstxt/issues/13)

## [0.2.0](https://github.com/pawamoy/mkdocs-llmstxt/releases/tag/0.2.0) - 2025-04-08

<small>[Compare with 0.1.0](https://github.com/pawamoy/mkdocs-llmstxt/compare/0.1.0...0.2.0)</small>

### Breaking changes

The configuration options changed, check the docs.

### Code Refactoring

- Actually generate llms.txt file as per the specification ([1f0e417](https://github.com/pawamoy/mkdocs-llmstxt/commit/1f0e417855240a8aab07c3cbcfeb8b8251c1ffb4) by Victorien). [Issue-1](https://github.com/pawamoy/mkdocs-llmstxt/issues/1), [PR-4](https://github.com/pawamoy/mkdocs-llmstxt/pull/4), Co-authored-by: Timothée Mazzucotelli <dev@pawamoy.fr>
- Use public/internal API layout ([4dff69d](https://github.com/pawamoy/mkdocs-llmstxt/commit/4dff69db35d895e8d04535e75a2e08d0a219dc88) by Timothée Mazzucotelli).

## [0.1.0](https://github.com/pawamoy/mkdocs-llmstxt/releases/tag/0.1.0) - 2025-01-14

<small>[Compare with first commit](https://github.com/pawamoy/mkdocs-llmstxt/compare/6f25f9610f2fbccdbaf3f8960bc058dc3d2a8c1e...0.1.0)</small>

### Features

- Implement first version ([e4d9c5e](https://github.com/pawamoy/mkdocs-llmstxt/commit/e4d9c5e76fa2dce9c190fdb1bb6bb873d1f6622e) by Timothée Mazzucotelli).
- Initial commit ([6f25f96](https://github.com/pawamoy/mkdocs-llmstxt/commit/6f25f9610f2fbccdbaf3f8960bc058dc3d2a8c1e) by Timothée Mazzucotelli).
