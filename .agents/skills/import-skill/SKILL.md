---
name: import-skill
description: Import an existing skill into this repository — translate it to English, review it, confirm with the user, update the README and CHANGELOG, then commit. Manual trigger only.
---

# Import a skill

Import a skill into this repository. The argument is a source: a path to a skill directory or `SKILL.md`, a URL, or pasted content. If none was given, ask for it.

Repository conventions live in `AGENTS.md` (English only, `GLOSSARY.md` terms, Conventional Commits, Keep a Changelog). Follow them.

## Steps

1. **Load the source.** Read `SKILL.md` and every supporting file (`references/`, `scripts/`, assets). Note what files exist and how `SKILL.md` references them.

2. **Pick the target.** Target directory is `<name>/` at the repo root, `<name>` = the frontmatter `name` (lowercase, digits, hyphens, ≤ 64 chars). If the directory already exists, stop and ask: overwrite, merge, or rename.

3. **Translate to English.** Translate everything that is not English: frontmatter `description`, body, supporting files, comments in scripts, and file names (e.g. `vorlage.md` → `template.md`). Rules:
   - Update every reference to a renamed file, in all files.
   - Use `GLOSSARY.md` terms where defined.
   - Preserve meaning, structure, headings hierarchy, and code verbatim. Don't
     add or drop instructions.
   - Language-specific instructions (e.g. "write in German") become an English
     instruction with the same effect — ask the user whether the skill's
     *output* language should stay as it was.
   - Keep `description` ≤ 1024 chars and keep its trigger phrases ("Use when
     …").

4. **Short review.** Check and report findings as a compact list (no fixes yet):
   - Frontmatter valid; `name` matches directory.
   - `description` says what it does *and* when to use it.
   - All referenced files exist; no dead links; no leftover non-English text.
   - Instructions are unambiguous and not contradictory; no obvious bloat.
   - Security: scripts or instructions that touch the network, credentials, or delete data.

5. **Confirm with the user.** Show: target path, file list (old → new names), translation notes, review findings with proposed fixes. Ask whether to apply the fixes and whether everything is in place. Do not write anything to the repo before the user confirms. Apply only the fixes the user accepted.

6. **Write the files** to `.agents/skills/<name>/`.

7. **Update `README.md`.** Add a row to the "Available skills" table, sorted alphabetically: ``| [`<name>`](.agents/skills/<name>/SKILL.md) | <one- or two-sentence summary> |``. Append ` *(<Language>)*` if the skill's output language is not English.

8. **Update `CHANGELOG.md`.** Add `- \`<name>\` skill: <short summary>` under `## [Unreleased]` → `### Added`. Create the file with the Keep a Changelog header if missing.

9. **Commit.** Show `git status`, then stage only the new skill directory, `README.md`, and `CHANGELOG.md`, and commit:
   ```
   feat(<name>): import <name> skill
   ```
   Don't push. If git fails (e.g. sandbox), report the error and the exact command for the user to run.
