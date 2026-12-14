# Changelog

## Unreleased

- `assess-user-impact`: keeps a speed, cost or scale change invisible to users, or better for them. It lists every effect on what they see, do, wait for or pay, prefers the design that keeps what they see the same, proves it with old-versus-new comparisons, and brings each remaining trade-off to the person who decides before it is built. `implement-change` and `review-code` now point to it.
- `structure-code`: engineering structure for any stack, with module boundaries and import direction, limits on file and folder size, domain folders, one source of truth for permissions, config, errors, limits, flags, logging and text, explicit shared context, validated edges and removing replaced code. `references/backend.md` covers services and APIs, and `references/frontend.md` covers user interfaces.
- `implement-change`, `refactor-safely` and `review-code` now point to it.

## 0.1.0

First public release.

- 14 language-neutral engineering skills
- `AGENTS.md` task router and 10 rules that always apply
- Test templates for JavaScript, Python and Go, with 30 mutation checks
- Installer for a single project or a whole machine, with `--check`
- Support for Claude Code, Codex and Gemini CLI
