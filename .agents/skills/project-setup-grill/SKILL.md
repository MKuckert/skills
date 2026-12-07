---
name: project-setup-grill
description: Structured project-kickoff grilling workflow to clarify Git remote hosting, issue/ticket tracking, CI, deployment targets, agent harness, model routing, sandboxing, MCP tools, and agentic workflow before writing code or automation. Use when starting a new project or repository, or when the user wants to grill or stress-test the technical setup, toolchain, or agent workflow before scaffolding.
---

# Project Setup Grill

A structured, adversarial-yet-pragmatic kickoff grilling skill (inspired by Matt Pocock's grilling approach). Before scaffolding repositories, CI pipelines, or agentic automation, interrogate the technical setup to expose implicit assumptions, tight couplings, missing guardrails, and operational blind spots.

This skill applies the mechanics of iterative grilling to the project's toolchain and agent setup. Load an available `grilling` skill. Ask the user which to use if multiple are available.

This skill covers *how the project is built, shipped, and worked on* (tooling, infrastructure, and agent setup). For *what is being built* (the system's architecture, data, NFRs, and runtime operations), use the `architecture-grill` skill instead.

## Core Principles

1. **Concrete over abstract:** Reject vague answers like "standard GitHub setup" or "we'll use Claude." Pin down exact hosts, runners, environments, models, permissions, and handoff rules.
2. **Track uncertainty explicitly:** Every open item is marked `OPEN` (must be resolved before implementation/automation) or `DEFER` (consciously postponed with a clear trigger or owner).
3. **Probe seams and failure modes:** Focus on where tools meet—authentication boundaries, CI vs. local agent parity, destructive MCP capabilities, environment promotion (`dev` -> `test` -> `prod`), and silent failures.
4. **Keep rounds focused:** Ask sharp, targeted questions each round. Summarize confirmed decisions, list `OPEN` / `DEFER` items, and drill into weak spots in subsequent rounds until no blocking unknowns remain.

---

## Round 1: Baseline Infrastructure & Agent Stack

Start every kickoff by establishing the foundational technical constraints across these core dimensions:

1. **Git Remote & Repository Topology**
   - Which Git host is used (e.g., GitHub, GitLab, Gitea, Forgejo, Bitbucket, self-hosted)?
   - Single repo or monorepo? Are there existing upstream/external repositories or branch protection / merge rules we must respect?
2. **Issues, Tickets & Specification Source**
   - Where do issues, tasks, and acceptance criteria live (e.g., GitHub Issues, Linear, Jira, GitLab Issues, local Markdown/repo files)?
   - Is ticket state updated manually, via CLI/API, or automatically by CI/agents?
3. **CI/CD & Quality Gates**
   - Which CI system runs checks and builds (e.g., GitHub Actions, GitLab CI, Woodpecker, Jenkins, local/self-hosted runners)?
   - Which checks block merges or releases (linting, typechecking, unit/integration tests, security scans)?
4. **Deployment Targets & Environments**
   - What deployment targets exist (e.g., `local`, `dev`, `test`/`staging`, `prod`) and where do they run (containers, VMs, serverless, bare metal, edge)?
   - How are promotions, rollbacks, and environment-specific configs/secrets separated?
5. **Agent Harness, Models & Workflow**
   - Which agent harness is used (e.g., Claude Code, Codex CLI, OpenCode, Cursor, custom harness) and how is it invoked (interactive, headless CLI, background workers, git worktrees)?
   - Which models are assigned to which roles (planning/architecture, implementation, code review, fast checks/subagents)?
   - What is the end-to-end agent workflow (ticket -> plan -> branch/worktree -> implementation -> verification -> PR -> review -> merge)?
6. **Sandboxing & Blast Radius**
   - How is the agent harness isolated (OS/kernel sandbox, Docker/Devcontainer, MicroVM, read-only mounts, network egress restrictions, command allowlists/denylists)?
   - What happens when an autonomous or semi-autonomous run attempts destructive file, Git, or network operations?
7. **MCP Servers & Tool Trust**
   - Which MCP servers or external tools are connected (e.g., filesystem, GitHub/GitLab, Linear/Jira, database, browser, cloud CLIs)?
   - Which tools have write or external side effects, how are credentials scoped (read-only vs. read-write), and where could untrusted inputs cause prompt injection?

---

## Follow-Up Rounds: Probing Couplings & Blind Spots

After Round 1, do **not** jump straight to implementation. Run 1–3 targeted follow-up rounds focused on the sharpest risks uncovered:

- **Harness <-> CI & Environment Parity:** Can the agent run the exact same test, lint, and build commands locally inside its sandbox that CI executes? What drifts between local, CI, `dev`, `test`, and `prod`?
- **Autonomy vs. Approval Gates:** Where does human-in-the-loop approval sit (plan sign-off, PR merge, production deploy, schema migrations, external API calls)?
- **Multi-Agent / Parallel Execution:** If multiple agents or worktrees run concurrently, how are file locks, ports, test databases, and branch conflicts prevented?
- **Secret & Credential Hygiene:** Which tokens are exposed to the agent runtime vs. restricted strictly to CI or deployment pipelines?
- **Failure & Recovery Modes:** How do you detect and recover from stuck runs, hallucinated fixes, broken migrations, or partial deployments?

---

## Output Format After Each Round

Maintain a concise, living state summary at the end of every turn:

```markdown
### Setup Grill Status — Round [N]

**Confirmed Decisions**
- **Git & Repo:** ...
- **Issues / Tickets:** ...
- **CI / Gates:** ...
- **Deployment Targets (`dev` / `test` / `prod`):** ...
- **Agent Harness & Models:** ...
- **Sandboxing & MCP Tools:** ...
- **Workflow:** ...

**Open / Deferred Items**
- `[OPEN]` ...
- `[DEFER]` ... (Trigger / Owner: ...)

**Next Questions (Round [N+1])**
1. ...
2. ...
3. ...
```

---

## Exit Criteria & Final Setup Brief

Conclude the grill only when all critical `OPEN` items are either resolved or explicitly converted to `DEFER` with clear ownership. Produce a clean **Project Technical Setup Brief** summarizing:

1. Toolchain & Infrastructure Matrix (Git, Tickets, CI, `dev`/`test`/`prod` targets)
2. Agent Harness, Model Routing & Workflow Contract
3. Security, Sandboxing & MCP Tool Boundaries
4. Explicit `DEFER` Backlog & Guardrails for Kickoff