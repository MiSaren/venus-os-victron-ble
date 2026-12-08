# CLAUDE.md

dbus-victron-ble: reads Victron SmartShunt, SmartSolar and Blue Smart charger data from their
Bluetooth Instant Readout advertisements on Venus OS and publishes them on D-Bus, without
VE.Direct cables. Details, layout and design: README.md and docs/design.md.

## Working here
- Code, comments and documentation in English. Code style: black and flake8, line length 110.
- Unit tests run on a development machine: `python3 -m unittest discover -s tests`.
  `tests/integration_test.py` runs the service on a private D-Bus with synthetic advertisements.
- The version is in `victronble/__init__.py`; `tools/dist.sh` builds the release tarball.
- No commit, push, tag or release without the maintainer's OK. Work in a branch and open a pull
  request; nothing is pushed to `main` directly.
- No secrets of a real installation in the repository: device keys and PINs, tokens, passwords,
  IP addresses. New test data comes from `tests/advgen.py` or made-up values.
- Venus OS's root filesystem is read-only: the service lives under `/data/` and survives firmware
  updates.
- Nothing is installed or run on a live GX device without its owner's OK; develop and test
  locally.
- Documentation describes the current state, not old alternatives.
