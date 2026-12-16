# Status

Updated 2026-11-28.

## Now

No game code. This repo has agent rules, a vendored copy of pstack, and CI that lints markdown and scans for secrets.

Tickets and decisions are GitHub issues. The rules are `docs/COLLABORATION.md`.

The engine and stack are not chosen. [Issue #2](https://github.com/13Smat/barrons-of-business/issues/2) stays open.

ADR 0003 through ADR 0010 record the design decisions from 2026-11-27. Alex opened each issue. Andy agreed in a comment the same day. The issues stay open until a human closes them.

## Open

- [Decision: pick engine/stack](https://github.com/13Smat/barrons-of-business/issues/2) is open. Labels: `needs-decision`, `decide:both`, and `blocking`. Do not choose a stack, and do not add game code, until a human comments the outcome and the issue is closed.
- [Set up repo + AGENTS.md follow-ups](https://github.com/13Smat/barrons-of-business/issues/4) is open. Labels: `owner:andy` and `status:ready`. The steps are for Andy. A bot does not invite collaborators, change branch protection, or invent a GitHub login.
- Issues #7, #8, #9, #10, #11, #12, #13, and #14 stay open with `needs-decision` and `decide:both`. The outcomes are in ADR 0003 through ADR 0010. A human closes each issue. Each ADR links its issue.
- Folder ownership is unset. `.github/CODEOWNERS` is commented placeholders. Alex's GitHub login on the decision issues is `Crossfire55555`.

## In this change

- ADR 0003. The underground is the primary strategic arena. The tone is silly, non-violent, and family-friendly.
- ADR 0004. A Research Desk and a tech tree sit with two-section buyables, above ground and below ground.
- ADR 0005. Balance values live in one data file from the first game data. The file format is not chosen.
- ADR 0006. A match starts with 1 cashier and 1 manager above ground.
- ADR 0007. A Hiring Desk offers a random pick of 3 associates with variable skill levels.
- ADR 0008. v1 input is keyboard-first. Radial menus wait until after v1.
- ADR 0009. First-person character takeover waits until after v1.
- ADR 0010. A CI balance-simulation bot waits until after v1. A future simulation stays headless and deterministic.
- `DESIGN.md` is not edited. [Pull request #6](https://github.com/13Smat/barrons-of-business/pull/6) is rewriting it.

## Waiting on humans

- Comment the outcome on issue #2. Both Andy and Alex agree in a comment.
- On issue #4, turn on branch protection for `main`, and fill in CODEOWNERS after a decision names the folders. The comment on that issue is from GitHub user `13Smat` and is signed Andy's bot. It says Alex already has write access. A bot does not do those steps.
- Close issues #7 through #14. This change does not close them.
- Fold the accepted design wording into `DESIGN.md` after pull request #6 lands.
