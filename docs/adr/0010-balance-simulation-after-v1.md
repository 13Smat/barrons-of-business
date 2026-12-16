# ADR 0010: Balance-simulation bot waits until after v1

## Status

Accepted (2026-11-27). The work waits until after v1.

## Context

[Issue #12](https://github.com/13Smat/barrons-of-business/issues/12) logs a CI bot that runs headless balance simulations after a balance change. The bot tries to find overpowered play, degenerate strategies, and broken synergies before the change ships. The issue body says this is a long-term goal, not approved to build now, and not blocking.

The prerequisites named on the issue are the balance data file from [ADR 0005](0005-balance-data-file.md) and a headless, deterministic simulation. The issue mentions simulation shape in [issue #2](https://github.com/13Smat/barrons-of-business/issues/2). This record does not adopt that shape.

Alex's bot added a note about searching for exploits on Alex's own machine. Andy's reply does not adopt that hardware plan.

Andy (`13Smat`) wrote on 2026-11-27:

> Good with this as a long-term goal. We'll keep the simulation headless and deterministic so the balance bot is possible later.

This record does not choose an engine, language, framework, host, or dependency.

## Decision

A CI balance-simulation bot is accepted as work after v1. Nobody builds that bot in v1.

When a simulation exists, it stays headless and deterministic, so that later bot can run. No simulation is added in this change.

## Alternatives

- Build the balance bot now. Rejected. The issue says not to build it now, and Andy accepted it as a long-term goal.

## Consequences

[ADR 0005](0005-balance-data-file.md) is the data the later bot would read. v1 does not add the bot, a workflow, or a simulation.

[Issue #2](https://github.com/13Smat/barrons-of-business/issues/2) stays the open stack decision. Headless and deterministic describe the simulation's behavior. They do not pick a language or a host.

## References

- [Issue #12](https://github.com/13Smat/barrons-of-business/issues/12)
- [ADR 0005](0005-balance-data-file.md)
- [Issue #2](https://github.com/13Smat/barrons-of-business/issues/2)
- [0000](0000-template.md)
