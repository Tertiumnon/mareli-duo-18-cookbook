# General pre-checks — before and after any error

Do these in order. Most Duo/PB24 faults are fuel, dirt, air or water — not electronics.

## 1. Before opening anything

1. Note the exact code/message and when it appeared. Note whether it repeats.
2. Switch the boiler off **properly** (hold P2, 3 s) — never switch it off mid-ignition
   (see `msg-ignition-blocked.md`). For cleaning, wait until it is **fully cold**.
3. Check the obvious, in this order:
   - **Door closed and sealed?** (Er44, `Port`, Er41)
   - **Hopper filled with dry, class-A pellets** (Ø 6/8 mm, 20–30 mm, ash < 8 %)? (Er18, Er03, Er12)
   - **Fuel pot / combustion chamber clean?** (Er03, Er12, Er05, Er41)
   - **Air inlet clear?** Ø 48 mm pipe (max. 1.5 m) or room opening ≥ 100 cm² (Er34, Er35, Er41, Er42)
   - **Flue / chimney connection clear?** Draught 12–20 Pa (Er34, Er35, Er41, Er42, Er57)
   - **System pressure in range?** 0.5–2.0 bar (Er09, Er10, Er04)
   - **Mains power present and stable?** 230 V / 50 Hz (Er15, Er08)

## 2. Resetting

- Hold **P2 for 3 seconds** to reset errors.
- After a **failed ignition**, remove all burnt pellet from the burner before any new
  start attempt — and **never hand-light the burner**.
- Do a single clean retry first. If the same code returns within a few firings, stop
  and call a technician — repeated resetting masks faults.

## 3. Cleaning (only when fully cold)

- Combustion chamber daily; ash pan weekly; turbulators after 800 kg of pellets or
  monthly (shake first, then vacuum the inspection opening).
- Full procedure: `../manual/06-maintenance.md`.

## 4. Safety — never

- Never run with the door open or broken glass.
- Never wash the boiler with water.
- Never touch hot surfaces (handle, glass, flue pipe) without heat-resistant gloves.
- Never open a hot, pressurised heating system.
- Chimney fire: shut down via the screen, switch off the power cable, **do not open
  the doors**, call an authorised service technician. See `../manual/02-safety.md`.

## 5. If you call a technician, tell them

- The exact code (Er… / message), how many times it recurred, and what you already checked.
- Fuel type and age (wet / wrong pellets cause Er03 and Er12 repeatedly).
- Whether cleaning, topping up, or a reset helped at all.
- Serbija contact (general importer): Termokonvoj DOO, 065/5440022,
  office.termokonvoj@gmail.com — see `../manual/09-references-and-videos.md`.
