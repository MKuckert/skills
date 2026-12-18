# Skills

A collection of agent skills (`SKILL.md`-based) for coding agents such as Claude Code, Codex, pi and others.

## Installation

Install via the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx skills add https://github.com/MKuckert/skills
```

### Agent Package Manager (APM)

Alternatively, install via Microsoft's [Agent Package Manager (APM)](https://github.com/microsoft/apm) (for example `brew install apm` or `pip install apm-cli`):

```bash
# All skills
apm install MKuckert/skills

# A single skill (saved to apm.yml)
apm install MKuckert/skills --skill architecture-grill
```

Or declare the dependency in your project's `apm.yml` and run `apm install`:

```yaml
dependencies:
  apm:
    - git: MKuckert/skills
      skills:
        - architecture-grill
        - pr-feedback
```

APM records the exact commit in `apm.lock.yaml`. Commit it so every clone gets the same skills.

## Available skills

| Skill | Description |
| --- | --- |
| [`architecture-grill`](.agents/skills/architecture-grill/SKILL.md) | Pragmatic, architecture-agnostic "grilling" of new projects, services and refactorings in focused rounds, from overall context down to NFRs, security and operations. Tracks open or deferred decisions and proposes a suitable output artifact. |
| [`experiment-design`](.agents/skills/experiment-design/SKILL.md) | Helps formulate experiments (e.g. A/B tests, pilots, hypothesis checks) along a structured template: setup, changed variables, hypotheses, counter-hypotheses, evaluation and execution. Turns unstructured brain dumps into the template. *(German)* |
| [`issue-graph`](.agents/skills/issue-graph/SKILL.md) | Shows open issues from the project's ticket tracker as a `git log --graph`-style dependency tree, using native blocker relations or `Blocked by:`/`Blocks:` conventions, with filters and focus on one issue. On first use, detects the tracker and access method, probes available toolchains, and builds a small project-local helper program. |
| [`more-code-review`](.agents/skills/more-code-review/SKILL.md) | Extends the `code-review` skill with a third, Security axis: Standards, Spec, and an OWASP Top 10:2025-based Security review run as parallel sub-agents and reported side by side, with severity, confidence and attack scenario per security finding. Requires Matt Pocock's [`code-review`](https://github.com/mattpocock/skills/tree/main/skills/engineering/code-review) skill. |
| [`pr-feedback`](.agents/skills/pr-feedback/SKILL.md) | Fetches review feedback on a GitHub pull request or GitLab merge request from any reviewer, sorts it by priority, applies and commits the fixes, asks before pushing them to the PR branch, replies to each comment in the PR once pushed and reports per comment what was addressed, disagreed with or deferred. Uses the project's documented workflow if there is one, otherwise `gh`/`glab`, and asks the user if neither works. |
| [`project-setup-grill`](.agents/skills/project-setup-grill/SKILL.md) | Structured project-kickoff grilling of the technical setup (Git hosting, tickets, CI, deployment targets, agent harness, model routing, sandboxing, MCP tools, agent workflow), tracking `OPEN`/`DEFER` items per round. Ends with a Project Technical Setup Brief. |
| [`standards-from-review`](.agents/skills/standards-from-review/SKILL.md) | Run after `pr-feedback`: distills the PR's review feedback into generalizable lessons, routes mechanical rules into the repo's style/linter config and judgement calls into `docs/CODING_STANDARDS.md` (new, sharpened, or replaced rules), confirms the proposal with the user, then applies, runs the checks, and commits. User-invoked only. |
