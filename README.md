# post-change-verification

A Claude Code Agent Skill that closes the gap between "I fixed the file" and "the system actually reflects the fix" — the single most common way an AI coding agent reports false success.

## Why this exists

I asked my AI assistant to restructure a memory system's folder layout. It updated the files correctly, verified the files it touched were correct, and reported the work done. A local dashboard that reads the same memory system to render a live status graph kept showing stale, incomplete data anyway — not because the fix was wrong, but because the dashboard was a *long-running process* that had already loaded the old code into memory. A source-level fix doesn't reach a process that's already running. Nothing threw an error. The dashboard just quietly kept being wrong until someone actually looked at the numbers and noticed they hadn't moved.

That's a specific, nameable failure mode: **verifying the target of a change instead of verifying the whole system's reaction to it.** It's easy for an AI agent (or a person, moving fast) to do, because "I edited the file, I re-read the file, it looks right" *feels* complete. It isn't.

## What it does

Turns "verify this is done" into a concrete process:

1. **Map the blast radius** — before declaring a structural change done, explicitly ask what else reads or depends on the same data, using a maintained "dependents map" so this isn't re-derived from scratch every time.
2. **Distinguish source-correct from live-correct** — a fixed file and a running process that has picked up that fix are different claims. Long-running services need an actual restart-and-reobserve step, not just a source read.
3. **Verify by execution, not by inspection** — run the function, hit the endpoint, take the screenshot. Reading code and concluding "this looks like it would work" doesn't count.
4. **Distrust prior fixes to known-recurring bugs** — if something has silently reverted once, one clean check now doesn't prove it's stable; say so explicitly rather than reporting false confidence.

## Who this is for

- **Builders:** a reusable, battle-tested checklist for exactly the class of bug that makes "the AI said it was done" unreliable — useful whether you're building agent tooling yourself or evaluating someone else's.
- **Teams adopting AI coding agents:** this is the kind of process discipline that turns "trust but hope" into "trust because it was actually checked" — a concrete, exportable answer to "how do you know the agent's work is really done."

## Install

Drop `SKILL.md` into `.claude/skills/post-change-verification/` in your project. Claude Code picks up project-level skills automatically at session start.

## Automated checks

GitHub Actions runs `.github/workflows/lint-skill.yml` on every push and pull request. It validates that `SKILL.md`:
- has parseable YAML frontmatter
- includes required top-level keys (`name`, `description`, `license`, `metadata`)
- limits `metadata` keys to `author` and `version`
- keeps `name` aligned with the `SKILL.md` directory-name rule

## License

MIT — see [LICENSE](LICENSE).
