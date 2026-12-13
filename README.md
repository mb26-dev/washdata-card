# WashData Card

A dashboard card for [WashData](https://github.com/3dg1luk43/ha_washdata) in Home Assistant. It shows the running wash as an animated drum with a progress ring, the program's expected power curve, time left and live power. When the machine is idle it shows the last wash.

![Washing](screenshots/washing.png)

## What it shows

| Running | Heating |
|---|---|
| ![Washing](screenshots/washing.png) | ![Heating](screenshots/heating.png) |
| Progress ring with percent badge, program, time left and end time, expected power curve with the current position, elapsed, remaining, end time and power. | Above 1000 W (configurable) the status switches to Heating and an orange ring pulses inside the drum. |

| Paused | Finished |
|---|---|
| ![Paused](screenshots/paused.png) | ![Finished](screenshots/finished.png) |
| Ring, badge and curve turn orange, the drum stops. | Green ring with "Done", program of the finished wash, duration, energy and finish time. |

| Idle | Maintenance |
|---|---|
| ![Idle](screenshots/idle.png) | ![Maintenance](screenshots/maintenance.png) |
| Dimmed drum, last wash with day and program, last run, energy, finish time and total washes. | Maintenance reminders from WashData (descale, clean filter, clean drum, bearing service) show up as chips. Any of them can be hidden. |

| Overload |
|---|
| ![Overload](screenshots/overload.png) |
| Optional: a binary sensor of the smart plug (e.g. Tapo P110M "overloaded") adds a red chip. |

The power curve comes from the reference profile WashData learns for each program, so it shows up as soon as a program is detected.

## Requirements

- [WashData](https://github.com/3dg1luk43/ha_washdata)
- [button-card](https://github.com/custom-cards/button-card) (HACS)

## Setup

1. Add a manual card to your dashboard and paste [`washdata-card.yaml`](washdata-card.yaml).
2. Set `entity` and the entity IDs under `variables` to the ones of your WashData device (Settings > Devices > your washer).
3. Done. The drum animation is loaded from this repo; to host it yourself, put the two files from [`images`](images) into `/config/www/` and use `/local/drum.gif` and `/local/drum-still.png`.

## Options

All options live under `variables`.

| Variable | Description |
|---|---|
| `name` | Small title above the program name |
| `program` | WashData program sensor |
| `progress` | WashData progress sensor |
| `elapsed` | WashData elapsed time sensor (seconds) |
| `remaining` | WashData time remaining sensor (minutes) |
| `power` | WashData current power sensor |
| `last_energy` | WashData last cycle energy sensor |
| `last_duration` | WashData last cycle duration sensor |
| `cycle_count` | WashData cycle count sensor |
| `overload` | Optional binary sensor for plug overload, `""` to turn off |
| `image_running` | Image shown while washing, `""` for the drawn drum |
| `image_still` | Image shown when paused, finished or idle |
| `hide_maintenance` | Maintenance reminders to hide, e.g. `[descale]` |
| `heat_watts` | Power in W above which the status shows Heating (default 1000) |
| `done_watts` / `done_progress` | Show Done as soon as power drops below `done_watts` (default 9 W) at `done_progress` (default 95 %) or more, without waiting for WashData to close the cycle |

Without images the card draws its own drum with tumbling laundry and water.

## Notes

- All values from entities and options are escaped before they go into the card.
- The card adapts to narrow columns and phones.

## License

MIT
