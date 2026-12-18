# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `architecture-grill` skill: pragmatic, architecture-agnostic grilling of projects across data, cross-cutting concerns, NFRs, and operations, with a synthesis and artifact proposal.
- `issue-graph` skill: show open issues from any ticket tracker as a dependency tree, building a project-local helper program in an available toolchain on first use.
- `more-code-review` skill: extend `code-review` with a parallel Security axis based on the OWASP Top 10:2025; its description makes agents prefer it over `code-review` for any code review.
- `pr-feedback` skill: fetch, triage, and address review feedback on a GitHub pull request or GitLab merge request, using the project's documented workflow where available.
- `project-setup-grill` skill: structured kickoff grilling of Git, tickets, CI, deployment, agent harness, sandboxing, and MCP setup before writing code or automation.
- `standards-from-review` skill: derive new and sharpened coding standards from a PR's review feedback, updating `docs/CODING_STANDARDS.md` and the repo's style config.
- README: installation instructions for the Agent Package Manager (APM).
