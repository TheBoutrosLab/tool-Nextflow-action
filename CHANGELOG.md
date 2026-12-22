# Changelog

All notable changes to the tool_name Docker file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.5.1] - 2026-12-22

### Fixed

- Allow Nextflow config tests triggered by the release GitHub App
- Fix crash in permission check for runs not triggered by a comment

## [1.5.0] - 2026-12-21

### Added

- Add reusable workflow to attach source with submodules to a release using a GitHub App

## [1.4.0] - 2026-12-04

### Changed

- Support the `pull_request` trigger for Nextflow config tests, including read-only Dependabot runs
- Only run Nextflow config tests for trusted trigger events, never for fork-controlled pull request events
- Only test fork pull requests in response to `/run-tests` comments naming the reviewed commit SHA
- Reject `/fix-tests` on fork pull requests

## [1.3.1] - 2026-10-27

### Fixed

- Pass the params file and CLI params to the config builder in Nextflow 25.10.5

## [1.3.0] - 2026-10-27

### Added

- Add support for testing configuration in Nextflow 25.10.5

## [1.2.0] - 2026-02-18

## [1.1.0] - 2026-02-18

### Changed

- Use `TheBoutrosLab` actions

## [1.0.0] - 2025-01-24

### Added

- Action to build and deploy documentation on GitHub Pages
- `backfill.py` script to generate documentation for existing tags
- Add reusable workflow to run Nextflow regression tests
- Add new `nextflow-config-tests` Docker image linked to this repository
- Add `nfconfigtest` script to run regression tests locally
- Add `summary` check for Nextflow tests
- Ability for Nextflow tests to self-resolve in response to "/fix-tests" comments
- Add support for testing configuration in Nextflow 24.10.4

### Changed

- Update output file name to explicitly specify `submodules`
- Update documentation action to use tags and 'development' versions
- Improved GitHub links in documentation links for tagged versions
- Add dynamic mocks to Nextflow regression tests
- Resolve permissions issues with Nextflow tests via multiple workflows
- Rename workflow and status check name to 'Nextflow config tests'

### Fixed

- No longer fail on missing `gh-pages` branch
- No longer fail on relative links to directories
- No longer fail on broken links
- Properly format headings with embedded markdown
- Handle constructing anchor links for repeated headings
- No longer fail when no Nextflow tests are discovered
- Do not store GITHUB_TOKEN in release bundle
- Add new breaking `include-hidden-files` argument to `update-artifact`

## [1.0.0-rc.1] - 2022-08-22

### Added

- Action to tar repository with submodules
- Action to add source code with submodules as release asset

[1.0.0]: https://github.com/TheBoutrosLab/tool-Nextflow-action/compare/v1.0.0-rc.1...v1.0.0
[1.0.0-rc.1]: https://github.com/TheBoutrosLab/tool-Nextflow-action/releases/tag/v1.0.0-rc.1
[1.1.0]: https://github.com/TheBoutrosLab/tool-Nextflow-action/compare/v1.0.0...v1.1.0
[1.2.0]: https://github.com/TheBoutrosLab/tool-Nextflow-action/compare/v1.1.0...v1.2.0
[1.3.0]: https://github.com/TheBoutrosLab/tool-Nextflow-action/compare/v1.2.0...v1.3.0
[1.3.1]: https://github.com/TheBoutrosLab/tool-Nextflow-action/compare/v1.3.0...v1.3.1
[1.4.0]: https://github.com/TheBoutrosLab/tool-Nextflow-action/compare/v1.3.1...v1.4.0
[1.5.0]: https://github.com/TheBoutrosLab/tool-Nextflow-action/compare/v1.4.0...v1.5.0
[1.5.1]: https://github.com/TheBoutrosLab/tool-Nextflow-action/compare/v1.5.0...v1.5.1
[unreleased]: https://github.com/TheBoutrosLab/tool-Nextflow-action/compare/v1.5.1...HEAD
