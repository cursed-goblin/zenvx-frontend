# zenvx-frontend

GNOME Shell (Wayland) + AGS desktop frontend scaffold for **ZenVX / ZenvX** (Debian Bookworm).

## What this repo contains (v0 scaffold)
- `docs/blueprint.md` — the full product/architecture blueprint.
- `shell-extension/` — GNOME Shell extension skeleton (`macprland-shell`).
- `ags/` — AGS configuration skeleton (`macprland-ags`).
- `daemon/` — rules engine + Lua runtime skeleton (`macprlandd`).
- `settings/` — Settings app placeholder (GTK4/Libadwaita).

## Status
This is an **initial scaffolding repo**: it lays down structure, interfaces, and config formats so implementation can proceed in clear milestones.

## Quick start (dev)
### Prereqs (Debian/Ubuntu)
- GNOME Shell (Wayland)
- `gjs`
- `ags`
- `python3`

### Config locations
- `~/.config/macprland/config.yml`
- `~/.config/macprland/rules.yml`
- `~/.config/macprland/scripts/*.lua`

## License
MIT (see `LICENSE`).
