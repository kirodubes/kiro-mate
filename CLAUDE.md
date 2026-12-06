# CLAUDE.md — kiro-mate

Kiro defaults for MATE as one GSettings override. User-facing description: [README.md](./README.md).

## How it works
- `usr/share/glib-2.0/schemas/90_kiro-mate.gschema.override`: wallpaper and default terminal (alacritty, `-e`).
  pacman's glib-compile-schemas hook compiles it. A value the user set wins.
- Keyboard shortcuts are not here: `kiro-mate-keybindings` (dconf defaults).

## Do not change
- Check an override against the real schemas before shipping: copy `/usr/share/glib-2.0/schemas/*.xml` of a box
  with MATE plus the override into a temp folder and run `glib-compile-schemas --strict` there (a bad key breaks
  every schema's compile).

## Build
Recipe `~/KIRO-PKG-BUILD-APPS/kiro-mate`, flow `flow-kiro-mate`, nemesis_repo. Erik runs it.
