# ADR 0008: Radial menus wait until after v1

## Status

Accepted (2026-11-27). The work waits until after v1.

## Context

[Issue #7](https://github.com/13Smat/barrons-of-business/issues/7) logs radial menus as a reach goal. The issue body says the idea is not approved and not blocking until both humans weigh in. Alex (`Crossfire55555`) opened it and recommended option 1, so v1 stays keyboard-first.

Alex wants players to reach units and upgrades in a couple of keypresses. A radial menu would be a ring of options, suited to grouping upgrades by building. The issue treats that ring as a complement to the keyboard, not as the v1 interface.

Andy (`13Smat`) wrote on 2026-11-27:

> Good with this as logged: keyboard-first for v1, with radial menus as a post-v1 reach goal (Option 1).

This record does not choose an engine, language, framework, host, or dependency.

## Decision

v1 input is keyboard-first. Players reach units and upgrades with keypresses.

Radial menus are accepted as a reach goal after v1. v1 does not include them.

## Alternatives

- Ship keyboard-first controls and radial menus together in v1. Rejected. The issue says that adds input complexity early, and Andy accepted option 1.
- Drop radial menus and keep only hotkeys and a classic command card. Rejected. Andy kept radial menus as a post-v1 reach goal.

## Consequences

v1 UI work uses the keyboard. A radial menu is a later project. [Issue #9](https://github.com/13Smat/barrons-of-business/issues/9) names radial menus only as a possible later input, and [ADR 0009](0009-first-person-after-v1.md) does not build that input now.

[Issue #2](https://github.com/13Smat/barrons-of-business/issues/2) stays open. This record does not choose a stack.

## References

- [Issue #7](https://github.com/13Smat/barrons-of-business/issues/7)
- [ADR 0009](0009-first-person-after-v1.md)
- [0000](0000-template.md)
