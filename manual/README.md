# Mareli Duo 18 — Structured Manual

An English, structured edition of the Mareli Duo pellet-boiler manual, built from the
original Serbian document. The **Duo 18** is the middle model of the Duo family
(13 / 18 / 24 / 30); the original manual covers all four, and family values are given
where they differ.

> **Start with the original if anything here disagrees.** The Serbian PDF in
> [`original/`](original/) is the authoritative source. This folder is a reorganisation
> and translation aid — it does not add technical instructions that are not in the
> original, and it flags the original's gaps and inconsistencies instead of guessing.

## Contents

| # | File | Covers |
|---|---|---|
| 01 | [Overview & specifications](01-overview-and-specifications.md) | Purpose, DUO 18 data sheet, full family comparison, fuel class |
| 02 | [Safety](02-safety.md) | Safety rules, clearances, fire / burn / electrical risks |
| 03 | [Installation](03-installation.md) | Site, heating system, flue, air intake, first firing |
| 04 | [Fuel](04-fuel.md) | Pellet requirements, storage, refuelling while running |
| 05 | [Operation & controls](05-operation-and-controls.md) | Display, buttons, indicators, user menus, chronostat, first setup |
| 06 | [Maintenance](06-maintenance.md) | Cleaning schedule and procedures (daily / weekly / monthly) |
| 07 | [Alarms & troubleshooting](07-alarms-and-troubleshooting.md) | All Er-codes and display messages, reset, what *not* to do |
| 08 | [Wiring & installation types](08-wiring-and-installation-types.md) | Electrical-diagram legend, installation-type parameter P26 |
| 09 | [References & videos](09-references-and-videos.md) | Source documents, importer/manufacturer contacts, videos, gaps |

**Per-error detail:** [`../troubleshooting/`](../troubleshooting/README.md) expands §07
into one file per code/message, adding family-manual (EcoSmart/UnicPel §8) causes and
solutions plus ordered checks. Section 07 remains the quick overview.

## The original documents

| File in `original/` | What it is |
|---|---|
| `Mareli-DUO-uputstvo-za-upotrebu.pdf` | Official installation & operating manual, DUO 13/18/24/30 — Serbian, 19 pp. (PDF author: Milan Samaržija; created 2025-04-11). SHA-256 `02e187550d14726e1ab9371a66239c65627a7362eadba1ac30c7168958cf8ac4`. |
| `DUO-tehnicke-specifikacije.jpg` | Technical-specifications sheet (from the importer). SHA-256 `cb0766dc9d2dd2f8f8b7c7d31e58a09850388ccf6a96de2e81f40692846c3fc2`. |

Hosted by the Serbian general importer, **Termokonvoj DOO** (www.termokonvoj.com):
`https://www.termokonvoj.com/documents/kotao-na-pelet-duo-uputstvo-za-upotrebu.pdf`

## Important caveats

- **No English original exists.** Mareli's current website (mareli-systems.com) no longer
  lists the Duo; its full media library was searched and contains no Duo document.
  English text here is a translation of the Serbian manual.
- **No service/technical manual was found.** The original covers user installation and
  operation only. Technical-menu parameters (e.g. **P26**, installation type) are
  *referenced* but not listed — see [08-wiring-and-installation-types.md](08-wiring-and-installation-types.md).
- **Pressure figures conflict in the original** (§1: water tank max. 0.15 MPa, tested
  0.3 MPa; §2: working pressure 0.5–2.0 bar; closing page: tanks tested to 400 kPa).
  They are reproduced as-is in [01-overview-and-specifications.md](01-overview-and-specifications.md)
  — ask an authorised installer which applies to your unit.
- Installation and commissioning must be done by a qualified, authorised person.
  Following the manual is a condition of the warranty.
