# 07 — Alarms & troubleshooting

*Source: original manual, “Alarms” and “Messages”. The manual gives the meaning of each
code but — except for resetting — no specific remedy. Do not invent fixes: if a code
persists after a reset, call an authorised Mareli technician.*

## Resetting an error

Hold **P2 for 3 seconds** to reset errors (see [05-operation-and-controls.md](05-operation-and-controls.md)).

General rules before retrying:

- After a **failed ignition**, remove all burnt pellet from the burner first.
- Never hand-light the burner if the ignition system has failed.
- Switch the boiler off if any fault or disturbance in operation occurs.
- Keep the door closed; open it only when the boiler is fully cold.
- If the boiler was switched off during ignition, it can only be restarted once it has
  reached “Run” mode (see `Ignition blocked` below).

## Alarm codes

| Code | Meaning |
|---|---|
| Er01 | High voltage 1 (can also appear when the system shuts down) |
| Er02 | High voltage 2 (only if the combustion-assist fan is on) |
| Er03 | Shutdown due to low flue-gas temperature or lack of flame |
| Er04 | Shutdown due to excessive water temperature |
| Er05 | Shutdown due to high flue-gas temperature |
| Er06 | Pellet thermostat open |
| Er07 | Encoder error (can appear from a weak encoder signal) |
| Er08 | Encoder error (from a problem correcting the rotation count) |
| Er09 | Low water pressure |
| Er10 | High water pressure |
| Er11 | Clock error (internal clock problem) |
| Er12 | Shutdown due to failed ignition |
| Er15 | Shutdown due to power loss longer than 50 minutes |
| Er16 | RS485 communication error (display) |
| Er17 | Air-flow adaptation failed |
| Er18 | No pellets in the hopper |
| Er23 | Boiler probe, rear boiler probe or buffer probe open |
| Er25 | Burner-cleaner error |
| Er26 | Cleaning motor broken |
| Er27 | Cleaning motor 2 broken |
| Er34 | Depression below the minimum threshold |
| Er35 | Depression above the maximum threshold |
| Er39 | Air-flow regulator sensor broken |
| Er41 | Minimum air flow not reached during check |
| Er42 | Maximum air flow exceeded |
| Er44 | Open-door error |
| Er47 | Auger encoder error: encoder signal missing |
| Er48 | Auger encoder error: auger does not reach the required speed |
| Er52 | I/O module I2C error |
| Er57 | “Artificial high draught” test failed |
| **Service** | Planned operating hours reached — call a technician. |

Codes not listed in the manual (e.g. Er13, Er14, Er19–Er22) are not documented in the
available sources.

## Display messages

| Code | Meaning |
|---|---|
| `Sond` | Probe error during the probe-check phase |
| `Hi` | Room temperature above 99 °C |
| `Clean` | Planned operating hours reached; clean the boiler, then cancel the message |
| `Port` | Door open |
| `Ignition blocked` | System was switched off during ignition; the system can only be switched off once it has entered Run mode |
| `Cleaning on` | Periodic cleaning in progress |
| `Link Error` | No communication between the electronics and the keyboard |

## What not to do

- Do not start the boiler with the door open or with broken glass.
- Do not wash the boiler with water.
- Do not hand-light the burner after an ignition failure.
- Do not touch hot surfaces (handle, glass, flue pipe) without heat-resistant gloves.
- If there is a fire in the chimney, shut down via the screen, switch off the power
  cable, do not open the doors, and call an authorised service technician
  (see [02-safety.md](02-safety.md)).
