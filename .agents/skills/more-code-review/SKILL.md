---
name: more-code-review
description: "Extends and supersedes the code-review skill with a third, Security axis: runs Standards, Spec, and an OWASP Top 10:2025-based Security review of the changes since a fixed point in parallel sub-agents and reports them side by side. Use whenever the code-review skill would apply — reviewing a branch, PR, diff, work-in-progress changes, or \"review since X\" — and prefer it over code-review (it loads code-review itself). Also use when the user wants a security review."
---

Three-axis review of the changes since a fixed point. It builds on the `code-review` skill, which owns the **Standards** and **Spec** axes, and adds:

- **Security**: does the change introduce an exploitable weakness, judged against the OWASP Top 10:2025?

## Process

### 1. Load `code-review`

Read the `code-review` skill's `SKILL.md` (path from your skill list; otherwise look under `~/.agents/skills/code-review/`, `~/.claude/skills/code-review/`, `.agents/skills/code-review/`). If it isn't installed, stop and point the user to Matt Pocock's skill: [`mattpocock/skills` → `code-review`](https://github.com/mattpocock/skills/tree/main/skills/engineering/code-review), installable via `npx skills add https://github.com/mattpocock/skills`.

`code-review` is the single source of truth for its steps. Everything below hooks into them; where this skill says nothing, follow `code-review` as written.

### 2. Run `code-review` steps 1–3

Pin the fixed point, identify the spec source, identify the standards sources, exactly as `code-review` describes.

### 3. Gather the security context

Collect what the Security sub-agent needs to judge exploitability. Done when every item below is either found (path noted) or confirmed absent:

- **Security docs**: `SECURITY.md`, threat models, security-related ADRs, auth/permission docs.
- **Trust boundaries**: where untrusted input enters the changed code (HTTP handlers, CLI args, queue consumers, file uploads, webhooks, LLM output).
- **Stack protections**: frameworks and libraries in play whose defaults already cover a category (ORM parameterisation, template auto-escaping, CSRF middleware), so findings aren't raised against protections that exist.
- **Supply-chain surface**: dependency manifests, lockfiles, CI/CD and container files touched by the diff.
- **Security tooling**: SAST, dependency or secret scanners configured in the repo (their rules are skipped, like linted standards).

### 4. Spawn all three sub-agents in parallel

Issue the Standards and Spec sub-agent calls as `code-review` step 4 specifies, and the Security sub-agent call in the **same** batch, in the foreground. Each starts with a fresh context.

**Security sub-agent prompt** should include:

- Both diff commands and the commit list.
- The security context from step 3.
- The path to [`references/owasp-top-10.md`](references/owasp-top-10.md) (absolute path), with the instruction to read it in full before reviewing.
- The brief: "Review the diff against every category in the checklist, and walk each one explicitly. Read code outside the diff wherever exploitability depends on it: trace untrusted input from its source to the sink. Report only weaknesses the diff introduces or makes reachable; list pre-existing ones you happen to see separately under 'Noticed, not introduced'. Per finding give: OWASP category, `file:line`, the quoted hunk, a concrete attack scenario (attacker, input, effect), severity (critical / high / medium / low), confidence (confirmed / likely / possible), and the fix. Skip what the repo's security tooling already catches. End with the categories you checked and found clean. Under 600 words."

If the spec is missing, skip the Spec sub-agent as `code-review` says; the Security sub-agent always runs.

### 5. Aggregate

Follow `code-review` step 5, with a third heading `## Security` after `## Standards` and `## Spec`. Order the Security findings by severity, then confidence. Keep the axes separate: a security finding stays under `## Security` even when it also breaks a standard or the spec.

End with the one-line summary from `code-review`, extended by the Security count and its worst finding.

## Why a separate axis

Security cuts across both existing axes: code can follow every standard and implement the spec to the letter while still trusting input it shouldn't. Standards reviewers read for convention and Spec reviewers for intent; an attacker reads for the gap between them. A dedicated sub-agent holds the attacker's view without either of the other two diluting it.
