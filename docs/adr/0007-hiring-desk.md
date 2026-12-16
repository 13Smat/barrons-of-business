# ADR 0007: Hiring Desk offers three associates

## Status

Accepted (2026-11-27)

## Context

[Issue #14](https://github.com/13Smat/barrons-of-business/issues/14) proposes a Hiring Desk above ground. Alex (`Crossfire55555`) opened it and recommended option 1. The desk expands the starting roster from [ADR 0006](0006-starting-staff.md). It sits alongside the Research Desk from [ADR 0004](0004-research-desk-and-buyables.md).

Andy (`13Smat`) wrote on 2026-11-27:

> Agree with Option 1: Hiring Desk with a random pick of three associates who have variable skill levels.

This record does not choose an engine, language, framework, host, or dependency.

## Decision

Players hire at a Hiring Desk above ground. The desk offers a random pick of 3 associates. Each associate has a variable skill level. That skill level affects store performance.

Associate pool weights, skill ranges, and hiring costs live in the balance data file from [ADR 0005](0005-balance-data-file.md) once that file exists.

## Alternatives

- Use fixed-stat staff in v1, and add a random pool with variable skill levels later. Rejected. Alex recommended option 1, and Andy agreed with that option on 2026-11-27.

## Consequences

The first game data needs a hiring pool with weights, skill ranges, and costs in the balance file. The starting cashier and manager from [ADR 0006](0006-starting-staff.md) are still present before any hire.

`DESIGN.md` stays as it is in this change. [Pull request #6](https://github.com/13Smat/barrons-of-business/pull/6) is already rewriting that file.

[Issue #2](https://github.com/13Smat/barrons-of-business/issues/2) stays open. This record does not choose a stack.

## References

- [Issue #14](https://github.com/13Smat/barrons-of-business/issues/14)
- [ADR 0005](0005-balance-data-file.md)
- [ADR 0006](0006-starting-staff.md)
- [0000](0000-template.md)
