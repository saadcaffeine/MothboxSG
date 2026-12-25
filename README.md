# MothboxSG

Singapore fork of the open-source, low-cost automated moth-lighting photography system [Mothbox](https://github.com/Digital-Naturalism-Laboratories/Mothbox) from Digital Naturalism Laboratories.

> Upstream docs: [digital-naturalism-laboratories.github.io/Mothbox](https://digital-naturalism-laboratories.github.io/Mothbox/)

## What this fork adds

Compared to the upstream commit it branched from (`main`, January 2026):

- `AI/setup_mothbox.sh` — quickstart installer script including clustering and dataset-creation libraries
- `AI/launch_mothbot.sh` — convenience launch script
- `AI/.gitignore` — ignore macOS `.DS_Store` files

## Repository layout

- `AI/` — Mothbot computer-vision / dataset scripts and SG quickstart helpers
- `Firmware/` — camera/controller firmware
- `Hardware/` — enclosure and PCB files
- `docs/` — inherited upstream documentation

## Status

Fork snapshot from January 2026 (behind upstream `Digital-Naturalism-Laboratories/Mothbox`). See the `LICENSE` file for licensing terms.
