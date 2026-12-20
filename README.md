# SyncJam

SyncJam is a learning project about keeping music in sync across several laptops
and Bluetooth speakers. A coordinator schedules playback so that sound leaves
every speaker within 5 ms (10 ms with Bluetooth). It is built to learn clock
synchronisation, transport protocols, service discovery, real-time audio, and
Bluetooth behaviour by measuring each one.

## Status

Phase 0: research and measurement. No playback code yet.

## Scope

- MVP (P0 to P3): local, openly licensed files; shared clock; scheduled starts;
  Bluetooth compensation.
- Later: streaming over UDP with Opus (P5).
- Out of scope: controlling or capturing Spotify, YouTube Music, or Apple Music;
  Android client; coordinator failover.

## Phases

| Phase | Goal | Exit test |
|---|---|---|
| P0 | Measure an existing system (Spotify Jam) | Gap measured, host vs member changes |
| P1 | Shared clock | Two devices agree within ±1 ms for 10 minutes |
| P2 | Synced start and song changes | Median gap < 5 ms over 20 changes |
| P3 | Bluetooth compensation | Two different speakers within 10 ms |
| P4 | Drift correction | Gap < 5 ms after two hours |
| P5 | Streaming | No audible dropouts at 5% loss |
| P6 | Final measurements and report | Comparison with Spotify Jam |

## Learning

Each phase opens with a concept study and ends with a short explain-back, written
in the logbook in the author's own words. Measurements follow one repeatable
test: a click track or a cross-correlated recording, repeated ten times, reporting
median and worst case.

## Setup

Arch Linux, Python 3.12 (via uv), PortAudio.

```bash
uv venv --python 3.12 .venv
uv pip install sounddevice soundfile numpy matplotlib zeroconf
```

## Documents

- `PLAN.md`: the project plan
- `LOGBOOK.md`: one entry per completed step