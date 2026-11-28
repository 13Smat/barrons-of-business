# ADR 0006: A match starts with one cashier and one manager

## Status

Accepted (2026-11-27)

## Context

[Issue #13](https://github.com/13Smat/barrons-of-business/issues/13) asks which above-ground staff a player has at the start of a match. Alex (`Crossfire55555`) opened it and recommended option 1. The cashier handles selling throughput at payment terminals. The manager oversees above-ground store operations. The issue calls this a starting condition, not an upgrade.

Andy (`13Smat`) wrote on 2026-11-27:

> Agree with Option 1: every player starts with 1 cashier and 1 manager above ground.

This record does not choose an engine, language, framework, host, or dependency.

## Decision

Every player starts each match with 1 cashier and 1 manager above ground. Those two units are the baseline. They are not an upgrade.

The cashier handles selling throughput at payment terminals. The manager oversees above-ground store operations.

Starting counts and unit stats live in the balance data file from [ADR 0005](0005-balance-data-file.md) once that file exists.

## Alternatives

- Differentiate the starting staff by retailer archetype. The issue names General, Grocery, Home Improvement, and Bank. Rejected. Alex recommended option 1, and Andy agreed with that option on 2026-11-27.

## Consequences

Match start is the same roster for every player. Hiring beyond that roster is [ADR 0007](0007-hiring-desk.md).

`DESIGN.md` stays as it is in this change. [Pull request #6](https://github.com/13Smat/barrons-of-business/pull/6) is already rewriting that file. The issue asked for a `Game Start` section there. That edit waits.

[Issue #2](https://github.com/13Smat/barrons-of-business/issues/2) stays open. This record does not choose a stack.

## References

- [Issue #13](https://github.com/13Smat/barrons-of-business/issues/13)
- [ADR 0005](0005-balance-data-file.md)
- [ADR 0007](0007-hiring-desk.md)
- [0000](0000-template.md)
