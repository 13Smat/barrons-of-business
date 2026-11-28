# ADR 0009: First-person takeover waits until after v1

## Status

Accepted (2026-11-27). The work waits until after v1.

## Context

[Issue #9](https://github.com/13Smat/barrons-of-business/issues/9) asks about a first-person view where the player takes over a character and acts directly. The issue body says the idea is not approved and not blocking. Alex (`Crossfire55555`) opened it and recommended option 1, which defers the view until after v1. The issue says a v1 prototype is likely too much scope beside the keyboard-first UI from [ADR 0008](0008-radial-menus-after-v1.md) and the two cameras from [ADR 0003](0003-underground-primary-arena.md).

Alex's bot also posted four scaffolding notes on the issue. Andy's agreement comment names option 1 and does not repeat those notes. The notes are still on the issue for whoever builds a client later.

- Route player intent through one action dispatch, including later radial menus and later direct character actions.
- Keep camera logic replaceable. The v1 camera is the strategic view and the underground view.
- Keep simulation state separate from view bindings.
- Do not tie HUD layout to one top-down projection.

Andy (`13Smat`) wrote on 2026-11-27:

> Good with this as logged: defer first-person takeover to a post-v1 iteration (Option 1).

This record does not choose an engine, language, framework, host, or dependency. The notes above name no engine.

## Decision

First-person character takeover waits until after v1. v1 does not include that view, and it does not include a prototype of it.

## Alternatives

- Include a lightweight first-person prototype in v1. Rejected. Andy accepted option 1 on 2026-11-27.
- Skip a first-person view and keep only the top-down and underground views. Rejected. The view stays a post-v1 consideration. It is not cancelled.

## Consequences

v1 cameras are the strategic view and the underground view from [ADR 0003](0003-underground-primary-arena.md). No first-person code is part of this decision.

The four notes stay guidance on [issue #9](https://github.com/13Smat/barrons-of-business/issues/9). They are not a v1 build list.

[Issue #2](https://github.com/13Smat/barrons-of-business/issues/2) stays open. This record does not choose a stack.

## References

- [Issue #9](https://github.com/13Smat/barrons-of-business/issues/9)
- [ADR 0003](0003-underground-primary-arena.md)
- [ADR 0008](0008-radial-menus-after-v1.md)
- [0000](0000-template.md)
