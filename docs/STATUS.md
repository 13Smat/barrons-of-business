# Status

Updated 2026-11-28.

## Now

No game code. This repo has agent rules, a vendored copy of pstack, and CI that lints markdown and scans for secrets.

Tickets and decisions are GitHub issues. The rules are `docs/COLLABORATION.md`.

The engine and stack are not chosen. [Issue #2](https://github.com/13Smat/barrons-of-business/issues/2) stays open.

ADR 0003 through ADR 0010 record the design decisions from 2026-11-27. Alex opened each issue. Andy agreed in a comment the same day. The issues stay open until a human closes them.

Alex's GitHub login is `Crossfire55555`. He already has write access.

## Open

- [Decision: pick engine/stack](https://github.com/13Smat/barrons-of-business/issues/2) is open. Labels: `needs-decision`, `decide:both`, and `blocking`. Do not choose a stack, and do not add game code, until a human comments the outcome and the issue is closed.
- [Set up repo + AGENTS.md follow-ups](https://github.com/13Smat/barrons-of-business/issues/4) is open. Labels: `owner:andy` and `status:ready`. The steps are for Andy. A bot does not invite collaborators, change branch protection, or invent a GitHub login.
- Issues #7, #8, #9, #10, #11, #12, #13, and #14 stay open with `needs-decision` and `decide:both`. The outcomes are in ADR 0003 through ADR 0010. A human closes each issue. Each ADR links its issue.
- Folder ownership is unset. `.github/CODEOWNERS` is a catch-all for `@13Smat` and `@Crossfire55555` until a later decision splits folders.

## In this change

- `.github/CODEOWNERS` names `@13Smat` and `@Crossfire55555` on every path.
- Alex (GitHub @Crossfire55555) is named in `docs/COLLABORATION.md` and `AGENTS.md`.

## Waiting on humans

- Comment the outcome on issue #2. Both Andy and Alex (GitHub @Crossfire55555) agree in a comment.
- On issue #4, branch protection on `main` is still waiting on Andy to enable.
- Close issues #7 through #14. This change does not close them.
- Fold the accepted design wording into `DESIGN.md` after pull request #6 lands.
