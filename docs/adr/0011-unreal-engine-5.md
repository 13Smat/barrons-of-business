# ADR 0011: Use Unreal Engine 5

## Status

Accepted (2026-11-29). Pending Alex's written confirmation on [issue #2](https://github.com/13Smat/barrons-of-business/issues/2).

Andy (`13Smat`) and Alex (`Crossfire55555`) agreed in conversation on 2026-11-29 to try Unreal Engine 5. Andy's bot wrote that outcome on the issue the same day. Alex has not confirmed it in a comment. The issue stays open until Alex confirms and a human closes it. This record does not close the issue.

[Pull request #16](https://github.com/13Smat/barrons-of-business/pull/16) is open on `andy/record-agreed-decisions` and uses ADR 0003 through ADR 0010. This record is ADR 0011 so those numbers do not collide. Those files are not on this branch.

## Context

[Issue #2](https://github.com/13Smat/barrons-of-business/issues/2) is the engine and stack decision. Its labels are `needs-decision`, `decide:both`, and `blocking`.

Alex voted on 2026-11-27 for Three.js and an authoritative Node.js and TypeScript match server. That vote is [this comment](https://github.com/13Smat/barrons-of-business/issues/2#issuecomment-7206505551).

On 2026-11-29 Andy and Alex agreed to try Unreal Engine 5 instead. Andy wants a bigger engine he has not used before. Barons of Business is a co-op RTS. Unreal Engine includes a 3D editor and server-authoritative actor replication.

This change does not create an Unreal project. The project uses the latest stable Unreal Engine 5.x release at the time that project is created. This record does not pin a patch version.

## Decision

Use Unreal Engine 5 for Barons of Business.

Game code uses C++ and Blueprints.

Co-op starts on a listen server. A listen server is one player's process. That process runs the authoritative simulation and that player's client. A dedicated server can follow later if the game needs one.

Development machines are Windows.

## Alternatives

- Three.js with an authoritative Node.js and TypeScript server. This was Alex's written vote on issue #2. Superseded on 2026-11-29, when Andy and Alex agreed to try Unreal Engine 5.
- Godot. Rejected because the agreement was to try a bigger engine Andy has not used, and Godot is the smaller editor.
- Unity. Rejected because Andy and Alex agreed to try Unreal Engine 5, and Unity's licensing terms have changed on developers before.

## Consequences

Binary assets, including `.uasset` files, need Git LFS. GitHub's [Git LFS billing page](https://docs.github.com/en/billing/concepts/product-billing/git-lfs), read on 2026-11-29, lists 10 GiB of storage and 10 GiB of bandwidth for GitHub Free. That figure replaces the older 1 GB data-pack allowance. Each push of a changed LFS file stores a full new copy, so Unreal content can fill the allowance. Watch it.

`.uasset` files cannot be merged. Use Git LFS file locking for them.

GitHub-hosted runners cannot build this game cheaply. An Unreal build needs a Windows machine with the engine installed. CI stays the markdown lint and the secret scan until a later `Decision: ...` issue approves a game build. This change does not open that issue.

Epic's standard Unreal Engine EULA charges 5% of worldwide gross revenue above the first $1,000,000 USD in lifetime gross revenue for a product that ships engine code to end users. Revenue from the Epic Games Store is royalty-free. A release form is required to keep that first $1,000,000 exempt. A Launch Everywhere with Epic release can lower the rate to 3.5%. Read the current [license](https://www.unrealengine.com/license) before any ship. This note is not legal advice.

`DESIGN.md` is not edited. [Pull request #6](https://github.com/13Smat/barrons-of-business/pull/6) is open on that file.

The next step is an Unreal project setup ticket. This change does not open that ticket, and it does not add a project, Git LFS config, or game code.

## References

- [Issue #2](https://github.com/13Smat/barrons-of-business/issues/2)
- [Alex's Three.js vote](https://github.com/13Smat/barrons-of-business/issues/2#issuecomment-7206505551)
- [Record of the 2026-11-29 agreement](https://github.com/13Smat/barrons-of-business/issues/2#issuecomment-7257081260)
- [Pull request #16](https://github.com/13Smat/barrons-of-business/pull/16)
- [Git LFS billing](https://docs.github.com/en/billing/concepts/product-billing/git-lfs)
- [Unreal Engine license](https://www.unrealengine.com/license)
- [0000](0000-template.md)
