# Changelog

All notable changes to **kiro-mate** are documented here. Dates are `YYYY.MM.DD`, newest first.

## 2026.12.06

### What Changed
- **alacritty is the default terminal** (Erik: alacritty on every Kiro desktop). Caja's "Open in Terminal" and other apps that start a terminal open alacritty (was mate-terminal); the
  ctrl + alt + t key itself comes from kiro-mate-keybindings.

### Technical Details
- README.md and CLAUDE.md added (the repo had no markdown scaffold).
- `usr/share/glib-2.0/schemas/90_kiro-mate.gschema.override`: `[org.mate.applications-terminal]` exec `alacritty`, exec-arg `-e`. Compiled
  against the real MATE schemas with `glib-compile-schemas --strict`; ctrl + alt + t tested on a Belgian-layout box.

### Files Modified
- `usr/share/glib-2.0/schemas/90_kiro-mate.gschema.override`, CHANGELOG.md, README.md and CLAUDE.md (new)
