# ADR 0003: Underground is the primary strategic arena

## Status

Accepted (2026-11-27)

## Context

[Issue #8](https://github.com/13Smat/barrons-of-business/issues/8) asks where the main competition sits. Alex (`Crossfire55555`) opened it and recommended option 1. That option makes the underground the primary arena for fast competitive play, resource competition, and factory automation. The tone in the issue is silly, playful, non-violent, and family-friendly, so Alex's five-year-old can play.

The premise in the issue is that the outside world is unsafe and supply lines fail. A store employee digs from inside the store into tunnels, mines resources, and builds a factory.

Before Andy replied, Alex's bot added a tone note on the same issue. Above ground, stores keep a polished public face while they compete. Underground, resource competition stays out of that public view. The note places that contrast next to the non-violent, family-friendly tone.

Andy (`13Smat`) wrote on 2026-11-27:

> Agree with Option 1. Underground is the primary strategic arena, and the tone stays silly, non-violent, and family-friendly.

This record does not choose an engine, language, framework, host, or dependency.

## Decision

The underground is the primary strategic arena. Most fast competitive play happens there. Players compete for resources and automate work to build more factories.

The tone is silly, non-violent, and family-friendly.

Above ground, stores keep a polished public face. Underground competition stays out of that public face.

## Alternatives

- Keep the underground as a secondary layer, and keep the fast competitive play above ground. Rejected. Alex recommended option 1, and Andy agreed with that option on 2026-11-27.

## Consequences

Later design and game data use this arena split and this tone. Wording that treats sabotage as violent does not match the decision.

`DESIGN.md` stays as it is in this change. [Pull request #6](https://github.com/13Smat/barrons-of-business/pull/6) is already rewriting that file. A later change can align the wording after that pull request lands.

[Issue #2](https://github.com/13Smat/barrons-of-business/issues/2) stays open. This record does not choose a stack.

## References

- [Issue #8](https://github.com/13Smat/barrons-of-business/issues/8)
- [ADR 0004](0004-research-desk-and-buyables.md)
- [0000](0000-template.md)
