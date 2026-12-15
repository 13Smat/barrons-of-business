# ADR 0004: Research Desk and two-section buyables

## Status

Accepted (2026-11-27)

## Context

[Issue #10](https://github.com/13Smat/barrons-of-business/issues/10) proposes a Research Desk next to a two-section catalog of things players buy. Alex (`Crossfire55555`) opened it and recommended option 1. The tone stays family-friendly, consistent with [ADR 0003](0003-underground-primary-arena.md).

Before Andy replied, Alex's bot added an upgrade rule on the same issue. Upgrades follow a clear line and then branch. They do not sit on one linear track. The example is a shovel that becomes either a jackhammer, for faster precision digging, or a front-end loader, for higher volume. The same shape applies to above-ground store upgrades and below-ground mining upgrades. A branch can unlock through research over time.

Andy (`13Smat`) wrote on 2026-11-27:

> Agree with Option 1: Research Desk and tech tree alongside the two-section buyables, above ground and below ground.

This record does not choose an engine, language, framework, host, or dependency.

## Decision

Players get a Research Desk. They spend resource points in a research tree to unlock technologies over time.

Buyables stay in two sections.

- Above ground covers store and selling upgrades. The issue names displays, checkout throughput, playful marketing, and store expansion.
- Below ground covers mining and manufacturing upgrades. The issue names drills, conveyors, refining, storage, basic automation, and playful recon and defense. That defense stays inside the non-violent tone from [ADR 0003](0003-underground-primary-arena.md).

Upgrades keep a clear line, then branch. Players choose among branches such as speed, capacity, or range. Specialized branches can unlock through the research tree. That rule covers both sections.

## Alternatives

- Ship direct building purchases in v1, and add the Research Desk in a later milestone. Rejected. Alex recommended option 1, and Andy agreed with that option on 2026-11-27.

## Consequences

The first game data needs a research tree and two buyable sections, with branching upgrades in both. Balance numbers for those entries live in the data file from [ADR 0005](0005-balance-data-file.md).

`DESIGN.md` stays as it is in this change. [Pull request #6](https://github.com/13Smat/barrons-of-business/pull/6) is already rewriting that file.

[Issue #2](https://github.com/13Smat/barrons-of-business/issues/2) stays open. This record does not choose a stack.

## References

- [Issue #10](https://github.com/13Smat/barrons-of-business/issues/10)
- [ADR 0003](0003-underground-primary-arena.md)
- [ADR 0005](0005-balance-data-file.md)
- [0000](0000-template.md)
