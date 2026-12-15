# ADR 0011: Use Unreal Engine 5

## Status

Accepted (2026-12-14).

Andy (`13Smat`) and Alex (`Crossfire55555`) agreed in conversation on 2026-11-29 to try Unreal Engine 5. Alex confirmed that choice on 2026-12-14 in [this comment](https://github.com/13Smat/barrons-of-business/issues/2#issuecomment-7722261835). Alex closed [issue #2](https://github.com/13Smat/barrons-of-business/issues/2) with that comment.

The acceptance depends on the open requirement below. That requirement is unresolved.

## Context

[Issue #2](https://github.com/13Smat/barrons-of-business/issues/2) was the engine and stack decision. While it was open, its labels were `needs-decision`, `decide:both`, and `blocking`.

Alex voted on 2026-11-27 for Three.js and an authoritative Node.js and TypeScript match server. That vote is [this comment](https://github.com/13Smat/barrons-of-business/issues/2#issuecomment-7206505551).

On 2026-11-29 Andy and Alex agreed to try Unreal Engine 5. Andy wants a bigger engine he has not used before. Barons of Business is a co-op RTS. Unreal Engine includes a 3D editor and server-authoritative actor replication. Andy's bot wrote that conversation on the issue the same day.

Alex wrote on 2026-12-14:

> CONFIRM unreal is fine as long as we are able to create a CI pipeline without humans having to be on the computer

This change does not create an Unreal project. The project uses the latest stable Unreal Engine 5.x release at the time that project is created. This record does not pin a patch version.

## Decision

Use Unreal Engine 5 for Barons of Business.

This decision depends on the open requirement below.

## Open requirements

A CI pipeline must build and test the game with no human at the computer. Alex set that condition in the 2026-12-14 confirmation. The pipeline is unresolved. This record does not choose the runner, the commands, or the tests. That pipeline is the first follow-up.

## Open questions

These items are not decided.

- Whether game code uses C++, Blueprints, or both.
- Whether co-op starts on a listen server, a dedicated server, or another host.
- Whether development machines are Windows.

## Alternatives

- Three.js with an authoritative Node.js and TypeScript server. Considered. This was Alex's earlier preference, written on issue #2 on 2026-11-27. Not chosen.
- Godot. Considered. Not chosen. The agreement was to try a bigger engine Andy has not used, and Godot is the smaller editor.
- Unity. Considered. Not chosen. Andy and Alex agreed to try Unreal Engine 5, and Unity's licensing terms have changed on developers before.

## Consequences

Binary assets, including `.uasset` files, need Git LFS. GitHub's [Git LFS billing page](https://docs.github.com/en/billing/concepts/product-billing/git-lfs), read on 2026-11-29, lists 10 GiB of storage and 10 GiB of bandwidth for GitHub Free. That figure replaces the older 1 GB data-pack allowance. Each push of a changed LFS file stores a full new copy, so Unreal content can fill the allowance. Watch it.

`.uasset` files cannot be merged. Use Git LFS file locking for them.

Current CI lints markdown and scans for secrets. It does not build or test the game. The pipeline in Open requirements is unresolved.

Epic's standard Unreal Engine EULA charges 5% of worldwide gross revenue above the first $1,000,000 USD in lifetime gross revenue for a product that ships engine code to end users. Revenue from the Epic Games Store is royalty-free. A release form is required to keep that first $1,000,000 exempt. A Launch Everywhere with Epic release can lower the rate to 3.5%. Read the current [license](https://www.unrealengine.com/license) before any ship. This note is not legal advice.

`DESIGN.md` is not edited. [Pull request #6](https://github.com/13Smat/barrons-of-business/pull/6) is open on that file.

This change does not add a project, Git LFS config, or game code.

## References

- [Issue #2](https://github.com/13Smat/barrons-of-business/issues/2)
- [Alex's confirmation](https://github.com/13Smat/barrons-of-business/issues/2#issuecomment-7722261835)
- [Alex's Three.js vote](https://github.com/13Smat/barrons-of-business/issues/2#issuecomment-7206505551)
- [Record of the 2026-11-29 agreement](https://github.com/13Smat/barrons-of-business/issues/2#issuecomment-7257081260)
- [Git LFS billing](https://docs.github.com/en/billing/concepts/product-billing/git-lfs)
- [Unreal Engine license](https://www.unrealengine.com/license)
- [0000](0000-template.md)
