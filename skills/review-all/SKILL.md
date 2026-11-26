---
name: review-all
description: Run the architecture, security and code quality reviews on one target and report them side by side.
argument-hint: "Fixed point (branch, tag, commit) or a path. Defaults to the merge-base with main."
disable-model-invocation: true
---

Three reviews of one target, run as **parallel sub-agents** so none pollutes the others, then presented side by side. Report only, never fix.

## Process

### 1. Pin the target

Same rule as each single review. A git ref means `git diff <ref>...HEAD` (three-dot) plus `git log <ref>..HEAD --oneline`; a path means that path as it is now; nothing means `main`, else `master`, else ask the user. Check once, here, that the ref resolves (`git rev-parse <ref>`) and the diff or path is non-empty. A bad target should fail here, not inside three sub-agents.

### 2. Collect the repo's own rules

List every file that documents how this repo is built, secured and written: `CLAUDE.md`, `AGENTS.md`, `CONTEXT.md` or `GLOSSARY.md`, `ARCHITECTURE.md`, `SECURITY.md`, `CODING_STANDARDS.md`, `CONTRIBUTING.md`, anything under `docs/adr/`. A documented repo decision overrides every lens.

### 3. Spawn three sub-agents

Issue all three calls together, in the foreground. Each prompt should include:

- The diff command and commit list, or the path.
- The list of rule files from step 2.
- The path of its skill file. Architecture and code quality: `architecture-review/SKILL.md` and `code-quality-review/SKILL.md`, in the folder beside this one. Security: the user-level `security-audit` skill (`~/.claude/skills/security-audit/SKILL.md`). If that file does not exist, use `security-review/SKILL.md` beside this one and the architecture/code-quality brief.
- The brief for architecture and code quality: "Read that skill file. Skip its Process section; the target is already pinned. Apply its Lens to the target, follow the brief in its step 3, and write the report in its Report format. Under 400 words."
- The brief for security (`security-audit`): "Read that skill file and use it in **guidance mode**: a focused review of this target only. Do not run the six-phase workflow, create an output directory, write any file, or execute target code. Apply its Core principles and the attack classes in `ATTACK-CLASSES.md` beside it to the target. Follow each changed path to its last trusted decision point, including code outside the diff that the change calls or bypasses (for example a list screen's permission filter that a new endpoint should match). Report in this format, sorted by severity, then by file:
  - `confirmed` findings with severity `critical`, `high`, `medium`, `low` or `informational`, using the skill's severity anchors. Each one: `file:line`; the lower-trust principal and what they send or do; the control that should stop them; the concrete result (who or what is affected); the smallest source fix; then the quoted evidence.
  - `needs validation`: a source-grounded hypothesis blocked by one missing fact, with no severity. Name that fact and a safe way to check it.
  - Bugs that were already there and that the change makes easier to reach, marked `pre-existing`.
  - End with a verdict: **ship**, **fix first**, or **rethink**.
  Report only what the code shows: a missing best practice with no reachable boundary violation is not a finding. Under 400 words."

### 4. Present

Three sections, `## Architecture`, `## Security` and `## Code quality`, each report verbatim or lightly cleaned and in its own severity order. Do **not** merge or rerank across sections: a security blocker and an architecture blocker measure different things.

End with one line per section: findings per severity, that section's worst issue, and that section's verdict. There is no single verdict across the three.
