# ADR 0005: Balance values live in one data file

## Status

Accepted (2026-11-27)

## Context

[Issue #11](https://github.com/13Smat/barrons-of-business/issues/11) asks where balance numbers live. Alex (`Crossfire55555`) opened it and recommended option 1. The properties named in the issue are damage, speed, cost, capacity, and throughput, for items, units, buildings, and upgrades. The issue lists JSON, YAML, and TOML as examples of a data file. It does not pick one.

Andy (`13Smat`) wrote on 2026-11-27:

> Agree with Option 1: every balance-affecting value lives in a dedicated data file from day one.

This record does not choose an engine, language, framework, host, or dependency. It does not add the file. No game data exists yet.

## Decision

Every value that affects balance lives in one dedicated data file, starting with the first game data. Tuning balance means editing that file. It does not mean editing simulation code or rendering code.

The file format stays open until [issue #2](https://github.com/13Smat/barrons-of-business/issues/2) chooses a stack.

## Alternatives

- Start with constants in code and extract a data file later. Rejected. The issue says that path scatters numbers and makes tuning harder. Andy agreed with option 1 on 2026-11-27.

## Consequences

[ADR 0006](0006-starting-staff.md) and [ADR 0007](0007-hiring-desk.md) put their counts, stats, and costs in this file once it exists. [ADR 0010](0010-balance-simulation-after-v1.md) can read the same file later.

No data file is added in this change. The format is not chosen.

## References

- [Issue #11](https://github.com/13Smat/barrons-of-business/issues/11)
- [Issue #2](https://github.com/13Smat/barrons-of-business/issues/2)
- [0000](0000-template.md)
