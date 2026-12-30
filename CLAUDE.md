# CLAUDE.md — water-valve-panel

This repo is the source of truth for the ESPHome firmware on the garage water valve touch panel (M5Stack CoreS3 SE).

## Deploy flow

Production deploy goes through the private ESPHome config monorepo (holds this device's thin wrapper; location in internal notes):
1. Edit the YAML on a branch, commit, push it, `gh pr create`, then `gh pr merge --auto --rebase`: `main` takes no direct push, and GitHub merges by itself when the check `test` (it builds the firmware, `tests/build.yaml`) is green.
2. When the pull request shows MERGED: `git switch main && git pull --ff-only`, then tag the release: `git tag vX.Y.Z && git push --tags`.
3. In the monorepo's `water-valve-panel.yaml` wrapper, bump the github:// URL ref to the new tag.
4. Commit + push the monorepo.
5. Run the deploy script on HA (force-syncs wrappers to `/config/esphome/`). The agent runs this via the HA service call — no manual step needed.
6. Compile + OTA flash via the ESPHome Builder. **Standard path: the agent drives this through the ESPHome tooling, with the owner's explicit per-flash approval.** Alternative: manual Install click on the Build Dashboard tile. (A tooling timeout during the flash does not mean failure — re-attach and check the terminal state.)

Do NOT edit the deployed YAML on HA directly — the deploy pipeline force-overrides on the next run.

## What lives where

- `src/main.yaml` — the real ESPHome config. Single source of truth for the device firmware.
- `src/fonts/` — custom font assets (MDI TTF for valve icons).
- `secrets.yaml` — NEVER committed. Local builds resolve secrets via this file; production builds substitute them via ESPHome Build Dashboard.

## Hardware

- M5Stack CoreS3 **SE** variant. No camera, no IMU, no proximity/light sensor (the SE omits the LTR-553ALS). Code that touches those features will fail to compile.

## Related infra

- Z-Wave valve: EcoNet EVC200 (firmware 1.79), retailer brand "Bulldog". HA entity `switch.main_water_valve_robot`.
- Whole-home flow: Droplet, HA entity `sensor.droplet_flow_rate` (gal/min) and `sensor.droplet_daily_water` (gal).
