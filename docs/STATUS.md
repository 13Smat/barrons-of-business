# Status

Updated 2026-11-29.

## Now

No game code. This repo has agent rules, a vendored copy of pstack, and CI that lints markdown and scans for secrets.

Tickets and decisions are GitHub issues. The rules are `docs/COLLABORATION.md`.

The engine is Unreal Engine 5, recorded in ADR 0011. That acceptance is pending Alex's written confirmation on [issue #2](https://github.com/13Smat/barrons-of-business/issues/2). No Unreal project exists yet.

[Pull request #16](https://github.com/13Smat/barrons-of-business/pull/16) is open and uses ADR 0003 through ADR 0010. ADR 0011 is numbered after those files. Those design records are not on `main` yet.

## Open

- [Decision: pick engine/stack](https://github.com/13Smat/barrons-of-business/issues/2) stays open. The labels are still `needs-decision`, `decide:both`, and `blocking`. Andy and Alex agreed in conversation on 2026-11-29 to try Unreal Engine 5. Alex's written vote on the issue is still Three.js and an authoritative Node server. Alex (`Crossfire55555`) still needs to confirm Unreal in a comment. A human closes the issue. Do not add game code until that confirmation is on the issue.
- [Set up repo + AGENTS.md follow-ups](https://github.com/13Smat/barrons-of-business/issues/4) is open. The labels are `owner:andy` and `status:ready`. The remaining steps are for Andy. A bot does not invite collaborators, change branch protection, or invent a GitHub login.
- Folder ownership is unset. `.github/CODEOWNERS` is commented placeholders. Alex's GitHub login on issue #2 is `Crossfire55555`.

## In this change

- ADR 0011 records Unreal Engine 5. The project uses the latest stable 5.x release when that project is created.
- The next step is an Unreal project setup ticket. This change does not open that ticket.
- `DESIGN.md` is not edited. [Pull request #6](https://github.com/13Smat/barrons-of-business/pull/6) is open on it.

## Waiting on humans

- Alex confirms Unreal Engine 5 in a comment on issue #2. A human then closes the issue.
- After that confirmation, open the Unreal project setup ticket.
- On issue #4, the issue body already checks the collaborator step. Branch protection for `main` and CODEOWNERS remain. A bot does not do those steps.
