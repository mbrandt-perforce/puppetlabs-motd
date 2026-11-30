# Domain Docs

## Layout

This is a single-context repository:

- `GLOSSARY.md` at the repository root defines domain vocabulary.
- `docs/adr/` holds architecture decision records.

## Before exploring

Read the glossary and ADRs relevant to the area being explored.

If these files do not exist, proceed silently. Do not flag their absence
or suggest creating them upfront. The `/domain-modeling` skill creates
them lazily when terms or decisions are resolved.

## Use the glossary's vocabulary

Use defined domain terms in issue titles, proposals, hypotheses, and
test names. Avoid synonyms the glossary explicitly rejects.

If a needed concept is missing, reconsider whether it belongs, or note
the gap for `/domain-modeling`.

## Flag ADR conflicts

Explicitly identify proposals that contradict an existing ADR rather
than silently overriding its decision.
