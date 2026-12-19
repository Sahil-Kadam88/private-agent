# PrivateAgent changelog

## Unreleased

- Adopted the [Apache License 2.0](LICENSE) for this repository and documented [Sahil Dashrath Kadam's role as Core Maintainer](MAINTAINERS.md).
- Added contributor and security guides, governance, review ownership, issue forms and a pull request checklist.
- Added Flutter CI, checks for accidentally committed credentials and a manual Android release build check.
- Clarified model data sharing, Telegram setup, local test logging and Android signing in the README.

## [1.1.0](https://github.com/Sahil-Kadam88/private-agent/releases/tag/v1.1.0) — 2026-09-30

Android build `1.1.0+2` introduced a white, black and red theme, a circular launcher icon and an updated in-app mark. This release enabled R8 shrinking, removed unused dependencies and included universal and per-architecture APKs.

The [release report](FINAL_REPORT.md) records build sizes, tests and device checks that were still pending. The APKs used debug signing.
