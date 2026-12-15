# Status

Updated 2026-11-28.

## Now

No game code. This repo has agent rules, a vendored copy of pstack, and CI that lints markdown and scans for secrets.

Tickets and decisions are GitHub issues. The rules are `docs/COLLABORATION.md`.

The engine and stack are not chosen.

Alex's GitHub login is `Crossfire55555`. He already has write access.

## Open

- [Decision: pick engine/stack](https://github.com/13Smat/barrons-of-business/issues/2) is open. Labels: `needs-decision`, `decide:both`, and `blocking`. Do not choose a stack, and do not add game code, until a human comments the outcome and the issue is closed.
- [Set up repo + AGENTS.md follow-ups](https://github.com/13Smat/barrons-of-business/issues/4) is open. Labels: `owner:andy` and `status:ready`. The steps are for Andy. A bot does not invite collaborators, change branch protection, or invent a GitHub login.
- Folder ownership is unset. `.github/CODEOWNERS` is a catch-all for `@13Smat` and `@Crossfire55555` until a later decision splits folders.

## In this change

- `.github/CODEOWNERS` names `@13Smat` and `@Crossfire55555` on every path.
- Alex (GitHub @Crossfire55555) is named in `docs/COLLABORATION.md` and `AGENTS.md`.

## Waiting on humans

- Comment the outcome on issue #2. Both Andy and Alex (GitHub @Crossfire55555) agree in a comment.
- On issue #4, branch protection on `main` is still waiting on Andy to enable.
