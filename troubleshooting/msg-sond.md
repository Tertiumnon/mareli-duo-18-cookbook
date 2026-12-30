# Message “Sond” — probe error during check

*Sources: Duo only — Duo manual (definition); EcoSmart/UnicPel §8 (family cause + solution) where marked. “General practice” items are pellet-boiler engineering practice, not Mareli documentation.*

## What it means

Duo manual: error during probe check, in the check phase.

## Likely causes

- Temperature probe fault or connection (see Er23 — same family)
- Transient check-phase error (general practice)

## What to check — in this order

1. Reset with P2 (hold 3 s) once.
2. If it repeats, treat as Er23: note which probe is implicated and call a technician.

## Do not

- Do not run the boiler while a probe error persists.

## When to call a technician

Repeated Sond — technician (probe / connection).

## Reset

Hold **P2 for 3 seconds** to reset errors (see `../manual/05-operation-and-controls.md`). Always record the code and whether it recurs before calling a technician — see `general-pre-checks.md`.
