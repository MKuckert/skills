# Skills

A collection of agent skills (`SKILL.md`-based) for coding agents such as Claude Code, Codex, pi and others.

## Installation

Install via the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx skills add https://github.com/MKuckert/skills
```

## Available skills

| Skill | Description |
| --- | --- |
| [`architecture-grill`](.agents/skills/architecture-grill/SKILL.md) | Pragmatic, architecture-agnostic "grilling" of new projects, services and refactorings in focused rounds, from overall context down to NFRs, security and operations. Tracks open or deferred decisions and proposes a suitable output artifact. |
| [`experiment-design`](.agents/skills/experiment-design/SKILL.md) | Helps formulate experiments (e.g. A/B tests, pilots, hypothesis checks) along a structured template: setup, changed variables, hypotheses, counter-hypotheses, evaluation and execution. Turns unstructured brain dumps into the template. *(German)* |
| [`issue-graph`](.agents/skills/issue-graph/SKILL.md) | Shows open issues from the project's ticket tracker as a `git log --graph`-style dependency tree, using native blocker relations or `Blocked by:`/`Blocks:` conventions, with filters and focus on one issue. On first use, detects the tracker and access method, probes available toolchains, and builds a small project-local helper program. |
| [`pr-feedback`](.agents/skills/pr-feedback/SKILL.md) | Fetches review feedback on a GitHub pull request or GitLab merge request from any reviewer, sorts it by priority, applies and commits the fixes, asks before pushing them to the PR branch, replies to each comment in the PR once pushed and reports per comment what was addressed, disagreed with or deferred. Uses the project's documented workflow if there is one, otherwise `gh`/`glab`, and asks the user if neither works. |
| [`project-setup-grill`](.agents/skills/project-setup-grill/SKILL.md) | Structured project-kickoff grilling of the technical setup (Git hosting, tickets, CI, deployment targets, agent harness, model routing, sandboxing, MCP tools, agent workflow), tracking `OPEN`/`DEFER` items per round. Ends with a Project Technical Setup Brief. |
