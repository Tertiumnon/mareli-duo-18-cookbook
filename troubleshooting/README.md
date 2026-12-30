# Troubleshooting — Mareli Duo 18, per error case

One file per error code and display message. Start with
[`general-pre-checks.md`](general-pre-checks.md) before opening any individual case.

## How the information is sourced

Web search engines were not accessible from the research environment
(Google/Bing/Startpage/DuckDuckGo returned no results; Yandex captcha), so the
authoritative sources are the documents themselves:

| Badge | Meaning |
|---|---|
| **Duo** | Definition from the Serbian Duo manual (`../manual/original/`, alarms list). It defines the codes but gives almost no remedies. |
| **Family** | Cause + solution from the EcoSmart (ENG rev. 1.3, §8) and UnicPel (ENG rev. 1.2, §8) manuals — the same controller family; their §8 tables are identical to each other. **Use with care on a Duo:** some Duo definitions differ in wording from the family table (see notes in each file). |
| **Video** | DUO/PB24 YouTube videos (same controller family) — metadata in `../research/videos/`. |
| **General practice** | Pellet-boiler engineering practice, labelled as such in each file. **Not** Mareli documentation — confirm with an authorised technician. |

Reset for all error codes: **hold P2 for 3 seconds** (`../manual/05-operation-and-controls.md`).

## Alarm codes

| Code | File | Short meaning |
|---|---|---|
| Er01 | [er01.md](er01.md) | Water temperature above the safety maximum |
| Er02 | [er02.md](er02.md) | High temperature in the pellet hopper |
| Er03 | [er03.md](er03.md) | Low flue-gas temperature / lack of flame |
| Er04 | [er04.md](er04.md) | High water temperature in the water jacket |
| Er05 | [er05.md](er05.md) | High flue-gas temperature |
| Er06 | [er06.md](er06.md) | Pellet thermostat open |
| Er07 | [er07.md](er07.md) | Encoder error |
| Er08 | [er08.md](er08.md) | Encoder fan error / fan speed control failed |
| Er09 | [er09.md](er09.md) | Low system pressure |
| Er10 | [er10.md](er10.md) | High system pressure |
| Er11 | [er11.md](er11.md) | Clock error |
| Er12 | [er12.md](er12.md) | Ignition failed |
| Er15 | [er15.md](er15.md) | No power supply (> 50 min) |
| Er16 | [er16.md](er16.md) | RS485 communication error (display) |
| Er17 | [er17.md](er17.md) | Air-flow adaptation failed |
| Er18 | [er18.md](er18.md) | No pellets in the hopper |
| Er23 | [er23.md](er23.md) | Water temperature probe open |
| Er25 | [er25.md](er25.md) | Burner-cleaner error |
| Er26 | [er26.md](er26.md) | Cleaning motor broken |
| Er27 | [er27.md](er27.md) | Cleaning motor 2 broken |
| Er34 | [er34.md](er34.md) | Depression below minimum threshold |
| Er35 | [er35.md](er35.md) | Depression above maximum threshold |
| Er39 | [er39.md](er39.md) | Air-flow regulator sensor broken |
| Er41 | [er41.md](er41.md) | Minimum airflow not reached |
| Er42 | [er42.md](er42.md) | Maximum airflow reached |
| Er44 | [er44.md](er44.md) | Open-door error |
| Er47 | [er47.md](er47.md) | Auger encoder: signal missing |
| Er48 | [er48.md](er48.md) | Auger encoder: speed not reached |
| Er52 | [er52.md](er52.md) | I/O module I2C error |
| Er57 | [er57.md](er57.md) | “Artificial high draught” test failed |
| Service | [service.md](service.md) | Planned operating hours reached — call a technician |

Codes not in the Duo manual (Er13, Er14, Er19–Er22, Er24, Er28–Er33, Er36–Er38,
Er40, Er43, Er45, Er46, Er49–Er51, Er53–Er56) are not documented in any available
source and have no file here.

## Display messages

| Message | File | Short meaning |
|---|---|---|
| `Sond` | [msg-sond.md](msg-sond.md) | Probe error during probe check |
| `Hi` | [msg-hi.md](msg-hi.md) | Room temperature above 99 °C |
| `Clean` | [msg-clean.md](msg-clean.md) | Planned hours reached — clean the boiler |
| `Port` | [msg-port.md](msg-port.md) | Door open |
| `Ignition blocked` | [msg-ignition-blocked.md](msg-ignition-blocked.md) | Switched off during ignition |
| `Cleaning on` | [msg-cleaning-on.md](msg-cleaning-on.md) | Periodic cleaning in progress |
| `Link Error` | [msg-link-error.md](msg-link-error.md) | No communication with the keyboard |

## Call a technician immediately (do not keep retrying)

- `Service`, Er52, Er25–Er27, Er39, Er47, Er48, Er57 (persistent)
- Any fire, smoke, or chimney fire — see `../manual/02-safety.md`
- Er01 / Er02 repeating after cleaning and reset
- Er09 / Er10 with a visible leak or falling pressure
- Any error that returns within a few firings after a “successful” fix
