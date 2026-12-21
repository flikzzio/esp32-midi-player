# Contributing

## Issues

Check existing issues first, then use the bug or feature template. For bugs,
include the board, ESP32 core and U8g2 versions, and a Wokwi link or wiring
description. Security problems go through [SECURITY.md](SECURITY.md), not a
public issue.

## Pull requests

1. Branch from `main`.
2. Keep the PR to one change.
3. Make sure it compiles (CI runs `arduino-cli`) and try it in Wokwi or on a
   board.
4. Update the README and CHANGELOG if pins, controls or behavior change.

Commit messages follow Conventional Commits: `feat:`, `fix:`, `docs:`,
`ci:`, `chore:`, `refactor:`.

## Conventions

- `sketch.ino`, `diagram.json` and `libraries.txt` stay in the repo root;
  Wokwi needs them there.
- If you change a pin, update `diagram.json`, the constants in the sketch and
  the README table together.
- 2-space indent, no tabs, match the surrounding style.
- Keep `ARDUINO_ISR_ATTR` handlers short: no printing, no allocation, shared
  variables `volatile`.
- Add new libraries to `libraries.txt`; CI installs from it.
- Comments in English for new code.

## Adding a song

A song is a `Note` table (`{start, length, midi, part}`) plus an entry in
`SONGS[]`. Only submit transcriptions you are allowed to share.
