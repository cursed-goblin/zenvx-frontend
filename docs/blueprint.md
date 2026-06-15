# ZenVX Frontend Blueprint (GNOME Shell + AGS)

This document is the locked product + engineering blueprint derived from the design Q&A.

## Target
- Debian Bookworm
- GNOME Shell (Wayland) + Mutter
- AGS for dock/spotlight/widgets
- Floating-first; tiling opt-in (Pop Shell-like)
- Workspaces behave like macOS **Spaces** (per-monitor)
- Windows-like shortcut philosophy
- Nautilus themed as Finder-like file manager
- 4GB RAM Intel iGPU baseline

## Components
1. **GNOME Shell Extension: `macprland-shell`**
   - Mission Control (mac-faithful grid + Spaces bar)
   - DBus bridge for window + space events
   - Status-area anchor geometry for Control Center popup
   - Tiling hooks (Pop Shell-like)

2. **AGS layer: `macprland-ags`**
   - Dock (pinned + running + recents) with magnification
   - Spotlight launcher with providers + actions
   - Compact Control Center popup under status icons
   - Optional notification history UI

3. **User daemon: `macprlandd`**
   - YAML config + live reload
   - Window rules engine
   - Lua automation runtime (events + commands)
   - Recent-app tracking based on **last launched**

4. **Settings app: `macprland-settings`**
   - GTK4/Libadwaita UI to edit YAML + scripts and trigger reload

## Config files
- `~/.config/macprland/config.yml`
- `~/.config/macprland/rules.yml`
- `~/.config/macprland/scripts/*.lua`

## DBus interface (proposed)
Service name: `io.zenvx.Macprland`

### Methods
- `GetStatusAreaAnchorRect() -> (x, y, width, height, monitorId)`
- `GetSpaces(monitorId) -> [spaceId]`
- `GetActiveSpace(monitorId) -> spaceId`
- `CreateSpace(monitorId) -> spaceId`
- `RemoveSpace(monitorId, spaceId)`
- `SwitchToSpace(monitorId, spaceId)`
- `MoveWindowToSpace(windowId, monitorId, spaceId)`

### Signals
- `SpaceCreated(monitorId, spaceId)`
- `SpaceRemoved(monitorId, spaceId)`
- `SpaceChanged(monitorId, spaceId)`
- `WindowCreated(windowId, appId, title)`
- `WindowFocused(windowId)`
- `WindowClosed(windowId)`

## Milestones
- M0: repo scaffold + config schema + DBus stubs
- M1: dock + spotlight (AGS) with mocked providers
- M2: GNOME extension DBus bridge for window events + anchor rect
- M3: Mission Control UI prototype
- M4: rules engine + Lua runtime (apply basic actions)
- M5: tiling integration + settings UI
