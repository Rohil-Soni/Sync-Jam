# SyncJam Logbook

### [Phase 0 / Step 0] Repo, README, logbook setup — done
- What changed: README.md, LOGBOOK.md, PLAN.md created; Python 3.12 venv in .venv
- Decisions locked in: Arch Linux; Python 3.12 via uv; one laptop for P0; a second networked device is needed before P1
- Deviations from the plan: Spotify Jam cannot play a click track, so P0 uses cross-correlation of two recordings
- Open questions / follow-ups: second device for P1 (Raspberry Pi or similar)
- Verified by: `python -c "import sounddevice, zeroconf"` runs inside .venv
- Learned (in your own words): <write one paragraph on the NTP offset and delay>