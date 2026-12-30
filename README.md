# Mareli Duo 18 — Cookbook / Research Archive

Collected research on the **Mareli Duo 18** pellet boiler (Mareli Systems, Bulgaria),
assembled 2026-12-30. The Duo 18 is the middle model of the Duo 13 / 18 / 24 / 30 family.
**The manual below covers all four models.**

> ⚠️ The current official site (mareli-systems.com) no longer lists the Duo — it is a
> discontinued/legacy line, replaced by UnicPel / EcoSmart. The authoritative Duo manual
> is hosted by the Serbian general importer, Termokonvoj (see below).
>
> **Structured English edition:** see [`manual/`](manual/README.md) — specs, safety,
> installation, operation, maintenance, alarms, wiring and references, with the
> original Serbian PDF in `manual/original/`.
>
> **Per-error troubleshooting:** see [`troubleshooting/`](troubleshooting/README.md) —
> one file for each of the 30 Er-codes and 8 display messages, with causes, ordered
> checks, “do not” rules and when to call a technician.

---

## 1. The manual (start here)

| File | What it is |
|---|---|
| `research/manuals/Mareli-DUO-uputstvo-za-upotrebu.pdf` | **Official installation & operating manual, DUO 13/18/24/30 — Serbian.** 19 pages, 1.06 MB. PDF metadata: author Milan Samaržija, created 2025-04-11 (LibreOffice). Source: https://www.termokonvoj.com/documents/kotao-na-pelet-duo-uputstvo-za-upotrebu.pdf |
| `research/extracted/Mareli-DUO-uputstvo-za-upotrebu.txt` | Plain-text extraction of the PDF above (searchable). |
| `research/images/termokonvoj/DUO-tehnicke-specifikacije.jpg` | Official technical-specifications sheet (JPG, from Termokonvoj). Source: https://www.termokonvoj.com/documents/kotao-na-pelet-duo-tehnicke-specifikacije.jpg |

There is **no English Duo manual found** anywhere (checked mareli-systems.com WP media
library — all 223 application files, retailer sites, ManualsLib, etc.). The manual is
Serbian only; the electrical diagram legend is bilingual Serbian/Bulgarian.

## 2. DUO 18 specifications (from the manual, §2)

| Parameter | DUO 18 |
|---|---|
| Max. power / power to water | 18 kW / 18 kW (air heating: 0) |
| Max. heating volume | 350 m³ (≈ 120 m² well-insulated, per Vipalati) |
| Height × width × depth | 1130 × 585 × 675 mm |
| Pellet hopper capacity | 30 kg |
| Flue diameter | Ø 80 mm |
| Air inlet diameter | Ø 48 mm (max. length 1.5 m, or room opening ≥ 100 cm²) |
| Required chimney draught | 12 Pa (recommended 12–20 Pa) |
| Mass | 175 kg |
| Fuel | Wood pellets Ø 6/8 mm, length 20–30 mm, ≥ 5.2 kW/kg, ash < 8 % (ENplus / DINplus) |
| Fuel consumption | 1.3–3.8 kg/h |
| Electricity consumption | 60–310 W, 230 V / 50 Hz |
| Boiler water volume | 41 L |
| Working pressure | 0.5–2.0 bar (vessel tested to 4 bar) |
| Efficiency / CO emission | > 91 % / < 383 ppm |
| Flue gas temperature | 160 °C |
| Ambient operating range | 5–40 °C, humidity ≤ 85 % at 30 °C |

Other models (same table): DUO 13 — 1050×535×675 mm, 19 kg hopper, 35 L, 165 kg, 210 m³;
DUO 24 — 1130×585×675 mm, 30 kg, 48 L, 175 kg, 500 m³; DUO 30 — 1180×625×715 mm, 35 kg, 56 L, 192 kg, 600 m³.

Serbia prices seen (incl. VAT, Termokonvoj, Dec 2026): Duo 13 — 198,900 RSD; **Duo 18 — 209,800 RSD**;
Duo 24 — 219,400 RSD; Duo 30 — 259,200 RSD. Warranty (Termokonvoj): 60 months against tank leaks,
26 months on electronics/components (retailers commonly quote 5 yr / 2 yr electrical).

## 3. Key operating info (from the manual)

- **Safety distances:** ≥ 600 mm from B/C-class combustible materials (double to 1200 mm for C3);
  non-combustible base ≥ 40 cm in front, ≥ 20 cm sides/back. Never wash with water; never
  light with the door open; never hand-light the burner after an ignition failure.
- **Cleaning (only when fully cold):** combustion chamber daily; ash pan weekly;
  **turbulators after 800 kg of pellets or monthly** — shake via the lever/T-piece on the
  rear, then vacuum the inspection opening *before* closing everything up.
  First service: pump filter cleaning right after first commissioning.
- **Control panel:** main screen shows time/date, chronostat, combustion power, phase,
  error code, main temperature & setpoint, summer/winter mode. Buttons P1–P6:
  P2 = hold 3 s to switch on/off and to reset errors; P3 = enter menu 1 / save (hold 3 s = menu 2);
  P4/P6 = up/down; P5 = chronostat.
- **Alarms (full list in the manual, § Control screen):** Er01–Er02 high voltage,
  Er03 low flue-gas temp / no flame, Er04 high water temp, Er05 high flue-gas temp,
  Er06 pellet thermostat open, Er07/Er08/Er47/Er48 encoder faults, Er09/Er10 low/high water
  pressure, Er11 clock, Er12 failed ignition, Er15 power loss > 50 min, Er16 RS485 display,
  Er17 air-flow adaptation failed, Er18 no pellets, Er23 probe open, Er25/Er26/Er27 burner
  cleaner, Er34/Er35 depression below/above threshold, Er39 airflow regulator sensor,
  Er41/Er42 min/max air flux, Er44 open door, Er47/Er48 auger encoder, Er52 I/O module,
  Er57 draft test, plus `Service` (planned hours reached — call a technician).
- **Menus:** User menu 1 — combustion control (power auto/manual, recipes, auger/fan
  calibration), heating control (boiler/buffer/room thermostats, summer–winter),
  manual feed (stops after 600 s), cleaning reset; Chrono (daily/weekly/weekend);
  User menu 2 (hold P3) — time/date, language, display contrast/backlight.
  First setup: choose installation type via parameter **P26** of the technical menu.

## 4. Images

- `research/images/termokonvoj/` — official importer gallery: front / left / right / back
  views (875×1400 WebP), product flyer, technical-specifications JPG. **Best quality.**
- `research/images/eplaneta-*` — ePlaneta retailer gallery, 9 photos incl. the
  DUO 18 characteristic/spec sheet (3415×2254) and detailed connection photos.
- `research/images/grejanjesrbija-*`, `ultraterm-*`, `vipalati-*`, `centralm-*`,
  `termolider-*` — additional retailer product photos.
- `research/images/youtube-thumbs/` — thumbnails of relevant DUO/PB24 videos (see §5).

## 5. Videos (DUO / PB24 — same controller family)

Metadata in `research/videos/*.oembed.json` (titles/authors); watch on YouTube:

- `aqR3JVgMrx8` — Mareli DUO, buffer control with NTC probe, system settings (Nedeljkovic Predrag)
- `VJeh34RAUDc` — Setting parameters through the system MENU (Nedeljkovic Predrag)
- `UNrOL1Pk_Ic` — Mareli PB24: cleaning the turbulators (mark)
- `tLjEpWbU6fY` — Mareli PB24 control screen menu (mark)
- `nYLD6xePWtY` — Mareli PB24 boiler parameters (PATULJASTI)
- `syZ2Bo7gcZo` — Mareli PB24 system menu (mark)
- `8R-aAdyg5w0`, `3HsxeHATKRI`, `KRxppjxzq14` — PB24 cleaning / operation / electricity use (mark)
- `ExbalSKwrrc` — operating instructions for Mareli pellet stoves (HOMOLKA BANOSTOR)
- `4Ujse-ad-mY` — modulation settings on Mareli Systems pellet appliances

## 6. Other downloaded documents

`research/manuals/` also holds the current-generation official manuals, for cross-reference
(controller/brand comparison only — **not** Duo documents):
EcoSmart ENG rev. 1.3 (15.09.2026) + A4 + pellet-hopper, UnicPel ENG rev. 1.2 + A4,
Wi-Fi Module WFMBS01 (EN).

## 7. Source pages (raw HTML) & extracted text

- **Primary:** `research/sources/termokonvoj-duo.html` — general importer product page
  (prices, warranty, manual/spec links). Also `termokonvoj-duo-pro.html` (Duo Pro, related model).
- Retailers: Termolider Duo 18/13/24, Central M, ePlaneta Duo 18, Grejanje Srbija Duo 24,
  Ultra Term, Elektro Term Nis (PB18 alias), Vipalati, KupujemProdajem — `research/sources/*.html`
  with text extracts in `research/extracted/*.txt`.
- Manufacturer: https://mareli-systems.com/ (WP site; no Duo page found, sitemaps + media
  library searched exhaustively).

## 8. Provenance & integrity

- `research/CHECKSUMS.sha256` — SHA-256 for all 111 collected files
  (verify: `cd research && sha256sum -c CHECKSUMS.sha256`).
- All files are unmodified downloads; text files in `extracted/` are derived extracts only.
- Gaps: no English Duo manual exists online as far as could be determined; no Duo
  service/technical manual beyond the user manual; no official Duo page on the
  manufacturer's current website.
